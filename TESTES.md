# Registro de Testes Manuais — CRUD de Chamados

Testes executados pela **Swagger UI** (`/apidocs/`) com o servidor recém-iniciado e armazenamento em memória.

---

### Passo 1 — Listar sem registros
- **Operação executada:** `GET /chamados`
- **Resultado esperado:** Status `200` e array vazio `[]`.
- **Status e resultado observados:** Status `200 OK`, corpo `[]`.
- **Status do teste:** Sucesso

---

### Passo 2 — Cadastrar dois chamados diferentes
- **Operação executada:** `POST /chamados` (duas requisições)
- **JSON enviado (Chamado 1):**
```json
{
  "titulo": "Impressora sem conexão",
  "descricao": "A impressora do laboratório não aparece na rede.",
  "solicitante": "Ana",
  "prioridade": "media"
}
```
- **JSON enviado (Chamado 2):**
```json
{
  "titulo": "Sem acesso ao Wi-Fi",
  "descricao": "Notebook não conecta na rede corporativa.",
  "solicitante": "Carlos",
  "prioridade": "alta"
}
```
- **Resultado esperado:** Status `201` em ambos, com IDs distintos e status inicial `aberto`.
- **Status e resultado observados:** Status `201 Created` em ambos; Chamado 1 criado com `id: 1` e `status: "aberto"`, Chamado 2 criado com `id: 2` e `status: "aberto"`.
- **Status do teste:** Sucesso

---

### Passo 3 — Listar os chamados
- **Operação executada:** `GET /chamados`
- **Resultado esperado:** Status `200` com os dois registros cadastrados.
- **Status e resultado observados:** Status `200 OK`, retornando o array JSON com os chamados de IDs `1` e `2`.
- **Status do teste:** Sucesso

---

### Passo 4 — Consultar cada chamado pelo ID
- **Operação executada:** `GET /chamados/1` e `GET /chamados/2`
- **Resultado esperado:** Status `200` e os dados correspondentes a cada ID.
- **Status e resultado observados:** Status `200 OK` em ambas as consultas, retornando exatamente os dados do chamado `1` e do chamado `2`.
- **Status do teste:** Sucesso

---

### Passo 5 — Atualizar o primeiro chamado
- **Operação executada:** `PUT /chamados/1`
- **JSON enviado:**
```json
{
  "titulo": "Impressora com erro de driver",
  "descricao": "A impressora aparece na rede, mas falha ao imprimir.",
  "solicitante": "Ana",
  "status": "em_andamento",
  "prioridade": "alta"
}
```
- **Resultado esperado:** Status `200`, mesmo ID (`1`) e campos atualizados.
- **Status e resultado observados:** Status `200 OK`, mantendo `id: 1` e retornando todos os campos atualizados (`status: "em_andamento"`, `prioridade: "alta"`, etc.).
- **Status do teste:** Sucesso

---

### Passo 6 — Consultar os dois chamados novamente
- **Operação executada:** `GET /chamados/1` e `GET /chamados/2`
- **Resultado esperado:** Primeiro chamado atualizado e segundo preservado.
- **Status e resultado observados:** Status `200 OK` em ambos; chamado `1` exibiu os dados atualizados e chamado `2` permaneceu inalterado.
- **Status do teste:** Sucesso

---

### Passo 7 — Excluir o primeiro chamado
- **Operação executada:** `DELETE /chamados/1`
- **Resultado esperado:** Status `204`, sem corpo na resposta.
- **Status e resultado observados:** Status `204 No Content`, sem corpo retornado.
- **Status do teste:** Sucesso

---

### Passo 8 — Consultar o chamado excluído
- **Operação executada:** `GET /chamados/1`
- **Resultado esperado:** Status `404` e mensagem JSON informando que não foi encontrado.
- **Status e resultado observados:** Status `404 Not Found`, corpo `{"mensagem": "Chamado não encontrado"}`.
- **Status do teste:** Sucesso

---

### Passo 9 — Listar novamente
- **Operação executada:** `GET /chamados`
- **Resultado esperado:** Status `200` contendo apenas o segundo chamado.
- **Status e resultado observados:** Status `200 OK`, retornando o array contendo somente o chamado de `id: 2`.
- **Status do teste:** Sucesso

---

### Passo 10 — Atualizar e excluir um ID inexistente
- **Operação executada:** `PUT /chamados/999` e `DELETE /chamados/999`
- **JSON enviado no `PUT /chamados/999`:**
```json
{
  "titulo": "Teste inexistente",
  "descricao": "Tentativa de atualizar chamado inexistente.",
  "solicitante": "Ana",
  "status": "aberto",
  "prioridade": "baixa"
}
```
- **Resultado esperado:** Status `404` em ambas as operações, sem alterar os registros existentes.
- **Status e resultado observados:** Status `404 Not Found` e `{"mensagem": "Chamado não encontrado"}` em ambas as operações; o chamado `2` permaneceu inalterado.
- **Status do teste:** Sucesso