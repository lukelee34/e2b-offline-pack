# E2B Embed 离线部署包 (E2B Offline Pack)

本仓库提供基于官方 [E2B Embed (`e2b-dev/runtime`)](https://github.com) 构建的离线部署包，用于在无公网的 Linux 环境下一键部署 Firecracker 微虚拟机沙箱运行环境。

---

## 📦 离线包内容与环境要求

* **包含组件**：Docker 镜像包、Firecracker 宿主机组件、Python SDK 离线 wheel 包以及部署脚本。
* **环境要求**：支持 KVM 的 Linux x86_64 操作系统，并预装 Docker Engine、Docker Compose 及基础命令行工具。

---

## 🚀 快速开始

1. **解压与安装**：
   ```bash
   mkdir -p ~/e2b && tar -xf e2b-embed-offline-*.tar -C ~/e2b
   cd ~/e2b && ./install.sh
   docker compose up -d --wait
   ```
2. **安装 SDK 并连接**：
   离线安装 Python SDK 并将环境变量指向本地沙箱集群即可使用。完整部署细节与组件说明请参考 [GitHub](https://github.com)。
