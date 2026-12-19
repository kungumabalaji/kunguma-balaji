# kunguma-balaji

# Hi, I'm Kunguma Balaji 👋

**AI Engineer in London.** I build production AI products end to end: real-time voice agents, multi-agent systems, text-to-SQL analytics agents and vision agents. That covers the LLM and retrieval layer, the API, CI/CD, evals and monitoring.

 [LinkedIn](https://www.linkedin.com/in/YOUR-LINKEDIN) · [Email](mailto:YOUR-EMAIL)

---

## Production AI products: Aspect, London

At Aspect, a UK property maintenance company, I architected and shipped these AI products, working with a ~15-person cross-functional team. *The code is proprietary. My open-source rebuilds and projects are further down.*

- **Real-time conversational voice AI platform.** It answers customer service and booking calls that would otherwise go unanswered after hours. I moved it from a cascaded STT → LLM → TTS pipeline to LiveKit with Gemini native-audio speech-to-speech, connected to Genesys telephony over SIP. It uses RAG, entity extraction, custom VAD, fallback models and automated Salesforce bookings, and has served **150+ customers**.
- **Multi-agent support system.** A LangGraph system for **350+ field engineers and 100 office staff**, with query rewriting, input guardrails, screenshot analysis, classification and live Salesforce data over **MCP**. Its knowledge base came from an ETL pipeline I built over years of support chat history.
- **Governed text-to-SQL data analytics agent.** It lets **25 non-technical stakeholders** ask business questions in plain English and get answers from the data warehouse (AWS Athena).
- **Vision QA agent.** It scores engineers' job photos against a weighted rubric with hard-fail checks, supporting trade managers' work-quality reviews (**~7,000 reviews a month**). It runs Llama 4 Scout, writes results to Salesforce and is deployed on Google Cloud.
- **AI training and coaching platform.** Real-time voice AI role-play with post-call scoring.
- **CI/CD and LLMOps for all of the above.** GitHub, pytest, eval release gates on golden datasets, Docker, GKE, Locust load tests, Prometheus and Grafana, and MLflow prompt and model versioning.

---

## Foundations: MSc Artificial Intelligence, London South Bank University

My AI engineering started at the model layer:

- **Time-series forecasting:** fine-tuned a forecasting model on GPU and served it with NVIDIA Triton Inference Server.
- **Computer vision research project:** a CNN that classifies uphill and downhill terrain on mountain-bike trails from stereo camera footage, combined with optical-flow analysis to estimate the slope ahead. It feeds e-bike prediction.

---

## Open-source projects

| Project | What it does | Built with |
|---|---|---|
| [**MindSpeak AI: Voice AI Agent Platform**](https://github.com/kungumabalaji/GPT-5-multi-modal-full-duplex-Voice-AI-Agent-SaaS-platform) | Multi-tenant SaaS platform for building voice, text and text-to-SQL agents, with agent versioning, call history, transcripts, recordings and call analytics. Real-time voice runs on the OpenAI Realtime API. *In active development.* | FastAPI, PostgreSQL, Alembic, React, TypeScript, OpenAI Realtime |
| [**Multi-Agent Support System**](https://github.com/kungumabalaji/Multi-agent-support-system-) | Open-source rebuild of my production support system. It fixes known app issues from a knowledge base, looks up live jobs through an MCP tool, reads screenshots, and asks a follow-up question instead of guessing. | LangGraph, Groq, MCP, Mem0, FastAPI, React |
| [**DocuChat: Chat With Your Docs**](https://github.com/kungumabalaji/conversational-AI-system) | RAG over PDFs with citations, streamed answers and follow-up questions resolved against chat history. Every answer is scored automatically with RAGAS. | FastAPI, FAISS, sentence-transformers, Groq, SSE, pytest |
| [**MAARA AI Customer Support Agent**](https://github.com/kungumabalaji/Maara-AI-CUSTOMER-SUPPORT-TEXT-Agent-) | Chat agent for a repair shop. It answers from a RAG knowledge base, runs a repair-intake conversation and hands confirmed bookings to the owner's dashboard with email alerts. | LangGraph, Groq, FAISS, PostgreSQL, Resend, React |
| [**MAARA AI Business Manager**](https://github.com/kungumabalaji/MAARA-AI-Business-Manager) | Multi-tenant sales, expense and profit dashboards for small food businesses, driven by a config-based calculation engine. Piloted with a real restaurant. | FastAPI, Supabase (Postgres + Auth), React 19, Vercel, Render |
