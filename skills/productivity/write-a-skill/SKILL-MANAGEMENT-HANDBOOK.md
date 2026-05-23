# Skill Management Handbook

## 1. Preface

这本 handbook 解决的是一个具体问题：当一个团队开始依赖 skills 以后，如何创建、选择、调用、验证、修改、合并和归档 skills，而不让 skill system 变成另一层隐性复杂度。

skill system 的目标：

- 把可重复的 agent 工作方式写成可执行流程。
- 让 agent 在合适的任务中快速获得必要方法论。
- 用 progressive disclosure 控制上下文成本。
- 给 human reviewer 一个可检查的协作契约。
- 让维护者能判断某个 skill 是否应该新增、修改、合并或废弃。

skill system 的非目标：

- 不是把所有知识都搬进 skills。
- 不是替代 repo instructions、代码风格、测试策略或 PR 规则。
- 不是把临时 workaround 固化成永久流程。
- 不是让 agent 每次任务都加载更多上下文。
- 不是为个人偏好制造隐性行为变化。

一个好 skill 应该降低认知成本。读完 `SKILL.md` 的 agent 应该知道何时触发、先读什么、怎么行动、何时问人、怎么验证，以及失败时怎么安全 fallback。

## 2. Definitions

**skill**：一个面向 agent 的可执行方法论。它告诉 agent 在某类任务中如何行动，而不是只保存背景知识。

**SKILL.md**：skill 的入口文件。它必须包含 metadata 和核心工作流。它应该短、可扫描，并指向需要时才加载的 reference、script 或 asset。

**trigger**：让 agent 选择某个 skill 的条件。trigger 可以来自用户显式点名，也可以来自任务语义明显匹配 description。

**progressive disclosure**：分层加载上下文的策略。先只用 metadata 决定是否触发；触发后只读 `SKILL.md`；只有当前任务需要时才读额外文件。

**context hygiene**：保护上下文窗口的纪律。目标是最小充分上下文，而不是最大可用上下文。

**artifact**：skill 生产、修改或依赖的文件、文档、脚本、配置、报告、PR、issue、截图、测试日志等可检查结果。

**fallback**：当 skill 不适用、缺文件、工具不可用或指令冲突时，agent 采用的次优但安全的处理方式。

**verification**：证明 skill 输出有效的最小证据。可以是测试、lint、dry run、schema check、render check、人工 review checklist、diff inspection 或外部系统状态确认。

规范词定义：

- **MUST**：必须遵守；违反会造成错误触发、上下文污染、行为不透明或维护风险。
- **SHOULD**：通常应该遵守；只有在有明确理由时才偏离，并说明原因。
- **MAY**：可以选择；用于低风险、上下文相关或可替代的做法。

## 3. Operating Principles

### 3.1 Skill 是方法论，不是知识备忘录

规则：skill MUST 描述 agent 如何行动，不能只堆背景材料。

理由：背景材料不会告诉 agent 何时使用、如何分步、如何验证，也不能稳定复用。

实际操作：

- 在 `SKILL.md` 中写触发条件、工作流、边界、fallback、verification。
- 把详细背景放进 `REFERENCE.md`、`references/` 或其他一层 reference。
- 如果一段内容不能改变 agent 行动，删除或移到普通 docs。

### 3.2 最小充分上下文优先

规则：agent MUST 选择完成任务所需的最少 skill 和最少文件。

理由：过度加载会降低判断质量，扩大冲突面，并让后续维护更难。

实际操作：

- 先用 skill description 判断是否触发。
- 触发后先读 `SKILL.md`。
- 只有当前任务需要时才读 reference、script 或 asset。
- 多个 skill 适用时，选择最小组合并说明调用顺序。

### 3.3 Trigger 必须面向任务意图

规则：description SHOULD 写清楚“什么时候用”，而不是只写“这个 skill 是什么”。

理由：agent 通常只靠 description 决定是否加载 skill。模糊描述会导致误触发或漏触发。

实际操作：

- description 第一部分说明能力。
- description 第二部分用 `Use when...` 列出具体触发语义。
- 避免 `helps with docs`、`improves workflow` 这类泛化描述。

### 3.4 Skill 不覆盖项目上下文

规则：skill MUST 服从当前 repo/user instructions。

理由：项目约束比通用方法论更接近真实代码、发布流程和风险边界。

实际操作：

- non-trivial code work 前先读最近的 repo instructions。
- repo 要求 docs discovery 时先执行 docs discovery。
- skill 和 repo instructions 冲突时，优先 repo instructions，并在结果中说明冲突和处理方式。

### 3.5 `SKILL.md` 应该短、分层、可扫描

规则：`SKILL.md` SHOULD 只放当前任务必读流程。

理由：skill 被触发后，`SKILL.md` 会进入上下文。长文档会拖慢 agent 并污染后续推理。

实际操作：

- 保留 quick start、workflow、boundary、fallback、verification。
- 长示例、领域知识、policy、模板放到一层 reference。
- 确保每个 reference 都说明“什么时候读”。

### 3.6 Script 处理确定性，agent 处理判断

规则：重复、脆弱、确定性的操作 SHOULD 放进 `scripts/`。

理由：脚本比反复生成命令更稳定，也更省上下文。

实际操作：

- validation、formatting、inventory、schema check 可脚本化。
- 脚本输出结构化结果，错误信息可操作。
- 需要人类判断、取舍或设计的步骤留在 `SKILL.md`。

### 3.7 每个 skill 必须有边界

规则：skill MUST 说明适用场景、不适用场景、风险和 fallback。

理由：没有边界的 skill 会把普通任务、项目规则和临时偏好都吸进去。

实际操作：

- 写 `When to Use` 和 `When NOT to Use`。
- 列出缺工具、缺文件、权限不足、冲突指令时的 fallback。
- 对高风险动作标明需要用户确认或证据。

### 3.8 Verification 是 workflow 的一部分

规则：面向实现、debug、文档生成或外部系统操作的 skill MUST 指定最小验证方式。

理由：没有验证路径的 skill 只能制造“看起来完成”的输出。

实际操作：

- 对代码：测试、lint、typecheck、build 或 targeted command。
- 对文档：schema/front matter check、render check、link check、diff review。
- 对外部系统：read-after-write、状态查询、URL 或 API 确认。
- 无法验证时明确说出未验证项和原因。

### 3.9 修改 skill 是行为变更

规则：修改 trigger、workflow、fallback、verification、script 或 template 时 SHOULD 当作 behavior change 处理。

理由：skill 是团队协作契约。无声改变会影响未来 agent 的行动。

实际操作：

- 同步更新 description、workflow、examples 和 tests/evals。
- 在 review 中标出行为变化。
- 对触发范围扩大或缩小给出理由。

### 3.10 避免重复，保持边界清楚

规则：多个 skill 重叠时，维护者 MUST 合并、拆边界或明确调用顺序。

理由：重复 skill 会让 agent 不知道选哪个，也会让维护者漏改。

实际操作：

- 通用规则放 user/project instructions。
- 任务型流程放 skill。
- 共享脚本或配置放 `_shared/`、`scripts/` 或 repo 约定位置。
- 重复内容只保留一个源头，其他地方链接。

## 4. Skill Lifecycle

### 4.1 Propose

应该创建新 skill 的情况：

- 同类任务重复出现，并且每次都需要相同判断或步骤。
- 任务需要特定工具、脚本、文件格式或外部系统流程。
- 常见失败模式可以通过明确 workflow 避免。
- 现有 instructions 太通用，无法稳定指导该任务。
- 需要 bundled resources，例如 scripts、templates、assets。

不应该创建新 skill 的情况：

- 只是一次性任务。
- 只是项目规则，应写进 repo instructions。
- 只是知识备忘录，应写进 docs。
- 只是偏好表达，应写进 user instructions。
- 已有 skill 可以小改覆盖。

Propose checklist：

- [ ] 任务会重复发生。
- [ ] skill 会改变 agent 的行动，而不只是增加背景知识。
- [ ] trigger 可以清楚描述。
- [ ] 现有 skill 没有覆盖，或扩展现有 skill 更差。
- [ ] 能定义最小验证方式。

### 4.2 Design

设计 scope：

1. 写一句话说明 skill 的任务边界。
2. 列出 3-5 个应触发的用户意图。
3. 列出 3-5 个不应触发的相邻任务。
4. 列出输入、输出、artifact 和验证方式。
5. 标出需要 scripts、templates、assets 或 references 的部分。

Design checklist：

- [ ] name 稳定、短、可引用。
- [ ] description trigger-oriented。
- [ ] scope 不复制项目规则。
- [ ] boundary 不依赖作者个人记忆。
- [ ] fallback 覆盖缺文件、缺工具、冲突指令。
- [ ] verification 可以被 reviewer 检查。

### 4.3 Author

写 `SKILL.md`：

1. 写 frontmatter：`name` 和 `description`。
2. 写 `When to Use` 和 `When NOT to Use`。
3. 写 quick start 或最小流程。
4. 写 workflow，以可执行步骤为主。
5. 写 context loading rules。
6. 写 fallback。
7. 写 verification。
8. 只链接一层 references。

资源放置：

- `SKILL.md`：必须读的流程和边界。
- `references/` 或同级 reference file：详细政策、领域知识、长例子。
- `scripts/`：确定性逻辑和验证命令。
- `templates/` 或 `assets/`：输出中会被复制或使用的资源。

### 4.4 Invoke

agent 调用 skill 的流程：

1. 根据用户意图和 description 选择 skill。
2. 如果用户显式点名，MUST 使用该 skill。
3. 如果任务语义明显匹配，SHOULD 使用该 skill。
4. 多个 skill 适用时，选择最小组合。
5. 说明使用哪些 skill 以及顺序。
6. 先读 `SKILL.md`，按需要读额外文件。
7. 开始行动，不为了“读完所有资料”拖延任务。

### 4.5 Verify

验证 skill 有效：

- 对新 skill：用 1-3 个 realistic prompts 检查触发、输出和边界。
- 对修改：比较前后 description、workflow 和 verification。
- 对 scripts：运行 happy path 和至少一个 failure path。
- 对 docs：检查链接、frontmatter、目录结构和安装路径。
- 对外部系统：做 read-after-write 或状态查询。

成功声明必须有证据：

- “测试通过”需要命令和结果。
- “已更新文档”需要文件路径。
- “PR 已创建”需要 URL 或 PR number。
- “skill 不会误触发”需要 description/boundary 依据。

### 4.6 Maintain

维护动作：

- 更新 description 以匹配真实触发条件。
- 删除重复规则，改为链接单一来源。
- 保持 reference 一层可发现。
- 同步 tests/evals、README、plugin metadata 或 inventory。
- 对 behavior change 写清楚影响。

Maintain checklist：

- [ ] 修改是否改变触发范围？
- [ ] 修改是否改变 agent 的默认动作？
- [ ] 修改是否新增工具、权限或文件依赖？
- [ ] 修改是否需要更新 tests/evals？
- [ ] 修改是否需要更新 README 或 plugin manifest？
- [ ] 修改是否影响 Codex/Claude Code 等多 agent 兼容性？

### 4.7 Deprecate

应该废弃或合并 skill 的情况：

- trigger 和另一个 skill 大量重叠。
- workflow 已被更可靠的 skill 覆盖。
- skill 只保存旧项目规则或临时 workaround。
- 维护成本高于使用收益。
- 外部工具、API 或项目结构已变化，且不值得迁移。

Deprecate 流程：

1. 标出替代 skill 或替代 docs。
2. 从可触发列表或 plugin manifest 移除。
3. 保留 migration note 或 deprecated folder（如果 repo 有此约定）。
4. 更新 README、inventory、tests/evals。
5. 在 review 中说明为什么废弃。

## 5. Anatomy of a Good Skill

推荐 `SKILL.md` 结构：

```md
---
name: concise-skill-name
description: Does one clear capability. Use when the user asks for specific triggers, file types, workflows, or outcomes.
---

# Skill Title

## When to Use

- Use for ...

## When NOT to Use

- Do not use for ...

## Quick Start

1. Read ...
2. Do ...
3. Verify ...

## Workflow

1. Discover required context.
2. Choose the smallest applicable path.
3. Produce or modify artifacts.
4. Verify.

## Context Loading

- Read `REFERENCE.md` only when ...
- Run `scripts/check.sh` when ...

## Fallback

- If tool X is unavailable, ...

## Verification

- Run ...
- Report ...
```

description 写法：

- 好：`Create and review database migration plans. Use when the user asks to add, change, validate, or review schema migrations.`
- 差：`Helps with databases.`

应该放进 `SKILL.md`：

- Trigger boundary。
- 最小执行流程。
- 需要先读的文件。
- 何时问用户。
- fallback。
- verification。

应该放进 reference：

- 长 handbook。
- 长示例。
- 多平台差异。
- API 细节。
- 历史背景。

应该放进 scripts：

- 可重复验证。
- 格式转换。
- inventory 生成。
- schema 检查。
- 易错命令序列。

应该放进 assets/templates：

- 输出模板。
- 示例工程骨架。
- 图片、字体、固定配置。

## 6. Invocation Playbook

### 用户显式点名 skill

流程：

1. MUST 使用该 skill。
2. 读 `SKILL.md`。
3. 如果 skill 与任务明显不匹配，说明风险，但仍尽量提取适用部分。
4. 如果必须补充另一个 skill，说明最小组合和顺序。

示例：

- 用户说“用 `write-a-skill` 帮我写一个 skill”：使用 `write-a-skill`。
- 用户说“用 handoff skill 总结”：使用 `handoff`，即使普通总结也能完成。

### 用户没有点名但任务匹配

流程：

1. 用 description 判断语义匹配。
2. 如果匹配度高，SHOULD 使用 skill。
3. 如果匹配度低但有帮助，MAY 不使用，直接按项目流程做。
4. 简短说明选择。

### 多个 skill 适用

排序规则：

1. 强制前置 skill。
2. 项目/外部系统 setup skill。
3. 任务主流程 skill。
4. 验证或发布 skill。

选择原则：

- 只加载完成任务所需最小集合。
- 不同时加载两个职责重叠的 skill，除非它们边界明确。
- 说明调用顺序，例如：`setup` -> `write-a-skill` -> `github`.

### skill 和 repo instructions 冲突

处理规则：

1. repo/user instructions 优先。
2. skill 中仍可使用不冲突的方法论。
3. 在结果中说明冲突点和采用依据。
4. 如果冲突会导致高风险行为，先问用户。

### skill 不可用或缺文件

fallback 流程：

1. 说明缺失文件、工具或权限。
2. 使用可见的 skill metadata、repo conventions 和通用工程判断继续。
3. 不虚构缺失 reference 的内容。
4. 如果缺失导致无法安全执行，停止并请求用户提供文件或授权。

## 7. Context Hygiene Rules

### 避免过度读取

规则：

- 不因为目录里有 reference 就全部读取。
- 不读取与当前任务无关的 variants。
- 不把 README、CHANGELOG、历史讨论当作默认必读，除非 `SKILL.md` 指定。

操作方式：

1. 先读 `SKILL.md`。
2. 找到当前任务分支。
3. 只读该分支明确需要的 reference。
4. 读完足够执行就停止。

### 使用 progressive disclosure

三层加载：

1. Metadata：用于触发选择。
2. `SKILL.md`：用于执行主流程。
3. References/scripts/assets：用于当前任务需要的细节或确定性操作。

### 什么时候读额外 references

可以读：

- `SKILL.md` 明确说当前场景需要。
- 用户要求完整 methodology、policy、examples。
- 当前任务涉及某个 provider、framework、file format。
- verification 依赖 reference 中的 schema 或 rubric。

不应该读：

- 只是为了“了解更多”。
- 当前任务只需要简单 draft。
- reference 是另一个分支或历史背景。

### 什么时候开始行动

开始行动的条件：

- 已知道任务目标。
- 已知道适用 skill 和 repo constraints。
- 已知道要读哪些文件，且已读足够。
- 已知道最小验证方式。

如果继续读不会改变下一步，就停止加载上下文并执行。

## 8. Authoring Checklist

### 创建 skill 前

- [ ] 这个任务会重复发生。
- [ ] 现有 skill 不能覆盖，或扩展现有 skill 会更糟。
- [ ] 触发条件可以写清楚。
- [ ] 不适用场景可以写清楚。
- [ ] 有明确 artifact 或行动结果。
- [ ] 有最小 verification。
- [ ] 内容不应该只是 repo instructions 或普通 docs。

### 提交 skill 前

- [ ] `SKILL.md` 有 valid frontmatter。
- [ ] description trigger-oriented。
- [ ] 有 `When to Use` 和 `When NOT to Use`。
- [ ] workflow 是步骤，不是散文。
- [ ] context loading rules 清楚。
- [ ] fallback 清楚。
- [ ] verification 清楚。
- [ ] reference 一层可达。
- [ ] scripts 可执行并有错误处理（如果存在）。
- [ ] README、plugin manifest、inventory 或 tests 已同步（如果 repo 要求）。

### 修改 skill 前后

- [ ] 先读现有 skill 和相邻 skills。
- [ ] 判断是 bug fix、clarification 还是 behavior change。
- [ ] behavior change 更新 description 和 examples。
- [ ] 删除重复内容，而不是复制到更多地方。
- [ ] 更新相关 tests/evals。
- [ ] 在 review 中说明行为影响。

## 9. Review Checklist

reviewer 应该检查：

- [ ] trigger 是否过宽。
- [ ] description 是否说明“什么时候用”。
- [ ] workflow 是否可执行。
- [ ] 是否有明确不适用场景。
- [ ] 是否重复已有 skill、repo instructions 或 docs。
- [ ] 是否尊重 repo/user instructions。
- [ ] 是否有最小 verification。
- [ ] fallback 是否覆盖缺工具、缺文件、权限不足和冲突指令。
- [ ] references 是否一层可发现。
- [ ] `SKILL.md` 是否过长。
- [ ] 是否包含 secrets、token、private URL、个人本机路径或不可公开信息。
- [ ] 修改是否造成 silent behavior change。

reviewer 可以问的问题：

- “这个 skill 的最小触发语义是什么？”
- “这个内容为什么不放在 repo instructions？”
- “如果工具不可用，agent 应该怎么做？”
- “这个成功声明需要什么证据？”
- “哪个已有 skill 会和它竞争？”

## 10. Maintenance Policy

### 版本化

skill repo MAY 使用 git history 作为版本来源。单个 skill 通常不需要单独 version field，除非安装系统或外部消费者要求。

### 命名

name MUST 稳定、短、可引用。避免把版本、作者、临时项目名写进 name。

好：

- `write-a-skill`
- `diagnose`
- `tdd`

差：

- `new-better-skill-v2`
- `my-debug-flow`
- `temporary-agent-helper`

### 迁移

迁移流程：

1. 找到旧 skill 的所有入口：README、plugin manifest、installer、tests。
2. 新 skill 或新路径准备好后，再切入口。
3. 保留 migration note 或 deprecated pointer。
4. 确认旧入口不会继续触发错误流程。

### 去重

重复判断：

- 两个 skill 对同一用户意图都应该触发。
- 两个 skill 都描述相同 workflow。
- 修改一个规则时必须在两个地方同步。
- agent 经常需要同时读两个 skill 才能完成一个动作。

处理方式：

- 合并为一个 skill。
- 拆分成主 skill + reference。
- 把通用规则上移到 user/project instructions。
- 明确一个 skill 调用另一个 skill 的顺序。

### 归档

归档前 MUST 确认：

- 替代路径存在。
- README/plugin manifest 不再引用旧 skill。
- tests/evals 不再期待旧行为。
- 旧 skill 不包含仍唯一存在的重要流程。

### 什么算 behavior change

以下都算 behavior change：

- description trigger 扩大或缩小。
- workflow 默认步骤改变。
- 从“问用户”改成“自动执行”。
- verification 从必须变成可选，或相反。
- fallback 改变。
- script 行为改变。
- artifact 输出格式改变。
- 安装路径、资源路径或外部工具依赖改变。

### 避免 silent behavior changes

规则：

- behavior change SHOULD 在 PR 描述或 review note 中说明。
- description、workflow、examples、tests/evals 必须一起看。
- 不把大改藏在“文案优化”提交里。
- 不用宽泛 trigger 覆盖更多任务而不说明影响。

## 11. Anti-pattern Catalog

### Trigger 太宽

症状：description 写成 `Use for coding`, `Use for docs`, `Use for productivity`。

危险：agent 会误触发，多个 skill 会竞争，同一次任务加载过多上下文。

修法：

- 改成具体用户意图、文件类型、artifact 或 workflow。
- 增加 `When NOT to Use`。
- 拆出相邻但不同的任务。

### Skill 变成长文档

症状：`SKILL.md` 包含背景历史、长教程、完整 API 文档、多个平台细节。

危险：每次触发都污染上下文，agent 更难找到下一步。

修法：

- 保留主流程。
- 把详细内容移到 reference。
- 在 `SKILL.md` 写清楚何时读哪个 reference。

### 复制项目规则

症状：skill 里复制了 repo 的测试命令、branch policy、style guide。

危险：项目规则会漂移，skill 变成过期副本。

修法：

- 删除复制内容。
- 指示 agent 先读 repo instructions。
- 只保留“尊重 repo-specific rules”的流程。

### 没有 fallback

症状：skill 假设所有工具、文件、权限都存在。

危险：工具缺失时 agent 会编造、卡住或执行危险替代方案。

修法：

- 增加缺文件、缺工具、权限不足、冲突指令的处理。
- 明确什么时候继续、什么时候停止问用户。

### 没有验证

症状：workflow 最后是“完成后总结”，没有证据要求。

危险：输出看起来完整，但无法证明有效。

修法：

- 写最小 verification。
- 对无法验证的情况要求明确披露。
- 为 scripts 加 failure path。

### 多个 skill 职责重叠

症状：两个 skill 都会处理同一类请求，description 也相似。

危险：agent 选择不稳定，维护者改漏。

修法：

- 合并。
- 拆成 setup/main/verification。
- 明确触发边界和调用顺序。

### 把临时 workaround 写成永久规则

症状：因为一次 bug，把“永远不要用 X”写进 skill。

危险：过期限制会阻碍未来正确方案。

修法：

- 写成条件化规则：何时不用、何时可用。
- 记录验证方式，而不是永久禁令。
- 如果是项目特例，放项目 docs。

### 把 secrets 写进 skill

症状：skill 包含 token、cookie、private URL、账号、绝对本机路径。

危险：泄漏敏感信息，也让 skill 不能迁移。

修法：

- 删除 secrets。
- 使用 environment variable 名称或 placeholder。
- 本机路径改成相对路径或部署路径说明。

## 12. Templates

### `SKILL.md` skeleton

```md
---
name: skill-name
description: Does one clear capability. Use when the user asks to [specific triggers].
---

# Skill Name

## When to Use

- Use when ...

## When NOT to Use

- Do not use when ...

## Quick Start

1. Read repo instructions.
2. Load only the files needed for this task.
3. Execute the workflow.
4. Verify the artifact.

## Workflow

1. Discover context.
2. Choose path.
3. Produce or update artifact.
4. Verify.
5. Report evidence and residual risk.

## Context Loading

- Read `REFERENCE.md` only when ...
- Use `scripts/check.sh` when ...

## Fallback

- If required tool is missing, ...
- If instructions conflict, ...

## Verification

- Run ...
- Confirm ...
```

### 创建新 skill 的 prompt

```text
你是一个资深 agent skill designer。请为下面任务设计一个 production-ready skill。

任务：
[describe repeated task]

要求：
- 先判断是否真的需要新 skill，还是应该更新已有 skill、repo instructions 或普通 docs。
- 如果需要新 skill，给出 name、trigger-oriented description、When to Use、When NOT to Use、workflow、context loading、fallback、verification。
- 说明哪些内容放进 SKILL.md，哪些放进 references/、scripts/、templates/ 或 assets/。
- 保持 SKILL.md 短、可扫描、可执行。
- 不包含 secrets、本机绝对路径或临时 workaround。
```

### review skill 的 prompt

```text
你是一个 skill reviewer。请审查下面 skill 是否适合长期维护。

检查：
- trigger 是否过宽或过窄。
- workflow 是否可执行。
- 是否重复已有 skill、repo instructions 或 docs。
- 是否尊重当前 repo/user instructions。
- context loading 是否符合 progressive disclosure。
- fallback 和 verification 是否明确。
- 是否有 secrets、本机路径或 silent behavior change。

请按 severity 输出 findings，并给出具体修改建议。
```

### 合并/废弃 skill 的 prompt

```text
你是一个 skill maintainer。请判断下面这些 skills 是否应该合并、拆分或废弃。

输入：
- skill A: [path/description]
- skill B: [path/description]
- usage notes: [known usage]

请输出：
- overlap analysis
- recommended target state
- migration steps
- README/plugin manifest/tests/evals 需要同步更新的地方
- deprecated pointer 或替代 skill 文案
- 如何避免 silent behavior changes
```

## 13. Quick Reference

什么时候创建 skill：

- 任务重复、流程稳定、能定义 trigger、能验证结果。
- 需要专门工具、脚本、模板或外部系统流程。
- 常见失败模式可以通过明确步骤避免。

什么时候不用 skill：

- 一次性任务。
- 普通项目规则。
- 只是一段背景知识。
- 已有 skill 能覆盖。
- 没有明确行动或验证。

调用 skill 的最小流程：

1. 根据 description 选择最少必要 skill。
2. 用户显式点名时必须使用。
3. 先读 repo instructions，再读 `SKILL.md`。
4. 只按当前任务需要加载 references/scripts/assets。
5. 执行 workflow。
6. 用最小证据验证。
7. 报告结果、证据和未验证项。

修改 skill 的最小流程：

1. 读现有 skill 和相邻 skills。
2. 判断是否 behavior change。
3. 更新 description、workflow、fallback、verification。
4. 同步 README、plugin manifest、tests/evals 或 inventory。
5. 验证结构和触发边界。
6. 在 review 中说明行为影响。
