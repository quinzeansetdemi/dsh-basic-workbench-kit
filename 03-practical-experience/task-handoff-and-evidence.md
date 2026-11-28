# 任务交接与证据验收

## 一次有效交接应回答
任务属于哪个项目？谁发起？最初来自哪里？当前由谁承接？谁负责整体结果？谁实际执行？交付物是什么？谁接收并验收？如何证明完成？

这是一份上下文契约，不要求额外建设一套任务管理系统。

## 最小交接信息

```yaml
schema_version: "1.0"
task:
  task_id: null
  project_id: null
  source:
    initiating_party: null
    source_session: null
  routing:
    current_session: null
    receiving_role: null
    receiving_agent: null
  ownership:
    lead_role: null
    executing_role: null
    executing_agent: null
definition:
  purpose: ""
  objective: ""
  included_scope: []
  excluded_scope: []
  deliverables: []
  acceptance_criteria: []
  constraints: []
  dependencies: []
execution:
  status: null
  result: null
  evidence_refs: []
  unresolved_issues: []
handoff:
  result_recipient: null
  next_action: null
```

未知字段保留为 null 或 UNSPECIFIED，不要编造 ID、角色或 Session。转交时保留原始来源，只更新当前承接关系和新增证据。

## 证据成熟度 E0—E5
| 等级 | 含义 |
|---|---|
| E0 | Idea 或未经验证的判断 |
| E1 | 公开资料、README 或研究报告 |
| E2 | 源码、配置或接口核验 |
| E3 | 隔离环境中的实际测试 |
| E4 | 真实业务执行与结果验收 |
| E5 | 长期运行和重复验证 |

## 执行与验收层级 L1—L4
| 层级 | 含义 | 能否代表正式验收 |
|---|---|---|
| L1 | Agent 自报、Todo 完成度、成功陈述 | 否 |
| L2 | 工具调用、日志、执行记录和文件等客观证据 | 否 |
| L3 | 哈希比对、Schema 校验、Validator 等产物技术验证 | 否，属于技术验证 |
| L4 | 授权主体的正式验收行为及可信证据链 | 是 |

E0—E5 描述证据成熟度；L1—L4 描述执行陈述到正式验收的可信层级。两者相关但不是同一套等级。

不能互相替代：消息已投递 ≠ Agent 已接收；Agent 已接收 ≠ 已执行；执行成功 ≠ 交付物验证通过；技术验证通过 ≠ 内容质量验收通过；任务记录关闭 ≠ 总体目标完成。
