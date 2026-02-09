---
título: Erros e Limites
última_atualização: 2026-02-09
---

# Erros e Limites

## Códigos de status HTTP

| Código | Significado | Descrição |
|--------|-------------|-----------|
| `200 OK` | Sucesso | Requisição processada com sucesso |
| `201 Created` | Criado | Recurso criado com sucesso |
| `400 Bad Request` | Requisição inválida | Parâmetros ausentes ou formato incorreto |
| `401 Unauthorized` | Não autenticado | API Key ausente ou inválida |
| `403 Forbidden` | Sem permissão | A chave não tem acesso ao recurso |
| `404 Not Found` | Não encontrado | O recurso solicitado não existe |
| `422 Unprocessable Entity` | Dados inválidos | Validação falhou (ex: email inválido) |
| `429 Too Many Requests` | Rate limit excedido | Muitas requisições — aguarde e tente novamente |
| `500 Internal Server Error` | Erro interno | Erro no servidor — tente novamente |

## Formato de erro

Respostas de erro seguem esta estrutura:

```json
{
  "statusCode": 422,
  "message": "Unprocessable Entity",
  "errors": [
    {
      "field": "email",
      "message": "O campo email deve ser um endereço válido"
    }
  ]
}
```

Nem todos os erros incluem o array `errors`. Erros genéricos podem retornar apenas `statusCode` e `message`.

## Rate Limits (Limites de taxa)

A API possui limites de requisições para garantir estabilidade:

| Tipo | Limite | Janela |
|------|--------|--------|
| **Por subconta** | 100 requisições | por minuto |
| **Bulk operations** | 10 requisições | por minuto |

Quando você excede o limite, a API retorna `429 Too Many Requests`.

### Cabeçalhos de rate limit

A resposta inclui cabeçalhos que ajudam a monitorar seu uso:

| Cabeçalho | Descrição |
|-----------|-----------|
| `X-RateLimit-Limit` | Número máximo de requisições permitidas |
| `X-RateLimit-Remaining` | Requisições restantes na janela atual |
| `X-RateLimit-Reset` | Timestamp (Unix) de quando o limite será resetado |

### Exemplo de resposta 429

```json
{
  "statusCode": 429,
  "message": "Rate limit exceeded. Please retry after 60 seconds."
}
```

## Tratamento de erros — Boas práticas

### 1. Implemente retry com exponential backoff

Para erros `429` e `5xx`, aguarde antes de tentar novamente:

#### cURL (com script bash)

```bash
#!/bin/bash
MAX_RETRIES=4
RETRY_DELAY=2

for i in $(seq 1 $MAX_RETRIES); do
  response=$(curl -s -w "\n%{http_code}" -X GET \
    'https://services.leadconnectorhq.com/contacts/?locationId=SEU_LOCATION_ID&limit=10' \
    -H 'Authorization: Bearer SUA_CHAVE_API' \
    -H 'Version: 2021-07-28')

  http_code=$(echo "$response" | tail -1)
  body=$(echo "$response" | head -n -1)

  if [ "$http_code" -lt 400 ]; then
    echo "$body"
    exit 0
  fi

  if [ "$http_code" -eq 429 ] || [ "$http_code" -ge 500 ]; then
    echo "Tentativa $i falhou (HTTP $http_code). Aguardando ${RETRY_DELAY}s..."
    sleep $RETRY_DELAY
    RETRY_DELAY=$((RETRY_DELAY * 2))
  else
    echo "Erro $http_code: $body"
    exit 1
  fi
done

echo "Todas as tentativas falharam."
exit 1
```

#### JavaScript (fetch)

```javascript
async function fetchWithRetry(url, options, maxRetries = 4) {
  let delay = 2000;

  for (let i = 0; i < maxRetries; i++) {
    const response = await fetch(url, options);

    if (response.ok) {
      return await response.json();
    }

    if (response.status === 429 || response.status >= 500) {
      console.log(`Tentativa ${i + 1} falhou (${response.status}). Aguardando ${delay}ms...`);
      await new Promise(resolve => setTimeout(resolve, delay));
      delay *= 2;
      continue;
    }

    // Erro não recuperável
    const error = await response.json();
    throw new Error(`HTTP ${response.status}: ${JSON.stringify(error)}`);
  }

  throw new Error('Todas as tentativas falharam');
}

// Uso
const data = await fetchWithRetry(
  'https://services.leadconnectorhq.com/contacts/?locationId=SEU_LOCATION_ID&limit=10',
  {
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Accept': 'application/json'
    }
  }
);
```

#### Python (requests)

```python
import requests
import time

def fetch_with_retry(url, headers, params=None, max_retries=4):
    delay = 2

    for i in range(max_retries):
        response = requests.get(url, headers=headers, params=params)

        if response.ok:
            return response.json()

        if response.status_code in (429, 500, 502, 503, 504):
            print(f'Tentativa {i + 1} falhou ({response.status_code}). Aguardando {delay}s...')
            time.sleep(delay)
            delay *= 2
            continue

        # Erro não recuperável
        response.raise_for_status()

    raise Exception('Todas as tentativas falharam')

# Uso
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Accept': 'application/json'
}

data = fetch_with_retry(
    'https://services.leadconnectorhq.com/contacts/',
    headers=headers,
    params={'locationId': 'SEU_LOCATION_ID', 'limit': 10}
)
print(data)
```

### 2. Valide dados antes de enviar

Evite erros `422` validando os dados no seu código antes de fazer a requisição:

- Email em formato válido
- Telefone com código do país (ex: `+5511999999999`)
- Campos obrigatórios preenchidos (`locationId`)
- Tamanho dos campos dentro do permitido

### 3. Monitore respostas

Registre os erros em logs para identificar padrões:

- Muitos `401` → Chave pode ter expirado
- Muitos `429` → Reduza a frequência de requisições
- Muitos `500` → Problema no servidor, entre em contato com o suporte

## Próximos passos

- [Contatos](../02-recursos/contatos.md) — Comece a usar a API
- [Paginação](../05-avancado/paginacao.md) — Como navegar resultados paginados
