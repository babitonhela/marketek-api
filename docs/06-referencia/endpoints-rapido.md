---
título: Referência Rápida de Endpoints
última_atualização: 2026-02-09
---

# Referência Rápida de Endpoints

Tabela completa de todos os endpoints disponíveis na API Marketek. Use esta página como referência rápida para encontrar o endpoint que você precisa.

**URL base:** `https://services.leadconnectorhq.com`

**Cabeçalhos obrigatórios em todas as requisições:**

```
Authorization: Bearer SUA_CHAVE_API
Version: 2021-07-28
```

---

## Contatos

| Recurso | Método | Endpoint | Descrição |
|---------|--------|----------|-----------|
| Contatos | `POST` | `/contacts/` | Criar contato |
| Contatos | `GET` | `/contacts/{contactId}` | Buscar contato por ID |
| Contatos | `PUT` | `/contacts/{contactId}` | Atualizar contato |
| Contatos | `DELETE` | `/contacts/{contactId}` | Deletar contato |
| Contatos | `GET` | `/contacts/` | Listar contatos |
| Contatos | `GET` | `/contacts/search/duplicate` | Buscar contato por email ou telefone |
| Tags | `POST` | `/contacts/{contactId}/tags` | Adicionar tags ao contato |
| Tags | `DELETE` | `/contacts/{contactId}/tags` | Remover tags do contato |
| Notas | `GET` | `/contacts/{contactId}/notes` | Listar notas do contato |
| Notas | `POST` | `/contacts/{contactId}/notes` | Criar nota no contato |
| Notas | `PUT` | `/contacts/{contactId}/notes/{noteId}` | Atualizar nota |
| Notas | `DELETE` | `/contacts/{contactId}/notes/{noteId}` | Deletar nota |
| Tarefas | `GET` | `/contacts/{contactId}/tasks` | Listar tarefas do contato |
| Tarefas | `POST` | `/contacts/{contactId}/tasks` | Criar tarefa no contato |

> Documentação completa: [Contatos](../02-recursos/contatos.md)

---

## Empresas

| Recurso | Método | Endpoint | Descrição |
|---------|--------|----------|-----------|
| Empresas | `GET` | `/businesses/` | Listar empresas |
| Empresas | `GET` | `/businesses/{businessId}` | Buscar empresa por ID |
| Empresas | `POST` | `/businesses/` | Criar empresa |
| Empresas | `PUT` | `/businesses/{businessId}` | Atualizar empresa |
| Empresas | `DELETE` | `/businesses/{businessId}` | Deletar empresa |

> Documentação completa: [Empresas](../02-recursos/empresas.md)

---

## Oportunidades

| Recurso | Método | Endpoint | Descrição |
|---------|--------|----------|-----------|
| Oportunidades | `GET` | `/opportunities/search` | Buscar oportunidades |
| Oportunidades | `GET` | `/opportunities/{opportunityId}` | Buscar oportunidade por ID |
| Oportunidades | `POST` | `/opportunities/` | Criar oportunidade |
| Oportunidades | `PUT` | `/opportunities/{opportunityId}` | Atualizar oportunidade |
| Oportunidades | `DELETE` | `/opportunities/{opportunityId}` | Deletar oportunidade |
| Oportunidades | `PUT` | `/opportunities/{opportunityId}/status` | Atualizar status da oportunidade |
| Pipelines | `GET` | `/opportunities/pipelines` | Listar pipelines |

---

## Calendários

| Recurso | Método | Endpoint | Descrição |
|---------|--------|----------|-----------|
| Calendários | `GET` | `/calendars/` | Listar calendários |
| Eventos | `GET` | `/calendars/{calendarId}/events` | Listar eventos de um calendário |
| Agendamentos | `GET` | `/calendars/events/appointments/{eventId}` | Buscar agendamento por ID |
| Agendamentos | `POST` | `/calendars/events/appointments` | Criar agendamento |
| Agendamentos | `PUT` | `/calendars/events/appointments/{eventId}` | Atualizar agendamento |
| Agendamentos | `DELETE` | `/calendars/events/appointments/{eventId}` | Cancelar agendamento |
| Bloqueios | `GET` | `/calendars/blocked-slots` | Listar horários bloqueados |
| Bloqueios | `POST` | `/calendars/blocked-slots` | Criar bloqueio de horário |
| Bloqueios | `PUT` | `/calendars/blocked-slots/{blockedSlotId}` | Atualizar bloqueio de horário |
| Bloqueios | `DELETE` | `/calendars/blocked-slots/{blockedSlotId}` | Remover bloqueio de horário |
| Disponibilidade | `GET` | `/calendars/{calendarId}/free-slots` | Consultar horários disponíveis |

> Documentação completa: [Calendários](../02-recursos/calendarios.md)

---

## Conversas

| Recurso | Método | Endpoint | Descrição |
|---------|--------|----------|-----------|
| Conversas | `GET` | `/conversations/search` | Buscar conversas |
| Conversas | `GET` | `/conversations/{conversationId}` | Buscar conversa por ID |
| Conversas | `POST` | `/conversations/` | Criar conversa |
| Conversas | `PUT` | `/conversations/{conversationId}` | Atualizar conversa |
| Conversas | `DELETE` | `/conversations/{conversationId}` | Deletar conversa |
| Mensagens | `GET` | `/conversations/{conversationId}/messages` | Listar mensagens da conversa |
| Mensagens | `POST` | `/conversations/messages` | Enviar mensagem (SMS, Email, WhatsApp) |
| Mensagens | `POST` | `/conversations/messages/inbound` | Registrar mensagem recebida |
| Mensagens | `PUT` | `/conversations/messages/{messageId}/status` | Atualizar status da mensagem |
| Mensagens | `GET` | `/conversations/messages/{messageId}` | Buscar mensagem por ID |
| Mensagens | `DELETE` | `/conversations/messages/{messageId}/schedule` | Cancelar mensagem agendada |

---

## Faturas

| Recurso | Método | Endpoint | Descrição |
|---------|--------|----------|-----------|
| Faturas | `GET` | `/invoices/` | Listar faturas |
| Faturas | `GET` | `/invoices/{invoiceId}` | Buscar fatura por ID |
| Faturas | `POST` | `/invoices/` | Criar fatura |
| Faturas | `PUT` | `/invoices/{invoiceId}` | Atualizar fatura |
| Faturas | `DELETE` | `/invoices/{invoiceId}` | Deletar fatura |
| Faturas | `POST` | `/invoices/{invoiceId}/send` | Enviar fatura por email |
| Faturas | `POST` | `/invoices/{invoiceId}/void` | Cancelar (anular) fatura |
| Faturas | `POST` | `/invoices/{invoiceId}/record-payment` | Registrar pagamento |

> Documentação completa: [Faturas](../02-recursos/faturas.md)

---

## Formulários

| Recurso | Método | Endpoint | Descrição |
|---------|--------|----------|-----------|
| Formulários | `GET` | `/forms/` | Listar formulários |
| Formulários | `GET` | `/forms/submissions` | Listar submissões de formulários |

---

## Usuários

| Recurso | Método | Endpoint | Descrição |
|---------|--------|----------|-----------|
| Usuários | `GET` | `/users/search` | Listar usuários da subconta |
| Usuários | `GET` | `/users/{userId}` | Buscar usuário por ID |
| Usuários | `POST` | `/users/` | Criar usuário |
| Usuários | `PUT` | `/users/{userId}` | Atualizar usuário |
| Usuários | `DELETE` | `/users/{userId}` | Remover usuário |

> Documentação completa: [Usuários](../02-recursos/usuarios.md)

---

## Mídia (Arquivos)

| Recurso | Método | Endpoint | Descrição |
|---------|--------|----------|-----------|
| Mídia | `GET` | `/medias/files` | Listar arquivos |
| Mídia | `POST` | `/medias/upload-file` | Fazer upload de arquivo |
| Mídia | `DELETE` | `/medias/{fileId}` | Deletar arquivo |

---

## Social Planner

| Recurso | Método | Endpoint | Descrição |
|---------|--------|----------|-----------|
| Contas Sociais | `GET` | `/social-media-posting/oauth/{locationId}/accounts` | Listar contas conectadas |
| Posts | `GET` | `/social-media-posting/post/` | Listar posts agendados |
| Posts | `GET` | `/social-media-posting/post/{postId}` | Buscar post por ID |
| Posts | `POST` | `/social-media-posting/post/` | Criar post |
| Posts | `PUT` | `/social-media-posting/post/{postId}` | Atualizar post |
| Posts | `DELETE` | `/social-media-posting/post/{postId}` | Deletar post |
| Categorias | `GET` | `/social-media-posting/category/` | Listar categorias |
| Tags | `GET` | `/social-media-posting/tags/` | Listar tags de mídia social |
| CSV | `POST` | `/social-media-posting/csv` | Importar posts via CSV |

---

## Workflows

| Recurso | Método | Endpoint | Descrição |
|---------|--------|----------|-----------|
| Workflows | `GET` | `/workflows/` | Listar workflows da subconta |
| Workflows | `POST` | `/workflows/{workflowId}/enroll` | Matricular contato em um workflow |

> Documentação completa: [Workflows](../02-recursos/workflows.md)

---

## Localizações (Subconta)

| Recurso | Método | Endpoint | Descrição |
|---------|--------|----------|-----------|
| Localização | `GET` | `/locations/{locationId}` | Buscar dados da subconta |
| Localização | `PUT` | `/locations/{locationId}` | Atualizar dados da subconta |
| Custom Fields | `GET` | `/locations/{locationId}/customFields` | Listar campos personalizados |
| Custom Fields | `POST` | `/locations/{locationId}/customFields` | Criar campo personalizado |
| Custom Fields | `PUT` | `/locations/{locationId}/customFields/{customFieldId}` | Atualizar campo personalizado |
| Custom Fields | `DELETE` | `/locations/{locationId}/customFields/{customFieldId}` | Deletar campo personalizado |
| Custom Values | `GET` | `/locations/{locationId}/customValues` | Listar valores personalizados |
| Custom Values | `POST` | `/locations/{locationId}/customValues` | Criar valor personalizado |
| Custom Values | `PUT` | `/locations/{locationId}/customValues/{customValueId}` | Atualizar valor personalizado |
| Custom Values | `DELETE` | `/locations/{locationId}/customValues/{customValueId}` | Deletar valor personalizado |
| Tags | `GET` | `/locations/{locationId}/tags` | Listar todas as tags da subconta |
| Tags | `POST` | `/locations/{locationId}/tags` | Criar tag |
| Tags | `GET` | `/locations/{locationId}/tags/{tagId}` | Buscar tag por ID |
| Tags | `PUT` | `/locations/{locationId}/tags/{tagId}` | Atualizar tag |
| Tags | `DELETE` | `/locations/{locationId}/tags/{tagId}` | Deletar tag |
| Templates | `GET` | `/locations/{locationId}/templates` | Listar templates de email/SMS |

---

## Resumo por Método HTTP

| Método | Quantidade | Uso |
|--------|------------|-----|
| `GET` | ~40 | Buscar e listar dados (leitura) |
| `POST` | ~20 | Criar recursos e executar ações |
| `PUT` | ~15 | Atualizar recursos existentes |
| `DELETE` | ~15 | Remover recursos |

---

## Observações

- **locationId obrigatório:** A maioria dos endpoints de listagem exige o parâmetro `locationId` para identificar sua subconta.
- **Paginação:** Endpoints de listagem suportam `limit` e `startAfterId` para navegação entre páginas. Veja [Paginação](../05-avancado/paginacao.md).
- **Rate limit:** 100 requisições por minuto por subconta. Veja [Erros e Limites](../01-comecando/erros-e-limites.md).
- **Content-Type:** Para requisições `POST` e `PUT`, inclua sempre o cabeçalho `Content-Type: application/json`.
