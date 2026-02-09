---
título: Calendários
última_atualização: 2026-02-09
---

# Calendários

A API de Calendários permite listar calendários, eventos e criar agendamentos na sua subconta Marketek. Use esses endpoints para integrar sistemas de agendamento, sincronizar compromissos e automatizar a gestão de horários.

## Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/calendars/` | Listar calendários |
| `GET` | `/calendars/{calendarId}/events` | Listar eventos de um calendário |
| `GET` | `/calendars/events/appointments/{eventId}` | Buscar agendamento por ID |
| `POST` | `/calendars/events/appointments` | Criar agendamento |
| `PUT` | `/calendars/events/appointments/{eventId}` | Atualizar agendamento |
| `DELETE` | `/calendars/events/appointments/{eventId}` | Cancelar agendamento |

---

## Listar Calendários

**Endpoint:** `GET /calendars/`

Retorna todos os calendários configurados na subconta.

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da sua subconta |

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/calendars/?locationId=SEU_LOCATION_ID' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/calendars/?${params}`,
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

url = 'https://services.leadconnectorhq.com/calendars/'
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
  "calendars": [
    {
      "id": "cal_abc123",
      "locationId": "SEU_LOCATION_ID",
      "name": "Consulta Inicial",
      "description": "Calendário para agendamento de consultas iniciais",
      "slug": "consulta-inicial",
      "widgetType": "default",
      "calendarType": "round_robin",
      "teamMembers": [
        {
          "userId": "user_001",
          "priority": 1
        }
      ]
    },
    {
      "id": "cal_def456",
      "locationId": "SEU_LOCATION_ID",
      "name": "Demonstração do Produto",
      "description": "Agende uma demonstração com nosso time",
      "slug": "demo-produto",
      "widgetType": "default",
      "calendarType": "personal",
      "teamMembers": []
    }
  ]
}
```

---

## Listar Eventos de um Calendário

**Endpoint:** `GET /calendars/{calendarId}/events`

Retorna os eventos (agendamentos) dentro de um período específico.

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `startTime` | `string` | Sim | Data/hora de início do período (ISO 8601) |
| `endTime` | `string` | Sim | Data/hora de fim do período (ISO 8601) |

> **Fuso horário:** Sempre envie datas no formato ISO 8601 com indicação de fuso horário. Exemplo: `2026-02-09T08:00:00-03:00` para horário de Brasília, ou `2026-02-09T11:00:00Z` para UTC. Se nenhum fuso for informado, o sistema assumirá UTC.

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/calendars/cal_abc123/events?startTime=2026-02-09T00:00:00-03:00&endTime=2026-02-15T23:59:59-03:00' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const calendarId = 'cal_abc123';
const params = new URLSearchParams({
  startTime: '2026-02-09T00:00:00-03:00',
  endTime: '2026-02-15T23:59:59-03:00'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/calendars/${calendarId}/events?${params}`,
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

calendar_id = 'cal_abc123'
url = f'https://services.leadconnectorhq.com/calendars/{calendar_id}/events'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}
params = {
    'startTime': '2026-02-09T00:00:00-03:00',
    'endTime': '2026-02-15T23:59:59-03:00'
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "events": [
    {
      "id": "evt_111aaa",
      "calendarId": "cal_abc123",
      "locationId": "SEU_LOCATION_ID",
      "contactId": "contact_xyz789",
      "title": "Consulta Inicial - Maria Silva",
      "startTime": "2026-02-10T10:00:00-03:00",
      "endTime": "2026-02-10T10:30:00-03:00",
      "appointmentStatus": "confirmed",
      "assignedUserId": "user_001",
      "dateAdded": "2026-02-08T14:00:00Z"
    },
    {
      "id": "evt_222bbb",
      "calendarId": "cal_abc123",
      "locationId": "SEU_LOCATION_ID",
      "contactId": "contact_abc456",
      "title": "Consulta Inicial - João Santos",
      "startTime": "2026-02-11T14:00:00-03:00",
      "endTime": "2026-02-11T14:30:00-03:00",
      "appointmentStatus": "confirmed",
      "assignedUserId": "user_001",
      "dateAdded": "2026-02-09T09:00:00Z"
    }
  ]
}
```

---

## Buscar Agendamento por ID

**Endpoint:** `GET /calendars/events/appointments/{eventId}`

Retorna os detalhes completos de um agendamento específico.

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/calendars/events/appointments/evt_111aaa' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const eventId = 'evt_111aaa';
const response = await fetch(
  `https://services.leadconnectorhq.com/calendars/events/appointments/${eventId}`,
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

event_id = 'evt_111aaa'
url = f'https://services.leadconnectorhq.com/calendars/events/appointments/{event_id}'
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
  "event": {
    "id": "evt_111aaa",
    "calendarId": "cal_abc123",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contact_xyz789",
    "title": "Consulta Inicial - Maria Silva",
    "startTime": "2026-02-10T10:00:00-03:00",
    "endTime": "2026-02-10T10:30:00-03:00",
    "appointmentStatus": "confirmed",
    "assignedUserId": "user_001",
    "notes": "Primeira consulta da cliente",
    "dateAdded": "2026-02-08T14:00:00Z",
    "dateUpdated": "2026-02-08T14:00:00Z"
  }
}
```

---

## Criar Agendamento

**Endpoint:** `POST /calendars/events/appointments`

Cria um novo agendamento vinculado a um calendário e contato.

**Parâmetros do corpo (body):**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `calendarId` | `string` | Sim | ID do calendário |
| `locationId` | `string` | Sim | ID da subconta |
| `contactId` | `string` | Sim | ID do contato |
| `startTime` | `string` | Sim | Data/hora de início (ISO 8601) |
| `endTime` | `string` | Sim | Data/hora de fim (ISO 8601) |
| `title` | `string` | Não | Título do agendamento |
| `appointmentStatus` | `string` | Não | Status inicial (padrão: `confirmed`) |
| `assignedUserId` | `string` | Não | ID do usuário responsável |
| `notes` | `string` | Não | Observações sobre o agendamento |

**Valores possíveis para `appointmentStatus`:**

| Valor | Descrição |
|-------|-----------|
| `confirmed` | Agendamento confirmado (padrão) |
| `cancelled` | Agendamento cancelado |
| `showed` | Contato compareceu |
| `noshow` | Contato não compareceu |
| `invalid` | Agendamento inválido |

> **Importante sobre fusos horários:** Sempre envie `startTime` e `endTime` no formato ISO 8601 com a indicação de fuso horário. Para horário de Brasília, use o sufixo `-03:00`. Exemplo: `2026-02-10T14:00:00-03:00`. Se você enviar apenas `2026-02-10T14:00:00` sem indicação de fuso, o sistema interpretará como UTC.

### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/calendars/events/appointments' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "calendarId": "cal_abc123",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contact_xyz789",
    "startTime": "2026-02-12T09:00:00-03:00",
    "endTime": "2026-02-12T09:30:00-03:00",
    "title": "Consulta Inicial - Maria Silva",
    "appointmentStatus": "confirmed",
    "notes": "Cliente solicitou horário pela manhã"
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const response = await fetch(
  'https://services.leadconnectorhq.com/calendars/events/appointments',
  {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      calendarId: 'cal_abc123',
      locationId: 'SEU_LOCATION_ID',
      contactId: 'contact_xyz789',
      startTime: '2026-02-12T09:00:00-03:00',
      endTime: '2026-02-12T09:30:00-03:00',
      title: 'Consulta Inicial - Maria Silva',
      appointmentStatus: 'confirmed',
      notes: 'Cliente solicitou horário pela manhã'
    })
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/calendars/events/appointments'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'calendarId': 'cal_abc123',
    'locationId': 'SEU_LOCATION_ID',
    'contactId': 'contact_xyz789',
    'startTime': '2026-02-12T09:00:00-03:00',
    'endTime': '2026-02-12T09:30:00-03:00',
    'title': 'Consulta Inicial - Maria Silva',
    'appointmentStatus': 'confirmed',
    'notes': 'Cliente solicitou horário pela manhã'
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (201 Created)

```json
{
  "event": {
    "id": "evt_333ccc",
    "calendarId": "cal_abc123",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contact_xyz789",
    "title": "Consulta Inicial - Maria Silva",
    "startTime": "2026-02-12T09:00:00-03:00",
    "endTime": "2026-02-12T09:30:00-03:00",
    "appointmentStatus": "confirmed",
    "notes": "Cliente solicitou horário pela manhã",
    "dateAdded": "2026-02-09T16:00:00Z"
  }
}
```

---

## Atualizar Agendamento

**Endpoint:** `PUT /calendars/events/appointments/{eventId}`

Atualiza os dados de um agendamento existente. Envie apenas os campos que deseja alterar.

**Parâmetros do corpo (body):**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `startTime` | `string` | Não | Nova data/hora de início (ISO 8601) |
| `endTime` | `string` | Não | Nova data/hora de fim (ISO 8601) |
| `title` | `string` | Não | Novo título |
| `appointmentStatus` | `string` | Não | Novo status (`confirmed`, `cancelled`, `showed`, `noshow`, `invalid`) |
| `notes` | `string` | Não | Novas observações |
| `assignedUserId` | `string` | Não | Novo usuário responsável |

### Exemplo: cURL

```bash
curl -X PUT 'https://services.leadconnectorhq.com/calendars/events/appointments/evt_333ccc' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "startTime": "2026-02-12T10:00:00-03:00",
    "endTime": "2026-02-12T10:30:00-03:00",
    "appointmentStatus": "confirmed",
    "notes": "Horário alterado a pedido da cliente"
  }'
```

### Exemplo: JavaScript (fetch)

```javascript
const eventId = 'evt_333ccc';
const response = await fetch(
  `https://services.leadconnectorhq.com/calendars/events/appointments/${eventId}`,
  {
    method: 'PUT',
    headers: {
      'Authorization': 'Bearer SUA_CHAVE_API',
      'Version': '2021-07-28',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      startTime: '2026-02-12T10:00:00-03:00',
      endTime: '2026-02-12T10:30:00-03:00',
      appointmentStatus: 'confirmed',
      notes: 'Horário alterado a pedido da cliente'
    })
  }
);

const data = await response.json();
console.log(data);
```

### Exemplo: Python (requests)

```python
import requests

event_id = 'evt_333ccc'
url = f'https://services.leadconnectorhq.com/calendars/events/appointments/{event_id}'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'startTime': '2026-02-12T10:00:00-03:00',
    'endTime': '2026-02-12T10:30:00-03:00',
    'appointmentStatus': 'confirmed',
    'notes': 'Horário alterado a pedido da cliente'
}

response = requests.put(url, json=payload, headers=headers)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "event": {
    "id": "evt_333ccc",
    "calendarId": "cal_abc123",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contact_xyz789",
    "title": "Consulta Inicial - Maria Silva",
    "startTime": "2026-02-12T10:00:00-03:00",
    "endTime": "2026-02-12T10:30:00-03:00",
    "appointmentStatus": "confirmed",
    "notes": "Horário alterado a pedido da cliente",
    "dateAdded": "2026-02-09T16:00:00Z",
    "dateUpdated": "2026-02-09T17:30:00Z"
  },
  "succeeded": true
}
```

### Exemplo: Marcar como compareceu

```bash
curl -X PUT 'https://services.leadconnectorhq.com/calendars/events/appointments/evt_333ccc' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "appointmentStatus": "showed"
  }'
```

### Exemplo: Marcar como não compareceu

```bash
curl -X PUT 'https://services.leadconnectorhq.com/calendars/events/appointments/evt_333ccc' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "appointmentStatus": "noshow"
  }'
```

---

## Cancelar Agendamento

**Endpoint:** `DELETE /calendars/events/appointments/{eventId}`

Remove permanentemente um agendamento do calendário.

> **Atenção:** Esta ação é irreversível. Se deseja apenas marcar como cancelado sem remover, use o endpoint de atualização com `"appointmentStatus": "cancelled"`.

### Exemplo: cURL

```bash
curl -X DELETE 'https://services.leadconnectorhq.com/calendars/events/appointments/evt_333ccc' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const eventId = 'evt_333ccc';
const response = await fetch(
  `https://services.leadconnectorhq.com/calendars/events/appointments/${eventId}`,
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

event_id = 'evt_333ccc'
url = f'https://services.leadconnectorhq.com/calendars/events/appointments/{event_id}'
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
  "message": "Appointment deleted successfully"
}
```

---

## Referência de Status do Agendamento

| Status | Descrição | Quando usar |
|--------|-----------|-------------|
| `confirmed` | Confirmado | Agendamento criado e confirmado pelo contato ou equipe |
| `cancelled` | Cancelado | Contato ou equipe cancelou o agendamento |
| `showed` | Compareceu | Contato compareceu ao compromisso |
| `noshow` | Não compareceu | Contato não apareceu no horário agendado |
| `invalid` | Inválido | Agendamento com dados incorretos ou duplicado |

---

## Observações sobre Fuso Horário

A API utiliza o padrão **ISO 8601** para todas as datas e horários. Recomendamos sempre incluir a informação de fuso horário nas suas requisições para evitar inconsistências.

**Exemplos de formato:**

| Formato | Descrição |
|---------|-----------|
| `2026-02-10T14:00:00-03:00` | Horário de Brasília (BRT) |
| `2026-02-10T17:00:00Z` | UTC (equivalente ao exemplo acima) |
| `2026-02-10T14:00:00` | Sem fuso (será interpretado como UTC) |

> **Dica:** Se a sua subconta está configurada com o fuso `America/Sao_Paulo`, envie as datas com o sufixo `-03:00` para garantir que os horários sejam interpretados corretamente.

---

## Casos de uso comuns

- **Agendamento via formulário:** Crie agendamentos automaticamente quando um lead preenche um formulário no seu site.
- **Sincronização com agenda externa:** Liste eventos periodicamente e sincronize com Google Calendar ou outro sistema.
- **Controle de comparecimento:** Após o horário do compromisso, atualize o status para `showed` ou `noshow`.
- **Reagendamento:** Atualize `startTime` e `endTime` para mover o compromisso para outro horário.
