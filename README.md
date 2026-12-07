
# E2B Offline Pack

**Pre-built offline deployment bundles for [E2B Embed](https://github.com/e2b-dev/runtime).**

Having trouble downloading E2B Docker images, Firecracker binaries, or kernel artifacts due to network restrictions?

This project provides ready-to-use offline bundles containing the essential components required to deploy E2B Embed on Linux servers. Download once, transfer to your server, and deploy without manually fetching each dependency.

[![Weekly Build](https://github.com/lukelee34/e2b-offline-pack/actions/workflows/pack-images.yml/badge.svg)](https://github.com/lukelee34/e2b-offline-pack/actions/workflows/pack-images.yml)
[![Latest Release](https://img.shields.io/github/v/release/lukelee34/e2b-offline-pack)](https://github.com/lukelee34/e2b-offline-pack/releases/latest)
[![License](https://img.shields.io/github/license/lukelee34/e2b-offline-pack)](LICENSE)

## 📥 Download

**Download the latest E2B offline deployment bundle:**

### [⬇️ Download Latest Release](https://github.com/lukelee34/e2b-offline-pack/releases/latest)

Each release contains a complete offline bundle, including:

- Docker images required by E2B Embed
- Firecracker hypervisor binaries
- Linux kernel and host runtime artifacts
- Python E2B SDK offline packages
- Docker Compose configuration
- Installation script

No need to manually download Docker images or individual E2B runtime artifacts.

> **Tip:** Download the `.tar` archive from the latest GitHub Release. You can download it on a machine with internet access and transfer it to your target Linux server.

## 📦 What's Included

| Component | Description |
|---|---|
| `e2b-images.tar.gz` | Pre-pulled Docker images required by E2B Embed, including Ubuntu 22.04 |
| `fc-host-files.tar.gz` | Firecracker, Linux kernel, envd, busybox, orchestrator and related host artifacts |
| `wheels/` | Offline Python E2B SDK packages |
| `compose.yaml` | E2B Embed Docker Compose configuration |
| `.env` | Upstream environment configuration |
| `install.sh` | Automated offline installation script |
| `VERSION.txt` | Upstream runtime version and build information |

## 🚀 Quick Start

### 1. Download the bundle

Visit [GitHub Releases](https://github.com/lukelee34/e2b-offline-pack/releases/latest) and download the latest `.tar` archive.

### 2. Transfer and extract

Transfer the downloaded archive to your Linux server, then run:

```bash
mkdir -p ~/e2b

tar -xf e2b-embed-offline-*.tar -C ~/e2b

cd ~/e2b
```

### 3. Install offline components

```bash
chmod +x install.sh
./install.sh
```

The installation script will:

- Load the pre-packaged Docker images.
- Extract Firecracker and kernel artifacts to the host filesystem.
- Check required host dependencies.

### 4. Start E2B Embed

```bash
docker compose up -d --wait
```

Your E2B Embed services should now be running.

## 🖥️ System Requirements

The offline bundle is intended for Linux servers with the following environment:

- **Architecture:** Linux x86_64 (AMD64).
- **Virtualization:** KVM support enabled.
- **Container Runtime:** Docker Engine and Docker Compose.
- **Network:** Internet access is not required for loading the bundled images and artifacts. However, your deployment may still need network access for application-specific operations.

Required host tools:

- `docker`
- `iptables`
- `rsync`
- `ip`
- `mkfs.ext4`

**Note:** Hardware virtualization and `/dev/kvm` access are required to run Firecracker microVMs.

## 🔄 Automatic Builds

This repository automatically builds new offline bundles from the upstream [e2b-dev/runtime](https://github.com/e2b-dev/runtime) repository.

- **Build frequency:** Weekly (Sunday).
- **Upstream branch:** `main`.
- **Release:** Automatically published to GitHub Releases.
- **Manual build:** Also supported through GitHub Actions.

Each release includes upstream commit information in `VERSION.txt`, allowing you to identify the exact source version used to build the bundle.

Check [GitHub Actions](https://github.com/lukelee34/e2b-offline-pack/actions) for build history and status.

## 🔐 Verify Downloads

Each release provides a `SHA256SUMS.txt` file.

Verify your downloaded archive:

```bash
sha256sum -c SHA256SUMS.txt
```

Make sure the archive is in the same directory as `SHA256SUMS.txt` before running the command.

## ❓ FAQ

### Why use this project instead of downloading E2B directly?

Some networks have difficulty accessing Docker registries or downloading large upstream artifacts.

This project pre-packages the required components into a single downloadable archive, making it easier to deploy E2B Embed in restricted network environments.

### Does this project require an internet connection?

No internet connection is required to load the bundled Docker images and host artifacts.

However, external application dependencies or services used by your deployment may still require network access.

### Is this an official E2B project?

No. This is a community-maintained packaging project based on the open-source [E2B Runtime](https://github.com/e2b-dev/runtime).

It is not affiliated with, endorsed by, or maintained by E2B.

### How can I get the latest version?

Visit [Releases](https://github.com/lukelee34/e2b-offline-pack/releases/latest) to download the newest available bundle.

## 🇨🇳 中文说明

本项目基于官方开源 [E2B Embed](https://github.com/e2b-dev/runtime)，提供预先构建的离线部署包。

如果你在国内或其他网络受限环境中，遇到以下问题：

- 无法正常拉取 E2B 所需 Docker 镜像。
- 无法下载 Firecracker 二进制文件。
- 无法下载 Linux Kernel 和相关运行组件。
- 手动部署 E2B Embed 需要下载大量依赖。

可以直接从本项目的 GitHub Releases 下载完整离线部署包。

**使用方式：**

1. 下载 [最新离线部署包](https://github.com/lukelee34/e2b-offline-pack/releases/latest)。
2. 将 `.tar` 文件传输到 Linux x86_64 服务器。
3. 解压并运行 `./install.sh`。
4. 执行 `docker compose up -d --wait`。

本项目每周自动同步上游 E2B Runtime 并构建新的离线包。

## ⭐ Support

If this project helps you deploy E2B Embed in a network-restricted environment, please consider giving this repository a ⭐ Star.

If you encounter any issues, feel free to open a [GitHub Issue](https://github.com/lukelee34/e2b-offline-pack/issues).

---

**Disclaimer:** E2B is a trademark of its respective owner. This project is an independent community effort and is not an official E2B distribution.
