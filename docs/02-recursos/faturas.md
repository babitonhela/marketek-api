---
título: Faturas
última_atualização: 2026-02-09
---

# Faturas

A API de Faturas permite listar, criar, enviar e acompanhar faturas da sua subconta Marketek. Com ela, você pode automatizar todo o fluxo de faturamento: desde a criação da fatura, passando pelo envio por email ao cliente, até o registro de pagamentos recebidos.

## Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/invoices/` | Listar faturas |
| `GET` | `/invoices/{invoiceId}` | Buscar fatura por ID |
| `POST` | `/invoices/` | Criar fatura |
| `PUT` | `/invoices/{invoiceId}` | Atualizar fatura |
| `DELETE` | `/invoices/{invoiceId}` | Deletar fatura |
| `POST` | `/invoices/{invoiceId}/send` | Enviar fatura por email |
| `POST` | `/invoices/{invoiceId}/void` | Cancelar fatura |
| `POST` | `/invoices/{invoiceId}/record-payment` | Registrar pagamento |

## Status de Faturas

Uma fatura pode ter os seguintes status durante seu ciclo de vida:

| Status | Descrição |
|--------|-----------|
| `draft` | Rascunho — fatura criada mas ainda não enviada |
| `sent` | Enviada — fatura enviada ao cliente por email |
| `paid` | Paga — pagamento total registrado |
| `partially_paid` | Parcialmente paga — pagamento parcial registrado |
| `void` | Cancelada — fatura anulada e sem validade |

---

## Listar Faturas

**Endpoint:** `GET /invoices/`

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |
| `contactId` | `string` | Não | Filtrar por ID do contato |
| `status` | `string` | Não | Filtrar por status (`draft`, `sent`, `paid`, `void`, `partially_paid`) |
| `limit` | `integer` | Não | Resultados por página (padrão: 20, máx: 100) |
| `offset` | `integer` | Não | Deslocamento para paginação |

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/invoices/?locationId=SEU_LOCATION_ID&status=sent&limit=20&offset=0' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID',
  status: 'sent',
  limit: '20',
  offset: '0'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/invoices/?${params}`,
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

url = 'https://services.leadconnectorhq.com/invoices/'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}
params = {
    'locationId': 'SEU_LOCATION_ID',
    'status': 'sent',
    'limit': 20,
    'offset': 0
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "invoices": [
    {
      "id": "inv_abc123",
      "locationId": "SEU_LOCATION_ID",
      "contactId": "contato_xyz789",
      "name": "Fatura #001 - Consultoria",
      "status": "sent",
      "currency": "BRL",
      "total": 2500.00,
      "amountDue": 2500.00,
      "dueDate": "2026-03-01T00:00:00Z",
      "createdAt": "2026-02-09T10:00:00Z",
      "items": [
        {
          "name": "Consultoria de Marketing",
          "price": 2500.00,
          "qty": 1
        }
      ]
    },
    {
      "id": "inv_def456",
      "locationId": "SEU_LOCATION_ID",
      "contactId": "contato_abc123",
      "name": "Fatura #002 - Pacote Mensal",
      "status": "sent",
      "currency": "BRL",
      "total": 4800.00,
      "amountDue": 4800.00,
      "dueDate": "2026-03-15T00:00:00Z",
      "createdAt": "2026-02-09T11:30:00Z",
      "items": [
        {
          "name": "Gestão de Redes Sociais",
          "price": 3000.00,
          "qty": 1
        },
        {
          "name": "Criação de Conteúdo",
          "price": 900.00,
          "qty": 2
        }
      ]
    }
  ],
  "total": 2
}
```

---

## Buscar Fatura por ID

**Endpoint:** `GET /invoices/{invoiceId}`

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/invoices/inv_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const invoiceId = 'inv_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/invoices/${invoiceId}`,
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

invoice_id = 'inv_abc123'
url = f'https://services.leadconnectorhq.com/invoices/{invoice_id}'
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
  "invoice": {
    "id": "inv_abc123",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_xyz789",
    "name": "Fatura #001 - Consultoria",
    "status": "sent",
    "currency": "BRL",
    "total": 2500.00,
    "amountDue": 2500.00,
    "dueDate": "2026-03-01T00:00:00Z",
    "createdAt": "2026-02-09T10:00:00Z",
    "updatedAt": "2026-02-09T10:05:00Z",
    "sentAt": "2026-02-09T10:05:00Z",
    "items": [
      {
        "name": "Consultoria de Marketing",
        "description": "Sessão de consultoria estratégica - 2 horas",
        "price": 2500.00,
        "qty": 1,
        "amount": 2500.00
      }
    ],
    "contact": {
      "id": "contato_xyz789",
      "name": "Maria Silva",
      "email": "maria@exemplo.com"
    }
  }
}
```

---

## Criar Fatura

**Endpoint:** `POST /invoices/`

**Parâmetros do corpo (body):**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |
| `contactId` | `string` | Sim | ID do contato associado à fatura |
| `name` | `string` | Sim | Nome ou título da fatura |
| `items` | `array` | Sim | Lista de itens da fatura (veja estrutura abaixo) |
| `dueDate` | `string` | Não | Data de vencimento (ISO 8601) |
| `currency` | `string` | Não | Moeda (padrão: `"USD"`, use `"BRL"` para reais) |

**Estrutura do array `items`:**

Cada item no array deve conter:

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `name` | `string` | Sim | Nome do produto ou serviço |
| `price` | `number` | Sim | Preço unitário |
| `qty` | `integer` | Sim | Quantidade |
| `description` | `string` | Não | Descrição detalhada do item |

> **Nota:** O valor total da fatura é calculado automaticamente com base nos itens (`price * qty` para cada item).

### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/invoices/' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_xyz789",
    "name": "Fatura #003 - Serviços de Marketing",
    "currency": "BRL",
    "dueDate": "2026-03-01T00:00:00Z",
    "items": [
      {
        "name": "Gestão de Redes Sociais",
        "description": "Gerenciamento mensal de Instagram e Facebook",
        "price": 3000.00,
        "qty": 1
      },
      {
        "name": "Criação de Conteúdo",
        "description": "Pack de 10 posts com design",
        "price": 900.00,
        "qty": 2
      }
    ]
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const response = await fetch('https://services.leadconnectorhq.com/invoices/', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    locationId: 'SEU_LOCATION_ID',
    contactId: 'contato_xyz789',
    name: 'Fatura #003 - Serviços de Marketing',
    currency: 'BRL',
    dueDate: '2026-03-01T00:00:00Z',
    items: [
      {
        name: 'Gestão de Redes Sociais',
        description: 'Gerenciamento mensal de Instagram e Facebook',
        price: 3000.00,
        qty: 1
      },
      {
        name: 'Criação de Conteúdo',
        description: 'Pack de 10 posts com design',
        price: 900.00,
        qty: 2
      }
    ]
  })
});

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/invoices/'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'locationId': 'SEU_LOCATION_ID',
    'contactId': 'contato_xyz789',
    'name': 'Fatura #003 - Serviços de Marketing',
    'currency': 'BRL',
    'dueDate': '2026-03-01T00:00:00Z',
    'items': [
        {
            'name': 'Gestão de Redes Sociais',
            'description': 'Gerenciamento mensal de Instagram e Facebook',
            'price': 3000.00,
            'qty': 1
        },
        {
            'name': 'Criação de Conteúdo',
            'description': 'Pack de 10 posts com design',
            'price': 900.00,
            'qty': 2
        }
    ]
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (201 Created)

```json
{
  "invoice": {
    "id": "inv_ghi789",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_xyz789",
    "name": "Fatura #003 - Serviços de Marketing",
    "status": "draft",
    "currency": "BRL",
    "total": 4800.00,
    "amountDue": 4800.00,
    "dueDate": "2026-03-01T00:00:00Z",
    "createdAt": "2026-02-09T14:00:00Z",
    "items": [
      {
        "name": "Gestão de Redes Sociais",
        "description": "Gerenciamento mensal de Instagram e Facebook",
        "price": 3000.00,
        "qty": 1,
        "amount": 3000.00
      },
      {
        "name": "Criação de Conteúdo",
        "description": "Pack de 10 posts com design",
        "price": 900.00,
        "qty": 2,
        "amount": 1800.00
      }
    ]
  }
}
```

> **Nota:** A fatura é criada com status `draft`. Para enviá-la ao cliente, use o endpoint [Enviar Fatura](#enviar-fatura-por-email).

---

## Atualizar Fatura

**Endpoint:** `PUT /invoices/{invoiceId}`

Envie apenas os campos que deseja atualizar. Campos não enviados permanecem inalterados.

> **Atenção:** Somente faturas com status `draft` podem ser atualizadas. Faturas já enviadas ou pagas não podem ser modificadas.

### Exemplo: cURL

```bash
curl -X PUT 'https://services.leadconnectorhq.com/invoices/inv_ghi789' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Fatura #003 - Serviços de Marketing (Revisada)",
    "dueDate": "2026-03-15T00:00:00Z",
    "items": [
      {
        "name": "Gestão de Redes Sociais",
        "description": "Gerenciamento mensal de Instagram e Facebook",
        "price": 3500.00,
        "qty": 1
      },
      {
        "name": "Criação de Conteúdo",
        "description": "Pack de 10 posts com design",
        "price": 900.00,
        "qty": 2
      }
    ]
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const invoiceId = 'inv_ghi789';
const response = await fetch(
  `https://services.leadconnectorhq.com/invoices/${invoiceId}`,
  {
    method: 'PUT',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      name: 'Fatura #003 - Serviços de Marketing (Revisada)',
      dueDate: '2026-03-15T00:00:00Z',
      items: [
        {
          name: 'Gestão de Redes Sociais',
          description: 'Gerenciamento mensal de Instagram e Facebook',
          price: 3500.00,
          qty: 1
        },
        {
          name: 'Criação de Conteúdo',
          description: 'Pack de 10 posts com design',
          price: 900.00,
          qty: 2
        }
      ]
    })
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

invoice_id = 'inv_ghi789'
url = f'https://services.leadconnectorhq.com/invoices/{invoice_id}'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'name': 'Fatura #003 - Serviços de Marketing (Revisada)',
    'dueDate': '2026-03-15T00:00:00Z',
    'items': [
        {
            'name': 'Gestão de Redes Sociais',
            'description': 'Gerenciamento mensal de Instagram e Facebook',
            'price': 3500.00,
            'qty': 1
        },
        {
            'name': 'Criação de Conteúdo',
            'description': 'Pack de 10 posts com design',
            'price': 900.00,
            'qty': 2
        }
    ]
}

response = requests.put(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "invoice": {
    "id": "inv_ghi789",
    "name": "Fatura #003 - Serviços de Marketing (Revisada)",
    "status": "draft",
    "currency": "BRL",
    "total": 5300.00,
    "amountDue": 5300.00,
    "dueDate": "2026-03-15T00:00:00Z",
    "updatedAt": "2026-02-09T14:30:00Z",
    "items": [
      {
        "name": "Gestão de Redes Sociais",
        "description": "Gerenciamento mensal de Instagram e Facebook",
        "price": 3500.00,
        "qty": 1,
        "amount": 3500.00
      },
      {
        "name": "Criação de Conteúdo",
        "description": "Pack de 10 posts com design",
        "price": 900.00,
        "qty": 2,
        "amount": 1800.00
      }
    ]
  }
}
```

---

## Deletar Fatura

**Endpoint:** `DELETE /invoices/{invoiceId}`

> **Atenção:** Esta ação é irreversível. Somente faturas com status `draft` podem ser deletadas. Para faturas já enviadas, use o endpoint [Cancelar Fatura](#cancelar-fatura) em vez de deletar.

### Exemplo: cURL

```bash
curl -X DELETE 'https://services.leadconnectorhq.com/invoices/inv_ghi789' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const invoiceId = 'inv_ghi789';
const response = await fetch(
  `https://services.leadconnectorhq.com/invoices/${invoiceId}`,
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

invoice_id = 'inv_ghi789'
url = f'https://services.leadconnectorhq.com/invoices/{invoice_id}'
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
  "message": "Invoice deleted successfully"
}
```

---

## Enviar Fatura por Email

**Endpoint:** `POST /invoices/{invoiceId}/send`

Envia a fatura ao email do contato associado. O status da fatura muda automaticamente de `draft` para `sent`.

### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/invoices/inv_abc123/send' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json'
```

### Exemplo: JavaScript (fetch)

```javascript
const invoiceId = 'inv_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/invoices/${invoiceId}/send`,
  {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    }
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

invoice_id = 'inv_abc123'
url = f'https://services.leadconnectorhq.com/invoices/{invoice_id}/send'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}

response = requests.post(url, headers=headers)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "invoice": {
    "id": "inv_abc123",
    "status": "sent",
    "sentAt": "2026-02-09T15:00:00Z"
  },
  "succeeded": true
}
```

---

## Cancelar Fatura

**Endpoint:** `POST /invoices/{invoiceId}/void`

Cancela (anula) uma fatura. O status muda para `void`. Use este endpoint para faturas enviadas que precisam ser invalidadas.

> **Atenção:** Uma fatura cancelada não pode ser reativada. Se necessário, crie uma nova fatura.

### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/invoices/inv_abc123/void' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json'
```

### Exemplo: JavaScript (fetch)

```javascript
const invoiceId = 'inv_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/invoices/${invoiceId}/void`,
  {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    }
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

invoice_id = 'inv_abc123'
url = f'https://services.leadconnectorhq.com/invoices/{invoice_id}/void'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}

response = requests.post(url, headers=headers)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "invoice": {
    "id": "inv_abc123",
    "status": "void",
    "voidedAt": "2026-02-09T16:00:00Z"
  },
  "succeeded": true
}
```

---

## Registrar Pagamento

**Endpoint:** `POST /invoices/{invoiceId}/record-payment`

Registra manualmente um pagamento recebido para a fatura. Útil para pagamentos via transferência bancária, PIX, boleto ou outros métodos fora da plataforma.

**Parâmetros do corpo (body):**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `amount` | `number` | Sim | Valor do pagamento recebido |
| `mode` | `string` | Não | Método de pagamento (ex: `"cash"`, `"bank_transfer"`, `"other"`) |
| `notes` | `string` | Não | Observações sobre o pagamento |

> **Nota:** Se o valor registrado for menor que o total da fatura, o status muda para `partially_paid`. Se o valor cobrir o total pendente, o status muda para `paid`.

### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/invoices/inv_def456/record-payment' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "amount": 2400.00,
    "mode": "bank_transfer",
    "notes": "Pagamento parcial via PIX - comprovante #12345"
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const invoiceId = 'inv_def456';
const response = await fetch(
  `https://services.leadconnectorhq.com/invoices/${invoiceId}/record-payment`,
  {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      amount: 2400.00,
      mode: 'bank_transfer',
      notes: 'Pagamento parcial via PIX - comprovante #12345'
    })
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

invoice_id = 'inv_def456'
url = f'https://services.leadconnectorhq.com/invoices/{invoice_id}/record-payment'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'amount': 2400.00,
    'mode': 'bank_transfer',
    'notes': 'Pagamento parcial via PIX - comprovante #12345'
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso — Pagamento parcial (200 OK)

```json
{
  "invoice": {
    "id": "inv_def456",
    "status": "partially_paid",
    "total": 4800.00,
    "amountDue": 2400.00,
    "amountPaid": 2400.00,
    "payments": [
      {
        "amount": 2400.00,
        "mode": "bank_transfer",
        "notes": "Pagamento parcial via PIX - comprovante #12345",
        "recordedAt": "2026-02-09T17:00:00Z"
      }
    ]
  },
  "succeeded": true
}
```

### Resposta de Sucesso — Pagamento total (200 OK)

```json
{
  "invoice": {
    "id": "inv_def456",
    "status": "paid",
    "total": 4800.00,
    "amountDue": 0,
    "amountPaid": 4800.00,
    "paidAt": "2026-02-09T18:00:00Z",
    "payments": [
      {
        "amount": 2400.00,
        "mode": "bank_transfer",
        "notes": "Pagamento parcial via PIX - comprovante #12345",
        "recordedAt": "2026-02-09T17:00:00Z"
      },
      {
        "amount": 2400.00,
        "mode": "bank_transfer",
        "notes": "Pagamento final via PIX - comprovante #12346",
        "recordedAt": "2026-02-09T18:00:00Z"
      }
    ]
  },
  "succeeded": true
}
```

---

## Fluxo Típico de Faturamento

Um fluxo comum de uso da API de Faturas segue estas etapas:

1. **Criar fatura** (`POST /invoices/`) -- status: `draft`
2. **Revisar e ajustar** (`PUT /invoices/{invoiceId}`) -- se necessário
3. **Enviar ao cliente** (`POST /invoices/{invoiceId}/send`) -- status: `sent`
4. **Registrar pagamento** (`POST /invoices/{invoiceId}/record-payment`) -- status: `partially_paid` ou `paid`

Se a fatura precisa ser cancelada a qualquer momento após o envio, use o endpoint de cancelamento (`POST /invoices/{invoiceId}/void`).

---

## Casos de uso comuns

- **Faturamento automatizado:** Crie faturas automaticamente quando um contato fecha um negócio no pipeline
- **Cobrança recorrente:** Combine com webhooks para gerar faturas mensais
- **Conciliação de pagamentos:** Use o endpoint de registrar pagamento para manter as faturas atualizadas com pagamentos recebidos via PIX ou transferência
- **Relatórios financeiros:** Liste faturas filtradas por status para gerar relatórios de contas a receber
