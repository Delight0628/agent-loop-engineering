<div align="center">

# 🔄 Agent Loop Engineering 蓝皮书

### *从单 Agent 循环到多 Agent 编排的完整指南*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-blue.svg)](https://github.com/Delight0628/agent-loop-engineering)
[![Language](https://img.shields.io/badge/Language-中文-red.svg)](https://github.com/Delight0628/agent-loop-engineering)
[![Stars](https://img.shields.io/github/stars/Delight0628/agent-loop-engineering?style=social)](https://github.com/Delight0628/agent-loop-engineering)

---

> 📌 **核心洞察：** 2026年，模型写代码的速度已远超人类阅读速度。
> 新的瓶颈是 **人**——坐在循环里一轮轮手打 prompt 的那个人。
> **Loop 的本质是将人类从"打字"解放到"设计循环系统"。**

---

</div>

## ✨ 特性亮点

| 特性 | 说明 |
|:---:|:---|
| 🧠 **核心公式** | `Loop = Cron + Decision-taker + Feedback + Guardrails` |
| 🏗️ **五大构件** | Automations · Worktrees · Skills · Plugins · Sub-agents |
| 🎯 **五步设计法** | 定义 Done → 构建 Context → 执行捕获 → 反馈循环 → 设置护栏 |
| 🔀 **六种编排拓扑** | 流水线 · 协调者-工作者 · 扇出合并 · 生成验证 · 共享状态 · 层级委托 |
| 🛡️ **三道刹车** | 最大迭代 + 无进展检测 + Token 预算上限 |
| 💰 **成本经济学** | Token 消耗分析 + 四大优化策略 |

---

## 🏛️ 架构全景

```
┌─────────────────────────────────────────────────────────────┐
│                   Agent Loop Architecture                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐             │
│   │  定时触发  │───▶│  决策引擎  │───▶│  执行行动  │             │
│   │ (Cron)   │    │ (Decision)│    │ (Action) │             │
│   └──────────┘    └─────┬────┘    └─────┬────┘             │
│        ▲                  │              │                   │
│        │                  ▼              ▼                   │
│        │           ┌──────────┐   ┌──────────┐             │
│        │           │  反馈收集  │◀──│  结果评估  │             │
│        │           │(Feedback) │   │(Evaluate)│             │
│        │           └─────┬────┘   └──────────┘             │
│        │                 │                                  │
│        │          ┌──────┴──────┐                           │
│        │          │             │                           │
│        ▼          ▼             ▼                           │
│   ┌──────────┐ 通过         失败                             │
│   │  护栏检查  │ ──▶ Done    ──▶ 回到决策引擎               │
│   │(Guardrail)│              (下一轮循环)                   │
│   └──────────┘                                              │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                     六种编排拓扑                              │
├─────────────┬─────────────┬─────────────┬──────────────────┤
│  顺序流水线   │  协调者-工作者 │  并行扇出合并 │  生成-验证       │
│  A → B → C  │   Coordinator│    Fan-Out   │  Gen → Verifier │
│             │   / | \      │  / / | \ \  │    ↻           │
│             │  W  W  W     │ A B C D E   │                 │
├─────────────┼─────────────┼─────────────┼──────────────────┤
│  共享状态    │  层级委托     │             │                  │
│  A ↔ Store  │   Director   │             │                  │
│    ↔ B      │  / | \       │             │                  │
│             │ M  M  M      │             │                  │
└─────────────┴─────────────┴─────────────┴──────────────────┘
```

---

## 🚀 快速开始

### 1. 安装 Skill

```bash
# 克隆到 Claude Code skills 目录
cd ~/.claude/skills/
git clone https://github.com/Delight0628/agent-loop-engineering.git
```

或手动复制 `SKILL.md` 到你的 `.claude/skills/` 目录。

### 2. 在 Claude Code 中使用

直接调用命令：

```
/agent-loop-engineering
```

或用自然语言触发：

- *"帮我设计一个 Agent 循环系统"*
- *"loop engineering 是什么？"*
- *"多 agent 编排有哪些拓扑？"*

### 3. 从零设计一个 Loop

```python
# 核心模板：五步设计法
def run_loop(goal, max_turns=15, max_cost_usd=5.0):
    state = State(goal=goal)

    for turn in range(max_turns):
        if state.cost > max_cost_usd:
            return "Stopped: budget exhausted"

        prompt = build_prompt(state)    # Step 2: 构建 Context
        result = agent.run(prompt)      # Step 3: 执行并捕获
        state.update(result)

        if is_done(state):              # Step 1: 定义 Done
            git_commit("Task completed")
            return "Success"

        if state.no_progress_detected():
            return "Stopped: no progress"

    return "Stopped: max iterations reached"  # Step 5: 护栏
```

---

## 📐 五大构件详解

| # | 构件 | 作用 | Claude Code 实现 |
|:---:|:---|:---|:---|
| 1 | **Automations（心跳）** | 定时触发，让 loop 成为真正的循环 | `/loop`、`/schedule`、Hooks |
| 2 | **Worktrees（隔离）** | 并行 Agent 互不踩踏文件 | `--worktree` flag、subagent isolation |
| 3 | **Skills（资产）** | 技能即资产，让循环复利 | `.claude/skills/` + SKILL.md |
| 4 | **Plugins（连接器）** | Agent 操作真实工具 | MCP 协议 |
| 5 | **Sub-agents（分治）** | 写代码的和验证的分离 | subagents + agent teams |

---

## 🔀 六种编排拓扑速览

| 拓扑 | 结构 | 适用场景 | 性能增益 |
|:---|:---|:---|:---|
| **顺序流水线** | `A → B → C` | 严格依赖工作 | — |
| **协调者-工作者** | 星型分发 | 专家领域分工 | 中等 |
| **并行扇出-合并** | 扇出 → 并行 → 合并 | 无依赖子任务 | ⚡ **60-80%** |
| **生成-验证** | `Gen ↔ Verifier` 循环 | 质量关键输出 | 持续迭代 |
| **共享状态** | 多 Agent 读写 Store | 结构化数据协作 | 需防竞态 |
| **层级委托** | Director → Manager → Worker | 多层次复杂任务 | 分层决策 |

---

## 📖 核心洞察

> *"2026年，瓶颈是人——坐在循环里一轮轮手打 prompt 的那个人。"*
> — 杨彧鑫

> *"The loop is plumbing. The asset is the skill it calls."*
> — Matt Van Horn

> *"Prompt 是一步棋，Loop 是一套棋局策略。"*
> — Anil Shekhar

---

## 💡 适用场景

- 🎯 设计新的 Agent 自动化循环
- ⚡ 优化现有 Loop 的成本和性能
- 🔀 选择合适的多 Agent 编排拓扑
- 🛡️ 实现 Loop 的安全护栏
- 📚 理解 Loop Engineering 的核心概念

---

## 🤝 贡献指南

欢迎参与贡献！你可以通过以下方式参与：

1. **Fork** 本仓库
2. **创建** 功能分支 (`git checkout -b feature/amazing-feature`)
3. **提交** 更改 (`git commit -m 'Add amazing feature'`)
4. **推送** 到分支 (`git push origin feature/amazing-feature`)
5. **创建** Pull Request

### 提交 Issue

如果你发现了 Bug 或有改进建议，请提交 [Issue](https://github.com/Delight0628/agent-loop-engineering/issues)。

---

## 📚 参考资料

- **原作者：** 杨彧鑫（B站/视频号：[@杨彧鑫AI](https://space.bilibili.com)，公众号：激波之影）
- **原版文档：** [飞书文档](https://www.feishu.cn/docx/Agent_Loop_Manual)
- **知识来源：** Addy Osmani、Anil Shekhar、Boris Cherny 等前沿实践者公开分享

---

## 📄 许可证

[MIT License](LICENSE) - 仅供学习参考

---

<div align="center">

**⭐ 如果觉得有用，请给个 Star 支持一下！**

*本文档仅供学习参考，内容基于公开资料整理，不构成任何正式技术建议。*

</div>
