# Slinky

- 这是基于 Slinky 在运行时表现所做的一次高度精确的重建。不过，其中不包含原版 Slinky 中不存在的任何 AI 生成内容。
- 感谢 Skid Solutions 团队！

## 如何构建？

### 前置条件

- **LLVM** —— 需将 `clang-cl`、`lld-link`、`llvm-rc` 和 `llvm-mt` 加入 `PATH`
- **CMake** 3.20 或更高版本
- **Ninja**

### 1. 配置

```powershell
cmake -S . -B build -G Ninja `
  -DCMAKE_TOOLCHAIN_FILE=cmake/toolchain-windows-clang-cl.cmake
```

如果 Ninja 不在 `PATH` 中，请追加
`-DCMAKE_MAKE_PROGRAM=C:/path/to/ninja.exe`。

### 2. 构建

```powershell
cmake --build build
```

### 或使用构建脚本

`build.ps1` 会查找工具链、构建 DLL、构建注入器，并把
`Slinky.exe` 复制到 `dist\` 目录：

---

## 项目结构

```
src/engine/         hooks、JNI/JVMTI、GUI、模块管理器、数学库、共享服务
src/logic/          各模块的行为实现（.cpp）及其描述符回调 / 设置页面（.h）
src/platform/       Windows 层、GL 加载器、NanoVG 集成
src/data/           数据表（字体、字符串、描述符）——链接所必需
include/slinky/     公开头文件
injector/           终端加载器与 DLL 注入器
third_party/        NanoVG 与 GL 头文件
```

## 法律声明与免责声明

- **隶属关系：** 本项目为独立开发，**并非官方 SLINKY 产品**，未经原作者认可或与其存在关联，也与 Mojang 或 Zelix Pty Ltd 无任何隶属关系。
- **素材与代码：** `src/data` 中的数据表为客户端自有的数据，是链接所必需的；所有第三方素材与代码归各自所有者所有。
- **用途：** 用于研究与留存。使用风险自负。
