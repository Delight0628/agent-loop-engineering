# Agent Loop Engineering 蓝皮书

> Claude Code Skill | 从单 Agent 循环到多 Agent 编排的完整教程

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 快速开始

### 安装 Skill

```bash
# 克隆到 Claude Code skills 目录
cd ~/.claude/skills/
git clone https://github.com/Delight0628/agent-loop-engineering.git
```

或手动复制 `SKILL.md` 到你的 `.claude/skills/` 目录。

### 使用方法

在 Claude Code 中直接调用：

```
/agent-loop-engineering
```

或自然语言触发：

- "帮我设计一个 Agent 循环系统"
- "loop engineering 是什么？"
- "多 agent 编排有哪些拓扑？"

## 内容概览

### 核心公式

```
Loop = Cron + Decision-taker + Feedback + Guardrails
```

### 五大构件

| 构件 | 作用 | 实现方式 |
|------|------|----------|
| **Automations** | 定时触发，让 loop 成为真正的循环 | `/loop`、`/schedule`、Hooks |
| **Worktrees** | 并行 Agent 互不踩踏文件 | `--worktree`、subagent isolation |
| **Skills** | 技能即资产，让循环复利 | `.claude/skills/` + SKILL.md |
| **Plugins** | Agent 操作真实工具 | MCP 协议 |
| **Sub-agents** | 写代码的和验证的分离 | subagents + agent teams |

### 五步设计法

1. **定义 "Done"** — 先写停止条件（不是脑补）
2. **构建 Context** — 自动从系统状态组装 prompt
3. **执行并捕获** — 失败输出是下一轮的原材料
4. **用反馈启动循环** — 通过→停止，失败→继续
5. **设置护栏** — max_turns + 无进展检测 + 预算上限

### 六种编排拓扑

1. **顺序流水线** — 严格依赖的工作
2. **协调者-工作者** — 专家领域分工
3. **并行扇出-合并** — 无依赖子任务（提速 60-80%）
4. **生成-验证** — 质量关键的输出
5. **共享状态** — 多 Agent 读写同一数据
6. **层级委托** — 多层次复杂任务

## 核心洞察

> "2026年，瓶颈是人——坐在循环里一轮轮手打 prompt 的那个人。"
> — 杨彧鑫

> "The loop is plumbing. The asset is the skill it calls."
> — Matt Van Horn

> "Prompt 是一步棋，Loop 是一套棋局策略。"
> — Anil Shekhar

## 适用场景

- 设计新的 Agent 自动化循环
- 优化现有 Loop 的成本和性能
- 选择合适的多 Agent 编排拓扑
- 实现 Loop 的安全护栏
- 理解 Loop Engineering 的核心概念

## 参考资料

- **原作者：** 杨彧鑫（B站/视频号：@杨彧鑫AI，公众号：激波之影）
- **原版文档：** [飞书文档](https://www.feishu.cn/docx/Agent_Loop_Manual)
- **知识来源：** 前沿实践者公开分享、官方文档、实测整理

## 贡献

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License - 仅供学习参考

---

**注意：** 本文档仅供学习参考，内容基于公开资料整理，不构成任何正式技术建议。
