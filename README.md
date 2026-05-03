# Pessoa API

API REST em Python (FastAPI) para CRUD de Pessoa (nome, sobrenome, telefone, cidade).

## Requisitos

- Python 3.10+

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Configuração

A URL do banco é lida da variável de ambiente `DATABASE_URL`. Se não definida, usa o fallback `sqlite:///./app.db`.

```bash
export DATABASE_URL="sqlite:///./app.db"
```

## Run

```bash
uvicorn app.main:app --reload
```

A API estará disponível em http://localhost:8000. Health check: `GET /`.

## Testes

```bash
pytest
```

## Notas

- CORS aberto (`allow_origins=["*"]`) para desenvolvimento. Restringir em produção.
