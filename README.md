# Evelyn · AI 产品经理

关注模型选型和 Agent 评测。业余爱好是拆解 AI 圈的漂亮话。

## [3DGameAgentBench](https://github.com/suyoumo/3DGameAgentBench)

[Co-author](https://github.com/suyoumo/3DGameAgentBench/blob/fa2d4a2c672eb49759d3245497c781bb38a46524/CITATION.cff#L264-L266)  ·  [Hugging Face Daily Papers #1](https://huggingface.co/papers/2612.41291)  ·  [arXiv](https://arxiv.org/abs/2612.41291)  ·  [试玩 Arena](https://suyoumo.github.io/3DGameAgentBench_Guess_Arena_latest_publish/#/)

**同一批游戏，代码一行没改，为什么榜首换了？**

3DGameAgentBench 是一套面向多轮开发的 Coding Agent 评测基准。研究覆盖 65 款 3D 游戏、529 条用户需求和 25 组 Agent 配置。评测逐轮追踪需求的新增、修改与撤回，并通过玩家盲测检验自动评分能否反映玩家偏好。

只验收最后一轮需求，GPT-6.2-Astra 排第一。把仍然有效的旧需求也纳入验收，**GPT-6.3-Astra 反超。** 在通过末轮全部测试的 53 个版本中，**近一半（25 个）** 没能满足至少一项仍然有效的早期需求。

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
