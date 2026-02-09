---
título: Eventos de Webhook
última_atualização: 2026-02-09
---

# Eventos de Webhook

Lista completa dos eventos disponíveis para webhooks no Marketek. Cada evento inclui o nome do tipo, descrição e um exemplo do payload JSON enviado para sua URL.

> **Nota:** Todos os payloads seguem a estrutura base descrita em [Webhooks](index.md#estrutura-basica-do-payload). Os exemplos abaixo mostram o conteúdo completo de cada requisição.

---

## Contatos

### ContactCreate

Disparado quando um novo contato é criado na subconta.

```json
{
  "type": "ContactCreate",
  "locationId": "SEU_LOCATION_ID",
  "id": "contato_abc123",
  "timestamp": "2026-02-09T14:30:00Z",
  "data": {
    "id": "contato_abc123",
    "locationId": "SEU_LOCATION_ID",
    "email": "maria@exemplo.com",
    "firstName": "Maria",
    "lastName": "Silva",
    "phone": "+5511999999999",
    "tags": ["lead-novo"],
    "source": "formulario-site",
    "dateAdded": "2026-02-09T14:30:00Z",
    "country": "BR",
    "city": "São Paulo",
    "state": "SP"
  }
}
```

### ContactDelete

Disparado quando um contato é removido da subconta.

```json
{
  "type": "ContactDelete",
  "locationId": "SEU_LOCATION_ID",
  "id": "contato_abc123",
  "timestamp": "2026-02-09T15:00:00Z",
  "data": {
    "id": "contato_abc123",
    "locationId": "SEU_LOCATION_ID",
    "email": "maria@exemplo.com",
    "firstName": "Maria",
    "lastName": "Silva"
  }
}
```

### ContactDndUpdate

Disparado quando o status Do Not Disturb (DND) de um contato é alterado.

```json
{
  "type": "ContactDndUpdate",
  "locationId": "SEU_LOCATION_ID",
  "id": "contato_abc123",
  "timestamp": "2026-02-09T15:10:00Z",
  "data": {
    "id": "contato_abc123",
    "locationId": "SEU_LOCATION_ID",
    "dnd": true,
    "dndSettings": {
      "call": { "status": "active" },
      "email": { "status": "active" },
      "sms": { "status": "active" },
      "whatsApp": { "status": "active" }
    }
  }
}
```

### ContactTagUpdate

Disparado quando as tags de um contato são adicionadas ou removidas.

```json
{
  "type": "ContactTagUpdate",
  "locationId": "SEU_LOCATION_ID",
  "id": "contato_abc123",
  "timestamp": "2026-02-09T15:20:00Z",
  "data": {
    "id": "contato_abc123",
    "locationId": "SEU_LOCATION_ID",
    "tags": ["lead-novo", "cliente-vip"],
    "tagsAdded": ["cliente-vip"],
    "tagsRemoved": []
  }
}
```

---

## Oportunidades

### OpportunityCreate

Disparado quando uma nova oportunidade é criada.

```json
{
  "type": "OpportunityCreate",
  "locationId": "SEU_LOCATION_ID",
  "id": "opp_xyz789",
  "timestamp": "2026-02-09T16:00:00Z",
  "data": {
    "id": "opp_xyz789",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "name": "Proposta Consultoria Digital",
    "pipelineId": "pipeline_001",
    "pipelineStageId": "stage_novo",
    "status": "open",
    "monetaryValue": 15000.00,
    "currency": "BRL",
    "source": "formulario-site",
    "dateAdded": "2026-02-09T16:00:00Z"
  }
}
```

### OpportunityDelete

Disparado quando uma oportunidade é removida.

```json
{
  "type": "OpportunityDelete",
  "locationId": "SEU_LOCATION_ID",
  "id": "opp_xyz789",
  "timestamp": "2026-02-09T16:30:00Z",
  "data": {
    "id": "opp_xyz789",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "name": "Proposta Consultoria Digital",
    "pipelineId": "pipeline_001"
  }
}
```

### OpportunityStageUpdate

Disparado quando uma oportunidade muda de estágio no pipeline.

```json
{
  "type": "OpportunityStageUpdate",
  "locationId": "SEU_LOCATION_ID",
  "id": "opp_xyz789",
  "timestamp": "2026-02-09T17:00:00Z",
  "data": {
    "id": "opp_xyz789",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "name": "Proposta Consultoria Digital",
    "pipelineId": "pipeline_001",
    "pipelineStageId": "stage_negociacao",
    "previousPipelineStageId": "stage_novo"
  }
}
```

### OpportunityStatusUpdate

Disparado quando o status de uma oportunidade é alterado (aberta, ganha, perdida).

```json
{
  "type": "OpportunityStatusUpdate",
  "locationId": "SEU_LOCATION_ID",
  "id": "opp_xyz789",
  "timestamp": "2026-02-09T18:00:00Z",
  "data": {
    "id": "opp_xyz789",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "name": "Proposta Consultoria Digital",
    "pipelineId": "pipeline_001",
    "status": "won",
    "previousStatus": "open"
  }
}
```

### OpportunityMonetaryValueUpdate

Disparado quando o valor monetário de uma oportunidade é alterado.

```json
{
  "type": "OpportunityMonetaryValueUpdate",
  "locationId": "SEU_LOCATION_ID",
  "id": "opp_xyz789",
  "timestamp": "2026-02-09T18:15:00Z",
  "data": {
    "id": "opp_xyz789",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "name": "Proposta Consultoria Digital",
    "monetaryValue": 18000.00,
    "previousMonetaryValue": 15000.00,
    "currency": "BRL"
  }
}
```

---

## Agendamentos

### AppointmentCreate

Disparado quando um novo agendamento é criado.

```json
{
  "type": "AppointmentCreate",
  "locationId": "SEU_LOCATION_ID",
  "id": "apt_123abc",
  "timestamp": "2026-02-09T10:00:00Z",
  "data": {
    "id": "apt_123abc",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "calendarId": "cal_001",
    "title": "Reunião de Descoberta",
    "status": "confirmed",
    "startTime": "2026-02-15T14:00:00Z",
    "endTime": "2026-02-15T14:30:00Z",
    "appointmentStatus": "new",
    "assignedUserId": "user_responsavel",
    "dateAdded": "2026-02-09T10:00:00Z"
  }
}
```

### AppointmentDelete

Disparado quando um agendamento é cancelado ou removido.

```json
{
  "type": "AppointmentDelete",
  "locationId": "SEU_LOCATION_ID",
  "id": "apt_123abc",
  "timestamp": "2026-02-09T11:00:00Z",
  "data": {
    "id": "apt_123abc",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "calendarId": "cal_001",
    "title": "Reunião de Descoberta",
    "status": "cancelled",
    "startTime": "2026-02-15T14:00:00Z",
    "endTime": "2026-02-15T14:30:00Z"
  }
}
```

### AppointmentUpdate

Disparado quando um agendamento é atualizado (reagendamento, mudança de status, etc).

```json
{
  "type": "AppointmentUpdate",
  "locationId": "SEU_LOCATION_ID",
  "id": "apt_123abc",
  "timestamp": "2026-02-09T12:00:00Z",
  "data": {
    "id": "apt_123abc",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "calendarId": "cal_001",
    "title": "Reunião de Descoberta",
    "status": "confirmed",
    "startTime": "2026-02-16T10:00:00Z",
    "endTime": "2026-02-16T10:30:00Z",
    "appointmentStatus": "confirmed",
    "assignedUserId": "user_responsavel"
  }
}
```

---

## Conversas

### InboundMessage

Disparado quando uma mensagem é recebida de um contato (entrada).

```json
{
  "type": "InboundMessage",
  "locationId": "SEU_LOCATION_ID",
  "id": "msg_inbound_001",
  "timestamp": "2026-02-09T09:30:00Z",
  "data": {
    "id": "msg_inbound_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "conversationId": "conv_001",
    "type": "SMS",
    "direction": "inbound",
    "body": "Olá, gostaria de mais informações sobre o plano Enterprise.",
    "dateAdded": "2026-02-09T09:30:00Z",
    "from": "+5511999999999",
    "to": "+551140001234"
  }
}
```

### OutboundMessage

Disparado quando uma mensagem é enviada para um contato (saída).

```json
{
  "type": "OutboundMessage",
  "locationId": "SEU_LOCATION_ID",
  "id": "msg_outbound_001",
  "timestamp": "2026-02-09T09:35:00Z",
  "data": {
    "id": "msg_outbound_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "conversationId": "conv_001",
    "type": "SMS",
    "direction": "outbound",
    "body": "Olá Maria! Claro, vou enviar todas as informações por email.",
    "status": "sent",
    "dateAdded": "2026-02-09T09:35:00Z",
    "from": "+551140001234",
    "to": "+5511999999999"
  }
}
```

### ConversationUnreadUpdate

Disparado quando o status de leitura de uma conversa muda.

```json
{
  "type": "ConversationUnreadUpdate",
  "locationId": "SEU_LOCATION_ID",
  "id": "conv_001",
  "timestamp": "2026-02-09T09:31:00Z",
  "data": {
    "id": "conv_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "unreadCount": 3,
    "lastMessageId": "msg_inbound_001",
    "lastMessageDate": "2026-02-09T09:30:00Z",
    "lastMessageBody": "Olá, gostaria de mais informações sobre o plano Enterprise.",
    "lastMessageType": "SMS",
    "lastMessageDirection": "inbound"
  }
}
```

---

## Notas

### NoteCreate

Disparado quando uma nota é adicionada a um contato.

```json
{
  "type": "NoteCreate",
  "locationId": "SEU_LOCATION_ID",
  "id": "note_001",
  "timestamp": "2026-02-09T13:00:00Z",
  "data": {
    "id": "note_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "body": "Cliente interessado no plano Enterprise. Agendar demonstração para próxima semana.",
    "userId": "user_responsavel",
    "dateAdded": "2026-02-09T13:00:00Z"
  }
}
```

### NoteDelete

Disparado quando uma nota é removida.

```json
{
  "type": "NoteDelete",
  "locationId": "SEU_LOCATION_ID",
  "id": "note_001",
  "timestamp": "2026-02-09T13:30:00Z",
  "data": {
    "id": "note_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123"
  }
}
```

### NoteUpdate

Disparado quando uma nota é editada.

```json
{
  "type": "NoteUpdate",
  "locationId": "SEU_LOCATION_ID",
  "id": "note_001",
  "timestamp": "2026-02-09T13:45:00Z",
  "data": {
    "id": "note_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "body": "Cliente interessado no plano Enterprise. Demonstração agendada para 15/02 às 14h.",
    "userId": "user_responsavel",
    "dateUpdated": "2026-02-09T13:45:00Z"
  }
}
```

---

## Tarefas

### TaskCreate

Disparado quando uma tarefa é criada para um contato.

```json
{
  "type": "TaskCreate",
  "locationId": "SEU_LOCATION_ID",
  "id": "task_001",
  "timestamp": "2026-02-09T11:00:00Z",
  "data": {
    "id": "task_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "title": "Enviar proposta comercial",
    "body": "Preparar e enviar proposta do plano Enterprise com desconto de 10%.",
    "dueDate": "2026-02-12T18:00:00Z",
    "completed": false,
    "assignedTo": "user_responsavel",
    "dateAdded": "2026-02-09T11:00:00Z"
  }
}
```

### TaskComplete

Disparado quando uma tarefa é marcada como concluída.

```json
{
  "type": "TaskComplete",
  "locationId": "SEU_LOCATION_ID",
  "id": "task_001",
  "timestamp": "2026-02-10T16:00:00Z",
  "data": {
    "id": "task_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "title": "Enviar proposta comercial",
    "completed": true,
    "completedDate": "2026-02-10T16:00:00Z",
    "assignedTo": "user_responsavel"
  }
}
```

### TaskDelete

Disparado quando uma tarefa é removida.

```json
{
  "type": "TaskDelete",
  "locationId": "SEU_LOCATION_ID",
  "id": "task_001",
  "timestamp": "2026-02-10T17:00:00Z",
  "data": {
    "id": "task_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "title": "Enviar proposta comercial"
  }
}
```

---

## Formulários

### FormSubmission

Disparado quando um formulário é submetido por um visitante ou contato.

```json
{
  "type": "FormSubmission",
  "locationId": "SEU_LOCATION_ID",
  "id": "submission_001",
  "timestamp": "2026-02-09T20:00:00Z",
  "data": {
    "id": "submission_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "formId": "form_contato_site",
    "formName": "Formulário de Contato - Site Principal",
    "pageUrl": "https://www.exemplo.com/contato",
    "submissions": {
      "nome": "Maria Silva",
      "email": "maria@exemplo.com",
      "telefone": "+5511999999999",
      "mensagem": "Gostaria de agendar uma demonstração do produto.",
      "empresa": "Exemplo Ltda"
    },
    "dateAdded": "2026-02-09T20:00:00Z"
  }
}
```

---

## Pagamentos

### InvoiceCreate

Disparado quando uma fatura é criada.

```json
{
  "type": "InvoiceCreate",
  "locationId": "SEU_LOCATION_ID",
  "id": "inv_001",
  "timestamp": "2026-02-09T08:00:00Z",
  "data": {
    "id": "inv_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "name": "Consultoria Digital - Fev/2026",
    "status": "draft",
    "currency": "BRL",
    "amount": 5000.00,
    "dueDate": "2026-02-28T23:59:59Z",
    "items": [
      {
        "name": "Consultoria em Marketing Digital",
        "description": "Pacote mensal de consultoria",
        "quantity": 1,
        "unitPrice": 5000.00,
        "totalPrice": 5000.00
      }
    ],
    "dateAdded": "2026-02-09T08:00:00Z"
  }
}
```

### InvoiceSent

Disparado quando uma fatura é enviada ao contato.

```json
{
  "type": "InvoiceSent",
  "locationId": "SEU_LOCATION_ID",
  "id": "inv_001",
  "timestamp": "2026-02-09T08:30:00Z",
  "data": {
    "id": "inv_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "name": "Consultoria Digital - Fev/2026",
    "status": "sent",
    "currency": "BRL",
    "amount": 5000.00,
    "sentTo": "maria@exemplo.com",
    "sentDate": "2026-02-09T08:30:00Z"
  }
}
```

### InvoicePaid

Disparado quando uma fatura é paga.

```json
{
  "type": "InvoicePaid",
  "locationId": "SEU_LOCATION_ID",
  "id": "inv_001",
  "timestamp": "2026-02-10T14:00:00Z",
  "data": {
    "id": "inv_001",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_abc123",
    "name": "Consultoria Digital - Fev/2026",
    "status": "paid",
    "currency": "BRL",
    "amount": 5000.00,
    "paidDate": "2026-02-10T14:00:00Z",
    "paymentMethod": "credit_card"
  }
}
```

### InvoiceVoid

Disparado quando uma fatura é cancelada (anulada).

```json
{
  "type": "InvoiceVoid",
  "locationId": "SEU_LOCATION_ID",
  "id": "inv_002",
  "timestamp": "2026-02-09T09:00:00Z",
  "data": {
    "id": "inv_002",
    "locationId": "SEU_LOCATION_ID",
    "contactId": "contato_def456",
    "name": "Serviço Cancelado - Jan/2026",
    "status": "void",
    "currency": "BRL",
    "amount": 3000.00,
    "voidDate": "2026-02-09T09:00:00Z",
    "voidReason": "Serviço cancelado a pedido do cliente."
  }
}
```

---

## Resumo de Todos os Eventos

| Categoria | Evento | Descrição |
|-----------|--------|-----------|
| Contatos | `ContactCreate` | Contato criado |
| Contatos | `ContactDelete` | Contato removido |
| Contatos | `ContactDndUpdate` | Status DND alterado |
| Contatos | `ContactTagUpdate` | Tags adicionadas ou removidas |
| Oportunidades | `OpportunityCreate` | Oportunidade criada |
| Oportunidades | `OpportunityDelete` | Oportunidade removida |
| Oportunidades | `OpportunityStageUpdate` | Estágio do pipeline alterado |
| Oportunidades | `OpportunityStatusUpdate` | Status da oportunidade alterado |
| Oportunidades | `OpportunityMonetaryValueUpdate` | Valor monetário alterado |
| Agendamentos | `AppointmentCreate` | Agendamento criado |
| Agendamentos | `AppointmentDelete` | Agendamento cancelado/removido |
| Agendamentos | `AppointmentUpdate` | Agendamento atualizado |
| Conversas | `InboundMessage` | Mensagem recebida do contato |
| Conversas | `OutboundMessage` | Mensagem enviada ao contato |
| Conversas | `ConversationUnreadUpdate` | Status de leitura da conversa alterado |
| Notas | `NoteCreate` | Nota criada |
| Notas | `NoteDelete` | Nota removida |
| Notas | `NoteUpdate` | Nota editada |
| Tarefas | `TaskCreate` | Tarefa criada |
| Tarefas | `TaskComplete` | Tarefa concluída |
| Tarefas | `TaskDelete` | Tarefa removida |
| Formulários | `FormSubmission` | Formulário submetido |
| Pagamentos | `InvoiceCreate` | Fatura criada |
| Pagamentos | `InvoiceSent` | Fatura enviada |
| Pagamentos | `InvoicePaid` | Fatura paga |
| Pagamentos | `InvoiceVoid` | Fatura cancelada |

---

## Próximos Passos

- [Webhooks](index.md) — Visão geral e configuração
- [Segurança de Webhooks](seguranca.md) — Validação de assinatura
- [Boas Práticas](boas-praticas.md) — Recomendações para integração
