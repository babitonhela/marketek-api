---
título: Paginação
última_atualização: 2026-02-09
---

# Paginação

Muitos endpoints da API do Marketek retornam listas de recursos. Quando a quantidade de resultados é grande, a resposta é dividida em **páginas**. Esta seção explica como navegar entre as páginas corretamente.

## Estilos de paginação

A API utiliza diferentes estilos de paginação dependendo do endpoint. Conheça os dois principais:

| Estilo | Parâmetros | Usado em |
|--------|------------|----------|
| **Cursor** (recomendado) | `startAfterId` + `limit` | Contatos, oportunidades, conversas |
| **Offset** (legado) | `page` + `limit` ou `skip` + `limit` | Alguns endpoints mais antigos |

> **Dica:** Sempre consulte a documentação do endpoint específico para saber qual estilo de paginação ele utiliza.

## Paginação por cursor (startAfterId)

A paginação por cursor é o método mais confiável. Em vez de usar números de página, você informa o **ID do último item recebido** para obter a próxima página.

### Como funciona

1. Faça a primeira requisição com apenas o `limit`
2. Na resposta, localize o campo `meta.startAfterId` (ou o ID do último item)
3. Use esse valor como parâmetro `startAfterId` na próxima requisição
4. Repita até que não haja mais resultados

### Objeto meta

A maioria dos endpoints retorna um objeto `meta` com informações de paginação:

```json
{
  "data": [ ... ],
  "meta": {
    "total": 347,
    "nextPageUrl": "https://services.leadconnectorhq.com/contacts/?locationId=abc123&limit=20&startAfterId=contact_xyz789",
    "startAfterId": "contact_xyz789"
  }
}
```

| Campo | Descrição |
|-------|-----------|
| `meta.total` | Número total de registros |
| `meta.nextPageUrl` | URL completa para a próxima página (quando disponível) |
| `meta.startAfterId` | ID a ser usado como cursor na próxima requisição |

### Detectando a última página

Você chegou na última página quando:
- O campo `meta.nextPageUrl` está ausente ou é `null`
- O campo `meta.startAfterId` está ausente ou é `null`
- A lista de resultados retorna **vazia** (`[]`)

## Parâmetros comuns

| Parâmetro | Tipo | Padrão | Máximo | Descrição |
|-----------|------|--------|--------|-----------|
| `limit` | integer | 20 | 100 | Quantidade de itens por página |
| `startAfterId` | string | — | — | ID do último item da página anterior (cursor) |
| `startAfter` | integer | — | — | Timestamp em milissegundos (alguns endpoints) |
| `page` | integer | 1 | — | Número da página (endpoints com paginação offset) |
| `skip` | integer | 0 | — | Quantidade de itens a pular (endpoints com paginação offset) |

## Passo a passo

### 1. Primeira página

Faça a requisição sem `startAfterId`:

```
GET /contacts/?locationId=abc123&limit=20
```

### 2. Próxima página

Use o `startAfterId` retornado na resposta anterior:

```
GET /contacts/?locationId=abc123&limit=20&startAfterId=contact_xyz789
```

### 3. Repita até o fim

Continue até que `meta.startAfterId` seja `null` ou a lista venha vazia.

## Exemplos completos

### cURL

```bash
#!/bin/bash

LOCATION_ID="sua_location_id"
API_KEY="sua_api_key"
BASE_URL="https://services.leadconnectorhq.com"
LIMIT=20
START_AFTER=""
PAGE=1

while true; do
  echo "Buscando página $PAGE..."

  if [ -z "$START_AFTER" ]; then
    URL="$BASE_URL/contacts/?locationId=$LOCATION_ID&limit=$LIMIT"
  else
    URL="$BASE_URL/contacts/?locationId=$LOCATION_ID&limit=$LIMIT&startAfterId=$START_AFTER"
  fi

  RESPONSE=$(curl -s -X GET "$URL" \
    -H "Authorization: Bearer $API_KEY" \
    -H "Version: 2021-07-28")

  # Extrair quantidade de contatos retornados
  COUNT=$(echo "$RESPONSE" | jq '.contacts | length')

  echo "Página $PAGE: $COUNT contatos recebidos"

  # Se não retornou resultados, chegamos ao fim
  if [ "$COUNT" -eq 0 ]; then
    echo "Fim da paginação."
    break
  fi

  # Extrair startAfterId para a próxima página
  START_AFTER=$(echo "$RESPONSE" | jq -r '.meta.startAfterId // empty')

  # Se não há próximo cursor, chegamos ao fim
  if [ -z "$START_AFTER" ]; then
    echo "Última página alcançada."
    break
  fi

  PAGE=$((PAGE + 1))

  # Pausa para respeitar rate limits
  sleep 0.5
done
```

### JavaScript

```javascript
async function buscarTodosContatos(locationId, apiKey) {
  const baseUrl = "https://services.leadconnectorhq.com";
  const limit = 20;
  let startAfterId = null;
  let todosContatos = [];
  let pagina = 1;

  while (true) {
    console.log(`Buscando página ${pagina}...`);

    // Montar URL com parâmetros
    const params = new URLSearchParams({
      locationId,
      limit: limit.toString(),
    });

    if (startAfterId) {
      params.set("startAfterId", startAfterId);
    }

    const response = await fetch(`${baseUrl}/contacts/?${params}`, {
      headers: {
        Authorization: `Bearer ${apiKey}`,
        Version: "2021-07-28",
      },
    });

    if (!response.ok) {
      throw new Error(`Erro na API: ${response.status}`);
    }

    const data = await response.json();
    const contatos = data.contacts || [];

    console.log(`Página ${pagina}: ${contatos.length} contatos recebidos`);

    // Adicionar ao array total
    todosContatos = todosContatos.concat(contatos);

    // Verificar se há próxima página
    if (contatos.length === 0 || !data.meta?.startAfterId) {
      console.log("Paginação completa.");
      break;
    }

    startAfterId = data.meta.startAfterId;
    pagina++;

    // Pausa para respeitar rate limits
    await new Promise((resolve) => setTimeout(resolve, 500));
  }

  console.log(`Total de contatos: ${todosContatos.length}`);
  return todosContatos;
}

// Uso
const contatos = await buscarTodosContatos("sua_location_id", "sua_api_key");
```

### Python

```python
import requests
import time


def buscar_todos_contatos(location_id: str, api_key: str) -> list:
    """Busca todos os contatos de uma subconta usando paginação por cursor."""

    base_url = "https://services.leadconnectorhq.com"
    limit = 20
    start_after_id = None
    todos_contatos = []
    pagina = 1

    headers = {
        "Authorization": f"Bearer {api_key}",
        "Version": "2021-07-28",
    }

    while True:
        print(f"Buscando página {pagina}...")

        params = {
            "locationId": location_id,
            "limit": limit,
        }

        if start_after_id:
            params["startAfterId"] = start_after_id

        response = requests.get(
            f"{base_url}/contacts/",
            headers=headers,
            params=params,
        )
        response.raise_for_status()

        data = response.json()
        contatos = data.get("contacts", [])

        print(f"Página {pagina}: {len(contatos)} contatos recebidos")

        todos_contatos.extend(contatos)

        # Verificar se há próxima página
        meta = data.get("meta", {})
        start_after_id = meta.get("startAfterId")

        if not contatos or not start_after_id:
            print("Paginação completa.")
            break

        pagina += 1

        # Pausa para respeitar rate limits
        time.sleep(0.5)

    print(f"Total de contatos: {len(todos_contatos)}")
    return todos_contatos


# Uso
contatos = buscar_todos_contatos("sua_location_id", "sua_api_key")
```

## Paginação por offset (page)

Alguns endpoints mais antigos utilizam paginação por offset com o parâmetro `page`:

```bash
# Página 1
curl -X GET "https://services.leadconnectorhq.com/conversations/search?locationId=abc123&limit=20&page=1" \
  -H "Authorization: Bearer SUA_API_KEY" \
  -H "Version: 2021-07-28"

# Página 2
curl -X GET "https://services.leadconnectorhq.com/conversations/search?locationId=abc123&limit=20&page=2" \
  -H "Authorization: Bearer SUA_API_KEY" \
  -H "Version: 2021-07-28"
```

> **Nota:** Quando usar paginação por offset, navegue as páginas sequencialmente (1, 2, 3...). Não pule páginas, pois novos registros podem alterar a posição dos itens.

## Boas práticas

### Faça

- **Respeite os rate limits** — adicione pausas entre as requisições de paginação
- **Use o menor `limit` suficiente** — se você precisa de poucos registros, não peça 100 por página
- **Trate respostas vazias** — sempre verifique se a lista retornada está vazia antes de continuar
- **Salve o progresso** — em processos longos, salve o último `startAfterId` para poder retomar em caso de falha
- **Use `meta.nextPageUrl`** — quando disponível, é a forma mais simples de avançar para a próxima página

### Evite

- **Não pule páginas** na paginação por offset — dados podem ser perdidos ou duplicados
- **Não ignore erros** — se uma requisição falhar, trate o erro antes de continuar
- **Não faça requisições em paralelo** — pagine sequencialmente para evitar inconsistências
- **Não assuma uma quantidade fixa de páginas** — sempre use a condição de parada correta (lista vazia ou cursor nulo)

## Referência rápida

```
Primeira página:
  GET /contacts/?locationId=abc123&limit=20

Próximas páginas:
  GET /contacts/?locationId=abc123&limit=20&startAfterId=ID_DO_ULTIMO

Condições de parada:
  - meta.startAfterId == null
  - meta.nextPageUrl == null
  - Lista de resultados vazia
```
