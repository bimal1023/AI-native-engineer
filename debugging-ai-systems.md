# Debugging AI Systems: A Triage Playbook

> The answer is wrong. Before you touch the prompt, find out which stage actually failed. [Back to root](README.md)

Editing the prompt is the cheapest thing to try and the hardest thing to attribute, which is why it's most teams' first move and most teams' slowest path to a fix. One symptom — "the output is wrong" — has a dozen causes spread across retrieval, context assembly, the model, the tools, and the infrastructure underneath. This page is the triage layer over the rest of the repo: find the symptom, confirm the cause, then go to the module that fixes it.

---

## Rule Zero: Reproduce From a Trace

If you can't replay the exact inputs — prompt version, model version and parameters, retrieved chunks in order, tool calls and their results — you are not debugging, you are redecorating. A screenshot of a bad answer is a bug report, not evidence. Everything below assumes you can pull one trace and read it end to end ([§5.3](05-evaluation-and-observability/README.md#53-tracing-metrics-and-otel-genai-conventions)).

Two habits that save hours:

- **Change one thing at a time.** Prompt *and* model *and* retrieval in one commit means you learn nothing from the result.
- **Check whether it's reproducible before theorising.** Non-reproducible failures are a different class of problem with different causes, and most prompt theories die here.

---

## The Triage Flow

```mermaid
flowchart TD
  S["Wrong output"] --> R{"Reproducible with<br/>the same inputs?"}
  R -- "no" --> ND["Non-determinism:<br/>temperature · model version drift ·<br/>cache hit · concurrent state"]
  R -- "yes" --> C{"Was the needed information<br/>in the context at all?"}
  C -- "no" --> RET["Retrieval or assembly failure<br/>→ module 03 · §2.4"]
  C -- "yes" --> U{"Did the model use it?"}
  U -- "no" --> GEN["Generation failure:<br/>position · conflicting chunks ·<br/>parametric override → §2.4 · §3.5"]
  U -- "yes" --> A{"Did an action go wrong<br/>rather than an answer?"}
  A -- "yes" --> TOOL["Tool or agent failure<br/>→ §4.1 · §4.5 · §4.6"]
  A -- "no" --> INF{"Is it slow, costly,<br/>or truncated?"}
  INF -- "yes" --> OPS["Infrastructure<br/>→ §6.2 · §6.3 · §6.7"]
  INF -- "no" --> EVAL["Quality regression<br/>→ §5.1 · §5.4"]
```

---

## Symptom Table

| Symptom | First thing to check | Usual cause | Where the fix lives |
|---|---|---|---|
| Confident facts that aren't in any source | Was the right chunk retrieved at all? | Retrieval miss, or the model answering from parametric memory | [§3.5](03-retrieval-and-rag/README.md#35-rag-evaluation-and-failure-modes) |
| Right chunk retrieved, still ignored | Its position in the assembled context, and whether another chunk contradicts it | Mid-context recall loss, or conflicting sources with no precedence rule | [§2.4](02-prompting-and-context-engineering/README.md#24-context-engineering-assembly-compaction-and-caching) |
| JSON cut off mid-object | `max_tokens`, not the context window | Output cap, almost every time | [§2.3](02-prompting-and-context-engineering/README.md#23-structured-output-and-schema-enforcement) |
| Schema violations a few percent of the time | Whether anything validates and retries on receipt | No validation path; temperature; format drift after a model change | [§2.3](02-prompting-and-context-engineering/README.md#23-structured-output-and-schema-enforcement) |
| Quality dropped overnight, nothing deployed | Model version in the traces, before and after | Provider auto-upgrade on an unpinned model | [§6.5](06-deployment-and-ai-infra/README.md#65-reliability-and-operations) |
| Cost jumped with flat traffic | Cached-read token share in the traces | Prompt layout change broke the cacheable prefix, or an agent loop grew | [§6.3](06-deployment-and-ai-infra/README.md#63-cost-and-latency-engineering) · [§6.7](06-deployment-and-ai-infra/README.md#67-what-production-telemetry-says) |
| p95 latency spiked, p50 fine | Error and retry rates, especially 429s | Rate limiting plus retries queueing behind each other | [§6.7](06-deployment-and-ai-infra/README.md#67-what-production-telemetry-says) · [§6.2](06-deployment-and-ai-infra/README.md#62-api-layer-architecture-gateways-streaming-fallbacks) |
| Streaming fine locally, slow in staging | Proxy and load-balancer buffering | Something between you and the client is buffering the stream | [§6.2](06-deployment-and-ai-infra/README.md#62-api-layer-architecture-gateways-streaming-fallbacks) |
| Agent loops, or stalls near the step limit | What the search or tool actually returned | Near-miss results that look promising, or errors swallowed into empty responses | [§4.1](04-agents-and-tool-use/README.md#41-tool-calling-and-the-agent-loop) · [§3.6](03-retrieval-and-rag/README.md#36-retrieval-for-agents-search-as-a-tool) |
| Agent did something nobody asked for | The scope of the tools it holds | Over-authorization — no attacker needed | [§4.6](04-agents-and-tool-use/README.md#46-containment-permissions-sandboxes-and-the-approval-surface) |
| A remembered permission is being reused | Whether the stored permission traces to a real event | Memory functioning as authorization policy | [§4.3](04-agents-and-tool-use/README.md#43-memory-and-state-management) |
| One customer sees another's answer | The cache key | A response cache keyed on prompt text alone | [§6.6](06-deployment-and-ai-infra/README.md#66-multi-tenancy-isolation-quotas-and-cost-attribution) |
| Passes evals, fails with real users | Where your eval inputs came from | Eval set written by you rather than drawn from production | [§5.1](05-evaluation-and-observability/README.md#51-eval-fundamentals-and-error-analysis) · [§5.4](05-evaluation-and-observability/README.md#54-production-feedback-loops-and-ci-regression-gates) |
| Judge scores improved, users didn't notice | Judge-to-human agreement on a fresh sample | An uncalibrated or drifting grader | [§5.2](05-evaluation-and-observability/README.md#52-llm-as-judge-and-judge-calibration) · [§5.6](05-evaluation-and-observability/README.md#56-eval-rigor-design-graders-and-reporting) |

---

## The Four Questions That Resolve Most Incidents

Ask them in this order. Each one eliminates a whole class of cause.

1. **Is it reproducible?** Replay the trace with identical inputs. If the failure vanishes, stop looking at the prompt — look at temperature, an unpinned model version, a cache hit, or shared state.
2. **Was the information there?** Open the assembled context. Not the retrieval scores — the actual text the model received. This single check splits retrieval failures from generation failures, and they have nothing in common but the symptom.
3. **What changed?** Prompt version, model version, tool schema, retrieval config, index contents, provider defaults. In that order of likelihood, and note that two of those change without a deploy.
4. **Does it fail the same way for everyone?** Per-tenant, per-locale, or per-document-type failures point at data and permissions; uniform failures point at the pipeline.

---

## What to Instrument So This Is Possible

If the table above is hard to use on your system, that's an observability gap rather than a debugging one. The minimum for a trace to be diagnostic ([§5.3](05-evaluation-and-observability/README.md#53-tracing-metrics-and-otel-genai-conventions)):

- **Versions on everything** — prompt ID and version, model ID and version, tool schema version, index or corpus version.
- **The assembled context**, not just the query and the answer. Retrieved chunk IDs in final order, with scores.
- **Every tool call** — name, arguments, result size, latency, and whether it errored.
- **Token counts split** by input, output, cached-read, and reasoning, plus cost.
- **Latency split** into TTFT and total, and the termination reason for any agent run.
- **A stable request ID** that survives retries, so one logical request isn't three disconnected traces.

---

## When It Isn't a Bug

Some failures are the system working as designed and the design being wrong. Worth recognising before you start patching:

- **The corpus doesn't contain the answer.** No retrieval change fixes this. Abstention is the correct behaviour and belongs in your eval set.
- **The task needs a database, not a model.** Counting, aggregating, and joining are query problems ([§3.7](03-retrieval-and-rag/README.md#37-graph-and-structured-retrieval-when-similarity-isnt-the-question)).
- **The model is being asked for a guarantee it cannot give.** Exact arithmetic, perfect recall over long inputs, or knowledge of anything after its cutoff ([§1.8](01-llm-fundamentals/README.md#18-what-llms-are-structurally-bad-at)).
- **An agent was the wrong architecture.** If the steps were knowable in advance, the non-determinism you're debugging is one you chose ([§4.2](04-agents-and-tool-use/README.md#42-agent-architectures-workflows-vs-agents)).

---

[← Back to root](README.md) · [hot-topics.md](hot-topics.md) · [soft-skills.md](soft-skills.md) · [agentic-system-design.md](agentic-system-design.md)
