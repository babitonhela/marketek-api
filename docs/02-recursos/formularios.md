---
título: Formulários
última_atualização: 2026-02-09
---

# Formulários

A API de Formulários permite listar os formulários configurados na sua subconta Marketek e acessar as submissões recebidas. Com ela, você pode integrar os dados capturados por formulários com sistemas externos como CRMs, planilhas e plataformas de automação.

## Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/forms/` | Listar formulários |
| `GET` | `/forms/submissions` | Listar submissões de formulários |

---

## Listar Formulários

**Endpoint:** `GET /forms/`

Retorna todos os formulários configurados na subconta.

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/forms/?locationId=SEU_LOCATION_ID' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/forms/?${params}`,
  {
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28'
    }
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/forms/'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}
params = {
    'locationId': 'SEU_LOCATION_ID'
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "forms": [
    {
      "id": "form_abc123",
      "locationId": "SEU_LOCATION_ID",
      "name": "Formulário de Contato - Site Principal",
      "createdAt": "2026-01-15T10:00:00Z"
    },
    {
      "id": "form_def456",
      "locationId": "SEU_LOCATION_ID",
      "name": "Solicitação de Orçamento",
      "createdAt": "2026-01-20T14:30:00Z"
    },
    {
      "id": "form_ghi789",
      "locationId": "SEU_LOCATION_ID",
      "name": "Inscrição - Webinar Marketing Digital",
      "createdAt": "2026-02-01T09:00:00Z"
    }
  ],
  "total": 3
}
```

> **Dica:** Anote o `id` do formulário desejado para usá-lo como filtro ao listar submissões.

---

## Listar Submissões

**Endpoint:** `GET /forms/submissions`

Retorna as submissões recebidas nos formulários da subconta. Você pode filtrar por formulário específico e por intervalo de datas.

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |
| `formId` | `string` | Não | Filtrar por ID do formulário |
| `startAt` | `string` | Não | Data de início do filtro (ISO 8601, ex: `2026-02-01T00:00:00Z`) |
| `endAt` | `string` | Não | Data de fim do filtro (ISO 8601, ex: `2026-02-28T23:59:59Z`) |
| `limit` | `integer` | Não | Resultados por página (padrão: 20, máx: 100) |
| `page` | `integer` | Não | Número da página (começa em 1) |

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/forms/submissions?locationId=SEU_LOCATION_ID&formId=form_abc123&limit=20&page=1' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID',
  formId: 'form_abc123',
  limit: '20',
  page: '1'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/forms/submissions?${params}`,
  {
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28'
    }
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/forms/submissions'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}
params = {
    'locationId': 'SEU_LOCATION_ID',
    'formId': 'form_abc123',
    'limit': 20,
    'page': 1
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "submissions": [
    {
      "id": "sub_001",
      "formId": "form_abc123",
      "contactId": "contato_xyz789",
      "createdAt": "2026-02-09T10:30:00Z",
      "others": {
        "nome_completo": "Maria Silva",
        "email": "maria@exemplo.com",
        "telefone": "+5511999999999",
        "mensagem": "Gostaria de saber mais sobre os serviços de marketing digital.",
        "como_conheceu": "Google"
      }
    },
    {
      "id": "sub_002",
      "formId": "form_abc123",
      "contactId": "contato_abc456",
      "createdAt": "2026-02-09T11:15:00Z",
      "others": {
        "nome_completo": "João Santos",
        "email": "joao@empresa.com",
        "telefone": "+5521988888888",
        "mensagem": "Preciso de ajuda com gestão de redes sociais para minha empresa.",
        "como_conheceu": "Indicação"
      }
    }
  ],
  "meta": {
    "total": 47,
    "currentPage": 1,
    "nextPage": 2,
    "limit": 20
  }
}
```

### Estrutura dos dados de submissão

Os dados preenchidos pelo usuário no formulário são retornados no campo `others` como pares de chave-valor. As chaves correspondem aos nomes dos campos configurados no formulário.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | `string` | ID único da submissão |
| `formId` | `string` | ID do formulário de origem |
| `contactId` | `string` | ID do contato criado ou associado à submissão |
| `createdAt` | `string` | Data e hora da submissão (ISO 8601) |
| `others` | `object` | Dados preenchidos no formulário (chave-valor) |

> **Nota:** A estrutura do campo `others` varia de acordo com os campos configurados em cada formulário. As chaves são os identificadores internos dos campos do formulário.

---

## Filtrar Submissões por Intervalo de Datas

Use os parâmetros `startAt` e `endAt` para buscar submissões em um período específico. Isso é especialmente útil para gerar relatórios periódicos ou sincronizar dados novos.

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/forms/submissions?locationId=SEU_LOCATION_ID&formId=form_abc123&startAt=2026-02-01T00:00:00Z&endAt=2026-02-09T23:59:59Z&limit=50&page=1' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID',
  formId: 'form_abc123',
  startAt: '2026-02-01T00:00:00Z',
  endAt: '2026-02-09T23:59:59Z',
  limit: '50',
  page: '1'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/forms/submissions?${params}`,
  {
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28'
    }
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/forms/submissions'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}
params = {
    'locationId': 'SEU_LOCATION_ID',
    'formId': 'form_abc123',
    'startAt': '2026-02-01T00:00:00Z',
    'endAt': '2026-02-09T23:59:59Z',
    'limit': 50,
    'page': 1
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "submissions": [
    {
      "id": "sub_010",
      "formId": "form_abc123",
      "contactId": "contato_mno345",
      "createdAt": "2026-02-03T08:20:00Z",
      "others": {
        "nome_completo": "Ana Oliveira",
        "email": "ana@exemplo.com",
        "telefone": "+5531977777777",
        "mensagem": "Quero agendar uma reunião.",
        "como_conheceu": "Instagram"
      }
    },
    {
      "id": "sub_015",
      "formId": "form_abc123",
      "contactId": "contato_pqr678",
      "createdAt": "2026-02-07T14:45:00Z",
      "others": {
        "nome_completo": "Carlos Pereira",
        "email": "carlos@empresa.com",
        "telefone": "+5541966666666",
        "mensagem": "Solicito proposta para gestão de tráfego pago.",
        "como_conheceu": "LinkedIn"
      }
    }
  ],
  "meta": {
    "total": 12,
    "currentPage": 1,
    "nextPage": null,
    "limit": 50
  }
}
```

> **Dica:** Quando `nextPage` retorna `null`, significa que não há mais páginas de resultados.

---

## Paginação de Submissões

Para navegar entre páginas de submissões, incremente o parâmetro `page`:

```python
import requests

url = 'https://services.leadconnectorhq.com/forms/submissions'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}

todas_submissoes = []
page = 1

while True:
    params = {
        'locationId': 'SEU_LOCATION_ID',
        'formId': 'form_abc123',
        'limit': 100,
        'page': page
    }

    response = requests.get(url, headers=headers, params=params)
    data = response.json()

    todas_submissoes.extend(data['submissions'])

    if data['meta']['nextPage'] is None:
        break

    page = data['meta']['nextPage']

print(f'Total de submissões coletadas: {len(todas_submissoes)}')
```

---

## Casos de uso comuns

- **Integração com planilhas:** Exporte submissões de formulários para Google Sheets ou Excel automaticamente
- **Qualificação de leads:** Leia os dados das submissões para classificar leads com base nas respostas dos campos
- **Sincronização com CRM externo:** Envie os dados de submissões para outro sistema assim que recebidos
- **Relatórios periódicos:** Use o filtro por datas para gerar relatórios semanais ou mensais de captação de leads
- **Webhooks + API:** Combine webhooks (para receber notificações em tempo real) com a API de Formulários (para buscar dados completos da submissão)
