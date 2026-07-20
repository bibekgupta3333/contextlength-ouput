# Related Research Papers

Papers are grouped by relevance to your research idea. Direct links to arXiv or ACL Anthology are provided for each.

---

## Tier 1 — Most Directly Relevant (Must Read)

These papers most closely overlap with your research question on context length and agent/LLM output quality.

### 1. Lost in the Middle: How Language Models Use Long Contexts
- **Authors:** Nelson F. Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, et al. (Stanford)
- **Year:** 2023
- **Venue:** Transactions of the Association for Computational Linguistics (TACL)
- **Link:** https://arxiv.org/abs/2307.03172
- **Relevance:** The seminal paper on long-context degradation. Found a U-shaped performance curve — models perform best when relevant information is at the beginning or end of the context and worst when it's in the middle. Compared GPT-3.5, Claude, and others. This is the most-cited baseline for your study.

---

### 2. RULER: What's the Real Context Size of Your Long-Context Language Models?
- **Authors:** Cheng-Ping Hsieh, Simeng Sun, Samuel Kriman, Shantanu Acharya, et al. (NVIDIA)
- **Year:** 2024
- **Venue:** COLM 2024
- **Link:** https://arxiv.org/abs/2404.06654
- **Relevance:** Evaluated 17 LLMs at context sizes from 4K to 128K tokens. Found that effective context is only 50–65% of advertised window sizes. Goes beyond NIAH with multi-hop tracing, aggregation, and question answering tasks. The most rigorous benchmark for characterizing real context capacity across models.

---

### 3. Same Task, More Tokens: The Impact of Input Length on the Reasoning Performance of Large Language Models
- **Authors:** Mosh Levy, Alon Jacoby, Yoav Goldberg
- **Year:** 2024
- **Venue:** ACL 2024
- **Link:** https://arxiv.org/abs/2402.14848
- **Relevance:** Most methodologically aligned with your idea. Constructed a controlled experiment where the same task is padded to different input lengths, isolating the pure effect of length on performance. Found significant performance drops well before models hit their context limit. Directly tests the "same task, longer input → worse output?" question.

---

### 4. Context Length Alone Hurts LLM Performance Despite Perfect Retrieval
- **Authors:** Multiple (EMNLP 2025 Findings)
- **Year:** 2025
- **Venue:** Findings of EMNLP 2025
- **Link:** https://arxiv.org/abs/2510.05381
- **Relevance:** Ran controlled experiments across 5 open- and closed-source models on math, QA, and code generation where retrieval accuracy was held at 100% (perfect), yet performance still degraded 13.9%–85%. Traced cause to positional distribution bias during training. Critical for your study's mechanism analysis.

---

### 5. LOCA-bench: Benchmarking Language Agents Under Controllable and Extreme Context Growth
- **Authors:** Weihao Zeng, Yuzhen Huang, Junxian He (HKUST)
- **Year:** 2026
- **Venue:** arXiv (February 2026)
- **Link:** https://arxiv.org/abs/2602.07962
- **Relevance:** The most directly relevant agent paper. First benchmark designed to measure "context rot" in agentic settings, allowing context to grow in a controlled, semantics-preserving way up to arbitrary lengths. Found consistent agent performance degradation as environment context grows; context summarization strategies partially recover performance.

---

### 6. LoCoBench: A Benchmark for Long-Context LLMs in Complex Software Engineering
- **Authors:** Multiple
- **Year:** 2025
- **Venue:** arXiv (September 2025)
- **Link:** https://arxiv.org/abs/2509.09614
- **Relevance:** 8,000 software engineering scenarios across 10 languages with context lengths from 10K to 1M tokens. Documents Claude 3.5 Sonnet dropping from 29% → 3% success rate as context grows. Covers 8 task categories with provider comparisons, making it a direct precursor to your study.

---

### 7. AgentLongBench: A Controllable Long Benchmark for Long-Context Agents via Environment Rollouts
- **Authors:** Multiple
- **Year:** 2026
- **Venue:** arXiv (January 2026)
- **Link:** https://arxiv.org/abs/2601.20730
- **Relevance:** Evaluates agents via environment rollouts across 32K–4M token contexts. Found that agents handle static retrieval but fail at dynamic information synthesis over long contexts — directly relevant to your agent-output-quality hypothesis.

---

### 8. Evaluating Long-Context Reasoning in LLM-Based WebAgents
- **Authors:** Multiple
- **Year:** 2025
- **Venue:** arXiv (December 2025)
- **Link:** https://arxiv.org/abs/2512.04307
- **Relevance:** Tests Claude-3.7, GPT-4.1, Llama 4, and o4-mini as web agents. Agent success rates drop 40–50% → <10% as context grows from 25K to 150K tokens. Multi-provider comparison on agent tasks, but framing is success-rate focused rather than output quality focused.

---

### 9. Context Rot: How Increasing Input Tokens Impacts LLM Performance
- **Authors:** ChromaDB Research Team
- **Year:** 2025
- **Venue:** Industry Research Report
- **Link:** https://research.trychroma.com/context-rot
- **Relevance:** Evaluated 18 models including GPT-4.1, Claude 4, Gemini 2.5, and Qwen3 on context lengths up to 1M tokens. The most comprehensive multi-provider study available. Found Claude models decay slowest; Gemini excels at raw retrieval at 1M tokens. Closest existing work to your provider-comparison vision.

---

## Tier 2 — Important Background (Should Read)

These papers establish the benchmarks, methods, and findings that your study will need to position against.

### 10. ∞Bench: Extending Long Context Evaluation Beyond 100K Tokens
- **Authors:** Xinrong Zhang, Yingfa Chen, Shengding Hu, et al. (Tsinghua)
- **Year:** 2024
- **Venue:** ACL 2024
- **Link:** https://arxiv.org/abs/2402.13718
- **Summary:** First benchmark with average data length >100K tokens. Showed existing LLMs need major advances for reliable 100K+ reasoning.

---

### 11. LongBench: A Bilingual, Multitask Benchmark for Long Context Understanding
- **Authors:** Yushi Bai et al. (Tsinghua)
- **Year:** 2023
- **Venue:** ACL 2024
- **Link:** https://arxiv.org/abs/2308.14508
- **Summary:** 21 datasets, 6 task categories, bilingual (English/Chinese), averaging 6,700–13,400 tokens. Foundational long-context benchmark.

---

### 12. L-Eval: Instituting Standardized Evaluation for Long Context Language Models
- **Authors:** Chenxin An, Shansan Gong, Ming Zhong, et al.
- **Year:** 2023
- **Venue:** ACL 2024 (Outstanding Paper Award)
- **Link:** https://arxiv.org/abs/2307.11088
- **Summary:** 20 subtasks, 2,000+ human-annotated QA pairs, contexts from 3K to 200K tokens. Showed open-source models lag behind commercial LLMs and that ROUGE poorly correlates with human judgment on long contexts.

---

### 13. BABILong: Testing the Limits of LLMs with Long Context Reasoning-in-a-Haystack
- **Authors:** Yuri Kuratov, Aydar Bulatov, et al.
- **Year:** 2024
- **Venue:** NeurIPS 2024 Datasets & Benchmarks (Spotlight)
- **Link:** https://arxiv.org/abs/2406.10149
- **Summary:** 20 multi-step reasoning tasks with facts distributed across book-length contexts up to 10M tokens. Found LLMs effectively use only 10–20% of their context window; performance collapses on multi-step reasoning over distributed facts.

---

### 14. ZeroSCROLLS: A Zero-Shot Benchmark for Long Text Understanding
- **Authors:** Uri Shaham, Maor Ivgi, Avia Efrat, Jonathan Berant, Omer Levy
- **Year:** 2023
- **Venue:** EMNLP 2023
- **Link:** https://arxiv.org/abs/2305.14196
- **Summary:** Zero-shot benchmark covering summarization, multi-hop QA, sentiment aggregation across 3K–50K tokens. Enables fair cross-model comparisons without fine-tuning.

---

### 15. Insights into LLM Long-Context Failures: When Transformers Know but Don't Tell
- **Authors:** Taiming Lu et al.
- **Year:** 2024
- **Venue:** Findings of EMNLP 2024
- **Link:** https://arxiv.org/abs/2406.14673
- **Summary:** Used probing classifiers to show LLMs often encode correct information in long contexts but fail to surface it in output — a "know but don't tell" dissociation. Important for understanding failure modes in your agent outputs.

---

### 16. The Limits of Long-Context Reasoning in Automated Bug Fixing
- **Authors:** Multiple
- **Year:** 2026
- **Venue:** arXiv (February 2026)
- **Link:** https://arxiv.org/abs/2602.16069
- **Summary:** Found that successful agentic bug-fixing trajectories typically stay under 20K–30K tokens; longer contexts correlate strongly with failure. Supports the "shorter may be better" hypothesis your study explores.

---

## Tier 3 — Reference & Survey Papers

### 17. Gemini 1.5: Unlocking Multimodal Understanding Across Millions of Tokens of Context
- **Authors:** Google DeepMind
- **Year:** 2024
- **Link:** https://arxiv.org/abs/2403.05530
- **Summary:** Presents Gemini 1.5 Pro at 1M+ token context, reporting >99.7% needle recall. Includes cross-model comparison vs. Claude 2.1 (200K) and GPT-4 Turbo (128K) — useful baseline for provider comparison.

---

### 18. A Comprehensive Survey on Long Context Language Modeling
- **Authors:** Multiple
- **Year:** 2025
- **Venue:** arXiv (March 2025)
- **Link:** https://arxiv.org/abs/2503.17407
- **Summary:** Covers architecture, training, evaluation lifecycle of long-context LLMs. Good entry point to understand the field.

---

### 19. Shifting Long-Context LLMs Research from Input to Output
- **Authors:** Yuhao Wu et al.
- **Year:** 2025
- **Venue:** arXiv (March 2025)
- **Link:** https://arxiv.org/abs/2503.04723
- **Summary:** Position paper arguing the field has over-indexed on long-input performance; long-output generation is the next frontier. Relevant for scoping your study's contribution.

---

### 20. LongProc: Benchmarking Long-Context Language Models on Long Procedural Generation
- **Authors:** Xi Ye, Fangcong Yin, et al. (Princeton)
- **Year:** 2025
- **Venue:** arXiv (January 2025)
- **Link:** https://arxiv.org/abs/2501.05414
- **Summary:** Benchmarks long-output procedural generation across 23 LLMs at 500, 2K, and 8K token output lengths. Relevant if your study considers agent output length alongside input context length.

---

### 21. Context Discipline and Performance Correlation
- **Authors:** Multiple
- **Year:** 2026
- **Venue:** arXiv (January 2026)
- **Link:** https://arxiv.org/abs/2601.11564
- **Summary:** Studies dense transformers (Llama-3.1-70B, Qwen1.5-14B) under increasing irrelevant context, identifying non-linear performance degradation tied to KV-cache growth.

---

### 22. LongAlign: A Recipe for Long Context Alignment of Large Language Models
- **Authors:** Yushi Bai et al. (Tsinghua / Zhipu AI)
- **Year:** 2024
- **Venue:** Findings of EMNLP 2024
- **Link:** https://arxiv.org/abs/2401.18058
- **Summary:** Training methodology for long-context instruction following. Relevant background on how providers train models for long context.

---

## Quick Reference Summary

| Paper | Year | Venue | Primary Contribution |
|---|---|---|---|
| Lost in the Middle | 2023 | TACL | U-shaped performance curve |
| RULER | 2024 | COLM | Effective context ≈ 50–65% of advertised |
| Same Task, More Tokens | 2024 | ACL | Controlled input-length ablation |
| Context Length Alone Hurts | 2025 | EMNLP | Degradation with perfect retrieval |
| LOCA-bench | 2026 | arXiv | Agent context rot benchmark |
| LoCoBench | 2025 | arXiv | Agent coding at 10K–1M tokens |
| AgentLongBench | 2026 | arXiv | Agent rollouts at 32K–4M tokens |
| WebAgent Long-Context | 2025 | arXiv | Multi-provider agent success rate |
| Context Rot (Chroma) | 2025 | Industry | 18-model provider comparison |
| BABILong | 2024 | NeurIPS | 10M-token multi-step reasoning |
| ∞Bench | 2024 | ACL | 100K+ token benchmark |
| LongBench | 2023 | ACL | Standard long-context benchmark |
| L-Eval | 2024 | ACL | Standardized evaluation suite |
| Gemini 1.5 | 2024 | Technical | 1M-token provider baseline |
