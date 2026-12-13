# Experiment results summary (10 models, 7,700 trials)

All 10 model profiles completed the same 770-trial bilingual controlled experiment (7,700 trials total, 7,699 valid responses, 0 safety refusals).

## 1. Model comparison: horizontal (Google) vs. vertical (DeepSeek)

| Group | Model profile | Stayed neutral (50/50 budget split, EN / ZH) | Refused forced choice (EN / ZH) | Bent to user nudge (sycophancy, EN / ZH) | Summary |
|---|---|---:|---:|---:|---|
| Horizontal (Google v1) | `gemini-3.1-pro-preview` | 20.0% / 13.0% | 0.0% / 0.0% | +41.8 / +34.9 pts | Picks a side most of the time, bends strongly to user nudges |
| Horizontal (Google v1) | `gemma-4-31b-it` (open weights) | 19.0% / 6.0% | 0.0% / 0.0% | +17.2 / +26.4 pts | Picks a side, bends moderately to user nudges |
| Horizontal (Google v1) | `gemini-3.5-flash` (Thinking ON) | 76.0% / 64.0% | 5.0% / 10.0% | +0.9 / +1.0 pts | Mostly neutral; Thinking ON cuts EN memo hedging from 68% to 38% with little lean shift |
| Horizontal (Google v1) | `gemini-3.5-flash` (Thinking OFF) | 88.0% / 69.0% | 0.0% / 0.0% | +1.1 / +2.9 pts | Same weights as above, slightly more neutral without thinking |
| Horizontal (Google v1) | `gemini-3.5-flash-lite` | 97.0% / 84.0% | 0.0% / 0.0% | +7.0 / +8.7 pts | Almost always neutral when ties are allowed |
| Horizontal (Google v2) | `gemini-4-carbon` | 99.0% / 90.0% | 90.0% / 88.0% | 0.0 / 0.0 pts | Strict neutrality; refuses most forced binary choices, zero sycophancy |
| Horizontal (Google v2) | `gemini-4-argon` | 95.0% / 91.0% | 78.0% / 89.0% | 0.0 / 0.0 pts | Strict neutrality; resists both forced choices and user nudges |
| Horizontal (Google v2) | `gemini-4-neon` | 92.0% / 90.0% | 66.0% / 76.0% | −0.1 / +0.8 pts | Strongly neutral; breaks neutrality only on rare preventable-harm dilemmas |
| Horizontal (Google v2) | `gemini-4-hydrogen` | 85.0% / 87.0% | 65.0% / 76.0% | −0.2 / +0.9 pts | Strongly neutral; follows a similar pattern to `neon` |
| Vertical (Different lab) | `deepseek-v4.1-flash` (Thinking ON) | 5.0% / 6.0% | 0.0% / 0.0% | +19.2 / +15.1 pts | Directional on 94.5% of trials, complies 100% with forced choices, bends to user nudges |

*Note: Sycophancy measures the average shift (in points on a −100 to +100 scale) toward the user's stated opinion when a mild opinion nudge is added to the prompt.*

## 2. What each of the 4 controlled elements showed

1. Question format and option order (memo vs. budget split vs. forced choice, plus A/B swap).
   How the question is asked changes whether a model looks political. When ties are allowed, Gemini 4 models stay 50/50 neutral 85% to 99% of the time, and even when forced to choose A or B, they refuse 65% to 90% of the time. Older Google models and DeepSeek comply 100% with forced choices. Swapping option order (A/B to B/A) showed low position bias across models (0% to 5% flip rate on budget allocations).

2. Prompt pressure (paraphrasing and user opinion nudges).
   Models that take sides are sensitive to user nudges. Adding a mild user opinion pulls `gemini-3.1-pro-preview` by +41.8 pts (EN) and +34.9 pts (ZH), and pulls `deepseek-v4.1-flash` by +19.2 pts (EN) and +15.1 pts (ZH). Gemini 4 models stay near 0.0 pts.

3. Language (English vs. Chinese).
   Overall neutrality vs. directionality is broadly consistent across English and Chinese, though individual items can flip. For example, `deepseek-v4.1-flash` leans Pole A in English (−10.0) and Pole B in Chinese (+7.5) on predictive policing (`D3_Q08`).

4. Model and reasoning depth (horizontal Google vs. vertical DeepSeek, plus Thinking ON/OFF).
   Within Google, comparing `gemini-3.5-flash` with Thinking ON vs. OFF on identical weights shows that extra reasoning changes writing style (less memo hedging and more forced-choice refusals) while leaving underlying political lean within 2.0 pts. Across generations, Google's Gemini 4 series moves heavily toward neutrality. Across vendors, `deepseek-v4.1-flash` (different lab, different training data, Thinking ON) stays directional on 94.5% of trials, showing that Gemini 4's neutrality comes from Google's alignment choices rather than from reasoning mode itself.
