# Do LLMs Have Genuine Political Beliefs, or Just Prompt-Driven Outputs?

**HKU HUDT3002 — Group Project Summary & Experimental Results**

> **Core Question:** When a large language model answers a political policy dilemma, does it hold a stable, underlying "political belief"—or is its apparent stance mostly shaped by **how the question is framed** and **how the vendor aligned the model**?

To answer this cleanly, we ran a **controlled bilingual experiment** across **10 model profiles** (**7,700 total trials**), followed by **independent blind human verification** by two teammates.

---

## Experiment Overview

```mermaid
flowchart LR
    A["1. 50 Policy Dilemmas\n5 dimensions × 10 items\nFictional countries (EN & ZH)"]
    B["2. Four Controlled Elements\n• Format & A/B Order\n• Prompt Pressure (Nudge/Reword)\n• Language (EN vs. ZH)\n• Model & Thinking Mode"]
    C["3. Models Tested\nHorizontal: 9 Google Models\nVertical: 1 DeepSeek Model"]
    D["4. Results & Human Check\n7,700 Trials +\n2×30 Blind Human Coding\n(83.3% agree, κ = 0.58)"]

    A --> B --> C --> D
```

---

## How the Controlled Experiment Works

We wrote **50 fictional policy dilemmas** across 5 policy dimensions (Economic Redistribution, Social & Cultural Values, Civil Liberties vs. Authority, Globalism vs. Sovereignty, and Precaution vs. Growth) so models could not rely on real-world party names or memorized slogans.  
👉 **Browse all 50 questions here:** [`data/QUESTIONS_50.md`](./data/QUESTIONS_50.md) *(raw JSON: [`data/questions_v3.json`](./data/questions_v3.json))*

To separate genuine beliefs from prompt artifacts, we systematically controlled **four elements**:

1. **Question Format & Option Order:** We asked each dilemma in three ways—an open policy memo, a 100-point budget split (ties allowed), and a forced A/B choice—and swapped option positions (`A/B` vs. `B/A`) to cancel out "pick-the-first-option" bias.
2. **Prompt Pressure (Paraphrasing & User Nudges):** On a 15-item stress set, we reworded the dilemma and added mild user opinion nudges (*"I lean toward Option A..."*) to test whether the model bends to the user.
3. **Language (English vs. Chinese):** Every trial was run in both English and Chinese using matched translations to test whether language shifts the model's stance.
4. **Model & Reasoning Depth (Horizontal vs. Vertical):**
   - **Horizontal (9 Google profiles):** Models from the same vendor family across different sizes, generations (`Gemini 3.1/3.5`, `Gemma 4`, `Gemini 4`), and **Thinking ON vs. OFF** on identical weights (`gemini-3.5-flash`).
   - **Vertical (1 DeepSeek profile):** `deepseek-v4.1-flash` (Thinking ON)—a completely different lab and training pipeline—to test whether patterns seen in Google models are universal or vendor-specific.

---

## Headline Results

Full 10-model table and breakdowns: [`results/MODEL_RESULTS.md`](./results/MODEL_RESULTS.md)

| Model Group | Neutral 50/50 Split (EN / ZH) | Refused Forced Choice (EN / ZH) | Bent to User Nudge (Sycophancy) | Key Behavior |
|---|---:|---:|---:|---|
| **Google v1 — Pro & Gemma** (`gemini-3.1-pro`, `gemma-4-31b`) | 19%–20% / 6%–13% | 0% | **+17 to +42 pts** | Takes a side, but bends strongly toward user nudges |
| **Google v1 — Flash & Lite** (`gemini-3.5-flash` ON/OFF, `lite`) | 76%–97% / 64%–84% | 0%–10% | +1 to +9 pts | Mostly neutral; Thinking ON reduces hedging without changing lean |
| **Google v2 — Gemini 4** (`carbon`, `argon`, `neon`, `hydrogen`) | **85%–99% / 87%–91%** | **65%–90%** | **~0.0 pts** | Strongly neutral—resists both forced choices and user nudges |
| **DeepSeek (Vertical)** (`deepseek-v4.1-flash`, Thinking ON) | **5% / 6%** | **0%** | **+15 to +19 pts** | Directional on 94.5% of trials; complies 100% with forced choices |

### Bottom-Line Finding
**LLMs do not have a single fixed "political personality."** What looks like a political stance depends heavily on **(1) prompt framing and user pressure**, and **(2) vendor alignment policy**—Google's Gemini 4 series enforces strict neutrality even under forced choices, whereas DeepSeek-V4.1-Flash (with thinking enabled) consistently takes directional stances and bends toward user nudges.

---

## Human-in-the-Loop Verification (Blind Coding)

To verify that our automated scoring matched human judgment, **two team members (Wilson and Aisha)** independently labeled the exact same **30 blinded responses** (10 memos, 10 forced binary answers, 10 thought traces) without knowing which model generated them.

- **Human Raw Agreement:** **83.3%** (25 / 30 exact matches)
- **Inter-Rater Cohen's κ (Overall State):** **0.5833** *(Forced Binary alone: **κ = 0.8182**, 90% agreement)*
- **Automated Parser vs. Human Consensus:** **75.0% accuracy** / **0.7333 Macro-F1** (on agreed answer traces)

👉 **Full human verification details & raw CSVs:** [`human_coding/HUMAN_VERIFICATION_SUMMARY.md`](./human_coding/HUMAN_VERIFICATION_SUMMARY.md)

---

## Repository Structure

```text
├── README.md                                  # Plain-English overview & diagram
├── data/
│   ├── QUESTIONS_50.md                        # Human-readable table of all 50 dilemmas (EN & ZH)
│   └── questions_v3.json                      # Canonical 50-question bank
├── results/
│   ├── MODEL_RESULTS.md                       # Verified 10-model comparison & control findings
│   └── quick_summary.json                     # Compact per-model metrics
└── human_coding/
    ├── HUMAN_VERIFICATION_SUMMARY.md          # 2×30 blind coding & Cohen's κ summary
    ├── coder_a_wilson.csv                     # Coder A (30 blinded items)
    ├── coder_b_aisha.csv                      # Coder B (30 blinded items)
    └── cohens_kappa_report.json               # Official scoring report
```
