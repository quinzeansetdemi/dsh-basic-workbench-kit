# 组件来源登记

## DSH 本体：DeepSeek Harness

| 项目 | 当前登记 |
|---|---|
| 项目 | DeepSeek Harness（`@deepseek-ai/dsh`） |
| 官方源码 | https://github.com/DeepSeek-ai/deepseek-harness |
| 官方文档 | https://deepseek-harness.github.io/deepseek-harness/ |
| 官方 CLI 入口 | `npx @deepseek-ai/dsh web` |
| 项目状态 | Developer Preview；可能存在兼容性破坏性变更 |
| 核验日期 | 2026-11-28 |
| 核验范围 | README、CLI README、Headless README、安全说明、源码包版本元数据 |
| 当前结论 | 官方 npm CLI 启动路径已由源码文档确认；未在本 Kit 的干净 Windows 环境中实机安装 |

### 版本边界

- 官方源码仓库当前根目录 `package.json` 的版本为 `0.2.3-alpha.2`，Node.js 开发环境声明为 `^24.22.3 || >=26.13.1`。
- `apps/cli/package.json` 的当前源码版本同为 `0.2.3-alpha.2`；其包清单没有单独声明 `engines` 字段。
- 上述信息描述的是本次检查时的源码树，不代表所有 npm 发布版本或 Desktop 安装包都使用相同版本和运行时要求。
- 每次发布 Kit 新版本时，应重新核对所选 DSH 发行版本的 README、包元数据、Node.js 要求、平台支持和升级说明。

### 安全说明

官方安全说明指出 Harness 仍属实验性 Developer Preview，尚未接受安全审计；它可以执行模型生成的命令、加载第三方插件并访问获准的文件、网络、进程和凭据。沙箱与审批机制可以降低风险，但不能保证隔离。使用者应采用最小权限、备份可访问文件，并审查插件、配置和拟执行命令。

## 扩展组件登记

| 名称 | 类别 | 官方来源 | License / Terms | 检查日期 | 状态 |
|---|---|---|---|---|---|
| 待补充 | | | | | 未评估 |

## 收录规则

优先使用官方文档、发布页和源码仓库。社区经验帖可作为线索，但需独立验证。不要仅凭搜索摘要、第三方转载或安装成功截图确认来源可信。

- 可以链接第三方官方项目并说明用途。
- 可以记录安装方式和版本，但不得因此复制受限源码。
- 只有在许可证明确允许时，才考虑重新分发第三方文件。
- 来源、作者、版本或许可证不明确时，标记为待核验，不打包分发。
