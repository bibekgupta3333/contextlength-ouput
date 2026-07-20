# Research WBS: Cross-Provider Context Length Sensitivity in LLM Agents
### Primary Research Question
> Do different model providers have different sensitivity curves to context length on agent tasks — and when does shorter context produce better output quality?

**API Platform:** AWS Bedrock (Converse API)
**Total Estimated Duration:** 14–18 weeks

---

## Provider & Model Selection (Bedrock Constraint)

> Note: Google Gemini and OpenAI GPT-4 are NOT available on Bedrock. The study uses providers with genuine long-context models available via Bedrock's Converse API.

| Provider | Model | Bedrock Model ID | Max Context |
|---|---|---|---|
| Anthropic | Claude Sonnet 4.6 | `us.anthropic.claude-sonnet-4-6-v1:0` | 1,000,000 tokens |
| Amazon | Nova 2 Lite | `amazon.nova-2-lite-v1:0` | 1,000,000 tokens |
| Meta | Llama 4 Maverick 17B | `us.meta.llama4-maverick-17b-instruct-v1:0` | 1,000,000 tokens |
| Mistral AI | Mistral Large 3 | `mistral.mistral-large-3-675b-instruct` | 256,000 tokens |
| AI21 Labs | Jamba 1.5 Large | `ai21.jamba-1-5-large-v1:0` | 256,000 tokens |

**Rationale for selection:**
- Spans 3 distinct architecture families: Transformer (Claude, Nova, Llama), Transformer+SSM hybrid (Jamba), MoE (Mistral)
- All support Bedrock Converse API (unified call format)
- Covers meaningful variation in max context: 256K, 1M
- All are actively maintained, non-legacy models

**Context Length Tiers (experimental levels):**
`4K → 16K → 32K → 64K → 128K → 256K → 512K → 1M`
- Tiers above a model's max are skipped for that model
- All 5 providers participate fully at ≤256K tiers

---

## WBS Structure

```
1.0  Project Setup & Infrastructure
2.0  Experimental Design
3.0  Dataset & Task Construction
4.0  Evaluation Pipeline Development
5.0  Experiment Execution
6.0  Statistical Analysis
7.0  Paper Writing & Submission
```

---

## 1.0 Project Setup & Infrastructure
**Duration: Week 1–2**
**Deliverable: Working Bedrock client, cost model, logging infrastructure**

### 1.1 AWS Environment Setup
- 1.1.1 Configure AWS account with Bedrock access in `us-east-1` (widest model availability)
- 1.1.2 Enable all 5 target models in Bedrock Model Access console
- 1.1.3 Set up IAM role with `bedrock:InvokeModel` and `bedrock:Converse` permissions
- 1.1.4 Configure AWS credentials and `boto3` client in project
- 1.1.5 Test Converse API call for each of the 5 models with a 100-token prompt

### 1.2 Cost Estimation & Budget Planning
- 1.2.1 Pull current Bedrock per-token pricing for each model (input + output)
- 1.2.2 Estimate total token volume: `(8 context tiers × 5 providers × N tasks × K runs) × avg_tokens`
- 1.2.3 Build a cost projection spreadsheet with sensitivity analysis (low / mid / high scenario)
- 1.2.4 Set AWS billing alerts at 25%, 50%, 75%, 100% of budget
- 1.2.5 Decision: on-demand vs. provisioned throughput (provisioned needed if output token caps are hit at high context tiers)

### 1.3 Engineering Infrastructure
- 1.3.1 Initialize Git repository with `src/`, `data/`, `results/`, `analysis/`, `paper/` structure
- 1.3.2 Write Bedrock Converse API wrapper with:
  - Unified request format across all 5 providers
  - Automatic retry with exponential backoff on throttling
  - Per-call logging: model ID, context length, input tokens, output tokens, latency, cost
  - Output capture: full response text + usage metadata
- 1.3.3 Implement token counting utility (use `tiktoken` for rough estimates; validate against Bedrock reported usage)
- 1.3.4 Build context padding utility — takes a base prompt and pads it to a target token count with semantically neutral filler content
- 1.3.5 Set up experiment tracking (CSV or SQLite) with schema:
  `[run_id, model_id, provider, task_type, task_id, context_tier, input_tokens_actual, output_tokens, latency_ms, raw_output, quality_score, timestamp]`
- 1.3.6 Write smoke test: run all 5 models at 4K tier on a single task, verify logging

---

## 2.0 Experimental Design
**Duration: Week 2–3**
**Deliverable: Signed-off experimental protocol document**

### 2.1 Define Independent, Dependent, and Control Variables
- 2.1.1 **Independent variable (primary):** Context length tier (8 levels: 4K, 16K, 32K, 64K, 128K, 256K, 512K, 1M)
- 2.1.2 **Independent variable (moderator):** Provider / model (5 levels)
- 2.1.3 **Dependent variables:** Output quality scores on 5 dimensions (see 2.3)
- 2.1.4 **Controls to hold constant:**
  - Task content (same base task at all context lengths)
  - Temperature = 0.0 (deterministic output)
  - System prompt = identical across all providers
  - Output token budget = fixed ceiling per task type
  - Filler content type = same neutral padding strategy
  - Evaluator LLM = fixed (Claude Sonnet 4.6 as judge, separate from test calls)

### 2.2 Task Taxonomy — 5 Agent Task Types
Select tasks that require active use of the context (not just retrieval) and scale naturally with context length:

| Task ID | Task Type | What Scales With Context | Ground Truth Available? |
|---|---|---|---|
| T1 | Multi-hop QA over documents | Number of documents with distributed facts | Yes (constructed) |
| T2 | Code generation with codebase context | Size of reference codebase provided | Partial (test suite) |
| T3 | Instruction following (many-shot) | Number of in-context examples | Yes (templated) |
| T4 | Agentic tool-use planning | Length of prior conversation/tool history | Partial (rubric) |
| T5 | Long-document summarization & synthesis | Number of source documents | Rubric-based |

- 2.2.1 Define 20 task instances per task type (100 total base tasks)
- 2.2.2 For each task instance, define the "minimum context" version (the task with only necessary information, no padding)
- 2.2.3 For each context tier, define the padding strategy (what fills the extra tokens):
  - Distractor documents (thematically related but irrelevant)
  - Neutral filler (lorem ipsum variant)
  - Additional reasoning chain scaffolding
  - Decision: use distractors for T1, T4; neutral filler for T2, T3, T5

### 2.3 Output Quality Rubric — 5 Dimensions
Design a rubric that applies to all 5 task types. Each dimension scored 0–5 by an LLM judge:

| Dimension | Description | Measurement Method |
|---|---|---|
| Q1 Task Completion | Did the model fully complete the assigned task? | LLM judge + checklist |
| Q2 Factual Accuracy | Are all stated facts in the output correct? | Ground truth comparison |
| Q3 Coherence | Is the output logically consistent and well-structured? | LLM judge rubric |
| Q4 Hallucination Rate | Does the model introduce facts not in the context? | Fact-checking against source |
| Q5 Instruction Adherence | Did the model follow the stated format and constraints? | Template matching + LLM |

- 2.3.1 Write evaluation prompt templates for each dimension
- 2.3.2 Test rubric inter-rater reliability: compare LLM judge scores to human scores on 20 samples
- 2.3.3 Define composite quality score: `Q_total = 0.25*Q1 + 0.25*Q2 + 0.20*Q3 + 0.20*Q4 + 0.10*Q5`
- 2.3.4 Pre-register the rubric and weights before running experiments

### 2.4 Statistical Power & Sample Size
- 2.4.1 Determine minimum detectable effect size (target: detect a 10% quality difference between context tiers)
- 2.4.2 Calculate required replications per cell using power analysis (target β = 0.80, α = 0.05)
- 2.4.3 Final experimental matrix:
  `5 providers × 8 context tiers × 5 task types × 20 task instances = 4,000 cells`
  (With models not supporting high tiers, actual cell count is ~3,200)
- 2.4.4 Plan for 3 independent runs per cell for variance estimation (total ~9,600 API calls)

---

## 3.0 Dataset & Task Construction
**Duration: Week 3–5**
**Deliverable: 100 base task instances with ground truth, padded versions at all context tiers**

### 3.1 T1 — Multi-Hop QA Dataset
- 3.1.1 Select or construct 20 multi-hop QA instances requiring 3–5 reasoning steps
- 3.1.2 Source: extend MuSiQue or HotpotQA; or construct synthetically with verifiable fact chains
- 3.1.3 Build document corpus for each instance (anchor documents + distractor pool)
- 3.1.4 Write scripts to assemble context at each of 8 tiers by adding distractors
- 3.1.5 Annotate ground-truth answers and intermediate reasoning steps

### 3.2 T2 — Code Generation with Codebase Context
- 3.2.1 Select 20 open-source Python repositories of varying sizes (5K–500K tokens of code)
- 3.2.2 Design coding tasks that require understanding cross-file dependencies
- 3.2.3 Write test suites for each task (pass/fail evaluation)
- 3.2.4 Build context assembly: relevant files first, then increasingly distant files as context grows
- 3.2.5 Annotate reference solutions

### 3.3 T3 — Instruction Following (Many-Shot)
- 3.3.1 Design 20 format transformation tasks (e.g., "convert JSON to structured report following these examples")
- 3.3.2 Build example pools of 2, 8, 32, 128, 512, 1024, 2048, 4096 examples per task
- 3.3.3 Ensure examples are consistent and correctly formatted
- 3.3.4 Define evaluation template: output matches expected format exactly

### 3.4 T4 — Agentic Tool-Use Planning
- 3.4.1 Design 20 multi-step planning scenarios (e.g., "given this API schema and this conversation history, plan the next 5 actions")
- 3.4.2 Build conversation history pools at different length tiers
- 3.4.3 Define reference plans and evaluation criteria
- 3.4.4 Test that task difficulty stays constant as history length grows (critical control)

### 3.5 T5 — Long-Document Synthesis
- 3.5.1 Select 20 synthesis tasks (e.g., "given N research papers, write a unified summary")
- 3.5.2 Source documents from arXiv, legal text, or financial reports (long-form, factual)
- 3.5.3 Write reference summaries for LLM judge comparison
- 3.5.4 Build context assembly: add papers as context tier increases

### 3.6 Dataset Validation
- 3.6.1 Verify all tasks are solvable at the 4K baseline tier (minimum context contains all necessary info)
- 3.6.2 Verify padding does not introduce answer-contaminating information
- 3.6.3 Run pilot on 5 task instances × 1 provider × all 8 tiers to catch construction errors
- 3.6.4 Freeze dataset and compute checksums before experiments begin

---

## 4.0 Evaluation Pipeline Development
**Duration: Week 4–6 (parallel with 3.0)**
**Deliverable: Automated scoring pipeline with validated accuracy**

### 4.1 LLM-as-Judge Evaluator
- 4.1.1 Use Claude Sonnet 4.6 (via Bedrock) as the evaluation judge — fixed, separate from test models
- 4.1.2 Write evaluation prompt for each quality dimension (Q1–Q5)
- 4.1.3 Implement temperature=0.0 for deterministic judgements
- 4.1.4 Return structured output: `{"score": int, "reasoning": str, "flags": list}`
- 4.1.5 Build batch evaluation script: takes model output + task metadata → quality scores

### 4.2 Automated Metric Computation
- 4.2.1 Implement factual accuracy checker (compare output claims against source documents via semantic similarity)
- 4.2.2 Implement instruction adherence checker (regex + template matching for T3)
- 4.2.3 Implement code test runner (for T2: execute model-generated code against test suite, capture pass rate)
- 4.2.4 Compute composite Q_total score per run

### 4.3 Pipeline Validation
- 4.3.1 Human annotation of 100 randomly selected outputs (20 per task type)
- 4.3.2 Compute Cohen's Kappa between LLM judge and human annotators for each dimension
- 4.3.3 Acceptance threshold: κ ≥ 0.65 for each dimension
- 4.3.4 Calibrate any dimension that fails threshold before proceeding

### 4.4 Experiment Orchestration
- 4.4.1 Write experiment runner: iterates over `(model × context_tier × task_instance × run_id)` matrix
- 4.4.2 Implement checkpointing: save progress after each batch; resume from last checkpoint on failure
- 4.4.3 Implement rate limiting and quota management per model (Bedrock TPM/RPM limits vary by model)
- 4.4.4 Build cost tracker: real-time spend vs. budget with auto-pause at budget threshold
- 4.4.5 Write result aggregation script: raw outputs → scored results → summary statistics

---

## 5.0 Experiment Execution
**Duration: Week 7–11**
**Deliverable: Complete results dataset (~9,600 scored runs)**

### 5.1 Pilot Run (Week 7)
- 5.1.1 Run full pipeline on 1 task type (T1), all 5 providers, all applicable context tiers, 1 run per cell
- 5.1.2 Verify logging, scoring, and cost tracking work end-to-end
- 5.1.3 Inspect outputs for unexpected failures (empty outputs, truncation, refusals)
- 5.1.4 Estimate actual cost and time for full run; adjust budget and schedule if needed
- 5.1.5 Fix any pipeline issues found before full run

### 5.2 Full Experiment Run (Week 8–11)
Execute in batches to stay within rate limits and allow monitoring:

- 5.2.1 **Batch A (Week 8):** T1 + T2, all providers × all tiers × 3 runs
- 5.2.2 **Batch B (Week 9):** T3 + T4, all providers × all tiers × 3 runs
- 5.2.3 **Batch C (Week 10):** T5, all providers × all tiers × 3 runs
- 5.2.4 **Batch D (Week 11):** Reruns for any cells with high variance or errors (>10% failure rate)
- 5.2.5 Daily: check cost spend, inspect sample outputs, monitor for model API changes

### 5.3 Data Quality Checks
- 5.3.1 Verify no context tier was silently truncated (check `input_tokens_actual` vs. intended tier)
- 5.3.2 Verify output token counts are within expected range (flag abnormally short outputs)
- 5.3.3 Identify and re-run failed cells (network errors, throttling, empty outputs)
- 5.3.4 Lock results dataset with checksums once all reruns complete

---

## 6.0 Statistical Analysis
**Duration: Week 12–13**
**Deliverable: Analysis report with figures, tables, and findings**

### 6.1 Descriptive Analysis
- 6.1.1 Plot quality curves: `Q_total vs. context_length_tier` per provider (5 lines per plot)
- 6.1.2 Plot per-dimension scores (Q1–Q5) separately to identify which quality dimensions drive degradation
- 6.1.3 Compute summary statistics: mean, std, 95% CI per `(provider, context_tier, task_type)` cell
- 6.1.4 Build a heatmap: providers (rows) × context tiers (columns) × quality score (color)

### 6.2 Primary Hypothesis Tests
- 6.2.1 **H1 (Main effect of context length):** Mixed-effects ANOVA with context_tier as within-subjects factor. Expected result: significant main effect (quality decreases with length)
- 6.2.2 **H2 (Provider × context_length interaction — the key finding):** Test whether the slope of degradation differs significantly across providers. Use interaction term in mixed model. This tests the central claim: providers have *different* sensitivity curves.
- 6.2.3 **H3 (Short context superiority):** For each provider, identify the context tier at which Q_total is maximized. Test whether this optimum is at a tier below the provider's maximum supported context.
- 6.2.4 **H4 (Task type moderation):** Test whether the provider × context_length interaction differs across task types (T1–T5). Some tasks may show stronger provider differences than others.

### 6.3 Secondary Analyses
- 6.3.1 Identify provider-specific "effective context windows": the tier beyond which quality degrades beyond a threshold (e.g., drops >15% from peak)
- 6.3.2 Analyze hallucination rate (Q4) separately — does it scale differently with context length than other dimensions?
- 6.3.3 Latency analysis: plot tokens-per-second vs. context tier per provider (secondary finding)
- 6.3.4 Cost-efficiency analysis: quality-per-dollar at each context tier per provider
- 6.3.5 Architecture comparison: Transformer (Claude, Nova, Llama) vs. SSM hybrid (Jamba) degradation curves — does architecture explain sensitivity differences?

### 6.4 Visualization Package
- 6.4.1 Figure 1: Provider sensitivity curves (main result figure)
- 6.4.2 Figure 2: Heatmap of quality by provider × context tier
- 6.4.3 Figure 3: Per-dimension breakdown of degradation
- 6.4.4 Figure 4: Optimal context tier per provider (bar chart with CIs)
- 6.4.5 Figure 5: Effective context window comparison (the "real" vs. "advertised" chart)
- 6.4.6 Table 1: Full results table (providers × tiers × task types)

---

## 7.0 Paper Writing & Submission
**Duration: Week 13–18**
**Deliverable: Submitted paper**

### 7.1 Paper Structure
- 7.1.1 **Abstract**: State the research question, method (Bedrock Converse API, 5 providers, 5 task types, 8 context tiers), and key findings
- 7.1.2 **Introduction**: Motivate cross-provider sensitivity as the missing lens; cite RULER, LOCA-bench, Context Rot
- 7.1.3 **Related Work**: Position against Lost in the Middle, RULER, LOCA-bench, LoCoBench, Context Rot (Chroma)
- 7.1.4 **Experimental Design**: Describe WBS sections 2–4 (model selection, task taxonomy, quality rubric, controls)
- 7.1.5 **Results**: Figures 1–5, Table 1, all hypothesis test outcomes
- 7.1.6 **Analysis & Discussion**: Interpret provider curves, identify practical implications, explain architecture-based differences if found
- 7.1.7 **Limitations**: Bedrock platform constraints (no Gemini/GPT-4), on-demand vs. provisioned throughput differences, single evaluation date
- 7.1.8 **Conclusion**: State the answer to the primary research question with practical recommendations

### 7.2 Artifacts to Release
- 7.2.1 All 100 base task instances (dataset release on HuggingFace Hub)
- 7.2.2 Evaluation pipeline code (GitHub, MIT license)
- 7.2.3 Full results dataset (CSV on HuggingFace Hub)
- 7.2.4 Bedrock Converse API wrapper (pip-installable, standalone utility)

### 7.3 Target Venues
| Venue | Deadline | Notes |
|---|---|---|
| ACL ARR (→ ACL/EMNLP/NAACL) | Check current ARR cycle | Best fit; long-context LLM evaluation is core ACL topic |
| NeurIPS Datasets & Benchmarks | May | If releasing a new benchmark alongside the study |
| ICLR | Oct | Higher bar; strong cross-provider angle may fit |
| arXiv preprint | End of Week 14 | Release before submission to establish priority |

---

## Timeline Summary

| Week | Phase | Key Milestone |
|---|---|---|
| 1–2 | Setup | Bedrock access confirmed, all 5 models callable, logging live |
| 2–3 | Experimental Design | Protocol document signed off, rubric validated |
| 3–5 | Dataset Construction | 100 base tasks + all padded versions built and frozen |
| 4–6 | Pipeline Development | Evaluation pipeline validated (κ ≥ 0.65) |
| 7 | Pilot | End-to-end pilot run complete, cost confirmed |
| 8–11 | Execution | ~9,600 calls complete, results dataset locked |
| 12–13 | Analysis | All figures and hypothesis tests complete |
| 13–14 | Writing | Draft paper complete |
| 15–16 | Review | Internal review + revision |
| 17–18 | Submission | Paper submitted + arXiv preprint live |

---

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Bedrock model deprecation mid-study | Low | High | Lock model versions; use explicit versioned IDs |
| On-demand output token caps at high context tiers | High | Medium | Request provisioned throughput for 512K+ tiers |
| Budget overrun from high-context API costs | Medium | High | Set billing alerts; run cost projection before full run |
| Rate limiting / throttling during batch execution | High | Low | Implement exponential backoff; stagger batch times |
| LLM judge quality (evaluator model bias) | Medium | Medium | Validate against human annotators (Section 4.3) before use |
| Provider model updates changing behavior mid-study | Medium | High | Record exact model version IDs + dates; note any updates in paper |
| Scooping (competing paper published) | Medium | Medium | Post arXiv preprint by Week 14; submit by Week 18 |

---

## Key Decision Points

| Decision | When | Options |
|---|---|---|
| On-demand vs. provisioned throughput | End of Week 1 | On-demand is cheaper; provisioned needed if output caps are hit |
| Number of task instances (20 or 50 per type) | End of Week 2 | More instances = stronger statistics but 2.5× cost |
| Include Jamba (SSM architecture) | End of Week 2 | Adds architectural comparison angle; 256K max limits tier coverage |
| Padding strategy for T2 (code) | Week 4 | Distant files vs. random open-source code vs. same repo repeated |
| Journal vs. conference target | Week 13 | Depends on result novelty and depth of findings |
