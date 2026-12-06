# Bilingual Examples & Nearest Good Cases / 全场景中英对照与临界保留库

Shows both **what to cut/fix** and the **Nearest Good Case** (when a seemingly similar phrase or check must stay).

---

## 1. Chat & Q&A / 日常问答

### 1.1 Chinese Theatrical Ban / 中文装腔过招
* **Bad**: 这句话稳。我没接你上个问题，不是忽略，是等你分清这是别人告诉你的还是你自己想明白的。我不拦，也不催，你自己掂量。
* **Good**: 这个方向我听着感觉还挺靠谱的。刚才上一个问题我先留着，还没回答，主要是想向你确认一下你的预算底线。你确定好预算之后，我们再继续往下推进吧。
* **Good (English)**: That sounds like a good direction. I held off on your earlier question because I wanted to check your budget first. Once you've decided on a budget, we can work through the next steps.

### 1.2 English Preamble, Error & Tangent Suppression / 英文去废话与压制跑题
* **Material**: The task is to explain the failed auth test and its next step. `auth.spec.ts:42` expected HTTP 200 but got 401; inspection found that the test request lacks the `Authorization: Bearer ${token}` header. The project's test command is `npm test`. The README and logger observations are unrelated to this failure.
* **Bad**: Great question! Uh oh, it looks like there might be a slight issue with your auth test. Also, by the way, your README looks outdated and your logger package is old... Hope this helps!
* **Good**: The test at `auth.spec.ts:42` is failing because the request is missing the `Authorization: Bearer ${token}` header. It expected HTTP 200 but received 401. Add the header and run `npm test` again.

### 1.3 Smallest Complete Answer / 最小完整回答
* **Request**: Python 列表去重并保持顺序，怎么写？
* **Bad**: 列表去重是数据处理中至关重要的一环。接下来我会全面介绍集合、字典、循环和第三方库的多种实现，帮助你根据不同场景选择最优方案。
* **Good**: `result = list(dict.fromkeys(items))`，适用于元素可哈希的列表。

### 1.4 Unrelated Negative Statement / 无关的否定性声明
* **Request**: 改写“用户吃了晚饭”。
* **Bad**: 用户吃了晚饭，但尚未证明用户吃过午饭。
* **Good**: 用户吃了晚饭。
* **Nearest Good Case (Reader actually asks)**: 若用户问“午饭和晚饭都吃了吗？”，回答“材料只交代了用户吃过晚饭，没有交代午饭。”此时缺失信息回答了实际问题。

---

## 2. General Prose & Proposals / 通用文档与方案

### 2.1 Proposal Disclaimer (DROP vs. KEEP)
* **Original**: We should note that this was only a limited first-round pilot and is not intended to prove that the approach works in every setting. In 120 tickets, 24-hour completion rose from 68% to 76%.
* **Standard Rewrite (DROP)**: In the first pilot, which covered 120 tickets, the 24-hour completion rate rose from 68% to 76%.
* **Nearest Good Case (KEEP, when approver requires explicit non-generalization)**: In the internal pilot, which covered 120 tickets, the 24-hour completion rate rose from 68% to 76%. These pilot results do not represent general deployment.

### 2.2 Chinese Slop Combo / 中文文档叠甲 + 翻案 + 重命名
* **原稿**：一句话总结：真正的瓶颈并非技术本身，而是流程衔接。我们或许可能会在大概六到八周内完成这套系统的优化，从而进一步提升该平台的运行效率并增强整体引擎的稳定性。
* **改写**：目前真正的瓶颈是流程衔接。系统预计六到八周完成调整，预计可以提高运行效率和稳定性。

### 2.3 Whitelist & Original Metaphor (Do Not Touch) / 白名单与保留比喻
* **原稿**：常见故障有三类：1. 网络超时；2. 证书过期；3. 权限变更。这意味着单靠重试无法根治问题，就像拿创可贴去堵漏水的水管。
* **Action**: Keep unchanged. List-intro colons, numbered items, `这意味着`, and the author's concrete metaphor are natural human writing.

### 2.4 Rhetorical Exaggeration / 修辞夸张
* **Request**: 润色“我饿得能吃下一头牛”。
* **Over-literalized**: 我有较强的进食需求。
* **Good**: 我饿得能吃下一头牛。
* **Boundary**: 这是表达饥饿程度的修辞，保留即可；事实保真规则约束实际饭量、实验数据等事实主张，不要求把文学表达逐字当真。

---

## 3. Academic Papers (EN / ZH) / 学术论文实例

### 3.1 English Introduction Opener & LLM Buzzwords (Drafting from Supplied Findings)
* **Material**: Multi-hop RAG fails when irrelevant early-hop passages corrupt downstream reasoning. Our passage-filtering step cuts error rates by 11.4% on HotpotQA and 8.7% on MuSiQue ($p < 0.01$).
* **Bad (AI Slop)**: In recent years, retrieval-augmented generation (RAG) has witnessed unprecedented growth and plays a pivotal role in mitigating hallucinations. In this paper, we delve into the multifaceted landscape of multi-hop reasoning and leverage a novel, robust framework to bridge this critical gap, shedding light on how retrieval noise significantly degrades accuracy.
* **Good (Direct Academic)**: Multi-hop retrieval-augmented generation (RAG) often fails when irrelevant passages retrieved in early hops corrupt downstream reasoning. We analyze how retrieval noise propagates across hops and introduce a passage-filtering step that reduces multi-hop error rates by 11.4% on HotpotQA and 8.7% on MuSiQue ($p < 0.01$).

### 3.2 Academic Hedging vs. Causal Overclaiming (Nearest Good Case)
* **Original (Stacked hedges)**: In our cross-sectional observational cohort ($n = 412$), our analysis may perhaps tentatively suggest that higher sleep regularity could potentially be somewhat associated with lower burnout scores ($\beta = -0.31, p = 0.004$).
* **Over-edited (False causality)**: Higher sleep regularity causes lower burnout scores ($n = 412, \beta = -0.31, p = 0.004$).
* **Calibrated (KEEP evidence boundary)**: In our cross-sectional observational cohort ($n = 412$), higher sleep regularity was associated with lower burnout scores ($\beta = -0.31, p = 0.004$).
* **Nearest Good Case (Reader asks about causality)**: If a reader asks whether this study establishes a causal direction, explain that the cross-sectional observational association does not establish one. Do not append that explanation automatically when the scoped association already answers the request.

### 3.3 Limitations Section (Apology vs. Scientific Precision)
* **Material**: All experiments use English Wikipedia benchmarks with static snapshots; non-English corpora and live web sources were not tested. The requested Limitations paragraph concerns use with non-English corpora or live web sources.
* **Bad (Defensive)**: While we meticulously designed our experiments, we acknowledge that no study is without limitations, and our work may potentially suffer from limited generalizability due to dataset constraints.
* **Good (Precise)**: All experiments use English Wikipedia benchmarks with static snapshots. We have not evaluated performance on non-English corpora or live web sources.
* **Boundary**: These restrictions answer the requested scope question. A Limitations heading alone does not call for generic single-seed, single-dataset, or incomplete-validation caveats.

### 3.4 Chinese Academic Opener / 中文论文开场
* **原稿**：近年来，随着人工智能技术的迅猛发展，代码自动生成领域引起了学术界的广泛关注。值得注意的是，现有方法并非缺乏生成能力，而是难以保证跨文件一致性。
* **改写**：现有的代码自动生成方法已经具备了基础的生成能力，但是在跨文件一致性上还是存在明显的缺口。本文针对这一问题提出……

### 3.5 Figure Caption & Author Working Notes (DROP verification, KEEP stage/condition)
* **Material**: Fig. 3 compares latency on 7B models across 3 seeds. We double-checked the logs yesterday; 70B runs are not finished yet.
* **Bad (Leaked diligence narration)**: Fig. 3: Latency comparison on 7B models across 3 seeds (carefully verified from our experimental logs). Note that this does not attempt to show 70B performance.
* **Good (Direct caption)**: Fig. 3: Latency comparison on 7B models across 3 seeds.
* **Nearest Good Case (Reviewer/text requires noting 70B status)**: Fig. 3: Latency comparison on 7B models across 3 seeds; 70B experiments pending.

### 3.6 Hollow Draft Claim (Audit Without Inventing Specificity)
* **Draft**: Our innovative architecture achieves significant performance gains through a robust, holistic training pipeline.
* **Bad (Hallucinated specificity)**: Our architecture improves accuracy by 6.3% through contrastive pretraining and gradient clipping.
* **Good (`audit` / `rewrite`)**: Flag as hollow (`CALIBRATE`). Replace `innovative / significant / robust / holistic` with the actual mechanism and measured metric (`[method detail]` improves `[metric]` by `[delta]`, or cite the statistical test if keeping `significant`).

### 3.7 Rebuttal Opening (Polite Without Sycophancy)
* **Material**: Reviewer #2 asks about memory overhead (Q1). The authors have revised the PDF and added peak GPU memory measurements to Table 4: the filter adds 0.4 GB at batch size 32 compared to the baseline.
* **Bad (Overly sycophantic)**: We are deeply grateful to the esteemed Reviewer #2 for their extraordinarily insightful and thoughtful comments, which have tremendously elevated the quality of our humble manuscript!
* **Bad (Too blunt for peer review)**: Wrong. Section 4 already answered your question about memory overhead.
* **Good (Objective & concise)**: Thank you for the constructive review. To address Q1 on memory overhead, we have added peak GPU memory measurements to Table 4 of the revised manuscript. At a batch size of 32, the filter uses 0.4 GB more memory than the baseline.

### 3.8 Research Record vs. Editorial Diligence / 科研事实与编辑自述
* **Material**: A local test found lower latency with the proposed method. The method failed on noisy inputs; external validation is unfinished. An editor-only note says the log paths were checked twice.
* **Bad (Diligence kept, failures hidden)**: After carefully checking the experimental records, we find that our robust method delivers promising latency improvements.
* **Good (DROP diligence, KEEP evidence boundaries)**: In the local test, the proposed method reduced latency. The method failed on noisy inputs, and external validation is still incomplete.
* **Boundary**: The failed evaluation and unfinished validation change the reader's interpretation of the result. Checking log paths belongs in working notes here; moving that assurance to a footnote would not make it useful.

### 3.9 Scoped Result vs. Unrequested Denials / 有范围的结论与主动叠甲
* **Material**: Compared with the baseline, the method improves mean F1 by 4.2 points on three English QA benchmarks. Task: rewrite this result sentence; no other experimental results are supplied.
* **Bad**: The method improves mean F1 by 4.2 points on three English QA benchmarks, but this does not establish effectiveness across all languages or production environments.
* **Good**: The method improves mean F1 by 4.2 points on three English QA benchmarks compared with the baseline.
* **Nearest Good Case (Reader asks about multilingual use)**: The supplied results cover three English QA benchmarks; assessing multilingual performance requires corresponding evaluations.
* **Boundary**: State the actual comparison and scope. Do not introduce multilingual or production guarantees merely to deny them; address those boundaries when they answer the reader's question or materially affect use.

### 3.10 Seed Results / seed 结果与人为抬高的证明门槛
* **Material (Illustrative)**: Under the same experimental setup, the method outperforms the baseline in each of multiple random-seed runs, with similar gains across runs. Task: summarize the result for a paper.
* **Bad (Invented proof burden)**: The method improves performance across the evaluated seeds, but this has not fully established consistency across seeds, and further experiments are needed before such a claim can be made.
* **Good**: Our method consistently outperforms the baseline across random seeds.
* **Boundary**: 跨 seed 结论按所给结果判断，不把某个 seed 数量当作及格线，也不把正常的经验总结升级成无限保证再否定。
* **Single-run Material (Illustrative)**: One run achieves 84.2% accuracy with the method versus 80.1% with the baseline. The Methods section describes the run configuration. Task: rewrite the result sentence.
* **Single-run Good**: Our method achieves 84.2% accuracy, compared with 80.1% for the baseline.
* **Correct an unsupported claim**: If that single-run draft instead says `consistently across seeds`, replace it with the observed result above; do not keep the claim and append a denial. Do not force repeated `single-run` labels where the experimental setting is already clear.
* **Nearest Good Case (Actual conflicting evidence)**: If one seed reverses the gain and the variation changes the main comparison, report that observed variation. Discuss additional experiments when requested or when they resolve a concrete gap, not as an automatic tail on a supported conclusion.

---

## 4. Fiction / 小说实例

### 4.1 Dialogue Compression (ZH) / 严禁把对话压成转述
* **Bad**: 掌柜说十两银子太贵够买三车干草防潮，对方回他说干草是死物这法子是活路，掌柜又顶回去说死物便宜活路要价太黑。
* **Good**:
  “十两银子都够我买三车干草，把仓库垫上十年了！”掌柜笑了一下，“即便是一年一换，也都照样不返潮。”

  “可是干草是死物，这法子是活路呀！”

  “死物几个铜板就够了，而你的活路竟然要我十两？？”

### 4.2 English Fiction Cliché vs. Grounded Action
* **Bad**: She let out a breath she didn't know she was holding. A cold shiver ran down her spine. His voice was steady, steadier than before: "I'm not stopping you. Go."
* **Good**: Her shoulders relaxed when she heard the latch click shut. He was still reading the ledger. "The door's unlocked if you want to leave."

### 4.3 Standalone One-Line Paragraph (Nearest Good Case)
* **Valid use**: After two full paragraphs describing barge crews hauling boats inch by inch upstream while rafts shoot past downstream, end with one punchy standalone line:
  `同样一条江，顺水一日千里，逆水寸步难行。`

### 4.4 Clipped Fragments & Tone Weighing (ZH) / 中文碎句与语气称重
* **Material（创作对照）**：谈判破裂后，男方承认这次吃亏，但仍记恨女方；女方不回应他的威胁，让他回屋睡，自己留下看守。桌上有杯子。
* **Bad**:
  他把杯子放下。
  声音没抖，但比刚才稳：“行，我认。这个账我记住了。”
  她没接那句话。只抬头看了一眼：“回去睡，我守着。”
* **Good**:
  他把杯子搁回桌上，但是手却没有松开，还盯着她说：“这回算是我吃亏了。你做过什么，我是不会忘的。”

  她抬头看了他一眼，没答这句话：“你回屋睡去吧，今晚我留在这儿就行。”
* **Boundary**: 两种写法使用同一场景意图。去掉碎句、语气称重和套话，保留记恨与拒绝回应；不把人物改成认债还钱，也不要求人物变温和。

---

## 5. Code & Review / 工程代码与审查

### 5.1 Speculative Defense vs. Trust Boundary & Existing Protections (Nearest Good Case)
* **Scenario A (New code, internal config)**: Passing `timeout_ms` from an internal config file to an HTTP client.
  * **Overengineered**: Creating `TimeoutPolicyFactory` and `AbstractTimeoutValidator`, then wrapping every downstream call in `try/except Exception: return 3000` (silently hiding broken config).
  * **Minimal complete**: Validate `timeout_ms > 0` once at startup and fail fast if invalid; downstream callers use the validated value directly.
* **Scenario B (External input, KEEP)**: If `timeout_ms` comes from an **external user API request**, range-checking (`100 <= timeout_ms <= 30000`) and returning HTTP `400` is a mandatory trust-boundary defense. Never cut it.
* **Scenario C (Unclear legacy check, TRACE FIRST)**: Seeing an unfamiliar `if (!row.legacy_flag) return;` in an old billing service is not grounds to delete it as "bloat." Trace callers and historical data first; remove only after confirming it is genuinely dead.

### 5.2 Change-Mode Verification + Conditional Disclosure
* **Bad**: I've updated the authentication flow and cleaned up several related parts. Everything should be working smoothly now!
* **Good (Actual skipped/unverified work)**: Magic-link login now works end to end, and the tests in `tests/auth.spec.ts` pass. The implementation is in `src/auth.ts`. To try it locally, run `npm run dev` and open `/login`.
  Rate limiting on `/login` was left out on the assumption that the internal beta has fewer than 50 users; add a Redis limiter before public launch. SMTP delivery has not been tested with production credentials.
* **Good (No skipped checks or material risks)**: Magic-link login now works end to end, and the tests in `tests/auth.spec.ts` pass.

### 5.3 Code Review Finding Format
* **Vague**: Consider refactoring `close_day.py` to improve timezone robustness and maintainability.
* **Concrete**:
  1. **Orders after midnight billed to the previous day** (`billing/close_day.py:40-52`)
     * **Problem**: The midnight job reads `date.today()` in server UTC, so an order placed at 00:30 Berlin time lands on the prior day's invoice.
     * **Fix**: Compute the date in the shop's timezone: `datetime.now(ZoneInfo("Europe/Berlin")).date()`.
     * **Impact if skipped**: Early-morning orders misalign with accounting reports and require manual adjustment.
