---
título: Empresas
última_atualização: 2026-02-09
---

# Empresas

A API de Empresas permite gerenciar as empresas (businesses) associadas à sua subconta Marketek. Empresas representam organizações ou negócios que podem ser vinculados a contatos, permitindo uma visão completa do relacionamento B2B.

## Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/businesses/` | Listar empresas |
| `GET` | `/businesses/{businessId}` | Buscar empresa por ID |
| `POST` | `/businesses/` | Criar empresa |
| `PUT` | `/businesses/{businessId}` | Atualizar empresa |
| `DELETE` | `/businesses/{businessId}` | Deletar empresa |

---

## Listar Empresas

**Endpoint:** `GET /businesses/`

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/businesses/?locationId=SEU_LOCATION_ID' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/businesses/?${params}`,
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

url = 'https://services.leadconnectorhq.com/businesses/'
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
  "businesses": [
    {
      "id": "biz_abc123",
      "locationId": "SEU_LOCATION_ID",
      "name": "Acme Tecnologia Ltda",
      "phone": "+551133334444",
      "email": "contato@acmetec.com.br",
      "website": "https://acmetec.com.br",
      "address": "Av. Paulista, 1000",
      "city": "São Paulo",
      "state": "SP",
      "postalCode": "01310-100",
      "description": "Empresa de soluções em tecnologia",
      "createdAt": "2026-01-15T10:30:00Z",
      "updatedAt": "2026-02-01T08:00:00Z"
    },
    {
      "id": "biz_def456",
      "locationId": "SEU_LOCATION_ID",
      "name": "Distribuidora Nacional S.A.",
      "phone": "+552122225555",
      "email": "vendas@distnacional.com.br",
      "website": "https://distnacional.com.br",
      "address": "Rua do Comércio, 500",
      "city": "Rio de Janeiro",
      "state": "RJ",
      "postalCode": "20040-020",
      "description": "Distribuidora de produtos diversos",
      "createdAt": "2026-01-20T14:00:00Z",
      "updatedAt": "2026-01-28T16:45:00Z"
    }
  ]
}
```

---

## Buscar Empresa por ID

**Endpoint:** `GET /businesses/{businessId}`

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/businesses/biz_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const businessId = 'biz_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/businesses/${businessId}`,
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

business_id = 'biz_abc123'
url = f'https://services.leadconnectorhq.com/businesses/{business_id}'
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
  "business": {
    "id": "biz_abc123",
    "locationId": "SEU_LOCATION_ID",
    "name": "Acme Tecnologia Ltda",
    "phone": "+551133334444",
    "email": "contato@acmetec.com.br",
    "website": "https://acmetec.com.br",
    "address": "Av. Paulista, 1000",
    "city": "São Paulo",
    "state": "SP",
    "postalCode": "01310-100",
    "country": "BR",
    "description": "Empresa de soluções em tecnologia",
    "createdAt": "2026-01-15T10:30:00Z",
    "updatedAt": "2026-02-01T08:00:00Z"
  }
}
```

---

## Criar Empresa

**Endpoint:** `POST /businesses/`

**Parâmetros obrigatórios:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `name` | `string` | Nome da empresa |
| `locationId` | `string` | ID da sua subconta |

**Parâmetros opcionais:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `phone` | `string` | Telefone com código do país (ex: `+551133334444`) |
| `email` | `string` | Email da empresa |
| `website` | `string` | URL do site da empresa |
| `address` | `string` | Endereço |
| `city` | `string` | Cidade |
| `state` | `string` | Estado |
| `postalCode` | `string` | CEP |
| `country` | `string` | País (ex: `"BR"`) |
| `description` | `string` | Descrição da empresa |

### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/businesses/' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Acme Tecnologia Ltda",
    "locationId": "SEU_LOCATION_ID",
    "phone": "+551133334444",
    "email": "contato@acmetec.com.br",
    "website": "https://acmetec.com.br",
    "address": "Av. Paulista, 1000",
    "city": "São Paulo",
    "state": "SP",
    "postalCode": "01310-100",
    "country": "BR",
    "description": "Empresa de soluções em tecnologia"
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const response = await fetch('https://services.leadconnectorhq.com/businesses/', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    name: 'Acme Tecnologia Ltda',
    locationId: 'SEU_LOCATION_ID',
    phone: '+551133334444',
    email: 'contato@acmetec.com.br',
    website: 'https://acmetec.com.br',
    address: 'Av. Paulista, 1000',
    city: 'São Paulo',
    state: 'SP',
    postalCode: '01310-100',
    country: 'BR',
    description: 'Empresa de soluções em tecnologia'
  })
});

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/businesses/'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'name': 'Acme Tecnologia Ltda',
    'locationId': 'SEU_LOCATION_ID',
    'phone': '+551133334444',
    'email': 'contato@acmetec.com.br',
    'website': 'https://acmetec.com.br',
    'address': 'Av. Paulista, 1000',
    'city': 'São Paulo',
    'state': 'SP',
    'postalCode': '01310-100',
    'country': 'BR',
    'description': 'Empresa de soluções em tecnologia'
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (201 Created)

```json
{
  "business": {
    "id": "biz_abc123",
    "locationId": "SEU_LOCATION_ID",
    "name": "Acme Tecnologia Ltda",
    "phone": "+551133334444",
    "email": "contato@acmetec.com.br",
    "website": "https://acmetec.com.br",
    "address": "Av. Paulista, 1000",
    "city": "São Paulo",
    "state": "SP",
    "postalCode": "01310-100",
    "country": "BR",
    "description": "Empresa de soluções em tecnologia",
    "createdAt": "2026-02-09T14:30:00Z",
    "updatedAt": "2026-02-09T14:30:00Z"
  }
}
```

---

## Atualizar Empresa

**Endpoint:** `PUT /businesses/{businessId}`

Envie apenas os campos que deseja atualizar. Campos não enviados permanecem inalterados.

### Exemplo: cURL

```bash
curl -X PUT 'https://services.leadconnectorhq.com/businesses/biz_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "phone": "+551144445555",
    "description": "Empresa líder em soluções de tecnologia e inovação"
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const businessId = 'biz_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/businesses/${businessId}`,
  {
    method: 'PUT',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      phone: '+551144445555',
      description: 'Empresa líder em soluções de tecnologia e inovação'
    })
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

business_id = 'biz_abc123'
url = f'https://services.leadconnectorhq.com/businesses/{business_id}'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'phone': '+551144445555',
    'description': 'Empresa líder em soluções de tecnologia e inovação'
}

response = requests.put(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "business": {
    "id": "biz_abc123",
    "locationId": "SEU_LOCATION_ID",
    "name": "Acme Tecnologia Ltda",
    "phone": "+551144445555",
    "email": "contato@acmetec.com.br",
    "description": "Empresa líder em soluções de tecnologia e inovação",
    "updatedAt": "2026-02-09T16:00:00Z"
  },
  "succeeded": true
}
```

---

## Deletar Empresa

**Endpoint:** `DELETE /businesses/{businessId}`

> **Atenção:** Esta ação é irreversível. A empresa e todas as associações com contatos serão removidas permanentemente.

### Exemplo: cURL

```bash
curl -X DELETE 'https://services.leadconnectorhq.com/businesses/biz_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const businessId = 'biz_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/businesses/${businessId}`,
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

business_id = 'biz_abc123'
url = f'https://services.leadconnectorhq.com/businesses/{business_id}'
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
  "message": "Business deleted successfully"
}
```

---

## Associando Contatos a Empresas

> **Nota:** Para vincular um contato a uma empresa, utilize o campo `companyName` ao criar ou atualizar um contato via a [API de Contatos](./contatos.md). Alternativamente, você pode usar o campo `companyId` (quando disponível) para associar diretamente pelo ID da empresa.

### Exemplo: Vincular contato a uma empresa

```bash
curl -X PUT 'https://services.leadconnectorhq.com/contacts/abc123xyz' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "companyName": "Acme Tecnologia Ltda"
  }'
```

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
      companyName: 'Acme Tecnologia Ltda'
    })
  }
);
const data = await response.json();
```

```python
import requests

contact_id = 'abc123xyz'
url = f'https://services.leadconnectorhq.com/contacts/{contact_id}'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}

response = requests.put(url, json={'companyName': 'Acme Tecnologia Ltda'}, headers=headers)
print(response.json())
```

---

## Casos de uso comuns

- **Gerenciar contas B2B:** Crie empresas para representar seus clientes corporativos e vincule os contatos de cada organização.
- **Relatórios por empresa:** Use a listagem de empresas para gerar relatórios segmentados por organização.
- **Sincronizar ERP:** Mantenha as informações de empresas sincronizadas entre seu ERP e a plataforma Marketek.
- **Contatos e Empresas:** Veja a [API de Contatos](./contatos.md) para gerenciar os contatos vinculados a cada empresa.
