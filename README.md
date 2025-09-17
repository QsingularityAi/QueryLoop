# QueryLoop - Intelligent Research Assistant

QueryLoop is a fullstack research application that combines React frontend with a LangGraph-powered backend agent. The system performs comprehensive research by dynamically generating search queries, conducting web searches, and iteratively refining its approach until it can deliver well-researched answers with proper citations.

![QueryLoop Application](./image/queryloop.jpeg)
![LangGraph Studio](./image/langgraphstudio.jpeg)

## 🔄 Agent Workflow

```mermaid
flowchart TD 
    A([Question]) --> B[generate_queries] 
    B --> C[web_search] 
    C --> D[Reflection] 
    D --> E{Context is sufficient?} 
    E -->|No - More research needed| C 
    E -->|Yes| F[Answer Generation] 
    F --> G([Answer]) 
    
    C -.->|Search Results| D 
    
    style A fill:#f9f9f9,stroke:#333,stroke-width:2px 
    style G fill:#f9f9f9,stroke:#333,stroke-width:2px 
    style B fill:#e1f5fe 
    style C fill:#e8f5e8 
    style D fill:#fff3e0 
    style F fill:#fce4ec 
    style E fill:#f3e5f5
```
## Core Capabilities

**Intelligent Research Workflow**
- Automated query generation and optimization
- Multi-source web research via Google Search API
- Self-reflective analysis to identify information gaps
- Iterative research refinement for comprehensive coverage
- Citation-backed answer synthesis

**Technical Foundation**
- React frontend with modern tooling (Vite, Tailwind CSS, Shadcn UI)
- LangGraph backend for complex agent workflows
- Google Gemini models for natural language processing
- Real-time streaming with hot-reload development

## Architecture Overview

```
frontend/    → React application with Vite build system
backend/     → LangGraph agent with FastAPI server
```

## Research Agent Response 

![Agent Flow Diagram](./image/agent.jpeg)

The backend agent follows a sophisticated research methodology:

1. **Query Generation** - Analyzes user input and creates targeted search queries
2. **Web Research** - Executes searches using Google Search API integration
3. **Knowledge Assessment** - Evaluates gathered information for completeness
4. **Iterative Refinement** - Generates follow-up queries when gaps are identified
5. **Answer Synthesis** - Compiles comprehensive responses with source citations

## Quick Start Guide

### Prerequisites

- Node.js 18+ with npm/yarn/pnpm
- Python 3.11 or higher
- Google Gemini API key

### Environment Setup

1. **Configure API Access**
   ```bash
   cd backend
   cp .env.example .env
   # Edit .env and add: GEMINI_API_KEY="your_actual_api_key"
   ```

2. **Install Dependencies**
   ```bash
   # Backend setup
   cd backend && pip install .
   
   # Frontend setup  
   cd frontend && npm install
   ```

### Development Mode

**Start both servers simultaneously:**
```bash
make dev
```

Access the application at `http://localhost:5173/app`

**Alternative - separate server management:**
- Backend: `cd backend && langgraph dev` (available at `http://127.0.0.1:2024`)
- Frontend: `cd frontend && npm run dev` (available at `http://localhost:5173`)

### Command Line Interface

Execute standalone research queries directly:

```bash
cd backend
python examples/cli_research.py "What are the latest developments in quantum computing?"
```

## Production Deployment

QueryLoop is designed for production environments with Redis and PostgreSQL backing:

- **Redis** - Handles pub-sub messaging for real-time streaming
- **PostgreSQL** - Manages persistent state, assistants, threads, and task queues
- **Docker** - Containerized deployment with optimized frontend builds

### Docker Deployment

1. **Build Production Image**
   ```bash
   docker build -t queryloop -f Dockerfile .
   ```

2. **Deploy with Dependencies**
   ```bash
   GEMINI_API_KEY=<your_key> LANGSMITH_API_KEY=<your_key> docker-compose up
   ```

   Application available at: `http://localhost:8123/app/`

**Note:** Update `apiUrl` in `frontend/src/App.tsx` for non-localhost deployments.

## Technology Stack

**Frontend**
- React with Vite for fast development builds
- Tailwind CSS for utility-first styling
- Shadcn UI component library

**Backend**  
- LangGraph for complex agent orchestration
- Google Gemini for language model capabilities
- FastAPI for high-performance API serving

**Infrastructure**
- Redis for real-time messaging
- PostgreSQL for data persistence
- Docker for containerized deployment

## Development Notes

The system implements advanced RAG (Retrieval-Augmented Generation) patterns with self-reflection capabilities. The agent can autonomously determine when it needs more information and adjust its research strategy accordingly.

For detailed deployment configurations and scaling considerations, refer to the [LangGraph Documentation](https://langchain-ai.github.io/langgraph/concepts/deployment_options/).

## License

Licensed under Apache License 2.0. See [LICENSE](LICENSE) for full terms.