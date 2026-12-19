![PhunsukhWangdu · Building tools for people who code with AI](assets/header.svg)

我用 AI 写代码，也做工具帮自己检查它。每次和 AI 合作，我都会问自己两个问题。

**这次改动里漏看了什么？手头有哪些工具刚好能帮上忙？**

### [Keeper](https://github.com/PhunsukhWangdu/keeper)　·　Look beyond the diff

A change deletes a call to a shared function. How do you find the rule it used to enforce?

Keeper follows references in the old and new code to surface related files for review. [See the queue example →](https://github.com/PhunsukhWangdu/keeper#keeper)

### [Sidelight](https://github.com/PhunsukhWangdu/sidelight)　·　Skills for coding agents

我装了上百个技能，写代码时却经常想不起该用哪个。于是我做了 Skill Radar，在任务转折时提醒一句。后来又加了两个技能，一个用正反例验证规则，一个检查新手能不能照着 README 跑通。

[Try the three skills](https://github.com/PhunsukhWangdu/sidelight#try-it)　·　[中文指南](https://github.com/PhunsukhWangdu/sidelight/blob/main/README.zh-CN.md)

---

**Field note**　[When a green test hides the wrong rule](https://github.com/PhunsukhWangdu/sidelight/blob/main/examples/queue.md) · 为什么“没有依赖”和“依赖都已完成”值得各测一次？
