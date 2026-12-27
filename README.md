<div align="center">

# 🤖 Job Applying Agent

### An Autonomous AI Agent That Reads Your Job Leads, Filters What Matters, and Applies For You

[![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![Gemini](https://img.shields.io/badge/Google%20Gemini-LLM-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](#)
[![LangChain](https://img.shields.io/badge/LangChain-AI%20Agent-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](#)
[![Gmail](https://img.shields.io/badge/Gmail-Automated-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](#license)
[![Maintained](https://img.shields.io/badge/Maintained-yes-success?style=for-the-badge)](#)

**Reads incoming job-lead emails, uses an LLM to decide which jobs are actually relevant, drafts a personalized application, and sends it — fully autonomously.**

</div>

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Workflow](#-workflow)
- [Workflow Diagram](#-workflow-diagram)
- [Architecture Diagram](#-architecture-diagram)
- [Screenshots](#-screenshots)
- [Sample Output](#-sample-output)
- [Installation](#-installation)
- [Usage](#-usage)
- [Customization](#-customization)
- [Project Structure](#-project-structure)
- [Skills Demonstrated](#-skills-demonstrated)
- [Future Improvements](#-future-improvements)
- [FAQ](#-faq)
- [Troubleshooting](#-troubleshooting)
- [License](#-license)
- [Author](#-author)

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 🧭 Overview

**Job Applying Agent** is an autonomous, LLM-powered job-application pipeline built entirely with **n8n** and **Google Gemini**. It watches a Gmail inbox for incoming job-lead digests, breaks them into individual postings, uses an AI classifier to decide which ones are actually relevant to a target profile, then uses a second AI chain to **write a tailored application email** and a third to **extract the correct recipient address** — before sending it automatically via Gmail.

> [!TIP]
> This project demonstrates a real **agentic AI pipeline**: multiple chained LLM calls, each with a distinct, narrow responsibility (classify → generate → extract), orchestrated declaratively in n8n rather than hand-rolled in application code.

The workflow is organized into two logical stages, exactly as laid out on the canvas:

| Stage | Color | Purpose |
|---|---|---|
| 🟢 **Handle the Data** | Green | Ingest the email, split it into individual job listings, classify each with AI, filter for the relevant ones |
| 🔴 **Generate the Email** | Red | Draft a personalized application for each relevant job and send it via Gmail |

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## ✨ Features

| Icon | Feature | Description |
|:---:|---|---|
| 📬 | **Gmail Polling Trigger** | Automatically watches the inbox for new job-lead emails on a schedule. |
| ✂️ | **Smart Text Splitting** | Breaks a single digest email into individual job postings. |
| 🧠 | **AI Job Classification** | Uses Gemini to label each posting `Useful:yes` / `Useful:no` against a target profile. |
| 🧹 | **Relevance Filtering** | Automatically discards postings the AI marks as not relevant. |
| ✍️ | **AI Cover-Letter Generation** | Gemini drafts a personalized, ready-to-send job application per posting. |
| 📧 | **AI Email Extraction** | A dedicated LLM chain pulls the correct recipient address out of the raw listing. |
| ✅ | **Address Check** | Stops any address that is missing or does not appear in the listing. |
| 🚀 | **Automated Sending** | Sends the application through Gmail, with a test mode that delivers to your own inbox first. |
| 🔗 | **Multi-Chain AI Orchestration** | Three separate, purpose-built LLM chains working in sequence — a true agentic pipeline. |

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## ⚙️ Workflow

The pipeline is composed of **two stages and 10 functional nodes**.

### 🟢 Stage 1 — Handle the Data

#### 1️⃣ Gmail Trigger
> **Node:** `Gmail Trigger`

Polls the inbox every minute using the search filter `subject:JOBS!!`, catching digest emails that bundle multiple job listings together.

#### 2️⃣ Edit Fields
> **Node:** `Edit Fields`

Splits the raw email body on a divider line and a set of asterisks, turning one long block of text into an **array of individual job-listing strings**.

#### 3️⃣ Split Out
> **Node:** `Split Out`

Converts that array into **separate n8n items** — one item per job listing — so each can be processed independently downstream.

#### 4️⃣ Basic LLM Chain — Job Classifier
> **Node:** `Basic LLM Chain` (+ `Google Gemini Chat Model`)

For each listing, the agent is prompted as a **"job classifier"** with a fixed candidate profile (AI / Machine Learning / Data Analysis / Product Innovation). It returns the original job text annotated with either:

```
Useful:yes
```
or
```
Useful:no
```

#### 5️⃣ One item per job
> **Node:** `One item per job` (Code)

The model can return several listings in one answer. This node turns each listing into **its own item**, so every job keeps its own verdict and its own recipient, even when the digest has no separators.

#### 6️⃣ Filter
> **Node:** `Filter`

Keeps only the items whose text **contains `Useful:yes`**, discarding everything the classifier deemed irrelevant.

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

### 🔴 Stage 2 — Generate the Email

#### 7️⃣ Basic LLM Chain1 — Application Writer
> **Node:** `Basic LLM Chain1` (+ `Google Gemini Chat Model1`)

Prompted as a **"professional job application agent"**, this chain writes a complete, ready-to-send cover letter for the filtered job listing — filling in the job title, company name, and a personalized line referencing details pulled from the original posting. A strict system instruction forces it to output **only the email body**, with no AI commentary.

#### 8️⃣ Basic LLM Chain2 — Recipient Extractor
> **Node:** `Basic LLM Chain2` (+ `Google Gemini Chat Model2`)

A second, narrowly-scoped chain re-reads the original filtered listing and is prompted purely as a **"text extractor"**: pull out the recipient's email address (or return `Not found` if none exists).

#### 9️⃣ Valid address
> **Node:** `Valid address` (Filter)

Lets an application through only when the extracted text is a real email address **and** appears in the original listing. `Not found` and invented addresses stop here.

#### 🔟 Gmail — Send
> **Node:** `Gmail`

Sends the final email:
- **To:** your own inbox in test mode (the default), or the address returned by `Basic LLM Chain2` once you go live
- **Subject:** `Job application`, with the intended recipient added in test mode
- **Body:** the cover letter generated by `Basic LLM Chain1`

> [!IMPORTANT]
> Splitting "write the application" and "extract the email address" into **two independent LLM chains** keeps each prompt focused and dramatically improves reliability compared to asking one model to do both at once.

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 🔀 Workflow Diagram

```mermaid
flowchart LR
    subgraph Green["🟢 Handle the Data"]
        A[📬 Gmail Trigger] --> B[✂️ Edit Fields]
        B --> C[🔀 Split Out]
        C --> D[🧠 Basic LLM Chain<br/>Classifier]
        D --> P[🧩 One item per job]
        P --> E[🧹 Filter<br/>Useful:yes only]
    end

    subgraph Red["🔴 Generate the Email"]
        F[✍️ Basic LLM Chain1<br/>Write Application]
        G[📧 Basic LLM Chain2<br/>Extract Recipient]
        V[✅ Valid address]
        H[🚀 Gmail<br/>Send]
    end

    E --> F
    F --> G
    G --> V
    V --> H

    style Green fill:#123524,stroke:#00c853,stroke-width:2px,color:#fff
    style Red fill:#3a1414,stroke:#e94560,stroke-width:2px,color:#fff
```

## 🏗️ Architecture Diagram

```mermaid
graph TD
    subgraph Source["📥 Data Source"]
        S1[Gmail Inbox<br/>subject:JOBS!!]
    end

    subgraph Classify["🧠 Classification Layer"]
        C1[Split into listings]
        C2[Google Gemini<br/>Job Classifier]
        C3[Filter: Useful:yes]
    end

    subgraph Generate["✍️ Generation Layer"]
        G1[Google Gemini<br/>Application Writer]
        G2[Google Gemini<br/>Email Extractor]
    end

    subgraph Output["📤 Delivery"]
        O1[(Gmail<br/>Send Message)]
    end

    S1 --> C1 --> C2 --> C3
    C3 --> G1
    C3 --> G2
    G1 -->|Cover Letter| O1
    G2 -->|Recipient Address| O1

    style Source fill:#1a1a2e,stroke:#0f3460,color:#fff
    style Classify fill:#123524,stroke:#00c853,color:#fff
    style Generate fill:#3a1414,stroke:#e94560,color:#fff
    style Output fill:#0f3460,stroke:#4285F4,color:#fff
```

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 🖼️ Screenshots

The full workflow after a successful run:

![n8n workflow after a successful run](./workflow.jpeg)

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 📋 Sample Output

**Classifier stage** — the AI labels each listing pulled from the digest email:

| Job Listing (excerpt) | Verdict |
|---|:---:|
| Data Analyst – City Pulse Tech | ✅ `Useful:yes` |
| Digital Product Manager – Digital Scoop Tech | ✅ `Useful:yes` |
| Machine Learning Engineer – State Tech | ✅ `Useful:yes` |
| UX Writer – Horizon Tech | ❌ `Useful:no` |
| Tech Lead – Urban Tech | ❌ `Useful:no` |
| Cybersecurity Analyst – National Tech | ❌ `Useful:no` |

**Generation stage** — a sample application drafted for one of the `Useful:yes` listings:

```text
Hello Sarah Martinez,

My name is [Your Name]. I am writing to express my strong interest in
applying for a position as a Data Analyst at City Pulse Tech. I'm
passionate about applying cutting-edge technologies to solve real-world
problems and drive innovation — and I believe my skills and background
align closely with your needs.

I am currently pursuing a Bachelor's degree in Artificial Intelligence at
Menoufia University. My expertise covers machine learning, deep learning,
computer vision, and natural language processing, and I am proficient in
Python, TensorFlow, PyTorch, OpenCV, and Scikit-learn.

I read about your job offer, which says you need a data sleuth to uncover
patterns in large datasets, and that you want someone proficient in
Python, SQL, and data visualization.

It'd be an honor to me to apply to your beloved company.

My Email: your.email@example.com
My phone number: +20XXXXXXXXXX

Thank you so much.

Cheers,
[Your Name]
```

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 🛠️ Installation

### Prerequisites

- A running instance of [n8n](https://n8n.io) (Cloud, Desktop, or self-hosted)
- A **Gmail account** with the Gmail API enabled and OAuth2 credentials
- A **Google Gemini (PaLM) API** key/credential

### Steps

1. **Download** the workflow file: [`Job_Applying_Agent.json`](./Job_Applying_Agent.json)
2. Open your **n8n editor**.
3. Click **Workflows → Import from File**.
4. Select `Job_Applying_Agent.json`.
5. Open the **Gmail Trigger** and **Gmail** nodes and select/create your **Gmail OAuth2** credential.
6. Open each **Google Gemini Chat Model** node and select/create your **Google Gemini (PaLM) API** credential, then pick a model that is currently available.
7. Open **Basic LLM Chain1** and replace `YOUR NAME`, the education and skills, the email and the phone number with your own.
8. Open the **Gmail** node and put your own address in **To**. The workflow starts in test mode, so every application goes to that inbox.
9. Update the Gmail Trigger's search filter and the classifier prompt's target profile to match your own criteria (see [Customization](#-customization)).
10. Run it once and read the test emails. To go live, set **To** to `{{ $json.text.trim() }}`, change the subject to `Job application`, then save and **activate** the workflow.

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## ▶️ Usage

1. Send yourself (or forward) a digest email whose subject matches your trigger filter (default: `subject:JOBS!!`), containing one or more job listings.
2. The **Gmail Trigger** picks it up automatically (polls every minute).
3. The workflow splits the digest into individual listings and classifies each with Gemini.
4. Listings marked `Useful:no` are dropped; only relevant ones continue.
5. For each relevant listing, the agent:
   - Drafts a tailored application email.
   - Extracts the correct recipient address.
   - Checks that the address really appears in the listing.
   - Sends the email via Gmail: to your own inbox in test mode, to the recruiter once you go live.
6. Check your **Gmail Sent folder** to review the applications that went out.

> [!WARNING]
> Because sending is fully automated, keep the workflow in **test mode** until you have read the emails it writes. Only then point it at real recruiter contacts.

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 🎛️ Customization

### 📬 Change What Triggers the Agent
Open the **Gmail Trigger** node and edit the `filters.q` search query (e.g. `subject:JOBS!!`) to match your own labeling convention, or switch to a Gmail label filter.

### 🧠 Change the Candidate Profile
Open the **Basic LLM Chain** (classifier) node and edit the prompt's target interests (currently *Artificial Intelligence, Machine Learning, Data Analysis, Product Innovation*) to match your own field.

### ✍️ Change the Application Template
Open **Basic LLM Chain1** and edit the template text — swap in your own name, university, skills, contact details, and tone.

### 📧 Change the Sending Behavior
Open the **Gmail** node to change the subject line, add CC/BCC, attach a resume file, or switch to a different email-sending node (e.g. **SMTP**, **Outlook**).

### 🔀 Change the Splitting Logic
If your digest emails use a different separator between listings, update the `.split(...)` logic inside the **Edit Fields** node.

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 📁 Project Structure

```
job-applying-agent/
│
├── Job_Applying_Agent.json     # n8n workflow export (import this into n8n)
├── README.md                   # Project documentation (this file)
├── workflow.jpeg               # Screenshot of the workflow after a successful run
│
└── LICENSE                      # MIT License
```

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 🧠 Skills Demonstrated

| Skill | Applied In |
|---|---|
| 🤖 **Agentic AI Orchestration** | Three chained, purpose-specific LLM calls (classify → generate → extract) |
| 📬 **Email Automation** | Gmail Trigger + Gmail Send nodes |
| 🧠 **Prompt Engineering** | Role-based system prompts for classification, writing, and extraction |
| 🔀 **Data Transformation** | Splitting digest text into discrete, processable items |
| 🧹 **Conditional Filtering** | Rule-based filtering on AI-generated labels |
| 🔗 **Multi-Model Integration** | Google Gemini via LangChain nodes in n8n |
| 🧩 **No-Code / Low-Code Automation** | Entire agent built visually in n8n |

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 🚀 Future Improvements

- [ ] 📎 **Resume attachment** — automatically attach a tailored PDF resume to each email
- [ ] 🗂️ **Application tracking** — log every sent application to a Google Sheet / Airtable / Notion database
- [ ] 🎯 **Configurable scoring** — replace binary yes/no with a relevance score + threshold
- [ ] 🧪 **Duplicate detection** — avoid re-applying to the same company/role twice
- [ ] ⏱️ **Rate limiting & scheduling** — throttle sends to avoid looking automated
- [ ] 🧑‍💼 **Human-in-the-loop approval** — Slack/Telegram approval step before sending
- [ ] 🌍 **Multi-source ingestion** — pull listings from LinkedIn, Indeed, or job boards via API in addition to email
- [ ] 📊 **Analytics dashboard** — track response rates and application outcomes

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## ❓ FAQ

<details>
<summary><strong>Does this agent actually send real emails on its own?</strong></summary>
<br>
Not by default: it starts in test mode and sends everything to your own inbox. Once you go live and activate it, the workflow will autonomously send generated application emails via the connected Gmail account for any listing the AI classifies as relevant. Review the Customization and Usage sections before activating against real inboxes.
</details>

<details>
<summary><strong>Can I use a different LLM instead of Google Gemini?</strong></summary>
<br>
Yes. Swap the <code>Google Gemini Chat Model</code> nodes for any other n8n LangChain-compatible chat model node (e.g. OpenAI, Anthropic, Azure OpenAI) — the Basic LLM Chain nodes are model-agnostic.
</details>

<details>
<summary><strong>What format does the source email need to be in?</strong></summary>
<br>
Any email that lists the jobs as text. The Edit Fields node splits on a divider line and asterisks when they are there; when they are not, the classifier and the One item per job node separate the listings.
</details>

<details>
<summary><strong>What happens if no email address can be found in a listing?</strong></summary>
<br>
The recipient-extraction chain returns "Not found", and the Valid address node stops that item, so nothing is sent.
</details>

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 🧯 Troubleshooting

| Issue | Possible Cause | Solution |
|---|---|---|
| ❌ Trigger never fires | Search filter doesn't match incoming subject | Verify `filters.q` in the Gmail Trigger matches your email subject exactly |
| ⚠️ Classifier mislabels jobs | Prompt profile too vague/broad | Make the target profile description in Basic LLM Chain more specific |
| 🔀 Split produces one giant item | Separator string doesn't match source formatting | Adjust the `.split(...)` delimiters in the Edit Fields node |
| 📭 No emails sent despite relevant jobs | Filter condition too strict / casing mismatch | Check `caseSensitive` setting and exact match string `Useful:yes` |
| 📧 Wrong or missing recipient | Listing has no clear email address | The Valid address node skips these items; check that the listing contains the address as plain text |
| 🔑 Gemini API errors | Invalid or expired API credential | Reconnect the Google Gemini (PaLM) API credential in n8n |

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 📄 License

This project is licensed under the **MIT License** — free to use, modify, and distribute.

```
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files, to deal in the Software
without restriction, including without limitation the rights to use, copy,
modify, merge, publish, distribute, sublicense, and/or sell copies of the
Software, subject to the following conditions...
```

See [`LICENSE`](./LICENSE) for full details.

![divider](https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif)

## 👤 Author

<div align="center">

**Sherif Mohamed**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sherif-mohamed8)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sherif-mohamed8)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://sherif-mohamed-ai.vercel.app/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sherif.mohamed82004@gmail.com)

<sub>⭐ If you found this project useful, consider giving it a star!</sub>

</div>
