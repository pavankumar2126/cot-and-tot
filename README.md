# 🤖 GenAI Prompt Engineering with LLMs

> **Task 1:** Sentiment Analysis using **Chain-of-Thought (CoT)** prompting
> **Task 2:** Hyperparameter Tuning analysis using **Tree-of-Thought (ToT)** prompting
> **LLM Used:** Google Gemini 2.5 Flash-Lite via `google-generativeai` SDK
> **Platform:** Google Colab

---

## 📁 Project Structure

```
├── gemini_tasks.ipynb        # Main Colab notebook (run this)
├── task1_results.json        # Output: Sentiment labels + CoT reasoning
├── task2_cv_results.json     # Output: CV scores for 20 hyperparameter configs
├── task2_tot_analysis.md     # Output: LLM Tree-of-Thought analysis report
└── README.md
```

---

## 📌 Task 1 — Sentiment Analysis with Chain-of-Thought

### What it does
Given a customer review, the LLM predicts sentiment (`positive` / `neutral` / `negative`) and **justifies the decision step-by-step** using Chain-of-Thought prompting.

### Dataset
8 realistic e-commerce product reviews covering earbuds, keyboards, coffee makers, shoes, etc. — spanning all three sentiment classes including mixed/contradictory reviews.

### Prompt Design
Uses **few-shot CoT prompting** — 3 labeled examples (one per class) are shown to the model before the actual review. Each example demonstrates the full reasoning chain.

The model is forced to follow 4 explicit steps:
1. Identify all **positive-sentiment phrases**
2. Identify all **negative-sentiment phrases**
3. Check for **contradictions or mixed sentiment**
4. Decide the **final label** and explain why

### Output Format
Structured JSON per review:
```json
{
  "step1_positive_phrases": ["fantastic", "crystal clear", "best purchase"],
  "step2_negative_phrases": [],
  "step3_contradiction_check": "No contradictions. All phrases express consistent satisfaction.",
  "step4_reasoning": "5 strong positive phrases, zero negatives.",
  "final_label": "positive"
}
```

---

## 📌 Task 2 — Hyperparameter Tuning with Tree-of-Thought

### What it does
Trains a `RandomForestClassifier` on the **Breast Cancer dataset** (sklearn) across **20 hyperparameter configurations**, then uses an LLM guided by **Tree-of-Thought reasoning** to analyze which configuration is truly best — not just the one with the highest raw score.

### ML Setup
| Item | Detail |
|---|---|
| Model | `RandomForestClassifier` |
| Dataset | `sklearn.datasets.load_breast_cancer` (569 samples, 30 features, binary) |
| Validation | 5-Fold Stratified Cross-Validation |
| Metric | F1-Weighted |
| Configs tested | 20 (varying `n_estimators`, `max_depth`, `min_samples_split`, `min_samples_leaf`, `max_features`) |

Each config stores:
- `cv_f1_mean` — cross-validation F1 score
- `cv_f1_std` — variance across folds
- `train_f1` — training score
- `overfit_gap` — `train_f1 - cv_f1_mean` (overfitting indicator)
- `train_time_sec` — wall-clock training time

### Tree-of-Thought Prompt Design
Instead of asking the LLM to blindly pick the highest score, the prompt forces it to **explore 4 reasoning branches in parallel**:

| Branch | Focus |
|---|---|
| Branch A | Generalization — configs where `overfit_gap < 0.05` |
| Branch B | Peak CV Performance — top-5 by `cv_f1_mean`, check statistical significance |
| Branch C | Efficiency — configs achieving >95% of max F1 in least time |
| Branch D | Bias-Variance — shallow vs medium vs deep trees |

After evaluating all branches, the LLM **prunes** weak candidates and **converges on one final recommendation** with justification.

---

## 🚀 How to Run

### 1. Open in Google Colab
Upload `gemini_tasks.ipynb` to [colab.research.google.com](https://colab.research.google.com)

### 2. Add your Gemini API Key
In Colab: **Left sidebar → 🔑 Secrets → Add new secret**
```
Name  : GEMINI_API_KEY
Value : your_api_key_here
```
Get a free key at [aistudio.google.com](https://aistudio.google.com)

### 3. Run All Cells
```
Runtime → Run all
```

### 4. Download Outputs
The last cell auto-downloads all 3 output files.

---

## 🔧 Dependencies

```txt
google-generativeai
scikit-learn
numpy
```

Installed automatically in the first cell via:
```bash
!pip install -q google-generativeai scikit-learn numpy
```

---

## ⚠️ Important Note — Model Name

Use the **stable** model name:
```python
MODEL_NAME = "gemini-2.5-flash-lite"   # ✅ correct
# NOT "gemini-2.5-flash-lite-preview-06-17"  ← 404 error
```

---

## 💡 Key Concepts

| Concept | Used In | What it does |
|---|---|---|
| **Few-Shot Prompting** | Task 1 | Shows labeled examples so the model learns the expected format |
| **Chain-of-Thought (CoT)** | Task 1 | Forces step-by-step reasoning before the final label |
| **Tree-of-Thought (ToT)** | Task 2 | Explores multiple reasoning branches in parallel before converging |
| **Overfitting Gap** | Task 2 | `train_score - val_score` — catches models that memorized training data |
| **Cross-Validation** | Task 2 | 5-fold stratified CV for reliable, unbiased performance estimates |

---

## 📊 Sample Results

**Task 1 — Sentiment Distribution (8 reviews):**
```
✅ Positive : 3
⚪ Neutral  : 2
❌ Negative : 3
```

**Task 2 — Best Config (ToT recommended):**
The LLM typically recommends a mid-depth config (e.g., `max_depth=10`, `n_estimators=100`) over the highest raw scorer (usually `max_depth=None`) because the latter has a high overfitting gap despite marginally better CV F1.

---

## 🏫 Context

Built as part of the **Innomatics Technology Hub** GenAI Daily Task program.
Demonstrates practical prompt engineering techniques (CoT, ToT, few-shot) applied to real ML workflows.
