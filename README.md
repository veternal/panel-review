# panel-review

开工之前的"挑刺大会"：把需求条目或实施方案交给三个互相独立的评审者——一个专门辩护、一个专门挑刺、一个中立裁定——两轮辩论后给出带证据的裁决，最后卡一道**必须本人确认**的门禁。

评的是**计划**，不是代码 diff。不写产品代码，不启动实现。

- 当前版本：**1.2.0**
- 变更历史：[CHANGELOG.md](CHANGELOG.md)
- 上游可接 `requirements-design`（需求细化）；下游接实现环节，由 gate 控制放行

## 三个角色

| 角色 | 立场 | Orca 启动参数 |
|---|---|---|
| Advocate 支持方 | 为方案辩护，但诚实；提前反驳可预见的批评 | `--agent claude --model opus` |
| Critic 反对方 | 建设性找弱点；每条批评必须配一个缓解方案 | `--agent claude --model sonnet` |
| Judge 中立兼裁定 | 不下场辩论；审查共同前提、逐条处理反对意见、给裁决 | `--agent claude --model haiku` |
| Legal 法务（按需） | 数据合规、出境、IP 披露边界 | 独立 context，`--model fable`（建议） |

三个 worker 各占一个独立 worktree、三个全新 agent context。**agent 名统一叫 `claude` 只是 Orca 的调用入口，不代表底层是 Claude 模型**——档位 `opus/sonnet/haiku` 是别名，实际指向不同厂商的模型。本机实测映射：

| 档位 | 实际模型 | 厂商家族 |
|---|---|---|
| `opus` | kimi-k2.7-code | Kimi |
| `sonnet` | deepseek-v4.1-flash | DeepSeek |
| `haiku` | mimo-v2.6-flash | MiMo |
| `fable` | glm-5.3-flash | GLM（建议给法务） |

**所以三角色评审完全成立**：判据是"三档落在不同模型家族"，不是"模型名叫 Claude"。别名映射由用户配置、可能变化——每次评审前用 `orca agent models --agent claude` 复核；若三档指向同一模型，报告须声明共有盲区。

## 安装

把整个目录放到技能目录下，两种常见位置任选：

```bash
# Claude Code / 通用 .agents 约定
git clone https://github.com/veternal/panel-review.git ~/.agents/skills/panel-review

# WorkBuddy 用户级技能
git clone https://github.com/veternal/panel-review.git ~/.workbuddy/skills/panel-review
```

技能列表在会话启动时加载，**装完请新开一个对话**。如果新会话没识别到，用兜底指令：

```
读取 <技能目录>/SKILL.md 并按其中的流程执行，评审对象：<方案或需求文档>
```

## 前置条件

| 检查项 | 要求 |
|---|---|
| Orca | 已安装，`orca` 可用（CLI 在安装目录 `resources/bin`） |
| 实验开关 | Settings → Experimental → Orchestration 打开 |
| 模型档位 | `orca agent models --agent claude` 确认 opus/sonnet/haiku 指向不同模型家族 |
| 工作区 | 无未提交改动干扰（commit 与 dirty 状态记进评审包） |

## 触发

在 Orca **主对话**里发起（不是群里的某个 bot 对话）。把要评的方案贴进去，然后说：

```
用 panel-review 三角色对抗评审这份方案
```

触发词：`panel-review` / `三角色评审` / `对抗评审` / `方案评审` / `需求评审`。

## 产出

| 文件 | 作者 | 内容 |
|---|---|---|
| `reviews/advocate.md` | Advocate | 开陈 + 反驳 + 检索记录 |
| `reviews/critic.md` | Critic | 开陈 + 反驳 + 分级风险与缓解 + 共同前提 |
| `reviews/judge.md` | Judge | 权衡 + 共同前提审查 + 逐条处理结果 + 裁决六段式 |
| `reviews/legal.md` | Legal（按需） | 合规结论 |
| `reviews/PANEL-REVIEW.md` | Coordinator | 汇总 + 验证维度分组表 + gate 记录 |

Judge 的 verdict 三选一：`PROCEED` / `CONDITIONAL` / `BLOCK`。status 四态：`READY_FOR_IMPLEMENTATION` / `NEEDS_EVIDENCE` / `NEEDS_USER_DECISION` / `DRAFT`。

**GO / NO-GO 只能由用户本人经 `gate-create` 确认**，任何 agent 不得自行放行。
