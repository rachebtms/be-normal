<p align="center">
  <img src="./assets/be-normal.png" alt="Be Normal" width="200" />
</p>

<h1 align="center">Be Normal</h1>

<p align="center"><strong>Be normal. Keep it simple. Sound human.</strong></p>

<p align="center">English · <a href="./README.zh-CN.md">简体中文</a></p>

Be Normal is an agent skill that helps make writing sound more natural and cuts down on needless caveats and excessive defensive code. It works in English and Chinese, whether you're asking questions, writing documents or fiction, polishing a paper, or working on code. It's intended for mainstream models such as GPT, DeepSeek, Grok, Gemini, and Claude, and you can use it with other models too.

It asks the agent to explain things clearly and finish the job without padding its answers or making the work more complicated than it needs to be. It also preserves the facts and voice of the original text, the limitations that affect the conclusion, and the useful safeguards in the code.

## Install

To install it, just send this to your agent:

```text
Install the Be Normal skill: https://github.com/rachebtms/be-normal.git
```

You can also clone the repository manually:

```sh
git clone https://github.com/rachebtms/be-normal.git
```

Move the cloned `be-normal` folder into your agent's skill directory. Keep [SKILL.md](./SKILL.md) and `references/` together inside that folder.

## Usage

```text
Use be-normal to polish this Results section.
Use be-normal to review this chapter, but don't rewrite it yet.
Use be-normal to fix this bug.
```

By default, it answers in the language you use. When writing a document, it uses the language needed for that document.

## Tasks and files

| Task | Guide |
| --- | --- |
| Everyday Q&A and discussion | [SKILL.md](./SKILL.md) |
| Documents, proposals, and articles | [references/prose.md](./references/prose.md) |
| Academic writing and editing | [references/academic.md](./references/academic.md) |
| Fiction and storytelling | [references/fiction.md](./references/fiction.md) |
| Engineering and code review | [references/code.md](./references/code.md) |

For examples, see [references/examples.md](./references/examples.md). They also explain which limitations and safeguards should be kept.

## Guiding rules

- Answer the question or get started on the work. Keep simple tasks simple, and finish everything the task requires.
- Preserve the original facts, data, sources, and tone. Do not turn a tentative inference into an established conclusion. Papers can make a strong case for their contributions while reporting the experiments and results accurately.
- Don't add disclaimers just to sound cautious, or extra code for imagined problems. Keep limitations that affect the reader's judgment and safeguards that do useful work.
- When asked to review, point out problems and suggest local fixes. When asked to make changes, complete the work within the authorized scope and follow the project's existing conventions.

## License

[MIT](./LICENSE)
