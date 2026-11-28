# Workspace 结构建议

轻量起点，不是强制标准：

```text
dsh-workbench/
├── AGENTS.md
├── inbox/
├── projects/
├── knowledge/
├── references/
├── outputs/
├── templates/
└── archive/
```

- inbox：尚未处理的输入，不应长期堆积。
- projects：按项目组织输入、过程文件和交付物。
- knowledge：经过整理、可复用的知识，不是原始资料副本。
- references：论文、报告、网页等来源材料；保留来源和获取日期。
- outputs：面向用户或外部提交的正式结果。
- templates：可复制的空白模板。
- archive：保留历史成果和状态，不代表可以随意删除。

项目内部可以采用：

```text
example-project/
├── README.md
├── sources/
├── working/
├── outputs/
├── evidence/
└── archive/
```

## 设计建议
1. 不要一开始建立几十个目录；从真实分类需求出发。
2. 系统运行数据与业务项目文件应有清晰边界。
3. 不要把缓存、虚拟环境和安装依赖当作知识资料备份。
4. 可以让 Obsidian 等工具管理经过筛选的知识，不必强迫所有工作文件迁入同一个 Vault。
5. 云同步前确认忽略规则、文件大小限制和冲突处理方式。
6. 目录结构不是访问控制；敏感数据仍需依赖操作系统权限和应用隔离。
