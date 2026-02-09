---
título: Conversas
última_atualização: 2026-02-09
---

# Conversas

A API de Conversas permite enviar mensagens (SMS, email, WhatsApp) e gerenciar conversas com contatos na sua subconta Marketek. Use esses endpoints para automatizar comunicações, integrar canais de atendimento e construir fluxos de mensagens personalizados.

## Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `POST` | `/conversations/messages` | Enviar mensagem |
| `GET` | `/conversations/messages/{messageId}` | Buscar mensagem por ID |
| `GET` | `/conversations/search` | Listar conversas |
| `POST` | `/conversations/` | Criar conversa |
| `PUT` | `/conversations/{conversationId}` | Atualizar conversa |

---

## Enviar Mensagem

**Endpoint:** `POST /conversations/messages`

Envia uma mensagem para um contato por SMS, email ou WhatsApp. Os campos obrigatórios variam conforme o tipo de mensagem.

**Parâmetros do corpo (body):**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `type` | `string` | Sim | Tipo da mensagem: `SMS`, `Email`, `WhatsApp` |
| `contactId` | `string` | Sim | ID do contato destinatário |
| `message` | `string` | Condicional | Corpo da mensagem (obrigatório para SMS e WhatsApp) |
| `subject` | `string` | Condicional | Assunto do email (obrigatório para Email) |
| `html` | `string` | Condicional | Corpo do email em HTML (obrigatório para Email) |
| `conversationId` | `string` | Não | ID da conversa existente (se omitido, uma nova conversa será criada) |
| `conversationProviderId` | `string` | Não | ID do provedor de conversa |
| `attachments` | `array` | Não | Lista de URLs de anexos |

**Campos obrigatórios por tipo de mensagem:**

| Tipo | Campos obrigatórios |
|------|---------------------|
| `SMS` | `type`, `contactId`, `message` |
| `Email` | `type`, `contactId`, `subject`, `html` |
| `WhatsApp` | `type`, `contactId`, `message` |

> **Importante:** O contato deve possuir um número de telefone válido para mensagens SMS e WhatsApp, ou um endereço de email válido para mensagens do tipo Email. Certifique-se de que o canal correspondente esteja configurado na sua subconta.

---

### Enviar SMS

#### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/conversations/messages' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "type": "SMS",
    "contactId": "contact_xyz789",
    "message": "Olá Maria! Sua consulta está confirmada para amanhã às 10h. Responda SIM para confirmar ou NÃO para reagendar."
  }'
```

#### Exemplo: JavaScript (fetch)

```javascript
const response = await fetch(
  'https://services.leadconnectorhq.com/conversations/messages',
  {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      type: 'SMS',
      contactId: 'contact_xyz789',
      message: 'Olá Maria! Sua consulta está confirmada para amanhã às 10h. Responda SIM para confirmar ou NÃO para reagendar.'
    })
  }
);

const data = await response.json();
console.log(data);
```

#### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/conversations/messages'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'type': 'SMS',
    'contactId': 'contact_xyz789',
    'message': 'Olá Maria! Sua consulta está confirmada para amanhã às 10h. Responda SIM para confirmar ou NÃO para reagendar.'
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

#### Resposta de Sucesso (201 Created)

```json
{
  "message": {
    "id": "msg_sms_001",
    "type": "SMS",
    "contactId": "contact_xyz789",
    "locationId": "SEU_LOCATION_ID",
    "body": "Olá Maria! Sua consulta está confirmada para amanhã às 10h. Responda SIM para confirmar ou NÃO para reagendar.",
    "conversationId": "conv_abc123",
    "direction": "outbound",
    "status": "pending",
    "dateAdded": "2026-02-09T14:00:00Z"
  },
  "conversationId": "conv_abc123",
  "messageId": "msg_sms_001"
}
```

---

### Enviar Email

#### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/conversations/messages' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "type": "Email",
    "contactId": "contact_xyz789",
    "subject": "Confirmação de Agendamento - Marketek",
    "html": "<h2>Olá Maria!</h2><p>Sua consulta está confirmada para <strong>10/02/2026 às 10h</strong>.</p><p>Caso precise reagendar, entre em contato conosco.</p><p>Atenciosamente,<br>Equipe Marketek</p>"
  }'
```

#### Exemplo: JavaScript (fetch)

```javascript
const response = await fetch(
  'https://services.leadconnectorhq.com/conversations/messages',
  {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      type: 'Email',
      contactId: 'contact_xyz789',
      subject: 'Confirmação de Agendamento - Marketek',
      html: '<h2>Olá Maria!</h2><p>Sua consulta está confirmada para <strong>10/02/2026 às 10h</strong>.</p><p>Caso precise reagendar, entre em contato conosco.</p><p>Atenciosamente,<br>Equipe Marketek</p>'
    })
  }
);

const data = await response.json();
console.log(data);
```

#### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/conversations/messages'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'type': 'Email',
    'contactId': 'contact_xyz789',
    'subject': 'Confirmação de Agendamento - Marketek',
    'html': '<h2>Olá Maria!</h2><p>Sua consulta está confirmada para <strong>10/02/2026 às 10h</strong>.</p><p>Caso precise reagendar, entre em contato conosco.</p><p>Atenciosamente,<br>Equipe Marketek</p>'
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

#### Resposta de Sucesso (201 Created)

```json
{
  "message": {
    "id": "msg_email_001",
    "type": "Email",
    "contactId": "contact_xyz789",
    "locationId": "SEU_LOCATION_ID",
    "subject": "Confirmação de Agendamento - Marketek",
    "body": "<h2>Olá Maria!</h2><p>Sua consulta está confirmada para <strong>10/02/2026 às 10h</strong>.</p>",
    "conversationId": "conv_abc123",
    "direction": "outbound",
    "status": "pending",
    "dateAdded": "2026-02-09T14:05:00Z"
  },
  "conversationId": "conv_abc123",
  "messageId": "msg_email_001"
}
```

---

### Enviar WhatsApp

#### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/conversations/messages' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "type": "WhatsApp",
    "contactId": "contact_xyz789",
    "message": "Olá Maria! Tudo bem? Sua consulta está confirmada para amanhã às 10h. Qualquer dúvida, estamos à disposição!"
  }'
```

#### Exemplo: JavaScript (fetch)

```javascript
const response = await fetch(
  'https://services.leadconnectorhq.com/conversations/messages',
  {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      type: 'WhatsApp',
      contactId: 'contact_xyz789',
      message: 'Olá Maria! Tudo bem? Sua consulta está confirmada para amanhã às 10h. Qualquer dúvida, estamos à disposição!'
    })
  }
);

const data = await response.json();
console.log(data);
```

#### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/conversations/messages'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'type': 'WhatsApp',
    'contactId': 'contact_xyz789',
    'message': 'Olá Maria! Tudo bem? Sua consulta está confirmada para amanhã às 10h. Qualquer dúvida, estamos à disposição!'
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

#### Resposta de Sucesso (201 Created)

```json
{
  "message": {
    "id": "msg_wa_001",
    "type": "WhatsApp",
    "contactId": "contact_xyz789",
    "locationId": "SEU_LOCATION_ID",
    "body": "Olá Maria! Tudo bem? Sua consulta está confirmada para amanhã às 10h. Qualquer dúvida, estamos à disposição!",
    "conversationId": "conv_abc123",
    "direction": "outbound",
    "status": "pending",
    "dateAdded": "2026-02-09T14:10:00Z"
  },
  "conversationId": "conv_abc123",
  "messageId": "msg_wa_001"
}
```

> **Observação sobre WhatsApp:** Para enviar mensagens via WhatsApp, o canal WhatsApp deve estar configurado e conectado na sua subconta. Mensagens para contatos que não iniciaram uma conversa nos últimos 24 horas podem exigir o uso de templates aprovados, conforme as políticas do WhatsApp Business.

---

## Buscar Mensagem por ID

**Endpoint:** `GET /conversations/messages/{messageId}`

Retorna os detalhes completos de uma mensagem específica.

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/conversations/messages/msg_sms_001' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const messageId = 'msg_sms_001';
const response = await fetch(
  `https://services.leadconnectorhq.com/conversations/messages/${messageId}`,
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

message_id = 'msg_sms_001'
url = f'https://services.leadconnectorhq.com/conversations/messages/{message_id}'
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
  "message": {
    "id": "msg_sms_001",
    "type": "SMS",
    "contactId": "contact_xyz789",
    "locationId": "SEU_LOCATION_ID",
    "body": "Olá Maria! Sua consulta está confirmada para amanhã às 10h. Responda SIM para confirmar ou NÃO para reagendar.",
    "conversationId": "conv_abc123",
    "direction": "outbound",
    "status": "delivered",
    "dateAdded": "2026-02-09T14:00:00Z"
  }
}
```

**Valores possíveis para `status`:**

| Status | Descrição |
|--------|-----------|
| `pending` | Mensagem em fila para envio |
| `sent` | Mensagem enviada ao provedor |
| `delivered` | Mensagem entregue ao destinatário |
| `read` | Mensagem lida pelo destinatário (quando disponível) |
| `failed` | Falha no envio da mensagem |
| `undelivered` | Mensagem não pôde ser entregue |

---

## Listar Conversas

**Endpoint:** `GET /conversations/search`

Busca e lista as conversas da subconta, com suporte a filtros por contato.

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |
| `contactId` | `string` | Não | Filtrar conversas de um contato específico |
| `limit` | `integer` | Não | Resultados por página (padrão: 20, máx: 100) |
| `startAfterId` | `string` | Não | ID da última conversa da página anterior (paginação) |

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/conversations/search?locationId=SEU_LOCATION_ID&contactId=contact_xyz789' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID',
  contactId: 'contact_xyz789'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/conversations/search?${params}`,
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

url = 'https://services.leadconnectorhq.com/conversations/search'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}
params = {
    'locationId': 'SEU_LOCATION_ID',
    'contactId': 'contact_xyz789'
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "conversations": [
    {
      "id": "conv_abc123",
      "locationId": "SEU_LOCATION_ID",
      "contactId": "contact_xyz789",
      "type": "SMS",
      "lastMessageBody": "Olá Maria! Sua consulta está confirmada para amanhã às 10h.",
      "lastMessageDate": "2026-02-09T14:00:00Z",
      "lastMessageDirection": "outbound",
      "lastMessageType": "SMS",
      "unreadCount": 0,
      "dateAdded": "2026-02-08T10:00:00Z",
      "dateUpdated": "2026-02-09T14:00:00Z"
    },
    {
      "id": "conv_def456",
      "locationId": "SEU_LOCATION_ID",
      "contactId": "contact_xyz789",
      "type": "Email",
      "lastMessageBody": "Confirmação de Agendamento - Marketek",
      "lastMessageDate": "2026-02-09T14:05:00Z",
      "lastMessageDirection": "outbound",
      "lastMessageType": "Email",
      "unreadCount": 0,
      "dateAdded": "2026-02-09T14:05:00Z",
      "dateUpdated": "2026-02-09T14:05:00Z"
    }
  ],
  "total": 2
}
```

---

## Criar Conversa

**Endpoint:** `POST /conversations/`

Cria uma nova conversa associada a um contato. Útil para iniciar um thread de comunicação antes de enviar mensagens.

**Parâmetros do corpo (body):**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |
| `contactId` | `string` | Sim | ID do contato |

### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/conversations/' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contact_xyz789"
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const response = await fetch(
  'https://services.leadconnectorhq.com/conversations/',
  {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      locationId: 'SEU_LOCATION_ID',
      contactId: 'contact_xyz789'
    })
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/conversations/'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'locationId': 'SEU_LOCATION_ID',
    'contactId': 'contact_xyz789'
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (201 Created)

```json
{
  "conversation": {
    "id": "conv_new_789",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contact_xyz789",
    "unreadCount": 0,
    "dateAdded": "2026-02-09T15:00:00Z",
    "dateUpdated": "2026-02-09T15:00:00Z"
  },
  "success": true
}
```

---

## Atualizar Conversa

**Endpoint:** `PUT /conversations/{conversationId}`

Atualiza propriedades de uma conversa existente, como marcar como lida ou alterar o status.

**Parâmetros do corpo (body):**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `unreadCount` | `integer` | Não | Quantidade de mensagens não lidas (use `0` para marcar como lida) |
| `starred` | `boolean` | Não | Marcar/desmarcar conversa como favorita |
| `feedback` | `object` | Não | Feedback sobre a conversa |

### Exemplo: Marcar como lida (cURL)

```bash
curl -X PUT 'https://services.leadconnectorhq.com/conversations/conv_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "unreadCount": 0
  }'
```

### Exemplo: Marcar como lida (JavaScript)

```javascript
const conversationId = 'conv_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/conversations/${conversationId}`,
  {
    method: 'PUT',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      unreadCount: 0
    })
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Marcar como lida (Python)

```python
import requests

conversation_id = 'conv_abc123'
url = f'https://services.leadconnectorhq.com/conversations/{conversation_id}'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'unreadCount': 0
}

response = requests.put(url, json=payload, headers=headers)
print(response.json())
```

### Exemplo: Marcar como favorita (cURL)

```bash
curl -X PUT 'https://services.leadconnectorhq.com/conversations/conv_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "starred": true
  }'
```

### Resposta de Sucesso (200 OK)

```json
{
  "conversation": {
    "id": "conv_abc123",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contact_xyz789",
    "unreadCount": 0,
    "starred": true,
    "dateAdded": "2026-02-08T10:00:00Z",
    "dateUpdated": "2026-02-09T15:30:00Z"
  },
  "success": true
}
```

---

## Tipos de Mensagem e Requisitos

Cada tipo de mensagem possui requisitos específicos. Consulte a tabela abaixo antes de enviar:

### SMS

| Requisito | Detalhe |
|-----------|---------|
| Campo obrigatório | `message` (texto da mensagem) |
| Dado do contato | Telefone válido com código do país (ex: `+5511999999999`) |
| Limite de caracteres | 160 caracteres por segmento (mensagens maiores serão divididas) |
| Canal | SMS deve estar configurado na subconta |

### Email

| Requisito | Detalhe |
|-----------|---------|
| Campos obrigatórios | `subject` (assunto) e `html` (corpo em HTML) |
| Dado do contato | Endereço de email válido |
| Formato do corpo | HTML (tags como `<p>`, `<strong>`, `<a>` etc.) |
| Canal | Email deve estar configurado na subconta |

### WhatsApp

| Requisito | Detalhe |
|-----------|---------|
| Campo obrigatório | `message` (texto da mensagem) |
| Dado do contato | Telefone válido com código do país (ex: `+5511999999999`) |
| Janela de conversa | Mensagens livres permitidas dentro de 24h após a última mensagem do contato |
| Fora da janela | Requer uso de templates aprovados pelo WhatsApp Business |
| Canal | WhatsApp Business deve estar conectado na subconta |

---

## Casos de uso comuns

- **Confirmação de agendamento:** Envie SMS ou WhatsApp automaticamente após a criação de um agendamento via API de Calendários.
- **Nutrição de leads:** Envie sequências de emails personalizados para novos contatos.
- **Atendimento multicanal:** Liste conversas de um contato para visualizar todo o histórico de comunicação em diferentes canais.
- **Notificações automatizadas:** Integre com seu sistema para enviar alertas via WhatsApp quando um pedido for atualizado.
- **Marcar como lida:** Ao processar mensagens via integração, atualize a conversa para refletir que a mensagem foi tratada.
