# LangChain Experiments

A collection of LangChain experiments and learning exercises exploring various LLM integrations, chains, agents, and RAG implementations.

## Overview

This repository contains hands-on experiments with the LangChain v1.x framework, covering:
- Agent creation (`create_agent`) and tool calling
- Multi-provider LLM integrations (Groq, Google Gemini, OpenAI)
- Custom `@tool` definitions and message types (`SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`)
- Structured output using Pydantic, `TypedDict`, and dataclasses
- Agent middleware (`SummarizationMiddleware` and `HumanInTheLoopMiddleware`)

## Project Structure

```
langchain-experiments/
├── src/
│   └── langchain/          # Main package (placeholder)
├── updatedlangchain/           # Jupyter notebooks with experiments
│   ├── 1-langchainintro.ipynb  # Intro to LangChain agents & tool calling
│   ├── 2-modelintegration.ipynb# OpenAI, Gemini & Groq model integrations
│   ├── 3-tools.ipynb           # Custom @tool definitions & agent tool usage
│   ├── 4-messages.ipynb        # System, Human, AI & Tool messages
│   ├── 5-structuredoutput.ipynb# Pydantic, TypedDict & Dataclass outputs
│   └── 6-middleware.ipynb      # Summarization & Human-in-the-Loop middleware
├── requirements.txt        # Python dependencies
├── pyproject.toml          # Project configuration (uv)
└── uv.lock                 # Locked dependencies
```

## Prerequisites

- Python 3.12+
- [uv](https://github.com/astral-sh/uv) (recommended) or pip

## Installation

### Using uv (recommended)

```bash
# Install dependencies
uv sync

# Or install in editable mode
uv pip install -e .
```

### Using pip

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Environment Setup

Create a `.env` file in the project root with your API keys:

```env
OPENAI_API_KEY=your_openai_key
GROQ_API_KEY=your_groq_key
GOOGLE_API_KEY=your_google_key
```

## Running Experiments

### Jupyter Notebooks

```bash
# Start Jupyter Lab
uv run jupyter lab

# Or start Jupyter Notebook
uv run jupyter notebook
```

Then open any notebook in `updatedlangchain/` (starting with `1-langchainintro.ipynb`) to explore the experiments.

### Python Scripts

```bash
# Run the main entry point
uv run langchain
```

## Dependencies

| Package | Purpose |
|---------|---------|
| `langchain` | Core LangChain framework |
| `langchain-community` | Community integrations |
| `langchain-openai` | OpenAI integration |
| `langchain-groq` | Groq integration |
| `langchain-google-genai` | Google Gemini integration |
| `python-dotenv` | Environment variable management |
| `ipykernel` | Jupyter kernel support |

## License

MIT License - feel free to use for learning and experimentation.

## Author

**Ritik Raj** - [LinkedIn](https://www.linkedin.com/in/ritikonwork)