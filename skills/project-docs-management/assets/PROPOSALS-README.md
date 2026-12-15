# Enhancement Proposals (EP)

本目录管理重大功能、公开契约和重要技术决策。每份提案包括需求、技术设计及验收标准。普通 bug 修复、局部增强和内部重构可通过 Issue/PR 直接推进。

## 创建提案

1. 检查已有提案、[主 PRD](../PRD.md) 和 [Roadmap](../ROADMAP.md)，避免重复定义能力。
2. 复制 [TEMPLATE.md](TEMPLATE.md)，采用唯一且稳定的 `NNNN-short-slug.md` 文件名。默认使用全局递增编号；合并前检查冲突。
3. 明确 Goals、Non-Goals、Requirements、Acceptance；设计未确定时标为 TBD。重大设计和契约经评审后实施。
4. 关联实际 Release Plan 和 Issue（如有），不在本目录维护重复的任务进度。

## 状态管理

`draft → in-review → accepted → implementing → implemented → verified`

终止或替代状态：`rejected`、`withdrawn`、`superseded`。记录原因及替代关系。只有明确评审结论才允许进入 accepted；只有真实验收证据才允许进入 verified。状态记录在文件元数据中，路径保持稳定。

## 维护规则

- 按能力或重要决策组织提案，避免按类或函数机械拆分。
- 使用相对 Markdown 链接关联文档；已批准契约的重大变化需重新评审或提交关联新提案。
- 保留历史决策与真实备选方案。实现后补充实际交付、偏差和验收证据；同步当前架构及用户文档。
- 提案可直接通过目录检索，规模扩大时再自动生成索引，避免人工维护重复状态表。
