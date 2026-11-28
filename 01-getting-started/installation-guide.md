# DSH 安装指南

> 本指南的主路径面向 **DeepSeek Harness 官方 CLI（`@deepseek-ai/dsh`）**。核验日期：2026-11-28。DSH 仍处于 Developer Preview，官方明确提示可能发生兼容性破坏性变更；安装前应重新核对所选版本的官方说明。

## 1. 官方来源

- 官方源码仓库：[deepseek-ai/deepseek-harness](https://github.com/DeepSeek-ai/deepseek-harness)
- 官方文档站：[DeepSeek Harness Documentation](https://deepseek-harness.github.io/deepseek-harness/)
- 官方 README：[Run](https://github.com/DeepSeek-ai/deepseek-harness#run)
- 官方安全说明：[SAFETY.zh.md](https://github.com/DeepSeek-ai/deepseek-harness/blob/master/SAFETY.zh.md)
- CLI 说明：[apps/cli/README.md](https://github.com/DeepSeek-ai/deepseek-harness/blob/master/apps/cli/README.md)

只从官方仓库、官方文档或官方发布渠道进入。注意区分 DeepSeek Harness 本体与社区维护的 Desktop 封装、第三方插件市场或二次打包程序；它们不是同一个发行物。

## 2. 安装前准备

### CLI 方式

官方 README 当前提供 npm 零安装启动入口：

```powershell
node --version
npm --version
```

先检查本机 Node.js 与 npm 是否可用。具体 Node.js 版本要求应以准备使用的 **npm 发布版本**及其依赖声明为准；不要把源码仓库根目录的开发环境要求直接当成所有 npm 发行版的最低要求。

建议先创建独立的测试工作区，并在该目录启动 DSH：

```powershell
New-Item -ItemType Directory -Force .\dsh-workbench
Set-Location .\dsh-workbench
```

### 权限与数据准备

- 使用普通用户权限；只有官方步骤明确要求时才考虑提升权限。
- 不要把整个用户目录、系统盘或含私人资料的目录作为初始工作区。
- 已有 DSH 环境时，先记录版本、数据目录、Profile 和 Workspace；不要覆盖或清理未知目录。
- 阅读官方安全说明。Harness 可以执行模型生成的命令、加载第三方插件，并访问被授予的文件、网络、进程和凭据；沙箱和审批机制不能视为绝对隔离保证。

## 3. 首次启动（CLI）

在刚才创建的测试工作区内执行：

```powershell
npx @deepseek-ai/dsh web
```

这是官方 README 当前列出的 npm 启动方式。默认情况下，Web UI 在本机启动，默认地址为 `http://127.0.0.1:3080`；实际启动时以终端输出的 URL 为准。

首次启动后：

1. 在 Web UI 中打开 **Settings → Models**，配置你有权使用的模型服务凭据。
2. 选择 **Choose workspace**，添加刚才创建的测试目录。
3. 创建一个 Session，先执行只读检查任务。
4. 确认工作区、模型和权限策略符合预期后，再逐步尝试文件写入或其他能力。

不要把 API Key 写入 Git 仓库、共享文档或截图。凭据配置方式应以当前版本的官方模型配置指南为准。

## 4. 可选：从源码运行

仅适合希望参与开发或需要研究源码的用户，不是普通使用者的首选路径。官方仓库当前 README 给出的流程：

```powershell
git clone https://github.com/DeepSeek-ai/deepseek-harness.git
Set-Location .\deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

源码分支的 Node.js / pnpm 版本要求会随开发版本变化。当前仓库根目录的 `package.json` 声明了 Node.js `^24.22.3 || >=26.13.1`，这属于**当前源码树的开发环境声明**，不应未经核对就套用到其他发布版本。

## 5. 完成后核验

- [ ] DSH 能启动，终端输出没有未处理的启动错误。
- [ ] 已记录实际运行版本与启动方式。
- [ ] Web UI 能打开，模型配置状态明确。
- [ ] 已选择专门的测试 Workspace。
- [ ] 只读任务能正确读取该工作区。
- [ ] 未授权的写入、删除、安装和外部访问没有发生。
- [ ] 对插件、Skill、MCP、命令执行和文件访问权限有基本认识。

## 6. 桌面发行版说明

如果使用的是 DSH Desktop 安装包，而不是 npm CLI，请严格跟随该 Desktop **对应发行版本**的官方安装、更新、备份和恢复说明。不要把 CLI 的 Node.js、命令行和 Profile 步骤机械套用到桌面安装器；不同 Desktop 封装的版本、数据目录和运行时管理方式可能不同。

## 7. 不要这样做

- 不从不明网盘、二次打包站点或聊天附件安装可执行文件。
- 不批量安装来源不明的插件或 Skill。
- 不导入他人的全局配置、凭据或运行数据库。
- 不授予整个磁盘的读写权限。
- 不直接运行未经审查的安装脚本。
- 不把“安装成功”写成“所有功能已验证”。

实测结果填写到 [环境报告模板](../05-templates/environment-report.md)。具体版本、命令和 UI 位置以当前官方发布说明为准。
