# AI Question Generator

A Streamlit application that generates conceptual questions at easy, medium, or hard difficulty using an OpenAI model.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
streamlit run project.py
```

Set `OPENAI_API_KEY` in `.env`. Never commit an API key.

## Usage

Paste source text, select a difficulty, and generate a set of questions.

## Contributing

Add input validation and tests for generated JSON, and avoid sending sensitive text to external APIs in local tests.
