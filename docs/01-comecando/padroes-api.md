---
título: Padrões da API
última_atualização: 2026-02-09
---

# Padrões da API

## URL Base

```
https://services.leadconnectorhq.com
```

> Esta é a URL dos servidores de infraestrutura utilizados pela plataforma Marketek.
> Todas as requisições da API v2 devem usar este prefixo.

**Exemplo de URL completa:**

```
https://services.leadconnectorhq.com/contacts/?locationId=SEU_LOCATION_ID
```

## Versionamento

A API utiliza versionamento via cabeçalho HTTP. Inclua sempre o cabeçalho `Version` em todas as requisições:

```
Version: 2021-07-28
```

> A versão `2021-07-28` é a versão estável atual da API v2. Novas versões são documentadas no [Changelog](../05-avancado/changelog.md).

## Formato de dados

- **Requisições:** Corpo em JSON (`Content-Type: application/json`)
- **Respostas:** Sempre em JSON
- **Encoding:** UTF-8

## Estrutura padrão de resposta

### Resposta de sucesso (recurso único)

```json
{
  "success": true,
  "data": {
    "id": "abc123",
    "email": "usuario@exemplo.com",
    "firstName": "João"
  }
}
```

### Resposta de sucesso (lista)

```json
{
  "success": true,
  "data": [
    { "id": "abc123", "email": "joao@exemplo.com" },
    { "id": "def456", "email": "maria@exemplo.com" }
  ],
  "meta": {
    "total": 150,
    "nextPageUrl": "https://services.leadconnectorhq.com/contacts/?locationId=X&startAfterId=def456&limit=20"
  }
}
```

### Resposta de erro

```json
{
  "statusCode": 422,
  "message": "Unprocessable Entity",
  "errors": [
    {
      "field": "email",
      "message": "O campo email é obrigatório"
    }
  ]
}
```

## Métodos HTTP

| Método | Uso |
|--------|-----|
| `GET` | Buscar dados (leitura) |
| `POST` | Criar novos recursos |
| `PUT` | Atualizar recurso existente (substituição completa) |
| `DELETE` | Remover recurso |

## Parâmetros comuns

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `locationId` | `string` | ID da sua subconta (obrigatório na maioria dos endpoints) |
| `limit` | `integer` | Número de resultados por página (padrão: 20, máximo: 100) |
| `startAfterId` | `string` | ID do último item da página anterior (para paginação) |
| `query` | `string` | Termo de busca (em endpoints de pesquisa) |

## Convenções de nomenclatura

- Os nomes de campos usam **camelCase** (ex: `firstName`, `lastName`, `locationId`)
- IDs são strings alfanuméricas (ex: `"abc123XYZ"`)
- Datas seguem o formato **ISO 8601** (ex: `"2026-02-09T14:30:00Z"`)

## Exemplo completo de requisição

### cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/contacts/?locationId=SEU_LOCATION_ID&limit=5' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Accept: application/json'
```

### JavaScript (fetch)

```javascript
const baseUrl = 'https://services.leadconnectorhq.com';
const locationId = 'SEU_LOCATION_ID';

const response = await fetch(
  `${baseUrl}/contacts/?locationId=${locationId}&limit=5`,
  {
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Accept': 'application/json'
    }
  }
);

const data = await response.json();
console.log(data);
```

### Python (requests)

```python
import requests

BASE_URL = 'https://services.leadconnectorhq.com'

headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Accept': 'application/json'
}

response = requests.get(
    f'{BASE_URL}/contacts/',
    headers=headers,
    params={'locationId': 'SEU_LOCATION_ID', 'limit': 5}
)

print(response.json())
```

## Próximos passos

- [Erros e limites](erros-e-limites.md) — Rate limits e tratamento de erros
- [Contatos](../02-recursos/contatos.md) — Faça sua primeira chamada à API
