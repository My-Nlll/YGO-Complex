# Yu-Gi-Oh! Research · 游戏王研究

**Masiyuan Niu** · Computability, game complexity and probability

| Project | Topic | Status |
|:---|:---|:---|
| 01 | [How Hard Is Yu-Gi-Oh! Really?](projects/01-how-hard-is-yu-gi-oh/) | [Preprint v1.0.0](https://github.com/My-Nlll/YGO-Complex/releases/tag/how-hard-v1.0.0) |
| 02 | Constructing a position with a transcendental win probability | Unreleased |
| 03 | Turing completeness and a universal compiler for Yu-Gi-Oh! | Unreleased |
| 04 | Winning positions with no computable winning strategy | Unreleased |

## 01　How Hard Is Yu-Gi-Oh! Really?

**[Short paper · 21 pages](projects/01-how-hard-is-yu-gi-oh/how-hard-is-yu-gi-oh-short.pdf)**　·　**[Full paper · 32 pages](projects/01-how-hard-is-yu-gi-oh/how-hard-is-yu-gi-oh-full.pdf)**　·　[GitHub Release · v1.0.0](https://github.com/My-Nlll/YGO-Complex/releases/tag/how-hard-v1.0.0)

Given a reachable Yu-Gi-Oh! position, can one player force a finite win against every admissible opponent on every supported play? The input specifies the position. Each player chooses a strategy based on their own observations.

Under the stated card interactions and the well-founded plan model, this problem is **lightface $\Pi^1_1$-complete** under polynomial-time many-one reductions, even for two fixed decks. The construction begins with 8,000 Life Points per player. Saving a Dragon changes the next attack by 100 points, transmitting a bit and freeing a zone for the next choice.

**Reading guide.** The full paper illustrates the 100-point difference on page 2. Section 2 defines the model. Appendices B and C give the decks, card interactions and opening sequence.

**中文简介**　给定一个从正常开局可达的游戏王局面，指定玩家能否确保在有限步内获胜？在文中的良基计划模型和卡片裁定下，即使固定双方卡组，该问题也是 $\Pi^1_1$-完全的。模型保留卡组容量与场地区域限制，允许数值任意大，不设赛事时限。双方知道谁采取了行动，秘密选择的内容仍可保密。在同一阶段内，若对手一直让过，玩家的决策树中不能有一条路径包含无穷多个自选动作。

**Citation**　Masiyuan Niu. *How Hard Is Yu-Gi-Oh! Really?* [Preprint, v1.0.0, 26 December 2026](https://github.com/My-Nlll/YGO-Complex/releases/tag/how-hard-v1.0.0).
