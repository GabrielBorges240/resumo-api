# Summary API

Async REST API built with FastAPI that generates text summaries using Anthropic's Claude.

## Features

- Configurable summary length
- Input validation (minimum text length, summary length limits)
- Rate limiting (10 requests/minute per IP)
- Specific error handling for LLM rate limits, connection failures, and validation errors
- Health check endpoint for container orchestration
- Interactive API docs at `/docs` (Swagger)

## Tech Stack

FastAPI, Pydantic v2, Anthropic SDK (async), slowapi, pytest, httpx, Docker

## Getting Started

### Local

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env  # set ANTHROPIC_API_KEY

uvicorn app.main:app --reload
```

### Docker

```bash
docker compose up --build
```

API docs: `http://localhost:8000/docs`

## Usage

```bash
curl -X POST http://localhost:8000/summarize \
  -H "Content-Type: application/json" \
  -d '{"text": "Your long text here...", "max_length": 100}'
```

```json
{
  "summary": "Generated summary...",
  "original_length": 320,
  "summary_length": 98
}
```

## Testing

```bash
pytest tests/ -v
```

The LLM client is mocked, so no API key or credits are required.

## Project Structure

```
app/
├── main.py         # routes and app setup
├── models.py       # Pydantic schemas
├── llm_client.py   # async LLM client
└── config.py       # environment-based settings
tests/
└── test_main.py
```

## Roadmap

- [ ] Redis caching for repeated texts
- [ ] Streaming responses
- [ ] API key authentication
- [ ] Structured logging and metrics
