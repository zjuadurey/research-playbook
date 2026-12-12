# Audrey's Research Playbook

> 如果今天换题，哪一个实验结果会让我明天还想翻回来看看？

这是我留给下一个研究项目的协作手册。那一次，十个候选几乎都被否定，我在评分表的最后一行停了下来。后来一系列实验推翻了最初的方案，也帮我们找到了真正值得研究的问题。[读那一行的故事](cases/yoked-memory-2026/turning-points.md)

## 直接交给 Claude 或 Codex

把 [SKILL.md](SKILL.md) 发给模型，附上当前问题。能访问整个目录时，模型可以按需读相对链接。私有仓库链接本身不授予访问权。只给单个文件时，入口也能独立使用。

> 请先读 SKILL.md。我在做量子体系结构选题，还有三周，只有本地 CPU。先和我讨论探索策略，给我两个可能改变方向的实验。允许挑战这套手册，今天先不执行。

> 我想保留第三个方向。请告诉我你认为它最薄弱的地方，给一个最省预算的验证办法。不要因为我偏爱它就调高评分。

## 按场景阅读

| 我现在遇到的事 | 先看 | 可以复制 |
|---|---|---|
| 有文献，想找问题 | [科研基因](principles/research-gene.md) · [找 Idea](workflows/finding-ideas.md) | [Idea 卡](templates/idea-card.md) |
| 候选太多 | [初筛](workflows/screening.md) | [评分表](templates/scorecard.md) |
| 全被否了，有点舍不得 | [探索与利用](principles/exploration-exploitation.md) · [直觉](experience/research-intuition.md) | [深挖决策](workflows/deep-dive.md) |
| 需要把口头要求交给执行者 | [人机分工](principles/human-ai-collaboration.md) | [实验委托](templates/codex-prompt.md) |
| 实验很多，离论文还差什么 | [审阅](workflows/milestone-review.md) · [收束](workflows/paper-convergence.md) | [交接](templates/handoff.md) |
| 想复盘过去的选择 | [D1–D10](experience/decision-weights.md) | [案例全程](cases/yoked-memory-2026/journey.md) |

## 如何修改这份手册

一条经验可同时带两个标签。性质分 Principle（原则）、Heuristic（经验法）、Preference（个人偏好）、Hypothesis（待验证假设）。来源分 Mentor（前辈或老师）、Personal（本人回忆）、Observed（同期材料）、AI-derived（AI 复盘建议）。来源不确定就写未知。

每个项目结束后，先在 cases 中补一条“原判断 → 反例 → 人的决定 → 后果”。写明哪些条件改变后建议会失效，再决定是否修改通用规则。用 Git 提交说明留下改动依据。新案例与旧经验冲突时，两者都留。

仓库只收录精选、脱敏的文字和模板。原始会话、身份与设备资料、论文稿、数据和复现实验另存。案例数字用于解释历史决策，不承担论文复现功能。
