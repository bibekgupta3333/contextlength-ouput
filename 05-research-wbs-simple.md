# Research Plan: Does Context Length Change AI Agent Quality?
## A Study Across 5 AI Providers Using AWS Bedrock

---

## What We Are Studying

We want to answer one clear question:

> **"If I give an AI agent more context to read, does its output get better or worse — and does the answer differ depending on which AI provider I use?"**

We will test this using 5 AI providers available on AWS Bedrock, across 8 different context sizes, on 5 types of tasks.

---

## The 5 AI Providers We Will Test

| Provider | Model | How Much Context It Can Read |
|---|---|---|
| Anthropic | Claude Sonnet 4.6 | Up to 1,000,000 tokens |
| Amazon | Nova 2 Lite | Up to 1,000,000 tokens |
| Meta | Llama 4 Maverick | Up to 1,000,000 tokens |
| Mistral | Mistral Large 3 | Up to 256,000 tokens |
| AI21 Labs | Jamba 1.5 Large | Up to 256,000 tokens |

> All calls go through the **AWS Bedrock Converse API** — one unified format for all 5 providers.

---

## The 8 Context Sizes We Will Test

We give each model the same task but vary how much text we put around it:

```
4K  →  16K  →  32K  →  64K  →  128K  →  256K  →  512K  →  1M
(small)                                                    (huge)
```

Models are only tested up to their own maximum. All 5 providers participate fully at 4K–256K.

---

## Total Duration: 14–18 Weeks

---

## Phase 1 — Get Everything Set Up
**Weeks 1–2**

The goal here is to make sure we can actually run the experiments before we design them.

**What we do:**

- [ ] Get AWS Bedrock access and enable all 5 models
- [ ] Write one piece of code that can call any of the 5 providers in the same way (Converse API wrapper)
- [ ] Make sure every API call automatically logs: which model, how many tokens, how long it took, how much it cost
- [ ] Calculate how much the full study will cost and set billing alerts
- [ ] Run a quick smoke test — call all 5 models with a short prompt and confirm everything works

**Done when:** All 5 models respond correctly, logging works, and we have a cost estimate.

---

## Phase 2 — Design the Experiment
**Weeks 2–3**

Before running anything real, we nail down exactly what we are measuring and how.

**What we do:**

- [ ] Define what we are changing (context size) and what we are measuring (output quality)
- [ ] Pick 5 types of tasks that require the model to actually use the context — not just find a fact
- [ ] Write a 5-part quality scoring rubric (see below)
- [ ] Decide on the padding strategy: how to fill extra context space in a controlled way
- [ ] Lock in all controls that stay the same across every test: temperature = 0, same system prompt, same output length limit

**The 5 Task Types:**

| # | Task | What Scales With More Context |
|---|---|---|
| T1 | Answer multi-step questions across many documents | More distractor documents added |
| T2 | Write code using a large codebase for reference | More of the codebase provided |
| T3 | Follow instructions from many examples | More in-context examples added |
| T4 | Plan the next steps in an agent conversation | Longer prior conversation history |
| T5 | Summarize and connect multiple long documents | More source documents added |

**The 5 Quality Dimensions (each scored 0–5):**

| # | Dimension | What It Measures |
|---|---|---|
| Q1 | Task Completion | Did the model fully finish the job? |
| Q2 | Factual Accuracy | Are the facts in the output correct? |
| Q3 | Coherence | Is the output logical and well-structured? |
| Q4 | Hallucination | Did the model invent things that weren't in the context? |
| Q5 | Instruction Following | Did the model follow the format and rules given? |

**Overall Score = Q1×25% + Q2×25% + Q3×20% + Q4×20% + Q5×10%**

**Done when:** The experimental protocol is written down and agreed upon before any real experiments run.

---

## Phase 3 — Build the Test Dataset
**Weeks 3–5**

We create 100 tasks (20 per task type) and generate versions of each task at all 8 context sizes.

**What we do:**

- [ ] Build 20 tasks for each of the 5 task types (T1–T5)
- [ ] For each task, write a "minimum version" — only the information truly needed to answer it
- [ ] Build padded versions at each context tier by adding controlled extra text around the same core task
- [ ] Write ground-truth answers for tasks that have them (T1, T3)
- [ ] Run a small pilot on 5 tasks to check nothing is broken before freezing the dataset

**Key rule:** The correct answer must not change as we add more context. Only the surrounding noise changes.

**Done when:** 100 tasks × 8 context sizes are built, validated, and locked. No changes after this point.

---

## Phase 4 — Build the Scoring Pipeline
**Weeks 4–6** *(runs in parallel with Phase 3)*

We need an automated way to score every output. We use an AI judge (Claude Sonnet 4.6) to score outputs on the rubric, then validate it against humans.

**What we do:**

- [ ] Write evaluation prompts for each of the 5 quality dimensions
- [ ] Build a scorer that takes any model output + task description → returns scores for Q1–Q5
- [ ] For code tasks (T2): automatically run the generated code against test cases
- [ ] Check human vs. AI judge agreement on 100 sample outputs (must reach κ ≥ 0.65 per dimension)
- [ ] Build the full experiment runner: loops through all models × context sizes × tasks, saves everything
- [ ] Add checkpointing so we can pause and resume without losing work
- [ ] Add a real-time cost tracker that pauses if we hit budget limits

**Done when:** Scoring pipeline passes human agreement check. Experiment runner tested end-to-end on a small batch.

---

## Phase 5 — Run the Experiments
**Weeks 7–11**

This is where we actually call the APIs and collect all the data.

**Week 7 — Pilot First**
- Run the full pipeline on just Task Type T1, all 5 providers, all context tiers, 1 run each
- Check that outputs look reasonable, costs are on track, no hidden failures
- Fix any issues before scaling up

**Weeks 8–11 — Full Run**

| Week | Tasks Being Run |
|---|---|
| Week 8 | T1 (Multi-hop QA) + T2 (Code) — all providers, all tiers, 3 runs each |
| Week 9 | T3 (Instruction following) + T4 (Tool planning) — same |
| Week 10 | T5 (Summarization) — same |
| Week 11 | Re-run any cells that failed or had high variance |

**Total API calls: ~9,600**

**Done when:** All cells complete, results dataset locked with checksums.

---

## Phase 6 — Analyze the Results
**Weeks 12–13**

We turn the raw scores into answers to our research questions.

**Main questions we answer:**

1. **Does quality drop as context grows?** (We expect yes — but by how much?)
2. **Does the drop look different for each provider?** (This is the main finding)
3. **Is there a "sweet spot" context size for each provider?** (Where does quality peak?)
4. **Which task types show the biggest provider differences?**

**Charts and tables we produce:**

| Output | What It Shows |
|---|---|
| Figure 1 | Quality curves for each provider across 8 context sizes (the headline chart) |
| Figure 2 | Heatmap: provider (rows) × context size (columns) × quality score (color) |
| Figure 3 | Which quality dimension degrades fastest (accuracy? hallucination?) |
| Figure 4 | The optimal context size per provider (bar chart) |
| Figure 5 | "Real" effective context vs. advertised context for each model |
| Table 1 | Full numbers table: all providers × tiers × task types |

**Done when:** All figures finalized and statistical tests complete.

---

## Phase 7 — Write and Submit the Paper
**Weeks 13–18**

**Paper sections:**

| Section | What It Covers |
|---|---|
| Abstract | The question, the method, the 3 key findings |
| Introduction | Why cross-provider comparison is the missing piece |
| Related Work | What's been done before (RULER, LOCA-bench, Context Rot) |
| Method | How we designed the experiment (Phases 2–4) |
| Results | All figures and tables |
| Discussion | What the provider differences mean and why they happen |
| Limitations | No Gemini/GPT-4 on Bedrock; single evaluation date |
| Conclusion | Practical recommendations: what context size to use for each provider |

**Things we release publicly:**
- All 100 tasks → HuggingFace Hub
- All results data → HuggingFace Hub
- Scoring + experiment code → GitHub (MIT license)
- Bedrock API wrapper → pip package

**Where we submit:**

| Venue | Why |
|---|---|
| ACL / EMNLP / NAACL (via ARR) | Best fit for LLM evaluation research |
| NeurIPS Datasets & Benchmarks | If we release a reusable benchmark |
| arXiv preprint | Release by Week 14 to establish priority |

---

## Full Timeline at a Glance

```
Week  1-2  |  Setup         | Bedrock access, API wrapper, cost estimate
Week  2-3  |  Design        | Protocol locked, rubric validated
Week  3-5  |  Dataset       | 100 tasks built and frozen
Week  4-6  |  Pipeline      | Scorer validated against humans
Week  7    |  Pilot         | End-to-end test on T1
Week  8-11 |  Experiments   | ~9,600 API calls, results locked
Week 12-13 |  Analysis      | All figures and statistics done
Week 13-14 |  Draft         | Full paper draft complete
Week 15-16 |  Review        | Internal review and revision
Week 17-18 |  Submit        | Paper submitted + arXiv live
```

---

## Things That Could Go Wrong (and How We Handle Them)

| Problem | How Likely | What We Do |
|---|---|---|
| Bedrock caps output tokens at high context sizes | Very likely | Request provisioned throughput for 512K+ tiers |
| API rate limits slow down batch runs | Likely | Automatic retry with wait time, stagger batch timing |
| Cost runs over budget | Possible | Billing alerts at 25/50/75/100%; auto-pause at limit |
| A competing paper gets published first | Possible | Post arXiv preprint by Week 14 |
| AI judge scores don't match humans | Possible | Validate before using; recalibrate if κ < 0.65 |
| A model gets updated mid-study | Possible | Record exact model version IDs; note in paper |

---

## Three Big Decisions to Make Early

**Decision 1 — Provisioned vs. On-Demand Throughput** *(by end of Week 1)*
On-demand is cheaper but caps output tokens at high context tiers.
If tests show output is being cut short, upgrade to provisioned throughput for 512K+ runs.

**Decision 2 — How Many Tasks Per Type: 20 or 50?** *(by end of Week 2)*
20 tasks = faster and cheaper. 50 tasks = stronger statistical findings.
Recommendation: start with 20, scale to 50 if budget allows after pilot.

**Decision 3 — Include Jamba (AI21) or Drop It?** *(by end of Week 2)*
Jamba uses a different architecture (Transformer + Mamba hybrid) which makes the provider comparison more interesting.
Trade-off: its 256K max context means it can't participate in the 512K and 1M tiers.
Recommendation: keep it — the architectural diversity strengthens the study.
