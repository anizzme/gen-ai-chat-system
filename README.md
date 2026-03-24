# gen-ai chat system
# Production-Grade Gen AI Chat System

## 📌 Description
This project is a full-stack Generative AI chat application built using FastAPI and Large Language Models (LLMs). It supports real-time streaming responses, session memory, and efficient context management.

## 🚀 Features
- Real-time streaming responses using Server-Sent Events (SSE)
- Session-based memory for conversation continuity
- Context pruning to optimize token usage
- Retry and timeout handling for LLM API calls
- Structured logging (latency, run_id, token usage)

## 🛠️ Tech Stack
- Python
- FastAPI
- OpenAI API (or Gemini/Mock)
- ChromaDB / FAISS
- React / Streamlit (Frontend)

## ⚙️ Project Structure
backend/
- app.py  
- chat_service.py  
- llm_client.py  
- memory_store.py  

frontend/
- chat UI  

## ▶️ How to Run
1. Clone the repository  
2. Install dependencies:  
   `pip install -r requirements.txt`  
3. Run the server:  
   `uvicorn app:app --reload`  
4. Open in browser:  
   `http://localhost:8000`

## 📊 Key Highlights
- Achieved ~1.5–2s response latency  
- Optimized token usage with context pruning  
- Designed scalable backend architecture  

## 🔄 Status
Work in progress — actively improving features and deployment
