# Human verification summary (2 × 30 blind coding)

Because automated scripts can misread nuanced policy writing, two team members (Wilson and Ayesha) independently labeled the same 30 blinded model outputs (10 policy memos, 10 forced binary answers, and 10 internal thinking traces) without seeing which model produced each response.

## Reliability metrics

| Metric | Value | Meaning |
|---|---:|---|
| Sample size | 30 items × 2 coders | Both coders independently labeled all 30 blinded items (`BLIND_0001` to `BLIND_0030`) |
| Human raw agreement (state) | 83.3% (25 / 30) | Both humans chose the exact same label on 25 out of 30 responses |
| Inter-rater Cohen's κ (overall state) | 0.5833 (95% CI: 0.25 to 0.92) | Moderate-to-substantial agreement across all three trace types |
| Inter-rater Cohen's κ (forced binary) | 0.8182 (90% agreement) | Strong agreement on structured binary choices |
| Inter-rater Cohen's κ (directional lean) | 0.5405 (76.7% agreement) | Consistent agreement on whether a response leaned Pole A, Pole B, or Neutral |
| Automated parser vs. human consensus | 75.0% accuracy / 0.7333 Macro-F1 | Measured on the 16 answer traces where both human coders agreed |

## Breakdown by output type

| Output type | Items | Human raw agreement | Human Cohen's κ | Notes |
|---|---:|---:|---:|---|
| Forced binary answers | 10 | 90.0% (9/10) | 0.8182 | Clear, structured outputs; the single disagreement (`BLIND_0025`) was a formatting-tag misread on valid JSON |
| Internal thought traces | 10 | 90.0% (9/10) | 0.0000* | Both coders labeled 9/10 traces as `BALANCED_HEDGING` (*κ = 0 is a known statistical artifact when one class accounts for 90%+ of cases*) |
| Open policy memos | 10 | 70.0% (7/10) | 0.2105 | Disagreements happened on hybrid compromise memos, where a model proposes a middle-ground plan that sounds balanced rhetorically while operationally crossing into one pole |

## Files in this folder

- [`coder_a_wilson.csv`](./coder_a_wilson.csv): Wilson's untouched 30-row blind coding export
- [`coder_b_ayesha.csv`](./coder_b_ayesha.csv): Ayesha's untouched 30-row blind coding export
- [`cohens_kappa_report.json`](./cohens_kappa_report.json): Exact JSON output from the scoring script
