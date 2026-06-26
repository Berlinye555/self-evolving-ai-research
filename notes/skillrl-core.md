# SkillRL：用 RL 训练技能感知的 Agent

> 来源：`agent-frameworks/SkillRL/`，论文 arXiv 2602.08234
> 团队：aiming-lab（NTU 南洋理工等）
> 代码语言：Python，基于 verl（veRL-agent）+ GRPO 训练器

---

## 一句话总结

把 Agent 的历史轨迹（成功+失败）蒸馏成结构化的 JSON 技能库（SKILLBANK），在 RL 训练时将相关技能注入 prompt，并在验证失败时动态生成新技能。技能是纯数据，不是代码。

---

## 核心架构

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Memory Data  │ ──→ │    SFT       │ ──→ │  RL + GRPO   │
│ Generation   │     │ (LLaMA-Factory)│    │  with Skills │
│ (base model) │     │              │     │              │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                 │
                                    ┌────────────▼───────┐
                                    │  Validation Check  │
                                    │  success rate < 0.4?│
                                    └────────┬───────────┘
                                             │ yes
                                    ┌────────▼───────────┐
                                    │  SkillUpdater (o3) │
                                    │  分析失败轨迹       │
                                    │  生成 dyn_NNN 技能  │
                                    │  加入 SKILLBANK     │
                                    └────────┬───────────┘
                                             │
                                             └──→ 回到 RL 训练
```

---

## 三个关键模块

### 1. Skill Generation（技能生成）

文件：`skill_generation/alfworld.py`（392行）

```
输入：memory data（agent 历史轨迹 JSON）
  ├── success trajectories（成功案例）
  └── failure trajectories（失败案例）

处理：
  ① 按任务类型分类（pick_and_place, clean, heat, cool...）
  ② 按成功/失败分离
  ③ 每种分别提取 pattern（steps, planning, mistakes）
  ④ 调用 o3（Azure OpenAI）生成三种技能：

输出：claude_style_skills.json
  ├── general_skills（8-12条，跨任务通用）
  ├── task_specific_skills（每个任务类型 4-6条）
  └── common_mistakes（8-12条，含 why + how_to_avoid）
```

一条技能的 JSON 结构：
```json
{
  "skill_id": "gen_001",
  "title": "Systematic Exploration",
  "principle": "Search every plausible surface exactly once before revisiting...",
  "when_to_apply": "Anytime the goal object count is not yet met..."
}
```

### 2. Skill Retrieval（技能检索）

文件：`agent_system/memory/skills_only_memory.py`（552行）

两种检索模式：

| 模式 | 机制 | 延迟 | 精度 |
|------|------|------|------|
| **Template** | 关键词匹配任务类型 → 返回该类型全部技能 | 零延迟 | 召回率高，可能有噪音 |
| **Embedding** | Qwen3-Embedding-0.6B 编码任务描述 → 余弦相似度排序 → top-k | 需预计算 embedding | 更精准，跨类别搜索 |

Template 模式的关键细节：动态技能（`dyn_NNN`）**始终全量返回**，不会被 `top_k` 截断——因为它们是针对最新失败生成的，最需要被看到。

Embedding 模式搜索**所有类别**的 task_specific skills，不限于检测到的任务类型。

### 3. Dynamic Skill Update（动态技能更新）

文件：`agent_system/memory/skill_updater.py`（214行）

```
训练过程中：
  validation 成功率 < update_threshold（默认 0.4）
  → 收集失败轨迹（最后N步）
  → SkillUpdater 调用 o3 分析
  → 生成 1-3 条新技能（ID格式：dyn_001, dyn_002...）
  → 去重后加入 general_skills
  → 清除 embedding 缓存
  → 下一轮 RL 自动使用新技能
```

关键设计：
- 新技能 ID 由代码分配（`dyn_{next_idx:03d}`），不信任 LLM 返回的 ID——防止碰撞
- `max_new_skills=3` 控制每次增量，避免一次生成太多低质量技能
- 所有 `dyn_` 前缀的技能在 template 检索时全量返回（优先级高于静态技能）

---

## 训练管线

```
run_alfworld_skills.sh:

① data preparation（准备 train/val parquet）
② GRPO 训练（verl.trainer.main_ppo）
   - base model: Qwen2.5-7B（SFT 后的 checkpoint）
   - rollout: vLLM（tensor_model_parallel_size=4）
   - 关键参数：
     +env.use_skills_only_memory=True           ← 启用技能注入
     +env.skills_only_memory.top_k=6            ← 每轮注入 6 条通用技能
     +env.skills_only_memory.enable_dynamic_update=True  ← 动态更新
     +env.skills_only_memory.update_threshold=0.4         ← 成功率<40%时触发
     +env.skills_only_memory.max_new_skills=3             ← 每次最多新增3条
```

---

## 和 EvoSkill / self-improving-skills 的对比

| | SkillRL | EvoSkill | self-improving-skills |
|---|---|---|---|
| **技能形式** | JSON 数据（in-prompt 注入） | SKILL.md 文件 | SKILL.md 文件 |
| **触发** | RL 验证失败自动触发 | 手动 `evoskill run` | Stop hook 弹窗 |
| **生成方式** | o3 LLM 分析轨迹 | Claude Code 子进程 | Claude Code 子 agent |
| **评估方式** | RL 训练中的 reward 信号 | val 集跑分 | 用户主观判断 |
| **种群管理** | 单 SKILLBANK 增量更新 | Frontier top 3 | 单技能线性演化 |
| **维护** | 无 curator（训练结束即停止） | 无 | active→stale→archived |
| **计算需求** | GPU 集群（4×GPU, vLLM） | API 调用 | API 调用 |
| **适用场景** | 学术研究、训练专用 Agent | Benchmark 优化 | 日常工作效率提升 |

---

## 核心洞察

**SkillRL 的"技能"和 self-improving-skills 的"技能"有一个根本区别：**

- SkillRL 的技能是**训练数据**——注入到 prompt 中帮助 RL 模型学习更好的策略。技能本身不改变模型参数，但通过影响 rollout 来引导策略梯度方向。
- self-improving-skills 的技能是**运行时指令**——在 Claude Code 需要时加载，直接改变 agent 的行为。

**SkillRL 的动态更新是最接近"自进化"的：**
- 训练过程中 model 在变，skill bank 也在变
- 两者协同进化：更好的 skills → 更好的 rollout → 更好的梯度 → 更好的 model → 发现新的 failure → 生成新的 skills
- 这是一个正反馈循环

---

## 一句话带走

> **把 agent 的历史经验蒸馏成 JSON 技能库，在 RL 训练的每一步注入相关技能，当验证失败时自动生成新技能——技能和模型协同进化，形成正反馈循环。** 技能是纯数据（不是代码），检索有两种模式（关键词/语义），动态更新有三个 guard（去重、ID 控制、数量限制）。
