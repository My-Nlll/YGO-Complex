# Yu-Gi-Oh! Research · 游戏王研究

**Masiyuan Niu** · Computability, game complexity and probability

| Project | Topic | Status |
|:---|:---|:---|
| 01 | [How Hard Is Yu-Gi-Oh! Really?](projects/01-how-hard-is-yu-gi-oh/) | [Preprint v1.0.0](https://github.com/My-Nlll/YGO-Complex/releases/tag/how-hard-v1.0.0) |
| 02 | Constructing a position with a transcendental win probability | Unreleased |
| 03 | Turing completeness and a universal compiler for Yu-Gi-Oh! | Unreleased |
| 04 | [Noncomputable Winning Strategies in Yu-Gi-Oh!](projects/04-noncomputable-winning-strategies/) | [Preprint v1.0.0](https://github.com/My-Nlll/YGO-Complex/releases/tag/noncomputable-v1.0.0) |

## 01　How Hard Is Yu-Gi-Oh! Really?

**[Short paper · 21 pages](projects/01-how-hard-is-yu-gi-oh/how-hard-is-yu-gi-oh-short.pdf)**　·　**[Full paper · 32 pages](projects/01-how-hard-is-yu-gi-oh/how-hard-is-yu-gi-oh-full.pdf)**　·　[GitHub Release · v1.0.0](https://github.com/My-Nlll/YGO-Complex/releases/tag/how-hard-v1.0.0)

Given a reachable Yu-Gi-Oh! position, can one player force a finite win against every admissible opponent on every supported play? The input specifies the position. Each player chooses a strategy based on their own observations.

Under the stated card interactions and the well-founded plan model, this problem is **lightface $\Pi^1_1$-complete** under polynomial-time many-one reductions, even for two fixed decks. The construction begins with 8,000 Life Points per player. Saving a Dragon changes the next attack by 100 points, transmitting a bit and freeing a zone for the next choice.

**Reading guide.** The full paper illustrates the 100-point difference on page 2. Section 2 defines the model. Appendices B and C give the decks, card interactions and opening sequence.

**中文简介**　给定一个从正常开局可达的游戏王局面，指定玩家能否确保在有限步内获胜？在文中的良基计划模型和卡片裁定下，即使固定双方卡组，该问题也是 $\Pi^1_1$-完全的。模型保留卡组容量与场地区域限制，允许数值任意大，不设赛事时限。双方知道谁采取了行动，秘密选择的内容仍可保密。在同一阶段内，若对手一直让过，玩家的决策树中不能有一条路径包含无穷多个自选动作。

**Citation**　Masiyuan Niu. *How Hard Is Yu-Gi-Oh! Really?* [Preprint, v1.0.0, 26 December 2026](https://github.com/My-Nlll/YGO-Complex/releases/tag/how-hard-v1.0.0).

## 04　Noncomputable Winning Strategies in Yu-Gi-Oh!

**[Short paper · 12 pages](projects/04-noncomputable-winning-strategies/noncomputable-winning-strategies-short.pdf)**　·　**[Full paper · 17 pages](projects/04-noncomputable-winning-strategies/noncomputable-winning-strategies-full.pdf)**　·　[GitHub Release · v1.0.0](https://github.com/My-Nlll/YGO-Complex/releases/tag/noncomputable-v1.0.0)

Suppose you know you can win. Can any algorithm tell you how to play? At one fixed, reachable position, **every winning strategy computes the halting problem**. The opponent raises a monster’s attack to choose a program. On the next turn, taking the 400 Life Points from Blue Medicine before battle predicts that the program will halt. One halting query per duel suffices.

Under the stated card interactions and well-founded plan model, the possible least Turing degrees of winning strategies are exactly the hyperarithmetical degrees. Some winning positions have no least degree. Even when a win is promised, deciding whether a computable strategy suffices is lightface $\Pi^1_1$-complete.

**Reading guide.** Theorem 1 on page 1 states the result for a single position. Section 3 shows how to recover the halting set from any winning strategy. In the full paper, Appendix A lists the decks in order and Appendix D gives the interpreter and worked examples.

**中文简介**　即使已知自己能够必胜，能否写出一个程序告诉自己每一步怎么走？在文中构造的同一个可达局面中，A 通过加攻选择一段程序，B 必须在下一回合决定是否在战斗前用《蓝色药剂》回复 400 点生命值。每局只需预测一次，但要应对所有选择，B 的任何必胜策略都必须能判定停机问题。结论采用文中的卡片裁定与良基计划模型，允许任意大的有限整数。

**Citation**　Masiyuan Niu. *Noncomputable Winning Strategies in Yu-Gi-Oh!* [Preprint, v1.0.0, 26 December 2026](https://github.com/My-Nlll/YGO-Complex/releases/tag/noncomputable-v1.0.0).
