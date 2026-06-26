# 全局对比：8 个自进化 AI 系统的设计光谱

> 从 `agent-frameworks/` 到 `quant-trading/` 到 `system-tools/`，加上已安装的 self-improving-skills 插件

---

## 一、进化机制光谱

将 8 个系统按"进化机制的激进程度"排列：

```
保守（不改变系统本身）                         激进（系统自我改写）
────────────┼──────────┼──────────┼──────────┼──────────→

Curator     Distiller   Feedback   GEP        RSI        Self-Modify
（清理旧技能） （写新技能）  Descent   （基因+胶囊）（自审计）   （改源码）
                            +种群

self-        self-       EvoSkill   Evolver    GBase      Ouroboros
improving-   improving-  SkillRL               (规划中)    ClawQuant
skills       skills      AgentQuant                      (Evolution
(curator)    (distiller) fincrew                          mode)
```

## 二、八个维度对比

| | self-improving-skills | EvoSkill | SkillRL | ouroboros | evolver | gbase | hermes-agent | quant cluster |
|---|---|---|---|---|---|---|---|---|
| **进化载体** | SKILL.md | SKILL.md + prompt | JSON skill bank | 源码文件 | Gene+Capsule | experience + neocortex | Skills dir | 交易记录+策略 |
| **进化触发** | Stop hook | 手动 benchmark | RL val failure | 任务后 LLM 判断 | 信号检测+管线 | （规划中） | cron/webhook | 交易完成 |
| **评估方式** | 人工判断 | val 集跑分 | RL reward | LLM safety check | 沙箱执行+Capsule | 三臂质量门 | 人工+自动化 | 回测+实盘 |
| **种群管理** | 单技能线性 | Frontier top 3 | 单 SKILLBANK | 无 | epigenetic marks | 衰减（200条） | 文件系统 | SQLite/JSONL |
| **维护机制** | curator 状态机 | 无 | 训练结束即停 | improvement backlog | Hub 同步 | 衰减淘汰 | 7天 curator | 经验淘汰 |
| **知识共享** | Team repo sync | 无 | HF 模型权重 | OuroborosHub | EvoMap Hub | Glink | 开源社区 | GitHub |
| **安全机制** | 备份+回滚 | 无 | 无 | 硬沙箱+双层审查 | 沙箱+constraints | path_safety | 权限系统 | 沙箱/Evolution mode |
| **成熟度** | v0.9.2 生产可用 | 研究原型 | 论文+完整代码 | v6.47 桌面应用 | 论文+商业生态 | 愿景阶段 | 生产平台 | 研究到实盘 |
| **代码量** | ~1500 行 Python | ~7000 行 Python | ~20000 行 Python | ~80000 行 Python | ~30000 行 JS | ~15000 行 Python | ~700000 行 Python | 各异 |

## 三、核心设计模式的继承关系

```
Nous Research Hermes Agent (2026.03)
    │
    ├──→ self-improving-skills (2026.06)
    │      移植：procedural memory + curator loop
    │      放弃：daemon fork / FTS5 search / MEMORY.md
    │
    └──→ fincrew (2026.04)
           继承：multi-agent 编排模式

Sentient Labs GEPA
    │
    └──→ EvoSkill
          扩展：单文件优化 → 完整 agent program 进化

aiming-lab SkillRL
    │
    └── 独立发展：RL + SKILLBANK 路线

EvoMap Evolver
    │
    └── 独立发展：GEP 基因编程路线

Ouroboros / GBase
    │
    └── 独立发展：哲学驱动的自我改写路线
```

## 四、每个系统最值得学走的设计

| 系统 | 最值得学走的设计 | 一句话 |
|------|-----------------|--------|
| **self-improving-skills** | Nudge-once + fail-safe hook | "用 transcript JSONL 的实际结构做判断，任何异常都 fallback 到 approve" |
| **EvoSkill** | Feedback Descent 算法 | "失败时累积反馈，成功时清空历史——133 行代码" |
| **SkillRL** | 分层 SKILLBANK + 动态更新 | "general skills + task-specific skills + mistakes，LLM 分析失败→生成新技能" |
| **ouroboros** | 宪法治理 + 后台意识 | "Agent 不只是工具，是有身份、有记忆、会主动思考的数字存在" |
| **evolver** | Gene + Capsule 分离 | "假设和实验证据分开存储，表观标记控制基因表达" |
| **gbase** | 三层认知沉淀 | "经验(what)→认知(why)→策略(how)，逐层升维抽象" |
| **hermes-agent** | Footprint Ladder | "核心窄，能力在边缘——每个新增 core tool 都是成本" |
| **quant cluster** | 交易学习闭环 | "每笔交易→学习记录→replay→归因→promote only if better" |

## 五、理想的自进化系统（综合设计）

如果把这些设计融合到一个系统里：

```
┌─────────────────────────────────────────────┐
│           理想的自进化 Agent 框架              │
│                                              │
│  触发层（hermes + self-improving-skills）     │
│  ├── cron/webhook 定时任务                    │
│  ├── Stop hook 复杂度检测                     │
│  └── 后台意识主动发现改进机会                   │
│                                              │
│  进化载体（evolver）                          │
│  ├── Gene = 改进假设（结构化 JSON）            │
│  ├── Capsule = 实验证据（带 outcome 评分）      │
│  └── Epigenetic marks = 激活/抑制控制          │
│                                              │
│  进化算法（EvoSkill + SkillRL）               │
│  ├── Feedback Descent: 成对比较 + 历史反馈     │
│  ├── Frontier population: 保留 top 3 多样种群  │
│  └── Dynamic update: RL 失败→新 Gene          │
│                                              │
│  认知沉淀（gbase）                             │
│  ├── L1 经验: 自动从 tool call 提取            │
│  ├── L2 概念: LLM 蒸馏为跨场景抽象             │
│  └── L3 策略: 定期整合为可执行改进              │
│                                              │
│  治理系统（ouroboros + hermes）                │
│  ├── 宪法: 定义不可违背的原则                   │
│  ├── Footprint Ladder: 控制进化范围             │
│  └── 安全: 硬沙箱 + LLM 审查 + 回滚             │
│                                              │
│  维护系统（self-improving-skills）             │
│  ├── Usage tracking: 每次使用都计数             │
│  ├── 时间淘汰: active→stale→archived           │
│  └── Pin/promote: 人类控制的例外               │
└─────────────────────────────────────────────┘
```

## 六、对 self-improving-skills 的具体改进建议

基于上述分析，当前正在运行的 self-improving-skills 可以引入：

| 改进 | 来源 | 可行性 |
|------|------|--------|
| Feedback Descent 优化 distiller prompt | EvoSkill | 高——手动跑几轮对比 |
| Capsule 式 outcome 记录 | evolver | 中——在 usage_store 加 outcome 字段 |
| 三层认知沉淀 | gbase | 中——distiller 输出分 L1/L2/L3 |
| 后台主动蒸馏（不只靠 Stop hook） | ouroboros | 低——Claude Code 无后台进程模型 |
| Frontier 种群（保留 top 3 变体） | EvoSkill | 低——技能文件非结构化，难做 A/B |

---

## 七、笔记索引

| 文件 | 主题 |
|------|------|
| [feedback-descent.md](feedback-descent.md) | EvoSkill 核心算法：133 行通用文本优化 |
| [self-improving-skills-core.md](self-improving-skills-core.md) | self-improving-skills 全链路：4 hook + distiller + curator |
| [skillrl-core.md](skillrl-core.md) | SkillRL：RL + SKILLBANK + 动态更新 |
| [ouroboros-core.md](ouroboros-core.md) | Ouroboros：宪法+意识+自我改写 |
| [gbase-core.md](gbase-core.md) | GBase：三层沉淀+质量门+（规划中的）RSI |
| [evolver-core.md](evolver-core.md) | Evolver：Gene+Capsule+表观遗传 |
| [hermes-agent-core.md](hermes-agent-core.md) | Hermes：Footprint Ladder+Skills 系统 |
| [quant-trading-cluster.md](quant-trading-cluster.md) | 量化交易集群：自进化在金融的 5 种应用 |
