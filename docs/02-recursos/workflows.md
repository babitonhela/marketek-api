---
título: Workflows
última_atualização: 2026-02-09
---

# Workflows

A API de Workflows permite listar os workflows de automação e matricular contatos em workflows da sua subconta Marketek.

> **Nota:** Workflows são criados e editados exclusivamente pela interface visual do Marketek. A API permite apenas **listar** os workflows existentes e **matricular contatos** neles.

## Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/workflows/` | Listar workflows da subconta |
| `POST` | `/workflows/{workflowId}/enroll` | Matricular contato em um workflow |

---

## Listar Workflows

**Endpoint:** `GET /workflows/`

Retorna todos os workflows configurados na sua subconta.

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da sua subconta |

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/workflows/?locationId=SEU_LOCATION_ID' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/workflows/?${params}`,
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

url = 'https://services.leadconnectorhq.com/workflows/'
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
  "workflows": [
    {
      "id": "workflow_abc123",
      "name": "Onboarding Novo Lead",
      "status": "active",
      "version": 2,
      "createdAt": "2026-01-15T10:00:00Z",
      "updatedAt": "2026-02-01T14:30:00Z"
    },
    {
      "id": "workflow_def456",
      "name": "Seguimento Pós-Venda",
      "status": "active",
      "version": 1,
      "createdAt": "2026-01-20T09:00:00Z",
      "updatedAt": "2026-01-20T09:00:00Z"
    },
    {
      "id": "workflow_ghi789",
      "name": "Reengajamento Inativos",
      "status": "draft",
      "version": 3,
      "createdAt": "2025-12-10T08:00:00Z",
      "updatedAt": "2026-02-05T16:45:00Z"
    }
  ]
}
```

**Campos da resposta:**

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | `string` | Identificador único do workflow |
| `name` | `string` | Nome do workflow definido na interface |
| `status` | `string` | Status atual: `active` ou `draft` |
| `version` | `integer` | Número da versão do workflow |
| `createdAt` | `string` | Data de criação (ISO 8601) |
| `updatedAt` | `string` | Data da última atualização (ISO 8601) |

> **Dica:** Apenas workflows com status `active` aceitam matrículas de contatos. Workflows em `draft` estão em rascunho e não podem ser utilizados via API.

---

## Matricular Contato no Workflow

**Endpoint:** `POST /workflows/{workflowId}/enroll`

Matricula um contato em um workflow de automação específico. Após a matrícula, o contato passará por todas as etapas definidas no workflow.

**Parâmetros de path:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `workflowId` | `string` | Sim | ID do workflow |

**Parâmetros do body:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `contactId` | `string` | Sim | ID do contato a ser matriculado |

### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/workflows/workflow_abc123/enroll' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "contactId": "contato_xyz789"
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const workflowId = 'workflow_abc123';

const response = await fetch(
  `https://services.leadconnectorhq.com/workflows/${workflowId}/enroll`,
  {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      contactId: 'contato_xyz789'
    })
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

workflow_id = 'workflow_abc123'
url = f'https://services.leadconnectorhq.com/workflows/{workflow_id}/enroll'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'contactId': 'contato_xyz789'
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "succeeded": true
}
```

### Possíveis Erros

| Código | Descrição |
|--------|-----------|
| `400 Bad Request` | `contactId` não informado ou inválido |
| `404 Not Found` | Workflow ou contato não encontrado |
| `422 Unprocessable Entity` | Workflow está em status `draft` e não aceita matrículas |
| `401 Unauthorized` | Chave de API inválida ou expirada |

---

## Exemplo Prático: Matricular Lead Automaticamente

Um caso de uso comum é matricular um contato em um workflow de onboarding logo após criá-lo via API.

### Fluxo completo em Python

```python
import requests

BASE_URL = 'https://services.leadconnectorhq.com'
HEADERS = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}

# 1. Criar o contato
contato_response = requests.post(
    f'{BASE_URL}/contacts/',
    json={
        'locationId': 'SEU_LOCATION_ID',
        'email': 'carlos@exemplo.com',
        'firstName': 'Carlos',
        'lastName': 'Mendes',
        'phone': '+5521988887777',
        'tags': ['lead-novo'],
        'source': 'integracao-site'
    },
    headers=HEADERS
)

contato = contato_response.json()
contact_id = contato['contact']['id']
print(f'Contato criado: {contact_id}')

# 2. Listar workflows para encontrar o correto
workflows_response = requests.get(
    f'{BASE_URL}/workflows/',
    headers=HEADERS,
    params={'locationId': 'SEU_LOCATION_ID'}
)

workflows = workflows_response.json()['workflows']
workflow_onboarding = next(
    (w for w in workflows if w['name'] == 'Onboarding Novo Lead' and w['status'] == 'active'),
    None
)

if workflow_onboarding is None:
    print('Workflow de onboarding não encontrado ou inativo.')
else:
    # 3. Matricular o contato no workflow
    enroll_response = requests.post(
        f'{BASE_URL}/workflows/{workflow_onboarding["id"]}/enroll',
        json={'contactId': contact_id},
        headers=HEADERS
    )

    resultado = enroll_response.json()
    if resultado.get('succeeded'):
        print(f'Contato {contact_id} matriculado no workflow "{workflow_onboarding["name"]}"')
    else:
        print('Falha ao matricular contato no workflow.')
```

### Fluxo completo em JavaScript

```javascript
const BASE_URL = 'https://services.leadconnectorhq.com';
const HEADERS = {
  'Authorization': 'Bearer SUA_CHAVE_API',
  'Version': '2021-07-28',
  'Content-Type': 'application/json'
};

// 1. Criar o contato
const contatoResponse = await fetch(`${BASE_URL}/contacts/`, {
  method: 'POST',
  headers: HEADERS,
  body: JSON.stringify({
    locationId: 'SEU_LOCATION_ID',
    email: 'carlos@exemplo.com',
    firstName: 'Carlos',
    lastName: 'Mendes',
    phone: '+5521988887777',
    tags: ['lead-novo'],
    source: 'integracao-site'
  })
});

const contato = await contatoResponse.json();
const contactId = contato.contact.id;
console.log(`Contato criado: ${contactId}`);

// 2. Listar workflows para encontrar o correto
const params = new URLSearchParams({ locationId: 'SEU_LOCATION_ID' });
const workflowsResponse = await fetch(`${BASE_URL}/workflows/?${params}`, {
  headers: HEADERS
});

const { workflows } = await workflowsResponse.json();
const workflowOnboarding = workflows.find(
  w => w.name === 'Onboarding Novo Lead' && w.status === 'active'
);

if (!workflowOnboarding) {
  console.log('Workflow de onboarding não encontrado ou inativo.');
} else {
  // 3. Matricular o contato no workflow
  const enrollResponse = await fetch(
    `${BASE_URL}/workflows/${workflowOnboarding.id}/enroll`,
    {
      method: 'POST',
      headers: HEADERS,
      body: JSON.stringify({ contactId })
    }
  );

  const resultado = await enrollResponse.json();
  if (resultado.succeeded) {
    console.log(`Contato ${contactId} matriculado no workflow "${workflowOnboarding.name}"`);
  } else {
    console.log('Falha ao matricular contato no workflow.');
  }
}
```

---

## Observações Importantes

- **Workflows são gerenciados pela interface:** A API não permite criar, editar ou deletar workflows. Toda a construção visual é feita no painel do Marketek.
- **Um contato pode estar em múltiplos workflows:** Não há restrição para matricular o mesmo contato em diferentes workflows simultaneamente.
- **Rematrículas:** Se um contato já está matriculado em um workflow, uma nova chamada de matrícula pode reiniciá-lo no início do fluxo, dependendo da configuração do workflow.
- **Workflows inativos:** Workflows com status `draft` não aceitam matrículas. Certifique-se de que o workflow está com status `active`.

---

## Próximos Passos

- [Contatos](contatos.md) — Criar e gerenciar contatos antes de matriculá-los
- [Webhooks](../03-webhooks/index.md) — Receba notificações quando eventos acontecem nos workflows
