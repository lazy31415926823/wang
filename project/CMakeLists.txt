# 这里要求的 CMake 版本与 flake.nix 中提供的 cmake 版本保持一致。
cmake_minimum_required(VERSION 4.1.2)

# 定义项目名称，并声明当前工程使用 C 与 ASM 语言。
project(null_proj LANGUAGES C ASM)

# 导出 compile_commands.json，方便 Nix 环境中的 clangd 做跳转、补全与诊断。
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
# 显式启用 C23 标准。
set(CMAKE_C_STANDARD 23)
# 要求编译器必须真正支持 C23，而不是自动退回到更老的标准。
set(CMAKE_C_STANDARD_REQUIRED ON)
# 关闭 GNU 扩展，尽量按纯 C23 标准编译。
set(CMAKE_C_EXTENSIONS OFF)

# 统一整理工程中的关键路径，后面引用文件时都走这些变量。
get_filename_component(ROOT_DIR "${CMAKE_CURRENT_SOURCE_DIR}/.." ABSOLUTE)
set(SRC_DIR "${ROOT_DIR}/src")
set(LIB_DIR "${ROOT_DIR}/Libraries")

# 链接脚本默认放在 project/ 目录下；也可以在配置时通过 -DLINKER_SCRIPT=... 覆盖。
set(LINKER_SCRIPT "${CMAKE_CURRENT_SOURCE_DIR}/linker.ld" CACHE FILEPATH
    "Path to the linker script used for bare-metal linking"
)
get_filename_component(LINKER_SCRIPT "${LINKER_SCRIPT}" ABSOLUTE BASE_DIR "${CMAKE_CURRENT_SOURCE_DIR}")

# 当前默认 MCU 基线按 STM32F4 / STM32F407/417 系列准备：
# - Arm Cortex-M4
# - 168 MHz
# - 单精度 FPU
# 这些默认值仍然都可以在配置阶段覆盖。
set(TARGET_CPU "cortex-m4" CACHE STRING
    "ARM CPU core used for code generation"
)
set(TARGET_FPU "fpv4-sp-d16" CACHE STRING
    "Optional FPU model. Set to an empty string for targets without hardware FPU"
)
set(TARGET_FLOAT_ABI "hard" CACHE STRING
    "Floating-point ABI passed to the compiler"
)

# 目标平台相关宏保留为可配置入口，但默认值收敛到 STM32F407xx。
# 这里支持传入分号分隔的宏列表，例如：
# -DTARGET_PLATFORM_DEFINITIONS=STM32F407xx
# -DTARGET_PLATFORM_DEFINITIONS="STM32F407xx;USE_HAL_DRIVER"
set(TARGET_PLATFORM_DEFINITIONS "STM32F407xx" CACHE STRING
    "Optional semicolon-separated preprocessor definitions for the target MCU or platform"
)

# 在配置阶段打印出当前实际使用的工具链信息，便于确认确实来自 Nix dev shell。
message(STATUS "Nix toolchain C compiler : ${CMAKE_C_COMPILER}")
message(STATUS "Nix toolchain ASM compiler : ${CMAKE_ASM_COMPILER}")
message(STATUS "Recommended generator from flake.nix : Ninja")
message(STATUS "C23 enabled : C standard = C${CMAKE_C_STANDARD}, extensions = ${CMAKE_C_EXTENSIONS}")
message(STATUS "compile_commands.json export : ${CMAKE_EXPORT_COMPILE_COMMANDS}")
message(STATUS "Application source root : ${SRC_DIR}")
message(STATUS "Optional support source root : ${LIB_DIR}")
message(STATUS "Linker script : ${LINKER_SCRIPT}")
message(STATUS "Target CPU : ${TARGET_CPU}")
message(STATUS "Target FPU : ${TARGET_FPU}")
message(STATUS "Target float ABI : ${TARGET_FLOAT_ABI}")
message(STATUS "Target platform definitions : ${TARGET_PLATFORM_DEFINITIONS}")

# 当前默认编译目标按 STM32F4 / Cortex-M4 配置，同时保留可覆盖能力。
set(MCU_FLAGS
    -mcpu=${TARGET_CPU}
    -mthumb
)

if(TARGET_FPU)
    list(APPEND MCU_FLAGS -mfpu=${TARGET_FPU})
endif()

if(TARGET_FLOAT_ABI)
    list(APPEND MCU_FLAGS -mfloat-abi=${TARGET_FLOAT_ABI})
endif()

# 这些选项只给 C 源码使用：
# -Os：优先缩小代码体积
# -g：保留调试信息
# -ffreestanding：告诉编译器这是裸机环境，不是假定存在宿主操作系统
# -ffunction-sections/-fdata-sections：把函数和数据拆段，方便链接时做垃圾回收
set(COMMON_COMPILE_OPTIONS
    ${MCU_FLAGS}
    -Os
    -g
    -Wall
    -Wextra
    -ffreestanding
    -ffunction-sections
    -fdata-sections
)

# 递归收集目录树中的 C/ASM 源文件，避免维护不存在的固定子目录列表。
function(collect_tree_sources out_var)
    set(result "")

    foreach(dir IN LISTS ARGN)
        if(IS_DIRECTORY "${dir}")
            file(GLOB_RECURSE dir_sources CONFIGURE_DEPENDS
                "${dir}/*.c"
                "${dir}/*.s"
                "${dir}/*.S"
                "${dir}/*.asm"
            )
            list(APPEND result ${dir_sources})
        endif()
    endforeach()

    list(REMOVE_DUPLICATES result)
    list(SORT result)
    set(${out_var} "${result}" PARENT_SCOPE)
endfunction()

# 自动补齐包含头文件的目录，让 src/ 下新增的头文件不必再手工维护 include path。
function(collect_tree_include_dirs out_var)
    set(result "")

    foreach(dir IN LISTS ARGN)
        if(IS_DIRECTORY "${dir}")
            list(APPEND result "${dir}")

            file(GLOB_RECURSE dir_headers CONFIGURE_DEPENDS
                "${dir}/*.h"
                "${dir}/*.hpp"
            )
            foreach(path IN LISTS dir_headers)
                get_filename_component(parent_dir "${path}" DIRECTORY)
                list(APPEND result "${parent_dir}")
            endforeach()

            file(GLOB_RECURSE dir_sources CONFIGURE_DEPENDS
                "${dir}/*.c"
                "${dir}/*.s"
                "${dir}/*.S"
                "${dir}/*.asm"
            )
            foreach(path IN LISTS dir_sources)
                get_filename_component(parent_dir "${path}" DIRECTORY)
                list(APPEND result "${parent_dir}")
            endforeach()
        endif()
    endforeach()

    list(REMOVE_DUPLICATES result)
    list(SORT result)
    set(${out_var} "${result}" PARENT_SCOPE)
endfunction()

if(NOT IS_DIRECTORY "${SRC_DIR}")
    message(FATAL_ERROR
        "The src/ directory does not exist at ${SRC_DIR}. "
        "Create src/ and place user source files there."
    )
endif()

collect_tree_sources(APP_SOURCES "${SRC_DIR}")

set(SUPPORT_SOURCE_ROOTS "")
if(IS_DIRECTORY "${LIB_DIR}")
    list(APPEND SUPPORT_SOURCE_ROOTS "${LIB_DIR}")
endif()
collect_tree_sources(SUPPORT_SOURCES ${SUPPORT_SOURCE_ROOTS})

# 用户代码统一要求写在 src/ 下；如果没有找到任何应用源码，就在配置阶段直接报错。
if(NOT APP_SOURCES)
    message(FATAL_ERROR
        "No application source files were found under ${SRC_DIR}. "
        "Add at least one .c file, typically src/main.c."
    )
endif()

if(NOT EXISTS "${LINKER_SCRIPT}")
    message(FATAL_ERROR
        "The linker script was not found: ${LINKER_SCRIPT}. "
        "Add project/linker.ld or pass -DLINKER_SCRIPT=/path/to/your.ld when configuring."
    )
endif()

set(PROJECT_SOURCES
    ${SUPPORT_SOURCES}
    ${APP_SOURCES}
)

collect_tree_include_dirs(PROJECT_INCLUDE_DIRS "${SRC_DIR}" ${SUPPORT_SOURCE_ROOTS})

# 生成最终固件目标：把支持代码与应用代码一起链接成一个 ELF。
add_executable(null_proj
    ${PROJECT_SOURCES}
)

# 这里集中设置固件目标的属性：
# - OUTPUT_NAME/SUFFIX：控制输出文件名为 null_proj.elf
# - LINK_DEPENDS：链接脚本改动后自动触发重新链接
# - C_STANDARD 等：再次在目标级别明确要求 C23
set_target_properties(null_proj PROPERTIES
    OUTPUT_NAME "null_proj"
    SUFFIX ".elf"
    LINK_DEPENDS "${LINKER_SCRIPT}"
    C_STANDARD 23
    C_STANDARD_REQUIRED ON
    C_EXTENSIONS OFF
)

# 目标平台宏改成可配置列表，供设备头文件和条件编译按需使用。
if(TARGET_PLATFORM_DEFINITIONS)
    target_compile_definitions(null_proj PRIVATE ${TARGET_PLATFORM_DEFINITIONS})
endif()

# 为编译器补充头文件搜索路径。
target_include_directories(null_proj PRIVATE
    ${PROJECT_INCLUDE_DIRS}
)

# 这里用了 CMake 的生成器表达式：
# - $<$<COMPILE_LANGUAGE:C>:...>   表示后面的选项只作用于 C 源文件
# - $<$<COMPILE_LANGUAGE:ASM>:...> 表示后面的选项只作用于汇编源文件
target_compile_options(null_proj PRIVATE
    $<$<COMPILE_LANGUAGE:C>:${COMMON_COMPILE_OPTIONS}>
    $<$<COMPILE_LANGUAGE:ASM>:${MCU_FLAGS}>
)

# 统一约定构建产物的路径与名称。
set(MAP_FILE "${CMAKE_BINARY_DIR}/null_proj.map")
set(BIN_FILE "${CMAKE_BINARY_DIR}/null_proj.bin")
set(HEX_FILE "${CMAKE_BINARY_DIR}/null_proj.hex")

# 链接阶段的关键参数说明：
# -T<ldscript>        指定当前目标平台的链接脚本
# -nostartfiles       不使用宿主平台默认启动文件，改用项目自己的启动流程
# --specs=nosys.specs 使用裸机环境的最小 syscall 桩，避免依赖宿主系统
# --gc-sections       配合前面的拆段选项，去掉没有被引用的代码和数据
# -Map                额外生成 map 文件，方便分析段布局和符号分布
target_link_options(null_proj PRIVATE
    ${MCU_FLAGS}
    -T${LINKER_SCRIPT}
    -nostartfiles
    --specs=nosys.specs
    -Wl,--gc-sections
    -Wl,-Map,${MAP_FILE}
)

# 构建完成后，把 ELF 再转换成常见的烧录文件格式：
# - binary：纯裸二进制
# - ihex：Intel HEX 格式
# 同时打印 size，快速查看镜像体积。
add_custom_command(TARGET null_proj POST_BUILD
    COMMAND "${CMAKE_OBJCOPY}" -O binary "$<TARGET_FILE:null_proj>" "${BIN_FILE}"
    COMMAND "${CMAKE_OBJCOPY}" -O ihex "$<TARGET_FILE:null_proj>" "${HEX_FILE}"
    COMMAND "${CMAKE_SIZE}" "$<TARGET_FILE:null_proj>"
    COMMENT "Generating binary, hex, and size reports"
)
