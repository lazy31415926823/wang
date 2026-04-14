# nix-workspace-template

这是一个面向嵌入式 MCU 开发的 Nix 工具链模板工程，当前目标是提供统一的 `nix develop + CMake + VS Code task/debug` 开发入口。

## Windows 用户怎么办，~~只有天知道~~

对从零开始的 Windows 用户，使用这个模板最简单的办法就是：

`Windows` -> `WSL2` -> `Ubuntu` -> `Nix` -> `VS Code + WSL` -> 打开本工程


- 不要在纯 `PowerShell` / `CMD` 里直接开发这个模板
- 不要把工程长期放在 `C:\...` 再从 WSL 里走 `/mnt/c/...`
- 正确姿势是：**工具链和源码都放在 WSL 的 Linux 环境里，VS Code 通过 WSL 远程打开**

### 最短上手步骤

1. 在 Windows 上安装 `WSL2 + Ubuntu`

以管理员身份打开 `PowerShell`，执行：

```powershell
wsl --install
```

执行完后重启电脑。  
如果 `wsl --install` 没有真正开始安装，而只是打印帮助信息，可以改用：

```powershell
wsl --install -d Ubuntu
```

如果安装卡在 `0.0%`，可以改用：

```powershell
wsl --install --web-download -d Ubuntu
```

2. 第一次打开 Ubuntu，完成初始化

首次启动 Ubuntu 时，系统会让你创建 Linux 用户名和密码。完成后执行：

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl git xz-utils
```

3. 在 WSL 里安装 Nix

这个模板是 `flake.nix` 驱动的。为了让新手少踩坑，Windows 侧我建议直接使用 **Determinate Nix**，因为它对 `nix develop` / flakes 更省心。

在 Ubuntu 里执行：

```bash
curl --proto '=https' --tlsv1.2 -sSf -L https://install.determinate.systems/nix | sh -s -- install
```

装完后，关闭当前 Ubuntu 窗口，再重新打开一个新终端，然后确认：

```bash
nix --version
```

4. 在 Windows 上安装 VS Code 和插件

建议安装：

- `Visual Studio Code`
- `Remote - WSL`
- `Tasks`
- `clangd`
- `CMake Tools`
- `Cortex-Debug`

安装 VS Code 时，建议勾选 `Add to PATH`。这样你后面可以直接在 Ubuntu 终端里执行：

```bash
code .
```

5. 把工程放到 WSL 的 Linux 文件系统里

推荐路径：

```bash
mkdir -p ~/projects
cd ~/projects
```

然后把仓库放在这里，例如：

```text
/home/<你的用户名>/projects/nix-workspace-template
```

如果你是 `git clone` 仓库，就在 Ubuntu 里 clone；不要先 clone 到 Windows 的 `C:\Users\...` 再从 WSL 去用。

6. 用 VS Code 以 WSL 模式打开工程

进入项目目录后执行：

```bash
code .
```

第一次执行时，VS Code 会自动安装它在 WSL 里需要的组件。  
成功后，你会看到：

- 新的 VS Code 窗口打开
- 左下角出现 `WSL` 标识

看到 `WSL` 标识，才说明你现在真的是在正确环境里工作。

7. 进入模板后怎么开始

仓库打开后，可以先用这些 task：

- `进入 Nix 开发环境`
- `CMake 配置`
- `CMake 构建`

不过当前仓库还是模板骨架，所以如果第一次 `CMake 配置` 报下面这些错，不代表环境没装好：

- `src/` 里还没有你自己的 `.c` 文件
- `project/linker.ld` 还没有提供

也就是说，**环境就绪** 和 **工程内容完整** 是两回事。

### 你们只需要记住的问题

1. `code .` 打开后左下角没有 `WSL`

这说明你还是在 Windows 本地窗口里，不是在 WSL 窗口里。  
这时请用 VS Code 命令面板执行：

- `WSL: Connect to WSL`
- 或 `WSL: Reopen Folder in WSL`

2. `nix develop` 正常，但 `CMake 配置` 失败

这通常不是 Nix 坏了，而是模板还没补齐最小工程内容。你还需要：

- 添加 `src/main.c`
- 添加 `project/linker.ld`

### 参考资料

- Microsoft Learn: [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
- Microsoft Learn: [Use systemd with WSL](https://learn.microsoft.com/en-us/windows/wsl/systemd)
- Microsoft Learn: [Work across Windows and Linux file systems](https://learn.microsoft.com/en-us/windows/wsl/filesystems)
- VS Code: [Developing in WSL](https://code.visualstudio.com/docs/remote/wsl)
- Determinate Systems: [Install Determinate Nix](https://manual.determinate.systems/installation/index.html)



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

先安装 `Visual Studio Code`。如果你是 Windows 用户，建议安装时勾选 `Add to PATH`，这样后面可以直接在 Ubuntu / WSL 终端里执行：

```bash
code .
```

建议安装以下 VS Code 插件：

- `Remote - WSL`（Windows 用户建议安装；通过 WSL 打开工程要用它）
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
