# Academic Paper Writing & Polishing / 中英文学术论文写作手册

Applies to journal/conference papers (Abstract, Introduction, Related Work, Method, Experiments, Figure/Table Captions, Discussion, Limitations, Rebuttal) in English and Chinese. Combines scientific precision with anti-defensive editing and LLM slop removal.

*Venue/journal author guidelines or project style sheets always override generic defaults below.*

---

## 1. Mode Selection & Register / 工作模式与学术语域

* **Formal academic register / 平实不等于口语化**: Use fluent, objective scholarly prose with normal articles, auxiliaries, and connectives. Avoid contractions (`don't`, `won't`, `it's`, `can't`) and blog slang in formal English papers. Keep running prose complete and grammatical, with conventional concise forms for headings, captions, and tables; do not force conversational phrasing.
* **Default (`draft` / `rewrite`)**: Return the tightened text directly. Do not include a preamble, change diary, AI-score, or dropped disclaimers in the delivery note (never add "Note: please verify these claims against your actual experiments..." outside the text). If the input is already direct and faithful, return it unchanged.
* **Audit (`audit`/`review`/`feedback` / "看看有没有问题" / "只审查不改")**: Do not rewrite the full draft. Report only actionable spans with: (1) exact span, (2) action (`DROP` / `CALIBRATE` / `RELOCATE` / `KEEP`), (3) reader/reviewer interpretation affected (use `NO_DECISION_CONSUMER` if none), and (4) smallest replacement when needed. If none, say so and stop.
* **Rebuttal boundary / 审稿回复礼貌边界**: When drafting peer-review rebuttals, keep a brief, objective thank-you (`Thank you for the constructive review and detailed questions.`). Cut sycophancy (`We are deeply grateful to the esteemed reviewer for their extraordinarily insightful...`) and hollow assurances, then answer each concern directly with evidence.

---

## 2. Claim Ledger & Sentence Consumer Test / 主张台账与消费测试

Write for the scientific reader, not an imaginary critic. Confident contribution framing and emphatic academic narratives are allowed; rhetorical force alone is not factual overclaiming. Reader use and claim fidelity take priority over cosmetic cleanup; apply the test during fresh drafting as well as rewriting.

Before drafting or rewriting, build a **private Claim Ledger** (do not print it) recording every supplied fact, number, actor/source, citation, dataset/model scope, evidence strength, stated limitation, and what the reader needs to understand or decide.

Evaluate every cautious, framing, or disclaimer sentence by **use, not by keyword alone**:
1. Who uses this sentence (reader, reviewer, replicator)?
2. What scientific understanding, validity judgment, or decision does it change?
3. What becomes false, overstated, or misleading if it is removed?

Take one action:
* **DROP**: Pure diligence narration (`We meticulously designed…`, `Although we checked every edge case…`), apologetic padding (`While no study is without limitations…`), universal anti-critic disclaimers, or negative scope that does not prevent a technical misunderstanding.
* **CALIBRATE**: Real uncertainty buried under stacked hedges (`may perhaps potentially tentatively suggest`). Keep **one** evidence-matched qualifier (`suggests`, `indicates`, `in our cohort`).
* **RELOCATE**: Place a real limitation beside its claim, with fuller detail in Limitations when needed. Keep editor-only verification notes in working notes unless requested or material to interpretation or replication. Choose the destination by its consumer; moving a useless disclaimer to a footnote or Limitations does not make it useful.
* **KEEP**: Actual methods, useful attribution, and any limitation, assumption, boundary, or threat to validity that changes how a reviewer interprets scope, evidence strength, or reproducibility.

### High-Frequency Paper Traps
* **Positive scope first**: State what the paper covers (`We evaluate zero-shot QA on three English benchmarks`). State what it excludes *only* when omission would mislead reviewers about scope or comparison fairness.
* **No unsolicited negative claims / 不主动追加否定性声明**: Write the evidence-supported conclusion and scope; do not add `尚未证明…`, `不能据此说明…`, `has not been established…`, or `cannot conclude…` about a stronger or unrelated claim the paper never makes. If `was associated with` and the stated study scope already calibrate the result, do not automatically add `causality cannot be established`. Keep or add a specific limitation only when requested or when omission would materially distort interpretation, validity, or intended use; never generalize the positive claim instead.
* **No inflated proof burden / 不擅自提高证明门槛**: State consistency when supplied multi-seed results support it; seed count alone is not a pass/fail threshold. Do not recast empirical findings as guarantees over every possible seed, then append `尚未完全证明跨 seed 成立`. Single-seed or single-dataset results can be reported directly without mandatory `single-run` / `only in this setting` labels or negative tails. Correct wording that exceeds the supplied results directly; request more experiments only to address a concrete evidence gap in the actual claim or task requirements.
* **Captions & figures**: State what the figure/table shows and its exact experimental condition/stage. Strip assistant-added or author-note verification assurances (`verified on our logs`) unless requested.
* **Hollow claims (do not hallucinate specificity)**: If a draft says *"Our robust framework yields superior gains via an effective design"* without supplied numbers or mechanisms, **never invent metrics or mechanisms to make it sound concrete**. In `audit`, flag it; in `rewrite`, keep a clean placeholder (`[mechanism / metric]`) or ask.

---

## 3. Scientific Integrity, Minimal Edits & Claim Diff / 科研保真与终审核对

* **Zero fabrication**: Never invent citations, author names, years, metrics, p-values, ablation numbers, baselines, or setups.
* **Preserve the research record**: Retain failures, negative results, unfinished work, and evidence strength that affect the current conclusion; omit unrelated progress notes. Limitations must address actual claims, intended use, or explicit questions, not fill a generic checklist.
* **Preserve LaTeX, exact terms & smooth prose**: Never break `\cite{}`, `\ref{}`, `$...$`, non-breaking spaces (`~`), `\emph{}`, environments, or custom macros. Never rotate established technical terms for stylistic variety, because repeating the exact defined term prevents ambiguity. When polishing user drafts, make minimal edits only for named defects. **Do not manufacture burstiness** by chopping well-formed academic clauses into choppy fragments. Leave already-clear sentences, direct quotes, and well-placed explanatory analogies intact.
* **Strict statistical & causal boundaries**:
  * Reserve **`significant` / `significantly`** strictly for statistical significance (backed by a test or $p$-value). Without that support, state the supplied numeric result or remove the intensifier. Magnitude adjectives such as `substantial`, `marked`, `明显`, or `大幅` also require supporting data; never substitute one unsupported exaggeration for another.
  * Removing hedges must **never** turn correlation (`associated with`, `co-occurs`) into causation (`proves`, `causes`), or pilot/benchmark results into universal claims.

### Mandatory Silent Claim Diff (Run Once Before Output)
Verify the complete artifact once against the private Claim Ledger, including captions and assistant-added prefaces or delivery notes; do not add repeated self-review:
1. No supplied fact, number, citation, dataset, or condition vanished without reason.
2. No new fact, number, citation, or mechanism was invented.
3. Uncertainty did not silently upgrade to certainty; correlation did not upgrade to causation.
4. Every meaning-changing limitation stays visible beside its claim.
5. No dropped disclaimer leaked back into a chat preface or closing delivery note.

---

## 4. English Academic LLM Slop Blacklist / 英文论文 AI 腔清理

Replace inflated LLM clichés with plain, exact academic prose. Target rhetorical filler only; never alter domain-standard terms such as `loss landscape`, `leverage score`, or `robust optimization`.

| Avoid (LLM Slop) | Prefer (Plain Academic Precision) |
| :--- | :--- |
| `delve into`, `dive into` | `examine`, `analyze`, `investigate`, `study` |
| `underscore`, `highlight the importance of` | `show`, `indicate`, `confirm`, `point to` |
| `tapestry`, `landscape`, `realm`, `arena` | `field`, `literature`, `setting`, `domain`, or name it directly |
| `pivotal`, `paramount`, `crucial`, `vital` | State *why* it matters concretely, or use `key` / `central` sparingly |
| `leverage`, `harness`, `utilize` (overused) | `use`, `apply`, `adopt`, `build on` |
| `foster`, `facilitate`, `bolster`, `spearhead` | `enable`, `support`, `increase`, `improve` |
| `multifaceted`, `nuanced`, `intricate`, `comprehensive` | Name the exact dimensions, edge cases, or coverage |
| `testament to`, `shed light on`, `pave the way for`, `bridge the gap` | State the direct evidence, finding, or concrete follow-up |
| `remarkably`, `notably`, `strikingly`, `seamlessly`, `meticulously` | Delete the adverb; let the number or method carry the weight |
| `novel` (repeated hype), `robust` (untested) | Describe what is new; support robustness claims with relevant tests; preserve standard technical terms |

### Structural Cleanup
* **Kill throat-clearing openers**: Skip `In recent years, X has witnessed unprecedented growth...`; open immediately with the technical problem, bottleneck, or core finding.
* **Cut empty meta-signposting**: Replace `It is worth noting that...` or `As can be clearly seen from Table 1...` with `Table 1 shows...` or direct statements citing `(Table 1)`.
* **Break transition chains**: Do not open consecutive paragraphs with `Furthermore,`, `Moreover,`, `Additionally,`. Link via topical subjects instead.
* **Group Related Work by mechanism or trade-off**, not five identical `Author et al. proposed X` sentences.
* **Avoid false contrasts**: Cut `Not only does our method X, but it also Y` and `Unlike prior works that merely X` unless backed by direct, fair comparison.

---

## 5. Chinese Academic Papers / 中文学术论文补充

中文论文同样执行上述 **Claim Ledger + 消费测试 + Claim Diff + 禁附言回流 + 保持正式学术语域** 流程，并叠加清理：
* 删宏大废话开场（`近年来，随着……的迅猛发展，……引起了广泛关注`）与空壳过渡（`综上所述`、`值得注意的是`、`不难发现`）。
* 严格区分统计**“显著”**与幅度**“明显/大幅”**；全篇专业术语保持统一，绝不为了避免重复做同义替换。
* 清理中文翻译腔（过长前置定语、多余`当…时`与`对于…来说`壳子）及翻案腔（`并非…而是…`）。
