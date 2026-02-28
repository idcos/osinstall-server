# cloudboot-v2

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![GitHub stars](https://img.shields.io/github/stars/darrentangdt/cloudboot-v2.svg?style=social)](https://github.com/darrentangdt/cloudboot-v2)

cloudboot-v2 是云开机/自动部署系统的活跃维护分支，基于原 idcos 团队的开源项目整合而成。本项目旨在提供一套完整的裸金属服务器自动部署解决方案。

## 📋 目录结构

本项目采用 Monorepo 管理方式，所有组件统一存放在一个仓库中：

cloudboot-v2/
├── server/ # 🔧 核心后端服务 (来自 osinstall-server)
├── webui/ # 🎨 前端界面 (来自 osinstall-ui)
├── docs/ # 📚 项目文档 (来自 osinstall-doc)
├── hardware/ # 💻 硬件检测/配置工具包 (来自 osinstall-hardware)
├── deploy/ # 🚀 部署脚本和工具 (来自 osinstall-deploy)
└── ... # 其他根目录配置文件



## 🧩 组件说明

### server/ - 后端服务
cloudboot 的核心后端，提供：
- RESTful API 接口
- 任务调度引擎
- 操作系统发行版管理
- DHCP/TFTP/HTTP 服务集成
- IPMI 硬件管理接口

[进入 server 目录](server/README.md)

### webui/ - 前端界面
基于 Ember.js 构建的管理控制台，提供：
- 直观的仪表盘
- 裸金属服务器生命周期管理
- 部署任务监控
- 硬件资产可视化

[进入 webui 目录](webui/README.md)

### docs/ - 项目文档
完整的项目文档，包括：
- 部署架构指南
- API 接口文档
- 硬件兼容性列表
- 最佳实践案例

[进入 docs 目录](docs/README.md)

### hardware/ - 硬件工具包
硬件层工具集，提供：
- RAID 卡配置工具
- 固件升级工具
- 硬件信息采集
- 带外管理工具封装

[进入 hardware 目录](hardware/README.md)

### deploy/ - 部署工具
一键部署相关脚本和配置：
- Docker Compose 部署模板
- Kubernetes Helm Charts
- 离线安装包制作工具
- 配置文件示例

[进入 deploy 目录](deploy/README.md)

## 🚀 快速开始

### 前置要求
- Linux 服务器（推荐 CentOS 7+ / Ubuntu 18.04+）
- MySQL 5.7+
- Redis 4.0+
- Node.js 12+ (仅前端构建需要)
- Go 1.16+ (仅后端编译需要)

### 使用 Docker Compose 快速部署（推荐）

```bash
# 克隆仓库
git clone https://github.com/darrentangdt/cloudboot-v2.git
cd cloudboot-v2

# 进入 deploy 目录
cd deploy/docker-compose

# 修改配置（按需编辑 .env 文件）
cp .env.example .env
vim .env

# 启动服务
docker-compose up -d

# 查看日志
docker-compose logs -f


源码编译安装
编译后端
bash
cd server
make build
./bin/cloudboot -c conf/config.toml
构建前端
bash
cd webui
npm install
npm run build
# 构建产物在 dist/ 目录
📖 详细文档
请参考 docs/ 目录下的完整文档：

安装指南

配置说明

API 文档

硬件支持列表

常见问题

🤝 贡献指南
欢迎贡献代码、报告问题或改进文档！

Fork 本仓库

创建您的特性分支 (git checkout -b feature/amazing-feature)

提交您的更改 (git commit -m 'feat: add some amazing feature')

推送到分支 (git push origin feature/amazing-feature)

打开一个 Pull Request

开发环境设置
bash
# 克隆仓库
git clone https://github.com/darrentangdt/cloudboot-v2.git
cd cloudboot-v2

# 安装 pre-commit 钩子
pip install pre-commit
pre-commit install

# 各组件有独立的开发指南，请参考对应目录的 README
📝 许可证
本项目采用 GNU General Public License v3.0 开源协议。

您可以自由使用、修改和分发本软件

任何衍生产品必须同样采用 GPL-3.0 协议开源

必须保留原始版权声明

完整的许可证文本请参见 LICENSE 文件。

✨ 致谢
感谢原 idcos 团队的开源贡献，本项目基于以下仓库整合而成：

osinstall-server - 核心后端

osinstall-ui - 前端界面

osinstall-doc - 项目文档

osinstall-hardware - 硬件工具包

osinstall-deploy - 部署工具

📬 联系方式
项目主页: https://github.com/darrentangdt/cloudboot-v2
