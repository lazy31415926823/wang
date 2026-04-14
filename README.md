# nix-workspace-template

这是一个面向嵌入式 MCU 开发的 Nix 工具链模板工程，当前目标是提供统一的 `nix develop + CMake + VS Code task/debug` 开发入口。

## Windows 用户应该做什么




## 当前状态

当前仓库已经具备以下基础能力：

- 提供基于 `flake.nix` 的开发环境，包含 `cmake`、`ninja`、`arm-none-eabi-gcc`、`openocd`、`clangd`、`cargo` 等工具。
- 当前 MCU 侧默认基线按 `STM32F4` 族准备，具体以 `STM32F407/417` 这一档为参考：
  - `Arm Cortex-M4`
  - `168 MHz`
  - `512 KB` 到 `1 MB Flash`
- `project/CMakeLists.txt` 已改为通用模板：
  - 用户代码统一放在 `src/`
  - `src/` 下的 `.c/.s/.S/.asm` 会递归纳入编译
  - `src/` 下的头文件目录会自动加入 include path
  - `Libraries/` 作为可选支持代码目录，会按实际存在内容递归收集
  - C 语言标准固定为 `C23`
  - 默认 CPU/FPU 基线为 `cortex-m4 + fpv4-sp-d16 + hard-float`
  - 默认芯片宏为 `STM32F407xx`，也可以通过 `TARGET_PLATFORM_DEFINITIONS` 覆盖
  - 链接脚本为 `LINKER_SCRIPT`
- **VS Code 已提供中文 task**：
  - `进入 Nix 开发环境`
  - `CMake 配置`
  - `CMake 构建`
  - `调试前构建`
  - `烧录固件`
  - `清理构建产物`

## 当前使用的工具链版本

以下版本来自当前仓库在 `nix develop` 环境中的实际输出，后续如果更新 `flake.lock`，版本也会随之变化。

| 工具 | 当前版本 | 用途 |
| --- | --- | --- |
| `cmake` | `4.1.2` | 负责配置工程、生成 Ninja 构建文件，并驱动整个 C/C++ 构建流程 |
| `ninja` | `1.13.2` | 作为默认构建后端，执行由 CMake 生成的实际编译和链接任务 |
| `clang` | `21.1.8` | 主要用于 `clangd` 代码分析、补全、跳转，以及本地语法检查 |
| `arm-none-eabi-gcc` | `15.2.1` | 面向裸机 ARM 目标的交叉编译器，负责生成 MCU 固件 |
| `openocd` | `0.12.0` | 用于连接调试器、烧录固件，并配合 GDB 进行片上调试 |
| `cargo` | `1.94.0` | Rust 工程的构建与包管理入口，适用于后续混合 Rust 开发 |
| `rustc` | `1.94.0` | Rust 编译器本体，负责把 Rust 源码编译成目标产物 |
| `rust-analyzer` | `2026-03-16` | 为编辑器提供 Rust 的语义分析、补全、跳转和诊断 |
| `rustfmt` | `1.8.0` | 用于统一 Rust 代码格式 |
| `clippy` | `0.1.94` | 用于检查 Rust 代码中的潜在问题和风格改进项 |
| `rustup` | `1.28.2` | Rust 工具链管理器，当前环境里主要作为补充工具保留 |

说明：

- `arm-none-eabi-gcc` 对应 `Arm GNU Toolchain 15.2.Rel1`
- 当前 `flake.nix` 中没有启用 `cbindgen`，因此进入 dev shell 后会显示 `not-found`
- 当前是 Nix 提供 `rustc/cargo`，不是由 `rustup` 接管活动工具链，所以 `rustup` 显示 `No rustc is currently active` 属于预期现象
- 当前支持 `C`/`C++`/`Rust` 混合开发，~~前提是你会使用Rust~~。

## 首次使用

~~首先，你需要安装Visual Studio Code~~

安装以下 VS Code 插件：

- `clangd` （C/C++ 语法检查）
- `CMake Tools`（CMake 配置和构建）
- `Cortex-Debug`（片上调试）
- `Tasks` （VS Code 任务系统 **这个必须装**）
- `Doxygen Documentation Generator`（可选的代码注释工具）



如果你第一次打开仓库，建议按下面顺序准备：

1. 先让 `flake.nix` 和 `flake.lock` 进入 Git 索引：

```bash
git add flake.nix flake.lock
```

这是因为当前所有 `.vscode/nix-*` 包装脚本本质上都会执行 `nix develop`，而 `nix develop` 在 Git 仓库里默认只读取已跟踪的 flake 文件。

2. 添加最小用户代码，例如：

```c
/* src/main.c */
int main(void)
{
    for (;;) {
    }
}
```

3. 添加目标平台对应的链接脚本：

```text
project/linker.ld
```

4. 如果需要传入芯片或平台宏，在 CMake 配置时传入：

```bash
-DTARGET_PLATFORM_DEFINITIONS="STM32F407xx;USE_HAL_DRIVER"
```

5. 如果链接脚本不放在默认位置，配置时传入：

```bash
-DLINKER_SCRIPT=/path/to/your.ld
```

6. 如果目标不是默认的 `STM32F4 / Cortex-M4F` 基线，也可以覆盖 CPU/FPU 参数：

```bash
-DTARGET_CPU=cortex-m4
-DTARGET_FPU=fpv4-sp-d16
-DTARGET_FLOAT_ABI=hard
```

## 工程目录

当前模板约定如下：

- `src/`
  - 用户自己的应用代码
- `Libraries/`
  - 可选的通用支持代码或第三方源码
- `project/`
  - CMake 配置、toolchain file、链接脚本等工程级文件
- `.vscode/`
  - VS Code task、调试器入口、Nix 包装脚本

## VS Code 开发说明

当前 task 和调试入口都通过 `.vscode/nix-*` 脚本进入 Nix 环境后再执行工具，因此：

- `CMake 配置` / `CMake 构建` / `烧录固件` 默认都会先进入 `nix develop`
- `调试前构建` 会依赖 `CMake 构建`
- `launch.json` 中的调试配置当前默认按 `STM32F4` 示例准备：
  - `device` 使用 `STM32F407VG` 作为代表型号
  - `configFiles` 使用 `target/stm32f4x.cfg`
  - 如果你要启用寄存器/外设视图，请自行补充匹配目标芯片的 `svdFile`

如果目标设备不是 STM32F4，或者不是 `STM32F407/417` 这一档，我来调整 `.vscode/launch.json` 和对应的 CMake 目标参数。
