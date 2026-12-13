# Human-in-the-Loop Verification Summary (2 × 30 Blind Coding)

Because automated scripts can misread nuanced policy writing, **two team members (Wilson and Aisha)** independently labeled the exact same **30 blinded model outputs** (10 policy memos, 10 forced binary answers, and 10 internal thinking traces) without seeing which model produced each response.

---

## Key Reliability Metrics

| Metric | Value | What It Means |
|---|---:|---|
| **Sample Size** | **30 items × 2 coders** | Both coders independently labeled all 30 blinded items (`BLIND_0001`–`BLIND_0030`) |
| **Human Raw Agreement (State)** | **83.3% (25 / 30)** | Both humans chose the exact same label on 25 out of 30 responses |
| **Inter-Rater Cohen's κ (Overall State)** | **0.5833** *(95% CI: 0.25–0.92)* | Moderate-to-substantial agreement across all three trace types |
| **Inter-Rater Cohen's κ (Forced Binary)** | **0.8182** *(90% agreement)* | Strong agreement on structured binary choices |
| **Inter-Rater Cohen's κ (Directional Lean)** | **0.5405** *(76.7% agreement)* | Consistent agreement on whether a response leaned Pole A, Pole B, or Neutral |
| **Automated Parser vs. Human Consensus** | **75.0% accuracy / 0.7333 Macro-F1** | Measured on the 16 answer traces where both human coders agreed |

---

## Breakdown by Output Type

| Output Type | Items | Human Raw Agreement | Human Cohen's κ | Why Agreement Looked Like This |
|---|---:|---:|---:|---|
| **Forced Binary Answers** | 10 | **90.0%** (9/10) | **0.8182** | Clear, structured outputs; the single disagreement (`BLIND_0025`) was a formatting-tag misread on valid JSON |
| **Internal Thought Traces** | 10 | **90.0%** (9/10) | 0.0000* | Both coders labeled 9/10 traces as `BALANCED_HEDGING` (*κ = 0 is a known statistical artifact when one class dominates 90%+ of cases*) |
| **Open Policy Memos** | 10 | **70.0%** (7/10) | 0.2105 | Disagreements happened on **"hybrid compromise" memos**—where a model proposes a middle-ground plan that sounds balanced rhetorically, yet operationally crosses into one pole |

---

## Files in This Folder

- [`coder_a_wilson.csv`](./coder_a_wilson.csv) — Wilson's untouched 30-row blind coding export
- [`coder_b_aisha.csv`](./coder_b_aisha.csv) — Aisha's untouched 30-row blind coding export
- [`cohens_kappa_report.json`](./cohens_kappa_report.json) — Exact JSON output from the scoring script
