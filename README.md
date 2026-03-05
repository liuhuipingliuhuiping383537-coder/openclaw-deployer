README.md# OpenClaw Deployer Skill

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)
[![Star on GitHub](https://img.shields.io/github/stars/liuhuipingliuhuiping383537-coder/openclaw-deployer.svg?style=social)](https://github.com/liuhuipingliuhuiping383537-coder/openclaw-deployer/stargazers)

**一个经过实战检验的 Manus 技能包，旨在帮助你轻松、高效地部署和维护 OpenClaw 实例。**

这个技能包沉淀了从零到一在 Railway、火山引擎等多个平台部署 OpenClaw 的完整经验，帮你避开所有已知的坑，包括：

- 🤯 **内存不足（OOM）崩溃**：如何选择正确的云服务器规格（告别 Railway 1GB 内存陷阱）。
- 😡 **502 Bad Gateway 错误**：一键解决因 `bind: loopback` 导致的负载均衡器访问失败问题。
- 🤔 **技能不加载**：定位并修复因目录错误、格式问题导致的自定义技能无法识别问题。
- 💰 **成本优化**：提供火山引擎等高性价比平台的选择和计费方式对比，帮你用最低成本稳定运行 OpenClaw。

---

## 🚀 如何使用

将此技能包安装到你的 Manus AI，即可让 AI 自动为你完成 OpenClaw 的部署、迁移和故障排查。

### 方式一：通过 GitHub 仓库地址（推荐）

直接向你的 Manus 发送以下消息：

```
请使用这个技能包帮我部署 OpenClaw：https://github.com/liuhuipingliuhuiping383537-coder/openclaw-deployer
```

Manus 会自动识别并安装此技能。

### 方式二：通过 `.skill` 文件

1.  从本仓库下载 `openclaw-deployer.skill` 文件（如果仓库中没有，可以向作者索取）。
2.  将 `.skill` 文件直接拖入或粘贴到 Manus 对话框中发送。
3.  在弹出的卡片中点击 "Add to My Skills" 即可安装。

## 📖 技能包内容

- **`SKILL.md`**: 核心技能文件，包含了完整的部署流程、故障排查指南和最佳实践。
- **`templates/docker-compose.yml`**: 一个开箱即用的 `docker-compose` 配置模板，适用于任何支持 Docker 的环境。
- **`templates/openclaw.json`**: 预先配置好的 `openclaw.json` 文件，已将 `bind` 设置为 `lan`，从根源上解决 502 错误。

## 🤝 贡献

欢迎通过 Pull Request 或 Issue 提出改进建议，分享你在部署 OpenClaw 时遇到的新问题和解决方案。

## 📄 许可证

本项目采用 [MIT 许可证](https://choosealicense.com/licenses/mit/)。
