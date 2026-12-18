# Inner Bloom — Full-Stack AI Medical Chatbot

Inner Bloom is a full-stack AI-powered medical chatbot designed to provide accurate, context-grounded answers instead of generic LLM responses. It combines a **Next.js / MERN** web application for the user interface, authentication, and chat history with a **Python Flask** microservice running a **RAG (Retrieval-Augmented Generation)** pipeline powered by **LangChain, OpenAI GPT, and Pinecone**.

---

## Architecture Overview

The project is structured as two separate services that communicate over a REST API:

| Layer | Tech Stack | Responsibility |
| :--- | :--- | :--- |
| **Frontend (UI)** | Next.js (React.js), Tailwind CSS | Chat interface, login page, and rendering AI responses |
| **App Backend & Auth** | Node.js, Next.js API Routes, NextAuth.js | Session management, user authentication, and forwarding prompts to the AI service |
| **App Database** | MongoDB (MongoDB Atlas) | Stores user accounts, sessions, and chat history |
| **AI Microservice** | Python, Flask | Exposes a REST endpoint to run the RAG pipeline and return JSON responses |
| **RAG / AI Pipeline** | LangChain, OpenAI GPT | Combines retrieved medical context with user queries to generate grounded answers |
| **Vector Database** | Pinecone | Stores 500+ embedded document chunks for top-3 semantic similarity search |

---

## How It Works (Request Flow)

1. A logged-in user enters a medical question in the **Next.js** chat interface.
2. The **Next.js / Node.js** backend verifies the user's session via **NextAuth.js** (backed by **MongoDB**).
3. The Node.js backend sends an HTTP `POST` request with the query (JSON) to the **Python Flask** service.
4. **Flask** passes the query to **LangChain**, which embeds the question and runs a **top-3 similarity search** in **Pinecone** (across 500+ document chunks).
5. LangChain injects the retrieved chunks and the user's question into a prompt template and calls **OpenAI GPT**.
6. **Flask** returns the generated answer as JSON.
7. The **Node.js** backend saves the conversation in **MongoDB** and sends the answer back to the UI.

---

## Local Setup & How to Run

### Prerequisites
- **Python 3.10+** (with Conda recommended)
- **Node.js** (v18+ recommended)
- API keys for **OpenAI** and **Pinecone**
- A **MongoDB** connection string (local or MongoDB Atlas)

---

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <your-project-folder>
