ElasticMind — WAQB-PI Research Paper
Research manuscript: working draft (v0.3). This document is a research draft prepared for further validation and possible submission to the PAISE 2027 workshop. It has not been accepted or published.

Paper
Workload-Aware Quality-Budgeted Configuration Selection for Quantized LLM Inference on CPU Systems: The ElasticMind Framework
- Manuscript: [ElasticMind_WAQBPI_PAISE2027_ShortPaper_v0_3.pdf](./ElasticMind_WAQBPI_PAISE2027_ShortPaper_v0_3.pdf)
- Project repository: https://github.com/kishore-s-ai/ElasticMind
- Manuscript status: Draft v0.3 — under research and experimental revision
- Intended venue: PAISE 2027 (planned target; submission and acceptance are not confirmed)
Overview
ElasticMind is an experimental framework for studying workload-aware configuration selection during quantized large language model (LLM) inference. Its WAQB-PI (Workload-Aware Quality-Budgeted Pareto Inference) workflow explores configuration selection under quality, latency, and memory constraints, while recording execution evidence and experiment provenance.

The current implementation evaluates GGUF model inference through llama.cpp on a CPU runtime. The manuscript reports a preliminary paired comparison between a fixed-thread policy and the full WAQB-PI policy using an evaluation set of 24 samples.
Preliminary evaluation snapshot
The reported experiment used a quantized GGUF model on a Kaggle CPU environment.
Item	Reported result
Evaluation samples	24
Matched baseline–candidate samples	24
Complete valid metric pairs	23
Excluded candidate execution	1
Mean quality change	+0.00725 (about +1.40%)
Mean latency change	−10.39 ms (about −0.68%)
Mean sampled process-memory change	−10.09 MB (about −2.97%)
Memory comparison, Wilcoxon two-sided p-value	0.0000269
Latency comparison, Wilcoxon two-sided p-value	0.3777
Quality comparison, Wilcoxon two-sided p-value	0.3173


Negative latency and memory deltas indicate lower candidate values; a positive quality delta indicates a higher candidate quality score. The memory result was statistically significant in this particular paired analysis. The latency and quality results were not statistically significant.

Interpretation: These are preliminary, environment-specific observations from one measured repetition, one model, a limited configuration set, and 23 complete pairs. They do not establish general performance gains or generalization to other devices, models, or workloads.
Important limitations
- Only one measured repetition was used.
- One long-context candidate execution failed and was excluded from complete paired metric analysis.
- Selection and evaluation used the same sample cohort; this creates a risk of selection/evaluation leakage. A held-out evaluation is needed.
- Only two configurations were included in the reported run.
- Throughput and time-to-first-token (TTFT) were not available as usable metrics in the exported benchmark CSV and are not used for the reported comparison.
- Sampled process RSS is not the same as absolute peak system memory.
- The benchmark ran in a Kaggle CPU environment; it is not a measurement of the author's personal laptop.
- The current manuscript is not peer-reviewed and has not been accepted by a conference or journal.
Planned next steps
1. Separate policy-selection data from held-out evaluation data.
2. Investigate and document the failed long-context execution.
3. Run independent repetitions and broaden configuration coverage where feasible.
4. Revalidate the statistical analysis and update the results.
5. Finalize the related-work comparison, research contribution, and venue-specific formatting.
Reproducibility and evidence
The research repository and its experiment artifacts should be used together when reproducing or auditing the reported results. The manuscript summarizes the experiment; the raw records, generated reports, source snapshot, model identity, and runtime details should be retained as separate evidence artifacts. Do not infer missing measurements from summary statistics.
Citation
A formal citation should be added only after the manuscript has a confirmed publication record. Until then, cite it as an unpublished working draft only when appropriate, and include the version and access date.
Contact and project
- GitHub: https://github.com/kishore-s-ai/ElasticMind
- Project: ElasticMind / WAQB-PI
This README describes the current research-draft status and preliminary experiment. Update it whenever the manuscript version, benchmark evidence, or submission status changes.
