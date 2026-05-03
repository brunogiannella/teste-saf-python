# Pessoas API

API REST em Python (FastAPI) com endpoints completos de CRUD para a entidade Pessoa, utilizando armazenamento em memória (sem banco de dados).

## Pré-requisitos

- Python 3.11+
- pip

## Instalação

Crie e ative um ambiente virtual (recomendado), depois instale as dependências:

```bash
python -m venv .venv
source .venv/bin/activate    # Linux/macOS
# .venv\Scripts\activate     # Windows

pip install -r requirements.txt
```

## Execução

A partir do diretório `pessoas-api/`:

```bash
uvicorn app.main:app --reload
```

A API ficará disponível em `http://127.0.0.1:8000`.

## Documentação

Após iniciar o servidor, a documentação OpenAPI está disponível (sem autenticação) em:

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

## Testes

```bash
pytest
```

## Volatilidade dos dados

> ⚠️ **Atenção:** os dados são armazenados **apenas em memória**. Toda informação cadastrada é **perdida ao reiniciar o servidor**. Esta API não persiste dados em banco de dados ou arquivo — comportamento esperado para esta fase do projeto.
