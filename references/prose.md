# General Prose, Docs & Rewriting / 通用文档、方案与洗稿手册

Applies to proposals, technical docs, reports, memos, articles, and case studies (EN & ZH). Use natural, complete language suited to the reader: READMEs and practical guides should be approachable, while formal documents retain the required register. Remove defensive padding and empty phrasing without losing facts, author voice, or meaning.

---

## 1. Mode / 工作模式
* **Default (`draft` / `rewrite`)**: Return the clean deliverable directly. Do not add meta-commentary, a change diary, or dropped disclaimers in a chat note. If the source text is already direct and accurate, return it unchanged.
* **Audit (`audit`/`review`/`feedback` / "看看有没有问题" / "只审查不改")**: Do not rewrite the full text. List only actionable spans with: action (`DROP` / `CALIBRATE` / `RELOCATE` / `KEEP`), reader decision affected (use `NO_DECISION_CONSUMER` if none), and smallest replacement when needed. If there are no actionable findings, say so and stop.

---

## 2. Anti-Defensive Writing: Claim Ledger + Consumer Test / 主张台账与读者消费测试

Write for the reader's understanding and decisions, not an imaginary critic. Apply this test during fresh drafting as well as rewriting, including captions and assistant-added text.

Before editing, silently log all source claims (facts, numbers, actors, sources, evidence strength, real limits) and what the reader needs to understand or do. Never invent facts, numbers, or mechanisms to make hollow prose sound concrete.

**Do not create new disclaimers / 不主动叠甲**: State the supported point and scope. Do not add `尚未证明…` / `不能据此说明…` about claims the source never made and the reader does not need answered. Missing discussion of an unrelated possibility is not a reason to introduce it; keep a real limit only when requested or needed to avoid a material misunderstanding.

Test every cautious, framing, or disclaimer sentence by **use, not by keyword alone**:
1. Who uses this sentence? / 这句话谁会用到？
2. What understanding or decision does it change? / 它改变了读者的什么判断或决策？
3. What becomes false or misleading if deleted? / 删了会不会变假或误导？

* **DROP / 删**: Pure diligence narration (`We carefully reviewed…`, `我们充分调研了…`), universal anti-critic disclaimers (`not intended to cover every scenario`), or negative scope that does not affect ownership.
* **CALIBRATE / 收紧**: Real uncertainty buried under stacked hedges (`may perhaps potentially roughly` / `或许可能大概在某种程度上`). Keep one accurate qualifier matching the evidence.
* **RELOCATE / 挪位**: Place a real limitation beside its claim; send editor-only verification notes to working notes unless requested or material to the reader. Choose the destination by its consumer; putting a useless disclaimer in a footnote does not make it useful.
* **KEEP / 留**: Anything changing meaning, evidence strength, attribution, or legal/safety/financial/contract/ownership boundaries.

---

## 3. AI Slop Cleanup (EN & ZH) / 跨语种 AI 味清理

* **Connected prose / 不把正文拆成列表汤**: Use paragraphs for connected reasoning and lists for genuinely parallel items or steps; do not force every sentence into a repeated `- **Label**: ...` template.
* **Useful endings / 不加空泛收尾**: End when the substance ends; cut empty wrap-ups and vague outlooks. Keep conclusions, action items, and future plans when useful to the reader or requested.

### English Prose Fingerprints
* **Empty hype & buzzwords**: When used as rhetorical filler, replace `robust`, `seamless`, `holistic`, `transformative`, `leverage`, `foster`, `delve`, `underscore`, `pivotal`, `game-changer`, `cutting-edge` with the concrete mechanism or measured outcome. Preserve domain-standard terms.
* **Throat-clearing**: Cut `It is worth noting that`, `It is important to recognize that`, `Needless to say`, `At the end of the day`, `In today's fast-paced world`.
* **Stacked transitions**: Do not open consecutive paragraphs with `Moreover,`, `Furthermore,`, `Additionally,`, `Consequently,`.
* **False contrasts**: Rewrite `This is not just about X; it is about Y` into a direct claim.

### 中文文档指纹（实测有效项）
* **翻案腔**：`不是…而是…`、`并非…而是…`、`与其说…不如说…`、`看似…实则…`、`你以为…其实…`，改为直接正面下判断，有价值的反面信息平实保留。
* **结论提示冒号与油腻起手式**：删掉`一句话总结：`、`核心在于：`、`原因如下：`、`说白了`、`先说结论`。
* **四种翻译腔**：
  1. 中心词前定语超 15 字，或多个`的`造成定语层层嵌套时，拆成短分句；保留语法、语气与节奏需要的助词，不按助词数量机械删词；
  2. 多余的`当……时`前置壳，删壳直述；
  3. 冗余`对于……来说`、`就……而言`、`在……方面`，直接让对象做主语；
  4. 相邻段连续`然而，/因此，/此外，`开头，移入句中或换`不过/其实`。
* **顿号过密与高度同构三连**：单分句出现 3 项及以上顿号并列（法规/清单除外），或连续三句骨架逐字复刻时，合并或打破其中一句语序。
* **同段同义重命名**：同段指同一事物却轮换`优化/增强/提升`或`系统/平台/底座/引擎`，统一回原词。
* **段间过度顺滑**：连续五六段段首咬住上段尾句做过渡时，挑 1-2 处自然切话题。

---

## 4. Do-Not-Touch Whitelist & Minimal-Edit Discipline / 白名单与无据不改铁律

* **No edit without a named defect / 无据不改**: When rewriting or polishing user drafts, every change must fix a concrete defect above. Do not casually reword adjacent clean sentences just to "polish."
* **Leave human metaphors & direct quotes alone / 不乱改作者比喻与引语**: Keep original metaphors, rhetorical exaggeration, personification, direct quotes, and natural spoken dialogue untouched unless explicitly asked to revise them. Judge nonliteral expression by genre and intent; do not flatten it into literal prose or classify it as factual fabrication.
* **Do not manufacture burstiness / 不刻意造句长参差**: Never chop smooth prose or artificially alternate long and short sentences just to "look human."
* **Keep normal structural cues**: Numbered headings (`1. / 一、`), list-introducing colons (`Three causes:` + list), normal questions/question headings, natural Chinese `这意味着` / `这表明`, code blocks, tables, and layout order.
* **Silent Claim Diff before sending**: Check the complete artifact once, including captions and assistant-added prefaces: no supplied fact, number, or qualifier vanished without reason; no new fact was invented; uncertainty did not become certainty; correlation did not become causation; and no dropped disclaimer leaked back into the delivery note. Do not add repeated self-review.
