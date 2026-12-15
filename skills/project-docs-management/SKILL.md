---
name: project-docs-management
description: >-
  Initialize, plan, review, and maintain software project documentation using Docs as Code.
  Use for project initialization, PRDs, roadmaps, release plans, feature requirements,
  enhancement proposals (EP/RFC), design reviews, acceptance criteria, task breakdown,
  and documentation audits. Reuse existing conventions and avoid duplicate processes.
  适用于新项目初始化、主 PRD、路线图、版本规划、功能提案、需求拆分、技术设计评审、验收标准及文档治理。
metadata:
  version: "1.1.0"
---

# Project Docs Management

以轻量、可追溯的文档体系支持软件研发。此 Skill 管理需求、规划、设计、验收和文档同步，不替代项目业务决策，也不自动获得代码实现或远程写操作的授权。

## 1. 工作原则

- 先确定用户要求的工作阶段，再开展对应工作；调研、需求、设计、实现与验收相互区分。
- 先阅读适用的仓库规则和已有文档，再选择目录和模板。保留已存在的 RFC、ADR、KEP、Spec Kit 等规范，不新建重复体系。
- 主 PRD 写长期方向；Roadmap 写阶段目标；Release Plan 写当前交付；EP 写具体需求、设计和验收；Issue 写具体工作；Architecture / Guides 描述实际实现。
- 对每一类信息设置唯一事实来源。跨文档使用链接、稳定编号和简短摘要，不重复维护详细清单或任务进度。
- 重要能力和难以逆转的变更需要 EP；普通增强、bug 修复、局部重构通过 Issue/PR 即可。
- 按能力或重要决策划分 EP，不按类、方法、文件划分。优先最小端到端交付，逐步补充细节。
- 不将建议、假设、计划或参考实现误写为已批准需求或实际功能；未知项标为 TBD，并说明依据或阻塞。
- 未获授权，不覆盖现有文档、变更批准范围、开始代码实现、提交或推送 Git、创建远程 Issue 或发布版本。

## 2. 加载资料

完整规范见 [references/docs-as-code-guide.md](references/docs-as-code-guide.md)。需要细化职责边界、文档粒度、生命周期、冲突处理或开源参考时阅读相关章节。

以下资源路径均相对于本 `SKILL.md` 所在的 Skill 根目录，而不是当前工作目录或目标项目根目录。将 Skill 目录作为只读的可复用资源，使用宿主 Agent 提供的文件读取和编辑能力即可；无需特定 CLI、网络服务或脚本。不要假设某个 Agent 专属的安装路径。

按任务读取模板：

| 任务 | 模板 |
|---|---|
| 项目级需求 | [assets/PRD.md](assets/PRD.md) |
| 阶段规划 | [assets/ROADMAP.md](assets/ROADMAP.md) |
| 版本范围 | [assets/RELEASE.md](assets/RELEASE.md) |
| 功能需求 / 设计 / 验收 | [assets/EP.md](assets/EP.md) |
| 仓库内提案规则 | [assets/PROPOSALS-README.md](assets/PROPOSALS-README.md) |
| AI 研发规则入口 | [assets/AGENTS.md](assets/AGENTS.md) |

模板是起点，不是必填形式。删除不适用的说明，保留未确定的关键事项。项目已有模板时优先使用已有模板。输出文档遵循目标仓库或用户指定的语言；未指定时使用当前交互语言，必要时翻译模板标题与正文说明，保留稳定的需求编号和状态值。

完整通用规范及模板源文件保留在 Skill 内。初始化时，仅将目标项目需要的具体文档、EP 规则及 EP 模板写入目标仓库；默认不复制整份通用规范，也不在项目文档中引用本机的 Skill 安装路径。项目的研发约定应可独立阅读和执行，即使 Skill 未安装或被移除。仅在用户要求项目内离线固化完整规范时，才复制规范并明确版本和维护责任。

## 3. 执行入口：识别当前任务

先检查用户指令、现有文件、适用的仓库规则以及工作区状态，确定属于以下哪一类任务。涉及实际文件修改时，先确认仓库根路径和目标文件；不要覆盖用户已有修改。

### A. 初始化新项目

适用于“初始化项目文档”“根据想法生成 PRD / Roadmap / 第一版计划”。

1. 提取项目背景、目标用户、使用场景、项目目标、边界、约束、已知依赖。区分确认事实、建议及待决事项。信息不足但可以继续时，先生成带 TBD 的草稿，不编造业务目标或技术栈。
2. 查找 README、AGENTS、CONTRIBUTING、docs、现有 Issue / PRD / RFC 等材料；若非空仓库，先建立现有文档到规范的职责映射，而非直接迁移或重写。
3. 对空白项目采用以下最小结构（版本名以已确认规划为准；未知可用 `initial.md`）：

   ```text
   docs/PRD.md
   docs/ROADMAP.md
   docs/releases/v0.1.0.md
   docs/proposals/README.md
   docs/proposals/TEMPLATE.md
   ```

4. 依据模板生成内容：用 `assets/PRD.md`、`assets/ROADMAP.md`、`assets/RELEASE.md` 生成项目级文档；将 `assets/PROPOSALS-README.md` 用于 `docs/proposals/README.md`，将 `assets/EP.md` 用于 `docs/proposals/TEMPLATE.md`。若使用非默认目录，按真实路径修正项目内部链接。README、CONTRIBUTING 和 AGENTS 仅在需要且授权范围内新建或补充。
5. 仅为已进入近期范围、具备足够需求依据的重大能力起草 EP；不为所有远期能力生成空提案，不自动填入未经评审的设计。
6. 检查文档之间的边界、编号、链接与版本范围是否一致。汇报文件清单、待决事项、建议的首批提案及下一步。

### B. 新增功能或重大变更

适用于“设计某功能”“拆分 PRD”“增加某项能力”。

1. 查找主 PRD、Roadmap、当前 Release Plan、相关提案、已实现契约及用户指南。
2. 识别相关能力、受影响的公开行为、依赖、兼容性、安全及可逆性；判断是否需要 EP。普通变更可直接整理为 Issue/PR 内容。
3. 查重：若已存在相同能力或决策的提案，优先复用；已接受提案发生重大变化时新建关联提案或按仓库规则修订，保留原始决策。只有新增一级能力时才更新主 PRD 的能力地图。
4. 若需要 EP，使用稳定编号与 slug，检查编号冲突；默认 `NNNN-short-slug.md`。先填 Summary、Motivation、Goals/Non-Goals、Requirements、Acceptance 和 Open Questions。仅在用户要求设计或已有足够批准依据时补充 Design、Alternatives、Risks、Test Plan。
5. 每项关键需求至少对应一项可验证验收条件；标注正常、异常和边界场景。技术实现不确定时标记 TBD，不伪造调研或决策。
6. 目标版本未获确认时标为候选或 TBD，不自动修改正式发布承诺。输出待评审事项、关联文档和推荐任务拆分。

### C. 评审功能提案或调整版本规划

1. 需求评审：检查问题、用户价值、目标、非目标、行为语义、非功能约束、验收标准是否完整且一致。
2. 技术评审：检查架构和依赖、备选方案、迁移兼容性、安全、错误语义、测试与回滚（适用时）。明确哪些问题阻塞通过，哪些可以延期。
3. 版本评审：检查阶段目标、P0/P1、依赖、代表性端到端场景和发布门槛；避免重复维护 EP 细节。
4. 仅在有明确授权或评审事实依据时改变 EP 状态。未获批准不能标为 accepted；未完成验收不能标为 verified。
5. 更新相关文档和链接，保留已批准范围或历史决策的变更依据。

### D. 从提案拆分研发任务或同步实现

1. 读取已批准 EP、关联 Issue、代码及测试，建立需求 → 任务 → 验收映射。
2. 按可独立验证的工作分解任务，注明依赖、验收编号、测试和文档影响。不把文件列表或泛化动作当作完整任务。
3. 若用户只要求拆任务，输出任务建议或在授权时写入指定文件，不自动修改代码或创建远程 Issue。
4. 若用户授权实现，遵循仓库研发规范，按真实执行结果同步文档。发现设计偏差，记录并判断是否需要重新评审，不静默改写已批准契约。
5. 验收时记录已执行的测试、结果、关联证据和未验证项；失败或未运行的测试如实说明。发布状态仅依据实际发布证据更新。

### E. 审计或治理既有项目文档

1. 盘点实际文档及引用关系，识别重叠职责、过时架构、未闭环提案、缺失验收、断链和虚假状态。
2. 对照权威载体定位冲突；如果需求与代码不一致，记录具体差异，不自动选择一方覆盖另一方。
3. 给出按风险排序的整改清单和迁移映射；保留有效历史记录，重大改名或移动前检查所有引用。
4. 仅在授权范围内执行修复，汇报剩余风险和待确认事项。不要为符合模板而重写所有文档。

## 4. 提案与验收规则

默认状态：`draft → in-review → accepted → implementing → implemented → verified`；终止或替代状态为 `rejected`、`withdrawn`、`superseded`。仓库已有机制时使用已有状态。

- EP 状态是提案生命周期，不是任务进度百分比，也不是功能发布或 Alpha/Beta/Stable 状态。
- 已批准的实质性契约变化必须经过评审；被完全替代的提案记录 `superseded` 及替代链接。部分替代明确受影响章节。
- `implemented` 需要实际实现依据；`verified` 需要验收证据。不能依据计划、PR 标题或未经检查的声称推断状态。
- 对外行为以已批准契约为目标，以指定版本代码和测试为实际证据。若两者冲突，列为待处理问题。

## 5. 结束前的检查与输出

在结束每次任务前检查：

- [ ] 本次工作范围符合用户要求，未越权进入下一阶段。
- [ ] 现有规范被复用，文档职责清晰，没有重复事实来源。
- [ ] 主 PRD 没有被实现细节淹没，版本计划没有被虚构的承诺污染。
- [ ] 重大需求有 EP 或等价记录，需求与验收存在可追溯关系。
- [ ] 编号、链接、提案状态及实际证据一致；未确定内容显式标注。
- [ ] 无关文件及现有用户修改未被覆盖；没有未经授权的提交、推送或远程操作。

最终输出说明：本次成果、创建/修改的文件、关键设计取舍、待决事项与阻塞、验证结果（或未验证原因）、推荐的下一步。简明即可，不要求输出固定篇幅。
