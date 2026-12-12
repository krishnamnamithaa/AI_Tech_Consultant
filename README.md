# AI Tech Consultant

An AI-powered business automation platform that connects knowledge management, customer email assistance, and meeting-to-proposal generation into one integrated system.

## 🚀 Project Overview

AI Tech Consultant is a platform designed to simplify repetitive business workflows through three connected AI services.

### 1. Knowledge Brain
- Indexes public help-center articles.
- Provides AI-powered answers with citations.
- Supports knowledge search and freshness tracking.
- Exposes knowledge through an HTTP API.

### 2. Inbox Agent
- Processes incoming customer email events.
- Generates intelligent email reply drafts.
- Uses Knowledge Brain to retrieve relevant information.
- Learns from human-reviewed edits.
- Includes human approval and audit controls.

### 3. Meeting-to-Scope
- Processes meeting transcripts in TXT, VTT, and SRT formats.
- Extracts structured requirements.
- Generates effort estimates and proposals.
- Identifies assumptions and dependencies.
- Supports proposal review and approval workflows.

## 🏗️ System Architecture

The platform consists of three independent services:

| Service | Technology | Port |
|---|---|---|
| Knowledge Brain | Python, FastAPI | 8001 |
| Inbox Agent | TypeScript, Node.js | 8002 |
| Meeting-to-Scope | Python, FastAPI | 8003 |

Tasks 2 and 3 communicate with Task 1 through HTTP APIs rather than importing its implementation.

## 🛠️ Technology Stack

- **Backend:** Python, FastAPI, Node.js
- **Programming Languages:** Python, TypeScript
- **AI Integration:** Anthropic Claude API
- **Validation:** Pydantic, Zod
- **Database:** SQLite
- **Infrastructure:** Docker Compose
- **API Documentation:** OpenAPI

## 🔒 Key Features

- AI-powered knowledge retrieval.
- Context-aware customer email drafting.
- Meeting transcript analysis.
- Structured proposal generation.
- Human-in-the-loop approval workflows.
- Prompt injection protection.
- API-based service communication.
- LLM usage and cost monitoring.
- Automated evaluation and testing.

## 📂 Project Structure

```text
AI_Tech_Consultant/
│
├── task1-knowledge-brain/
├── task2-inbox-agent/
├── task3-scope-of-work/
├── contracts/
├── prompts/
├── evals/
├── scripts/
├── docs/
│
├── docker-compose.yml
├── pricing.json
├── Makefile
├── README.md
├── DESIGN.md
├── AGENTS.md
├── EVALS.md
└── .env.example
```

## ⚙️ Local Setup

### Prerequisites
- Python
- Node.js and npm
- Git

### Start the seeded demo on Windows

Open PowerShell in the project directory:

```powershell
$env:TEMP = "$PWD\data\tmp"
$env:TMP = "$PWD\data\tmp"
$env:DATA_DIR = "$PWD\data\reviewer_seed"
$env:ENABLE_DAILY_SYNC = "false"
```

Run the seed setup:

```powershell
task1-knowledge-brain\.venv\Scripts\python.exe scripts/seed_review.py
```

Start all local services:

```powershell
python scripts/local_runner.py up-local --verify-health
```

## 🌐 Access the Services

| Service | Local URL |
|---|---|
| Knowledge Brain | http://127.0.0.1:8001 |
| Inbox Agent | http://127.0.0.1:8002 |
| Meeting-to-Scope | http://127.0.0.1:8003 |

API documentation is available at `/docs` for each service.

## 🧪 Evaluation

The repository includes saved evaluation artifacts covering:

- Knowledge Brain answer routing.
- Customer email classification and drafting.
- Meeting transcript processing.
- Change request classification.
- Integration and API health checks.

**Note:** The recorded evaluations use synthetic inputs and fixture-model outputs. They do not represent live Claude performance or production guarantees.

## 🔐 Security

- Environment variables are used for sensitive configuration.
- Customer-facing actions have human approval controls.
- External content is treated as untrusted data.
- API outputs are validated using structured schemas.
- Usage and spending limits are monitored.

Never commit API keys, passwords, or `.env` files.

## ⚠️ Current Limitations

- Live Claude evaluation is pending.
- Production reliability has not been established.
- Real customer workflow validation is pending.
- Final demo video and owner-provided problem statement are still required.

## 🎯 Project Goal

To demonstrate how AI can connect knowledge retrieval, customer support automation, and business proposal generation through modular services, structured APIs, and human-controlled workflows.

---

**AI Tech Consultant**  
*Making business workflows smarter with AI.*
