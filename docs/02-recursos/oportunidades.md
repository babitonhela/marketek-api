---
título: Oportunidades
última_atualização: 2026-02-09
---

# Oportunidades

A API de Oportunidades permite gerenciar oportunidades de negócio, pipelines e estágios da sua subconta Marketek. Oportunidades representam negociações em andamento e são organizadas em pipelines com estágios configuráveis, permitindo o acompanhamento completo do funil de vendas.

## Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/opportunities/search` | Listar/buscar oportunidades |
| `GET` | `/opportunities/{opportunityId}` | Buscar oportunidade por ID |
| `POST` | `/opportunities/` | Criar oportunidade |
| `PUT` | `/opportunities/{opportunityId}` | Atualizar oportunidade |
| `DELETE` | `/opportunities/{opportunityId}` | Deletar oportunidade |
| `GET` | `/opportunities/pipelines` | Listar pipelines |
| `GET` | `/opportunities/pipelines/{pipelineId}` | Buscar pipeline por ID |

---

## Listar/Buscar Oportunidades

**Endpoint:** `GET /opportunities/search`

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |
| `pipelineId` | `string` | Não | Filtrar por pipeline específico |
| `query` | `string` | Não | Busca por nome da oportunidade |
| `status` | `string` | Não | Filtrar por status: `open`, `won`, `lost`, `abandoned` |
| `limit` | `integer` | Não | Resultados por página (padrão: 20, máx: 100) |
| `startAfterId` | `string` | Não | ID da última oportunidade da página anterior |

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/opportunities/search?locationId=SEU_LOCATION_ID&pipelineId=pipe_abc123&status=open&limit=20' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID',
  pipelineId: 'pipe_abc123',
  status: 'open',
  limit: '20'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/opportunities/search?${params}`,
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

url = 'https://services.leadconnectorhq.com/opportunities/search'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}
params = {
    'locationId': 'SEU_LOCATION_ID',
    'pipelineId': 'pipe_abc123',
    'status': 'open',
    'limit': 20
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "opportunities": [
    {
      "id": "opp_abc123",
      "name": "Proposta Acme Tecnologia",
      "monetaryValue": 15000.00,
      "pipelineId": "pipe_abc123",
      "pipelineStageId": "stage_negociacao",
      "status": "open",
      "contactId": "abc123xyz",
      "locationId": "SEU_LOCATION_ID",
      "assignedTo": "user_456",
      "createdAt": "2026-01-20T10:00:00Z",
      "updatedAt": "2026-02-05T14:30:00Z"
    },
    {
      "id": "opp_def456",
      "name": "Contrato Distribuidora Nacional",
      "monetaryValue": 42000.00,
      "pipelineId": "pipe_abc123",
      "pipelineStageId": "stage_proposta",
      "status": "open",
      "contactId": "def456xyz",
      "locationId": "SEU_LOCATION_ID",
      "assignedTo": "user_789",
      "createdAt": "2026-02-01T09:00:00Z",
      "updatedAt": "2026-02-08T11:00:00Z"
    }
  ],
  "meta": {
    "total": 48,
    "nextPageUrl": "https://services.leadconnectorhq.com/opportunities/search?locationId=SEU_LOCATION_ID&pipelineId=pipe_abc123&status=open&startAfterId=opp_def456&limit=20",
    "startAfterId": "opp_def456"
  }
}
```

---

## Buscar Oportunidade por ID

**Endpoint:** `GET /opportunities/{opportunityId}`

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/opportunities/opp_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const opportunityId = 'opp_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/opportunities/${opportunityId}`,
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

opportunity_id = 'opp_abc123'
url = f'https://services.leadconnectorhq.com/opportunities/{opportunity_id}'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}

response = requests.get(url, headers=headers)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "opportunity": {
    "id": "opp_abc123",
    "name": "Proposta Acme Tecnologia",
    "monetaryValue": 15000.00,
    "pipelineId": "pipe_abc123",
    "pipelineStageId": "stage_negociacao",
    "status": "open",
    "contactId": "abc123xyz",
    "locationId": "SEU_LOCATION_ID",
    "assignedTo": "user_456",
    "source": "api",
    "createdAt": "2026-01-20T10:00:00Z",
    "updatedAt": "2026-02-05T14:30:00Z"
  }
}
```

---

## Criar Oportunidade

**Endpoint:** `POST /opportunities/`

**Parâmetros obrigatórios:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `pipelineId` | `string` | ID do pipeline |
| `locationId` | `string` | ID da sua subconta |
| `contactId` | `string` | ID do contato associado |
| `name` | `string` | Nome da oportunidade |
| `pipelineStageId` | `string` | ID do estágio no pipeline |

**Parâmetros opcionais:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `status` | `string` | Status: `open`, `won`, `lost`, `abandoned` (padrão: `open`) |
| `monetaryValue` | `number` | Valor monetário da oportunidade |
| `assignedTo` | `string` | ID do usuário responsável |
| `source` | `string` | Origem da oportunidade (ex: `"api"`, `"formulario"`) |

> **Importante:** Para obter os IDs de `pipelineId` e `pipelineStageId`, utilize os endpoints de [Pipelines](#listar-pipelines) descritos abaixo.

### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/opportunities/' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "pipelineId": "pipe_abc123",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "abc123xyz",
    "name": "Proposta Acme Tecnologia",
    "pipelineStageId": "stage_novo_lead",
    "status": "open",
    "monetaryValue": 15000.00
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const response = await fetch('https://services.leadconnectorhq.com/opportunities/', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    pipelineId: 'pipe_abc123',
    locationId: 'SEU_LOCATION_ID',
    contactId: 'abc123xyz',
    name: 'Proposta Acme Tecnologia',
    pipelineStageId: 'stage_novo_lead',
    status: 'open',
    monetaryValue: 15000.00
  })
});

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/opportunities/'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'pipelineId': 'pipe_abc123',
    'locationId': 'SEU_LOCATION_ID',
    'contactId': 'abc123xyz',
    'name': 'Proposta Acme Tecnologia',
    'pipelineStageId': 'stage_novo_lead',
    'status': 'open',
    'monetaryValue': 15000.00
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (201 Created)

```json
{
  "opportunity": {
    "id": "opp_abc123",
    "name": "Proposta Acme Tecnologia",
    "monetaryValue": 15000.00,
    "pipelineId": "pipe_abc123",
    "pipelineStageId": "stage_novo_lead",
    "status": "open",
    "contactId": "abc123xyz",
    "locationId": "SEU_LOCATION_ID",
    "createdAt": "2026-02-09T14:30:00Z",
    "updatedAt": "2026-02-09T14:30:00Z"
  }
}
```

---

## Atualizar Oportunidade

**Endpoint:** `PUT /opportunities/{opportunityId}`

Envie apenas os campos que deseja atualizar. Campos não enviados permanecem inalterados.

### Exemplo: cURL

```bash
curl -X PUT 'https://services.leadconnectorhq.com/opportunities/opp_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "pipelineStageId": "stage_negociacao",
    "monetaryValue": 18000.00,
    "status": "open"
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const opportunityId = 'opp_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/opportunities/${opportunityId}`,
  {
    method: 'PUT',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      pipelineStageId: 'stage_negociacao',
      monetaryValue: 18000.00,
      status: 'open'
    })
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

opportunity_id = 'opp_abc123'
url = f'https://services.leadconnectorhq.com/opportunities/{opportunity_id}'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'pipelineStageId': 'stage_negociacao',
    'monetaryValue': 18000.00,
    'status': 'open'
}

response = requests.put(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "opportunity": {
    "id": "opp_abc123",
    "name": "Proposta Acme Tecnologia",
    "monetaryValue": 18000.00,
    "pipelineId": "pipe_abc123",
    "pipelineStageId": "stage_negociacao",
    "status": "open",
    "contactId": "abc123xyz",
    "updatedAt": "2026-02-09T16:00:00Z"
  },
  "succeeded": true
}
```

---

## Deletar Oportunidade

**Endpoint:** `DELETE /opportunities/{opportunityId}`

> **Atenção:** Esta ação é irreversível. A oportunidade será removida permanentemente do pipeline.

### Exemplo: cURL

```bash
curl -X DELETE 'https://services.leadconnectorhq.com/opportunities/opp_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const opportunityId = 'opp_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/opportunities/${opportunityId}`,
  {
    method: 'DELETE',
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

opportunity_id = 'opp_abc123'
url = f'https://services.leadconnectorhq.com/opportunities/{opportunity_id}'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}

response = requests.delete(url, headers=headers)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "succeeded": true,
  "message": "Opportunity deleted successfully"
}
```

---

## Pipelines e Estágios

Pipelines organizam suas oportunidades em estágios sequenciais que representam o funil de vendas. Cada subconta pode ter múltiplos pipelines, e cada pipeline contém estágios configuráveis.

### Listar Pipelines

**Endpoint:** `GET /opportunities/pipelines`

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |

#### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/opportunities/pipelines?locationId=SEU_LOCATION_ID' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

#### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/opportunities/pipelines?${params}`,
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

#### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/opportunities/pipelines'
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

#### Resposta de Sucesso (200 OK)

```json
{
  "pipelines": [
    {
      "id": "pipe_abc123",
      "name": "Vendas B2B",
      "locationId": "SEU_LOCATION_ID",
      "stages": [
        {
          "id": "stage_novo_lead",
          "name": "Novo Lead",
          "position": 0
        },
        {
          "id": "stage_qualificacao",
          "name": "Qualificação",
          "position": 1
        },
        {
          "id": "stage_proposta",
          "name": "Proposta Enviada",
          "position": 2
        },
        {
          "id": "stage_negociacao",
          "name": "Negociação",
          "position": 3
        },
        {
          "id": "stage_fechamento",
          "name": "Fechamento",
          "position": 4
        }
      ]
    },
    {
      "id": "pipe_def456",
      "name": "Pós-Venda",
      "locationId": "SEU_LOCATION_ID",
      "stages": [
        {
          "id": "stage_onboarding",
          "name": "Onboarding",
          "position": 0
        },
        {
          "id": "stage_implantacao",
          "name": "Implantação",
          "position": 1
        },
        {
          "id": "stage_acompanhamento",
          "name": "Acompanhamento",
          "position": 2
        }
      ]
    }
  ]
}
```

---

### Buscar Pipeline por ID

**Endpoint:** `GET /opportunities/pipelines/{pipelineId}`

Este endpoint retorna os detalhes completos de um pipeline, incluindo todos os seus estágios.

#### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/opportunities/pipelines/pipe_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

#### Exemplo: JavaScript (fetch)

```javascript
const pipelineId = 'pipe_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/opportunities/pipelines/${pipelineId}`,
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

#### Exemplo: Python (requests)

```python
import requests

pipeline_id = 'pipe_abc123'
url = f'https://services.leadconnectorhq.com/opportunities/pipelines/{pipeline_id}'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}

response = requests.get(url, headers=headers)
print(response.json())
```

#### Resposta de Sucesso (200 OK)

```json
{
  "pipeline": {
    "id": "pipe_abc123",
    "name": "Vendas B2B",
    "locationId": "SEU_LOCATION_ID",
    "stages": [
      {
        "id": "stage_novo_lead",
        "name": "Novo Lead",
        "position": 0
      },
      {
        "id": "stage_qualificacao",
        "name": "Qualificação",
        "position": 1
      },
      {
        "id": "stage_proposta",
        "name": "Proposta Enviada",
        "position": 2
      },
      {
        "id": "stage_negociacao",
        "name": "Negociação",
        "position": 3
      },
      {
        "id": "stage_fechamento",
        "name": "Fechamento",
        "position": 4
      }
    ]
  }
}
```

---

## Status de Oportunidades

As oportunidades possuem quatro valores possíveis de status:

| Status | Descrição |
|--------|-----------|
| `open` | Oportunidade em andamento, ainda não finalizada |
| `won` | Oportunidade ganha — negócio fechado com sucesso |
| `lost` | Oportunidade perdida — negócio não foi concretizado |
| `abandoned` | Oportunidade abandonada — sem continuidade |

> **Dica:** Ao atualizar o status de uma oportunidade para `won`, considere também mover a oportunidade para o último estágio do pipeline para manter a consistência visual do funil.

### Exemplo: Marcar oportunidade como ganha

```bash
curl -X PUT 'https://services.leadconnectorhq.com/opportunities/opp_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "status": "won",
    "pipelineStageId": "stage_fechamento"
  }'
```

```javascript
const opportunityId = 'opp_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/opportunities/${opportunityId}`,
  {
    method: 'PUT',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      status: 'won',
      pipelineStageId: 'stage_fechamento'
    })
  }
);
const data = await response.json();
```

```python
import requests

opportunity_id = 'opp_abc123'
url = f'https://services.leadconnectorhq.com/opportunities/{opportunity_id}'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'status': 'won',
    'pipelineStageId': 'stage_fechamento'
}

response = requests.put(url, json=payload, headers=headers)
print(response.json())
```

---

## Casos de uso comuns

- **Funil de vendas:** Crie oportunidades automaticamente quando novos leads entram e mova-os entre estágios conforme avançam no processo comercial.
- **Relatórios de pipeline:** Use a busca com filtros de status para gerar relatórios de conversão e previsão de receita.
- **Integração com CRM externo:** Sincronize oportunidades entre a plataforma Marketek e seu CRM utilizando a API de busca e atualização.
- **Automação de follow-up:** Monitore oportunidades em estágios específicos e acione comunicações automáticas via a [API de Contatos](./contatos.md).
- **Paginação:** Para navegar entre páginas de resultados, veja [Paginação](../05-avancado/paginacao.md).
