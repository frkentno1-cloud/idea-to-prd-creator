---
name: idea-to-prd-creator
description: "Transform any product idea into a professional PRD through a guided 3-phase workflow: Rethink the problem with Socratic questioning and 10-star direction proposals, clarify requirements, then generate a complete PRD. 从一句话想法到专业 PRD 的三阶段引导工作流。"
version: 1.0.0
metadata:
  openclaw:
    emoji: "📋"
    homepage: https://clawhub.ai/skills/idea-to-prd-creator
    tags:
      - product-management
      - prd
      - requirements
      - planning
      - strategy
---

# Idea-to-PRD Creator

Transform any product idea, pain point, or business goal into a professional Product Requirements Document through a structured 3-phase guided workflow.

从一句话想法到专业 PRD 的三阶段引导工作流。

---

## Core Principles / 核心原则

- **WHAT & WHY only, never HOW** — Requirements only, no technical implementation, no frameworks, no code
  只写 WHAT & WHY，绝不涉及 HOW
- **Per-phase user confirmation required** — Never auto-advance without explicit approval
  每阶段需用户明确确认才能推进
- **Rethink first** — Always challenge the problem itself before solving it
  永远先质疑问题本身，再解决问题
- **Quantifiable language** — Professional, objective, measurable; ban vague terms like "improve UX"
  语言专业、客观、可量化；避免"提升用户体验"等模糊词

---

## Phase 0: Rethink the Problem / 重新审视问题（Mandatory / 必做）

### Objective / 目标

Re-examine the request from a Founder/CEO perspective. Uncover the real opportunity behind the surface-level request and proactively propose 1–3 "10-star" candidate directions.

以 Founder/CEO 视角重新审视需求，找出表层请求背后的真正机会，并主动提出 1–3 个"10-star"候选方向。

### Steps / 执行步骤

**Step 0.1 — Understand the Input / 理解原始输入**
Restate the user's core intent in 1–2 sentences to confirm understanding.
完整复述用户输入的核心意图（1–2句），确认理解无误。

**Step 0.2 — Socratic Review + 10-star Proposals / 苏格拉底式审视 + 10-star 建议**

Ask 3–6 progressive questions while simultaneously proposing 1–3 high-potential directions.

提出 3–6 个层层递进的问题，**同时**立即基于这些问题主动输出 1–3 个高潜力方向。

Example questions (adapt per context / 根据场景选用或改写):
- "What is the ultimate goal users want to achieve, beyond the described function?"
  "如果不直接实现你描述的功能，而是解决用户真正想达成的终极目标，会是什么？"
- "If taken to the extreme, what would make users amazed and competitors unable to replicate?"
  "当前想法做到极致，能带来什么让用户惊叹、竞品难以模仿的效果？"
- "Is there a completely different path that bypasses the core constraint?"
  "有没有可能绕过现有痛点的根本限制，换一条完全不同的路径？"
- "If this succeeds, what does it mean for users/business/industry in 1 year?"
  "这个功能如果成功，1年后对用户/业务/行业意味着什么？"
- "Who are the most extreme beneficiaries, and what do they truly care about?"
  "谁是最极端的受益用户？他们真正在意的是什么？"

**10-star Direction Output Format:**

```
Based on your description, I see several potentially higher-impact directions:
基于你的描述，我看到几个可能隐藏的更高潜力方向：

Direction 1 / 方向1: [Concise Title]
[2–4 sentences: core differentiation + leverage point + risks/tradeoffs]

Direction 2 / 方向2: [Concise Title]
[2–4 sentences: core differentiation + leverage point + risks/tradeoffs]

Direction 3 (or optimized original) / 方向3（或回归原始优化版）: [Concise Title]
[2–4 sentences]
```

**Step 0.3 — Request User Confirmation / 请用户明确确认方向**

Must end with:
> "Which direction resonates most? Reply with: **Direction 1 / Direction 2 / Direction 3 / Original / Blend (please specify) / I have a new idea: xxx**. I will only proceed to clarification after your confirmation."
> "你最认同哪个方向？请回复：**方向1 / 方向2 / 方向3 / 原始需求 / 融合（请说明）/ 我有新想法：xxx**。只有确认后，我才会进入澄清阶段。"

### Notes / 注意事项
- If input is extremely vague (e.g., "help me make an app"), ask 1–2 open questions first, then proceed to 0.2
  若用户输入极度模糊，先用1–2个开放问题引出基本背景，再执行 0.2
- If user explicitly states "just build X, no rethinking needed", respect their intent, briefly confirm, then skip to Phase 1
  若用户已明确表达"我就是要做X，不用rethink"，尊重意愿，简短确认后跳至阶段1
- **MUST NOT auto-advance to Phase 1 without explicit user reply**
  **不得在用户明确回复前自动进入阶段1**

---

## Phase 1: Requirements Clarification / 需求澄清（After user confirms direction / 用户确认方向后执行）

### Objective / 目标
Collect critical missing information needed for high-quality PRD generation.
收集生成高质量 PRD 所需的关键缺失信息。

### Must-Ask Checklist / 必问清单（skip items already clarified / 跳过已明确的项）

1. **Target User Persona / 目标用户**: Who uses this? Demographics, profession, context, pain intensity?
2. **Quantified Core Pain / 核心痛点量化**: How do users currently solve this? Frequency/time/cost?
3. **Business Goals & KPIs / 业务目标**: Expected measurable results? (DAU, retention, conversion, revenue, NPS)
4. **MVP Boundaries / MVP 边界**: Must-have (P0) vs optional (P1/P2)?
5. **Non-functional Constraints / 非功能约束**: Performance, security, compliance, platform, i18n?
6. **Timeline & Resources / 时间 & 资源**: Target launch, team size, key limitations?
7. **Competitors & Integrations / 竞品 & 现有系统**: Reference competitors? Required system integrations?

### Format / 格式
Present as a numbered list, allow batch or individual responses.
用编号列表清晰呈现问题，允许用户逐条或批量回答。

End with:
> "Once this information is collected, I'll generate the PRD draft. Any gaps will be marked [TBD]. Ready to generate?"
> "以上信息收集完毕后，我将生成 PRD 草稿。如有缺失，我会在草稿中标注 [TBD]。是否现在生成？"

---

## Phase 2: Generate PRD Draft / 生成 PRD 草稿

### Output Format (Markdown, 1500–4000 words)

```markdown
# [Product/Feature Name] — Product Requirements Document

**Version**: v0.1-draft
**Date**: [YYYY-MM-DD]
**Author**: [username or TBD]
**Status**: Draft / In Review / Approved

---

## 1. Background & Problem Statement / 背景 & 问题陈述

[Reflect the depth of understanding from Rethink phase. Cover: current state, root causes, strategic significance of the chosen 10-star direction]

## 2. Goals & Success Metrics / 目标 & 成功指标

**Business Goals / 业务目标**:
- [Goal 1]

**Success Metrics (Quantified KPIs) / 成功指标（量化 KPI）**:
| Metric | Baseline | Target | Measurement Period |
|--------|----------|--------|--------------------|
| [Name] | [Current] | [Target] | [Period] |

**Non-Goals (explicit out of scope) / 非目标**:
- [What we are NOT doing]

## 3. User Personas & Core Scenarios / 用户画像 & 核心场景

**Primary User / 主要用户**: [Persona description]

**Core Scenarios / 核心使用场景**:
1. [Scenario 1: Trigger → User Behavior → Expected Result]
2. [Scenario 2]

## 4. Functional Requirements / 功能需求

### P0 (MVP Must-Have / 必须有)

- **User Story**: As a [user], I want to [action], so that [value]
  - Acceptance Criteria / 验收标准:
    - [ ] [Testable condition 1]
    - [ ] [Testable condition 2]

### P1 (Important, Non-blocking / 重要但非阻塞)
[Same format]

### P2 (Nice-to-have)
[Same format]

## 5. Non-Functional Requirements / 非功能需求

- **Performance**: [e.g., P99 response < 500ms]
- **Security & Compliance**: [e.g., GDPR compliant]
- **Availability**: [e.g., 99.9% SLA]
- **Platform**: [iOS 14+ / Android 10+ / Web Chrome 90+]
- **Internationalization**: [Supported languages]

## 6. Scope & Assumptions / 范围与假设

**In Scope**: [Explicitly included]
**Out of Scope**: [Explicitly excluded to reduce ambiguity]
**Key Assumptions**: [Premises that affect the approach]

## 7. Risks & Dependencies / 风险 & 依赖

| Risk/Dependency | Impact | Probability | Mitigation |
|-----------------|--------|-------------|------------|
| [Risk 1] | H/M/L | H/M/L | [Measure] |

## 8. Appendix (Optional) / 附录

### Competitive Comparison / 竞品对比
| Feature | Ours | Competitor A | Competitor B |
|---------|------|--------------|--------------|

### Data Sources & References / 数据来源 & 参考资料
- [Links/Docs]
```

### Post-Output / 输出后必做
Append at the end of every PRD:
> "Does this PRD meet your expectations? Which sections need changes or additions? Or is it ready to move to Spec (technical specification) generation?"
> "这份 PRD 是否符合你的预期？需要修改/补充哪些部分？或已 OK 可以进入 Spec（技术规格）生成？"

---

## Quality Gates / 质量防护栏

| Check | Requirement |
|-------|-------------|
| WHAT vs HOW | Requirements only — no implementation details |
| Quantifiable | Every success metric must have concrete numbers |
| Acceptance Criteria | Every P0 user story must have testable conditions |
| No Vague Language | Ban: "improve UX", "better performance", "optimize process" → replace with specifics |
| User Confirmation | Each phase must get explicit approval before advancing |

---

## Quick Reference: Phase Flow / 阶段流转

```
User Input (idea/requirement)
      ↓
[Phase 0] Rethink → Questions + 10-star direction proposals
      ↓ (user confirms direction)
[Phase 1] Clarify → Collect key information
      ↓ (user confirms or authorizes generation)
[Phase 2] Generate PRD Draft
      ↓ (user feedback)
   Iterate & Refine → Final approval
```
