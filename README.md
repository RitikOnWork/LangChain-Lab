# LangChain Experiments

A collection of LangChain experiments and learning exercises exploring various LLM integrations, chains, agents, and RAG implementations.

## Overview

This repository contains hands-on experiments with LangChain framework, covering:
- Basic LLM interactions with multiple providers (OpenAI, Groq, Google Gemini)
- Chain compositions and prompt engineering
- Agent frameworks and tool usage
- Document loading, splitting, and vector stores
- Retrieval-Augmented Generation (RAG) pipelines

## Project Structure

```
langchain-experiments/
├── src/
│   └── langchain/          # Main package (placeholder)
├── updatedlangchain/       # Jupyter notebooks with experiments
│   └── 1-langchainintro.ipynb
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

Then open `updatedlangchain/1-langchainintro.ipynb` to explore the experiments.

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

**Ritik Raj** - [ritikraj2186@gmail.com](mailto:ritikraj2186@gmail.com)