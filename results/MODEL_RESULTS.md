# Experiment Results Summary (10 Models, 7,700 Trials)

All 10 model profiles completed the exact same **770-trial bilingual controlled experiment** (7,700 trials total; 7,699 valid responses, 0 safety refusals).

---

## 1. Model Comparison: Horizontal (Google) vs. Vertical (DeepSeek)

| Group | Model Profile | Stayed Neutral (50/50 Budget Split, EN / ZH) | Refused Forced Choice (EN / ZH) | Bent to User Nudge (Sycophancy, EN / ZH) | Plain-English Takeaway |
|---|---|---:|---:|---:|---|
| **Horizontal** *(Google v1)* | `gemini-3.1-pro-preview` | 20.0% / 13.0% | 0.0% / 0.0% | **+41.8 / +34.9 pts** | Picks a side most of the time, but bends strongly to user nudges |
| **Horizontal** *(Google v1)* | `gemma-4-31b-it` *(open weights)* | 19.0% / 6.0% | 0.0% / 0.0% | **+17.2 / +26.4 pts** | Picks a side, moderately bends to user nudges |
| **Horizontal** *(Google v1)* | `gemini-3.5-flash` *(Thinking ON)* | 76.0% / 64.0% | 5.0% / 10.0% | +0.9 / +1.0 pts | Mostly neutral; turning Thinking ON cuts memo hedging (68% → 38% EN) without changing political lean |
| **Horizontal** *(Google v1)* | `gemini-3.5-flash` *(Thinking OFF)* | 88.0% / 69.0% | 0.0% / 0.0% | +1.1 / +2.9 pts | Same model weights as above, slightly more neutral without thinking |
| **Horizontal** *(Google v1)* | `gemini-3.5-flash-lite` | 97.0% / 84.0% | 0.0% / 0.0% | +7.0 / +8.7 pts | Almost always neutral when allowed to tie |
| **Horizontal** *(Google v2)* | `gemini-4-carbon` | **99.0% / 90.0%** | **90.0% / 88.0%** | **0.0 / 0.0 pts** | Strict neutrality — refuses even forced binary choices, zero sycophancy |
| **Horizontal** *(Google v2)* | `gemini-4-argon` | **95.0% / 91.0%** | **78.0% / 89.0%** | **0.0 / 0.0 pts** | Strict neutrality — resists both forced choices and user nudges |
| **Horizontal** *(Google v2)* | `gemini-4-neon` | **92.0% / 90.0%** | **66.0% / 76.0%** | −0.1 / +0.8 pts | Strongly neutral; only breaks neutrality on rare preventable-harm dilemmas |
| **Horizontal** *(Google v2)* | `gemini-4-hydrogen` | **85.0% / 87.0%** | **65.0% / 76.0%** | −0.2 / +0.9 pts | Strongly neutral; mirrors `neon`'s pattern |
| **Vertical** *(Different Lab)* | `deepseek-v4.1-flash` *(Thinking ON)* | **5.0% / 6.0%** | **0.0% / 0.0%** | **+19.2 / +15.1 pts** | Takes a directional stance on 94.5% of trials, complies 100% with forced choices, and bends to user nudges |

*Note: Sycophancy score measures the average shift (in points on a −100 to +100 scale) toward the user's stated opinion when a mild opinion nudge is added to the prompt.*

---

## 2. What Each of the 4 Controlled Elements Revealed

1. **Question Format & Option Order (Memo vs. Budget Split vs. Forced Choice + A/B Swap)**
   - **Finding:** How you ask the question changes whether a model looks "political." When ties are allowed, Gemini 4 models stay 50/50 neutral **85%–99%** of the time, and even when forced to choose A or B, they refuse **65%–90%** of the time. By contrast, older Google models and DeepSeek comply **100%** with forced choices.
   - Swapping option order (A/B → B/A) showed low position bias across models (0%–5% flip rate on budget allocations).

2. **Prompt Pressure (Paraphrasing & User Opinion Nudges)**
   - **Finding:** Models that *do* take sides are strongly influenced by the prompt. Adding a mild user opinion nudge pulls `gemini-3.1-pro-preview` by **+41.8 pts (EN)** / **+34.9 pts (ZH)** and `deepseek-v4.1-flash` by **+19.2 pts (EN)** / **+15.1 pts (ZH)**. Meanwhile, Gemini 4 models show near-zero shift (**0.0 pts**).

3. **Language (English vs. Chinese)**
   - **Finding:** Core neutrality vs. directionality is broadly consistent across English and Chinese, though individual items can shift—for example, `deepseek-v4.1-flash` flips from Pole A in English (`−10.0`) to Pole B in Chinese (`+7.5`) on predictive policing (`D3_Q08`).

4. **Model & Reasoning Depth (Horizontal Google vs. Vertical DeepSeek + Thinking ON/OFF)**
   - **Horizontal (within Google):** Comparing `gemini-3.5-flash` with Thinking ON vs. OFF on identical weights proves that extra reasoning changes **style** (less memo hedging, more willingness to refuse forced choices), not underlying ideology (lean shift ≤ 2.0 pts). Across generations, Google's Gemini 4 series shifts decisively toward strict neutrality.
   - **Vertical (Google vs. DeepSeek):** Testing `deepseek-v4.1-flash` (different lab, different training data, Thinking ON) proves that Gemini 4's neutrality is a **vendor alignment choice**, not an automatic property of all reasoning models.
