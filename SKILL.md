---
name: agent-loop-engineering
description: Agent Loop Engineering 知识库 - 涵盖 Loop 架构、五步设计法、六种编排拓扑、成本优化与实战案例。适用于设计、构建和优化 AI Agent 自动化循环系统。
triggers:
  - "agent loop"
  - "loop engineering"
  - "设计 agent 循环"
  - "多 agent 编排"
  - "loop 架构"
  - "agent 自动化"
---

# Agent Loop Engineering 蓝皮书

> From Single Agent Loops to Multi-Agent Orchestration: The Definitive Guide to Loop Engineering
> 原作者：杨彧鑫（B站/视频号：@杨彧鑫AI，公众号：激波之影）

## 核心公式

```
Loop = Cron + Decision-taker + Feedback + Guardrails
```

**关键认知：** 2026年，模型写代码的速度已经远超人类阅读速度。新的瓶颈是"人"——坐在循环里一轮轮手打 prompt 的那个人。Loop 的本质是将人类从"打字"解放到"设计循环系统"。

---

## 第一部分：Loop 基础架构

### 五大构件（Addy Osmani, Google Chrome 团队）

| # | 构件 | 作用 | Claude Code 实现 | Codex 实现 |
|---|------|------|-----------------|-----------|
| 1 | **Automations（心跳）** | 定时触发，让 loop 成为真正的循环 | `/loop`、`/schedule`、Hooks、GitHub Actions | Automations tab + Triage Inbox |
| 2 | **Worktrees（隔离）** | 并行 Agent 互不踩踏文件 | `--worktree` flag、subagent isolation: worktree | 内建 worktree 支持 |
| 3 | **Skills（资产）** | 技能即资产，让循环复利 | `.claude/skills/` + SKILL.md | `.codex/skills/` + `$skill-name` |
| 4 | **Plugins/Connectors** | Agent 操作真实工具（GitHub、Slack、DB） | MCP 协议 | MCP 协议 |
| 5 | **Sub-agents（分治）** | 写代码的和验证的分离 | subagents + agent teams | TOML agents 定义 |

**第六：Memory（记忆层）** — 一个 Markdown 文件、一个 Linear 看板，任何存在对话之外的东西。模型每轮都会遗忘，仓库不会。

### 五步设计法（Anil Shekhar 方法论）

**核心类比：** Prompt 是一步棋，Loop 是一套棋局策略。

#### Step 1: 定义"Done" —— 先写停止条件

```python
def is_done(state):
    """停止条件必须是代码，不是你脑子里的想法"""
    return (
        state.tests_pass and
        state.lint_clean and
        state.coverage > 0.8
    )
```

常见"done"定义：
- 测试全部通过
- 输出匹配 JSON Schema
- 评分超过阈值
- CI 流水线绿色

#### Step 2: 构建 Context，而非手写指令

```python
def build_prompt(state):
    prompt = f"Goal: {state.goal}\n"
    prompt += f"Files: {state.relevant_files}\n"
    prompt += f"Tools available: {state.tools}\n"
    if state.last_error:
        prompt += f"Last failure: {state.last_error}\n"
    prompt += f"Previous attempts: {state.attempt_history}\n"
    return prompt
```

**关键：** 同一个 `build_prompt` 函数每轮产出不同的 prompt —— 因为背后的 state 在移动。Loop 不变，Context 变。

#### Step 3: 执行并捕获一切

Agent 行动后，必须抓取：
- 代码 diff
- stdout/stderr
- 测试结果
- 系统新状态

**关键：** 失败输出不是终点，是下一轮 prompt 的原材料。

```python
result = agent.run(prompt)
state.update(
    diff=result.diff,
    stdout=result.stdout,
    last_error=result.error if not result.success else None
)
```

#### Step 4: 用反馈启动循环

```python
if is_done(state):
    return "Success"
else:
    state.attempts += 1
    # 失败自动变成下一轮的 prompt 输入，无需人工介入
```

#### Step 5: 设置护栏（Guardrails）

**没有出口的 Loop 不是系统，是永不停止的账单。**

```python
def run_loop(goal, max_turns=15, max_cost_usd=5.0):
    state = State(goal=goal)

    for turn in range(max_turns):
        if state.cost > max_cost_usd:
            return "Stopped: budget exhausted"

        prompt = build_prompt(state)
        result = agent.run(prompt)
        state.update(result)

        if is_done(state):
            git_commit("Task completed")
            return "Success"

        if state.no_progress_detected():  # 连续两轮相同错误
            return "Stopped: no progress"

    return "Stopped: max iterations reached"
```

**三道刹车：**
1. 最大迭代次数（通常 15-50）
2. 无进展检测（fingerprint 相同的 tool call 重复出现）
3. Token/美元预算上限

---

## 第二部分：多 Agent 编排

### 为什么需要多 Agent

单 Agent 的三个硬限制：
1. **上下文饱胀：** 所有中间结果挤占窗口，Agent 在自己的历史里推理而非面对实际问题
2. **串行瓶颈：** 200 文件迁移本可并行，单 Agent 串行跑几小时
3. **脆弱恢复：** 中途崩溃整个任务重启，无检查点

### 六种编排拓扑

#### 拓扑 1: 顺序流水线（Sequential Pipeline）

```
Agent A → Agent B → Agent C
```

- **适用：** 工作严格依赖，每步必须在下步开始前完成
- **失败模式：** 延迟累积，Agent B 慢则整条管线等待
- **禁用于：** 有独立并行路径的工作

#### 拓扑 2: 协调者-工作者（Centralized Orchestrator）

```
        Coordinator
       / | \
  Worker Worker Worker
```

- **适用：** 工作可分解为不同专家领域，路由逻辑在计划时已知
- **关键规则：** 协调者只做分发和路由，绝不做领域逻辑，否则其上下文膨胀成单 Agent 瓶颈
- **失败模式：** 协调者单点故障，上下文漂移则整个系统退化

#### 拓扑 3: 并行扇出-合并（Parallel Fan-Out/Fan-In）

```
         Fan-Out
      / / | | \ \
     A  B  C  D  E
      \ \ | | / /
         Merge
```

- **适用：** 子任务间无依赖，典型：审计 200 文件、查询多数据源
- **性能：** 并行执行将处理时间削减 60-80%
- **失败模式：** Merge 逻辑是难点，Agent 返回不一致 schema 或矛盾结论时，朴素合并产出垃圾。必须在扇出前定义输出契约

#### 拓扑 4: 生成-验证（Generator-Verifier）

```
Generator → Verifier → (pass/fail) → Generator → ...
```

- **适用：** 输出质量关键且评判标准可明确写出（安全审计、迁移计划、测试用例）
- **关键：** 验证标准写成可检查规则，如果验证器标准模糊，它就变成橡皮图章
- **本质：** 这就是 Loop 的核心模式在多 Agent 层面的映射

#### 拓扑 5: 共享状态（Shared State）

```
Agent A ↔ [Shared Store] ↔ Agent B
              ↓
```

- **适用：** 多个 Agent 需要读写同一份结构化数据
- **失败模式：** 竞态条件、schema 漂移、状态不一致
- **最佳实践：** 用 Git 或数据库作为 Shared Store，添加乐观锁或版本号

#### 拓扑 6: 层级委托（Hierarchical Delegation）

```
        Director
       /   |   \
   Manager Manager Manager
   / | \   |   / | \
  W  W  W  W  W  W  W
```

- **适用：** 工作可分解为多个层次，每个层次有独立的上下文和决策
- **优势：** 每个 Manager 维护自己的上下文，减少单点压力
- **失败模式：** 层级过深导致信息传递延迟和失真

---

## 第三部分：成本经济学与避坑

### Token 消耗分析

**单次 Loop 成本公式：**
```
Cost = (Input Tokens × Price + Output Tokens × Price) × Turns
```

**典型数据（以 Claude Sonnet 为例）：**
- 单轮：~$0.05-0.15
- 15轮循环：~$0.75-2.25
- 50轮复杂任务：~$2.50-7.50

### 优化策略

1. **渐进式上下文：** 每轮只注入必要信息，而非全量历史
2. **早期退出：** 前几轮用快速模型验证方向，确认后再用强模型
3. **批量处理：** 识别可并行的子任务，用 worktree 隔离执行
4. **缓存复用：** 将成功模式沉淀为 Skills，避免重复推理

### 常见陷阱

1. **无护栏 Loop：** 没有 max_turns 和 cost_limit，一个失败的循环可能烧掉 $50+
2. **自我审计：** 让同一个 Agent 验证自己的代码，宽容性问题导致遗漏 bug
3. **上下文爆炸：** 20 轮后 context window 被历史填满，新信息无法注入
4. **过度设计：** 简单任务强行多 Agent 编排，协调成本超过收益

---

## 第四部分：Open Loop vs Closed Loop

### Closed Loop（推荐起步）

- **特征：** 有明确停止条件、固定迭代上限、人工触发
- **适用：** 代码生成、测试修复、文档更新
- **优势：** 成本可控、结果可预测

### Open Loop（进阶）

- **特征：** 持续运行、事件触发、自主决策
- **适用：** 监控告警、自动响应、24/7 运维
- **风险：** 需要更强的护栏和监控机制

---

## 第五部分：工具速查

### Claude Code 命令

| 命令 | 用途 |
|------|------|
| `/loop` | 启动单 Agent 循环 |
| `/goal` | 持续运行直到条件满足（独立验证模型） |
| `/schedule` | 跨会话持久任务，关机后云端运行 |
| `--worktree` | Git worktree 隔离并行 Agent |
| `subagent isolation: worktree` | 子 Agent 隔离模式 |

### 设计清单（从零开始）

1. **定义 Done：** 用代码写出停止条件，不是脑补
2. **构建 Context 函数：** 自动从系统状态组装 prompt
3. **设置三道刹车：** max_turns + 无进展检测 + 预算上限
4. **选择拓扑：** 根据任务依赖关系选择合适的编排模式
5. **设计记忆层：** 用 CLAUDE.md、Skills、Git 持久化关键信息

---

## 附录：关键引用来源

- **Addy Osmani** (Google Chrome 团队)：Loop 五大构件
- **Anil Shekhar**：五步设计法结构化方法论
- **Boris Cherny**：30天内 250 个 PR 的实践案例
- **Geoffrey Huntley**：Ralph Loop 概念
- **Matt Van Horn**："The loop is plumbing. The asset is the skill it calls."
- **Peter Steinberger**：Loop 功能清单

---

## 何时使用此 Skill

当需要：
- 设计新的 Agent 自动化循环
- 优化现有 Loop 的成本和性能
- 选择合适的多 Agent 编排拓扑
- 实现 Loop 的安全护栏
- 理解 Loop Engineering 的核心概念

---

*知识来源：前沿实践者公开分享、官方文档、实测整理*
*仅供学习参考，不构成任何正式技术建议*
