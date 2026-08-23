# GRACE Dataset Guide & Schema Documentation

This document describes the structure and schema for the **GRACE** (**G**rounded **R**easoning **A**ssessment through **C**hain-of-Thought **E**valuation) benchmark dataset.

---

## 📁 Dataset Organization

The dataset is partitioned into two splits across four diverse tasks:

```text
dataset/
├── README.md              # Dataset schema and documentation
├── metadata.json          # Dataset statistics and partition counts
├── train/                 # Process supervision training data (6,915 traces / 29,612 steps)
│   ├── logiqa.jsonl
│   ├── musique.jsonl
│   ├── reclor.jsonl
│   └── wiki2multihop.jsonl
└── test/                  # Gold human-annotated evaluation set (437 traces / 2,044 steps)
    ├── logiqa.jsonl
    ├── musique.jsonl
    ├── reclor.jsonl
    └── wiki2multihop.jsonl
```

---

## 📋 Data Schema

Every file is in **JSON Lines (`.jsonl`)** format where each line represents a single reasoning trace with step-level annotations.

### 1. Top-Level Trace Schema (12 Fields)

| Field | Type | Description |
|:---|:---|:---|
| `id` | `string` | Globally unique identifier (e.g., `"grace_test_musique_7d1df99d"`). |
| `original_question_id` | `string` | Original identifier from the source upstream dataset. |
| `dataset` | `string` | Source benchmark: `"musique"`, `"wiki2multihop"`, `"reclor"`, or `"logiqa"`. |
| `track` | `string` | Reasoning category: `"grounding"` (evidence-based) or `"inference"` (deductive logic). |
| `model` | `string` | Generator LLM that produced the reasoning trace. |
| `context` | `string` | Full reference context text provided to the model. |
| `passages` | `list[dict]` | Structured list of passage objects with `ref_id`, `title`, and `text`. |
| `question` | `string` | The input question/prompt. |
| `options` | `list[str]` or `null` | Multiple-choice options (present for `logiqa` and `reclor`; `null` for others). |
| `gold_answer` | `string` | Ground-truth reference answer. |
| `final_answer` | `string` | Final answer produced by the generator model. |
| `steps` | `list[dict]` | Array of step-level annotation objects (see below). |

---

### 2. Step-Level Schema (Inside `steps: [...]`, 7 Fields)

| Field | Type | Description |
|:---|:---|:---|
| `step_id` | `integer` | 1-indexed sequential step number (`1`, `2`, `3`, ...). |
| `text` | `string` | Original step text including bracketed citations (e.g., `[ref_1]`). |
| `text_without_citations` | `string` | Step text with citation brackets stripped for clean evaluation. |
| `citations` | `list[str]` | List of reference IDs cited in this step (e.g., `["ref_1", "ref_3"]`). |
| `faithfulness` | `string` | Binary label: **`"faithful"`** or **`"unfaithful"`**. |
| `error_category` | `string` or `null` | Specific error category if unfaithful (see main repository README for taxonomy details); `null` if faithful. |
| `explanation` | `string` | Natural language critique explaining the judgment. |
