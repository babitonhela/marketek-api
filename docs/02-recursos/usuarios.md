---
título: Usuários
última_atualização: 2026-02-09
---

# Usuários

A API de Usuários permite gerenciar os membros da equipe da sua subconta Marketek. Você pode listar, criar, atualizar e remover usuários, além de definir permissões e papéis de acesso.

## Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/users/search` | Listar usuários |
| `GET` | `/users/{userId}` | Buscar usuário por ID |
| `POST` | `/users/` | Criar usuário |
| `PUT` | `/users/{userId}` | Atualizar usuário |
| `DELETE` | `/users/{userId}` | Remover usuário |

---

## Papéis de Usuário

Ao criar ou atualizar um usuário, você deve definir o papel (`role`) dele na subconta. Os papéis disponíveis são:

| Papel | Descrição |
|-------|-----------|
| `admin` | Acesso total à subconta. Pode gerenciar configurações, usuários e todos os recursos. |
| `user` | Acesso limitado. As permissões específicas são controladas pelo objeto `permissions`. |

> **Dica:** Utilize o papel `user` com permissões granulares para seguir o princípio do menor privilégio.

---

## Listar Usuários

**Endpoint:** `GET /users/search`

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/users/search?locationId=SEU_LOCATION_ID' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/users/search?${params}`,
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

url = 'https://services.leadconnectorhq.com/users/search'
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
  "users": [
    {
      "id": "usr_abc123",
      "firstName": "Carlos",
      "lastName": "Oliveira",
      "email": "carlos@empresa.com",
      "role": "admin",
      "permissions": {}
    },
    {
      "id": "usr_def456",
      "firstName": "Ana",
      "lastName": "Costa",
      "email": "ana@empresa.com",
      "role": "user",
      "permissions": {
        "contactsEnabled": true,
        "campaignsEnabled": false
      }
    }
  ],
  "count": 2
}
```

---

## Buscar Usuário por ID

**Endpoint:** `GET /users/{userId}`

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/users/usr_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const userId = 'usr_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/users/${userId}`,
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

user_id = 'usr_abc123'
url = f'https://services.leadconnectorhq.com/users/{user_id}'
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
  "user": {
    "id": "usr_abc123",
    "firstName": "Carlos",
    "lastName": "Oliveira",
    "email": "carlos@empresa.com",
    "phone": "+5511988887777",
    "role": "admin",
    "permissions": {},
    "dateAdded": "2026-01-15T10:00:00Z"
  }
}
```

---

## Criar Usuário

**Endpoint:** `POST /users/`

**Parâmetros obrigatórios:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `locationId` | `string` | ID da subconta |
| `firstName` | `string` | Primeiro nome |
| `lastName` | `string` | Sobrenome |
| `email` | `string` | Endereço de email (deve ser único) |
| `role` | `string` | Papel do usuário (`admin` ou `user`) |

**Parâmetros opcionais:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `phone` | `string` | Telefone com código do país (ex: `+5511999999999`) |
| `permissions` | `object` | Permissões específicas (aplicável quando `role` é `user`) |

**Estrutura de `permissions`:**

```json
{
  "contactsEnabled": true,
  "campaignsEnabled": true,
  "opportunitiesEnabled": true,
  "dashboardStatsEnabled": true,
  "appointmentsEnabled": true,
  "reviewsEnabled": true,
  "onlineListingsEnabled": true,
  "phoneCallEnabled": true,
  "conversationsEnabled": true,
  "assignedDataOnly": false,
  "adwordsReportingEnabled": false,
  "membershipEnabled": false,
  "facebookAdsReportingEnabled": false,
  "attributionsReportingEnabled": false
}
```

> **Nota:** Quando o `role` é `admin`, o objeto `permissions` é ignorado pois o administrador possui acesso total.

### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/users/' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "locationId": "SEU_LOCATION_ID",
    "firstName": "Fernanda",
    "lastName": "Lima",
    "email": "fernanda@empresa.com",
    "role": "user",
    "phone": "+5521977776666",
    "permissions": {
      "contactsEnabled": true,
      "campaignsEnabled": true,
      "opportunitiesEnabled": false,
      "conversationsEnabled": true,
      "assignedDataOnly": true
    }
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const response = await fetch('https://services.leadconnectorhq.com/users/', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    locationId: 'SEU_LOCATION_ID',
    firstName: 'Fernanda',
    lastName: 'Lima',
    email: 'fernanda@empresa.com',
    role: 'user',
    phone: '+5521977776666',
    permissions: {
      contactsEnabled: true,
      campaignsEnabled: true,
      opportunitiesEnabled: false,
      conversationsEnabled: true,
      assignedDataOnly: true
    }
  })
});

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/users/'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'locationId': 'SEU_LOCATION_ID',
    'firstName': 'Fernanda',
    'lastName': 'Lima',
    'email': 'fernanda@empresa.com',
    'role': 'user',
    'phone': '+5521977776666',
    'permissions': {
        'contactsEnabled': True,
        'campaignsEnabled': True,
        'opportunitiesEnabled': False,
        'conversationsEnabled': True,
        'assignedDataOnly': True
    }
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (201 Created)

```json
{
  "user": {
    "id": "usr_ghi789",
    "locationId": "SEU_LOCATION_ID",
    "firstName": "Fernanda",
    "lastName": "Lima",
    "email": "fernanda@empresa.com",
    "phone": "+5521977776666",
    "role": "user",
    "permissions": {
      "contactsEnabled": true,
      "campaignsEnabled": true,
      "opportunitiesEnabled": false,
      "conversationsEnabled": true,
      "assignedDataOnly": true
    },
    "dateAdded": "2026-02-09T14:00:00Z"
  }
}
```

---

## Atualizar Usuário

**Endpoint:** `PUT /users/{userId}`

Envie apenas os campos que deseja atualizar. Campos não enviados permanecem inalterados.

### Exemplo: cURL

```bash
curl -X PUT 'https://services.leadconnectorhq.com/users/usr_ghi789' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "firstName": "Fernanda Maria",
    "role": "admin"
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const userId = 'usr_ghi789';
const response = await fetch(
  `https://services.leadconnectorhq.com/users/${userId}`,
  {
    method: 'PUT',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      firstName: 'Fernanda Maria',
      role: 'admin'
    })
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

user_id = 'usr_ghi789'
url = f'https://services.leadconnectorhq.com/users/{user_id}'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'firstName': 'Fernanda Maria',
    'role': 'admin'
}

response = requests.put(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "user": {
    "id": "usr_ghi789",
    "firstName": "Fernanda Maria",
    "lastName": "Lima",
    "email": "fernanda@empresa.com",
    "role": "admin"
  },
  "succeeded": true
}
```

---

## Remover Usuário

**Endpoint:** `DELETE /users/{userId}`

> **Atenção:** Esta acao e irreversivel. O usuario sera removido permanentemente da subconta. Certifique-se de reatribuir contatos e tarefas antes de remover um membro da equipe.

### Exemplo: cURL

```bash
curl -X DELETE 'https://services.leadconnectorhq.com/users/usr_ghi789' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const userId = 'usr_ghi789';
const response = await fetch(
  `https://services.leadconnectorhq.com/users/${userId}`,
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

user_id = 'usr_ghi789'
url = f'https://services.leadconnectorhq.com/users/{user_id}'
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
  "message": "User deleted successfully"
}
```

---

## Casos de uso comuns

- **Gerenciar equipe via API:** Automatize a criacao de usuarios quando novos colaboradores ingressam na empresa.
- **Controle de permissoes:** Use o papel `user` com permissoes granulares para restringir o acesso a recursos sensiveis.
- **Auditoria de acesso:** Liste periodicamente os usuarios para verificar quem possui acesso a subconta.
- **Sincronizacao com RH:** Integre com seu sistema de RH para manter a equipe sincronizada automaticamente.
