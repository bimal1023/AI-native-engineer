# Interview Question Bank: Fundamentals and Judgment

> Thirty questions you should be able to answer out loud in ninety seconds. The system design round is [agentic-system-design.md](agentic-system-design.md); this is everything else. [Back to root](README.md)

Most AI engineering interviews open with rapid-fire conceptual questions before any design work, and they are graded differently than they look. Nobody is checking whether you memorised a definition — they're listening for whether you've *hit the thing in production*: a number, a tradeoff, a failure you've seen. "Reranking improves relevance" is a textbook answer. "Reranking took our recall@5 from 0.61 to 0.88 for about two hours of work, and it costs 200 ms" is an engineer's answer.

**How to use this.** Cover the answer, say yours out loud, then compare. Answer in your own words with your own numbers wherever you have them. The *Trap* line under each is the answer that sounds right and marks you as someone who has only read about this.

**Contents:** [Fundamentals](#fundamentals) · [Prompting and context](#prompting-and-context) · [Retrieval](#retrieval) · [Agents](#agents) · [Evaluation](#evaluation) · [Cost and operations](#cost-and-operations) · [Judgment](#judgment) · [Questions to ask them](#questions-to-ask-them)

---

## Fundamentals

**1. Why do models hallucinate?**
*Checking: do you understand the mechanism, or just the word?*
Because they're trained to produce plausible continuations, not true ones, and they have no internal mechanism for knowing what they don't know. Preference tuning can make it worse by rewarding confident, helpful-sounding answers over hedged ones. That's why the fix is architectural — retrieval, citations that resolve, and an explicit abstention path — rather than an instruction not to make things up. [§1.7](01-llm-fundamentals/README.md#17-why-models-hallucinate)
*Trap: "bad training data." That explains wrong facts, not invented ones.*

**2. What's the difference between the context window and max output tokens?**
*Checking: have you debugged truncated output?*
The context window is input plus output combined; max output tokens is the separate, much smaller cap on generation. Truncated JSON is almost always the second one, and people spend hours chasing the first. [glossary](glossary.md#commonly-confused)
*Trap: treating them as the same budget.*

**3. What's in the KV cache and why should you care?**
*Checking: do you know where serving memory actually goes?*
Attention keys and values for every token already processed, so generating each new token doesn't re-read the whole sequence. It grows with context length *and* concurrency, which makes it — not model weights — the binding memory constraint in most serving setups. [§1.6](01-llm-fundamentals/README.md#16-inference-and-decoding-sampling-params-kv-cache-streaming)
*Trap: talking only about model size when asked about GPU memory.*

**4. Why is time-to-first-token a different problem from total latency?**
*Checking: can you reason about the two regimes?*
Prefill is compute-bound and sets TTFT; decode is memory-bandwidth-bound and sets per-token speed. They're optimized differently, and with streaming, TTFT is what the user actually feels — a 400 ms TTFT beats a 3 s complete answer even when the second finishes sooner. [§6.1](06-deployment-and-ai-infra/README.md#61-serving-and-inference-optimization)
*Trap: quoting one average latency number for a streaming product.*

**5. Same prompt, temperature 0 — why did the answer change?**
*Checking: do you know determinism isn't guaranteed?*
Temperature 0 is greedy, not deterministic. Batching and kernel non-determinism, floating-point ordering, a silently updated provider model, or a cache hit can all change the output. This is the first thing to establish when debugging, because a non-reproducible failure has entirely different causes. [debugging](debugging-ai-systems.md#rule-zero-reproduce-from-a-trace)
*Trap: "temperature 0 is deterministic."*

**6. What are LLMs structurally bad at?**
*Checking: do you know where not to use one?*
Exact arithmetic and counting, perfect recall over long inputs, anything after the cutoff, and knowing their own uncertainty. Each has a non-model answer: a calculator or query, retrieval, a tool, and a calibration layer. [§1.8](01-llm-fundamentals/README.md#18-what-llms-are-structurally-bad-at)
*Trap: naming only "math" and stopping there.*

---

## Prompting and Context

**7. What is context engineering and why did the field rename itself?**
*Checking: do you work at the right altitude?*
Because the wins moved. Phrasing still matters, but deciding what goes into the window at runtime — what to retrieve, in what order, what to compact away, what to leave out — matters more. The window is a budget to spend, not a box to fill. [§2.4](02-prompting-and-context-engineering/README.md#24-context-engineering-assembly-compaction-and-caching)
*Trap: describing it as "better prompting."*

**8. Why would a timestamp at the top of a prompt cost you money?**
*Checking: do you understand prompt caching?*
It breaks the cacheable prefix. Providers discount repeated input heavily — up to around 90% — but only when the prefix is byte-identical, so one volatile token at position zero turns the whole cache into a miss. Stable content first, volatile content last. [§6.3](06-deployment-and-ai-infra/README.md#63-cost-and-latency-engineering)
*Trap: treating caching as an optimization to add later rather than a layout decision.*

**9. How do you guarantee valid JSON?**
*Checking: do you design for failure?*
You don't guarantee it — you validate it. Schema or tool-calling to constrain generation, validation on receipt, and a retry that feeds the validation error back. Constrained decoding where the provider supports it. The important part is that there's a defined path for the invalid case. [§2.3](02-prompting-and-context-engineering/README.md#23-structured-output-and-schema-enforcement)
*Trap: "I ask it nicely in the prompt and it works."*

**10. Does a two-million-token window kill RAG?**
*Checking: have you measured long context, or just read the spec?*
No. Filling the window is slow and expensive, and accuracy degrades as input grows well before the stated limit. Eight thousand tokens of well-chosen context beats two hundred thousand of everything, on cost, latency *and* quality. [§7.9](07-emerging-topics/README.md#79-long-horizon-agents-context-rot-memory-and-self-improvement)
*Trap: accepting the premise and saying retrieval is going away.*

**11. If a web page tells the model to ignore its instructions, why does that usually fail now?**
*Checking: do you know the instruction hierarchy — and its limits?*
Models are trained with a privilege ordering: system above developer above user above tool output and retrieved text. It's why placement changes behaviour. But it's a trained prior, not access control — it raises the cost of an attack without preventing one, so the architectural controls still carry the weight. [§2.6](02-prompting-and-context-engineering/README.md#26-instruction-hierarchy-and-trust-levels)
*Trap: claiming injection is solved.*

---

## Retrieval

**12. Walk me through retrieval over 500,000 internal documents.**
*Checking: do you reach for IR, or for a vector database?*
Parse and inspect the extracted text first, because that's where most quality is lost. Structure-aware chunks with metadata, hybrid BM25 plus dense fused with RRF, retrieve 50–100 candidates and cross-encode down to 5–10, permission filters applied in the query. Then a labeled query→chunk set, because none of those choices can be defended without one. [module 03](03-retrieval-and-rag/README.md)
*Trap: starting with "I'd pick a vector database."*

**13. Why hybrid search rather than embeddings alone?**
*Checking: do you know where dense retrieval fails?*
Dense retrieval is weakest exactly where enterprise queries live: error codes, SKUs, identifiers, rare proper nouns, acronyms. BM25 nails those and misses paraphrase. RRF fuses them in about three lines with no tuning and reliably beats either alone. [§3.3](03-retrieval-and-rag/README.md#33-hybrid-search-and-reranking)
*Trap: "semantic search understands meaning, so it's strictly better."*

**14. The answer was wrong. Retrieval or generation?**
*Checking: the single most valuable debugging instinct in RAG.*
Open the assembled context and look for the needed chunk. Absent means retrieval — chunking, hybrid, reranking. Present and ignored means generation — position, conflicting sources, or the model preferring its parametric memory. Different symptoms, no shared fix. [§3.5](03-retrieval-and-rag/README.md#35-rag-evaluation-and-failure-modes)
*Trap: going straight to prompt edits.*

**15. Can you filter permissions after retrieval?**
*Checking: a correctness question disguised as an efficiency one.*
No. Filtering after retrieval means restricted documents entered the context, so the model has already seen them, and a summary can leak content without quoting it. Filter in the query, per tenant, enforced outside the model. [§3.4](03-retrieval-and-rag/README.md#34-query-understanding-rewriting-routing-filtering)
*Trap: "we instruct the model not to use documents the user can't see."*

**16. When is retrieval the wrong tool?**
*Checking: do you know the boundary?*
When the question is relational or aggregate — counting, joining, "every customer affected by all three incidents" — the answer isn't in any passage, so write a query instead. Graph retrieval covers the middle ground at a real indexing cost. And if the corpus genuinely fits in context, don't build a pipeline. [§3.7](03-retrieval-and-rag/README.md#37-graph-and-structured-retrieval-when-similarity-isnt-the-question)
*Trap: embedding data that already lives in a database.*

---

## Agents

**17. When should this be an agent?**
*Checking: restraint.*
When the steps can't be known in advance. If you can write them down, write them down — a workflow is cheaper, faster, testable and usually more accurate. Most things called agents should be workflows, and the honest version of this answer is often "it shouldn't be an agent at all." [§4.2](04-agents-and-tool-use/README.md#42-agent-architectures-workflows-vs-agents)
*Trap: treating "agent" as the more sophisticated answer.*

**18. How do you stop an agent running away?**
*Checking: distributed-systems instincts.*
Hard budgets on steps, wall-clock and dollars, each ending in a structured termination reason you can aggregate. Idempotency keys on every mutating tool so retries don't double-send. Approval on irreversible actions, least-privilege credentials per tool, and durable state so a crash resumes rather than restarts. [§4.5](04-agents-and-tool-use/README.md#45-reliability-budgets-retries-human-in-the-loop)
*Trap: naming a step limit and stopping.*

**19. What's the lethal trifecta?**
*Checking: can you reason about agent security architecturally?*
Access to private data, exposure to untrusted content, and an outbound channel. Any system with all three can be made to exfiltrate by an injection hidden in a document. You don't fix it with a prompt — you break one leg, and you should be able to say which leg your design breaks. [soft-skills §3](soft-skills.md#3-prompt-injection-and-security-awareness)
*Trap: "we sanitize inputs."*

**20. Should every agent action need user approval?**
*Checking: do you know what approval fatigue does?*
No. Measured approval rates sit around 93%, so a prompt per action is ritual, not control — you've moved liability to someone clicking yes by reflex. Tier by reversibility, contain the blast radius so most actions need no prompt, and save the interruptions for the irreversible ones. [§4.6](04-agents-and-tool-use/README.md#46-containment-permissions-sandboxes-and-the-approval-surface)
*Trap: "human in the loop" as a complete safety answer.*

**21. How do you evaluate an agent?**
*Checking: do you know final-answer scoring isn't enough?*
On the trajectory. Was the right tool called with valid arguments in a sensible order; how many steps; did it recover after a tool error; what's the distribution of termination reasons; cost per task. An agent that reached the right answer in eighteen flailing steps is broken and a final-answer metric calls it a success. [§5.5](05-evaluation-and-observability/README.md#55-agent-and-rag-specific-evaluation)
*Trap: reporting task success rate alone.*

---

## Evaluation

**22. How would you know if it's working?**
*Checking: the question most candidates have no answer to.*
Error analysis first — read 50–100 real outputs and cluster what's wrong into a taxonomy, which tells you what to measure. Then deterministic checks wherever they apply, a calibrated judge only for genuinely subjective dimensions, a frozen golden set gating CI, and production signals routed back into the set. [§5.1](05-evaluation-and-observability/README.md#51-eval-fundamentals-and-error-analysis)
*Trap: naming a metric before describing how you'd learn what to measure.*

**23. How do you validate an LLM judge?**
*Checking: do you know an uncalibrated judge is noise?*
Hand-label a sample and measure agreement, chance-corrected rather than raw, because raw agreement flatters you when classes are imbalanced. Aim for agreement approaching human-to-human. Use a different model family, binary criteria over 1–10 scales, randomized order, and watch for length and self-preference bias. [§5.6](05-evaluation-and-observability/README.md#56-eval-rigor-design-graders-and-reporting)
*Trap: "we use GPT as a judge" with no calibration step.*

**24. Your eval scores went up and users noticed nothing. What happened?**
*Checking: construct validity.*
You measured something adjacent to what users care about. Usual causes: an eval set you wrote rather than sampled from production, a proxy metric that's easy to score and easy to game, a judge that drifted, or improvement concentrated in a slice that's rare in real traffic. Slice the results before believing the headline. [§5.4](05-evaluation-and-observability/README.md#54-production-feedback-loops-and-ci-regression-gates)
*Trap: assuming the eval is right and the users are wrong.*

**25. What do you log on every request?**
*Checking: could you debug this at 2am?*
Model and prompt versions, the assembled context including retrieved chunk IDs in order, every tool call with arguments and result, token counts split by input/output/cached/reasoning, cost, TTFT and total latency, and the termination reason. Versions are the part people skip and the part you need most. [§5.3](05-evaluation-and-observability/README.md#53-tracing-metrics-and-otel-genai-conventions)
*Trap: logging the prompt and the answer only.*

---

## Cost and Operations

**26. What will this feature cost?**
*Checking: the arithmetic reflex — they want you to do it out loud.*
Tokens in, tokens out, price per million, requests per day. "Three thousand in, six hundred out, about a cent a call, fifty thousand calls a day — call it $600 a day." Then name the lever you'd pull first. Doing this estimate unprompted is one of the strongest signals available in the whole interview. [soft-skills §2](soft-skills.md#2-cost-and-latency-tradeoffs)
*Trap: "it depends on usage."*

**27. Your bill tripled with flat traffic. Where do you look?**
*Checking: do you know what actually drives spend?*
Cached-read token share first — a prompt layout change that broke the prefix is the usual culprit. Then output length and any agent loop whose step count grew, since agent cost rises faster than step count. Then a model change. [§6.7](06-deployment-and-ai-infra/README.md#67-what-production-telemetry-says)
*Trap: jumping to "switch to a cheaper model" before finding the cause.*

**28. What's the most common failure in production LLM systems?**
*Checking: have you operated one?*
Rate limiting. Across industry telemetry, 429s are the largest single error class, and the causes are self-inflicted as often as not — retry storms without jitter, and agent loops fanning out tool calls. Backoff with jitter, circuit breakers, queues and hard budgets, with fallback capacity behind a gateway. [§6.7](06-deployment-and-ai-infra/README.md#67-what-production-telemetry-says)
*Trap: "hallucination," which is a quality problem, not the thing that pages you.*

**29. When is self-hosting cheaper than an API?**
*Checking: can you do build-vs-buy honestly?*
Above a sustained volume you can state, once you've counted GPU idle time, ops burden and the engineer-hours to reach the same reliability. Below it the API wins, and the break-even is a number you should compute rather than a philosophy. [§6.4](06-deployment-and-ai-infra/README.md#64-fine-tuning-vs-rag-vs-prompting)
*Trap: comparing list price per token against GPU hourly cost at 100% utilization.*

---

## Judgment

**30. Your provider is deprecating your model in thirty days.**
*Checking: do you have a migration story?*
Run the eval suite against the candidate models and compare on your data, not benchmarks. Expect prompts not to port perfectly — format adherence and instruction-hierarchy behaviour shift between versions. Route through a gateway so the switch is config, pin the new version explicitly, and ship behind the CI gate. If you don't have an eval set, this question is why you need one. [§6.5](06-deployment-and-ai-infra/README.md#65-reliability-and-operations)
*Trap: "we'd swap the model string and test it manually."*

**31. A PM wants 99% accuracy. What do you say?**
*Checking: can you negotiate with numbers instead of saying no?*
Ask what the failure costs and who catches it, then quote the real tradeoff: "we're at 94%; getting to 97% means a bigger model, doubling cost per request and adding two seconds at p95 — and 99% isn't reachable with this approach." Then offer the alternative that usually wins: abstention plus human review on the uncertain slice. [soft-skills §4](soft-skills.md#4-communicating-ai-system-limitations)
*Trap: agreeing, or refusing, without putting numbers on either.*

---

## Questions to Ask Them

The reverse interview is also graded, and these double as due diligence on whether the team is somewhere you'd learn anything.

- **Do you have an eval set, and who owns it?** The single most informative question you can ask. "Not yet" tells you what your first six months look like.
- **What does a request cost you today?** If nobody knows, cost discipline isn't established and you can be the person who brings it.
- **What happens when the model is wrong — who notices, and how?** Tests for feedback loops and whether users are the error detector.
- **Which parts are agents, and what can they do without a human?** Tells you the risk appetite and whether anyone has thought about blast radius.
- **How do you handle model upgrades and deprecations?** Reveals whether versions are pinned and whether a gate exists.
- **How much of the code here is AI-written, and how is it reviewed?** Increasingly the real question about engineering culture.

---

## Practice Protocol

1. **Out loud, timed.** Ninety seconds per question. Reading an answer and agreeing with it is not practice.
2. **Insert your own numbers.** Every answer above is stronger with a figure from a system you've actually built — recall before and after, your p95, your cost per request.
3. **Log the ones you fumbled** in `notes/interviews.md`. Re-answer those a week later without looking.
4. **Then do the design round** — [agentic-system-design.md](agentic-system-design.md) — and the triage drill in [debugging-ai-systems.md](debugging-ai-systems.md), which is where "tell me about a time it broke" answers come from.

---

[← Back to root](README.md) · [roadmap.md](roadmap.md) · [agentic-system-design.md](agentic-system-design.md) · [debugging-ai-systems.md](debugging-ai-systems.md)
