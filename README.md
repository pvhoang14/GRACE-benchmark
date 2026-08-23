# GRACE: Step-Level Benchmark for Faithful Reasoning over Context

<div align="center">

[![Paper](https://img.shields.io/badge/EMNLP%202026-Main%20Conference-blue.svg)](https://arxiv.org/abs/2606.16151)
[![arXiv](https://img.shields.io/badge/arXiv-2606.16151-b31b1b.svg)](https://arxiv.org/abs/2606.16151)
[![Dataset](https://img.shields.io/badge/Benchmark-GRACE-green.svg)](https://github.com/pvhoang14/GRACE-benchmark)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**[Hoang Pham](https://pvhoang14.github.io/)**$^1$, **Dong Le**$^1$, **Anh Tuan Luu**$^{1,2*}$  
$^1$*Nanyang Technological University* &nbsp;|&nbsp; $^2$*VinUniversity*  
`{pham0100, leducdong001, anhtuan.luu}@ntu.edu.sg`

</div>

---

## 📌 News
- **[2026]**: 🎉 **GRACE** has been accepted to the **EMNLP 2026 Main Conference**!
- **[2026]**: 📄 Preprint is available on arXiv: [https://arxiv.org/abs/2606.16151](https://arxiv.org/abs/2606.16151).

---

## 📖 Overview

While Chain-of-Thought (CoT) prompting produces reasoning traces that appear transparent, individual reasoning steps can silently deviate from the source evidence, even when the final answer is correct. Existing evaluation frameworks detect hallucinations at the whole-response level but treat the reasoning chain as a black box, failing to pinpoint **where** the failure occurs or **what type** of error was made.

**GRACE** (**G**rounded **R**easoning **A**ssessment through **C**hain-of-Thought **E**valuation) is a human-annotated step-level faithfulness benchmark designed to **evaluate how effectively LLM verifiers, critics, and Process Reward Models (PRMs) detect and diagnose unfaithful reasoning steps** over context. It is equipped with an empirically discovered, data-driven error taxonomy spanning both deductive reasoning failures and factual grounding errors.

<div align="center">
  <img src="assets/pipeline.png" alt="GRACE Construction Pipeline" width="90%"/>
  <p><em>Figure 1: Overview of the GRACE benchmark construction pipeline.</em></p>
</div>

### Key Features
- **Step-Level Annotations**: Evaluates reasoning step-by-step with a binary faithfulness label, fine-grained error category, and natural language explanations.
- **Two-Track Error Taxonomy**: Empirically derived via unsupervised clustering over tens of thousands of critiques:
  - **GRACE-Grounding** (Evidence-grounded tasks: *MuSiQue*, *2WikiMHQA*)
  - **GRACE-Inference** (Deductive reasoning tasks: *ReClor*, *LogiQA*)
- **Challenging Evaluation Set**: Rigorously annotated by human experts on difficult disagreement cases across 10 LLM families.
- **Process Supervision & RL**: Demonstrates that step-level context faithfulness signals enhance process reward models (PRMs) during reinforcement learning (GRPO).

---

## 🏷️ Error Taxonomy

| Track | Error Category | Description |
|:---|:---|:---|
| **GRACE-Grounding** | **Groundedness Violation** | Makes a claim not supported by references (fabrication, external knowledge injection). |
| | **Contradiction** | Directly opposes an explicit statement in the context (negations, numeric mismatch). |
| | **Confusion** | Attributes context facts to the wrong entity, swaps attributes, or reverses relationships. |
| | **Evidence Neglect** | Claims information is missing when present, or fails to track narrative state changes. |
| **GRACE-Inference** | **Reversed Reasoning** | Inverts logical or causal relations (e.g., treating sufficient as necessary). |
| | **Wrong Argument Reading** | Misidentifies the argument's premises or claims that the passage does not make. |
| | **Rule Violation** | Violates explicit constraints, conditions, or stated exceptions. |
| | **Overreaching Claim** | Draws conclusions stronger than premises support (e.g., asserting certainty from possibility). |

---

## 📊 Benchmark Summary

| Split | Traces | Steps | Annotation Type |
|:---|:---:|:---:|:---|
| **GRACE-train** | 6,915 | 29,612 | LLM Consensus |
| **GRACE-test** | 437 | 2,044 | Human Annotations |
| **Total** | **7,352** | **31,656** | |

---

## 🚀 Repository Structure

```text
.
├── assets/
│   └── pipeline.png
├── dataset/
│   ├── README.md
│   ├── metadata.json
│   ├── train/
│   └── test/
├── LICENSE
├── README.md
└── .gitignore
```

---

## 📝 Citation

If you find GRACE helpful in your research, please consider citing our work:

```bibtex
@misc{pham2026gracesteplevelbenchmarkfaithful,
      title={GRACE: Step-Level Benchmark for Faithful Reasoning over Context}, 
      author={Hoang Pham and Dong Le and Anh Tuan Luu},
      year={2026},
      eprint={2606.16151},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2606.16151}, 
}
```

