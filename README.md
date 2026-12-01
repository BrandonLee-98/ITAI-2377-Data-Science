[⬅️ Back to Main AI Program Portfolio](https://github.com/BrandonLee-98/AI-Portfolio-Brandon-Matias)

# 🛡️ ITAI 2377: Data Science for AI — *SilverShield AI*

**Course:** ITAI 2377 — Data Science for Artificial Intelligence (Houston Community College)  
**Instructor:** Professor Patricia McManus  
**Author:** Brandon Matias (Solo Engineer — Group 7)  
**Main AI Portfolio:** [AI-Portfolio-Brandon-Matias](https://github.com/BrandonLee-98/AI-Portfolio-Brandon-Matias)

---

## 📌 Course Overview

This repository houses my coursework, data preprocessing prototypes, and final project implementation for **ITAI 2377: Data Science for AI**. The course focuses on practical data science workflows that power production AI systems—covering data sourcing, sanitization, feature engineering, vector indexing, model evaluation, and ethical AI governance.

---

## 🎯 Final Project: *SilverShield AI* (Interactive Scam Detection Companion)

### Project Purpose
Modern financial fraud targeting older adults has evolved far beyond obvious spam emails—incorporating AI voice cloning, spoofed IRS/bank SMS alerts, and high-urgency social engineering. **SilverShield AI** is a patient, jargon-free AI learning companion and threat-verification assistant designed to empower seniors and their families. Adapted from my [ScamGuard AI (ITAI 2376 Deep Learning)](https://github.com/BrandonLee-98/ScamGaurd-DataProxy) project, it actively trains users to spot red flags in a safe environment and verifies suspicious messages against grounded fraud registries.

### Core Capabilities
1. **Interactive Simulator (Training Mode):** An in-app mock chat environment (`ipywidgets` in Google Colab) that role-plays 10 realistic phishing and social engineering scenarios (e.g., grandparent emergency scams, fake bank lockouts) without violating telecom A2P/SMS simulation restrictions.
2. **Real-Time Scam Analyzer (Lookup Mode):** Allows users to paste suspicious texts or emails. The assistant extracts embedded URLs, checks urgency markers, retrieves matching fraud patterns via FAISS vector search, and translates risks into plain English.
3. **Two-Way Adaptive Difficulty Loop:** Tracks user pass/fail history via `SilverShieldSessionState` and automatically scales scenario complexity both **upward** and **downward**—stepping down a tier after two consecutive misses and offering hints when a user struggles.
4. **Emergency Escalation Guardrail:** Immediately intercepts inputs indicating active financial loss or compromised credentials (e.g., *"I already wired them $500"*), halting training mode to provide official FTC (`1-877-382-4357`), AARP Fraud Watch (`1-877-908-3360`), bank, and `911` hotline steps.

---

## 🏗️ Data Science Pipeline & System Architecture

SilverShield AI is built on a **Retrieval-Augmented Generation (RAG)** and **Domain Feature Engineering** pipeline optimized for zero-cost, in-memory execution in Google Colab:

```text
[User Pastes Suspicious Message / Simulation Response]
       │
       ▼
[1. Emergency Escalation Check] ──► Halts Immediately on Active Loss & Prints FTC / AARP / 911 Hotlines
       │
       ▼
[2. Privacy Scrub Engine] ──► Redacts SSNs & 16-Digit Cards Locally (100% Compliance)
       │
       ▼
[3. Data Normalization & 6 Engineered Features]
       ├──► HTML/Formatting Sanitization (BeautifulSoup) & Typo Normalization
       ├──► Regex URL & Root Domain Scoring (suspicious_url_score)
       ├──► Urgency, Payment & Secrecy Flags (urgency_keyword_count, untraceable_payment_flag, secrecy_isolation_flag)
       └──► Standardized Length (scaled_char_length) & Vector Similarity (faiss_top1_similarity)
       │
       ▼
[4. In-Memory Vector Retrieval (FAISS)] ──► Queries Embedded FTC & AARP Fraud Registries (all-MiniLM-L6-v2)
       │
       ▼
[5. Grounded Generation (Google Gemini API + Offline Fallback)] ──► Plain-English Breakdown + Safety Disclaimer
```

### Data Sources & Governance
* **150-Record Labeled Dataset (`data/silvershield_dataset.csv`):** Combines 105 structured FTC Consumer Sentinel and AARP Fraud Watch scam templates (plus noisy HTML/typo smartphone copy-pastes) with 45 benign everyday messages, categorized by difficulty (`Beginner`, `Intermediate`, `Advanced`).
* **4-Stage Preprocessing Pipeline (`data/silvershield_processed.csv`):** Imputes missing values (`channel` -> `"Unknown"`, `source_registry` -> `"Community_Report"`, median `$250.00` for `reported_loss`) raising completeness from **95.17% to 100.0%**, strips all HTML markup (`66` noisy rows -> `0`), encodes categoricals (`LabelEncoder`), and scales numerical features (`StandardScaler` / `MinMaxScaler`).
* **Local PII Redaction:** All user inputs pass through a local Regex privacy scrubber (`[REDACTED_SSN]` / `[REDACTED_CARD]`) before any external API call is made, ensuring sensitive personal data never leaves the local runtime.

---

## 🛠️ Technical Stack

| Layer | Tools & Libraries |
| :--- | :--- |
| **Core Language & Environment** | Python 3.10+, Google Colab (CPU / In-Memory Runtime), `ipywidgets` |
| **Data Preprocessing & Feature Engineering** | Pandas, NumPy, Scikit-learn (`RandomForestClassifier`, `StandardScaler`, `MinMaxScaler`, `LabelEncoder`), Regular Expressions (`re`), BeautifulSoup4, Matplotlib, Seaborn |
| **Vector Store & Retrieval** | FAISS (`faiss-cpu` `IndexFlatIP`), SentenceTransformers (`all-MiniLM-L6-v2`) |
| **Generation & Offline Fallback** | Google Gemini API (`google-genai` / `gemini-2.5-flash`) with deterministic rule-based offline fallback |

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

## ⚖️ Ethical Considerations

Advising elderly users on financial security carries high stakes: a false negative could lead to financial loss, while technical jargon can cause confusion or panic. SilverShield AI is explicitly framed as an **educational companion rather than a definitive cybersecurity clearance tool**, pairing every analysis with clear, actionable verification steps and strict local-first privacy protections.

---

## 📚 References

1. Federal Trade Commission (FTC). (2025). *Consumer Sentinel Network Data Book & Scam Alerts*.
2. AARP. (2025). *Fraud Watch Network Scam Tracking Database*.
3. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. Advances in Neural Information Processing Systems, 33.
4. Johnson, J., Douze, M., & Jégou, H. (2019). *Billion-Scale Similarity Search with GPUs (FAISS)*. IEEE Transactions on Big Data.

---

## 👥 Team & Contributions

**Course:** ITAI 2377 — Data Science for AI • **Group:** Group 7 (Solo Engineer)

| Team Member | Role | What I Worked On |
| :--- | :--- | :--- |
| **Brandon Matias** | Solo Engineer (Group 7) | Built the 150-record dataset, 4-stage preprocessing pipeline, 6 domain features, FAISS RAG index, Gemini + offline fallback responses, two-way adaptive RL tracker, automated benchmarks, Colab notebook, and final PDF report (`FN_BrandonMatias_Group7_ITAI2377.pdf`). |
