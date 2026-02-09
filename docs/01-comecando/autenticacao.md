---
título: Autenticação
última_atualização: 2026-02-09
---

# Autenticação

Todas as requisições à API Marketek devem ser autenticadas usando sua **API Key de subconta** enviada como Bearer Token no cabeçalho HTTP.

## Método de autenticação

Envie o cabeçalho `Authorization` com o valor `Bearer SUA_CHAVE_API` em todas as requisições:

```
Authorization: Bearer SUA_CHAVE_API
```

## Exemplo de requisição autenticada

### cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/contacts/?locationId=SEU_LOCATION_ID&limit=10' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Accept: application/json'
```

### JavaScript (fetch)

```javascript
const response = await fetch(
  'https://services.leadconnectorhq.com/contacts/?locationId=SEU_LOCATION_ID&limit=10',
  {
    method: 'GET',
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

url = 'https://services.leadconnectorhq.com/contacts/'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Accept': 'application/json'
}
params = {
    'locationId': 'SEU_LOCATION_ID',
    'limit': 10
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

## Tipos de chave

| Tipo | Uso | Escopo |
|------|-----|--------|
| **API Key de Subconta** | Integração direta da sua conta | Acesso aos dados da sua subconta |
| **Bearer Token (OAuth 2.0)** | Apps de marketplace | Acesso delegado — veja [OAuth 2.0](../05-avancado/oauth2.md) |

> **Para a maioria dos casos de uso de subconta**, a API Key gerada no painel é suficiente. OAuth 2.0 é necessário apenas se você estiver construindo um app para o marketplace.

## Cabeçalhos obrigatórios

Toda requisição deve incluir estes cabeçalhos:

| Cabeçalho | Valor | Descrição |
|-----------|-------|-----------|
| `Authorization` | `Bearer SUA_CHAVE_API` | Autenticação |
| `Version` | `2021-07-28` | Versão da API (obrigatório) |
| `Content-Type` | `application/json` | Formato do corpo (para POST/PUT) |
| `Accept` | `application/json` | Formato de resposta esperado |

## Boas práticas de segurança

1. **Nunca exponha sua API Key em código-fonte público** — Use variáveis de ambiente
2. **Rotacione chaves periodicamente** — Crie uma nova e desative a antiga
3. **Use chaves separadas por integração** — Se uma for comprometida, revogue apenas ela
4. **Monitore o uso** — Verifique logs de acesso regularmente

### Exemplo: usando variáveis de ambiente

```bash
# No terminal (Linux/Mac)
export MARKETEK_API_KEY="sua_chave_aqui"
export MARKETEK_LOCATION_ID="seu_location_id"
```

```javascript
// Node.js
const API_KEY = process.env.MARKETEK_API_KEY;
const LOCATION_ID = process.env.MARKETEK_LOCATION_ID;
```

```python
# Python
import os

API_KEY = os.environ['MARKETEK_API_KEY']
LOCATION_ID = os.environ['MARKETEK_LOCATION_ID']
```

## Erros de autenticação

| Código | Significado | Solução |
|--------|-------------|---------|
| `401 Unauthorized` | Chave inválida ou ausente | Verifique se o cabeçalho `Authorization` está correto |
| `403 Forbidden` | Sem permissão para o recurso | Verifique o escopo da sua chave e o `locationId` |

## Próximos passos

- [Padrões da API](padroes-api.md) — URL base, versionamento e formato de dados
- [Erros e limites](erros-e-limites.md) — Rate limits e códigos de erro
