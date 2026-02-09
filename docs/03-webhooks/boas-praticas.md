---
título: Boas Práticas para Webhooks
última_atualização: 2026-02-09
---

# Boas Práticas para Webhooks

Seguir estas boas práticas garante que sua integração com webhooks do Marketek seja confiável, resiliente e segura. Um webhook mal implementado pode causar perda de dados, processamento duplicado ou falhas silenciosas.

---

## 1. Responda Rapidamente (HTTP 200 em menos de 5 segundos)

O Marketek espera uma resposta HTTP `200 OK` em até **5 segundos**. Se seu endpoint demorar mais do que isso, a requisição será considerada como falha e poderá ser reenviada.

**O que fazer:**

- Retorne `200 OK` imediatamente ao receber a requisição
- Processe os dados **depois** de responder (veja a seção seguinte)
- Evite chamadas a APIs externas, consultas pesadas ao banco ou operações de arquivo antes de responder

**O que NÃO fazer:**

```python
# ERRADO - Processa antes de responder
@app.route('/webhook/marketek', methods=['POST'])
def webhook():
    evento = request.json

    # Essas operações podem demorar mais de 5 segundos
    salvar_no_banco(evento)
    sincronizar_com_erp(evento)
    enviar_email_interno(evento)

    return jsonify({'ok': True}), 200  # Pode ultrapassar o timeout
```

**O que fazer:**

```python
# CORRETO - Responde primeiro, processa depois
@app.route('/webhook/marketek', methods=['POST'])
def webhook():
    evento = request.json

    # Retorna imediatamente
    resposta = jsonify({'ok': True})

    # Agenda processamento em background
    import threading
    thread = threading.Thread(target=processar_evento, args=(evento,))
    thread.start()

    return resposta, 200
```

---

## 2. Processe de Forma Assíncrona

Após retornar `200 OK`, processe o evento em background. As abordagens mais comuns são:

### Filas de Mensagens (Recomendado para produção)

Use uma fila de mensagens para desacoplar o recebimento do processamento:

```
Webhook recebido → Salva na fila → Retorna 200 → Worker processa
```

**Opções populares:**

| Tecnologia | Linguagem | Descrição |
|-----------|-----------|-----------|
| **Bull / BullMQ** | Node.js | Fila baseada em Redis |
| **Celery** | Python | Fila distribuída com suporte a Redis e RabbitMQ |
| **Amazon SQS** | Qualquer | Fila gerenciada na AWS |
| **Google Cloud Tasks** | Qualquer | Fila gerenciada no GCP |
| **RabbitMQ** | Qualquer | Message broker open source |

### Exemplo com BullMQ (Node.js)

```javascript
const { Queue, Worker } = require('bullmq');
const express = require('express');

const app = express();
app.use(express.json());

// Criar a fila
const webhookQueue = new Queue('webhooks-marketek', {
  connection: { host: 'localhost', port: 6379 }
});

// Endpoint que recebe o webhook
app.post('/webhook/marketek', async (req, res) => {
  // Adiciona à fila e retorna imediatamente
  await webhookQueue.add(req.body.type, req.body);
  res.status(200).json({ received: true });
});

// Worker que processa em background
const worker = new Worker('webhooks-marketek', async (job) => {
  const evento = job.data;
  console.log(`Processando ${evento.type}: ${evento.id}`);

  switch (evento.type) {
    case 'ContactCreate':
      await sincronizarContato(evento.data);
      break;
    case 'InvoicePaid':
      await registrarPagamento(evento.data);
      break;
    // ... outros eventos
  }
}, {
  connection: { host: 'localhost', port: 6379 }
});

app.listen(3000);
```

### Exemplo com Celery (Python)

```python
from celery import Celery
from flask import Flask, request, jsonify

app = Flask(__name__)
celery = Celery('webhooks', broker='redis://localhost:6379/0')


@app.route('/webhook/marketek', methods=['POST'])
def webhook():
    evento = request.json

    # Envia para a fila Celery e retorna imediatamente
    processar_evento.delay(evento)
    return jsonify({'received': True}), 200


@celery.task
def processar_evento(evento):
    tipo = evento['type']
    print(f'Processando {tipo}: {evento["id"]}')

    if tipo == 'ContactCreate':
        sincronizar_contato(evento['data'])
    elif tipo == 'InvoicePaid':
        registrar_pagamento(evento['data'])
    # ... outros eventos
```

---

## 3. Implemente Idempotência

O mesmo evento pode ser entregue **mais de uma vez**. Isso acontece quando:

- Seu endpoint demorou para responder e o Marketek reenviou
- Houve uma falha de rede temporária
- O sistema de retry foi acionado

**Sua aplicação deve ser idempotente** — processar o mesmo evento duas ou mais vezes deve produzir o mesmo resultado.

### Estratégia: Registre IDs de eventos já processados

```javascript
// Node.js com Redis para controle de idempotência
const Redis = require('ioredis');
const redis = new Redis();

async function processarSeNovo(evento) {
  const chave = `webhook:processado:${evento.type}:${evento.id}`;

  // Tenta definir a chave (só funciona se não existir)
  const resultado = await redis.set(chave, '1', 'EX', 86400, 'NX');

  if (!resultado) {
    console.log(`Evento já processado: ${evento.type} ${evento.id}. Ignorando.`);
    return;
  }

  // Primeira vez — processar normalmente
  console.log(`Processando evento: ${evento.type} ${evento.id}`);
  await executarLogica(evento);
}
```

```python
# Python com Redis para controle de idempotência
import redis

r = redis.Redis(host='localhost', port=6379, db=0)

def processar_se_novo(evento):
    chave = f'webhook:processado:{evento["type"]}:{evento["id"]}'

    # Tenta definir a chave (só funciona se não existir)
    resultado = r.set(chave, '1', ex=86400, nx=True)

    if not resultado:
        print(f'Evento já processado: {evento["type"]} {evento["id"]}. Ignorando.')
        return

    # Primeira vez — processar normalmente
    print(f'Processando evento: {evento["type"]} {evento["id"]}')
    executar_logica(evento)
```

### Alternativa: Use operações idempotentes no banco de dados

- Use `INSERT ... ON CONFLICT DO NOTHING` (PostgreSQL) ou `INSERT IGNORE` (MySQL)
- Use `UPSERT` em vez de `INSERT` quando aplicável
- Verifique timestamps para evitar sobrescrever dados mais recentes com dados antigos

---

## 4. Registre Todos os Webhooks (Logging)

Mantenha um log completo de todos os webhooks recebidos. Isso é essencial para:

- **Depuração** — Encontrar a causa de problemas
- **Auditoria** — Rastrear o histórico de eventos
- **Reprocessamento** — Reprocessar eventos em caso de falha no processamento

### O que registrar

| Dado | Por quê |
|------|---------|
| Timestamp de recebimento | Saber quando o evento chegou |
| Tipo do evento | Categorizar e filtrar logs |
| ID do evento | Identificar eventos específicos |
| Payload completo | Permitir reprocessamento |
| Status da validação | Detectar tentativas de falsificação |
| Resultado do processamento | Monitorar sucesso/falha |

### Exemplo de estrutura de log

```json
{
  "received_at": "2026-02-09T14:30:01Z",
  "event_type": "ContactCreate",
  "event_id": "contato_abc123",
  "location_id": "SEU_LOCATION_ID",
  "signature_valid": true,
  "processing_status": "success",
  "processing_duration_ms": 45,
  "payload": { "...payload completo..." }
}
```

### Exemplo: Salvando logs no banco (Node.js)

```javascript
async function registrarWebhook(evento, signatureValid, status, duracao) {
  await db.query(
    `INSERT INTO webhook_logs
     (received_at, event_type, event_id, location_id, signature_valid, processing_status, processing_duration_ms, payload)
     VALUES ($1, $2, $3, $4, $5, $6, $7, $8)`,
    [
      new Date(),
      evento.type,
      evento.id,
      evento.locationId,
      signatureValid,
      status,
      duracao,
      JSON.stringify(evento)
    ]
  );
}
```

---

## 5. Política de Reenvio (Retry)

Quando o Marketek não recebe uma resposta `200 OK` do seu endpoint, ele **reenvia a requisição automaticamente**. O comportamento de retry segue estas regras:

| Tentativa | Intervalo aproximado |
|-----------|---------------------|
| 1a tentativa | Imediata |
| 2a tentativa | ~1 minuto |
| 3a tentativa | ~5 minutos |
| 4a tentativa | ~30 minutos |
| 5a tentativa | ~2 horas |

> Após todas as tentativas falharem, o webhook é marcado como falho. Os dados do evento **não são reenviados novamente** automaticamente.

**O que causa falha na entrega:**

- Seu endpoint retorna um código diferente de `200` (ex: `500`, `502`, `404`)
- Seu endpoint demora mais de 5 segundos para responder
- Seu endpoint está inacessível (servidor fora do ar, DNS não resolve)
- Certificado SSL inválido ou expirado

**Prepare-se para retries:**

- Implemente idempotência (item 3 acima)
- Não assuma que receberá cada evento apenas uma vez
- Monitore a taxa de retries como indicador de problemas

---

## 6. Monitore Falhas

Estabeleça monitoramento ativo para detectar problemas na sua integração de webhooks:

### Métricas importantes

| Métrica | Alerta quando |
|---------|---------------|
| Taxa de sucesso | Cai abaixo de 99% |
| Tempo de resposta | Ultrapassa 3 segundos (perto do limite de 5s) |
| Assinaturas inválidas | Qualquer ocorrência (pode indicar ataque) |
| Volume de eventos | Cai para zero (pode indicar desconfiguração) |
| Eventos na fila | Fila crescendo sem parar (workers com problema) |

### Exemplo: Alerta simples com contadores (Node.js)

```javascript
const metricas = {
  recebidos: 0,
  sucesso: 0,
  falha: 0,
  assinaturaInvalida: 0,
  tempoTotal: 0
};

app.post('/webhook/marketek', async (req, res) => {
  metricas.recebidos++;
  const inicio = Date.now();

  try {
    // Validação e processamento...
    metricas.sucesso++;
  } catch (err) {
    metricas.falha++;
  }

  metricas.tempoTotal += (Date.now() - inicio);
  res.status(200).json({ received: true });
});

// Endpoint para verificar métricas
app.get('/webhook/metricas', (req, res) => {
  const taxaSucesso = metricas.recebidos > 0
    ? ((metricas.sucesso / metricas.recebidos) * 100).toFixed(2)
    : 100;

  const tempoMedio = metricas.recebidos > 0
    ? (metricas.tempoTotal / metricas.recebidos).toFixed(0)
    : 0;

  res.json({
    ...metricas,
    taxaSucesso: `${taxaSucesso}%`,
    tempoMedioMs: `${tempoMedio}ms`
  });
});
```

---

## 7. Use HTTPS no Seu Endpoint

Seu endpoint de webhook **deve** usar HTTPS (TLS/SSL). Motivos:

- **Criptografia** — Os dados trafegam criptografados, protegendo informações sensíveis dos contatos
- **Autenticação do servidor** — Garante que os dados são enviados para o servidor correto
- **Requisito** — O Marketek pode rejeitar URLs HTTP sem TLS

**Como obter HTTPS:**

| Opção | Custo | Descrição |
|-------|-------|-----------|
| [Let's Encrypt](https://letsencrypt.org/) | Gratuito | Certificados gratuitos e automáticos |
| Provedor de hospedagem | Incluído | A maioria dos provedores modernos oferece HTTPS |
| Cloudflare | Gratuito | Proxy reverso com SSL automático |
| AWS/GCP/Azure | Incluído | Certificados gerenciados |

**Para desenvolvimento local:**

Use ferramentas de tunnel que fornecem HTTPS automaticamente:

```bash
# ngrok
ngrok http 3000

# localtunnel
npx localtunnel --port 3000
```

---

## Resumo: Checklist de Implementação

- [ ] **Resposta rápida** — Retorne `200 OK` em menos de 5 segundos
- [ ] **Processamento assíncrono** — Use filas ou threads para processar após responder
- [ ] **Idempotência** — Trate eventos duplicados sem efeitos colaterais
- [ ] **Logging completo** — Registre todos os webhooks com payload, status e timestamp
- [ ] **Validação de assinatura** — Verifique o header `X-Hook-Signature` (veja [Segurança](seguranca.md))
- [ ] **Monitoramento** — Acompanhe taxa de sucesso, tempo de resposta e volume
- [ ] **HTTPS** — Use TLS/SSL no seu endpoint
- [ ] **Tratamento de erros** — Capture exceções para evitar respostas `500`
- [ ] **Retry-safe** — Prepare-se para receber o mesmo evento mais de uma vez

---

## Exemplo Completo: Servidor de Webhook Robusto

### Node.js (Express + BullMQ)

```javascript
const crypto = require('crypto');
const express = require('express');
const fs = require('fs');
const { Queue } = require('bullmq');

const app = express();
const publicKey = fs.readFileSync('./webhook-public-key.pem', 'utf8');

const webhookQueue = new Queue('webhooks-marketek', {
  connection: { host: 'localhost', port: 6379 }
});

// Usar raw body para validação de assinatura
app.post('/webhook/marketek', express.raw({ type: 'application/json' }), async (req, res) => {
  const inicio = Date.now();

  // 1. Validar assinatura
  const signature = req.headers['x-hook-signature'];
  if (!signature) {
    console.warn('Webhook sem assinatura recebido. Rejeitando.');
    return res.status(401).json({ error: 'Assinatura ausente' });
  }

  const rawBody = req.body;
  const verifier = crypto.createVerify('RSA-SHA256');
  verifier.update(rawBody);
  verifier.end();

  if (!verifier.verify(publicKey, signature, 'base64')) {
    console.warn('Assinatura inválida. Rejeitando.');
    return res.status(401).json({ error: 'Assinatura inválida' });
  }

  // 2. Parsear o evento
  const evento = JSON.parse(rawBody.toString());

  // 3. Adicionar à fila para processamento assíncrono
  await webhookQueue.add(evento.type, evento, {
    jobId: `${evento.type}-${evento.id}-${evento.timestamp}`,
    attempts: 3,
    backoff: { type: 'exponential', delay: 5000 }
  });

  // 4. Registrar o recebimento
  console.log(`Webhook recebido e enfileirado: ${evento.type} (${Date.now() - inicio}ms)`);

  // 5. Retornar 200 imediatamente
  res.status(200).json({ received: true });
});

app.listen(3000, () => {
  console.log('Servidor de webhook rodando na porta 3000');
});
```

### Python (Flask + Celery)

```python
import base64
import json
import time
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding
from celery import Celery
from flask import Flask, request, jsonify

app = Flask(__name__)
celery = Celery('webhooks', broker='redis://localhost:6379/0')

with open('./webhook-public-key.pem', 'rb') as f:
    public_key = serialization.load_pem_public_key(f.read())


@app.route('/webhook/marketek', methods=['POST'])
def webhook():
    inicio = time.time()

    # 1. Validar assinatura
    signature = request.headers.get('X-Hook-Signature')
    if not signature:
        print('Webhook sem assinatura recebido. Rejeitando.')
        return jsonify({'error': 'Assinatura ausente'}), 401

    raw_body = request.get_data()

    try:
        signature_bytes = base64.b64decode(signature)
        public_key.verify(
            signature_bytes,
            raw_body,
            padding.PKCS1v15(),
            hashes.SHA256()
        )
    except Exception:
        print('Assinatura inválida. Rejeitando.')
        return jsonify({'error': 'Assinatura inválida'}), 401

    # 2. Parsear o evento
    evento = json.loads(raw_body)

    # 3. Enviar para fila Celery
    processar_evento.delay(evento)

    # 4. Registrar o recebimento
    duracao = (time.time() - inicio) * 1000
    print(f'Webhook recebido e enfileirado: {evento["type"]} ({duracao:.0f}ms)')

    # 5. Retornar 200 imediatamente
    return jsonify({'received': True}), 200


@celery.task(bind=True, max_retries=3, default_retry_delay=5)
def processar_evento(self, evento):
    try:
        tipo = evento['type']
        print(f'Processando: {tipo} - {evento["id"]}')

        if tipo == 'ContactCreate':
            sincronizar_contato(evento['data'])
        elif tipo == 'InvoicePaid':
            registrar_pagamento(evento['data'])
        # ... outros eventos

    except Exception as exc:
        print(f'Erro ao processar {evento["type"]}: {exc}')
        raise self.retry(exc=exc)


if __name__ == '__main__':
    app.run(port=3000)
```

---

## Próximos Passos

- [Webhooks](index.md) — Visão geral e configuração
- [Eventos de Webhook](eventos.md) — Lista completa de eventos com payloads
- [Segurança de Webhooks](seguranca.md) — Validação de assinatura RSA-SHA256
