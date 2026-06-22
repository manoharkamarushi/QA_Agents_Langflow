# AI QA Bug Report Classifier 🐞📊

An automated, specialized AI triaging workflow built in Langflow that standardizes raw, unstructured bug reports into high-fidelity defect logs with structured classifications, categories, and reproduction confidence scores.

## Overview

This directory contains the Langflow JSON configuration file:
* **JSON File Name:** `AI QA Bug report classifier.json`
* **Last Tested Langflow Version:** `1.10.0`
* **Core Goal:** Standardize defect triaging by automatically classifying bugs by severity and category while assessing reproduction confidence.

---

## Visual Graph Architecture

![Langflow Workflow Screenshot](flow_screenshot.png)

The workflow routes raw bug text inputs dynamically through a prompt engineering template node and feeds the resulting formatted instruction directly to a Groq LLM node.

```mermaid
graph TD
    %% Node Definitions
    ChatInput["💬 Chat Input<br><i>(ChatInput-UwBVv)</i>"]
    PromptTemplate["📝 Prompt Template<br><i>(Prompt Template-gPADl)</i>"]
    GroqModel["🧠 Groq Model<br><i>(GroqModel-8FeqK)</i>"]
    ChatOutput["📢 Chat Output<br><i>(ChatOutput-xKpq8)</i>"]

    %% Edges
    ChatInput -->|message ➔ bug_report| PromptTemplate
    PromptTemplate -->|prompt ➔ system_message| GroqModel
    ChatInput -.->|Automatic User message injection| GroqModel
    GroqModel -->|text_output ➔ input_value| ChatOutput
```

---

## Detailed Node Specifications

### 1. Chat Input (`ChatInput-UwBVv`)
* **Type:** `ChatInput`
* **Outputs:** `message` (Type: `Message`)
* **Configuration:**
  * **Sender Type:** `User` (default)
  * **Sender Name:** `User` (default)
  * **Store Messages:** `True` (stores history using session/context IDs)
  * **Supported File Inputs:** `csv`, `json`, `pdf`, `txt`, `md`, `mdx`, `yaml`, `yml`, `xml`, `html`, `htm`, `docx`, `py`, `sh`, `sql`, `js`, `ts`, `tsx`, `jpg`, `jpeg`, `png`, `bmp`, `image`.

### 2. Prompt Template (`Prompt Template-gPADl`)
* **Type:** `PromptComponent`
* **Inputs:** 
  * `{bug_report}` (dynamic string variable mapped from the Chat Input)
* **Template Content:**
  ```text
  You are a Senior QA Lead with 15 years of experience triaging bugs across web, mobile, and API platforms.  

  CLASSIFICATION RULES: 
  - CRITICAL: System down, data loss, security breach, payment failures - affects all users 
  - HIGH: Major feature broken, no workaround, affects >30% of users 
  - MEDIUM: Feature partially broken, workaround exists, affects <30% of users 
  - LOW: Cosmetic, typo, minor UX issue, affects <5% of users  

  CATEGORIES: 
  - UI/UX: Visual, layout, styling, responsiveness, accessibility 
  - FUNCTIONAL: Business logic, workflow, calculations, validations 
  - PERFORMANCE: Slow load, timeout, memory leak, high CPU 
  - SECURITY: Authentication, authorization, data exposure, injection 
  - DATA: Data loss, corruption, incorrect values, sync issues 
  - INTEGRATION: API failures, third-party service issues, webhook problems 
  - INFRASTRUCTURE: Server errors, deployment issues, environment problems

  Analyze the following bug report and provide a STRUCTURED response:  
  BUG REPORT: {bug_report}

  ### Reproduction Confidence 
  - ** Steps Clear :** [Yes / No-what's missing] 
  - ** Environment Specified :** [Yes /No] 
  - ** Frequency :** [Always / Intermittent / Once]  

  ### Similar Known Issues 
  - [Reference any common patterns you recognize]
  ```

### 3. Groq Model (`GroqModel-8FeqK`)
* **Type:** `GroqModel`
* **Inputs:** 
  * `system_message` (receives the evaluated Prompt from the Prompt Template)
* **Configuration:**
  * **Groq API Base:** `https://api.groq.com`
  * **API Key Variable:** `GROQ_API_KEY` (loads dynamically from credentials/environment)
  * **Temperature:** `0.1` (low temperature to enforce rigid rule matching and prevent hallucinated classifications)
  * **Stream:** `False`
  * **Available Models in List:** 
    * `qwen/qwen3.6-27b`
    * `llama-3.1-8b-instant`
    * `meta-llama/llama-4-scout-17b-16e-instruct`
    * `groq/compound-mini`
    * `openai/gpt-oss-20b`
    * `groq/compound`
    * `qwen/qwen3-32b`
    * `openai/gpt-oss-120b`
    * `allam-2-7b`
    * `llama-3.3-70b-versatile`

### 4. Chat Output (`ChatOutput-xKpq8`)
* **Type:** `ChatOutput`
* **Inputs:** `input_value` (receives `text_output` from the Groq model)
* **Configuration:**
  * **Sender Type:** `Machine`
  * **Sender Name:** `AI`
  * **Data Template:** `{text}` (Default placeholder format)
  * **Basic Clean Data:** `True` (cleans trailing spaces/special formatting characters prior to printing)

---

## Triaging Schema Structure

Every input bug report is categorized against the following taxonomy:

### Severity Thresholds
1. **CRITICAL:** Affects all users; system down, data loss, security breach, or payment pipeline failure.
2. **HIGH:** Affects >30% of users; major feature broken with no available workaround.
3. **MEDIUM:** Affects <30% of users; feature partially broken with a known/available workaround.
4. **LOW:** Affects <5% of users; cosmetic bugs, typos, and minor UX inconsistencies.

### Defect Categories
* `UI/UX`, `FUNCTIONAL`, `PERFORMANCE`, `SECURITY`, `DATA`, `INTEGRATION`, `INFRASTRUCTURE`.

---

## Import and Setup Instructions

1. Start your local Langflow instance:
   ```bash
   langflow run
   ```
2. Navigate to your Langflow playground dashboard (`http://localhost:7860`).
3. Click **New Project** ➔ **Upload File** ➔ Select `AI QA Bug report classifier.json`.
4. Locate the **Groq** component node:
   * Paste your Groq API Key into the `api_key` input.
   * Choose a model from the dropdown list (e.g., `llama-3.3-70b-versatile`).
5. Open the **Playground** chat window, paste your raw defect description, and watch it structure your report instantly!
