# 编译与运行 (Build & Run)

UMDos 的设计理念是"开箱即用"，不依赖庞大臃肿的 IDE。你只需要一个终端即可完成从源码到镜像的全过程。

## 1. 环境依赖

在编译之前，请确保你的系统（推荐 Linux / macOS / WSL）已安装以下工具：
*   `NASM` (版本 2.16+，用于汇编)
*   `Python` (版本 3.10+，用于构建脚本和镜像打包)
*   `ziglang` (提供跨平台的 `zig cc` 编译器，用于 64 位 C 内核开发)
*   `pip install pycdlib` (用于生成 ISO)
*   系统中文字体（用于渲染中文点阵，默认读取 Windows 的 `msyh.ttc`，Linux 用户可替换为 `wqy-microhei.ttc`）

## 2. 编译 UMDos

打开终端，进入源码根目录，执行一键构建脚本：
```bash
python build.py