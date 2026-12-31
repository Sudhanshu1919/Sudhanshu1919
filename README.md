# Sudhanshu Jha

**AI Engineer at Tata Consultancy Services.** I build multi-agent systems, RAG pipelines and the evaluation that shows whether they work.

My approach: the model proposes, code decides. Model output is checked before anything acts on it.

[LinkedIn](https://www.linkedin.com/in/sudhanshu-jha-1907)

## Featured projects

### [code-assistant](https://github.com/Sudhanshu1919/code-assistant)
Answers questions about a codebase and suggests changes, design first.
- Every citation is checked against the code the model was given. If it can't be confirmed, the answer is withheld.
- Combines keyword search, embeddings and a call graph. The right function was in the top 10 for 22 of 24 test questions, using keyword search and the call graph alone.
- Runs on Gemini, or fully on your machine with Ollama. Works from the command line, a web page or any MCP client.

`TypeScript` `Tree-sitter` `SQLite` `MCP` `Playwright`

### [RAG_pipeline](https://github.com/Sudhanshu1919/RAG_pipeline)
Local question answering and fact-checking over private documents.
- Returns a cited answer, or "Not in the sources."
- Runs open-weight models on a 4 GB laptop GPU. No claim was falsely marked as supported on a 30-claim synthetic test set.

`Python` `Ollama` `BM25` `bge-m3` `Docker`

### [DevOps-Assistant](https://github.com/Sudhanshu1919/DevOps-Assistant)
Turns noisy logs into a ranked list of problems, each linked to a runbook.
- Hides secrets first. An optional LLM summary is shown only if its citations are valid.

`Python` `BM25` `Ollama`

## More AI projects

| Project | What it does | Built with |
|---|---|---|
| [CCTV-activity-detection](https://github.com/Sudhanshu1919/CCTV-activity-detection) | Finds motion, zone entry and loitering in recorded video | Python, OpenCV |
| [Nichirin](https://github.com/Sudhanshu1919/Nichirin) | Voice assistant for the browser | Flask, Gemini, Web Speech API |
| [Prediction_Of_Chronic_Disease](https://github.com/Sudhanshu1919/Prediction_Of_Chronic_Disease) | Compares machine learning models for predicting chronic kidney disease | scikit-learn, XGBoost, Keras |
| [Connect_4](https://github.com/Sudhanshu1919/Connect_4) | Game AI that searches 5 moves ahead | Python, minimax with alpha-beta pruning |

**Code not on this profile**

| Project | What it does | Built with |
|---|---|---|
| Hotel Vendor Selection Platform | Procurement workflow from quotes to contracts. LLMs read vendor quotes and draft negotiation advice | Flask, SQLAlchemy, LangChain |
| Guest Agent Framework | Session agent with graph memory. Each LLM decision is checked against a schema, with a rule-based fallback | FastAPI, Neo4j, Redis, Groq |
| ComplyIQ | Compliance document Q&A that keeps confidential files on local models | React, FastAPI, Ollama, Azure OpenAI |
| Anomaly Desk | Explains flagged trades using each instrument's own baseline | FastAPI, Streamlit |
| Hermes | Collects AI news, drafts posts and publishes only after approval | Python, Telegram, SQLite, Groq |

## At work

- **Multi-agent evaluation framework:** agents for web testing, test data and a RAG chatbot, with quality scoring, red-team tests and tracing that attach to each one. LangGraph, Temporal, DeepEval, DeepTeam, LangSmith.
- **Enterprise RAG:** connects internal knowledge bases to LLMs for documentation and support. LangChain, FAISS.

## Tech stack

| Area | Tools |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-B8A000?style=flat-square&logo=javascript&logoColor=white) ![Java](https://img.shields.io/badge/Java-B07219?style=flat-square) ![SQL](https://img.shields.io/badge/SQL-4B5563?style=flat-square) |
| **Agents and orchestration** | ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Temporal](https://img.shields.io/badge/Temporal-141414?style=flat-square&logo=temporal&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-4B5563?style=flat-square&logo=modelcontextprotocol&logoColor=white) |
| **LLM evaluation** | ![DeepEval](https://img.shields.io/badge/DeepEval-5B4BC4?style=flat-square) ![DeepTeam](https://img.shields.io/badge/DeepTeam-5B4BC4?style=flat-square) ![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square) |
| **Models** | ![Claude API](https://img.shields.io/badge/Claude%20API-B45F3C?style=flat-square&logo=claude&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-3B6FD4?style=flat-square&logo=googlegemini&logoColor=white) ![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-0067B8?style=flat-square) ![Groq](https://img.shields.io/badge/Groq-C2410C?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-141414?style=flat-square&logo=ollama&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-9A6B00?style=flat-square&logo=huggingface&logoColor=white) |
| **Retrieval and data** | ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white) ![Pinecone](https://img.shields.io/badge/Pinecone-141414?style=flat-square) ![Chroma](https://img.shields.io/badge/Chroma-C2410C?style=flat-square) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Neo4j](https://img.shields.io/badge/Neo4j-1F6FB2?style=flat-square&logo=neo4j&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-C6302B?style=flat-square&logo=redis&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| **Backend and web** | ![FastAPI](https://img.shields.io/badge/FastAPI-00796B?style=flat-square&logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-2B6777?style=flat-square&logo=flask&logoColor=white) ![React](https://img.shields.io/badge/React-20637A?style=flat-square&logo=react&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-141414?style=flat-square&logo=nextdotjs&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-C93B3B?style=flat-square&logo=streamlit&logoColor=white) |
| **Testing and delivery** | ![Playwright](https://img.shields.io/badge/Playwright-2A7D2E?style=flat-square&logo=playwright&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-2F8A2C?style=flat-square&logo=selenium&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0A7EA4?style=flat-square&logo=pytest&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-1D63ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square) |

## Certifications

- Claude Certified Architect – Professional
- Claude Certified Architect – Foundations
- Claude Certified Developer – Foundations
- AWS Certified Developer – Associate
