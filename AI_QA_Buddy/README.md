# AI QA Buddy 🤖🧪

An interactive conversational AI agent specifically designed for QA Engineers. It functions as a virtual QA assistant, answering domain-specific testing queries, debugging logic, generating test cases, and providing best practices based on 15 years of industry experience.

## Overview
This directory contains the Langflow JSON export for **AI QA Buddy**, which defines the visual execution graph of the agent.

* **File Name:** `AI QA Buddy.json`
* **Agent Description:** A dedicated QA chatbot configured with specialized context guidelines to respond exclusively to software testing, quality assurance, automation, and validation queries.

## Langflow Graph Architecture

![Langflow Workflow Screenshot](flow_screenshot.png)

The workflow consists of a clean, linear, and efficient conversational flow:

```mermaid
graph LR
    ChatInput[💬 Chat Input] --> GroqModel[🧠 Groq Model]
    GroqModel --> ChatOutput[📢 Chat Output]
```

### Components

1. **Chat Input (`ChatInput-UwBVv`)**
   * Captures message inputs from the Playground.
   * Handles files and chat history storage options.

2. **Groq Language Model (`GroqModel-8FeqK`)**
   * **Base URL:** `https://api.groq.com`
   * **System Persona:** 
     > *"You are an QA Engineer with 15 years of experience and you answer questions only related to QA"*
   * **Default Model:** `openai/gpt-oss-120b` (Configurable to other Groq-supported LLMs like `llama-3.3-70b-versatile`, `llama-3.1-8b-instant`, etc.)
   * **Inference Settings:** Temperature `0.1` (optimized for low creativity and high factual correctness in technical QA guidelines).

3. **Chat Output (`ChatOutput-xKpq8`)**
   * Renders the generated response back to the playground/user interface.
   * Handles token tracking and conversation context persistence.

## How to Import and Use

1. Run your local **Langflow** server or navigate to your Langflow cloud workspace.
2. Click on **New Project** -> **Import from File**.
3. Select and upload [AI QA Buddy.json](AI%20QA%20Buddy.json).
4. Configure your `api_key` in the Groq component settings.
5. Click **Playground** to start interacting with your 15-year experienced QA assistant.
