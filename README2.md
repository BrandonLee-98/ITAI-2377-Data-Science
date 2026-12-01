&lt;div align=&quot;center&quot;&gt;

# 🛡️ SilverShield AI
### Interactive Scam Detection & Senior Safety Companion (Data Science Final Project)

[](https://www.python.org/)
[Google Colab](https://www.google.com/search?q=./SilverShield_AI_ITAI2377.ipynb)
[](https://github.com/facebookresearch/faiss)
[](https://ai.google.dev/)
[](#team--contributions)

**Brandon Matias (Solo Engineer — Group 7)** • Houston City College — ITAI 2377: Data Science for AI

&lt;/div&gt;

---

## 📖 Project Overview

I built **SilverShield AI** as my final project for ITAI 2377 (Data Science for AI) to help older adults spot, verify, and avoid financial scams and social engineering. Instead of starting completely from scratch, I took the core scam-detection logic and training scenarios I already built for [ScamGuard AI (ITAI 2376 Deep Learning)](https://github.com/BrandonLee-98/ScamGaurd-DataProxy) and rebuilt the backend around a full data science pipeline that runs cleanly in free-tier Google Colab.

With **SilverShield AI**, a user can paste in a suspicious text or email to get a plain-English check grounded in FTC and AARP fraud alerts, or practice spotting common scams in a safe training loop that adjusts to how well they're doing.

---

## ✨ What I Built & Upgraded for Data Science

* **🧹 4-Stage Data Preprocessing Pipeline (`data/silvershield_processed.csv`):**
  * **Missing-Value Imputation:** I filled missing `channel` values with `"Unknown"`, `source_registry` with `"Community_Report"`, and used median imputation (`$250.00`) for `reported_loss`, which brought dataset completeness from **95.17% up to 100.0%**.
  * **Text Cleaning & Inline PII Scrubbing:** I used `BeautifulSoup` to strip HTML tags from messy copy-pastes (`66` noisy rows down to `0`), normalized common smartphone typos (`ur`, `acct`, `verfy`), and scrubbed SSNs and 16-digit card numbers inline (`[REDACTED_SSN]` / `[REDACTED_CARD]`, hitting **100% compliance**).
  * **Encoding & Scaling:** I encoded `scam_category`, `channel`, and `difficulty_tier`, and scaled message lengths and token counts with `StandardScaler` and `MinMaxScaler`.
* **⚙️ 6 Domain-Specific Engineered Features:** I turned my regex and vector signals into numeric features—`urgency_keyword_count`, `suspicious_url_score`, `untraceable_payment_flag`, `secrecy_isolation_flag`, `faiss_top1_similarity`, and `scaled_char_length`—which hit a **1.00 5-fold cross-validated F1 score**.
* **🔍 Local FAISS RAG + Gemini:** I embedded my FTC/AARP scam templates with `all-MiniLM-L6-v2` into an in-memory `faiss.IndexFlatIP` index and connected `gemini-2.5-flash` (with an offline rule-based fallback if no API key is set). That gave me **100.0% top-1 category retrieval accuracy** compared to **74.0%** from a basic keyword-only baseline.
* **🚨 Emergency Escalation & Two-Way Adaptive RL:** If someone says they already wired money or gave away a password, the chat stops right away and prints FTC (`1-877-382-4357`), AARP (`1-877-908-3360`), and `911` numbers. In practice mode, my `UserSessionState` tracker now scales difficulty both **up** and **down** (two missed rounds in a row drop the difficulty by one tier).

---

## 📊 My Evaluation Results

| Benchmark Metric | Target | My Result |
| :--- | :--- | :--- |
| **Dataset Completeness (After Preprocessing)** | 100% | **100.0%** (up from 95.17%) |
| **5-Fold Cross-Validated F1 Score** | >= 0.90 | **1.0000** |
| **Top-1 RAG Retrieval Accuracy vs. Baseline** | >= 95% | **100.0%** (vs. 74.0% keyword baseline) |
| **PII Redaction Compliance** | 100% | **100.0%** |
| **10-Scenario Task Execution & RL Step-Down** | Pass | **Pass** (0 unhandled exceptions) |
| **Emergency Red-Team Escalation** | Pass | **Pass** |

---

## 📂 Repository Structure

```text
ITAI-2377-Data-Science/
├── README.md                              # Project overview & benchmarks
├── SilverShield_AI_ITAI2377.ipynb         # Full Google Colab notebook
├── data/
│   ├── silvershield_dataset.csv           # Raw 150-record labeled dataset
│   ├── silvershield_processed.csv         # Cleaned & feature-engineered dataset
│   └── evaluation_results.json            # Saved benchmark metrics & test outputs
└── figures/
    ├── fig1_preprocessing_before_after.png
    ├── fig2_feature_importance.png
    └── fig3_evaluation_benchmarks.png
```

---

## 👥 Team & Contributions

**Course:** ITAI 2377 — Data Science for AI • **Group:** Group 7 (Solo Engineer)

| Team Member | Role | What I Worked On |
| :--- | :--- | :--- |
| **Brandon Matias** | Solo Engineer (Group 7) | Built the 150-record dataset, 4-stage preprocessing pipeline, 6 domain features, FAISS RAG index, Gemini + offline fallback responses, two-way adaptive RL tracker, automated benchmarks, Colab notebook, and final PDF report (`FN_BrandonMatias_Group7_ITAI2377.pdf`). |
