---
título: Webhooks
última_atualização: 2026-02-09
---

# Webhooks

Webhooks permitem que o Marketek notifique automaticamente seu sistema quando eventos acontecem na plataforma, como criação de contato, agendamento realizado, pagamento recebido e muito mais. Em vez de consultar a API repetidamente para verificar mudanças (polling), seu sistema recebe os dados em tempo real.

## Como Funcionam os Webhooks

Um webhook é uma requisição HTTP `POST` que o Marketek envia para uma URL do seu sistema sempre que um evento específico ocorre. Seu sistema recebe os dados, processa e retorna um código `200 OK` para confirmar o recebimento.

```
┌──────────────┐    Evento ocorre     ┌──────────────┐
│              │  ──────────────────>  │              │
│   Marketek   │   POST com payload   │  Seu Sistema │
│              │  ──────────────────>  │              │
│              │   <── 200 OK ──────  │              │
└──────────────┘                      └──────────────┘
```

## Tipos de Webhook

### Webhooks de Saída (Marketek notifica SEU sistema)

Este é o tipo mais comum. O Marketek **envia** dados para o seu sistema quando um evento acontece.

**Exemplos de uso:**

- Um novo contato é criado no Marketek e seu CRM externo precisa ser atualizado
- Um agendamento é confirmado e seu sistema de calendário precisa ser sincronizado
- Uma oportunidade muda de estágio e seu dashboard financeiro precisa refletir a mudança
- Um pagamento é recebido e seu ERP precisa registrar a transação

**Fluxo:**

1. Um evento acontece no Marketek (ex: contato criado)
2. O Marketek envia uma requisição `POST` para a URL configurada
3. Seu sistema recebe o payload com os dados do evento
4. Seu sistema retorna `200 OK` para confirmar o recebimento
5. Seu sistema processa os dados de forma assíncrona

### Webhooks de Entrada (SEU sistema envia dados ao Marketek)

Neste cenário, **seu sistema** envia dados para o Marketek, geralmente por meio de um workflow configurado com um **trigger de webhook de entrada** (Inbound Webhook Trigger).

**Exemplos de uso:**

- Seu e-commerce finaliza um pedido e precisa adicionar uma tag ao contato no Marketek
- Seu sistema financeiro detecta um pagamento e quer iniciar um workflow de pós-venda
- Sua aplicação web captura um lead e quer matriculá-lo em um workflow de nutrição

**Fluxo:**

1. No painel do Marketek, crie um workflow com o trigger "Inbound Webhook"
2. O Marketek gera uma URL única para esse trigger
3. Seu sistema envia uma requisição `POST` para essa URL com os dados necessários
4. O workflow é acionado e executa as ações configuradas

> **Nota:** Webhooks de entrada são configurados dentro de workflows na interface do Marketek e não fazem parte da API REST documentada aqui. A URL gerada é exclusiva para cada workflow.

---

## Configurando Webhooks de Saída no Painel do Marketek

### Passo a passo

1. Acesse o painel da sua subconta Marketek
2. Vá em **Configurações** (ícone de engrenagem)
3. Clique em **Integrações**
4. Na seção **Webhooks**, clique em **Adicionar Webhook**
5. Preencha os campos:

| Campo | Descrição |
|-------|-----------|
| **Nome** | Nome descritivo para identificar o webhook (ex: "Sincronização CRM") |
| **URL** | A URL do seu sistema que receberá as notificações (deve ser HTTPS) |
| **Eventos** | Selecione quais eventos devem disparar o webhook |

6. Clique em **Salvar**
7. Teste o webhook enviando um evento de teste

> **Importante:** Sua URL deve estar acessível publicamente na internet. URLs locais (como `localhost`) não funcionarão em produção. Para desenvolvimento, use ferramentas como [ngrok](https://ngrok.com/) ou [localtunnel](https://localtunnel.github.io/localtunnel/).

---

## Estrutura Básica do Payload

Todos os webhooks de saída do Marketek seguem uma estrutura semelhante:

```json
{
  "type": "ContactCreate",
  "locationId": "SEU_LOCATION_ID",
  "id": "abc123xyz",
  "timestamp": "2026-02-09T14:30:00Z",
  "data": {
    // Dados específicos do evento
  }
}
```

**Campos comuns em todos os payloads:**

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `type` | `string` | Nome do evento que disparou o webhook |
| `locationId` | `string` | ID da subconta onde o evento ocorreu |
| `id` | `string` | Identificador único do recurso afetado |
| `timestamp` | `string` | Data e hora do evento (ISO 8601) |
| `data` | `object` | Dados específicos do evento (varia por tipo) |

---

## Headers da Requisição

Cada requisição de webhook enviada pelo Marketek inclui os seguintes headers:

| Header | Descrição |
|--------|-----------|
| `Content-Type` | `application/json` |
| `X-Hook-Signature` | Assinatura digital para validação de autenticidade (veja [Segurança](seguranca.md)) |
| `User-Agent` | Identificador do serviço que enviou o webhook |

---

## Eventos Disponíveis

O Marketek suporta webhooks para diversas categorias de eventos:

| Categoria | Exemplos de Eventos |
|-----------|-------------------|
| **Contatos** | Criação, exclusão, atualização de DND, atualização de tags |
| **Oportunidades** | Criação, exclusão, mudança de estágio, mudança de status, atualização de valor |
| **Agendamentos** | Criação, exclusão, atualização |
| **Conversas** | Mensagem recebida, mensagem enviada, conversa não lida |
| **Notas** | Criação, exclusão, atualização |
| **Tarefas** | Criação, conclusão, exclusão |
| **Formulários** | Submissão de formulário |
| **Pagamentos** | Fatura criada, enviada, paga, cancelada |

Para a lista completa com payloads de exemplo, consulte [Eventos de Webhook](eventos.md).

---

## Exemplo: Recebendo um Webhook

### Node.js (Express)

```javascript
const express = require('express');
const app = express();

app.use(express.json());

app.post('/webhook/marketek', (req, res) => {
  const evento = req.body;

  console.log(`Evento recebido: ${evento.type}`);
  console.log(`Location: ${evento.locationId}`);
  console.log(`Timestamp: ${evento.timestamp}`);

  // Retorne 200 imediatamente
  res.status(200).json({ received: true });

  // Processe o evento de forma assíncrona
  processarEvento(evento).catch(err => {
    console.error('Erro ao processar evento:', err);
  });
});

async function processarEvento(evento) {
  switch (evento.type) {
    case 'ContactCreate':
      console.log('Novo contato criado:', evento.data);
      // Sincronize com seu CRM
      break;
    case 'AppointmentCreate':
      console.log('Novo agendamento:', evento.data);
      // Atualize seu calendário
      break;
    case 'InvoicePaid':
      console.log('Pagamento recebido:', evento.data);
      // Registre no financeiro
      break;
    default:
      console.log('Evento não tratado:', evento.type);
  }
}

app.listen(3000, () => {
  console.log('Servidor de webhook rodando na porta 3000');
});
```

### Python (Flask)

```python
from flask import Flask, request, jsonify
import threading

app = Flask(__name__)

@app.route('/webhook/marketek', methods=['POST'])
def receber_webhook():
    evento = request.json

    print(f'Evento recebido: {evento["type"]}')
    print(f'Location: {evento["locationId"]}')
    print(f'Timestamp: {evento["timestamp"]}')

    # Retorne 200 imediatamente
    resposta = jsonify({'received': True})

    # Processe o evento em background
    thread = threading.Thread(target=processar_evento, args=(evento,))
    thread.start()

    return resposta, 200

def processar_evento(evento):
    try:
        if evento['type'] == 'ContactCreate':
            print('Novo contato criado:', evento['data'])
            # Sincronize com seu CRM

        elif evento['type'] == 'AppointmentCreate':
            print('Novo agendamento:', evento['data'])
            # Atualize seu calendário

        elif evento['type'] == 'InvoicePaid':
            print('Pagamento recebido:', evento['data'])
            # Registre no financeiro

        else:
            print(f'Evento não tratado: {evento["type"]}')

    except Exception as e:
        print(f'Erro ao processar evento: {e}')

if __name__ == '__main__':
    app.run(port=3000)
```

---

## Próximos Passos

- [Eventos de Webhook](eventos.md) — Lista completa de eventos com payloads de exemplo
- [Segurança de Webhooks](seguranca.md) — Como validar a assinatura dos webhooks
- [Boas Práticas](boas-praticas.md) — Recomendações para uma integração robusta
