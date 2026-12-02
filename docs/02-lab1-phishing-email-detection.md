# Lab 1: Catching Phishing Emails with Supervised Machine Learning

**Level:** Absolute Beginner (No Python Required)  
**Tools:** Microsoft Copilot or Google Gemini (with File Upload)  
**ML Type:** Supervised Learning — Binary Classification (`Phishing` vs. `Legitimate`)  
**Estimated Time:** 30–40 minutes

---

## 🏢 1. The Business Problem

- **Company Context:** **FinTrust Corp**, a 1,200-employee financial services firm, is being hit by targeted phishing emails pretending to be IT Helpdesk, HR Payroll, and Microsoft 365 security alerts.
- **Why Traditional Rules Fail:** Last month, two employees clicked lookalike password-reset links (such as `paypa1-verify-account.net`), triggering a costly security incident. Simple keyword rules like *"block any email containing the word 'urgent'"* either miss clever scammers or falsely block real HR/Finance emails (`Q3 Benefits Enrollment Reminder`), overwhelming the IT Helpdesk with complaints.
- **Business Goal:** Build an intelligent **Email Triage Model** that evaluates multiple clues together—sender domain age, email authentication (`SPF/DKIM`), urgency tone, link count, and attachment risk—so phishing gets caught automatically while legitimate business emails flow smoothly.

---

## 🎬 2. The Scenario (Your Role & Mission)

- **Your Role:** You are a newly hired **Junior Cybersecurity Analyst** on FinTrust Corp's Email Defense Team.
- **The Situation:** Senior analysts exported **215 recent historical emails** from the email security gateway and labeled each one as `Phishing` or `Legitimate`. However, the raw CSV export is messy—it contains duplicate rows, missing values, inconsistent labels (`PHISH`, `SAFE`, `Legit`), mixed date formats, and broken parser outliers (like `-14` words or a domain age of `999,999` days).
- **Your Mission:** Using **Microsoft Copilot** or **Google Gemini** (no Python coding required), you will follow a **Business Problem → Clean Data → Train Model → Evaluate** workflow step by step to train a Supervised Machine Learning classifier and test it on incoming emails.

> **💡 Golden Rule Before You Start:**  
> Do **NOT** paste everything into one giant prompt! Follow **Steps 1 through 7** one prompt at a time.  
> And remember: **if you ever don't understand an answer, or if the AI seems wrong, you can ALWAYS ask a follow-up prompt!** Check the [Follow-Up & Correction Prompts](#-troubleshooting-follow-up--correction-prompts) section at the bottom whenever you need help.

---

## 📦 Step 0: Get Your Dataset (Choose Option A or Option B)

### Option A (Recommended): Direct Download
Click the direct link below to download the ready-to-use dataset (`215` emails, `12` columns—intentionally packed with realistic duplicates, blanks, typos, and sensor outliers for you to clean):

➡️ **[Download `phishing_emails_dataset.csv`](../datasets/phishing_emails_dataset.csv)**

*(If viewing on GitHub, click the file link above and press the **Download raw file** button. If viewing locally on your computer, the file is saved at `datasets/phishing_emails_dataset.csv`.)*

---

### Option B (Optional): Generate Your Own Synthetic Dataset Using a Prompt
Want to see how GenAI creates a synthetic cybersecurity dataset from scratch? Open a **separate chat** in Copilot or Gemini, paste this prompt, and save the output as `phishing_emails_dataset.csv` (or ask the AI to give you a downloadable CSV file):

```text
Act as a Senior Cybersecurity Data Engineer creating a practice dataset for an absolute beginner learning Machine Learning.

Tone & Style: Clear, helpful, and structured.

Task:
Generate a synthetic cybersecurity dataset of 200 emails in downloadable CSV format named "phishing_emails_dataset.csv" with these exact 12 columns:
1. email_id (e.g., EML-1001)
2. received_timestamp (mostly YYYY-MM-DD HH:MM:SS, with a few MM/DD/YYYY HH:MM AM/PM)
3. sender_domain (realistic legitimate domains like company-corp.com, github.com, and lookalike phishing domains like micros0ft-security-alert.com)
4. subject_line (realistic corporate vs. urgent phishing subjects)
5. word_count (mostly 45–480)
6. num_links (0–7)
7. has_attachment (Yes or No)
8. attachment_type (No_Attachment, .pdf, .docx, .zip, .html, .xlsm, .exe)
9. urgency_score (1 to 10)
10. spf_dkim_pass (Pass, Fail, or Neutral)
11. sender_domain_age_days (1–60 days for most phishing, 450–5500 days for most legitimate)
12. label (Phishing or Legitimate)

Important — Make it realistic and messy so I can practice cleaning it:
- Include 5 exact duplicate rows.
- Leave 6–8 random blank/missing cells across different columns (including 2 missing labels).
- Add inconsistent text casing in labels (like "PHISH", "phishing", "SAFE", "Legit") and Yes/No/Pass/Fail columns.
- Add 6–8 impossible outliers (like word_count = -14 or 48500, num_links = 999 or -2, urgency_score = 99 or -5, sender_domain_age_days = -99 or 999999).

Give me a direct download link for the CSV file and briefly confirm how many rows and messy issues you included.
```

> **Expected Output (Option B):** The AI creates a ~200-row CSV file matching the schema above and provides a download link (in Gemini/Copilot code interpreter) or a CSV block you can save. Once you have the file, **start a fresh chat** for Step 1 so the AI doesn't already "cheat" from remembering how it built the file!

---

## 🚀 Step 1: Upload the File & Take a First Look

1. Open **Microsoft Copilot** or **Google Gemini** in a fresh chat.
2. Click the **Attach / Upload File (`+` or paperclip)** button and upload **`phishing_emails_dataset.csv`**.
3. Copy and paste **Prompt 1** below:

### 📋 Copy-Paste Prompt 1 (Explore the Data)
```text
Act as a patient Senior Cybersecurity Data Scientist teaching an absolute beginner who has never written Python or trained an ML model before.

Tone & Style: Friendly, encouraging, plain English. Avoid unexplained technical jargon. Do NOT clean or train anything yet—just explore.

Task:
I just uploaded "phishing_emails_dataset.csv". Please inspect it and tell me:
1. How many rows (emails) and columns (features) are in this dataset?
2. Show a simple table explaining what each column means in cybersecurity terms.
3. Show the first 5 rows so I can see what the data looks like.
4. Which column is our "target" (the answer key we want our model to learn to predict)?

Wait for my next instruction after answering these 4 points.
```

### ✅ Expected Output
- **Dimensions:** `215` rows and `12` columns.
- **Column Table:** Plain-English explanations of columns like `sender_domain_age_days` (how old the website sending the email is—scammers often use brand-new domains) and `spf_dkim_pass` (whether email authentication checks passed).
- **Target Column:** `label` (`Phishing` vs. `Legitimate`).

### 🧠 How to Understand What the AI Is Saying
- **Rows = Examples:** Each row is 1 email our security gateway logged.
- **Columns = Clues (Features):** Every column except `label` and `email_id` gives clues about whether an email is dangerous.
- **Why we pause here:** You should always look at your raw spreadsheet before touching anything!

---

## 🔍 Step 2: Audit Data Quality (Find Outliers, Blanks & Messy Labels)

Real cybersecurity logs are full of glitches. Before training a model, we must hunt down every problem without changing anything yet.

### 📋 Copy-Paste Prompt 2 (Data Quality Audit)
```text
Stay in your role as my patient Cybersecurity Data Science mentor. Keep explanations simple and clear.

Task:
Do a complete "health check" on the dataset, WITHOUT modifying anything yet. Check for and report in simple bullet points or tables:
1. Duplicate rows: Are there any exact duplicate rows or repeated email_ids?
2. Missing values: Which columns have blank/empty cells, and how many?
3. Inconsistent text/labels: List every unique value in "label", "has_attachment", and "spf_dkim_pass" (to spot typos or mixed uppercase/lowercase).
4. Impossible numbers & extreme outliers: Check min and max values for "word_count", "num_links", "urgency_score", and "sender_domain_age_days". Highlight any numbers that are physically impossible or look like sensor glitches.
5. Date formatting: Are all timestamps in "received_timestamp" formatted the same way?

Explain in 2–3 simple sentences why these problems would confuse a Machine Learning model if we skipped fixing them. Wait for my next step.
```

### ✅ Expected Output
Your AI should uncover these exact issues embedded in our dataset:
- **Duplicates:** `5` exact duplicate rows (`215` rows -> `210` unique rows).
- **Missing Values:** `8` blank cells across `6` columns (`sender_domain`: 1, `word_count`: 2, `urgency_score`: 1, `spf_dkim_pass`: 1, `sender_domain_age_days`: 1, `label`: 2).
- **Inconsistent Text / Labels:**
  - `label` has `Legitimate`, `Phishing`, plus messy variants: `SAFE`, `legitimate`, `Legit`, `Phish`, `phishing`.
  - `has_attachment` has `Yes`, `No`, plus `Y`, `no`, `FALSE`.
  - `spf_dkim_pass` has `Pass`, `Fail`, `Neutral`, plus lowercase `pass`, `fail`.
- **Extreme Outliers / Glitches:**
  - `word_count`: `-14` (impossible!) and `48,500` (extreme outlier)
  - `num_links`: `-2` (impossible!) and `999` (outlier)
  - `urgency_score`: `-5` and `99` (scale is supposed to be `1–10`)
  - `sender_domain_age_days`: `-99` and `999,999` (~2,739 years—impossible!)
- **Mixed Dates:** Mostly `YYYY-MM-DD HH:MM:SS`, with a few `MM/DD/YYYY HH:MM AM/PM`.

### 🧠 How to Understand What the AI Is Saying
- **Why messy labels hurt:** To a computer, `"Phishing"`, `"phishing"`, and `"PHISH"` look like **three completely different categories** unless we standardize them!
- **Why outliers hurt:** A glitch like `999,999` days or `-14` words pulls averages way off and tricks the model into learning fake rules.

---

## 🧹 Step 3: Clean the Dataset (Preprocessing Part 1)

Now let's give the AI clear, step-by-step instructions to fix every flaw it found in Step 2.

### 📋 Copy-Paste Prompt 3 (Clean & Fix Outliers)
```text
Great job finding those issues! Staying in your beginner-friendly mentor role, please clean the dataset step by step using these exact rules:

1. Remove exact duplicate rows.
2. Standardize text categories:
   - In "label": map "phishing", "phish" -> "Phishing"; map "legitimate", "legit", "safe" -> "Legitimate" (ignore uppercase/lowercase).
   - Drop any rows where "label" is still missing (because we cannot teach a supervised model without an answer key).
   - Standardize "has_attachment" to strictly "Yes" or "No" (e.g., Y -> Yes, FALSE/no -> No).
   - Standardize "spf_dkim_pass" to "Pass", "Fail", or "Neutral".
3. Fix impossible values and extreme outliers by replacing them with empty (missing) first, then filling them safely:
   - word_count: valid range 1 to 5,000
   - num_links: valid range 0 to 50
   - urgency_score: valid range 1 to 10
   - sender_domain_age_days: valid range 0 to 15,000
4. Fill remaining missing values cleanly:
   - Fill missing numbers with the column's median (middle value).
   - Fill missing text categories (like spf_dkim_pass or sender_domain) with the most common value (or "Unknown" for domain).

After cleaning, show me:
- Before vs. After row count.
- Confirmation that there are 0 missing values and only 2 clean labels ("Phishing" and "Legitimate").
- New min/max values for the numeric columns.
- Explain in simple terms why we used the "median" instead of deleting every row with a missing cell.
```

### ✅ Expected Output
- **Row Count:** Starts at `215` -> removes `5` duplicates -> drops `2` rows missing `label` -> **`208` clean emails remain** (`~101–112` Legitimate vs `~96` Phishing, nicely balanced!).
- **Missing Values:** `0` across all columns.
- **Clean Ranges:** `word_count` (~45–480), `num_links` (0–7), `urgency_score` (1–10), `sender_domain_age_days` (1–5,500).

### 🧠 How to Understand What the AI Is Saying
- **Why drop missing `label` rows?** In Supervised Learning, `label` is the answer key. If a flashcard has no answer on the back, you can't learn from it.
- **Why fill missing clues with the *median*?** Deleting an entire email row just because `word_count` was blank throws away useful clues (`spf_dkim_pass`, `urgency_score`). Filling with the **median** (middle value) keeps the row without letting extreme values skew the number.

Look at how cleanly the data separates once outliers are fixed:

![Lab 1 Phishing Patterns After Cleaning](../images/lab1_phishing_patterns.png)

---

## ⚙️ Step 4: Prepare Features & Split the Data (Preprocessing Part 2)

Machine Learning algorithms are math engines—they only understand **numbers**, not words like `"Pass"` or `".zip"`. We also must split our data before training so we can test the model fairly!

### 📋 Copy-Paste Prompt 4 (Feature Selection, Encoding & Train/Test Split)
```text
Stay in your mentor role and keep explaining like I am a complete beginner.

Now let's prepare our 208 clean emails for Machine Learning:
1. Drop columns that shouldn't be memorized by the model: "email_id", "received_timestamp", "sender_domain", and "subject_line" (explain briefly why we drop email_id and raw text/IDs for this first baseline model).
2. Convert our remaining text columns ("has_attachment", "attachment_type", "spf_dkim_pass") into numbers (one-hot encoding / dummy variables), and convert "label" into 1 = Phishing and 0 = Legitimate.
3. Split the dataset into:
   - 80% Training Set (to study from)
   - 20% Testing Set (to grade the model fairly on unseen emails)
   Use a stratified split so both sets have the same Phishing vs. Legitimate ratio.

Show me:
- How many emails went into Training vs. Testing.
- A sample of 3 rows of the number-only prepared features so I can see what encoding looks like.
- Explain the "Train/Test Split" using a simple everyday analogy.
```

### ✅ Expected Output
- **Dropped Columns:** `email_id` (just a random ID number—memorizing it won't help on future emails!), `received_timestamp`, and raw text columns for this clean tabular baseline.
- **Train/Test Split:** Out of `208` emails -> **`166` emails in Training (80%)** and **`42` emails in Testing (20%)**.
- **Encoded Columns:** You'll see new binary `0`/`1` columns like `spf_dkim_pass_Fail`, `spf_dkim_pass_Pass`, `attachment_type_.exe`, `has_attachment_Yes`.

### 🧠 How to Understand What the AI Is Saying
- **Encoding = Translating Words to Switches:** Turning `spf_dkim_pass = Fail` into `1` (Yes) or `0` (No) lets the model do math on email authentication.
- **Train/Test Split Analogy:** Training data is your **practice flashcards**. Testing data is the **final exam**. If you test a student on the exact flashcards they memorized, you don't know if they truly learned!

---

## 🤖 Step 5: Train the Phishing Detection Model

Now for the exciting part: actually training the Machine Learning model!

### 📋 Copy-Paste Prompt 5 (Train Model & Inspect What It Learned)
```text
Staying in your friendly mentor role, please train a simple, classic beginner-friendly classification model (Logistic Regression, with StandardScaler on numeric features) on our 80% Training Set only.

After training, tell me in plain English:
1. Confirm the model was trained ONLY on the Training Set (and the scaler was fit ONLY on the Training Set).
2. What are the Top 5 most important clues (largest positive/negative weights) the model used to decide if an email is phishing? Show a simple bar chart or ranked table.
3. Translate those Top 5 clues into real-world cybersecurity sense (e.g., why does domain age or urgency matter?).

Do not test on the final Testing Set yet—we will do that in the next step!
```

### ✅ Expected Output
- **Confirmation:** Model trained on ~166 training emails.
- **Top Features Ranked:**
  1. `sender_domain_age_days` (Strong negative weight for phishing—brand-new domains mean higher phishing risk, whereas Microsoft/HR domains are years old.)
  2. `urgency_score` (Strong positive weight—phishing emails create fake panic: *"expires in 2 hours!"*)
  3. `spf_dkim_pass` (`Fail` strongly pushes the score toward Phishing.)
  4. `num_links` (More links increase phishing likelihood.)
  5. `word_count` / `attachment_type` (Short urgent lures or risky `.html`/`.zip`/`.exe` attachments.)

### 🧠 How to Understand What the AI Is Saying
- **Logistic Regression (Perceptron Trick Intuition):** Think of the model as drawing a dividing line between Safe (`0`) and Phishing (`1`) emails. Whenever it misclassifies a training email, the **Perceptron Trick** nudges the clue weights (`urgency`, `domain_age`, `spf_dkim`) to push safe emails to one side and phishing emails to the other—and Sigmoid turns that score into a smooth `0%–100%` Phishing probability!

---

## 📊 Step 6: Test & Understand the Results (Accuracy & Confusion Matrix)

Time for the "final exam" using the 20% Testing Set the model has never seen before.

### 📋 Copy-Paste Prompt 6 (Evaluate on Unseen Test Emails)
```text
Now let's give our trained model its "Final Exam" on the 20% Testing Set (~42 unseen emails).

Stay in your patient mentor role and show me:
1. Overall Accuracy (% of test emails predicted correctly).
2. A Confusion Matrix (a 2x2 grid showing Correct vs. Mistake counts), plus Precision and Recall for Phishing.
3. Explain every single box in the Confusion Matrix using plain cybersecurity English:
   - True Positive (caught phishing)
   - True Negative (allowed safe email)
   - False Positive (safe email blocked by mistake—what happens to employees?)
   - False Negative (phishing email slipped through—why is this the most dangerous mistake?)
```

### ✅ Expected Output
- **Accuracy:** Expect **~95%–100%** accuracy on this cleanly separated synthetic dataset (around 40–42 out of 42 test emails classified correctly!).
- **Confusion Matrix & Metrics:**
  - Almost zero False Positives and False Negatives.
  - Clear explanation of **Precision** (*"When the model screams PHISHING, how often is it right?"*) vs. **Recall** (*"Out of all real phishing emails, how many did we catch?"*).

### 🧠 How to Understand What the AI Is Saying
- **In Cybersecurity, not all mistakes are equal:**
  - A **False Positive** annoys an employee (their legitimate HR email went to Spam).
  - A **False Negative** is dangerous (a real phishing attack landed in the CEO's inbox!). That's why security analysts care deeply about **high Recall** for phishing.

---

## 🧪 Step 7: Test Your Model on Brand-New Emails

Let's pretend 3 brand-new emails just arrived at the company gateway right now and ask our trained model to predict them!

### 📋 Copy-Paste Prompt 7 (Live Prediction Test)
```text
Act as my Cybersecurity Mentor. Use our trained phishing model to predict whether these 3 brand-new incoming emails are Phishing or Legitimate, and show the confidence score (%) + top reason for each:

Email A: word_count=75, num_links=4, has_attachment="Yes", attachment_type=".html", urgency_score=9, spf_dkim_pass="Fail", sender_domain_age_days=5
Email B: word_count=260, num_links=1, has_attachment="No", attachment_type="No_Attachment", urgency_score=2, spf_dkim_pass="Pass", sender_domain_age_days=2400
Email C: word_count=110, num_links=2, has_attachment="Yes", attachment_type=".pdf", urgency_score=7, spf_dkim_pass="Pass", sender_domain_age_days=35
```

### ✅ Expected Output
- **Email A:** `Phishing` (~98–100% confidence) — brand-new 5-day domain, SPF/DKIM failed, `.html` attachment, urgency 9/10.
- **Email B:** `Legitimate` (~98–100% confidence) — 2,400-day domain, passed authentication, calm tone.
- **Email C:** Interesting borderline case! Passed SPF/DKIM, but the domain is only 35 days old and urgency is 7/10 — great moment to see how the model weighs mixed clues.

---

## 🛟 Troubleshooting, Follow-Up & Correction Prompts

> **Remember:** Talking to AI is a conversation! Whenever you feel confused, overwhelmed by jargon, or suspect the AI skipped a rule or gave a weird result, copy and paste one of these follow-up prompts:

### 1. When You Don't Understand What the AI Said
```text
Pause for a second! I am an absolute beginner and I didn't understand what you just explained about [paste the confusing term, e.g., "Stratified Split" or "Recall = 0.95"].
Please re-explain ONLY that part in 3 simple sentences using an everyday non-technical analogy.
```

### 2. When the AI Looks Wrong or Skipped Outlier Cleaning
```text
Hold on—look closely at your numbers. Did you remember to remove the duplicate rows and replace impossible outliers (like negative word_count, urgency_score = 99, or domain_age = 999999)?
Please double-check the min/max values right now and fix anything that looks impossible before moving forward.
```

### 3. When the AI Tested on the Training Data by Mistake (Cheating!)
```text
Wait—did you calculate that Accuracy score on the Training Set or the Testing Set?
Remember, testing on the Training Set is like grading a student with the exact flashcards they memorized. Please verify you evaluated ONLY on the unseen 20% Testing Set and show the updated score.
```

### 4. When the AI Dumps Too Much Python Code Instead of Explaining
```text
Please hide the raw Python code unless I ask for it. Act as my patient teacher and focus only on plain-English explanations, clear summary tables, and visual charts.
```

### 5. Challenge Follow-Up (Once You Finish!)
```text
What happens if an attacker fakes "spf_dkim_pass = Pass" and keeps "urgency_score = 4" on a brand-new 3-day-old domain? Ask our model to predict that tricky email and explain how attackers try to fool Machine Learning filters!
```

---

## 🎉 Congratulations!
You just cleaned a messy cybersecurity dataset, prevented data-leakage bugs, trained a real **Supervised Machine Learning** classifier, and interpreted its decisions—all using natural-language prompts!

👉 **Next Lab:** **[Lab 2: Suspicious Login & Network Anomaly Clustering (Unsupervised Learning)](./03-lab2-network-anomaly-clustering.md)**
