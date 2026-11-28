# DSH Basic Workbench Kit

面向个人学习、研究与日常工作的 DSH 基础工作台入门包。提供安装与首次启动指引、通用 AGENTS 模板、Workspace 结构建议、能力登记方法、实践经验和可选领域扩展。

**定位：可理解、可检查、可逐步扩展的起点；不是“一键安装所有工具”的脚本，也不是某个个人系统的完整复制品。**

## 快速开始

## 只做一件事：复制 Prompt，发给 DSH

打开 [DSH-ONE-PROMPT.md](DSH-ONE-PROMPT.md)，复制里面的完整 Prompt，粘贴发送给已经启动的 DSH。

**剩下的交给 DSH：** 它会尝试自行下载本仓库、读取指南、检查环境并初始化工作台。你不需要手动下载仓库，也不需要自己在 DSH 中打开目录或寻找其他文档。

> 前提：仓库对你可访问，且 DSH 具备网络访问和文件/终端操作能力。若缺少能力，DSH 会明确说明阻塞点。

1. [安装指南](01-getting-started/installation-guide.md)
2. [首次启动](01-getting-started/first-launch.md)
3. [环境检查](01-getting-started/environment-check.md)
4. [首次运行清单](02-workbench-baseline/first-run-checklist.md)
5. [Workspace 结构](02-workbench-baseline/workspace-layout.md)
6. [通用 AGENTS 模板](02-workbench-baseline/AGENTS.template.md)

## 官方 DSH 来源

- [DeepSeek Harness 官方源码仓库](https://github.com/DeepSeek-ai/deepseek-harness)
- [DeepSeek Harness 官方文档](https://deepseek-harness.github.io/deepseek-harness/)
- [官方安全说明](https://github.com/DeepSeek-ai/deepseek-harness/blob/master/SAFETY.zh.md)

DSH 当前处于 Developer Preview。安装前请阅读官方安全说明，并按实际使用的发行版本核对运行环境要求。

## 目录

| 目录 | 内容 |
|---|---|
| 01-getting-started | 安装、首次启动、环境检查 |
| 02-workbench-baseline | Agent 规则、Workspace、能力清单 |
| 03-practical-experience | 通用实践经验 |
| 04-extensions | 按需选择的领域扩展 |
| 05-templates | 环境、能力、项目和验收模板 |
| 06-reference | 组件来源、许可证与术语 |

## 使用原则

- 先跑通基础工作台，再增加能力。
- Plugin、Skill、MCP、软件依赖和云服务分别识别，不要混称为“插件”。
- 按需启用、最小权限；先审查来源、许可和数据流，再安装。
- 先检查，再修改；批量操作前明确范围。
- Agent 自报完成不等于交付物已验证，更不等于业务验收。
- 不提交密钥、个人路径、私人数据、运行数据库或未经审查的业务材料。

当前为 **V0.1 初始基线**。具体安装入口、命令、界面和能力兼容性可能随 DSH 版本变化。未在对应版本和环境中实际验证的内容，均标记为“待验证”。

本仓库原创内容采用 MIT License，详见 [LICENSE](LICENSE)。第三方组件仍受各自许可证与服务条款约束。
