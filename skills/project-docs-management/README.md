# Project Docs Management

A reusable Agent Skill for initializing and maintaining software project documentation using Docs as Code. It separates project direction, release planning, feature requirements, design decisions, acceptance criteria, and implementation tracking.

通用软件项目文档治理 Skill：主 PRD、Roadmap、Release Plan、Enhancement Proposal（EP）、研发任务、验收及文档同步。优先复用项目已有规范；不绑定技术栈或具体 Agent。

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
- 使用 project-docs-management 检查项目文档是否与实际代码、验收结果和已批准需求一致，列出整改建议。

## Contents / 文件说明

- [`SKILL.md`](SKILL.md): portable execution instructions.
- [`references/docs-as-code-guide.md`](references/docs-as-code-guide.md): full methodology and design rationale.
- `assets/`: templates for the PRD, roadmap, release plan, EP, proposal rules, and AGENTS.md.

The full guide stays in the skill. Project-specific documents and adopted proposal rules belong in the target repository; they must remain usable without the skill. The agent writes only files within the requested scope and does not automatically commit, push, or implement unrelated changes.
