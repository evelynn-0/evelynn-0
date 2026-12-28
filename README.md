# Evelyn · AI 产品经理

关注模型选型和 Agent 评测。业余爱好是拆解 AI 圈的漂亮话。

## [3DGameAgentBench](https://github.com/suyoumo/3DGameAgentBench)

[Co-author](https://github.com/suyoumo/3DGameAgentBench/blob/fa2d4a2c672eb49759d3245497c781bb38a46524/CITATION.cff#L264-L266)  ·  [Hugging Face Daily Papers #1](https://huggingface.co/papers/2612.41291)  ·  [arXiv](https://arxiv.org/abs/2612.41291)  ·  [试玩 Arena](https://suyoumo.github.io/3DGameAgentBench_Guess_Arena_latest_publish/#/)

**一个功能消失了，Coding Agent 是改对了，还是改坏了？**

用户在多轮开发中会新增、修改或撤回需求。只测最后一轮，可能漏掉本该保留的功能。照搬所有旧测试，又可能把按用户要求移除的功能误判为缺陷。

3DGameAgentBench 追踪了 65 款 3D 网页游戏的 529 条用户需求。对每个保存的版本，评测都依据当时的需求历史确定**测什么、怎样才算通过**。研究团队根据最终交付版本对 25 组 Agent 配置进行排名，再跨版本回放部分测试，追踪问题最早何时出现、改动能否保留到交付。

有 53 个交付版本通过了最后一轮的全部测试。再检查早先提出、交付时仍然有效的需求，**其中 25 个版本至少有一项测试未通过**。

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
