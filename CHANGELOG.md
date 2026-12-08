# 变更历史

## v1.2 (2026-12-08)

**修正映射 + 讲清"claude 只是入口名，底下四家模型"**

- 实测更正档位映射：`opus`→kimi-k2.7-code、`sonnet`→deepseek-v4.1-flash、`haiku`→mimo-v2.6-flash（旧记录误写为 glm-5.3-flash）、`fable`→glm-5.3-flash。
- 法务第四档建议用 `fable`，与前三家错开。
- 明确写死：agent 名统一叫 `claude` 只是 Orca 的调用入口，**不代表底层是 Anthropic Claude 模型**；三角色评审的判据是"三档落在不同模型家族"，不要求模型名叫 Claude。
- 启动检查、编排命令注释、§10 能力来源、SKILL.md 版本表同步更正。

**依据**：用户指出文心雕龙里虽都叫 claude 但无一是 Claude 模型，实际是 deepseek/glm/kimi/mimo；`orca agent models --agent claude` 实测复核确认四个档位分属四个厂商家族，三角色对抗评审成立。

## v1.1 (2026-12-06)

**三模型家族 → 同一 agent 的不同档位**

- 三个 worker 从 `--agent claude/codex/gemini` 改为 `--agent claude --model opus/sonnet/haiku`。
- 启动检查新增 `orca agent models --agent claude`，复核档位别名当前指向的 provider 模型；若三档指向同一模型，报告必须声明共有盲区限制。
- §4.1 编排命令更新为实测合法的 `--model` 参数（按 Orca CLI 指南 `orca skills get orchestration --full` 与 `worker-start --help` 验证）。
- §6 法务 reviewer 从"独立 agent"改为"独立 context，档位与前三方错开"。
- §8.4 独立性检查、§9 硬规则第 2 条、§10 能力来源同步更新。
- README.md、CHANGELOG.md 新建；SKILL.md 加 frontmatter `version: 1.1.0` 与版本记录节。

**依据**：用户要求统一用 claude 档位；本机实测 `opus`→kimi-k2.7-code、`sonnet`→deepseek-v4.1-flash、`haiku`→glm-5.3-flash，三个不同模型家族，改动未牺牲评审独立性。

## v1.0 (初始版本)

初版建立：

- 三角色对抗评审：Advocate（支持）/ Critic（反对）/ Judge（中立兼裁定），按需拉起 Legal（法务）。
- 两轮辩论：开陈 + 反驳，反驳必须在原 context 继续，强制逐字承认对方最强一点。
- Judge 独立复核：共同前提审查、逐条处理反对意见（五选一）、Jeff 六段式裁决。
- 硬门禁：verdict 三选一（PROCEED / CONDITIONAL / BLOCK）+ status 四态，GO / NO-GO 由用户本人经 `gate-create` 确认。
- 三个 worker 用不同 `--agent`（claude/codex/gemini）规避同模型共有盲区。
- Grounding 冻结证据包：三方共享同一份原文、must 清单、现状证据、边界、已知未知、commit 状态。
- 能力来源：合并 `triumvirate` / `adversarial-debate` / `architecture-consilium` 三套机制。
