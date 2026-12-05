<div align="center">

# Khayest Aman

### AI Automation Developer

**Building practical AI-powered workflows that automate real business processes.**

<p align="center">
  <a href="#"><img src="https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n"></a>
  <a href="#"><img src="https://img.shields.io/badge/OpenAI-AI_Integration-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI"></a>
  <a href="#"><img src="https://img.shields.io/badge/JavaScript-Workflow_Logic-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"></a>
  <a href="#"><img src="https://img.shields.io/badge/REST_APIs-Integration-009688?style=for-the-badge" alt="REST APIs"></a>
  <a href="#"><img src="https://img.shields.io/badge/Webhooks-Event_Driven-2496ED?style=for-the-badge" alt="Webhooks"></a>
</p>

<br>

*AI Automation · LLM Workflows · Business Process Automation · Agentic Systems*

</div>

---

## About Me

I build **AI-powered automation workflows** that connect language models, APIs, business logic, and operational tools to solve practical business problems.

My current focus is **n8n workflow automation, OpenAI integration, REST APIs, webhooks, JavaScript-based workflow logic, structured AI outputs, tool-using agents, and human-in-the-loop systems**.

I focus on complete workflows rather than isolated AI demos — taking data through **intake → processing → validation → decision → integration → action**, while using deterministic logic where reliability matters and AI where language understanding or reasoning adds value.

My portfolio currently includes **sales automation, AI-assisted customer support, intelligent document processing, multi-agent business development orchestration, and retrieval-augmented (RAG) question answering**. I'm continuing to expand into more advanced agentic, retrieval-based, and production-oriented automation.

---

## Featured Work

###  [Multi-Agent Business Development System](https://github.com/Khayest/multi-agent-business-development)

**Multi-agent business development automation with AI orchestration, CRM integration, and personalized outreach.**

Built a modular n8n system that processes an Ideal Customer Profile (ICP) and coordinates specialized **Prospecting, RevOps, and SDR subagents**. The workflow passes structured prospect data between components, creates CRM records in Pipedrive, generates personalized Gmail drafts, and returns a structured execution result.

**Engineering highlights:**  
`Multi-Agent Orchestration` · `Tool Calling` · `Reusable Subworkflows` · `Structured Data Handoff` · `CRM Integration` · `AI Outreach Drafting` · `Bounded Agent Behavior` · `Human-in-the-Loop`

**Stack:** `n8n` · `OpenAI` · `Pipedrive` · `Google Drive` · `Gmail`

**Verified:** Controlled end-to-end execution completed successfully with CRM creation, personalized draft generation, structured results, and success routing.

**[View Case Study →](https://github.com/Khayest/multi-agent-business-development)**

---

###  [Policy Q&A Assistant: RAG Workflow in n8n](https://github.com/Khayest/northstar-rag-policy-assistant)

**Retrieval-augmented question answering over company policy PDFs, with sourced answers and a safe "not found" response.**

Built a two-workflow n8n system. The first workflow reads policy PDFs, extracts and chunks the text, and embeds each chunk with Gemini. The second embeds a question, retrieves the three most similar chunks by cosine similarity, and asks Gemini to answer **only** from those chunks, naming the policy it used. When the documents don't contain the answer, it says so instead of guessing.

**Engineering highlights:**  
`RAG` · `Embeddings` · `Vector Search` · `Document Chunking` · `Grounded Answers` · `Source Citation` · `Error Handling`

**Stack:** `n8n` · `Gemini API` · `JavaScript` · `Local JSON Vector Store`

**Tested:** 11 questions (answerable, not covered by the documents, and one instruction-injection attempt) behaved as expected after one fix; full results and limits are in the repository. Portfolio demo built on fictional sample policies, not client work.

**[View Case Study →](https://github.com/Khayest/northstar-rag-policy-assistant)**

---

###  [AI Lead Qualification & CRM Automation](https://github.com/Khayest/ai-lead-qualification-crm)

**Automated lead intake, qualification, and CRM routing for sales workflows.**

Built an end-to-end n8n workflow that receives leads through a webhook, validates and normalizes incoming data, detects duplicates, calculates a deterministic lead score, and classifies prospects as **Hot, Warm, or Cold**.

**Engineering highlights:**  
`Webhook Intake` · `Data Validation` · `Duplicate Detection` · `Lead Scoring` · `Conditional Routing` · `CRM Storage` · `Hot Lead Alerts`

**Stack:** `n8n` · `JavaScript` · `Google Sheets` · `Gmail`

**[View Case Study →](https://github.com/Khayest/ai-lead-qualification-crm)**

---

###  [AI Customer Support Triage & Response Assistant](https://github.com/Khayest/ai-customer-support-triage)

**AI-assisted ticket triage, prioritization, and response preparation for customer support workflows.**

Built an end-to-end n8n workflow that receives support tickets through a webhook, validates and normalizes incoming data, uses OpenAI to classify and analyze each ticket, stores structured results in a support queue, and escalates **High** and **Urgent** priority cases for human review.

**Engineering highlights:**  
`AI Classification` · `Structured LLM Output` · `Sentiment Analysis` · `Priority Routing` · `Response Drafting` · `Human-in-the-Loop`

**Stack:** `n8n` · `OpenAI` · `JavaScript` · `Google Sheets` · `Gmail`

**[View Case Study →](https://github.com/Khayest/ai-customer-support-triage)**

---

###  [AI Document Processing & Data Extraction](https://github.com/Khayest/ai-document-processing)

**AI-assisted invoice extraction, validation, and exception routing for document-processing workflows.**

Built an end-to-end n8n workflow that processes invoice PDFs, extracts structured invoice data using OpenAI, applies deterministic validation rules to financial fields, and automatically routes invoices based on validation results. Valid invoices are stored separately, while exceptions are sent to a **human-review queue** with an automated review alert.

**Engineering highlights:**  
`PDF Extraction` · `Structured AI Extraction` · `Financial Validation` · `Conditional Routing` · `Exception Handling` · `Human Review`

**Stack:** `n8n` · `OpenAI` · `JavaScript` · `Google Sheets` · `Gmail`

**[View Case Study →](https://github.com/Khayest/ai-document-processing)**

---

## Technical Toolbox

**AI & Automation**  
`OpenAI` `Gemini API` `n8n` `LLM Workflows` `Prompt Design` `Structured AI Output` `Tool Calling` `Multi-Agent Orchestration` `RAG` `Embeddings` `Human-in-the-Loop`

**Workflow Engineering**  
`JavaScript` `JSON` `Data Validation` `Data Transformation` `Conditional Routing` `Deterministic Business Logic` `Exception Handling` `Reusable Subworkflows`

**Integrations & Data**  
`REST APIs` `Webhooks` `Google Sheets` `Google Drive` `Gmail` `Pipedrive` `OAuth`

**Development & Delivery**  
`GitHub` `Workflow Testing` `Debugging` `Technical Documentation` `Public Artifact Sanitization`

---

## What I Build

- **AI-powered business workflows** — combining LLM capabilities with deterministic business logic to automate practical operational processes.

- **Agentic & multi-step automation** — coordinating AI agents, specialized subworkflows, external tools, and structured outputs across larger business processes.

- **Lead & sales automation** — lead intake, validation, qualification, scoring, CRM operations, outreach preparation, and notifications.

- **AI-assisted support systems** — ticket classification, prioritization, sentiment analysis, response drafting, escalation, and human review.

- **Intelligent document workflows** — extracting structured information from business documents, validating results, handling exceptions, and routing uncertain cases for review.

- **API & webhook integrations** — connecting applications and services through REST APIs, webhooks, OAuth, and structured JSON data.

- **Human-in-the-loop AI systems** — using AI for reasoning and assistance while keeping sensitive, uncertain, or consequential actions under appropriate human control.

---

## Currently Building

I'm expanding from individual AI automations and multi-agent workflows toward more advanced **retrieval-based, API-driven, and production-oriented AI systems**.

Current areas of development:

- **RAG & knowledge systems** — built a first RAG demo with embeddings, vector search, and grounded, sourced answers; next step is moving from a local vector file to a vector database such as Supabase (pgvector).
- **Agentic AI** — improving tool-using agents through better context design, scoped capabilities, and structured outputs.
- **API-driven automation** — developing deeper experience with REST APIs, authentication, OAuth, and external service integrations.
- **Reliable AI workflows** — improving validation, fallback paths, evaluation, observability, and workflow resilience.
- **Production-oriented automation** — strengthening security, maintainability, testing, and deployment practices.

My upcoming projects will continue the same portfolio approach:

**build → test → verify → sanitize → document**

---

## Let's Connect

I'm interested in opportunities involving **AI automation, workflow automation, LLM-powered applications, agentic systems, API integrations, and business process automation**.

I'm open to:

- **AI Automation Developer opportunities**
- **Junior / entry-level AI automation roles**
- **Freelance automation projects**
- **Workflow and API integration projects**
- **Collaborating on practical AI applications**

If you're working on a process that involves repetitive tasks, disconnected tools, manual data handling, or opportunities for AI-assisted automation, I'd be interested in discussing how it could be automated.

<p align="center">
  <a href="https://github.com/Khayest">
    <img src="https://img.shields.io/badge/GitHub-Khayest-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
</p>

<!-- Add LinkedIn here when ready -->
<!-- Add a professional email/contact method here when ready -->

---

<div align="center">

### Building practical automation, one workflow at a time.

**AI Automation · n8n · OpenAI · APIs · JavaScript**

</div>
