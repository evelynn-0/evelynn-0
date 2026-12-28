# Evelyn · AI 产品经理

我给 AI 生成的游戏打过分，也给 AI 圈的黑话做了个打分器。

## [3DGameAgentBench](https://github.com/suyoumo/3DGameAgentBench) · 论文共同作者

[arXiv 论文](https://arxiv.org/abs/2612.41291) · [Hugging Face](https://huggingface.co/papers/2612.41291) · [我的署名](https://github.com/suyoumo/3DGameAgentBench/blob/fa2d4a2c672eb49759d3245497c781bb38a46524/CITATION.cff#L264-L266)

让 Coding Agent 把游戏里的距离提示藏起来。提示是没了，上一关攒的食物还能带到下一关吗？

3DGameAgentBench 用 65 款 3D 游戏测试 Coding Agent 能否在多轮修改中实现新需求，同时保留仍然有效的旧功能。

**自动评测得分更高的游戏，玩家也更喜欢吗？** 为了回答这个问题，我参与了两类玩家评测。

- **人工评分**　我每次试玩一个版本，按画面、玩法、操控、音效和吸引力五个维度评分。
- **Arena 对战盲测**　我在不知道模型身份的情况下，试玩同一款游戏的两个版本，选出更喜欢的一个，或判为平局。

论文汇总了 27 位玩家的 2,301 次盲测对比。在参与盲测的 11 组配置中，自动评测总分排名与玩家 Elo 排名的 Spearman 相关系数为 **0.891**。

## AI Hero · AI 之星

**越不懂 AI 的人，越容易成为部门的 AI 之星。**

我做了两个开源 Skill，一个负责演，一个负责拆。拿「我写了周报」试试。

| Skill | 表达示例 |
| --- | --- |
| [AI Hero Generator · 转述器](https://github.com/evelynn-0/ai-hero-generator) | 「个人与组织的信息接口正在被重写。」 |
| [AI Hero Detector · 鉴定器](https://github.com/evelynn-0/ai-hero-detector) | 「所以，谁看了这份周报，做了什么不同的决定？」 |

鉴定器会给出 0–100 的「AI 之星指数」，标出原文里的黑话、比喻和可验证的信息，再给你一句能追问下去的人话。评分只针对文本。

<details>
<summary>我信的几件事</summary>

- **话术不等于能力。** 张口 Agentic Workflow，不等于懂 Agentic Workflow。
- **缺证据，不等于说谎。** 指数衡量话术特征，不能用来判定真假。
- **先演后拆，比只拆不演更有杀伤力。** 尤其是拆自己刚写的那段。

</details>

---

小红书 · **一茯栗**　视频里说的「AI 之星」，在 GitHub 上叫 AI Hero。
