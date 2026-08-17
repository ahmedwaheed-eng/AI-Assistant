#  Ahmed Waheed — AI Assistant (RAG-Powered Telegram Bot)

An automated, RAG-powered AI assistant built with **n8n**, **Supabase (pgvector)**, and **Google Gemini** that answers questions about my work, experience, and past projects — and can even book meetings directly on Google Calendar.

---

##  Overview

This project is a personal AI agent that represents me (Ahmed Waheed) on Telegram. It uses **Retrieval-Augmented Generation (RAG)** to answer questions accurately based only on real information I've provided — no hallucinated facts, no made-up numbers.

The system is built from **two connected n8n workflows**:

1. **Data Ingestion Pipeline** — watches a Google Drive folder for new/updated PDFs, extracts the text, splits it into chunks, generates embeddings, and stores everything in a Supabase vector database.
2. **AI Agent Pipeline** — a Telegram bot that receives messages, retrieves relevant context from the Supabase vector store, and replies naturally using Google Gemini — while also being able to schedule meetings on Google Calendar when a visitor wants to book a call.

---

##  How It Works

### 1️ Workflow: PDF → Supabase (Knowledge Base Builder)
`convert_pdf_to_supbase.json`

- **Trigger:** Google Drive folder watcher (checks hourly for new/updated files)
- **Steps:**
  - Download the updated file from Drive
  - Extract raw text from the PDF
  - Split text into chunks (200 chars, 20 overlap) using a Recursive Character Text Splitter
  - Generate embeddings with **Google Gemini Embeddings**
  - Insert vectors + metadata into a **Supabase** `documents` table (pgvector)

This keeps the AI agent's knowledge base always up to date — just drop a new PDF into the Drive folder, and it's automatically ingested.

### 2️ Workflow: Telegram AI Agent (RAG + Calendar Booking)
`AI_Ahmed_waheed_automation.json`

- **Trigger:** Telegram message
- **Steps:**
  - Message goes to a LangChain **AI Agent** node powered by **Google Gemini**
  - The agent retrieves relevant context from the **Supabase Vector Store** (used as a callable tool)
  - It keeps short-term conversation memory (buffer window) per session
  - If the user wants to book a meeting, the agent collects name, contact info, date & time, then creates an event on **Google Calendar**
  - The agent replies back to the user on Telegram

The agent is instructed to **never fabricate information** — it only answers using retrieved context, and offers a human follow-up when it's unsure.

---

##  Tech Stack

| Layer | Tool |
|---|---|
| Automation / Orchestration | [n8n](https://n8n.io) |
| LLM | Google Gemini |
| Vector Database | Supabase (pgvector) |
| Chat Interface | Telegram Bot API |
| File Source | Google Drive |
| Scheduling | Google Calendar API |

---

##  Screenshots

> Images are stored inside the `data/` folder.

###  Conversation Examples

<table>
  <tr>
    <td align="center"><b>Asking about services</b><br><img src="data/one_converstion.png" width="380"/></td>
    <td align="center"><b>Booking an appointment</b><br><img src="data/two_converstion.png" width="380"/></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><b>Answering questions about Ahmed's work</b><br><img src="data/three_converstion.png" width="380"/></td>
  </tr>
</table>

### 📅 Result: Meeting Auto-Booked on Google Calendar

<img src="data/meeting_in_google.png" width="600"/>

---

##  Setup

1. Import both workflow files into your n8n instance:
   - `convert_pdf_to_supbase.json`
   - `AI_Ahmed_waheed_automation.json`
2. Set up credentials for:
   - Telegram Bot API
   - Google Drive OAuth2
   - Google Gemini (PaLM API)
   - Supabase (URL + Service Key)
   - Google Calendar OAuth2
3. Create a `documents` table in Supabase with a `match_documents` function (pgvector similarity search).
4. Set the Google Drive folder to watch for your knowledge-base PDFs.
5. Activate both workflows.

---

##  Contact

Feel free to reach out if you'd like to know more about how this was built or discuss a similar project.
