# API de Chamados de Suporte

**Estudante:** Lucas Gabriel Correia Gonçalves

## Objetivo
API REST para gerenciamento de chamados de suporte utilizando Python, Flask e `uv`, com armazenamento em memória para cadastro, listagem e consulta de chamados por identificador.

## Instalação das Dependências
Certifique-se de ter o `uv` instalado e execute na raiz do projeto:

```bash
uv sync --locked
```

## Como Executar a Aplicação

**No GitHub Codespaces:**
```bash
uv run flask --app app run --host=0.0.0.0 --port=5000
```

**Em ambiente local:**
```bash
uv run flask --app app run --port=5000
```

## Endpoints Disponíveis

| Método | Rota | Descrição | Status de Retorno |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Verifica o funcionamento da API | `200 OK` |
| `POST` | `/chamados` | Cadastra um novo chamado | `201 Created` |
| `GET` | `/chamados` | Lista todos os chamados cadastrados | `200 OK` |
| `GET` | `/chamados/{id}` | Consulta um chamado pelo identificador | `200 OK` / `404 Not Found` |

## Exemplo de Cadastro de Chamado

Com a aplicação em execução, envie uma requisição `POST` para `/chamados`:

```bash
curl -i -X POST http://localhost:5000/chamados \
  -H "Content-Type: application/json" \
  -d '{
    "titulo": "Impressora sem conexão",
    "descricao": "A impressora do laboratório não aparece na rede.",
    "solicitante": "Ana",
    "prioridade": "media"
  }'
```

**Resposta esperada (`201 Created`):**
```json
{
  "id": 1,
  "titulo": "Impressora sem conexão",
  "descricao": "A impressora do laboratório não aparece na rede.",
  "solicitante": "Ana",
  "prioridade": "media",
  "status": "aberto"
}
```