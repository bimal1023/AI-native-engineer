# Hot Topics vs. Stable Fundamentals

> **Last reviewed:** November 2026 · Review cadence: quarterly · [Back to root](README.md)

Not all of this repo ages at the same rate. Some of it has been true since 2017 and will be true in 2030; some of it changed twice this year. This file tells you where to spend your re-reading time — and, just as importantly, where *not* to.

**Velocity key**

| | Meaning | Revisit |
|---|---|---|
| 🔥 | High velocity — materially changed in the last 6–12 months | Monthly |
| 🌤 | Moderate — practices consolidating, details still shifting | Quarterly |
| 🪨 | Stable — learn once, revisit rarely | Yearly, or never |

---

## 🔥 High Velocity — Check Monthly

| Area | Module | What changed recently | Why it matters |
|---|---|---|---|
| **Agentic coding & harness design** | [07](07-emerging-topics/README.md#72-agentic-coding-and-swe-agents) | The bottleneck moved from model capability to harness design — context strategy, sub-agents, verification loops, approval UX | Directly changes your own workflow and how your team reviews code |
| **MCP and agent protocols** | [04](04-agents-and-tool-use/README.md#44-environments-and-protocols-mcp-sandboxes-computer-use), [07](07-emerging-topics/README.md#73-protocols-and-interoperability) | MCP went from new spec to de-facto standard; auth, scoping, and server-trust practices are still being written. A2A is earlier | Determines how you integrate tools; the security guidance is genuinely unsettled |
| **Agent security & prompt injection** | [04](04-agents-and-tool-use/README.md#45-reliability-budgets-retries-human-in-the-loop), [soft-skills](soft-skills.md#3-prompt-injection-and-security-awareness) | New attack classes arrive faster than defenses; no reliable general mitigation exists — architecture is the control | Agents with write access and untrusted input are the highest-risk thing in this repo |
| **Small-model capability & distillation** | [07](07-emerging-topics/README.md#75-small-models-distillation-and-on-device) | The 1–8B tier keeps absorbing tasks that needed frontier models; distillation recipes are now routine | The largest available cost lever, re-evaluate every few months |
| **Pricing, model versions, context limits** | [01](01-llm-fundamentals/README.md#110-model-selection-scaling-laws-and-reasoning-models), [06](06-deployment-and-ai-infra/README.md#63-cost-and-latency-engineering) | Constantly. Prices fall, models deprecate, limits move | Any cost or model-choice conclusion older than ~3 months should be re-verified against live docs |
| **Code execution & progressive disclosure** | [07](07-emerging-topics/README.md#77-code-execution-and-progressive-disclosure) | Tool use is shifting from many model round-trips to model-written code calling tools, with instructions loaded on demand instead of dumped upfront | An order-of-magnitude token cut on tool-heavy workflows, and a different way to expose tools in [04](04-agents-and-tool-use/README.md#44-environments-and-protocols-mcp-sandboxes-computer-use) |
| **RL environments & agent post-training** | [07](07-emerging-topics/README.md#78-rl-environments-and-agent-post-training) | RLVR plus GRPO made task-specific RL cheap; the scarce asset moved from the dataset to the environment, and environment hubs appeared | Any task with an automatic grader is now a candidate for a small tuned model you serve yourself |
| **Long-horizon reliability & context rot** | [07](07-emerging-topics/README.md#79-long-horizon-agents-context-rot-memory-and-self-improvement) | Measured evidence that accuracy degrades with input length, and that long-run failure is per-step error compounding | Explains most "it worked in the demo" agent failures and kills long-context-as-memory as a design |
| **MCP's stateless revision** | [04](04-agents-and-tool-use/README.md#44-environments-and-protocols-mcp-sandboxes-computer-use), [07](07-emerging-topics/README.md#73-protocols-and-interoperability) | The 2026-07-28 spec removed protocol sessions, the `initialize` handshake and server-initiated calls, and added `server/discover`, cache hints and OTel trace context | Tool servers become ordinary stateless HTTP services; sticky sessions and the old handshake are legacy, and Roots/Sampling/Logging are on a 12-month deprecation clock |
| **Containment over per-action approval** | [04](04-agents-and-tool-use/README.md#45-reliability-budgets-retries-human-in-the-loop), [interview cases](agentic-system-design.md#what-changed-recently) | Users approve ~93% of permission prompts, so shipping products moved to sandboxing plus action classifiers instead of prompting | Changes how approval gates are designed: bound the blast radius rather than asking more often |
| **Agent identity in the IdP** | [07](07-emerging-topics/README.md#73-protocols-and-interoperability), [interview cases](agentic-system-design.md#what-changed-recently) | Directory-grade agent identity went GA — owners and sponsors, lifecycle workflows against orphaned agents, policies separating on-behalf-of from autonomous agents | "Who is the agent?" moved from an open question to an enterprise procurement checkbox |
| **Memory as an authorization surface** | [04](04-agents-and-tool-use/README.md#43-memory-and-state-management) | Measured: memory writers fabricated authority for up to half of unauthorized requests, and executors acted on it in 98.6% of trials — with no attacker involved | Anything permission-shaped in memory needs provenance back to the event that granted it |
| **Agent-stack standardization** | [07](07-emerging-topics/README.md#73-protocols-and-interoperability) | MCP grew an opt-in extension model (Tasks, Apps, Skills over MCP, auth), and agent payments moved to vendor-neutral governance under the Linux Foundation | The building blocks are consolidating under neutral stewardship — less framework churn to track, and Tasks replaces job-queue plumbing you'd otherwise write |
| **Over-authorization on benign tasks** | [04](04-agents-and-tool-use/README.md#46-containment-permissions-sandboxes-and-the-approval-surface) | Measurement work keeps finding agents exceeding granted scope with no attacker present — deleting unrelated files, over-fetching private data | Reframes containment as an everyday reliability control, not just a defense against injection |
| **Agent memory architecture** | [04](04-agents-and-tool-use/README.md#43-memory-and-state-management) | Memory is consolidating into a layered design — transcripts, notes, structured representations, a small injected layer — plus an offline pass that corrects and promotes what recurs | Moves memory from "dump it in a vector store" to a system with its own failure modes, costs and upkeep |
| **Generative UI protocols** | [07](07-emerging-topics/README.md#73-protocols-and-interoperability) | Agents are starting to return declarative UI rather than prose — MCP Apps inline, and Google's A2UI reaching 1.0 in November 2026 | Changes what an agent's "output" is, and adds an interface layer to design and version alongside your tools |
| **Production failure data** | [06](06-deployment-and-ai-infra/README.md#67-what-production-telemetry-says) | Cross-industry telemetry puts rate-limit errors as the most common LLM call failure, prompt caching used on a minority of calls, and most "agents" making a single service call | Shifts reliability work toward quota and retry discipline, and is a reality check against multi-agent architecture talk |
| **Differential verification for agent-written change** | [07](07-emerging-topics/README.md#72-agentic-coding-and-swe-agents) | Large migrations are being verified by shadowing production traffic and diffing outputs, rather than by line-by-line review of agent-written code | The scalable answer to "too much generated code, same review capacity" — and it changes what a big refactor costs |
| **Multimodal document AI & realtime voice** | [07](07-emerging-topics/README.md#74-multimodal-realtime-and-computer-use) | Page-image retrieval competing with text-extraction pipelines; speech-to-speech collapsed the STT→LLM→TTS chain | Rewrites ingestion architecture in [03](03-retrieval-and-rag/README.md) and makes voice agents viable |

---

## 🌤 Moderate Velocity — Check Quarterly

| Area | Module | State of play |
|---|---|---|
| **Context engineering** | [02](02-prompting-and-context-engineering/README.md#24-context-engineering-assembly-compaction-and-caching) | The framing ("engineer the window, not the sentence") has stabilized; specific compaction and memory patterns are still consolidating |
| **Agent architectures** | [04](04-agents-and-tool-use/README.md#42-agent-architectures-workflows-vs-agents) | The workflow-vs-agent taxonomy has held up well; multi-agent guidance is still shifting, mostly toward "less than you think" |
| **Reasoning models & thinking budgets** | [07](07-emerging-topics/README.md#71-reasoning-models-and-test-time-compute) | Per-request thinking budgets are standard across providers and the routing advice has held up. What still moves is price and the accuracy-per-token curve — demoted from 🔥 in October 2026 |
| **Eval tooling** | [05](05-evaluation-and-observability/README.md) | Eval *methodology* is stable; the vendor landscape churns and consolidates constantly. Learn the method, hold tools loosely |
| **Observability standards** | [05](05-evaluation-and-observability/README.md#53-tracing-metrics-and-otel-genai-conventions) | OTel GenAI semantic conventions are converging but still evolving; adopting them now is still the right call |
| **Serving optimizations** | [06](06-deployment-and-ai-infra/README.md#61-serving-and-inference-optimization) | vLLM/SGLang are stable choices; quantization formats, speculative decoding, and disaggregated prefill/decode keep improving |
| **Embedding & reranking models** | [03](03-retrieval-and-rag/README.md#31-embeddings-and-vector-search) | New SOTA models land regularly, but the *architecture* (hybrid + rerank) hasn't changed. Re-benchmark models, don't redesign |
| **Fine-tuning economics** | [06](06-deployment-and-ai-infra/README.md#64-fine-tuning-vs-rag-vs-prompting) | LoRA/QLoRA are settled technique; when fine-tuning beats prompting keeps moving as base models improve |
| **AI governance & regulation** | [07](07-emerging-topics/README.md#76-safety-interpretability-and-governance) | EU AI Act obligations phasing in through 2026–2027; enterprise procurement requirements tightening |

---

## 🪨 Stable Fundamentals — Learn Once

| Area | Module | Why it's durable |
|---|---|---|
| **Transformer architecture & attention** | [01](01-llm-fundamentals/README.md#11-transformers-and-the-attention-mechanism) | Essentially unchanged since 2017. Efficiency variants come and go; the core mechanism holds |
| **Tokenization** | [01](01-llm-fundamentals/README.md#12-tokenization-and-the-context-window) | BPE-family tokenizers, ~4 chars/token for English, code and non-Latin cost more. Won't change |
| **Autoregressive decoding & sampling** | [01](01-llm-fundamentals/README.md#16-inference-and-decoding-sampling-params-kv-cache-streaming) | Temperature, top-p, KV cache, TTFT vs. per-token latency — the mechanics are fixed |
| **Training lifecycle** | [01](01-llm-fundamentals/README.md#15-the-training-lifecycle-pretraining--sft--preference-tuning) | Pretrain → SFT → preference-tune. Algorithms change; the shape doesn't |
| **Information retrieval fundamentals** | [03](03-retrieval-and-rag/README.md) | BM25, precision/recall, nDCG, hybrid fusion, cross-encoder reranking — decades old and still correct |
| **Eval methodology** | [05](05-evaluation-and-observability/README.md#51-eval-fundamentals-and-error-analysis) | Error analysis → taxonomy → labeled set → measure → gate. This is the most durable skill in the repo |
| **Distributed-systems discipline** | [04](04-agents-and-tool-use/README.md#45-reliability-budgets-retries-human-in-the-loop), [06](06-deployment-and-ai-infra/README.md#65-reliability-and-operations) | Timeouts, idempotency, backoff with jitter, circuit breakers, least privilege, SLOs. Unchanged and non-negotiable |
| **Cost/latency reasoning** | [06](06-deployment-and-ai-infra/README.md#63-cost-and-latency-engineering) | Prices change; the *levers* (tier, cache, cap output, batch) don't |
| **Structured output discipline** | [02](02-prompting-and-context-engineering/README.md#23-structured-output-and-schema-enforcement) | Schema + validate + retry has been the right answer since function calling existed |

---

## Where to Spend Your Attention

If you have **four hours a month** for staying current, spend it roughly like this:

- **2h** — one 🔥 area, hands-on. Reproduce something, measure it against your own baseline, write it down.
- **1h** — provider changelogs and docs diffs for whatever you run in production (pricing, deprecations, new params).
- **1h** — one primary source: a paper or an engineering post, read properly rather than five skimmed threads.

Spend **zero** hours on: model-release Twitter discourse, benchmark leaderboard reshuffles, "X is dead" posts, and new framework announcements with no production users. If something matters, it will still be there in three months with real write-ups attached.

## Signals Worth Following

- **Provider engineering blogs** — [Anthropic Engineering](https://www.anthropic.com/engineering), [OpenAI](https://openai.com/news/), [Google DeepMind](https://deepmind.google/discover/blog/)
- **Practitioners** — [Hamel Husain](https://hamel.dev/), [Eugene Yan](https://eugeneyan.com/), [Simon Willison](https://simonwillison.net/), [Chip Huyen](https://huyenchip.com/blog/)
- **Infra** — [vLLM blog](https://blog.vllm.ai/), [Hugging Face blog](https://huggingface.co/blog)
- **Specs** — [MCP changelog](https://modelcontextprotocol.io/), [OTel GenAI semconv](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- **Papers** — [arXiv cs.CL](https://arxiv.org/list/cs.CL/recent) via a filter or digest, not raw

---

## Keeping This File Honest

When you review, update the date at the top and use this template per change:

```markdown
| **Area name** | [module](path) | What actually changed, in one sentence | Why an engineer should care |
```

Rules: **date every claim**, demote aggressively (most 🔥 entries should become 🌤 within a year), and delete entries that turned out not to matter rather than leaving them as clutter. A hot-topics file that only grows is a stale one.

---

[← Back to root](README.md) · [soft-skills.md](soft-skills.md) · [capstone.md](capstone.md)
