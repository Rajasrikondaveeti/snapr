# 🏷️ Snapr - Multi-AI Agent Snaps Best Deals

📷 **Screenshots**

<img src="https://github.com/Rajasrikondaveeti/snapr/blob/main/docs/styles/assets/full_app.png?raw=true" alt="Snapr interface" width="400">

## 📖 Overview
**Snapr** is an AI-powered system that finds the best online deals using a pipeline of collaborative agents powered by LLMs, traditional ML models, embeddings, and retrieval-augmented generation (RAG).

This is a part of the series.For more details see these [notebooks](https://github.com/Rajasrikondaveeti/my_ai_portfolio/tree/main/ai_experiments)

### 🔑 Key Capabilities
- Central agent orchestrates deal processing with specialized agents
- Real-time deal fetching and price prediction using LLMs and traditional models
- Automatic filtering and memory to avoid duplicates
- Remote execution on Modal with live activity logs
- DevOps: Docker, CI/CD with GitHub Actions, pre-commit hooks
- Unit testing, security checks, and code quality enforcement
- MkDocs-based documentation


### 🏗️ Architecture
- **Single Container Deployment**: FastAPI serves both the Gradio app and documentation
  - Main app at `/` - Interactive Gradio interface
  - Documentation at `/docs` - MkDocs static site
  - No reverse proxy needed - everything runs through uvicorn/FastAPI
  - See architecture 
- Containerized with Docker for consistent deployment across environments
<img src="https://github.com/Rajasrikondaveeti/snapr/blob/main/docs/styles/assets/Overall_Architecture.png?raw=true" alt="Snapr interface" width="400">
## ⚙️ Setup & Installation

To set up locally 

📋 Prerequisites
Python 3.11
Docker
uv package manager

⚡ Install uv
uv is a blazing-fast Python package manager that's:

10-100x faster than pip for installing packages
Reliable: Creates consistent lockfiles for reproducible installs
Simple: Drop-in replacement for pip with better dependency resolution
Modern: Built in Rust for maximum performance
Installation:


# macOS and Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# Alternative: using pip
pip install uv
Test installation: uv --version

☁️ Required Accounts
You'll need accounts for these services:

Modal - serverless app runtime (includes $5 free credits)
Hugging Face - model deployment
Docker Hub - container registry (Optional)
💻 Recommended Tools
VS Code/Cursor or any Python-friendly IDE
Google Colab for GPU-based notebooks (or your own GPU)

🛠️ Quick Start
1. Clone and Configure

git clone https://github.com/lisekarimi/snapr.git
cd snapr
Ensure your default branch is main. This is required for pre-commit and CI/CD tools expecting a main branch.

Rename .env.example to .env and populate it with the required secrets.

2. Modal Setup
Modal is required for running the app. Here's how to get started:

Sign up at modal.com (includes $5 free credits)
Add these secrets in your Modal dashboard:
OPENAI_API_KEY
HF_TOKEN (with write permissions)
Generate a Modal token:
Go to Settings → Profile → Tokens
Click "New Token"
Run the setup command:

modal token set --token-id <YOUR_MODAL_TOKEN_ID> --token-secret <YOUR_MODAL_TOKEN_SECRET>
Add both token values to your .env file.

## 📚 Docs & Architecture

- Documentation includes:

    - Technical and functional docs
    - Schematics of technical architecture, functional workflow, and user flow

