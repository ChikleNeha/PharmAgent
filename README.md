# PharmAgent

**PharmAgent** is an agentic AI pharmacy automation system built for HackFusion 3 hackathon. It uses multi-agent orchestration to process prescriptions from messy dialogue or images, check compliance/inventory, and trigger notifications via email/webhooks. Transforms traditional pharmacy workflows into intelligent, autonomous operations using local LLMs.

[ [ [ [

## 🚀 Features

- **Pharmacist Agent**: Extracts medicine names/dosage from natural language ("blood pressure pills") or prescription images via OCR + LLM structuring
- **Compliance Agent**: Validates inventory, drug interactions, dosage safety against SQLite pharmacy database
- **Refill Agent**: Manages reordering, expiry tracking, low-stock alerts
- **Notifications**: Email to users/warehouse + n8n webhooks for external systems
- **Full-Stack**: React.js UI with image upload, product cards (PZN-based), FastAPI backend
- **Observability**: LangSmith tracing for agent workflows
- **Local-First**: Ollama Llama3.2 (1B/3B models) - runs on low RAM, no cloud dependency

## 🛠 Tech Stack

| Frontend | Backend | AI/ML | Database | Tools |
|----------|---------|-------|----------|-------|
| React.js, TailwindCSS, Vite, Axios | FastAPI, SQLAlchemy | LangGraph, LangChain, Ollama (llama3.2), Tesseract OCR | SQLite | LangSmith, n8n webhooks |

## 🎯 Demo Workflow

```
User Input: "I need blood pressure pills for my mom, 10mg daily"
↓
1. Pharmacist Agent → {"drug": "Amlodipine", "dosage": "10mg", "pzn_codes": ["12345678"]}
↓
2. Compliance Agent → Checks stock: ✅ Available (5 units)
↓
3. Frontend → Fetches product details by PZN → Renders Product Cards
↓
4. Refill Agent → Email: "Order confirmed. Ready for pickup."
```

## 🚀 Quick Start

### Prerequisites
- Python 3.10+, Node.js 18+
- Ollama installed with `llama3.2` model: `ollama pull llama3.2`
- LangSmith API key (optional, for tracing)

### Backend Setup
```bash
git clone <your-repo>
cd backend
pip install -r requirements.txt
# Copy .env.example → .env, add LangSmith key
uvicorn main:app --reload
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

### Database
```bash
# Auto-migrates on first run
sqlite3 pharmacy.db < schema.sql
```


## 👥 Acknowledgments

- Built for **HackFusion 3 Hackathon** 
- Powered by [LangChain](https://langchain.com), [Ollama](https://ollama.com)
- Neha Chikle (Team Lead) - [GitHub](https://github.com/ChikleNeha)

***
