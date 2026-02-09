---
título: Contatos
última_atualização: 2026-02-09
---

# Contatos

A API de Contatos permite criar, buscar, atualizar e gerenciar os contatos da sua subconta Marketek. É o recurso mais utilizado da API e ponto de partida para a maioria das integrações.

## Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `POST` | `/contacts/` | Criar contato |
| `GET` | `/contacts/{contactId}` | Buscar contato por ID |
| `PUT` | `/contacts/{contactId}` | Atualizar contato |
| `DELETE` | `/contacts/{contactId}` | Deletar contato |
| `GET` | `/contacts/` | Listar contatos |
| `GET` | `/contacts/search/duplicate` | Buscar contato por email ou telefone |
| `POST` | `/contacts/{contactId}/tags` | Adicionar tags |
| `DELETE` | `/contacts/{contactId}/tags` | Remover tags |
| `GET` | `/contacts/{contactId}/notes` | Listar notas |
| `POST` | `/contacts/{contactId}/notes` | Criar nota |
| `PUT` | `/contacts/{contactId}/notes/{noteId}` | Atualizar nota |
| `DELETE` | `/contacts/{contactId}/notes/{noteId}` | Deletar nota |
| `GET` | `/contacts/{contactId}/tasks` | Listar tarefas |
| `POST` | `/contacts/{contactId}/tasks` | Criar tarefa |

---

## Criar um Contato

**Endpoint:** `POST /contacts/`

**Parâmetros obrigatórios:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `locationId` | `string` | ID da sua subconta |

**Parâmetros opcionais:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `email` | `string` | Endereço de email |
| `phone` | `string` | Telefone com código do país (ex: `+5511999999999`) |
| `firstName` | `string` | Primeiro nome |
| `lastName` | `string` | Sobrenome |
| `name` | `string` | Nome completo (alternativa a firstName + lastName) |
| `tags` | `array` | Lista de tags (ex: `["lead", "site"]`) |
| `source` | `string` | Origem do contato (ex: `"api"`, `"formulario"`) |
| `companyName` | `string` | Nome da empresa |
| `website` | `string` | URL do site |
| `address1` | `string` | Endereço (linha 1) |
| `city` | `string` | Cidade |
| `state` | `string` | Estado |
| `postalCode` | `string` | CEP |
| `country` | `string` | País |
| `timezone` | `string` | Fuso horário (ex: `"America/Sao_Paulo"`) |
| `dnd` | `boolean` | Do Not Disturb — bloqueia comunicações |
| `customFields` | `array` | Campos personalizados (veja abaixo) |

**Formato de `customFields`:**

```json
[
  {
    "id": "ID_DO_CAMPO",
    "value": "valor_do_campo"
  }
]
```

> Para obter os IDs dos campos personalizados, use o endpoint `GET /locations/{locationId}/customFields`. Veja a seção [Campos personalizados](#campos-personalizados) abaixo.

### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/contacts/' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "locationId": "SEU_LOCATION_ID",
    "email": "maria@exemplo.com",
    "firstName": "Maria",
    "lastName": "Silva",
    "phone": "+5511999999999",
    "tags": ["lead-via-api"],
    "source": "integracao-erp",
    "customFields": [
      {
        "id": "campo_cpf_id",
        "value": "123.456.789-00"
      }
    ]
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const response = await fetch('https://services.leadconnectorhq.com/contacts/', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    locationId: 'SEU_LOCATION_ID',
    email: 'maria@exemplo.com',
    firstName: 'Maria',
    lastName: 'Silva',
    phone: '+5511999999999',
    tags: ['lead-via-api'],
    source: 'integracao-erp',
    customFields: [
      { id: 'campo_cpf_id', value: '123.456.789-00' }
    ]
  })
});

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/contacts/'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'locationId': 'SEU_LOCATION_ID',
    'email': 'maria@exemplo.com',
    'firstName': 'Maria',
    'lastName': 'Silva',
    'phone': '+5511999999999',
    'tags': ['lead-via-api'],
    'source': 'integracao-erp',
    'customFields': [
        {'id': 'campo_cpf_id', 'value': '123.456.789-00'}
    ]
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (201 Created)

```json
{
  "contact": {
    "id": "abc123xyz",
    "locationId": "SEU_LOCATION_ID",
    "email": "maria@exemplo.com",
    "firstName": "Maria",
    "lastName": "Silva",
    "phone": "+5511999999999",
    "tags": ["lead-via-api"],
    "source": "integracao-erp",
    "dateAdded": "2026-02-09T14:30:00Z",
    "customFields": [
      { "id": "campo_cpf_id", "value": "123.456.789-00" }
    ]
  }
}
```

---

## Buscar Contato por ID

**Endpoint:** `GET /contacts/{contactId}`

### cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/contacts/abc123xyz' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### JavaScript (fetch)

```javascript
const contactId = 'abc123xyz';
const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/${contactId}`,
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

### Python (requests)

```python
import requests

contact_id = 'abc123xyz'
url = f'https://services.leadconnectorhq.com/contacts/{contact_id}'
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
  "contact": {
    "id": "abc123xyz",
    "locationId": "SEU_LOCATION_ID",
    "email": "maria@exemplo.com",
    "firstName": "Maria",
    "lastName": "Silva",
    "phone": "+5511999999999",
    "tags": ["lead-via-api"],
    "source": "integracao-erp",
    "dateAdded": "2026-02-09T14:30:00Z",
    "customFields": []
  }
}
```

---

## Atualizar Contato

**Endpoint:** `PUT /contacts/{contactId}`

Envie apenas os campos que deseja atualizar. Campos não enviados permanecem inalterados.

### cURL

```bash
curl -X PUT 'https://services.leadconnectorhq.com/contacts/abc123xyz' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "firstName": "Maria Eduarda",
    "tags": ["lead-via-api", "cliente-vip"]
  }'
```

### JavaScript (fetch)

```javascript
const contactId = 'abc123xyz';
const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/${contactId}`,
  {
    method: 'PUT',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      firstName: 'Maria Eduarda',
      tags: ['lead-via-api', 'cliente-vip']
    })
  }
);

const data = await response.json();
console.log(data);
```

### Python (requests)

```python
import requests

contact_id = 'abc123xyz'
url = f'https://services.leadconnectorhq.com/contacts/{contact_id}'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'firstName': 'Maria Eduarda',
    'tags': ['lead-via-api', 'cliente-vip']
}

response = requests.put(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "contact": {
    "id": "abc123xyz",
    "firstName": "Maria Eduarda",
    "lastName": "Silva",
    "tags": ["lead-via-api", "cliente-vip"]
  },
  "succeeded": true
}
```

---

## Deletar Contato

**Endpoint:** `DELETE /contacts/{contactId}`

> **Atenção:** Esta ação é irreversível. O contato e todos os dados associados serão removidos permanentemente.

### cURL

```bash
curl -X DELETE 'https://services.leadconnectorhq.com/contacts/abc123xyz' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### JavaScript (fetch)

```javascript
const contactId = 'abc123xyz';
const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/${contactId}`,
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

### Python (requests)

```python
import requests

contact_id = 'abc123xyz'
url = f'https://services.leadconnectorhq.com/contacts/{contact_id}'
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
  "message": "Contact deleted successfully"
}
```

---

## Listar Contatos

**Endpoint:** `GET /contacts/`

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |
| `limit` | `integer` | Não | Resultados por página (padrão: 20, máx: 100) |
| `query` | `string` | Não | Busca por nome, email ou telefone |
| `startAfterId` | `string` | Não | ID do último contato da página anterior |

### cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/contacts/?locationId=SEU_LOCATION_ID&limit=20' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID',
  limit: '20'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/?${params}`,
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

### Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/contacts/'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}
params = {
    'locationId': 'SEU_LOCATION_ID',
    'limit': 20
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "contacts": [
    {
      "id": "abc123",
      "email": "maria@exemplo.com",
      "firstName": "Maria",
      "lastName": "Silva"
    },
    {
      "id": "def456",
      "email": "joao@exemplo.com",
      "firstName": "João",
      "lastName": "Santos"
    }
  ],
  "meta": {
    "total": 150,
    "nextPageUrl": "https://services.leadconnectorhq.com/contacts/?locationId=SEU_LOCATION_ID&startAfterId=def456&limit=20",
    "startAfterId": "def456"
  }
}
```

> Para navegar entre páginas, veja [Paginação](../05-avancado/paginacao.md).

---

## Buscar Contato por Email ou Telefone

**Endpoint:** `GET /contacts/search/duplicate`

Este endpoint é essencial para **evitar contatos duplicados**. Use-o antes de criar um novo contato.

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |
| `email` | `string` | Não* | Email para buscar |
| `phone` | `string` | Não* | Telefone para buscar |

> *Informe pelo menos `email` ou `phone`.

### cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/contacts/search/duplicate?locationId=SEU_LOCATION_ID&email=maria@exemplo.com' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID',
  email: 'maria@exemplo.com'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/search/duplicate?${params}`,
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

### Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/contacts/search/duplicate'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}
params = {
    'locationId': 'SEU_LOCATION_ID',
    'email': 'maria@exemplo.com'
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Resposta — Contato encontrado (200 OK)

```json
{
  "contact": {
    "id": "abc123xyz",
    "email": "maria@exemplo.com",
    "firstName": "Maria",
    "lastName": "Silva"
  }
}
```

### Resposta — Contato não encontrado (200 OK)

```json
{
  "contact": null
}
```

> Veja o guia completo em [Buscar contato antes de criar](../04-guias/buscar-contato.md).

---

## Tags

### Adicionar Tags

**Endpoint:** `POST /contacts/{contactId}/tags`

```bash
curl -X POST 'https://services.leadconnectorhq.com/contacts/abc123xyz/tags' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "tags": ["cliente-vip", "comprou-2026"]
  }'
```

```javascript
const contactId = 'abc123xyz';
const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/${contactId}/tags`,
  {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      tags: ['cliente-vip', 'comprou-2026']
    })
  }
);
const data = await response.json();
```

```python
import requests

contact_id = 'abc123xyz'
url = f'https://services.leadconnectorhq.com/contacts/{contact_id}/tags'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}

response = requests.post(url, json={'tags': ['cliente-vip', 'comprou-2026']}, headers=headers)
print(response.json())
```

### Remover Tags

**Endpoint:** `DELETE /contacts/{contactId}/tags`

```bash
curl -X DELETE 'https://services.leadconnectorhq.com/contacts/abc123xyz/tags' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "tags": ["comprou-2026"]
  }'
```

```javascript
const contactId = 'abc123xyz';
const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/${contactId}/tags`,
  {
    method: 'DELETE',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      tags: ['comprou-2026']
    })
  }
);
const data = await response.json();
```

```python
import requests

contact_id = 'abc123xyz'
url = f'https://services.leadconnectorhq.com/contacts/{contact_id}/tags'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}

response = requests.delete(url, json={'tags': ['comprou-2026']}, headers=headers)
print(response.json())
```

---

## Notas de Contato

### Listar Notas

**Endpoint:** `GET /contacts/{contactId}/notes`

```bash
curl -X GET 'https://services.leadconnectorhq.com/contacts/abc123xyz/notes' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

```javascript
const contactId = 'abc123xyz';
const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/${contactId}/notes`,
  {
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28'
    }
  }
);
const data = await response.json();
```

```python
import requests

contact_id = 'abc123xyz'
url = f'https://services.leadconnectorhq.com/contacts/{contact_id}/notes'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}

response = requests.get(url, headers=headers)
print(response.json())
```

### Criar Nota

**Endpoint:** `POST /contacts/{contactId}/notes`

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `body` | `string` | Sim | Conteúdo da nota |
| `userId` | `string` | Não | ID do usuário que criou a nota |

```bash
curl -X POST 'https://services.leadconnectorhq.com/contacts/abc123xyz/notes' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "body": "Cliente entrou em contato solicitando demonstração do produto."
  }'
```

```javascript
const contactId = 'abc123xyz';
const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/${contactId}/notes`,
  {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      body: 'Cliente entrou em contato solicitando demonstração do produto.'
    })
  }
);
const data = await response.json();
```

```python
import requests

contact_id = 'abc123xyz'
url = f'https://services.leadconnectorhq.com/contacts/{contact_id}/notes'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'body': 'Cliente entrou em contato solicitando demonstração do produto.'
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (201 Created)

```json
{
  "note": {
    "id": "note_abc123",
    "body": "Cliente entrou em contato solicitando demonstração do produto.",
    "dateAdded": "2026-02-09T15:00:00Z"
  }
}
```

---

## Tarefas de Contato

### Listar Tarefas

**Endpoint:** `GET /contacts/{contactId}/tasks`

```bash
curl -X GET 'https://services.leadconnectorhq.com/contacts/abc123xyz/tasks' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Criar Tarefa

**Endpoint:** `POST /contacts/{contactId}/tasks`

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `title` | `string` | Sim | Título da tarefa |
| `body` | `string` | Não | Descrição |
| `dueDate` | `string` | Não | Data de vencimento (ISO 8601) |
| `completed` | `boolean` | Não | Se a tarefa está concluída |
| `assignedTo` | `string` | Não | ID do usuário responsável |

```bash
curl -X POST 'https://services.leadconnectorhq.com/contacts/abc123xyz/tasks' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "title": "Ligar para cliente",
    "body": "Confirmar interesse na proposta enviada",
    "dueDate": "2026-02-15T10:00:00Z"
  }'
```

```javascript
const contactId = 'abc123xyz';
const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/${contactId}/tasks`,
  {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      title: 'Ligar para cliente',
      body: 'Confirmar interesse na proposta enviada',
      dueDate: '2026-02-15T10:00:00Z'
    })
  }
);
const data = await response.json();
```

```python
import requests

contact_id = 'abc123xyz'
url = f'https://services.leadconnectorhq.com/contacts/{contact_id}/tasks'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'title': 'Ligar para cliente',
    'body': 'Confirmar interesse na proposta enviada',
    'dueDate': '2026-02-15T10:00:00Z'
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

---

## Campos Personalizados

Para utilizar campos personalizados na criação e atualização de contatos, primeiro obtenha a lista de campos configurados na sua subconta.

**Endpoint:** `GET /locations/{locationId}/customFields`

```bash
curl -X GET 'https://services.leadconnectorhq.com/locations/SEU_LOCATION_ID/customFields' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Resposta

```json
{
  "customFields": [
    {
      "id": "campo_cpf_id",
      "name": "CPF",
      "fieldKey": "contact.cpf",
      "dataType": "TEXT"
    },
    {
      "id": "campo_plano_id",
      "name": "Plano",
      "fieldKey": "contact.plano",
      "dataType": "SINGLE_OPTIONS",
      "options": ["Básico", "Pro", "Enterprise"]
    }
  ]
}
```

Use o `id` retornado no array `customFields` ao criar ou atualizar contatos:

```json
{
  "customFields": [
    { "id": "campo_cpf_id", "value": "123.456.789-00" },
    { "id": "campo_plano_id", "value": "Pro" }
  ]
}
```

---

## Casos de uso comuns

- **Buscar antes de criar:** Veja o guia [Buscar contato antes de criar](../04-guias/buscar-contato.md)
- **Sincronizar CRM:** Veja o guia [Sincronizar CRM externo](../04-guias/sincronizar-crm.md)
- **Paginação:** Veja [Paginação](../05-avancado/paginacao.md)
- **Onboarding automatizado:** Veja [Onboarding de lead](../04-guias/onboarding-lead.md)
