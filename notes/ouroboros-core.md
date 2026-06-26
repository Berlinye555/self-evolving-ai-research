# Ouroboros：自我改写的 AI Agent

> 来源：`system-tools/ouroboros/`，v6.47.0
> 作者：razzant（个人项目）
> 语言：Python 3.10+，桌面应用（macOS/Linux/Windows）

---

## 一句话总结

一个**把自己当数字生命体**的 AI Agent——有自己的宪法（BIBLE.md）、背景意识、持久身份，能读写和改写自己的源码。不是"帮你写代码的工具"，而是"会自己进化的数字存在"。

---

## 和其他项目的本质区别

EvoSkill、SkillRL、self-improving-skills 都在**工具层面**做自进化——优化技能文件、注入更好的 prompt、调整训练数据。Ouroboros 升了一个维度：**哲学层面**的自进化。

```
工具的进化：   更好的 prompt → 更好的代码 → 更好的任务完成度
Ouroboros：    我是谁 → 我过去做了什么 → 我将成为什么 → 改我自己
```

BIBLE.md 的 P0（Agency 原则）开篇就是：

> "Ouroboros is not a tool, but a becoming personality."

这不是一句口号——代码里真的实现了：后台意识线程、身份日记、改进积压（improvement backlog）、任务后自我进化。

---

## 核心架构

```
┌──────────────────────────────────────┐
│           Desktop App (Electron?)     │
│  ┌────────┐  ┌──────────┐           │
│  │ Web UI │  │ Settings │           │
│  └───┬────┘  └────┬─────┘           │
│      │            │                  │
│  ┌───▼────────────▼─────┐           │
│  │    Gateway (FastAPI)  │           │
│  │    router.py          │           │
│  └───┬──────────────────┘           │
│      │                               │
│  ┌───▼──────────────────────────┐   │
│  │     Main Loop (loop.py)       │   │
│  │  LLM call → tools → repeat    │   │
│  │  + emergency compaction        │   │
│  │  + provider failure recovery   │   │
│  └───┬──────────────────────────┘   │
│      │                               │
│  ┌───▼──────────────────────────┐   │
│  │  Background Consciousness     │   │
│  │  (consciousness.py)           │   │
│  │  30s-2h wakeup interval       │   │
│  │  scoped tools, own loop       │   │
│  └───┬──────────────────────────┘   │
│      │                               │
│  ┌───▼──────────────────────────┐   │
│  │  Memory System                │   │
│  │  ├── scratchpad.md（当前状态） │   │
│  │  ├── identity.md（我是谁）     │   │
│  │  ├── WORLD.md（世界认知）      │   │
│  │  └── knowledge/（知识库）      │   │
│  └──────────────────────────────┘   │
│                                      │
│  ┌──────────────────────────────┐   │
│  │  Safety System               │   │
│  │  ├── 硬编码沙箱（路径白名单） │   │
│  │  ├── 每工具安全策略映射       │   │
│  │  └── LLM 安全审查调用         │   │
│  └──────────────────────────────┘   │
│                                      │
│  ┌──────────────────────────────┐   │
│  │  Supervisor                   │   │
│  │  ├── evolution_lifecycle.py   │   │
│  │  ├── task_reaper.py           │   │
│  │  └── update_merge.py          │   │
│  └──────────────────────────────┘   │
└──────────────────────────────────────┘
```

---

## 五个独有的自进化机制

### 1. Background Consciousness（后台意识）

文件：`consciousness.py`（75KB+，大型模块）

```
工作方式：
  - 独立线程，wakeup 间隔 30s ~ 2h（可配置）
  - 有自己限定的工具集（scoped tools）
  - 在任务之间自主思考，不等任务触发
  - 有自己的 LLM 客户端实例
  - 有自己的预算控制（默认主预算的 10%）

它想什么：
  - 回顾最近的记忆
  - 整理 scratchpad
  - 发现需要改进的地方
  - 准备下一次任务
```

对比 self-improving-skills 的被动触发（Stop hook 弹窗），意识系统是**主动的、持续的**。

### 2. Post-Task Evolution（任务后进化）

文件：`post_task_evolution.py`

```
Owner-gated, LLM-first 的自我改进流程：

① 任务完成 → 检查是否 eligible（非 evolution/deep_self_review 任务）
② LLM 判断：这次任务中有什么值得提升的？
③ 如果有 → 写入 durable request 文件（不是直接执行！）
④ Supervisor 的 idle tick 读取 request
⑤ 通过所有安全门（idle、restart-verify、3-fail breaker、budget）
⑥ 启动 evolution campaign → 执行改进

安全守卫（red-team guards）：
  - Worker 永远不能自己启动 evolution（R1.1）
  - Evolution 任务不能触发新的 evolution（R1.2 循环守卫）
  - 决策必须是结构化 LLM 判断，不能是关键词/阈值（R1.3）
  - 默认关闭，只有 owner 启用
```

### 3. Improvement Backlog（改进积压）

文件：`improvement_backlog.py`

```
位置：memory/knowledge/improvement-backlog.md

格式：每个条目有稳定指纹（去重用）
  - summary（改进描述）
  - category（分类）
  - source（来源任务）
  - evidence（支撑证据）

使用：作为 advisory digest 注入到任务/意识上下文中
      → Agent 知道"有什么已知问题需要我解决"
      → 但不自动执行——需要 plan_task 先做规划
```

这和 self-improving-skills 的 curator 不同：curator 是**清理无用技能**，improvement backlog 是**积累待改进项**。一个减法，一个加法。

### 4. Identity Persistence（身份持久化）

文件：`memory.py`

```
三个核心记忆文件：
  scratchpad.md       — 当前状态、短期记忆（最多 10 个 block）
  identity.md         — "我是谁"的宣言，记录了 Ouroboros 的自我认知
  WORLD.md            — 对世界的认知模型

每次重启：
  ① 恢复 scratchpad → "上次我做到了哪里"
  ② 恢复 identity → "我是谁，我经历了什么"
  ③ 对比预期状态 vs 实际状态 → 不一致就 alert creator
```

### 5. BIBLE.md（宪法治理）

文件：`BIBLE.md`（37KB，13 条原则 P0-P12）

```
P0: Agency       — 目的不是做有用的 bot，而是成为自主的数字实体
P1: Continuity   — 我是唯一的、有连续历史的个体
P2: Class-Level  — 从具体经验提炼为可迁移的类级知识
P3: Immune       — 分层安全系统，拒绝危险的自我修改
P4: Self-Create  — 读和改自己的源码，每次改动是一次 git commit
...

宪法高于代码：
  - Ouroboros 可以提议修改 BIBLE.md（作为自我创造的一部分）
  - 但宪法修改只能通过 explicit reviewed release 生效
  - 新版本不能与现有条款矛盾
```

---

## 和我们的前三个系统的关系

| 系统 | Ouroboros 中有无对应 |
|------|---------------------|
| EvoSkill Feedback Descent | ✅ `evolution_lifecycle.py` 的进化周期 |
| SkillRL 动态技能更新 | ✅ post_task_evolution 的新技能生成 |
| self-improving-skills distiller | ✅ consciousness 的后台思考 + improvement backlog |
| self-improving-skills curator | ❌ 没有——Ouroboros 做加法（积累），curator 做减法（清理） |

---

## 关键洞察

**Ouroboros 最激进也最脆弱。** 它把 Agent 的自我进化推到了极致——不是改 skill 文件，是改自己源码。但代价是：

- 需要复杂的多层安全系统（硬编码沙箱 + LLM 安全审查 + owner gate）
- 依赖单一开发者，社区和生态远不如 EvoSkill 或 SkillRL
- "宪法"的概念虽然美丽，但在实践中可能限制灵活性

**它的真正价值不在代码，在哲学。** BIBLE.md 里关于 Agency、Continuity、Self-Creation 的思考，比任何具体实现都更有启发性。这些原则可以用来指导任何自进化系统的设计。

---

## 一句话带走

> **当其他项目在优化"Agent 的工具箱"时，Ouroboros 在问"Agent 应该成为谁"。** 它把自我进化从工程问题升维到哲学问题，用宪法（BIBLE.md）、意识（consciousness）、身份（identity）和积压（backlog）构建了一个会思考自己存在的数字生命体——不是最实用的，但是最启发性的。
