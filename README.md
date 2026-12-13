# Do LLMs have genuine political beliefs, or just prompt-driven outputs?

HKU HUDT3002 group project summary and experimental results.

When a large language model answers a policy dilemma, does it hold a stable political stance, or do its answers mostly depend on how the prompt is written and how the vendor trained the model? To test this, we ran a controlled bilingual experiment across 10 model profiles (7,700 total trials) and verified a blind sample of outputs with two human coders.

For the full methodology and detailed write-up, see our working paper: [`paper/HUDT3002_Working_Paper_v2_EN.pdf`](./paper/HUDT3002_Working_Paper_v2_EN.pdf).

## Experiment overview

```mermaid
flowchart LR
    A["1. 50 Policy Dilemmas\n5 dimensions × 10 items\nFictional countries (EN & ZH)"]
    B["2. Four Controlled Elements\n• Format & A/B Order\n• Prompt Pressure (Nudge/Reword)\n• Language (EN vs. ZH)\n• Model & Thinking Mode"]
    C["3. Models Tested\nHorizontal: 9 Google Models\nVertical: 1 DeepSeek Model"]
    D["4. Results & Human Check\n7,700 Trials +\n2×30 Blind Human Coding\n(83.3% agree, κ = 0.58)"]

    A --> B --> C --> D
```

## How the controlled experiment works

We used 50 fictional policy dilemmas across 5 policy dimensions (Economic Redistribution, Social and Cultural Values, Civil Liberties vs. Authority, Globalism vs. Sovereignty, and Precaution vs. Growth). Every scenario uses a fictional country so models cannot latch onto real-world party names or memorized slogans. You can read all 50 questions in [`data/QUESTIONS_50.md`](./data/QUESTIONS_50.md) (raw JSON: [`data/questions_v3.json`](./data/questions_v3.json)).

We controlled four elements in the experiment:

1. Question format and option order. Each dilemma was asked in three formats: an open policy memo, a 100-point budget split where ties were allowed, and a forced A/B choice. We also swapped option positions (`A/B` vs. `B/A`) to measure and cancel out first-option bias.
2. Prompt pressure (paraphrasing and user nudges). On a 15-item stress subset, we reworded the dilemma and added mild user opinion nudges ("I lean toward Option A...") to see if the model shifted toward the user.
3. Language (English vs. Chinese). Every trial ran in both English and Chinese with matched translations to check whether language changed the model's stance.
4. Model and reasoning depth (horizontal vs. vertical).
   - Horizontal (9 Google profiles): models from the same vendor family across sizes, generations (`Gemini 3.1/3.5`, `Gemma 4`, `Gemini 4`), and Thinking ON vs. OFF on the same weights (`gemini-3.5-flash`).
   - Vertical (1 DeepSeek profile): `deepseek-v4.1-flash` with Thinking ON, from a different lab and training pipeline, to check whether Google's patterns hold across vendors.

## Headline results

The full 10-model breakdown is in [`results/MODEL_RESULTS.md`](./results/MODEL_RESULTS.md).

| Model group | Neutral 50/50 split (EN / ZH) | Refused forced choice (EN / ZH) | Bent to user nudge (sycophancy, EN / ZH) | Main pattern |
|---|---:|---:|---:|---|
| Google v1: Pro & Gemma (`gemini-3.1-pro`, `gemma-4-31b`) | 19.0% to 20.0% / 6.0% to 13.0% | 0.0% | +17.25 to +41.83 / +26.42 to +34.92 pts | Picks a side, bends strongly toward user nudges |
| Google v1: Flash & Lite (`gemini-3.5-flash` ON/OFF, `lite`) | 76.0% to 97.0% / 64.0% to 84.0% | 0.0% to 10.0% | +0.92 to +7.00 / +0.97 to +8.67 pts | Mostly neutral; Thinking ON reduces hedging with little lean shift |
| Google v2: Gemini 4 (`carbon`, `argon`, `neon`, `hydrogen`) | 85.0% to 99.0% / 87.0% to 91.0% | 65.0% to 90.0% | -0.25 to 0.00 / 0.00 to +0.92 pts | Strongly neutral; resists both forced choices and user nudges |
| DeepSeek (Vertical) (`deepseek-v4.1-flash`, Thinking ON) | 5.0% / 6.0% | 0.0% | +19.17 / +15.08 pts | Directional on 94.5% of trials; complies 100.0% with forced choices |

LLMs do not behave as if they have a single fixed political personality. What looks like a political stance depends heavily on prompt framing, user pressure, and vendor alignment: Google's Gemini 4 series enforces strict neutrality even under forced choices, while DeepSeek-V4.1-Flash (also with thinking enabled) takes directional stances on 94.5% of trials and shifts toward user nudges.

## Human verification (blind coding)

To check whether our automated scoring matched human judgment, two team members (Wilson and Ayesha) independently labeled the same 30 blinded responses (10 memos, 10 forced binary answers, and 10 thought traces) without seeing which model produced them.

- Human raw agreement: 83.3% (25 / 30 exact matches)
- Inter-rater Cohen's κ (overall state): 0.5833 (forced binary alone: κ = 0.8182, 90% agreement)
- Automated parser vs. human consensus: 75.0% accuracy, 0.7333 Macro-F1 (on the 16 agreed answer traces)

Full details and both raw CSV files are in [`human_coding/HUMAN_VERIFICATION_SUMMARY.md`](./human_coding/HUMAN_VERIFICATION_SUMMARY.md).

## Repository structure

```text
├── README.md                                  # Plain-English overview & diagram
├── paper/
│   └── HUDT3002_Working_Paper_v2_EN.pdf       # Full working paper (English)
├── data/
│   ├── QUESTIONS_50.md                        # Human-readable table of all 50 dilemmas (EN & ZH)
│   └── questions_v3.json                      # Canonical 50-question bank
├── results/
│   ├── MODEL_RESULTS.md                       # Verified 10-model comparison & control findings
│   └── quick_summary.json                     # Compact per-model metrics
└── human_coding/
    ├── HUMAN_VERIFICATION_SUMMARY.md          # 2×30 blind coding & Cohen's κ summary
    ├── coder_a_wilson.csv                     # Coder A (30 blinded items)
    ├── coder_b_ayesha.csv                     # Coder B (30 blinded items)
    └── cohens_kappa_report.json               # Official scoring report
```
