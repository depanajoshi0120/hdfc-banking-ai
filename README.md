# HDFC Banking AI Assistant
Video Explanation: https://drive.google.com/drive/folders/1wbdjnyX-oTnkGk8hO3rAxt2-Xc0BkQYa?usp=sharing
Team prototype with FastAPI, PostgreSQL, a RAG knowledge module, and a fine-tuned
Qwen-based response module.

## Repository layout

- `backend/` — FastAPI application, services, schemas, and tests
- `database/` — SQL schema, migrations, and synthetic seed data
- `shared/` — contracts shared across team members

## Current status

# HDFC Banking AI Assistant

An end-to-end **AI-powered banking assistant prototype** built as an **AlmaBetter team project**.  
The application combines a **FastAPI backend**, **PostgreSQL database**, **Retrieval-Augmented Generation (RAG)** pipeline, and a **QLoRA fine-tuned Qwen model** to support secure, context-aware banking assistance in a synthetic demo environment.

> **Disclaimer**  
> This is an educational/demo project built for learning and portfolio purposes.  
> It is **not an official HDFC Bank product**, and it uses **synthetic/demo banking data only**.

---

## Project Overview

The goal of this project was to build a banking assistant that can:

- authenticate users securely,
- display account and profile information,
- retrieve transaction history,
- answer banking-related queries through a chatbot,
- combine structured account data with domain knowledge,
- provide a smooth end-to-end banking assistant experience.

The system is designed as a full-stack prototype that demonstrates how **LLMs, RAG, and banking workflows** can be integrated into a real-world style application.

---

## Key Features

- **Secure Authentication**
  - Sign up, login, logout
  - Session/token-protected routes

- **Customer Profile Access**
  - View user profile details
  - Fetch account-related information

- **Transaction Retrieval**
  - Display recent and historical transactions
  - Surface structured banking data to the user

- **AI Chat Assistant**
  - Banking Q&A interface embedded in the application
  - Supports account- and transaction-related assistance
  - Handles general banking queries in a demo setting

- **RAG-Enabled Responses**
  - Retrieves grounded banking knowledge from the curated knowledge base
  - Reduces hallucination risk by using approved knowledge documents

- **Fine-Tuned Domain LLM**
  - Qwen2.5-1.5B-Instruct adapted to the banking domain using **QLoRA**
  - Integrated into the backend response flow

---

## Screenshots

### 1. API Documentation
Shows the backend routes for authentication, profile, transactions, chat, and admin modules.

![API Documentation](docs/screenshots/api-docs.png)

### 2. Login Page
A clean banking-style authentication page for the demo environment.

![Login Page](docs/screenshots/login-page.png)

### 3. Banking Dashboard
Displays account balance, account details, transaction summary, and recent transactions.

![Dashboard](docs/screenshots/dashboard.png)

### 4. Chat Assistant in Action
The banking assistant responds to transaction-related queries inside the dashboard.

![Chat Assistant](docs/screenshots/chat-assistant.png)

> **Note:**  
> Add your screenshot files inside a folder like:  
> `docs/screenshots/`  
> and rename them to:
> - `api-docs.png`
> - `login-page.png`
> - `dashboard.png`
> - `chat-assistant.png`

---

## Tech Stack

### Backend
- **FastAPI**
- **Python**

### Frontend
- **HTML**
- **CSS**
- **JavaScript**

### Database
- **PostgreSQL**

### AI / LLM
- **Qwen/Qwen2.5-1.5B-Instruct**
- **PEFT / LoRA**
- **QLoRA fine-tuning**

### Retrieval / Search
- **BM25**
- **Vector Retrieval**
- **Hybrid Retrieval**

### Embeddings
- `BAAI/bge-small-en-v1.5`
- `sentence-transformers/all-MiniLM-L6-v2`

### Other Tools
- **Git**
- **Git LFS**
- **Jupyter Notebook**

---

## System Architecture

The application follows a modular architecture:

1. **Frontend**
   - Provides the user interface for login, dashboard navigation, and chatbot interaction.

2. **FastAPI Backend**
   - Handles API routes for:
     - authentication,
     - profile,
     - transactions,
     - chat,
     - admin operations.

3. **PostgreSQL Database**
   - Stores synthetic customer and transaction data.

4. **RAG Layer**
   - Retrieves relevant banking knowledge from curated datasets/documents.
   - Supports more grounded and context-aware responses.

5. **Fine-Tuned LLM**
   - A QLoRA-adapted Qwen model generates banking-domain responses.
   - Used within the assistant pipeline for better domain adaptation.

---

## How the Assistant Works

When a user asks a question, the system can use multiple sources depending on the query:

- **Structured customer/account data**  
  for account balances, user profile information, and transactions

- **Retrieved banking knowledge**  
  for general banking information and grounded knowledge responses

- **Fine-tuned language model generation**  
  for natural-language response generation in a banking context

This enables a hybrid assistant that can respond with both **data-backed** and **knowledge-grounded** outputs.

---

## Repository Structure

```bash
hdfc-banking-ai/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── database/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── main.py
│   │
│   ├── models/
│   │   └── hdfc_qlora_final/
│   │
│   ├── rag/
│   │   ├── data/
│   │   ├── db/
│   │   ├── embeddings/
│   │   ├── evaluation/
│   │   ├── ingestion/
│   │   ├── retrieval/
│   │   └── tests/
│   │
│   ├── fine_tuning/
│   │   ├── integration_fine_testing_(4).ipynb
│   │   └── train.jsonl
│   │
│   └── requirements.txt
│
├── database/
│   ├── migrations/
│   ├── schema.sql
│   └── seed/
│
├── frontend/
│   ├── index.html
│   ├── script.js
│   └── style.css
│
├── shared/
│   └── contracts.md
│
├── .env.example
├── .gitattributes
├── .gitignore
└── README.md
