# 游戏王研究 · Yu-Gi-Oh! Research

**Masiyuan Niu** · 可计算性、博弈复杂性与概率

| 项目 | 研究问题 | 进展 |
|:---|:---|:---|
| 01 | [游戏王究竟有多难](projects/01-how-hard-is-yu-gi-oh/) | [预印本 v1.0.0](https://github.com/My-Nlll/YGO-Complex/releases/tag/how-hard-v1.0.0) |
| 02 | 如何构造一个胜率为超越数的局面 | 未发布 |
| 03 | 游戏王的图灵完备性与通用编译器 | 未发布 |
| 04 | 是否存在必胜却没有可计算必胜策略的局面 | 未发布 |

## 01　游戏王究竟有多难

*How Hard Is Yu-Gi-Oh!?* · 2026-12-26 · English

**[短稿 / Short paper · 21 页](projects/01-how-hard-is-yu-gi-oh/how-hard-is-yu-gi-oh-short.pdf)**　·　**[完整稿 / Full paper · 38 页](projects/01-how-hard-is-yu-gi-oh/how-hard-is-yu-gi-oh-full.pdf)**

给定一个从正常开局可达的游戏王局面，指定玩家是否存在一种策略，能在对手的每一种合规应对、每一条可能的随机结果序列下，都在有限步内获胜？

在论文给出的良基计划模型和卡片裁定下，即使固定双方卡组，这个问题也是 **$\Pi^1_1$-完全** 的。模型保留卡组与场地区域限制，允许数值任意大，不设赛事时限。双方知道谁采取了行动，秘密选择的内容仍可保密。在同一阶段内，若对手一直让过，玩家的决策树中不能有一条路径包含无穷多个自选动作。

构造的关键是一次救援。保住一只龙会让下一次攻击少 100 点攻击力，同时腾出一个魔法与陷阱区。这个差值传递一位信息，空位则让玩家能继续输入。完整稿第 2 页给出例子，附录 B、C 列出卡组、裁定和从双方 8,000 LP 开始的搭建过程。

**Abstract.** Given a reachable Yu-Gi-Oh! position, can a designated player force a finite win on every supported play? Under the stated card interactions and the well-founded plan model, this problem is lightface $\Pi^1_1$-complete under polynomial-time many-one reductions, even for two fixed decks. The input specifies the position. Each player chooses a strategy based on their own observations.

**Citation**　Masiyuan Niu. *游戏王究竟有多难 (How Hard Is Yu-Gi-Oh!?)*. [Preprint, v1.0.0, 26 December 2026](https://github.com/My-Nlll/YGO-Complex/releases/tag/how-hard-v1.0.0).
