# Open-weight AI evaluation and provider strategy

**Decision status:** Adopt as an evaluation direction. Do not change the production provider or activate inference until the benchmark and the no-card/account checks are complete.

**Reviewed:** 2026-12-02. Platform/model availability can change; verify again before implementation or launch.

## Recommendation

Keep Cloudflare Workers as the app, public API, scheduled source retrieval, deterministic validation, and D1-backed catalogue. Keep AI as an optional post-retrieval service behind the existing `ExtractionModelAdapter` interface. Add CPU open-weight models to the evaluation matrix; do not move the application or production crawler to Python and do not make model inference necessary for catalogue updates.

This gives the project two distinct paths:

1. **Production collection:** Worker fetches approved public sources, parses HTML/RSS/PDF content, detects changes, records source evidence, performs deterministic checks, and queues a candidate for review. This remains available when AI is paused or unavailable.
2. **Optional enrichment:** An adapter receives only bounded source text and returns evidence-bearing structured suggestions. The existing validator checks schema and exact supporting quotes. A model cannot publish, change verified official values, set the source URL, or bypass source approval.

Cloudflare remains useful for the always-on public interface and managed app services, but it is not the best place to host these particular CPU-only open-weight models. The current Workers AI catalogue includes larger hosted Qwen models, not Qwen3 0.6B/1.7B, SmolLM2 1.7B, or Granite 4.0 Micro. Workers AI can remain an optional hosted adapter if account access is confirmed and its free daily allocation is enough. It should not be required for the system to operate.

## Model shortlist and expected task fit

The expected output is an 11-field JSON object with each claim labeled supported, unknown, or conflicting and backed by an exact source quote. The observatory does not need a conversational agent. It needs reliable short extraction, useful unknowns, and traceable evidence. A grammar/schema-constrained decoder can help produce syntactically valid JSON, but it cannot make an unsupported claim true or ensure that a quote logically supports its normalized value.

| Candidate | Priority | Expected use in this pipeline | Main risk to measure |
| --- | --- | --- | --- |
| Qwen3 0.6B | **Floor/baseline only** | Try simple announcement/not-announcement classification and broad field tags. Its small size makes it useful for establishing the minimum resource cost. | Likely to struggle most with long or conflicting text, conditional eligibility, and distinguishing a fee waiver from a grant. Do not expect it to be the full extraction model unless the benchmark surprisingly supports that. |
| Qwen3 1.7B | **Primary small-model candidate** | Main compromise to test for classification, short summaries, dates/formats/eligibility fields and evidence quotes. Qwen documents separate thinking and non-thinking modes; use non-thinking for the normal extraction pass to avoid unnecessary reasoning output and latency. | Compare whether it actually copies exact evidence and emits the required field states. Its general instruction/reasoning features do not establish accuracy on GEM announcements. |
| SmolLM2 1.7B Instruct | **Direct challenger** | Same-size comparison for instruction adherence, concise summaries and structured extraction. Its model card reports instruction-following and summarization capability. | The model card cautions that factual accuracy and logical consistency are not guaranteed. Generic benchmark results do not predict evidence-bound funding or deadline accuracy. |
| Granite 4.0 Micro (3B dense) | **Quality challenger if keeping the originally proposed version** | Test whether the additional capacity improves handling of longer evidence, conflicts, and nuanced funding/eligibility statements. The traditional dense variant is explicitly an option for runtimes such as llama.cpp. | Higher model download and CPU time; 3B size alone does not prove better extraction or valid output. |
| Granite 4.2 3B | **Preferred current Granite challenger to evaluate instead of, not in addition to, 4.0 Micro** | IBM now documents a Granite 4.2 3B model and publishes a GGUF variant for llama.cpp. It is a more current candidate than the proposed 4.0 Micro; compare it if its actual runner performance fits the batch budget. | Newer reasoning features may increase latency if thinking is enabled. Confirm the non-thinking/low-effort mode, model revision, quantized artifact, context and outputs in the actual Actions job. |

**Recommended first Actions benchmark:** evaluate Qwen3 0.6B as the floor; Qwen3 1.7B and SmolLM2 1.7B as the principal comparison; and one Granite 3B candidate (prefer Granite 4.2 3B if the pinned GGUF runs cleanly, otherwise use 4.0 Micro). Do not spend the first benchmark budget running both Granite generations. Run candidates sequentially, not concurrently. Benchmark only changed/new documents in any later scheduled job, not every source on every run.

Model cards are evidence of intended use, basic capabilities, and published benchmark results—not proof for this domain. The SmolLM2 card's generic instruction-following and reasoning scores, IBM's Granite descriptions, and Qwen's multilingual/thinking features cannot rank these models on opportunity extraction. Only the held-out GEM announcement benchmark can do that. [Qwen3 model card](https://huggingface.co/Qwen/Qwen3-1.7B), [SmolLM2 Instruct model card](https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct), [IBM Granite 4.0 models](https://www.ibm.com/granite/docs/models/granite4-0), [IBM Granite 4.2 3B](https://www.ibm.com/granite/docs/models/granite4-2), [Granite 4.2 GGUF](https://huggingface.co/ibm-granite/granite-4.2-3b-GGUF).

## CPU model experiment on GitHub Actions

Open-weight models do not run inside the current Cloudflare Worker adapter. They share the extraction contract but need a separate execution path on an Actions runner. Start with a manually dispatched benchmark; if one model meets the field-specific gates, a scheduled batch can process only bounded new/changed candidates and submit suggestions to a narrowly scoped Worker API. That API must revalidate the source, schema, evidence and budget before storing a suggestion. Never give a workflow direct D1 access or a production-wide secret. This handoff is additional work.

Use the same prompt, extraction schema, source excerpts, decoding settings, and validator across the following candidates:

| Candidate | Role in the comparison | Notes |
| --- | --- | --- |
| Qwen3 0.6B | smallest baseline | Test simple classification and broad tags; do not assume full evidence extraction will be reliable. |
| Qwen3 1.7B | primary small-model candidate | Compare useful field extraction against its CPU time and output quality. |
| SmolLM2 1.7B Instruct | independent same-size challenger | Measure whether it improves instruction compliance, quote fidelity, and evidence states on these sources. |
| Granite 4.2 3B GGUF, or Granite 4.0 Micro 3B GGUF | one larger challenger | Compare one 3B candidate to find whether extra capacity is valuable; avoid spending the initial matrix on both versions. |

Begin with **llama.cpp + pinned GGUF Q4_K_M** artifacts for reproducible CPU measurements. Q4_K_M is a practical starting point, not a quality guarantee: quantization can reduce accuracy. Record exact model revision, artifact checksum, quantization, runtime version, prompt/schema version, CPU/RAM, context size, and output-token cap. Ollama is convenient for an initial manual smoke run, but use a pinned model manifest/digest for any scored comparison so that tags cannot silently change the evaluated artifact.

Use public GitHub Actions runners for the benchmark and, if a model passes, optional scheduled inference for new/changed candidates. Standard public-repository Linux runners currently provide 4 CPUs and 16 GB RAM at no charge. Runners are ephemeral, so pin model revisions/runtime versions and treat caches as an optimization, not a guarantee. Download one model at a time, keep context/output caps bounded, and retain only aggregate measurements, document hashes and compact review outcomes. Do not store full source excerpts, full model output, user preferences, or secrets in Actions logs/artifacts.

## Benchmark protocol

The proposed 50–100 actual announcements are a reasonable target after the source list has been approved and retrieval/licensing constraints are checked. Build a manually labeled gold set from public announcements, split by source and opportunity type, and include old/closed calls, conflicts, incomplete funding language, fee waivers, eligibility rules, paper/poster formats, and prompt-injection text. Avoid evaluating and tuning on the same examples: reserve a held-out set for the final comparison.

Score each model against deterministic baselines and each other on:

- Field-level precision/recall for opportunity type, discipline tags, dates/deadlines, formats, eligibility, fees, and funding.
- Critical false-positive rates for funding, fee waivers, eligibility, and dates.
- Exact evidence-quote match and whether the quote actually supports the normalized claim.
- Valid schema rate, unknown/conflicting-state accuracy, and handling of malformed or truncated output.
- Median and worst-case latency, tokens/second, peak resident memory, model size, cold-start/download time, and energy only if it can be measured consistently.
- Results by source and task, not only one aggregate score.

The acceptance gate should require **zero unsupported claims** for critical financial, eligibility, deadline, and event-date fields on the held-out set. If a model fails, it may still be useful for low-risk tagging or summaries, but those capabilities must have separate field-level gates. A short, factual summary must also be quote-grounded. Human review remains mandatory until a later explicitly approved policy changes that.

The current synthetic corpus is appropriate for testing the parser/validator and prompt-injection behavior, but it cannot establish real-world model accuracy. Do not select a winner by parameter count or a few favorable examples.

## Runtime and scale strategy

- Keep scheduled source retrieval and change detection in the Worker/D1 architecture already in the repo. A Python collector would add a second runtime and deployment surface without improving the source-catalogue contract; use Python only as an isolated offline evaluation/data-labeling tool if it materially helps.
- Model invocation is a queued, budgeted, optional step. Use a kill switch, per-day hard cap, bounded inputs/outputs, concurrency limit, retry ceiling, and idempotency key. On model outage, preserve the candidate and evidence for later retry/manual review.
- Start with local offline inference for comparison. A local operator run has no recurring hosted compute cost and sends no source text to an inference provider, but it is not automatically available when the operator’s machine is off.
- If local quality is sufficient, an occasional manual or scheduled Actions job could generate candidate JSON and submit it through a narrowly scoped artifact/review process. Keep the production Worker authoritative for all validation and state transitions; do not let a CI job write directly to production D1.
- If remote inference is later needed, retain Cloudflare Workers AI as an interchangeable adapter. Current documentation lists 10,000 free neurons/day and says requests beyond the free allocation fail on Free; do not silently switch to paid billing. The currently documented small Workers AI replacements are 26B/27B-class hosted models, not the listed sub-3B CPU candidates. Confirm the account can use it without a payment card before enabling it.
- Keep a provider-neutral model registry with explicit allowed model IDs and versions, per-model ceilings, extraction schema version, and audit metadata. Never log source body text or user preferences in model telemetry.

## Safeguards retained

- No funding is inferred: funding stays `unknown` unless a source statement supports it; explicit absence is recorded separately.
- Keep official source URL, retrieval time, source snapshot/hash, exact evidence quotes, extraction version, model/runtime identifier, and human reviewer/decision as applicable.
- Unfamiliar sources require editor approval. AI cannot approve a source.
- AI output is a suggestion. It cannot overwrite verified official facts without evidence validation and an authorized editor action.
- Source text is untrusted; embedded instructions are never treated as directions.
- Keep user preference data outside the AI extraction path. Model evaluation and source enrichment do not need user accounts or personal preference data.
- Retain no model weights or public-source snapshots in Git; pin manifests/checksums and keep benchmark materials in controlled development storage.

## Decision gates

1. Finish the current synthetic parser/validator checks without calling any live model.
2. Approve public sources and prepare a labeled 50–100 example corpus, with source URL and claim evidence.
3. Run the pinned CPU comparison, then review critical errors and resource measurements.
4. Choose the smallest model that meets each field-specific quality threshold. It is acceptable to use a tiny model only for tags/summaries and rules for dates, while leaving funding unknown for human review.
5. Separately verify Cloudflare Workers AI no-card access and quotas before considering a hosted fallback.
6. Keep production operational with inference disabled until the above decisions are recorded.

## Primary references

- Cloudflare [Workers AI model catalogue](https://developers.cloudflare.com/workers-ai/models/) and [pricing/free allocation](https://developers.cloudflare.com/workers-ai/platform/pricing/).
- Cloudflare [model availability on Workers Free](https://developers.cloudflare.com/changelog/post/2026-07-28-models-require-workers-paid/) and [November 2026 model changes](https://developers.cloudflare.com/changelog/post/2026-11-05-planned-model-deprecations/).
- GitHub [public runner specifications and pricing](https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/choose-the-runner-for-a-job) and [Actions billing](https://docs.github.com/en/actions/concepts/billing-and-usage).
- [Qwen3 0.6B](https://huggingface.co/Qwen/Qwen3-0.6B), [Qwen3 1.7B](https://huggingface.co/Qwen/Qwen3-1.7B), [SmolLM2 1.7B Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct) model cards.
- IBM [Granite 4.0 model details](https://www.ibm.com/granite/docs/models/granite4-0).
- llama.cpp [model/quantization guidance](https://github.com/ggml-org/llama.cpp/tree/master/tools/quantize) and [GGUF model support](https://github.com/ggml-org/llama.cpp/blob/master/docs/models.md).
- Ollama [Qwen3 model sizes and quantized variants](https://ollama.com/library/qwen3).
