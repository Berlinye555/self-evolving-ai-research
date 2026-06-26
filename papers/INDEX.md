# 论文索引 — 自进化 AI 相关

## 量化交易

### FactorMiner: A Self-Evolving Agent with Skills and Experience Memory for Financial Alpha Discovery
- **作者**: Yanlong Wang 等（清华大学 + 鹏城实验室）
- **发表**: ICLR 2026
- **arXiv**: 2602.14670
- **论文链接**: https://arxiv.org/abs/2602.14670
- **核心**: Ralph Loop 闭环（Retrieve→Generate→Evaluate→Distill），IC 8.25% vs 传统 4-6%
- **代码**: 待开源（作者邮箱: wangyanl21@mails.tsinghua.edu.cn）
- **参考实现**: https://www.finlab.tw/blog/ai-factor-mining-agent (台股实测)

### AQAA: An Always-On Autonomous Quant AI Agent
- **发表**: Zenodo
- **链接**: https://zenodo.org/records/19425661
- **核心**: 7×24 自主量化 Agent，持续 Alpha 发现 + 自优化 + 实盘交易

---

## Agent 框架

### Evolver: GEP-powered Self-Evolving Engine
- **作者**: EvoMap
- **arXiv**: 2604.15097
- **核心**: Gene + Capsule 替代 Skill 文件，CritPt 基准 9.1%→18.57%
- **代码**: agent-frameworks/evolver/

### SkillRL: Evolving Agents via Recursive Skill-Augmented RL
- **作者**: aiming-lab
- **论文**: arXiv 2026.02
- **核心**: 分层 SKILLBANK，成功轨迹→策略模式，失败轨迹→教训，token 压缩 10-20%
- **代码**: agent-frameworks/SkillRL/

### EvolveMem: Self-Evolving Memory Architecture via AutoResearch
- **作者**: UNC-Chapel Hill / aiming-lab
- **arXiv**: 2605.13941
- **核心**: 检索基础设施自身进化，LoCoMo +25.7%，MemBench +18.9%

---

## Google SkillOS
- **核心**: RL 训练技能管理员，自动决策 insert/update/delete，生成元技能
- **参考**: https://cloud.tencent.com.cn/developer/article/2672637
- **代码**: 未公开
