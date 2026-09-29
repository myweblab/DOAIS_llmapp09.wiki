# Welcome to the DOAIS_llmapp09 Wiki

This wiki documents the architecture, local development setup, LLM evaluation pipelines, and CI/CD workflows for the **DOAIS_llmapp09** project.

---

## 🏗️ Project Structure & Components

| Component / Directory | Description |
| :--- | :--- |
| **`llm-frontend-python`** | Python-based user interface for interacting with the LLM application. |
| **`llm-multiroute`** | Multi-route LLM service handling request routing and intent classification. |
| **`llm-python`** | Core Python backend service and LLM integration logic. |
| **`deepeval-tests`** | Automated LLM evaluation suite using DeepEval (e.g., `GEval` intent accuracy metrics). |
| **`promptfoo-tests`** | Prompt quality, regression, and red-teaming evaluation suite using Promptfoo. |

---

## 🚀 Quick Start (Docker)

Run the full application stack locally using Docker Compose:

```bash
# Build and start all services
docker compose up --build -d

# View running logs
docker compose logs -f

# Stop services
docker compose down