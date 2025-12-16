# Casa do Construtor – API Booster

Coleção Postman para testes e validações da API Booster da Casa do Construtor.

---

## Objetivo

Validar os principais endpoints da API, garantindo:
- Disponibilidade
- Performance básica
- Integridade dos dados retornados
- Encadeamento correto entre requisições

---

## Autenticação

Atualmente a API utiliza:
- Token via Header (ex: `Authorization: Bearer {{token}}`)

> Observação: o token não deve ser versionado.

---

## Variáveis Utilizadas

| Variável | Descrição |
|--------|----------|
| `baseUrl` | URL base da API |
| `idArea` | Capturado dinamicamente no GET de Áreas |

---

## Estrutura da Collection

- **Áreas**
  - GET – Listar áreas
  - GET – Detalhar área
- **Outros módulos**
  - (em evolução)

---

## Execução dos Testes

1. Importe a collection no Postman
2. Selecione o environment correto
3. Execute a collection ou as requests individualmente

Os testes validam:
- Status code 200
- Tempo de resposta < 2s
- Corpo da resposta não vazio

---

