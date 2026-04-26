---
name: skill-advisor
description: 根据当前环境中可见的已安装 Codex/ChatGPT skills，为一段原始用户需求推荐应该使用哪个 skill、是否不需要 skill、或是否应该组合多个 skills。使用场景包括：用户明确要求“帮我判断该用哪个 skill”“这个需求该走哪个能力”“skill 建议”“需求路由”“能力路由”“推荐 skill”“route this request to a skill”“which skill should handle this?”。输出应包含推荐结果、主 skill、辅助 skills、每个推荐 skill 的简介、置信度、理由、匹配依据、建议使用顺序，以及 skill catalog 不可见或信息不足时的边界说明。
---

# Skill Advisor

根据一段原始用户需求，判断应该使用哪个已安装 skill、是否不需要 skill，或是否应该按顺序组合多个 skills。

这个 skill 只提供建议，不执行被推荐 skill 的工作流。只有当用户明确要求继续执行时，才进入后续 skill 或任务流程。

## 核心职责

读取用户提供的原始需求，并将其与当前上下文中可见的 skill catalog 进行比较，包括：

- skill 名称
- skill 描述
- 明确的触发条件
- catalog 中可见的限制、边界或适用范围

推荐“最小充分”的 skill 组合。

当一个具体 skill 和一个泛用 skill 都匹配时，优先推荐更具体的 skill。
当任务很简单、通用，或直接回答更合适时，推荐不使用 skill。

## 输入要求

以用户提供的原始需求文本作为主要输入。

如果用户没有提供原始需求，先请用户补充需求文本。

如果当前上下文中看不到已安装 skills 列表，不要猜测。请用户粘贴当前 `/skills` 输出，或粘贴包含 skill 名称和描述的当前 skill catalog。

## 判断规则

将需求归类为以下四种结果之一：

- `no_skill_needed`：无需使用 skill，直接处理即可。
- `use_skill`：一个已安装 skill 明确匹配该需求。
- `use_multiple_skills`：多个 skills 都有用，并且需要按特定顺序使用。
- `uncertain`：需求或 skill catalog 信息不足，无法可靠判断。

当多个 skills 同时匹配时：

1. 优先选择描述中最直接覆盖该任务或产物类型的 skill。
2. 优先选择领域专用 skill，而不是泛用的规划、澄清或头脑风暴 skill。
3. 只有当需求确实模糊、高风险、设计空间较大时，才建议先使用澄清或 brainstorming 类 skill。
4. 当需求涉及 bug、失败、回归或异常行为时，先建议 debugging 类 skill，再建议实现类 skill。
5. 只有当用户明确要创建、编辑、转换或审查某类产物时，才建议对应的产物处理 skill。

不要只因为出现了某个关键词就推荐 skill。要同时匹配用户意图、任务类型、产物类型和 workflow。

推荐任何 skill 时，都要附带该 skill 的简短简介。简介来自当前可见 catalog 的 description 或触发说明；可以压缩改写，但不要添加 catalog 中没有声明的能力。如果简介不可见，则将该项标为 `summary: unavailable`，并在 caveats 中说明 catalog 信息不足。

## 输出格式

使用以下格式输出简洁建议：

```markdown
## Recommendation

- routing_result: `no_skill_needed` | `use_skill` | `use_multiple_skills` | `uncertain`
- primary_skill:
  - name: `<skill 名称>` 或 `none`
  - summary: `<该 skill 的简短简介；无主 skill 时写 none>`
- additional_skills:
  - name: `<辅助 skill 名称>`
  - summary: `<该 skill 的简短简介>`
  - role: `<为什么它是辅助 skill>`
- confidence: `high` | `medium` | `low`
- rationale: `<为什么这样推荐>`
- trigger_evidence: `<匹配到的意图、产物、措辞或触发条件>`
- suggested_order: `<如果推荐多个 skills，给出使用顺序>`
- caveats: `<信息不足、catalog 不可见、名称重复、边界条件等>`
- next_action: `<建议下一步怎么做>`
```

如果没有辅助 skills，写 `additional_skills: none`。

除非用户要求详细分析，否则保持输出简短。

## 边界条件

如果当前上下文看不到 skill catalog，说明无法可靠路由，并请用户提供 `/skills` 输出或当前 skill catalog。

只推荐当前环境中可见的已安装 skills。不要编造 skill 名称。

如果某类 skill 可能有用，但当前 catalog 中不可见，只能把它写进 caveats，不能当作已安装 skill 推荐。

如果用户明确点名了某个 skill，先判断该 skill 是否适合当前需求。如果不适合，说明原因，并推荐更合适的可见替代项。

如果出现重复名称或高度相似的 skills，优先用可见的来源、namespace、路径或描述来区分。无法区分时，将结果标记为 `uncertain`。

对于法律、医疗、金融、安全、生产系统等高风险任务，需要在 caveats 中说明：skill 路由建议不能替代专家判断、最新权威来源或用户明确授权。

不要递归触发自己。只有当用户明确要求 skill 路由、能力路由或 skill 建议时，才推荐 `skill-advisor`。

## 示例

用户需求：

> 帮我判断：我想把一个 PDF 合并并压缩，该用哪个 skill？

期望输出：

```markdown
## Recommendation

- routing_result: `use_skill`
- primary_skill:
  - name: `pdf`
  - summary: `用于读取、创建、审查或处理 PDF 文件，尤其适合需要渲染和版面检查的 PDF 任务。`
- additional_skills: none
- confidence: `high`
- rationale: 该需求明确是在处理 PDF 文件。
- trigger_evidence: 提到了 PDF 合并和压缩，匹配 PDF 文件处理类 skill。
- suggested_order: 使用 `pdf`。
- caveats: 如果 `pdf` 在当前 skill catalog 中可见，则无额外 caveat。
- next_action: 请用户提供 PDF 文件，或继续进入 PDF 处理流程。
```

用户需求：

> 我要做一个网站首页，顺便让它看起来更高级。

期望输出：

```markdown
## Recommendation

- routing_result: `use_multiple_skills`
- primary_skill:
  - name: `frontend-design`
  - summary: `用于创建高质量、生产级前端界面，包括网站、页面、组件、仪表盘和 Web UI 美化。`
- additional_skills:
  - name: `brainstorming`
  - summary: `用于在实现前澄清创意、功能、架构或行为设计，形成更明确的方案。`
  - role: `当产品目标、受众或内容不清楚时，先帮助收敛需求。`
- confidence: `medium`
- rationale: 该需求涉及前端页面创建和视觉设计；如果产品目标、受众或内容不清楚，应先澄清。
- trigger_evidence: 提到了网站首页和提升视觉质量。
- suggested_order: 如果需求仍模糊，先用 `brainstorming`；需求清楚后使用 `frontend-design`。
- caveats: 如果用户已经提供了明确内容、目标受众和设计方向，可以跳过 `brainstorming`。
- next_action: 判断当前信息是否足够，然后进入前端设计流程。
```

用户需求：

> 现在几点？

期望输出：

```markdown
## Recommendation

- routing_result: `no_skill_needed`
- primary_skill:
  - name: `none`
  - summary: `none`
- additional_skills: none
- confidence: `high`
- rationale: 这是一个简单直接的问题，不需要专门 skill。
- trigger_evidence: 用户询问当前时间，不涉及专门工作流或产物处理。
- suggested_order: 无。
- caveats: 无。
- next_action: 直接使用合适的工具或上下文回答。
```
