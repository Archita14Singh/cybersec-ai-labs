# 🛡️ Cybersecurity Machine Learning for Absolute Beginners (with Copilot & Gemini)

Welcome! This beginner-friendly learning kit teaches you **Artificial Intelligence, Machine Learning, Deep Learning, and Generative AI**—and guides you through training **two real cybersecurity Machine Learning models** using **Microsoft Copilot** or **Google Gemini** instead of writing Python code from scratch.

---

## 📚 Course Structure

| Order | Resource | What You Will Learn | Link |
| :---: | :--- | :--- | :--- |
| **1** | **Foundations Guide** | What is AI? How Machine Learning, Deep Learning & GenAI fit as subsets + how GenAI trains models | **[Read Module 1: AI Foundations](./docs/01-foundations-ai-ml-dl-genai.md)** |
| **2** | **Lab 1: Phishing Detection** | **Supervised Learning (Classification):** Audit messy logs, clean outliers, split Train/Test, train a Phishing detector | **[Start Lab 1](./docs/02-lab1-phishing-email-detection.md)** |
| **3** | **Lab 2: Threat Clustering** | **Unsupervised Learning (Clustering):** Separate sensor glitches from real attacks, scale features, cluster 210 SOC logins | **[Start Lab 2](./docs/03-lab2-network-anomaly-clustering.md)** |

---

## 📦 Direct Dataset Downloads

Each lab offers **two ways** to get data:
1. **Direct Download (Recommended):** Click below to grab the pre-built, realistic, intentionally messy cybersecurity CSVs and upload them straight into Copilot or Gemini.
2. **Optional GenAI Creation Prompt:** Inside each lab guide, you will also find an optional copy-paste prompt if you want to watch Gemini or Copilot generate a synthetic dataset from scratch!

| Lab | Dataset File | Rows & Columns | Intentional Practice Flaws Included | Direct Link |
| :--- | :--- | :---: | :--- | :--- |
| **Lab 1** | `phishing_emails_dataset.csv` | `215` × `12` | `5` duplicates, `8` blanks, mixed casing (`PHISH`, `SAFE`), negative/extreme outliers (`-14`, `999999`) | **[Download Phishing CSV](./datasets/phishing_emails_dataset.csv)** |
| **Lab 2** | `network_login_clustering_dataset.csv` | `215` × `10` | Unlabeled (`4` hidden threat groups), `5` duplicates, `7` blanks, `7` sensor glitches (`hour 27`, `10 TB` spike) | **[Download Clustering CSV](./datasets/network_login_clustering_dataset.csv)** |

---

## 🛠️ How to Use These Labs (2-Minute Setup)

1. **Pick your AI tool:** Open [Google Gemini](https://gemini.google.com/) or [Microsoft Copilot](https://copilot.microsoft.com/) (any version with file upload / data analysis enabled).
2. **Download the CSV** for the lab you want to run.
3. **Start a fresh chat** and upload the CSV using the **`+`** or **paperclip** button.
4. **Go ONE step at a time:** Copy and paste **Prompt 1**, read the AI's answer, compare it with the **Expected Output** in the lab guide, and then move to **Prompt 2**.
5. **Talk back anytime:** If an explanation is confusing, full of jargon, or looks wrong, use the **Troubleshooting & Follow-Up Prompts** at the end of each lab!

---

## 🖼️ Visual Overview Included in This Course

![AI, ML, DL & GenAI Subsets](./images/ai_ml_dl_genai_subsets.png)

---

## 📁 Repository Map

```text
eng-ai/
├── README.md                                  # Course home & quick start
├── docs/
│   ├── 01-foundations-ai-ml-dl-genai.md       # Module 1: AI > ML > DL > GenAI learning material
│   ├── 02-lab1-phishing-email-detection.md    # Lab 1: Step-by-step phishing classification guide
│   └── 03-lab2-network-anomaly-clustering.md  # Lab 2: Step-by-step login anomaly clustering guide
├── datasets/
│   ├── phishing_emails_dataset.csv            # Lab 1 dataset (215 rows, messy + outliers)
│   └── network_login_clustering_dataset.csv   # Lab 2 dataset (215 rows, unlabeled + glitches)
└── images/
    ├── ai_ml_dl_genai_subsets.png             # Concentric subsets diagram
    ├── supervised_vs_unsupervised.png         # Supervised vs. Unsupervised comparison
    ├── genai_lab_workflow.png                 # 6-step GenAI ML workflow
    ├── lab1_phishing_patterns.png             # Lab 1 visual pattern preview
    └── lab2_clustering_patterns.png           # Lab 2 visual cluster separation preview
```
