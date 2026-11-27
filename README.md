# TuneWeave 1.0.0-beta.4 · 荷花云仔无 AVX 版

> **专为荷花云仔编译。** 这是面向不支持 AVX 指令集的 Linux x86_64 平台的基线构建。

本仓库归档了 TuneWeave `1.0.0-beta.4` 的 Linux x86_64 基线构建产物及其校验和、构建日志和元数据。这里提供的是预编译二进制，不是源码仓库。构建日志记录了服务端以及网易云音乐、QQ 音乐、咪咕、酷我、酷狗、汽水音乐和哔哩哔哩等平台模块的编译过程；日志并不代表这些平台的在线功能均已验证。

## 快速开始

在 **x86_64 Linux** 中进入本仓库，先校验文件，再尝试查看程序的命令行帮助：

```bash
sha256sum -c SHA256SUMS
chmod +x ./tuneweave-v1.0.0-beta.4-linux-x86_64-baseline
./tuneweave-v1.0.0-beta.4-linux-x86_64-baseline --help
```

校验通过时会显示 `tuneweave-v1.0.0-beta.4-linux-x86_64-baseline: OK`。如果校验失败，请先重新获取产物，不要继续运行。该文件不是 Windows 原生程序；在 Windows 上需使用 x86_64 Linux 环境，例如已安装的 WSL 发行版。命令行帮助未在当前 Windows 环境实测。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `tuneweave-v1.0.0-beta.4-linux-x86_64-baseline` | 为荷花云仔编译的 Linux x86_64 无 AVX 版可执行文件 |
| [`SHA256SUMS`](SHA256SUMS) | 产物的 SHA-256 校验值 |
| [`build.json`](build.json) | 源码修订号、目标架构、构建环境与工具链等元数据 |
| [`build.log`](build.log) | 原始构建与测试日志 |
| [`build.exit`](build.exit) | 构建退出码，本次为 `0` |

## 构建记录与兼容性

- 源码修订：`b9f7a5a33a56eaa208c7ca08c5afe56f57aee657`
- 构建环境：Debian GNU/Linux 13（trixie），glibc 2.41；这是构建环境记录，不是最低运行要求。
- 构建日志显示 `native_cpu_known_vectors` 测试通过；这不等同于在荷花云仔或其他无 AVX 设备上完成运行验证。
- 若启动时提示缺少 `GLIBC_x.y`，可先在与构建环境一致的 Debian 13 x86_64 环境复查。若要复现构建，需要另行取得对应源码及构建脚本；本仓库只保留产物和构建记录。
