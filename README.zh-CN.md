<p align="center">
  <img src="./assets/be-normal.png" alt="Be Normal" width="200" />
</p>

<h1 align="center">Be Normal</h1>

<p align="center"><strong>Be normal. Keep it simple. Sound human.</strong></p>

<p align="center"><a href="./README.md">English</a> · 简体中文</p>

Be Normal 是一套给 Agent 用的 Skill，中英文都可以用，用来去 AI 味，避免防御性写作、防御性编程。平时回答问题、写文档和小说、润色论文，或者写代码时，都可以用上它。主要针对的是 GPT、DeepSeek、Grok、Gemini、Claude 等主流模型，其他模型也都可以使用。

它会提醒 Agent 把话说清楚、把事情做完，少一些模板套话、没必要的叠甲和过度设计。而原文里的事实和文风、真正影响结论的限制，以及代码里有用的保护，都会被保留下来。

## 安装

你只需要把下面这句话发给 Agent：

```text
安装这个 Skill：https://github.com/rachebtms/be-normal.git
```

或者你也可以手动克隆仓库：

```sh
git clone https://github.com/rachebtms/be-normal.git
```

把克隆下来的 `be-normal` 文件夹放到 Agent 的技能目录里，里面的 [SKILL.md](./SKILL.md) 和 `references/` 目录要一起保留。

## 使用

```text
用 be-normal 帮我润色一下这段论文 Results。
用 be-normal 帮我看看这一章有没有问题，先别重写。
用 be-normal 帮我修一下这个 bug。
```

默认的话它会用你提问时的语言来回答；写文档时，就会按文档需要的语言来。

## 场景与文件

| 任务 | 对应文件 |
| --- | --- |
| 日常问答与讨论 | [SKILL.md](./SKILL.md) |
| 文档、方案与文章 | [references/prose.md](./references/prose.md) |
| 学术论文写作与润色 | [references/academic.md](./references/academic.md) |
| 小说与故事创作 | [references/fiction.md](./references/fiction.md) |
| 软件工程与代码审查 | [references/code.md](./references/code.md) |

具体怎么改，可以看 [references/examples.md](./references/examples.md) 里的对照案例，里面也说明了哪些限制和保护应该保留。

## 核心原则

- 先回答问题，或者直接开始做事。能简单做的就简单做，该完成的部分也要做完整。
- 写作时保留原文的事实、数据、来源和语气，别把推测写成已经证实的结论。论文可以把贡献讲得有力度，实验和结果要写准确。
- 不为了显得谨慎就补免责声明，也不为假想问题堆额外代码。真正影响判断的限制、确实有用的代码保护，要保留。
- 让它审查时，就指出问题、给出局部改法；让它修改时，就把授权范围内的相关改动做完。项目里已有的规范也要遵守。

## 许可

[MIT](./LICENSE)
