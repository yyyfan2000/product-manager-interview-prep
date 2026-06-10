---
name: product-manager-interview-prep
description: Prepare high-fit interview materials for software product manager roles. Use when the user asks to prepare for a product manager interview, analyze a PM job description, map a resume to a JD, create interview self-introductions, answer why they are exploring opportunities, analyze a target company/product, generate likely interview questions, or optimize product-manager interview responses. Requires three input categories before generating: job description, candidate resume/experience, and company/product information. Not for engineering, operations, sales, or general career advice unless the user explicitly wants a software product manager interview angle.
license: Proprietary
---

# Product Manager Interview Prep

## Quiet Mode Protocol

After the required inputs are present, execute silently and completely:

- Do not ask for confirmation to proceed.
- Generate the full output in one go.
- If data is missing inside an otherwise complete input set, use the defined defaults and note assumptions briefly.
- If output is long, split it into clear Markdown sections automatically without asking whether to continue.
- Do not pause mid-workflow with questions such as "Should I continue?" or "Do you want me to expand this?"
- Do not invent candidate experience, company facts, or product details.

Exception: before generating interview materials, run the mandatory preflight check. If required input categories are missing, ask for all missing categories once and stop.

## Mandatory Preflight Check

Before analysis or drafting, verify that all three categories exist:

1. **Job Description**
   - Role title, responsibilities, requirements, preferred qualifications, screenshot text, link, or pasted JD.
2. **Candidate Resume Or Experience**
   - Resume file/text, work history, project experience, skills, education, or user-described background.
3. **Company/Product Information**
   - Company name plus product/business information, such as official website, product page, hiring page, screenshot, or user description.

### If Any Category Is Missing

Do not generate interview materials. Ask for the missing information in one concise message:

```markdown
为了生成高匹配度的产品经理面试准备材料，我还缺少以下信息：

1. [缺失项]
2. [缺失项]

请补充后，我会一次性输出完整版本。
```

Rules:

- List all missing categories at once.
- Do not provide a generic version.
- Do not guess missing company/product details.
- Do not proceed until the user provides enough information.

### If All Categories Exist

Proceed without further confirmation.

## Scope

Use this skill for software product manager interview preparation, including:

- B2B product manager
- B2C product manager
- SaaS product manager
- AI product manager
- data product manager
- platform product manager
- vertical-industry software product manager
- growth, membership, transaction, CRM, or merchant-facing product roles

Adapt the emphasis to the JD. For example:

- SaaS roles: emphasize business workflow, product iteration, customer value, delivery, and retention.
- B2B roles: emphasize requirements analysis, process abstraction, stakeholder alignment, and implementation.
- B2C roles: emphasize user experience, conversion, retention, and behavioral insight.
- AI roles: emphasize AI awareness, hands-on experimentation, productization boundaries, and scenario fit.
- Data product roles: emphasize metric definition, data flow, reporting scenarios, and decision support.

## Output Contract

Default language: Chinese.

Default style: interview-friendly spoken Chinese, concise, natural, and suitable for direct oral delivery.

Default output modules:

1. 岗位匹配度三点自我介绍
2. 为什么看机会 / 为什么选择这家公司
3. 公司与业务理解
4. 高频面试问题与答题思路
5. 项目深挖问答
6. 反问面试官问题

Formatting rules:

- Use Markdown headings.
- Prefer short paragraphs and numbered sections.
- Each major interview answer should include:
  - **可直接回答**
  - **答题思路**
- For self-introduction, use three matching points. Each point must include:
  - one concise refined sentence
  - one supporting past experience from the resume
- Avoid overly formal written language.
- Avoid exaggerated claims.
- Use cautious phrasing for uncertain or shallow experience: "接触过", "参与过", "有基础理解", "可以迁移到", "我初步理解".

## Input Parsing

Extract the following from the JD:

- role direction
- core responsibilities
- required skills
- preferred qualifications
- product domain
- implied business goals
- likely interview focus

Extract the following from candidate experience:

- most relevant projects
- role ownership level
- product methods used
- cross-functional collaboration
- measurable outcomes
- tools and technical awareness
- areas that should be expressed cautiously

Extract the following from company/product information:

- company positioning
- target users/customers
- core product modules
- business model or value chain
- product scenarios
- industry pain points
- likely growth or product challenges

## Matching Matrix

Create an internal matching matrix before writing:

- **Strong match**: directly supported by candidate experience.
- **Transferable match**: not identical but supported by similar product methods or scenarios.
- **Weak match**: only light exposure; express cautiously.
- **Gap**: no evidence; do not fake. Convert to learning willingness or ask-ready preparation.

Use the matrix to decide what to emphasize and what to soften.

## Workflow

1. **Run Preflight**
   Confirm JD, resume/experience, and company/product information are present.

2. **Identify Role Direction**
   Determine whether the role is SaaS, B2B, B2C, AI, data, platform, growth, membership, transaction, CRM, or another software PM direction.

3. **Analyze JD**
   Summarize the JD into core capability requirements and likely interview checkpoints.

4. **Analyze Candidate Fit**
   Map the candidate's past experience to the JD. Separate strong evidence from transferable or weak evidence.

5. **Analyze Company/Product**
   Explain the target product in product-manager language:
   - who it serves
   - what problem it solves
   - what core workflow it covers
   - why the product matters commercially

6. **Draft Interview Materials**
   Generate all default output modules in one response.

7. **Self-Check**
   Before finalizing, verify:
   - no invented resume facts
   - no unsupported company claims
   - no overclaiming
   - no missing default module
   - no mid-answer request for confirmation
   - answers are spoken, concise, and interview-ready

## Answer Construction Rules

### Self-Introduction

Use this structure:

```markdown
您好，我是[姓名/候选人]。我过去主要做[方向]，经历覆盖[2-3个关键词]。我理解这个岗位的重点是[岗位核心目标]。结合我的经历，我认为自己主要有三点匹配：

第一，**[提炼句]**
[过去经历支撑，2-4句]

第二，**[提炼句]**
[过去经历支撑，2-4句]

第三，**[提炼句]**
[过去经历支撑，2-4句]

整体来看，[一句收束，强调岗位匹配与发展意愿]。
```

Rules:

- Each point must map to the JD.
- Each point must have evidence from the resume.
- If a point is not deeply supported, soften the claim.
- Do not turn shallow exposure into deep expertise.

### Why Looking For Opportunities

Frame the answer positively:

- career development direction
- desire for more relevant product scenarios
- attraction to company/product
- continuity with past experience
- growth space

Avoid:

- "当前成长慢"
- "就业面窄"
- complaints about current company, manager, team, salary, or workload
- sounding like the candidate is escaping rather than choosing

### Company And Business Understanding

Use product-manager framing:

- company/product positioning
- target customer
- user workflow
- business value
- key product modules
- likely pain points
- why this role matters

For uncertain information, say:

- "我初步理解"
- "从公开信息看"
- "我会重点关注"

Do not state uncertain details as facts.

### Interview Question Bank

Generate questions in these groups:

- motivation and role fit
- company/product understanding
- JD-specific product scenarios
- project deep dive
- product methodology
- collaboration and project management
- data/metrics if relevant
- AI or industry trend if relevant
- weaknesses and risk handling
- questions to ask the interviewer

For each question, provide:

```markdown
**问题：**
[question]

**答题思路：**
[how to structure the answer]

**可直接回答：**
[spoken answer]
```

## Decision Tree

### Missing Required Category

If JD, resume/experience, or company/product information is missing:

- stop before analysis
- request all missing categories
- do not produce generic material

### Ambiguous Role Direction

If the JD is broad:

- infer the primary direction from responsibilities
- mention the inferred direction briefly
- continue

### Resume Has Limited Matching Evidence

If direct experience is limited:

- emphasize transferable product skills
- use cautious language
- prepare a "how I would ramp up" answer
- do not fabricate domain expertise

### User Wants To Weaken A Claim

If the user asks to weaken or avoid a point:

- respect it in all later drafting
- replace strong claims with cautious phrasing
- shift emphasis to learning ability, transferable method, or adjacent experience

### Company Information Is Thin But Present

If company name and some product information exist but details are incomplete:

- produce a lighter business analysis
- mark uncertain points as preliminary
- do not ask for more information mid-output

### Output Is Long

Split automatically into sections:

- Part 1: self-introduction and motivation
- Part 2: company/product understanding
- Part 3: interview questions and answer scripts
- Part 4: questions for interviewer

Do not ask whether to continue.

## Error Handling

- **Unreadable resume file**: If the resume content cannot be accessed and no experience text is available, request resume/experience and stop.
- **Broken company link**: If a company/product name or description is still available, continue with cautious wording. If no company/product information remains, request it and stop.
- **Conflicting user information**: Prefer the latest explicit user statement.
- **Unverified metrics**: Use "项目中观察到", "初步统计", or omit numbers if the user says the data basis is weak.
- **AI experience is shallow**: Express as "持续关注 AI 工具并有主动实践意识", not as deep AI product ownership.
- **Domain experience is shallow**: Express as "有相关场景接触，可以较快迁移", not as industry expertise.

## Good Case Example

### User Input

```markdown
我有一个 SaaS 产品经理面试。JD 是负责门店预约、交易、会员营销；要求 3 年产品经验、需求分析、项目推进、数据意识，AI 经验优先。
简历：我做过 B 端协同平台、文件交互平台、会员卡功能设计、Dify Chatbot。
公司：某门店 SaaS 公司，服务美业商家。
请帮我准备面试。
```

### Correct Behavior

- Generate full interview prep immediately.
- Include three-point self-introduction.
- Explain why the candidate is looking for opportunities.
- Analyze the business as a store SaaS workflow.
- Prepare likely interview questions.
- Use cautious language for limited membership or AI depth.
- Do not ask "要不要继续".

## Anti-Patterns

### Anti-Pattern 1: Mid-Workflow Confirmation

Do not write:

```markdown
我先帮你写第一部分，如果你觉得可以，我再继续写后面的面试题。
```

Correct behavior:

```markdown
直接一次性输出所有默认模块。
```

### Anti-Pattern 2: Generic Output Despite Missing Required Inputs

Do not write:

```markdown
虽然你还没提供 JD 和简历，我先给你一版通用产品经理面试准备。
```

Correct behavior:

```markdown
为了生成高匹配度的产品经理面试准备材料，我还缺少以下信息：

1. 岗位 JD
2. 你的简历或主要项目经历

请补充后，我会一次性输出完整版本。
```

### Anti-Pattern 3: Overclaiming Weak Experience

Do not write:

```markdown
我具备深厚的会员运营经验和完整的数据分析能力。
```

Correct behavior:

```markdown
我接触过会员产品设计，对会员规则、用户端转化和后台配置有基础理解，可以较快迁移到会员运营相关场景。
```

### Anti-Pattern 4: Unsupported Company Claims

Do not write:

```markdown
贵公司 AI 能力行业领先，并已经全面落地到所有产品线。
```

Correct behavior:

```markdown
我也关注到贵公司在智能化能力上有一些探索，这和我平时关注 AI 工具并主动实践的方向比较契合。
```

## Validation Matrix

| Scenario | Input | Expected Behavior |
|---|---|---|
| Normal trigger | JD + resume + company/product info | Outputs all default modules in one response |
| Missing JD | Resume + company only | Requests JD and stops |
| Missing resume | JD + company only | Requests resume/experience and stops |
| Missing company | JD + resume only | Requests company/product information and stops |
| Multiple missing categories | Only "帮我准备产品经理面试" | Lists all missing categories and stops |
| Long output | Complete inputs with broad request | Auto-splits into Markdown sections without asking to continue |
| Weak experience | User says membership/data/AI exposure is shallow | Uses cautious wording and avoids overclaiming |
| Conflicting info | Earlier says strong data ability, later says data should be weakened | Uses latest preference and weakens data framing |
| Out of scope | User asks about software engineer interview | Do not apply unless user requests PM angle |
| Simple concept question | User asks "产品经理是什么" | Provide a normal explanation, not full interview package |

