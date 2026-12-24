# Project Docs Management

A reusable Agent Skill for initializing and maintaining software project documentation using Docs as Code. It separates project direction, release planning, feature requirements, design decisions, acceptance criteria, and implementation tracking.

支持主 PRD、未排期构想（IDEA）、版本规划、提案（EP）、验收与文档治理。按[文档职责和知识用途](references/docs-as-code-guide.md#3-文档分层与职责)分别判断在哪里维护信息、怎样服务当前任务。优先复用项目已有规范。

## Install / 安装

This directory follows the [Agent Skills specification](https://agentskills.io/specification). Keep the whole directory, including `references/` and `assets/`.

Install the skill from the GitHub repository with the [skills CLI](https://github.com/vercel-labs/skills), after the directory is published:

```sh
npx skills add cmq2525/skills --skill project-docs-management
```

Add `-g` for user-wide installation. Select the desired supported agent(s) interactively, or use `-a codex -a claude-code` to select explicitly. For agents without this installer, copy the complete `project-docs-management` directory into their documented skills location.

## Usage / 使用

Example prompts:

- Use `project-docs-management` to initialize documentation for this repository. Generate a project PRD, roadmap, initial release plan, and proposal rules. Do not implement code.
- Use `project-docs-management` to split this feature into requirements, design questions, and acceptance criteria. Reuse existing proposals where possible.
- 把这个还不成熟的想法记入创意池，本期不做。下次规划里程碑时回顾。
- 精简这份提案，让评审人先看到待决问题，保留执行和验收需要的细节。
- 审计批量重试相关的知识体系，从提案追到测试，按风险列出缺口，暂不改文件。
- 从提案原文生成本版评审进展概览，附来源链接。

## Contents / 文件说明

- [`SKILL.md`](SKILL.md): portable execution instructions.
- [`references/docs-as-code-guide.md`](references/docs-as-code-guide.md): full methodology and design rationale.
- `assets/`: templates for the PRD, idea index and entries, roadmap, release plan, EP, proposal rules, and AGENTS.md.

The full guide stays in the skill. Project-specific documents and adopted proposal rules belong in the target repository; they must remain usable without the skill. The agent writes only files within the requested scope and does not automatically commit, push, or implement unrelated changes.
