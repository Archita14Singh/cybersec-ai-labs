# Lab 2: Uncovering Cyber Threats with Unsupervised Clustering

**Level:** Absolute Beginner (No Python Required)  
**Tools:** Microsoft Copilot or Google Gemini (with File Upload)  
**ML Type:** Unsupervised Learning — K-Means Clustering  
**Estimated Time:** 35–45 minutes

---

## 🏢 1. The Business Problem

- **Company Context:** **CloudPulse Tech**, a fast-growing SaaS company with daytime office employees and remote night-shift engineers, recently noticed unexplained spikes in cloud data-transfer costs and repeated account lockouts.
- **Why Static Alert Rules Fail:** Security leaders tried writing a simple rule: *"Alert the SOC whenever someone logs in after 8 PM."* That flooded analysts with false alarms every night because DevOps and Engineers legitimately push updates between `20:00` and `03:00`. Meanwhile, quiet attackers attempting brute-force logins or slowly stealing gigabytes of customer data from unusual locations blended into the noise.
- **Business Goal:** Automatically group user login sessions by real behavior **without relying on pre-labeled attack tags**, so the Security Operations Center (SOC) can tell normal office staff and legitimate night engineers apart from brute-force attackers and suspected data exfiltration.

---

## 🎬 2. The Scenario (Your Role & Mission)

- **Your Role:** You are a **Junior SOC (Security Operations Center) Analyst** on CloudPulse Tech's Threat Hunting Team.
- **The Situation:** The identity and VPN gateway exported **215 recent user login & network session logs** (`network_login_clustering_dataset.csv`). Unlike Lab 1, **there is NO answer key column**—nobody has marked which sessions are hackers! Worse, a logging sensor glitch injected impossible entries (`login_hour = 27` and `-2`, negative duration `-45`, and a fake `9,999,999 MB` spike).
- **Your Mission:** Partner with **Microsoft Copilot** or **Google Gemini** step by step to separate broken sensor glitches from real attacker clues, scale numeric features fairly, run **K-Means Clustering**, name the 4 hidden behavioral groups, and hand off a prioritized threat list to your SOC lead.

> **💡 Golden Rule Before You Start:**  
> Never ask the AI to do everything in one giant prompt. Run **Steps 1 through 7** one prompt at a time.  
> **And remember:** If an answer feels confusing or looks wrong, you can ALWAYS reply with a follow-up prompt! Ready-made prompts are waiting in the [Troubleshooting & Follow-Up](#-troubleshooting-follow-up--correction-prompts) section below.

---

## 📦 Step 0: Get Your Dataset (Choose Option A or Option B)

### Option A (Recommended): Direct Download
Click the direct link below to download the ready-to-use dataset (`215` login sessions, `10` columns—with NO label column, plus realistic duplicates, blanks, inconsistent device names, and impossible sensor glitches):

➡️ **[Download `network_login_clustering_dataset.csv`](../datasets/network_login_clustering_dataset.csv)**

*(If viewing on GitHub, click the link above and press **Download raw file**. Locally, it is saved at `datasets/network_login_clustering_dataset.csv`.)*

---

### Option B (Optional): Generate Your Own Synthetic Dataset Using a Prompt
Want to watch GenAI build a clustering dataset from scratch? Open a **separate chat** in Copilot or Gemini, paste this prompt, and save the CSV file:

```text
Act as a Senior Cybersecurity Data Engineer creating an unlabeled practice dataset for an absolute beginner learning Unsupervised Clustering.

Tone & Style: Clear, structured, beginner-friendly.

Task:
Generate a synthetic cybersecurity dataset of 210 login sessions in downloadable CSV format named "network_login_clustering_dataset.csv" with these exact 10 columns (and NO label/answer column):
1. session_id (e.g., SES-5001)
2. user_role (Analyst, Engineer, Finance, Executive, Contractor, HR, DevOps)
3. login_hour (0 to 23)
4. failed_attempts_before_success (integer)
5. session_duration_sec (seconds)
6. bytes_transferred_mb (megabytes)
7. unique_ips_last_24h (integer)
8. geo_distance_from_last_login_km (kilometers from previous login)
9. mfa_verified (Yes or No)
10. device_type (Windows, MacOS, Linux, Mobile)

Hide 4 realistic behavioral groups inside the data (do NOT create a column naming them):
- Group 1 (~90 rows): Normal office staff (login_hour 8–17, 0–2 failed logins, 5–120 MB, 1–2 IPs, 0–35 km).
- Group 2 (~45 rows): Night/remote engineers (login_hour 20–3, 0–2 failed logins, 180–650 MB, 1–3 IPs, 5–120 km).
- Group 3 (~40 rows): Brute-force attacks (12–38 failed logins, short duration 15–240 sec, 8–28 IPs, 1200–8500 km, mostly MFA No).
- Group 4 (~30 rows): Suspected data exfiltration (late night hours, 2200–6800 MB uploaded, 4–12 IPs, 3500–11500 km).

Important — Make it messy so I can practice preprocessing:
- Add 5 exact duplicate rows.
- Add 6–7 missing/blank cells across numeric and text columns.
- Add inconsistent casing/naming (like "WIN-10", "windows", "mac", "LINUX", "Y", "N", lowercase roles).
- Add 6–7 impossible sensor glitches (e.g., login_hour = 27 and -2, failed_attempts = -3, session_duration_sec = -45, bytes_transferred_mb = 9999999.0, geo_distance = -15.0, unique_ips = 0).

Give me a direct download link for the CSV and briefly confirm the file is ready.
```

> **Expected Output (Option B):** The AI generates the CSV and provides a download link. Save it, then **open a brand-new chat** for Step 1 so the AI discovers the hidden clusters genuinely!

---

## 🚀 Step 1: Upload the File & Take a First Look

1. Open **Microsoft Copilot** or **Google Gemini** in a fresh chat.
2. Upload **`network_login_clustering_dataset.csv`**.
3. Copy and paste **Prompt 1**:

### 📋 Copy-Paste Prompt 1 (Explore Unlabeled Data)
```text
Act as a patient Senior SOC (Security Operations Center) Data Scientist teaching an absolute beginner with zero coding or ML background.

Tone & Style: Warm, encouraging, plain English. Do NOT clean or cluster anything yet.

Task:
I just uploaded "network_login_clustering_dataset.csv". Please inspect it and tell me:
1. How many rows (login sessions) and columns are in this file?
2. Explain each column in a simple table (what it tracks in cybersecurity).
3. Show the first 5 rows.
4. Point out what is DIFFERENT about this dataset compared to a phishing dataset—specifically, is there any "Answer Key" (label) column telling us which logins are attacks?

Wait for my next instruction.
```

### ✅ Expected Output
- **Size:** `215` rows and `10` columns.
- **No Label Column:** The AI will confirm there is **no `Attack` or `Normal` column**. Every session is unlabeled, which is why we use **Unsupervised Learning (Clustering)**!

### 🧠 How to Understand What the AI Is Saying
- **No Answer Key:** Because nobody labeled these logins ahead of time, we can't ask AI to "predict the label." Instead, we ask AI to **group similar sessions together** and then *we* inspect each group to see which ones look dangerous.

---

## 🔍 Step 2: Audit Data Quality (*Crucial Lesson: Glitches vs. Real Attacks!*)

In cybersecurity, some weird numbers are **broken sensors** (glitches we must clean), while other weird numbers are **actual hackers** (clues we MUST keep!). Let's find all issues carefully first.

### 📋 Copy-Paste Prompt 2 (Audit Glitches vs. Real Threats)
```text
Stay in your role as my patient SOC mentor. Do NOT modify the file yet—only inspect and report.

Task:
Check "network_login_clustering_dataset.csv" for data quality problems:
1. Exact duplicate rows: How many are there?
2. Missing (blank) values: Which columns have blanks and how many?
3. Inconsistent text labels: List all unique values in "device_type", "mfa_verified", and "user_role".
4. Numeric min/max audit: Show min and max for all numeric columns. Separate what you find into two clear lists:
   - IMPOSSIBLE SENSOR GLITCHES (things that cannot happen in reality, like negative hours, hour 27, negative duration, or a 10-terabyte 9,999,999 MB glitch)
   - REAL SUSPICIOUS BEHAVIORS (extreme values that ARE possible in a cyberattack, like 35 failed logins, 6,000 MB uploaded, or 8,000 km travel distance—so we do NOT accidentally delete real attackers!).

Explain in 2 simple sentences why telling glitches apart from real cyber threats is so important. Wait for my next step.
```

### ✅ Expected Output
- **Duplicates:** `5` exact duplicate rows (`215` -> `210` unique sessions).
- **Missing Values:** `7` blanks across `6` columns (`login_hour`: 1, `failed_attempts_before_success`: 1, `session_duration_sec`: 1, `bytes_transferred_mb`: 2, `geo_distance_from_last_login_km`: 1, `mfa_verified`: 1).
- **Inconsistent Text:**
  - `device_type`: `Windows`, `WIN-10`, `windows`, `MacOS`, `mac`, `Linux`, `LINUX`, `Mobile`
  - `mfa_verified`: `Yes`, `yes`, `No`, `N`
  - `user_role`: mixed lowercase `analyst`, `engineer`, `contractor`
- **Impossible Glitches (MUST fix):**
  - `login_hour`: `-2` and `27` (valid clock is `0–23`)
  - `failed_attempts_before_success`: `-3`
  - `session_duration_sec`: `-45`
  - `bytes_transferred_mb`: `9,999,999.0` (~10 TB—corrupted log glitch!)
  - `geo_distance_from_last_login_km`: `-15.0`
  - `unique_ips_last_24h`: `0` (a logged-in session must come from at least `1` IP)
- **Real Threats (KEEP!):** `failed_attempts` up to `38`, `bytes_transferred_mb` around `2,200–6,800`, `geo_distance` up to `~10,900 km`!

### 🧠 How to Understand What the AI Is Saying
- **Beginner Trap Avoided!** Many beginners tell AI *"delete all outliers!"* If you did that blindly, you would delete the brute-force attackers and data thieves! Always separate **impossible glitches** from **suspicious real attacks**.

---

## 🧹 Step 3: Clean the Data (Preprocessing Part 1)

Now let's clean ONLY the duplicates, inconsistent text, blanks, and impossible glitches while protecting all genuine attack patterns.

### 📋 Copy-Paste Prompt 3 (Clean Glitches & Standardize Text)
```text
Stay in your mentor role and clean the dataset step by step using these exact rules:

1. Remove exact duplicate rows.
2. Standardize text columns:
   - device_type: map "windows", "WIN-10" -> "Windows"; "mac" -> "MacOS"; "LINUX" -> "Linux" (keep clean capitalization: Windows, MacOS, Linux, Mobile).
   - mfa_verified: standardize to "Yes" or "No" (e.g., "yes" -> "Yes", "N" -> "No").
   - user_role: standardize capitalization (e.g., Title Case, keeping "HR" and "DevOps" uppercase properly).
3. Replace ONLY impossible sensor glitches with missing (NaN), while KEEPING real high numbers (like 38 failed attempts or 6,800 MB):
   - login_hour: keep 0 to 23 only
   - failed_attempts_before_success: keep >= 0
   - session_duration_sec: keep > 0
   - bytes_transferred_mb: keep between 0 and 100,000 MB (removes only the 9,999,999 glitch)
   - geo_distance_from_last_login_km: keep >= 0
   - unique_ips_last_24h: keep >= 1
4. Fill missing numeric values with the column's median, and missing "mfa_verified" with its most common value (mode).

Show me:
- Before vs. After row count (should be 210 clean rows).
- New min/max table proving glitches are gone AND real high attack numbers (like max failed_attempts ~38 and max bytes ~6,800 MB) are still safely inside the data!
```

### ✅ Expected Output
- **Clean Row Count:** `210` rows (after removing `5` duplicates).
- **Zero Missing Values & Clean Categories:** `Windows`, `MacOS`, `Linux`, `Mobile`; `Yes` / `No`.
- **Preserved Attack Signals:** `failed_attempts` max is still `38`, `bytes_transferred_mb` max is `~6,800 MB`, `geo_distance` max is `~10,912 km`—glitches are gone, attackers are intact!

---

## ⚖️ Step 4: Feature Engineering & Scaling (Preprocessing Part 2)

**This is the #1 secret to good clustering!** Look at our numbers:
- `session_duration_sec` goes up to `20,000+`
- `bytes_transferred_mb` goes up to `6,800`
- `failed_attempts_before_success` is only `0` to `38`

If we don't **scale** them to the same yardstick, K-Means will think `session_duration_sec` (in thousands) is 500x more important than `failed_attempts` (0–38)! Also, midnight (`23:00` and `01:00`) looks "far apart" on a `0–23` number line even though they are both late-night hours!

### 📋 Copy-Paste Prompt 4 (Scale Features & Handle Night Hours)
```text
Stay in your patient mentor role. Explain everything in simple everyday terms.

Before clustering, let's prepare our numeric features properly:
1. Drop "session_id" (just an ID tag, not a behavior).
2. Create one simple helper column called "is_night_login" (1 if login_hour is between 20 and 23 OR between 0 and 4, otherwise 0) so late-night logins like 23:00 and 01:00 are recognized as the same night-shift window.
3. Select our numeric clustering features:
   - is_night_login, failed_attempts_before_success, session_duration_sec, bytes_transferred_mb, unique_ips_last_24h, geo_distance_from_last_login_km
4. Apply Feature Scaling (Standardization / StandardScaler) so every column is on the same fair scale (mean = 0, standard deviation = 1).

Show me:
- A before-vs-after preview (just 3 rows) showing how the numbers look after scaling.
- A super simple everyday analogy explaining WHY scaling is required before clustering (e.g., comparing kilometers vs. pennies).

Do NOT run clustering yet—wait for my next prompt.
```

### ✅ Expected Output
- **Scaled Preview:** Numbers now sit nicely near `-2.0` to `+3.0` instead of `0.5` vs `18,000`.
- **Analogy:** Comparing raw `session_duration_sec` (`14,000`) with `failed_attempts` (`25`) is like measuring height in **millimeters** (`1,750`) and age in **years** (`25`)—without scaling, a clustering algorithm thinks height matters 70x more!

---

## 🎯 Step 5: Find the Best Number of Clusters & Train K-Means

In Unsupervised Learning, we don't always know ahead of time how many groups exist. Let's ask the AI to test `k = 2` through `6` groups and show us why `4` groups fit cleanly!

### 📋 Copy-Paste Prompt 5 (Choose `k` & Run K-Means Clustering)
```text
Stay in your mentor role and keep explanations beginner-friendly.

Now let's run K-Means Clustering on our SCALED features:
1. Test different numbers of clusters (k = 2, 3, 4, 5, 6) and show a simple table or chart of the Silhouette Score (and/or Elbow curve). Explain in 2 plain sentences what Silhouette Score means ("higher = cleaner, tighter groups").
2. Train the final K-Means model with k = 4 clusters (random_state=42) and attach the resulting "cluster" number (0, 1, 2, 3) back onto our clean 210-row dataset.
3. Create a clear scatter plot (for example: Failed Logins vs. Data Transferred MB, colored by cluster) so I can visually see the groups!

Wait for my next step to name and interpret what each cluster means.
```

### ✅ Expected Output
- **Best `k`:** Silhouette Score peaks cleanly around **`k = 4`** (showing 4 distinct behavioral groups).
- **Visual Scatter Plot:** You should see something very similar to this clear separation of the 4 groups:

![Lab 2 Clustering Patterns](../images/lab2_clustering_patterns.png)

### 🧠 How to Understand What the AI Is Saying
- **What did K-Means just do?** Without ever being told what an attack looks like, K-Means measured how similar every session is across all 6 scaled behaviors and sorted all `210` sessions into 4 distinct piles (`Cluster 0`, `Cluster 1`, `Cluster 2`, `Cluster 3`).

---

## 🕵️ Step 6: Profile & Name Each Cluster (SOC Threat Translation)

Right now the clusters are just boring numbers (`0, 1, 2, 3`). Let's turn them into **real cybersecurity personas** and risk levels!

### 📋 Copy-Paste Prompt 6 (Interpret & Name the 4 Clusters)
```text
Act as my Senior SOC Lead mentor. Remember, K-Means only gave us generic numbers (Cluster 0, 1, 2, 3). Let's figure out WHO is inside each cluster!

Task:
1. Group our clean 210 rows by "cluster" and show a summary table with:
   - How many sessions are in each cluster
   - The AVERAGE of: login_hour (and % night logins), failed_attempts_before_success, session_duration_sec, bytes_transferred_mb, unique_ips_last_24h, geo_distance_from_last_login_km, and % mfa_verified = "Yes".
2. Based on those averages, give each cluster a clear Cybersecurity Persona Name and Risk Level (Low, Medium-Watch, High, or Critical), such as:
   - Normal Office-Hours Staff
   - Night / Remote Engineers
   - Brute-Force / Credential Stuffing Attacks
   - Suspected Data Exfiltration (Compromised Account)
3. Explain in simple words how a SOC analyst would respond differently to each of the 4 groups.
```

### ✅ Expected Output
*(Note: Your exact cluster numbers `0, 1, 2, 3` might appear in a different order depending on the AI's random seed, which is totally normal! Match them by their averages:)*

| Typical Cluster Profile | Approx. Size | Avg Failed Logins | Avg Data (MB) | Avg Geo Distance | MFA Verified | SOC Persona & Risk |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Office Hours, Low Data** | ~90–95 | `~0.3` | `~60 MB` | `~18 km` | ~100% Yes | **Normal Office Staff** — 🟢 **Low Risk** |
| **Late Night, Moderate Data** | ~42–45 | `~0.4` | `~440 MB` | `~60 km` | ~100% Yes | **Night / Remote Engineers** — 🟡 **Medium-Watch** (Legit work, monitor) |
| **High Failures, Short, Many IPs** | ~37–40 | `~25` | `~10 MB` | `~4,800 km` | Mostly No | **Brute-Force Attacks** — 🟠 **High Risk** (Block IPs, force password reset) |
| **Late Night, Huge Upload, Far Geo** | ~29–30 | `~5` | `~4,380 MB` | `~7,500 km` | Mostly No | **Suspected Data Exfiltration** — 🔴 **Critical Risk** (Isolate account NOW!) |

### 🧠 How to Understand What the AI Is Saying
- **Look at the difference between Night Engineers vs. Data Exfiltration:** Both work late at night! Without clustering, a simple `"flag everyone who logs in at 2 AM"` rule would annoy your Night Engineers every single night. Clustering separated **440 MB with MFA & local geo** (safe engineers) from **4,380 MB from 7,500 km away without MFA** (data theft!).

---

## 🚨 Step 7: Flag the Top Suspicious Sessions for Action

Let's finish like a real SOC analyst by pulling the exact `session_id`s that need immediate investigation.

### 📋 Copy-Paste Prompt 7 (Actionable SOC Triage List)
```text
Staying in your SOC mentor role, show me the Top 5 highest-risk sessions from the "Suspected Data Exfiltration" cluster and Top 5 from the "Brute-Force" cluster (include session_id, user_role, failed_attempts_before_success, bytes_transferred_mb, geo_distance_from_last_login_km, and mfa_verified).

Write a short 3-bullet "Shift Handoff Summary" I could send to my cybersecurity manager explaining what our clustering model uncovered today.
```

### ✅ Expected Output
A clean triage table with real `session_id`s (e.g., `SES-5xxx`), huge uploads (`4,500–6,800 MB`), `7,000+ km` impossible travel, and a crisp 3-bullet executive handoff summary!

---

## 🛟 Troubleshooting, Follow-Up & Correction Prompts

> **Remember:** If anything looks strange or hard to follow, talk back to the AI! Here are exact follow-up prompts you can copy and paste:

### 1. When the AI Forgot Feature Scaling (Very Common Mistake!)
```text
Wait—did you scale the numeric features using StandardScaler before running K-Means?
If you clustered the raw unscaled numbers, "session_duration_sec" (up to 20,000) will dominate "failed_attempts" (0 to 38). Please re-run Step 4 with StandardScaler first, then re-cluster and show me how much cleaner the 4 groups become!
```

### 2. When the AI Accidentally Deleted Real Attackers During Cleaning
```text
Hold on! Look at the max value of "bytes_transferred_mb" and "failed_attempts_before_success" after your cleaning step.
Did you accidentally remove rows with 30+ failed logins or 4,000+ MB transferred as "outliers"? Those are real cyberattacks, NOT sensor glitches! Keep all bytes <= 100,000 MB and all failed_attempts >= 0, and re-run.
```

### 3. When Two Clusters Got Merged (e.g., Night Engineers + Normal Staff)
```text
Look at the cluster summary—it looks like Night Engineers (login_hour 20–03) got mixed up because 23:00 and 01:00 look numerically far apart (23 vs 1).
Did you create the "is_night_login" helper column (1 for hours 20–23 or 0–4, else 0) before scaling and clustering? Please add that feature and re-run K-Means so night-shift behavior groups cleanly!
```

### 4. When You Don't Understand a Metric or Chart
```text
Pause! I'm an absolute beginner and I don't understand what [e.g., "Silhouette Score = 0.58" or "Standard Deviation = 1"] means here.
Please explain it in 3 plain-English sentences with zero math symbols, using a simple everyday example.
```

---

## 🎉 Course Complete!

Look at everything you accomplished without writing a single line of Python manually:
1. You learned the difference between **AI, Machine Learning, Deep Learning, and Generative AI**.
2. You practiced **Supervised Classification** (Lab 1: Phishing Detection) and **Unsupervised Clustering** (Lab 2: SOC Anomaly Detection).
3. You mastered the most important real-world ML skills: **auditing messy data, separating glitches from real threats, encoding, scaling, Train/Test splitting, and verifying AI outputs**.

⬅️ **Review Foundations:** [Module 1: AI, ML, DL & GenAI Foundations](./01-foundations-ai-ml-dl-genai.md) | 🏠 **[Course Home](../README.md)**
