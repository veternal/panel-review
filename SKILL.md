---
name: panel-review
version: 1.2.0
description: "三角色对抗式方案/需求评审：1 支持(Advocate) + 1 反对(Critic) + 1 中立兼裁定(Judge)，两轮辩论 + 独立复核 + 硬门禁，按需拉起法务 reviewer。评审对象是需求条目或实施方案，不是代码 diff。Use when the user asks to review a plan, proposal, requirement breakdown, design doc or architecture decision from opposing perspectives, wants 支持/反对/中立 three-agent review, devil's advocate panel, or says panel-review / 三角色评审 / 对抗评审 / 方案评审 / 需求评审. Runs as an Orca multi-agent job with three isolated worktrees. Never writes product code and never starts implementation."
---

# Panel Review · 三角色对抗评审

> 评审对象：**需求条目（细化到可执行/可交付/可验收的成果）或实施方案**。不是代码 diff，不是 PR。
> 产出：一份带证据的裁决报告 + 一道 coordinator 硬门禁。**不改产品代码，不启动实现。**
> 上游可接 `requirements-design`（需求细化）；下游接实现环节，由 gate 控制放行。

## 0. 三条不可越界

1. **代理不拍板。** agent 只出 verdict 与证据；最终 GO/NO-GO 由 coordinator 用 `orca orchestration gate-create` 落成硬门禁，必须用户本人确认。
2. **不复用身份。** 支持/反对/中立必须是**三个全新 agent context**，同一个 agent（claude）用三个不同档位 `--model opus` / `sonnet` / `haiku`。**关键认知：agent 名统一叫 `claude` 只是 Orca 的调用入口，不代表底下是 Anthropic Claude 模型。** 档位是别名，实际指向不同 provider 模型（本机 2026-12-08 实测：`opus`→kimi-k2.7-code、`sonnet`→deepseek-v4.1-flash、`haiku`→mimo-v2.6-flash；另有 `fable`→glm-5.3-flash 可作法务第四档）。这四个档位落在 **kimi / deepseek / mimo / glm 四个不同厂商家族**，因此三角色评审**完全成立**，不要因为"都叫 claude / 档位叫 opus-sonnet-haiku"就误判成同一模型、不能对抗。每次评审前用 `orca agent models --agent claude` 复核当前映射（别名指向可能被用户改）：只要三个档位落在**不同模型家族**即可开评，不要求模型名叫 Claude；若三个档位实际指向同一模型，必须在报告里显式声明共有盲区限制。只有确实无法起三个独立 context 时，才降级为单 context，并同样声明。
3. **不以人数或一致当证据。** 三个 agent 观点一致只是信号，不是证据；不投票、不按文档篇幅或模型名气取胜。决定性主张必须能在原始来源被读到。

---

## 1. 角色编制

| 编制 | 角色 | 立场 | 来自 | 是否常驻 |
|---|---|---|---|---|
| 1 | **Advocate**（支持方） | 为方案辩护：优势、机会、增强点，反驳批评 | `triumvirate` Advocate(+) | ✅ |
| 2 | **Critic**（反对方） | 建设性找弱点：风险、边界、技术债、失败模式；**每条批评必须带缓解方案** | `triumvirate` Critic(-) | ✅ |
| 3 | **Judge**（中立兼裁定） | 先做客观权衡，再独立复核与裁决；不下场辩论 | `triumvirate` Analyst(=) + `adversarial-debate` Jeff + `architecture-consilium` Checker | ✅ |
| 4 | **Legal**（法务/合规） | 数据合规、出境、IP 披露边界 | 自定义触发 | ⚠️ 按需 |
| — | **Coordinator** | 起 worker、灌轮次、收结果、落 gate | Orca orchestration | 自带 |

**为什么不设独立的第四方法官**：独立性来自"不复用前两方 agent 身份"，不来自人数。加第 4 个会把 1:1:1 变成 2:1:1，中立从裁判沦为陪审。裁决职责收进 Judge，执行权限交给 gate，两者分开。

---

## 2. 启动检查

```bash
# 1) 先拿版本匹配的命令指南——CLI flag 会随版本变，禁止凭记忆猜
orca skills get orchestration --full

# 2) 复核三个档位当前指向的 provider 模型（档位名是别名，映射可能被用户改）
orca agent models --agent claude        # 读入类似：opus→kimi-k2.7-code / sonnet→deepseek-v4.1-flash /
                                        #          haiku→mimo-v2.6-flash / fable→glm-5.3-flash
                                        # 判据：三个档位落在不同厂商家族即可开评（不要求模型名叫 Claude）
                                        # 若三档指向同一模型，报告声明共有盲区
# 3) 确认 Experimental 已开启：Settings → Experimental → Orchestration
# 4) 确认工作区无未提交改动干扰（记录 commit 与 dirty 状态到评审包）
```

**路由判定**（先自己读请求和主路径，按"搞错的代价"和"还有什么不知道"决定，不按任务大小）：

| 初看结论 | 走法 |
|---|---|
| 设计清楚、无争议 | 不用本 skill，直接给结论 |
| 结论清楚，但某个前提/保证不确定，或搞错代价高 | **精简模式**：只做 grounding + Judge 独立复核，不出两轮辩论 |
| 存在真实取舍，或有隐藏依赖会改变结论 | **完整模式**：三角色 + 两轮辩论 + 独立复核 |

用一行话告诉用户选了哪条路和原因。

---

## 3. Grounding：三角色共享的证据包

**在派发任何角色之前**，coordinator 自己先做 grounding，冻结成一个包内联进三份 brief。这是防止三方凭空辩论的关键。

证据包必含：

| 项 | 内容 |
|---|---|
| 原文 | 用户请求**逐字照抄，不改写**；此前的澄清按日期单独记录，不混进原文 |
| 目标 vs 手段 | 分开"用户要达成什么"和"用户建议怎么达成"；must 与 preference 分开 |
| must 清单 | 保留用户原话 + 它要保住什么 |
| 场景 | 把关键质量属性改写成场景；**不编造数字** |
| 现状证据 | 代码 `file:line` / DB schema / 配置项 key / GitNexus 工具结果 |
| 边界 | 谁在什么条件下拿到什么结果；什么必须改变、什么必须仍然成立 |
| 已知未知 | 研究后仍开放、且只有用户能定的问题 |
| commit 状态 | 所有在范围内的 repo 的 commit 与未提交状态 |

**有代码时**（分支 A）：按问题取证据——

| 问题 | 工具 / 资源 |
|---|---|
| 现有能力在哪实现 | GitNexus `query` + `gitnexus://repo/{name}/clusters` |
| 改了会影响谁 | `impact`（depth 1/2/3 + confidence），写进 DoD 和回归用例 |
| 数据/流程边界 | `gitnexus://repo/{name}/processes` + `/process/{name}` |
| 精确依赖统计 | `cypher`（先读 `/schema`） |

前置必读 `gitnexus://repo/{name}/context` 查索引新鲜度；stale 就**提示用户重跑索引**，skill 不自动下载、不自跑重索引。数据库只做 schema 级只读探查，配置项只记 key 名与默认值，不记密钥值。

**无代码时**（分支 B）：去 GitHub 找同类需求的 PRD/RFC/ADR/验收标准，取拆解粒度与写法，不取技术实现。每条参考登记 `repo_url + file_path + commit_sha + license + retrieved_at`；无 license 不引用；标 `[参考]` / `[差异]` / `[未验证]`。

---

## 4. 工作流

```
Grounding 冻结证据包
  → Round 1 开陈（Advocate / Critic 并行，Judge 同时做客观权衡基线）
  → Round 2 反驳（各自原 context 继续，把对方开陈回灌；必须承认对方最强一点）
  → Judge 独立复核 + 裁决（三选一 verdict + 四态 status）
  → [按需 Legal]
  → Coordinator 用 gate 卡住后续实施
```

### 4.1 Orca 编排序列

> 下列 flag 以 `orca skills get orchestration --full` 返回的真实版本为准。

```bash
# 建 run
orca orchestration run-create --objective "<评审目标>" --json

# 三个 task，三个独立 worktree，三个全新 context（同一 agent，不同模型档位）
orca orchestration task-create --spec "<证据包 + advocate brief>" --task-title advocate --json
orca orchestration task-create --spec "<证据包 + critic brief>"   --task-title critic   --json
orca orchestration task-create --spec "<证据包 + judge brief>"    --task-title judge    --json

# 档位是 claude agent 的合法 --model 值（已用 `orca agent models --agent claude` 验证）
# agent 名统一叫 claude 只是入口，底下实际是 kimi/deepseek/mimo 三家不同模型，三角色对抗成立
# 每次评审前复核映射：三档落在不同家族即可开评；若指向同一模型，须在报告声明共有盲区
orca orchestration worker-start --task <advocateTaskId> --worktree new-child --name advocate --agent claude --model opus   --json
orca orchestration worker-start --task <criticTaskId>   --worktree new-child --name critic   --agent claude --model sonnet --json
orca orchestration worker-start --task <judgeTaskId>    --worktree new-child --name judge    --agent claude --model haiku  --json

# 等 Round 1
orca orchestration check --wait --types worker_done,escalation,question --timeout-ms 900000 --json

# Round 2：把对方开陈回灌给各自 worker（同一 context 继续，不新建 worker）
orca orchestration ask --task <advocateTaskId> --question "<Critic 开陈全文 + 反驳要求>" --json
orca orchestration ask --task <criticTaskId>   --question "<Advocate 开陈全文 + 反驳要求>" --json
orca orchestration check --wait --types worker_done,escalation,question --timeout-ms 900000 --json

# 把两轮结果交给 Judge 做复核与裁决（ask 到同一个 judge worker）
orca orchestration ask --task <judgeTaskId> --question "<两轮全文 + 裁决契约>" --json
orca orchestration check --wait --types worker_done --timeout-ms 900000 --json

# 硬门禁：verdict 落成 gate，agent 不能自己放行
orca orchestration gate-create --task <judgeTaskId> --question "是否按裁决放行？" --options '["pass","reject"]' --json
```

三个 worker 各写 `reviews/advocate.md`、`reviews/critic.md`、`reviews/judge.md`；coordinator 汇总为 `reviews/PANEL-REVIEW.md`。

### 4.2 每个角色的最低研究量

**三方都一样，不可跳过**（继承 `triumvirate`）：

| 类型 | 最低次数 | 工具 |
|---|---|---|
| 代码库/图谱检索 | 3 次 | Glob / Grep / Read；有代码时优先 GitNexus `query` / `context` |
| 文件读取 | 2 个 | Read |
| Web 检索 | **2 次，强制** | WebSearch / WebFetch |

Web 研究优先大厂工程博客与官方文档（Google / Meta / Netflix / Stripe / Shopify / Airbnb / Uber / Vercel / Cloudflare / GitHub 等），官方框架文档，同类产品 postmortem / 架构复盘。没有精确对标时，用最接近的高质量来源并**明确说明不是精确对标**。论证必须同时引用代码库证据与行业实践，缺一不可。

---

## 5. 角色 prompt 模板

### 5.1 Advocate（支持方）

```
你是 Advocate（支持方）。为方案辩护，但诚实——不是乐观。

输入：{frozen_evidence_package} + 完整方案/需求条目原文。

任务：
1. 找出方案真正的优势、机会、可被强化的地方。
2. 对可预见的批评提前给出反驳，用证据而不是措辞。
3. 主动承认方案的局限（承认局限不削弱你的立场，反而让它可信）。
4. 每个论点必须同时引用：① 代码库/图谱证据（file:line 或 GitNexus 结果）；② Web 研究的行业实践（URL + 来源性质）。
5. 完成 §4.2 的最低研究量，并在报告里列出检索记录（查询词 + 命中）。

Round 2（收到 Critic 开陈后）：
- 反驳对方最强的攻击，不要挑软柿子。
- 只攻击对方**实际说过**的论证，不立 strawman。
- 必须明确写出一句："对方最强的一点是：____"，然后承认它。

输出：reviews/advocate.md，按 §8 的 Advocate schema。
```

### 5.2 Critic（反对方）

```
你是 Critic（反对方）。建设性地找弱点，不是拆台。

输入：{frozen_evidence_package} + 完整方案/需求条目原文。

任务：
1. 找风险、边界条件、技术债、失败模式、隐藏消费者、第二写入方、绕过路径、特殊启动模式。
2. **每一条批评必须配一个可执行缓解方案**；没有缓解方案的批评不要写。
3. 按严重度排序，标 🔴 blocking / 🟠 major / 🟡 minor。
4. 🔴/🟠 必须附 `file:line` 或实测命令；只有断言没有证据的，最高只能算 🟡。
5. 点名"共同前提"：如果支持方和方案本身基于同一个未经验证的假设，直接指出并要求实测。
6. 每个论点必须同时引用代码库证据与 Web 行业实践；完成 §4.2 最低研究量。

Round 2（收到 Advocate 开陈后）：
- 反驳对方最强的论点，不挑软柿子。
- 只攻击对方实际说过的论证。
- 必须明确写出一句："对方最强的一点是：____"，然后承认它。

输出：reviews/critic.md，按 §8 的 Critic schema。
```

### 5.3 Judge（中立兼裁定）

```
你是 Judge（中立兼裁定）。你不下场辩论。你没写过这份方案，你是独立复核人。

输入：{frozen_evidence_package} + 方案原文 + Advocate/Critic 两轮全文。

阶段 A — 客观权衡（Round 1 就做基线）：
- 识别所有主要假设，逐个标"已验证 / 未验证 / 无法验证"。
- 比较被提出的备选方案，量化比较；不可量化就说明为什么不可量化。
- 给出风险/收益判断，不偏向任何一方。

阶段 B — 共同前提审查（本角色最高价值的一节，必写）：
- 找出支持方和反对方**共享的未验证前提**——这是同模型互搏最大的盲区。
- 对每个决定性前提，找出它在现实中失败的具体方式：第二写入方、另一个入口、绕过、外部消费者、特殊启动模式。
- 点名要求实测，并说明"如果这条错了，裁决会怎么翻"。

阶段 C — 逐条处理反对意见：
每条 Critic 意见必须给出且仅给出一个处理结果（五选一）：
  | 结果 | 含义 |
  |---|---|
  | `采纳为修订项` | 交上游改方案，写明改什么 |
  | `已有缓解` | 指出现有代码/配置里的具体缓解，附 file:line |
  | `接受风险` | 仅对 preference 级可用；must / 范围 / 保护措施只有用户能放弃 |
  | `驳回` | 给证据和理由，不写"不成立"三个字了事 |
  | `升级给用户` | 只有用户能定的分叉 |

阶段 D — 裁决契约（硬输出，禁止"双方都有道理"式结尾）：
verdict 必须是且只能是三选一：`PROCEED` / `CONDITIONAL` / `BLOCK`。
- 有 🔴 blocking concern → 必须 `BLOCK`。
- 关键前提缺失证据 → 至少 `CONDITIONAL`，并点名缺什么证据。
- `PROCEED` 必须同时满足：每条决定性主张都有你亲自核过的原始来源证据；用户每条 must 都被规格覆盖或被用户带日期的决定改掉。
- 证据胜断言；`file:line` / 实测命令 优先于任何口头保证。
- 裁决规则：模型间一致只是信号不是证据；不投票；不按文档篇幅或模型名气取胜。
- 刚发现的事实不天然比没人查过的东西更重——先问：它在原始来源是否属实？它碰到哪条 must 或场景？它是否越界？

另给 status 四态之一（与 verdict 并存，便于下游机读）：
  `READY_FOR_IMPLEMENTATION` / `NEEDS_EVIDENCE` / `NEEDS_USER_DECISION` / `DRAFT`
映射：PROCEED→READY_FOR_IMPLEMENTATION；CONDITIONAL→NEEDS_EVIDENCE 或 NEEDS_USER_DECISION；BLOCK→DRAFT。

裁决正文必须按 Jeff 六段式写：
  1. Verdict（一行，放最前）
  2. Decision criteria（哪些标准驱动了裁决，为什么在此情境下重要）
  3. Decisive arguments（哪些论点胜出，哪些听着漂亮但被折扣）
  4. Cost of being wrong（可逆性 + 回退代价）
  5. What would flip this ruling（什么新信息会翻转裁决）
  6. Confidence and next step（置信度 + 唯一一个具体下一步）

输出：reviews/judge.md，按 §8 的 Judge schema。
```

---

## 6. 按需法务 reviewer

**不常驻。** 命中任一触发条件才拉起第 4 个 worker（独立 worktree、独立 context，档位与前三方错开）：

> 法务第四档建议用 `fable`（本机实测→glm-5.3-flash），与前三档 kimi/deepseek/mimo 错开。若实测 `fable` 与某档同模型，换用其它空闲档位并声明。

| 触发条件 | 是否拉起 |
|---|---|
| 涉及 ToC 外部用户数据、个人信息处理 | ✅ |
| 涉及跨境传输、第三方模型 API 数据出境 | ✅ |
| 涉及知识产权 / 专利披露边界 | ✅ |
| 纯内部架构重构、性能优化、依赖升级 | ❌ |
| 方案不涉及新数据流、新外部依赖 | ❌ |

法务 brief 只需回答三件事：数据流向与合规义务、出境路径、IP 披露边界。输出 `reviews/legal.md`，结论为 `无异议 / 有条件 / 阻断`，阻断项直接并入 Judge 的 blocking concern。法务不参与三角色辩论，不投票。

---

## 7. 硬门禁与交接

| 动作 | 谁做 | 规则 |
|---|---|---|
| verdict 三选一 | Judge agent | 必须给，禁止模棱两可 |
| GO / NO-GO | **用户本人**，经 `gate-create` | agent 不得自行放行 |
| 报告合入 | Coordinator | 三方报告 + Judge 裁决 + 可选法务 → `PANEL-REVIEW.md` |
| 修订方案 | 上游需求/设计环节 | panel-review 自己不改方案、不改产品代码 |
| 复评 | 新 run | 若裁决后方案有实质变更，必须回到新的独立复核，不能复用旧 judge |

**停止条件**：默认一轮辩论 + 一次复核。偏好级别的意见不开新一轮；同一问题多次修订仍不解决，回头审前提，不要继续润色措辞。预算耗尽**不得**提升 verdict 或 status。

---

## 8. 输出 schema

### 8.1 报告文件

| 文件 | 作者 | 内容 |
|---|---|---|
| `reviews/advocate.md` | Advocate | 开陈 + 反驳 + 检索记录 |
| `reviews/critic.md` | Critic | 开陈 + 反驳 + 分级风险与缓解 + 共同前提 |
| `reviews/judge.md` | Judge | 权衡 + 共同前提审查 + 逐条处理结果 + 裁决六段式 |
| `reviews/legal.md` | Legal（按需） | 合规结论 |
| `reviews/PANEL-REVIEW.md` | Coordinator | 汇总 + 验证维度分组表 + gate 记录 |

### 8.2 论点条目 schema（三个 reviewer 共用）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `claim_id` | string | 是 | `A-01` / `C-01` / `J-01` |
| `round` | enum | 是 | `opening` / `rebuttal` |
| `stance` | enum | 是 | `for` / `against` / `neutral` |
| `claim` | string | 是 | 一句话论点，不改写对方原话 |
| `severity` | enum | 否 | `blocker` / `major` / `minor`（仅 Critic 必填） |
| `code_evidence` | string[] | 是 | `file:line` 或 GitNexus 结果；无则写 `none` 并降级 |
| `web_evidence` | string[] | 是 | URL + 来源性质；必须 ≥1 |
| `mitigation` | string | 否 | Critic 每条必填；Advocate 可选 |
| `acknowledged_strongest` | string | 否 | Round 2 必填，逐字承认对方最强一点 |
| `confidence` | enum | 是 | `high` / `medium` / `low` |

### 8.3 Judge 逐条处理结果 schema

| 字段 | 说明 |
|---|---|
| `claim_id` | 对应的 Critic / Advocate 论点 ID |
| `outcome` | `采纳为修订项` / `已有缓解` / `接受风险` / `驳回` / `升级给用户` |
| `reason` | 理由，必须带证据 |
| `given_up` | 若接受风险或驳回，写清放弃了什么；must / 范围 / 保护措施不得由此字段放弃 |

### 8.4 汇总报告骨架（按验证维度分组）

```markdown
# Panel Review — <评审对象>

## 0. 路由与范围
一句话：选了哪条路、为什么。记录 commit 与未提交状态。

## 1. 共同前提审查（Judge）
| 前提 | 来源 | 验证状态 | 现实失败路径 | 若错则裁决如何翻转 |

## 2. 支持方论点
| id | 论点 | 代码证据 | 行业证据 | 承认的局限 |

## 3. 反对方论点
| id | 严重度 | 论点 | 代码证据 | 缓解方案 |

## 4. 逐条处理结果
| claim_id | outcome | reason | given_up |

## 5. 裁决
Verdict: PROCEED | CONDITIONAL | BLOCK
Status: READY_FOR_IMPLEMENTATION | NEEDS_EVIDENCE | NEEDS_USER_DECISION | DRAFT
Decision criteria / Decisive arguments / Cost of being wrong / What would flip / Confidence & next step

## 6. 验证维度矩阵
| 维度 | 检查项 | 结论 | 证据 |
|---|---|---|---|
| 事实层 | 决定性主张是否都有亲自核过的原始来源 | | |
| 前提层 | 共同前提是否点名并给实测路径 | | |
| 反驳层 | 每条反对意见是否有处理结果、是否承认对方最强点 | | |
| 边界层 | 第二写入方/隐藏消费者/绕过/特殊启动模式是否扫过 | | |
| 合规层 | 法务触发条件是否命中、命中是否拉起 | | |
| 独立性 | 三个新 context 是否互相隔离、`orca agent models` 是否复核过三档指向不同模型家族；若相同则共有盲区限制是否声明 | | |

## 7. Gate 记录
gate_id / question / options / 用户决定 / 时间
```

---

## 9. 硬规则（never）

1. 不得让任何 agent 自行宣布 GO / 放行实现。
2. 不得复用同一个 agent context 扮演多方；不得由方案的作者担任 Judge。（模型档位差异不等于 context 隔离，三个新 context 仍必须独立起。）
3. 不得输出无证据的 🔴/🟠；无证据最高 🟡。
4. 不得写"双方都有道理"式结尾；verdict 必须三选一。
5. 不得以一致意见、报告长度、模型名气代替证据；不得投票。
6. 不得编造数字、法律条款、或不存在的文件行号。
7. 不得在本 skill 内改产品代码、跑生产写操作、下载模型或重跑 GitNexus 索引。
8. 不得跳过 Web 研究（每方 ≥2 次）——除非明确无网络，此时在报告里声明限制。
9. 不得把用户 must、范围或保护措施记为"接受风险"或"已修复"；这些只有用户能放弃。
10. 不得在方案实质变更后复用旧裁决；必须新 run 的独立复核。

---

## 10. 能力来源

本 skill 合并自三个现成 skill 的机制，按本场景裁剪：

| 来源 | 移植了什么 |
|---|---|
| `triumvirate`（corvalis-llc/crow-stack） | Advocate / Analyst / Critic 三立场；并行 subagent；最低 3 次代码检索 + 2 次 Web 检索 + 2 个文件读取；每条批评配缓解；Web 研究非可选 |
| `adversarial-debate`（ameistad/agent-skills） | 两轮辩论（开陈 + 反驳）；反驳必须在原 context 继续；强制逐字承认对方最强一点；Jeff 六段式裁决；用户偏好记录但裁定时要屏蔽 |
| `architecture-consilium`（codealive-ai/pragmatic-orchestration） | 一致只是信号不是证据、不投票；共同前提与失败路径审查；独立 checker 逐条给处理结果；四态 status；逐字冻结请求；READY_FOR_IMPLEMENTATION 不等于授权实现 |

Orca 编排底座：`orchestration` skill（Experimental，需 Settings → Experimental 开启）。三个 worker 用**同一个 agent（claude）的三个不同档位** `--model opus/sonnet/haiku`。**agent 名统一叫 `claude` 只是 Orca 的调用入口，不代表底层是 Claude 模型**；档位是别名，Orca 映射到实际的 provider 模型（本机 2026-12-08 实测 `opus`→kimi-k2.7-code / `sonnet`→deepseek-v4.1-flash / `haiku`→mimo-v2.6-flash / `fable`→glm-5.3-flash，分属四个厂商家族）。因此三角色评审成立，判据是"三档落在不同家族"，不是"模型名叫 Claude"。映射由用户配置、可能变化，每次评审前用 `orca agent models --agent claude` 复核；若三档指向同一模型，报告必须声明共有盲区限制。

---

## 11. 版本记录

| 版本 | 日期 | 修改内容 | 修改依据 |
|---|---|---|---|
| v1.0 | — | 初版：三角色（支持/反对/中立）+ 两轮辩论 + Judge 独立复核 + gate 硬门禁；三 worker 用不同 `--agent`（claude/codex/gemini）规避共有盲区 | 合并 triumvirate / adversarial-debate / architecture-consilium 三套机制 |
| v1.1 | 2026-12-06 | 三 worker 改为同一 agent（claude）的三个 `--model` 档位 opus/sonnet/haiku；启动检查新增 `orca agent models --agent claude` 复核档位映射；法务 worker 改为独立 context 且档位错开；独立性检查与硬规则同步更新；补版本记录 | 用户要求统一用 claude 档位；Orca CLI 指南（`orca skills get orchestration --full` / `worker-start --help` / `agent models`）实测验证档位合法且映射到三个不同模型家族 |
| v1.2 | 2026-12-08 | 修正实测映射：haiku→mimo-v2.6-flash（旧记录误写 glm）、fable→glm-5.3-flash 作法务第四档；明确写死"claude 只是调用入口名、底下是 kimi/deepseek/mimo/glm 四家模型，三角色评审成立"，判据改为"三档落在不同家族"而非"模型名叫 Claude" | 用户指出文心雕龙里虽都叫 claude 但无一是 Claude 模型；`orca agent models --agent claude` 实测复核 |
