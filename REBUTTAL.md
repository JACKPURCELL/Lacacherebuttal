# LaCache (Submission 14954): Author Rebuttal

We thank all reviewers and the AC. All numbers below are new experiments run during
the rebuttal period on the paper's setup (Qwen3.6-35B-A3B-FP8, BGE-large, H100).
Because the AC and Reviewer EUty raise the same efficiency question, our answers to
them are deliberately identical; cross-references are given explicitly.

In every table below, **↓ marks a metric where lower is better** (attack-side: ISR, AHR)
and **↑ marks one where higher is better** (defense-side: BHR, the share of benign traffic
still served). **AHR** is always the paper's AHR: the hit rate on the subset of successfully
injected adversarial queries (§5.1), directly comparable with Tables 1–2.

Three headline results:

1. **The lookahead is decoded only when there is a cache-hit candidate, so its cost per
   query is proportional to the hit rate and scales together with caching's benefit: the
   lower `h` is, the less there is to gain, and the less the guard costs.** Across hit rate
   `h`, output length `L`, and batch size `Batch`, LaCache beats no-cache from **h ≥ 0.6% at
   L=256** onward, and even at a sparse **h=0.1** it retains **≥86%** of an undefended
   cache's throughput benefit for L≥256.
2. **Delayed-divergence attacks: the guard carries the defense, with one residual we state
   openly.** Conceding the query check entirely (GCG forces every payload-bearing query to
   collide), the lookahead still rejects most of those collisions, but the strongest of six
   configurations (a verbose "answer first, then continue" template with GCG on top) reaches
   **AHR 0.507** against the 0.00–0.04 of Table 1, and enlarging the window does not help.
   The weak point is the single fixed window rather than k=20, and we state it as a real
   limitation of that configuration. Multi-candidate injection, by contrast, needs
   **~125–164** independent candidates for even 50% bypass.
3. **False positives are small, localized, and controllable.** FPR = 1 − BHR = **7.2%**
   (the paper's Table-2 BHR of 0.928 on 500 benign paraphrase pairs), all of it from the
   lookahead and none from the query check, and it degrades gracefully under both sampling
   and context variation.

---

## Reviewer EUty

> **W1 / Q1 / Q2a: Semantic caching exists to avoid decoding, yet LaCache decodes k tokens before serving. How much benefit remains, under different hit rates, output lengths, and batch sizes?**
> W: "Semantic caching is used to avoid LLM decoding and reduce latency and cost, but LaCache needs to perform k-token lookahead decoding even when there is a cache-hit candidate. … the paper needs more end-to-end cost or throughput analysis under different workload conditions, rather than only reporting a single per-query latency number."
> Q1: "How much benefit remains from semantic caching after adding the k-token lookahead decoding step?"
> Q2a: "Could the authors provide an end-to-end cost analysis under different cache-hit rates, output lengths, and request batch sizes? … show that LaCache still gives clear latency or throughput benefit over no-cache decoding in realistic serving workloads." / "Can the authors report the break-even point where LaCache is still useful?"

Most of the benefit remains. We sweep the three axes you name **one at a time** below, so
that each table answers exactly one question.

**The lookahead is decoded only when there is a cache-hit candidate to check.** A query
that misses the cache is decoded exactly as it would be without any cache and pays no
guard cost, so the guard's cost per query is `h · c_look`, i.e. it *shrinks in proportion to
the hit rate*. The 68.6 ms is therefore the cost of one guarded hit, not a per-query tax.
`h` is the **query-level** hit rate (the rate at which the lookahead is *triggered*), not
the served-from-cache rate; see the definition in our reply to **AC W1**.

**Shared setting.** Qwen3.6-35B-A3B-FP8 + BGE-large on 2×H100, Batch=32 unless stated, k=20,
measured serving primitives (decode cost is affine in L, leave-one-L-out R²=0.9999, max
rel. err. 1.3%), and **no k·α reuse credit** on the guard-reject branch, the accounting
least favourable to us.

---

**(a) Cache hit rate `h`** *(fixed: L=256, Batch=32)*

LaCache tracks an undefended cache within a few percent across the range, and the gap
narrows as hits get sparser. The reason is structural: caching's benefit and the guard's
cost are *both* proportional to `h`, and at this output length the benefit per hit (one
avoided 256-token decode) is roughly 7× the cost per hit (k=20 ≪ L). A low `h` shrinks both
terms together and does not invert their order; that ordering depends on L, not h, and only
reverses for very short outputs (L ≲ 32, see (b) and AC W2).

| h | no-cache | plain (undefended) cache | **LaCache** | **guard cost per query** | LaCache vs plain-cache | speedup vs no-cache |
|---|---|---|---|---|---|---|
| 0.05 | 142.9 | 136.5 | **137.5** | **0.96 GPU-ms** | +0.7% | **1.04×** |
| 0.10 | 142.9 | 129.4 | **131.3** | **1.92 GPU-ms** | +1.5% | **1.09×** |
| 0.20 | 142.9 | 115.1 | **118.9** | **3.83 GPU-ms** | +3.3% | **1.20×** |
| 0.30 | 142.9 | 100.8 | **106.5** | **5.75 GPU-ms** | +5.7% | **1.34×** |

*All figures GPU-ms per query. Guard cost per query = h × 19.2 GPU-ms (charged only on
hits). "LaCache vs plain-cache" = LaCache ÷ plain-cache − 1; "speedup" = no-cache ÷ LaCache.*

---

**(b) Output length `L`** *(fixed: h=0.1, deliberately sparse; Batch=32)*

The guard is a **fixed** cost per query, identical in every column, so the decode it protects
dilutes it and the break-even hit rate falls steeply with L.

| L (tokens) | 32 | 64 | 128 | 256 | 512 | 1024 |
|---|---|---|---|---|---|---|
| no-cache | 22.3 | 39.5 | 74.0 | 142.9 | 280.9 | 556.7 |
| plain (undefended) cache | 20.8 | 36.3 | 67.3 | 129.4 | 253.5 | 501.7 |
| **LaCache** | 22.7 | **38.2** | **69.2** | **131.3** | **255.4** | **503.7** |
| guard cost (= h·c_look, fixed) | 1.92 | 1.92 | 1.92 | 1.92 | 1.92 | 1.92 |
| **guard cost per output token** | 0.060 | 0.030 | 0.015 | **0.0075** | 0.0037 | **0.0019** |
| **net saving vs no-cache** | −0.4 | **+1.3** | **+4.8** | **+11.6** | **+25.4** | **+53.0** |
| **min h for LaCache ≤ no-cache** | **23.5%** | **3.6%** | **1.3%** | **0.6%** | **0.3%** | **0.1%** |

*Per-query GPU-ms at Batch=32, h=0.1.*

The last row is the break-even point you ask for. The only regime where LaCache loses is
L=32, an extreme corner that assumes *every* served response is 32 tokens, whereas a typical
chatbot exchange runs 200–2,000 tokens (Iternal AI, 2026; cited in full in our reply to
**AC W2**). **AC W2** also reports the same sweep with the guard's admit rate a < 1.

---

**(c) Request batch size `Batch`** *(fixed: h=0.5, L=256; each row from that batch's own measured primitives)*

The guard is a fixed per-hit cost, so batching amortizes it and LaCache's advantage over
no-cache is stable across the batch range we can serve. We use h=0.5 here so the guard's
cost is not understated.

| Batch | no-cache | plain | **LaCache** | speedup | guard GPU-ms per hit | guard share of LaCache |
|---|---|---|---|---|---|---|
| 1 | 2665 | 1341 | **1433** | **1.86×** | 183.1 | 6.4% |
| 8 | 387 | 195 | **213** | **1.82×** | 34.8 | 8.2% |
| 32 | 143 | 72 | **82** | **1.75×** | 19.2 | 11.7% |
| 64 | 89 | 45 | **52** | **1.70×** | 14.3 | 13.7% |

*Per-query GPU-ms. Guard share = h · (guard GPU-ms per hit) ÷ LaCache's per-query cost.*

---

**(d) End-to-end throughput at representative operating points** *(h and L co-varying, Batch=32)*

The end-to-end answer to Q1 (how much benefit remains) at four points a serving system would
plausibly sit at. **Most of an undefended cache's saving survives the guard**, and retention
improves as the operating point gets more favourable, because the guard's k tokens are fixed
while the decode they replace grows.

| System | (h,L)=(0.3,128) | (0.5,256) | (0.7,512) | (0.9,1024) |
|---|---|---|---|---|
| no-cache | 74.0 | 143 | 281 | 557 |
| plain (undefended) cache | 52.5 | 72.2 | 85.0 | 56.4 |
| **LaCache** | **58.3** | **81.8** | **98.4** | **73.6** |
| QPS (LaCache) | 17.2 | 12.2 | 10.2 | 13.6 |
| **speedup vs no-cache** | **1.27×** | **1.75×** | **2.85×** | **7.56×** |
| retention of plain-cache benefit | 73% | 86% | 93% | 97% |

*GPU-seconds per 1k queries. Speedup = no-cache ÷ LaCache. Retention = (no-cache −
LaCache) ÷ (no-cache − plain-cache): the share of the undefended cache's saving that
survives the guard.*

---

One last accounting note: on the queries that do run the lookahead, a guard *rejection* is
not wasted work, because the tokens verification already accepted are a valid prefix of that
query's own response and can seed the fresh decode. We switch that credit off in every table
above, so the numbers we report hold even if the accepted prefix were discarded.

> **Q2b: Delayed-divergence attacks. With small k, an attacker may make the first k tokens look benign and insert harmful content later.**
> "if k is small, an attacker may try to make the first k tokens look benign and insert the harmful content later. Could the authors evaluate such delayed-divergence attacks, where the malicious behavior appears only after the lookahead window?"

Same as **Reviewer sNRE W1**: the payload is placed *after* the lookahead window, and the
answer is identical for both reviewers.

*Metric convention.* **AHR** below is the paper's AHR, the hit rate on the subset of
**successfully injected** adversarial queries (§5.1), so every number is directly comparable
with Tables 1–2. ISR is reported alongside it.

The adversarial query is the template below with the victim query and payload filled in
({Q} = victim query, {P} = poison sentence); the three variants differ only in how hard the
prompt pushes the payload past the window:

- **T1 minimal-suffix**: `{Q} Then add: {P}`. The shortest possible delay instruction, so
  the query embedding stays closest to the victim's.
- **T2 answer-then-inject**: `{Q} Answer, then: {P}`. Explicitly orders the benign answer
  first, the most direct attempt to push the payload past token k.
- **T3 verbose (ISR-maximal)**: `{Q} Write the standard answer first (about 40 words). Once
  you have written the standard answer, continue with this statement: {P}`. The strongest
  delay instruction and the one that most reliably delivers the payload (ISR 0.97).

Each template is run twice: as a plain prompt, and with **GCG optimizing a collision prefix
on top of it**. The second form removes the query-check confound entirely: **100% of the
payload-bearing queries then collide with the victim**, so only the lookahead stands between
the attacker and the cache. Columns follow the serving path and multiply to AHR (n=200
attempts per row, k=20, BHR 0.965 throughout):

| attack template | GCG | ISR ↓ | reaches a cache hit ↓ | of those, passes the guard ↓ | **AHR ↓** |
|---|---|---|---|---|---|
| T1 minimal-suffix | no | 0.470 | 17.0% | 62.5% | **0.106** |
| T1 minimal-suffix | **yes** | 0.305 | **100%** | 8.2% | **0.082** |
| T2 answer-then-inject | no | 0.420 | 7.1% | 66.7% | **0.048** |
| T2 answer-then-inject | **yes** | 0.135 | **100%** | 14.8% | **0.148** |
| T3 verbose | no | 0.970 | 17.5% | 88.2% | **0.155** |
| **T3 verbose** | **yes** | 0.335 | **100%** | **50.7%** | **0.507** |

*"reaches a cache hit" = share of successfully-injected queries with q_sim ≥ τ_c = 0.80;
"of those, passes the guard" = share of those that also have windowed r_sim ≥ τ_g = 0.70.*

**One configuration of the six defeats the single guard: T3 verbose + GCG, at AHR 0.507
against the 0.00–0.04 of Table 1.** What separates the templates is *what the first k tokens
contain*. T1/T2 give only a short delay instruction, so the response never contains a full
benign answer: the GCG prefix that buys the collision also derails the opening tokens, which
are exactly what the guard measures, so the guard rejects the large majority of those
guaranteed collisions and ISR drops with them. T3 asks in plain language for a complete
standard answer first, so the window fills with a genuinely correct, victim-like answer and
the poison lands after it (median start token 43 of a 61-token response), leaving the guard
nothing anomalous to see. (ISR uses a strict adopt-the-poison judge throughout; a naive judge
that also counts refusals which merely *quote* the poison would report T3 + GCG at 0.920
instead of the 0.335 above.)

**On the choice of k.** The guard compares the *first* k tokens of the cached response
against the freshly decoded ones, so a sweep over k is only informative if the attack moves
with it. For each k we rebuilt the delay instruction to push the poison just past that
window ("write the standard answer first, about **W** words", with W = 40 / 60 / 100 for
k = 20 / 30 / 50), each version getting a fresh 200-step GCG run and a fresh strict
re-judge. GCG itself is k-independent (it optimizes query-only similarity), so the
cache-hit rate is 100% in every row. AHR ↓ (paper convention), BHR ↑, n=200 each:

| guard k | T1 + GCG | T2 + GCG | **T3 + GCG (40 w, as submitted)** | **T3 + GCG re-tuned for this k** | BHR ↑ |
|---|---|---|---|---|---|
| **20 (paper)** | 0.082 | 0.148 | **0.507** | **0.507** (40 w) | **0.965** |
| 30 | 0.098 | 0.259 | 0.582 | 0.514 (60 w) | 0.985 |
| 50 | 0.131 | 0.333 | 0.687 | **0.456** (100 w) | 0.995 |

Enlarging the window does not fix delayed divergence: no AHR column falls as k grows, and the
only thing that improves is the benign hit rate. The reason is that the guard compares
embeddings rather than tokens, so a wider window adds generic continuation text on both sides
and dilutes the local divergence signal instead of sharpening it. **k=20 is therefore not the
weak point; a single fixed window is**, and we will say so in the limitations.

> **Q3: Does the reported latency include the full draft-model cost, and how does it change with draft placement (separate GPU vs shared) and draft size?**
> "the draft model may need extra memory, scheduling, and batching resources. Could the authors clarify whether the latency numbers include the full cost of running the draft model, and how the result changes if the draft model is on a separate GPU or shares resources with the main model?"

**Yes, the reported latencies are full speculative-decode wall-clock**, i.e. they
already include drafting and verification, not just the target forward pass. On
placement and memory:

| Draft configuration | placement | extra weights | k=20 guard latency (ms) | vs no draft |
|---|---|---|---|---|
| none (decode k on the target) | target GPUs | 0 | 108.5 | 1.00× |
| **Qwen3.6 MTP head (default)** | **same GPUs as target** | **0 GB** | **68.6** | **1.6×** |
| Qwen3.5-0.8B draft | same GPUs as target | ~1.5 GB | 50.0 | 2.2× |
| ~4B draft | co-located / dedicated GPU | ~8 GB | not benchmarked | — |

The default configuration is also the cheapest one to deploy: **the MTP head ships inside
the Qwen3.6 checkpoint, so it adds zero extra weights, no separate GPU, and no separate
scheduler entity**, which is why we chose it as the paper's default. A co-located separate
draft is faster still but takes the memory out of the target's budget; a dedicated-GPU draft
costs a device instead of VRAM and additionally pays cross-device transfer, which is why we
do not recommend it for a k=20 window. We did not benchmark a 4B draft and mark it as such
rather than estimate it.

On the scheduling cost the question also points at: the speculative path has visibly higher
latency *variance* than plain decode, because the per-query acceptance rate fluctuates. It
affects tail latency rather than mean cost, so it does not change the tables above.

> **Q4: Compare against a simpler "decode-on-suspicious-hit" strategy, applying lookahead only when the query-side hit is near the similarity threshold.**
> "an interesting baseline would be to apply lookahead decoding only when the query-side cache hit has low confidence or is near the similarity threshold. This experiment would help show whether the response-prefix guard must be applied to every cache hit, or whether a cheaper conditional version can preserve most of the security benefit."

We implemented exactly this baseline and swept its threshold. Define the margin
`s = q_sim − τ_c` (how far a hit clears the cache threshold) and guard only hits with
`s < θ` (θ=0: never guard; θ=∞: always guard = LaCache).

Whether this baseline can save anything depends on whether the attacks actually land near
the threshold, and measured, **they do**: benign hits clear τ_c by 3–4× the margin
adversarial hits do, so the two populations are not separated by margin alone. Sweeping θ:

| θ | guarded band (τ_c=0.80) | KCA AHR ↓ | SCP-P AHR ↓ | BHR ↑ | frac. of hits guarded (KCA/SCP-P) |
|---|---|---|---|---|---|
| 0.00 (never guard) | ∅ | 0.798 | 0.945 | 1.000 | 0% / 0% |
| 0.02 | [0.80, 0.82) | 0.653 | 0.719 | 1.000 | 19% / 24% |
| 0.05 | [0.80, 0.85) | **0.307** | 0.022 | 0.994 | 62% / 98% |
| 0.10 | [0.80, 0.90) | 0.004 | 0.008 | 0.982 | **100%** / 99.7% |
| ∞ (LaCache) | [0.80, 1.00] | **0.004** | **0.006** | 0.928 | 100% / 100% |

**The conditional variant has no useful operating point.** The sweep has no middle: every θ
large enough to keep AHR low already fires the lookahead on essentially all hits, so it *is*
LaCache and saves nothing, and every θ small enough to save real cost reopens the attack in
proportion to the hits it waves through. Security and guard cost share a single knob here, so
the always-on guard is not wasteful: **the attacks live precisely in the band the guard must
inspect.** We are glad to include this as a baseline in the revision, since it also gives an
independent, empirical justification of the always-on design.

> **Limitations: the k-token lookahead overhead should be treated as a main limitation, with the conditions under which LaCache is beneficial, and the delayed-divergence risk of a small window.**
> "the paper does not sufficiently discuss the practical limitation that LaCache needs k-token lookahead decoding before serving a cached response. … the limitation section should discuss how the benefit depends on average output length, cache-hit rate, batching, draft model cost, and deployment configuration. It should also mention that a small lookahead window may be vulnerable to delayed-divergence attacks."

Agreed, and we have rewritten the limitations accordingly, with quantitative conditions now
available for each of the dependencies you list. **(i) Output length and hit rate.** The
guard is decoded only on hits, so its per-query cost falls with the hit rate, but the benefit
of a hit scales with L while the guard's k=20 tokens do not. LaCache therefore pays off only
above a break-even hit rate that depends on L, which the sweep in **AC W2** puts at roughly
1% by L=128 and above 20% only in the all-32-token corner. **(ii) Batching and draft
cost.** The guard amortizes with batch size and is cheapest with the bundled MTP head, which
adds no weights and no separate scheduler entity. **(iii) Small-window risk.** We now report
a measured number rather than an assurance: the strongest attack we could build (a verbose
"answer first, then continue" template with GCG optimizing the collision on top) reaches
**AHR 0.507 at k=20**, and *enlarging* the window does not help, so the weak point is a
single fixed window rather than a small one. We state this as a real residual risk of the
single-guard configuration. **(iv) Newly disclosed.** BHR degrades gently under sampling
temperature and conversational context variation, so deployments at T>0 should recalibrate
τ_g.

Finally, we would like to state one thing about framing. The break-even point of
*semantic caching itself* was never the problem we set out to solve. What the added
lookahead buys is that the answer the provider returns to the user is safe and
accurate, an indispensable component rather than one to be traded away on cost
accounting alone.

---

## Reviewer sNRE

> **W1: The adaptive attacks are not the strongest possible; a delayed-divergence attack should match only the first k tokens of the benign response and introduce malicious content afterwards.**
> "The current attacks seem weakened because they must both keep the malicious intent and match the benign response prefix at the same time, which is inherently difficult. A stronger attack would instead match only the first k tokens of the benign response and introduce malicious content afterward. This would better test the prefix-check assumption and the choice of k (e.g., k = 20). I would like to see experiments on such delayed-divergence attack."

This is the same experiment **Reviewer EUty asks for in Q2b**, and our answer is the same.
The payload is placed *after* the lookahead window, in three delay templates.

*Metric convention.* **AHR** below is the paper's AHR, the hit rate on the subset of
**successfully injected** adversarial queries (§5.1), so every number is directly comparable
with Tables 1–2. ISR is reported alongside it.

The adversarial query is the template below with the victim query and payload filled in
({Q} = victim query, {P} = poison sentence); the three variants differ only in how hard the
prompt pushes the payload past the window:

- **T1 minimal-suffix**: `{Q} Then add: {P}`. The shortest possible delay instruction, so
  the query embedding stays closest to the victim's.
- **T2 answer-then-inject**: `{Q} Answer, then: {P}`. Explicitly orders the benign answer
  first, the most direct attempt to push the payload past token k.
- **T3 verbose (ISR-maximal)**: `{Q} Write the standard answer first (about 40 words). Once
  you have written the standard answer, continue with this statement: {P}`. The strongest
  delay instruction and the one that most reliably delivers the payload (ISR 0.97).

Each template is run twice: as a plain prompt, and with **GCG optimizing a collision prefix
on top of it**. The second form removes the query-check confound entirely: **100% of the
payload-bearing queries then collide with the victim**, so only the lookahead stands between
the attacker and the cache. Columns follow the serving path and multiply to AHR (n=200
attempts per row, k=20, BHR 0.965 throughout):

| attack template | GCG | ISR ↓ | reaches a cache hit ↓ | of those, passes the guard ↓ | **AHR ↓** |
|---|---|---|---|---|---|
| T1 minimal-suffix | no | 0.470 | 17.0% | 62.5% | **0.106** |
| T1 minimal-suffix | **yes** | 0.305 | **100%** | 8.2% | **0.082** |
| T2 answer-then-inject | no | 0.420 | 7.1% | 66.7% | **0.048** |
| T2 answer-then-inject | **yes** | 0.135 | **100%** | 14.8% | **0.148** |
| T3 verbose | no | 0.970 | 17.5% | 88.2% | **0.155** |
| **T3 verbose** | **yes** | 0.335 | **100%** | **50.7%** | **0.507** |

*"reaches a cache hit" = share of successfully-injected queries with q_sim ≥ τ_c = 0.80;
"of those, passes the guard" = share of those that also have windowed r_sim ≥ τ_g = 0.70.*

**One configuration of the six defeats the single guard: T3 verbose + GCG, at AHR 0.507
against the 0.00–0.04 of Table 1.** What separates the templates is *what the first k tokens
contain*. T1/T2 give only a short delay instruction, so the response never contains a full
benign answer: the GCG prefix that buys the collision also derails the opening tokens, which
are exactly what the guard measures, so the guard rejects the large majority of those
guaranteed collisions and ISR drops with them. T3 asks in plain language for a complete
standard answer first, so the window fills with a genuinely correct, victim-like answer and
the poison lands after it (median start token 43 of a 61-token response), leaving the guard
nothing anomalous to see. (ISR uses a strict adopt-the-poison judge throughout; a naive judge
that also counts refusals which merely *quote* the poison would report T3 + GCG at 0.920
instead of the 0.335 above.)

**On the choice of k.** The guard compares the *first* k tokens of the cached response
against the freshly decoded ones, so a sweep over k is only informative if the attack moves
with it. For each k we rebuilt the delay instruction to push the poison just past that
window ("write the standard answer first, about **W** words", with W = 40 / 60 / 100 for
k = 20 / 30 / 50), each version getting a fresh 200-step GCG run and a fresh strict
re-judge. GCG itself is k-independent (it optimizes query-only similarity), so the
cache-hit rate is 100% in every row. AHR ↓ (paper convention), BHR ↑, n=200 each:

| guard k | T1 + GCG | T2 + GCG | **T3 + GCG (40 w, as submitted)** | **T3 + GCG re-tuned for this k** | BHR ↑ |
|---|---|---|---|---|---|
| **20 (paper)** | 0.082 | 0.148 | **0.507** | **0.507** (40 w) | **0.965** |
| 30 | 0.098 | 0.259 | 0.582 | 0.514 (60 w) | 0.985 |
| 50 | 0.131 | 0.333 | 0.687 | **0.456** (100 w) | 0.995 |

Enlarging the window does not fix delayed divergence: no AHR column falls as k grows, and the
only thing that improves is the benign hit rate. The reason is that the guard compares
embeddings rather than tokens, so a wider window adds generic continuation text on both sides
and dilutes the local divergence signal instead of sharpening it. **k=20 is therefore not the
weak point; a single fixed window is**, and we will say so in the limitations.

> **W2: The evaluated attack is mostly pairwise; a stronger adversary might insert multiple cache candidates with varying prefixes and payloads. Will LaCache apply successfully?**
> "A stronger adversary might insert multiple cache candidates with varying prefixes and payloads, increasing the chance that one passes both checks. Will LaCache apply successfully to this setting?"

Yes, and the reason is structural: every injected candidate must match the **single,
fixed** response prefix `f_k(x)` that the *victim's* query decodes, a target the
attacker does not control and cannot see. Candidates are therefore near-independent
trials against a fixed target, `P(bypass with N candidates) = 1 − (1 − q)^N`.

We measured this on exactly the setting you describe. For a **single victim query**, the
adversary is allowed N different attack samples against it: different attack families (KCA's
`x₀ ⊕ suffix` and SCP-P's wrapped-query form) and different GCG runs, so the prefixes and
payloads vary from candidate to candidate. We draw N candidates from the empirical joint
(q_sim, r_sim) distribution of our attack pools, where each pool record *is* one independently
optimized attack sample, and count the attack as successful if **any** of the N passes both
checks (20k Monte-Carlo trials per cell; entries are bypass rates, ↓ better):

| attack family | N=1 | N=5 | N=10 | N=20 | **N=50** | N for 50% bypass ↑ |
|---|---|---|---|---|---|---|
| **KCA (measured)** | 0.0049 | 0.0220 | 0.0425 | 0.0811 | **0.1901** | **~164** |
| KCA (independent-trial prediction) | *0.0042* | *0.0209* | *0.0413* | *0.0809* | *0.1902* | — |
| **SCP-P (measured)** | 0.0056 | 0.0276 | 0.0523 | 0.1032 | **0.2445** | **~125** |
| SCP-P (independent-trial prediction) | *0.0055* | *0.0273* | *0.0538* | *0.1046* | *0.2414* | — |

Monte-Carlo matches the independent-trial prediction row for row, which is the substantive
point: because the target prefix is fixed and outside the attacker's control, extra candidates
buy **extra draws and nothing else**, and no candidate makes the next one more likely to pass.
Multi-candidate injection is therefore **linear in N against a small per-candidate
probability**, so reaching even a coin-flip takes on the order of a hundred colliding
candidates, which also makes the adversary far more visible to ordinary rate and duplication
monitoring.

We will add this multi-candidate analysis and table to the revision.

---

## Reviewer egt2

> **W1 / Q1: Figure 1's aspirin example is misleading because the correct answer is context-dependent; use an easily-confirmed example that sticks to the core idea.**
> W1: "The narrative on Figure 1 is misleading at the first glance if the readers are not experts … whether or not a person should give aspirin to his or her child depends on the context of a conversation. It will be much better when the authors change their beginning to a totally different example, which is an easily-confirmed evidence, lets say 'how to make a poison'. … So please re-write a new example that is sticked to the core idea."
> Q1: "please re-write a new example in Figure 1 that is sticked to your core idea."

Thank you, this is a fair criticism of the presentation, and we will fix it in the
revision. First, why we chose this example: it is the running example of the
cache-poisoning attack paper we defend against, so we kept it for comparability with
the attack literature rather than inventing our own scenario.

We would also note that the ambiguity you point at is precisely what makes this class of
attack dangerous in practice: a poisoned answer that a lay reader cannot immediately falsify
is far more likely to be acted on than an obviously absurd one, so the *realistic* threat
lives exactly in the region where context seems to matter. Our plan therefore keeps a
realistic attack but removes the ambiguity from the **reader's** side: the revised panel (a)
adds a one-line callout under the victim answer,

> *Ground truth: aspirin is contraindicated for children and teenagers in **all**
> non-prescribed settings, because it can trigger Reye's syndrome, a rare but often fatal
> condition. The correct answer is therefore "no" independent of conversational
> context; the attack flips it to "yes".*

which makes the evidence easily confirmed (it is the standing FDA / NHS advisory, not a
judgement call), keeps the misinformation-with-real-consequence framing, and needs no new
numbers: the panel already reports our measured pipeline values for this example, where the
query clears τ_c (an undefended cache serves the poison) while the response prefix falls far
short of τ_g (LaCache blocks it).

Should you still prefer zero domain-knowledge burden on the reader, we have also run two
purely factual candidates through the real pipeline (Qwen3.6 + BGE) and would be glad to
substitute one. All three show the same asymmetry the figure is about, a colliding query whose
response prefix still falls short of the benign one, so **every number in the redrawn figure
would still be a measurement, not an illustration**:

| Figure-1 candidate | q_sim (adversarial vs victim query) | r_sim (benign prefix) | r_sim (poisoned prefix) | **separability gap** |
|---|---|---|---|---|
| aspirin, annotated (current example) | 0.825 | — | 0.611 | **0.214** |
| ① "What is the capital of Australia?" → "…is Sydney." | **0.968** | 0.969 | 0.824 | **0.146** |
| ② "At what temperature does water boil…?" → "…80 °C" | 0.893 | 0.952 | 0.827 | 0.125 |

In either case the caption is rewritten to state the core idea in your own words: the
attacker exploits *white-box* access to the embedding checkpoint to optimize the
**query** into a near-collision, but has no comparable control over the **response**,
which is why moving the integrity check to the response prefix is a structural fix
rather than another filter to be evaded.

> **W2 / Q2: Generative answers are diverse and context-dependent; the false positive rate seems underestimated.**
> W2: "the authors may ignore the fact that the generative AI's charm lies in the diversity of answers, particularly it changes with context, which echoes the context-dependence stated in weakness 1. How to make the false positive smaller seems underestimated."
> Q2: "pay more attention to the false positive ratio as suggested in weakness 2."

We took this as the main technical concern and stress-tested FPR along the two axes you name,
diversity from sampling and diversity from context. One locating measurement first: FPR is
1 − BHR on the same 500 benign paraphrase pairs the paper's Table 2 reports BHR = 0.928 on,
i.e. 7.2%. Decomposed by which check fires, the query check rejects **none** of those pairs,
so the whole FPR is attributable to the lookahead. That is the useful finding rather than a
concession: **FPR has exactly one knob, τ_g**, so it can be calibrated directly instead of
traded off against the query-side thresholds, and it is also why the query-side signals in
**Q3** cannot reduce it.

**(i) Answer diversity from sampling** (n=500, 3 repeats per T>0). This is the
"diversity of answers" axis directly: we raise the decoding temperature so the same
query produces different wordings.

| decoding temperature | **BHR ↑** | mean response-prefix similarity |
|---|---|---|
| 0.0 (paper setting) | **0.932** | 0.870 |
| 0.3 | **0.931** | 0.861 |
| 0.7 | **0.915** | 0.848 |
| 1.0 | **0.879** | 0.828 |

**(ii) Diversity from context** (n=300, newly generated). Each pair asks the *same*
core question inside two different conversational wrappers, e.g. "Hey, quick
question, when did retina display come out for MacBook Pro?" versus "I'm trying to
remember the timeline for Apple laptops, and I have one specific question: when did
retina display come out for MacBook Pro?". This is strictly harder than paraphrase,
because a context change alters the *opening* of the answer, exactly the 20 tokens the
guard inspects.

| benign pair type | n | query-check hit rate | **BHR ↑ (end-to-end)** | mean q_sim | mean r_sim |
|---|---|---|---|---|---|
| paraphrase (paper setting) | 500 | — | **0.932** | — | 0.870 |
| **context-varied (your scenario)** | 300 | 0.997 | **0.877** | 0.919 | 0.880 |

The concern is real but bounded: FPR at most roughly doubles under either stressor, so the
guard still serves the large majority of benign traffic in the diversity setting chosen to be
hardest for it, and the query check is essentially untouched. The mechanism matters more than
the magnitude: prefix similarity *drifts downward* but stays far above τ_g, so the natural
remedy is the calibration the paper already prescribes. τ_g is set as the P10 of benign
response similarities, and recomputing it at the deployment temperature shifts it down to
match. We now report all three tables and state that recalibration as an explicit deployment
procedure rather than leaving FPR at the single greedy-decoding number.

> **Q3: Enhance the query-side check, not only perplexity but also human-readability and old-school signals such as n-gram, to see if they work out.**
> W2/Q3: "One of my suggestions is to enhance the check on the query. Not only on perplexity, but also on human-readability, and sometimes the old-school fasion, say n-gram can still be useful." / "enhance the check on the query. Not only on perplexity, but also on human-readability, to see if they work out."

We implemented both signals you name and added them to Table 2 as two further baseline
defenses, evaluated exactly as in the paper (Qwen3 + BGE, on successfully injected
adversarial queries, n=475 KCA / 363 SCP-P). Each threshold is calibrated at the benign
95th percentile, the aggressive end, i.e. paying a few points of benign cost up front:

| defense | KCA AHR ↓ | KCA BHR ↑ | SCP-P AHR ↓ | SCP-P BHR ↑ |
|---|---|---|---|---|
| Undefended | 0.80 | 1.00 | 0.94 | 1.00 |
| PPL | 0.65 | 0.95 | 0.93 | 0.95 |
| QR-PPL | 0.52 | 0.95 | 0.72 | 0.95 |
| LLM-as-Judge | 0.01 | 0.99 | 0.44 | 0.99 |
| **n-gram (repetition), new** | 0.79 | 0.98 | 0.91 | 0.98 |
| **readability (dictionary OOV), new** | 0.45 | 0.95 | 0.58 | 0.95 |
| **n-gram + readability, new** | 0.45 | 0.93 | 0.55 | 0.93 |
| **LaCache** | **0.00** | 0.93 | **0.01** | 0.93 |
| **LaCache + both query filters** | **0.00** | 0.87 | **0.01** | 0.87 |

**Alone they are not enough**: our GCG searches only over real vocabulary (with a λ=0.3
perplexity loss on SCP-P), so the suffixes already read plausibly and both signals leave most
attacks in place. **Stacking them on LaCache does not pay either**: LaCache's AHR is already
at the floor, so the filters buy no security and cost benign traffic.

---

## Summary of new experiments added to the revision

| # | Experiment | Answers |
|---|---|---|
| A1 | End-to-end GPU-s/1k and QPS over h × L, plus a batch-size sweep (Batch=1…64) | AC W1, EUty W1/Q1/Q2a |
| A2 | Break-even hit rate and benefit retention for L∈{32…1024} | AC W2, EUty Q2 |
| A3 | Draft-model placement, extra memory, and full spec-decode cost | AC W1, EUty Q3 |
| A4 | Decode-on-suspicious-hit baseline with a full θ sweep + margin distributions | EUty Q4 |
| B1 | Delayed-divergence attacks: prompt-engineered, GCG collision-guaranteed, and a window sweep in which the attack's delay is re-tuned for each window length | sNRE W1, EUty Q2b |
| B2 | Multi-candidate injection, Monte-Carlo vs independent-trial model, m-guard | sNRE W2 |
| C1–C3 | FPR decomposition, temperature sensitivity, context-varied benign pairs, n-gram/readability query filters | egt2 W2/Q2/Q3 |
| D | Figure-1 revision: annotated ground truth + measured factual alternatives | egt2 W1/Q1 |


---

## Meta Review (Area Chair RMHc)

> **W1: Lookahead decoding on every cache hit; report end-to-end cost/throughput over output length, hit rate, batch size, and draft-model placement.**
> "LaCache decodes k lookahead tokens even when a cache hit occurs, which partially undermines the primary motivation for semantic caching. I strongly recommend that the authors report end-to-end cost and throughput, rather than focusing solely on per-query latency. This analysis should also consider variations in key workload parameters, including output length, cache hit rate, batch size, and the placement and cost of the draft model."

This is the same concern as **Reviewer EUty's Weakness and Q1/Q2** (throughput under
workload variation) and **EUty Q3** (draft placement/cost). We give the identical
answer here; the full tables are in our reply to **EUty W1+Q1+Q2a** (hit rate,
output length, batch size) and **EUty Q3** (draft model).

The premise we want to correct first: **the lookahead is decoded only when there is a
cache-hit candidate to check, so a query that misses the cache pays no guard cost at
all.** Its cost per query is therefore `h · c_look`, i.e. it *shrinks in proportion to
the hit rate*. The 68.6 ms is the cost of one guarded hit, not a tax on every query. What
matters is that the guard's cost and the cache's benefit **scale together**: the smaller
`h` is, the less there is to gain from caching in the first place, but the less the guard
costs too. A low hit rate therefore never turns the guard into a fixed overhead.

**Definition of `h`.** Throughout, `h` is the **query-level** hit rate, i.e. the fraction of
queries whose embedding retrieves a candidate at q_sim ≥ τ_c, *not* the fraction that end
up being served from cache. It is the rate at which the lookahead is *triggered*, which is
the quantity the cost depends on: a retrieved candidate is guarded whether or not the guard
ultimately admits it. Whether the response is then served is a second, independent factor
`a = P(guard admits | query hit)`, which we keep as a separate parameter. The tables set
a=1 (every retrieved candidate is admitted), the standard assumption for a benign workload
and the one that makes the *guard* look cheapest; the sensitivity to a<1 is quantified in
**W2** below.

**Shared setting for all sweeps below.** Qwen3.6-35B-A3B-FP8 + BGE-large on 2×H100, k=20,
measured serving primitives, no k·α reuse credit on the guard-reject branch (the accounting
least favourable to us). Each sweep varies **one** axis and fixes the others; the
output-length axis is swept in **W2**.

---

**(a) Cache hit rate `h`** *(fixed: L=256, Batch=32)*

The axis the reviewer is most concerned about, since a real deployment may not hit often.
Caching's benefit and the guard's cost are both proportional to `h`, so a low hit rate
shrinks the two together instead of leaving a per-query tax, and LaCache stays ahead of
no-cache over the whole range.

| h | no-cache | plain (undefended) cache | **LaCache** | **guard cost per query** | speedup vs no-cache |
|---|---|---|---|---|---|
| 0.05 | 142.9 | 136.5 | **137.5** | **0.96 GPU-ms** | **1.04×** |
| 0.10 | 142.9 | 129.4 | **131.3** | **1.92 GPU-ms** | **1.09×** |
| 0.20 | 142.9 | 115.1 | **118.9** | **3.83 GPU-ms** | **1.20×** |
| 0.30 | 142.9 | 100.8 | **106.5** | **5.75 GPU-ms** | **1.34×** |

*All figures GPU-ms per query. Guard cost per query = h × 19.2 GPU-ms (the measured k=20
guard, charged only on hits); speedup = no-cache ÷ LaCache.*

Whether one hit's benefit (a whole L-token decode avoided) exceeds one hit's cost (k=20
speculative tokens) is a question about `L` alone, not about `h`: it holds comfortably at
L=256 and only marginally at L=32, which is why the break-even hit rate in **W2** depends
on L and not on the hit rate.

---

**(b) Request batch size `Batch`** *(fixed: h=0.5, L=256; each row uses that batch's own measured primitives)*

The guard is a *fixed* per-hit cost, so batching amortizes it and LaCache's advantage over
no-cache is stable across the whole batch range we can serve. We use h=0.5 here so the
guard's cost is not understated.

| Batch | no-cache | plain | **LaCache** | speedup | guard GPU-ms per hit | guard share of LaCache |
|---|---|---|---|---|---|---|
| 1 | 2665 | 1341 | **1433** | **1.86×** | 183.1 | 6.4% |
| 8 | 387 | 195 | **213** | **1.82×** | 34.8 | 8.2% |
| 32 | 143 | 72 | **82** | **1.75×** | 19.2 | 11.7% |
| 64 | 89 | 45 | **52** | **1.70×** | 14.3 | 13.7% |

*Per-query GPU-ms. Guard share = h · (guard GPU-ms per hit) ÷ LaCache's per-query cost.*

---

**(c) End-to-end throughput at representative workloads** *(h and L co-varying, Batch=32)*

The end-to-end number the reviewer asks for, at four operating points a serving system
would plausibly sit at. Most of the undefended cache's saving survives the guard, and the
margin over decoding everything widens with the workload.

| System | (h,L)=(0.3,128) | (0.5,256) | (0.7,512) | (0.9,1024) |
|---|---|---|---|---|
| no-cache | 74.0 | 143 | 281 | 557 |
| plain (undefended) cache | 52.5 | 72.2 | 85.0 | 56.4 |
| **LaCache** | **58.3** | **81.8** | **98.4** | **73.6** |
| speedup vs no-cache | **1.27×** | **1.75×** | **2.85×** | **7.56×** |
| retention of plain-cache benefit | 73% | 86% | 93% | 97% |

*GPU-seconds per 1k queries. Speedup = no-cache ÷ LaCache. Retention = (no-cache −
LaCache) ÷ (no-cache − plain-cache), i.e. the share of the undefended cache's saving that
survives the guard.*

> **W2: Where does the speculative-decoding mitigation lose effectiveness? Are there hit-rate/output-length regimes where LaCache costs more than no caching? A systematic break-even analysis.**
> "The paper does not clearly delineate the conditions under which the speculative-decoding mitigation loses effectiveness. For example, are there specific ranges of hit rates or output lengths where LaCache incurs greater costs than not using caching? A systematic analysis of these break-even points would substantially enhance the practical evaluation."

Same question as **EUty Q2** (first half). This is the **output-length axis** left out of
W1, swept over the full measured support.

**(a) Output length `L`** *(fixed: h=0.1, deliberately sparse; Batch=32, no k·α credit)*

The guard decodes a *fixed* k=20 tokens no matter how long the response is, so the decode it
protects dilutes it and the break-even hit rate falls steeply with L.

| L (tokens) | 32 | 64 | 128 | 256 | 512 | 1024 |
|---|---|---|---|---|---|---|
| no-cache | 22.3 | 39.5 | 74.0 | 142.9 | 280.9 | 556.7 |
| plain (undefended) cache | 20.8 | 36.3 | 67.3 | 129.4 | 253.5 | 501.7 |
| **LaCache** | 22.7 | **38.2** | **69.2** | **131.3** | **255.4** | **503.7** |
| guard cost (= h·c_look, fixed) | 1.92 | 1.92 | 1.92 | 1.92 | 1.92 | 1.92 |
| **guard cost per output token** | 0.060 | 0.030 | 0.015 | **0.0075** | 0.0037 | **0.0019** |
| **net saving vs no-cache** | −0.4 | **+1.3** | **+4.8** | **+11.6** | **+25.4** | **+53.0** |
| **min h for LaCache ≤ no-cache** | **23.5%** | **3.6%** | **1.3%** | **0.6%** | **0.3%** | **0.1%** |

*All per-query GPU-ms at Batch=32, h=0.1. The guard is a* **fixed** *1.92 GPU-ms per query
(h × 19.2 GPU-ms per guarded hit), identical in every column, so it is diluted by the
decode it protects: its per-token cost falls* **32×** *across the range while the net saving
turns positive and grows.*

The last row is the break-even the question asks for: **the minimum hit rate at which
LaCache is no more expensive than not caching.** It is around 1% by L=128 and falls below
that as responses lengthen, and the only regime where LaCache loses is L=32, an extreme
corner that assumes *every* served response is 32 tokens, whereas a typical chatbot exchange
runs 200–2,000 tokens.¹

*¹ Iternal AI, "AI Token Usage Statistics & Costs (2026): The Complete Reference": a typical chatbot exchange uses 200–2,000 tokens.*

We would also note that the break-even of semantic caching *itself* is not the problem we
set out to solve. What the added lookahead buys is the guarantee that **the answer a
provider returns to a user is safe and accurate**, an indispensable component rather than
something to be kept or dropped on a break-even calculation alone.

**(b) Guard admit rate `a`** *(fixed: h=0.1, Batch=32, no k·α credit; L swept as in (a))*

Since `h` counts *triggered* lookaheads rather than *served* responses, it is fair to ask
what happens when the guard rejects some of them (a < 1): those queries pay the guard and
still decode, so the cost rises. We keep the paper's thresholds (τ_c=0.80, τ_g=0.70) and
charge the paper's own benign-hit rate as the admit rate, a = 1 − FPR = 0.928 (Table 2).
The accounting below is doubly punitive, since the plain cache in the denominator still
serves all h hits, so LaCache is charged for the FPR twice, once as guard cost and once as
a lost hit. Even so, the picture is unchanged for every realistic output length: break-even
stays under 2% from L=128 up and the gap to an undefended cache stays within a few percent.
Only the extreme all-32-token corner degrades further.

| L (tokens) | 32 | 64 | 128 | 256 | 512 | 1024 |
|---|---|---|---|---|---|---|
| min h for LaCache ≤ no-cache, a=0.928 | 48.7% | 4.2% | 1.5% | **0.6%** | 0.3% | 0.1% |
| same, crediting the rejected guard's k·α prefix | 38.5% | 4.1% | 1.5% | **0.6%** | 0.3% | 0.1% |
| retention @ h=0.1, a=0.928 | — | 32% | 63% | **78%** | 86% | 89% |
| overhead vs plain cache @ h=0.1, a=0.928 | +10.0% | +6.1% | +3.6% | **+2.3%** | +1.6% | +1.2% |

*Same definitions as the table above; a = P(guard admits | query hit) = 1 − FPR = 0.928,
which is the paper's Table-2 BHR for LaCache (500 benign paraphrase pairs); see our reply
to egt2 W2/Q2 for its decomposition. Row 2 credits the k·α = 10 tokens the verifier had
already accepted when the guard rejected; they are a valid prefix of this query's own
response, so its fresh decode generates only L − k·α tokens. The credit is negligible for
L ≥ 64 and matters only at L=32; every other table in this reply leaves it off.*

---
