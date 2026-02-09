---
título: Segurança de Webhooks
última_atualização: 2026-02-09
---

# Segurança de Webhooks

Ao receber webhooks, é fundamental garantir que as requisições são legítimas e realmente originadas pelo Marketek. Sem validação, um atacante poderia enviar requisições falsas para sua URL e comprometer seu sistema.

## Assinatura Digital (X-Hook-Signature)

Toda requisição de webhook enviada pelo Marketek inclui o header `X-Hook-Signature`, que contém uma **assinatura digital RSA-SHA256** do payload. Essa assinatura permite verificar:

1. **Autenticidade** — A requisição foi realmente enviada pela infraestrutura do Marketek
2. **Integridade** — O conteúdo do payload não foi alterado durante o transporte

## Como Funciona a Validação

O processo de validação segue estes passos:

```
┌──────────────────┐                    ┌──────────────────┐
│    Marketek       │                    │   Seu Sistema    │
│                  │                    │                  │
│  1. Gera payload │                    │                  │
│  2. Assina com   │   POST + header    │  4. Recebe req   │
│     chave        │  ────────────────> │  5. Extrai       │
│     privada      │   X-Hook-Signature │     assinatura   │
│  3. Envia        │                    │  6. Valida com   │
│                  │                    │     chave pública│
│                  │                    │  7. Aceita/Rejeita│
└──────────────────┘                    └──────────────────┘
```

1. O Marketek gera o payload JSON do evento
2. O payload é assinado com uma **chave privada RSA** mantida pela infraestrutura técnica
3. A assinatura é incluída no header `X-Hook-Signature`
4. Seu sistema recebe a requisição
5. Seu sistema extrai a assinatura do header
6. Seu sistema valida a assinatura usando a **chave pública** correspondente
7. Se a validação for bem-sucedida, o payload é confiável; caso contrário, a requisição deve ser rejeitada

## Chave Pública

A chave pública utilizada para verificar assinaturas está disponível na infraestrutura técnica utilizada pelo Marketek. Você pode obtê-la no seguinte endereço:

```
https://services.leadconnectorhq.com/.well-known/webhook-public-key
```

> **Recomendação:** Faça o download da chave pública e armazene-a no seu servidor. Evite buscá-la a cada requisição para não depender de latência de rede durante a validação.

**Exemplo da chave pública (formato PEM):**

```
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...
(conteúdo da chave)
...IDAQAB
-----END PUBLIC KEY-----
```

---

## Validação Passo a Passo

### 1. Extrair o header X-Hook-Signature

O header contém a assinatura codificada em Base64.

### 2. Obter o body cru (raw) da requisição

A validação deve ser feita sobre o body exatamente como foi recebido, antes de qualquer parsing ou transformação.

### 3. Verificar a assinatura com a chave pública

Use o algoritmo **RSA-SHA256** para verificar se a assinatura corresponde ao body.

---

## Implementação em Node.js

```javascript
const crypto = require('crypto');
const express = require('express');
const fs = require('fs');

const app = express();

// Carregue a chave pública (faça download previamente)
const publicKey = fs.readFileSync('./webhook-public-key.pem', 'utf8');

// IMPORTANTE: Use express.raw() para obter o body cru
app.post('/webhook/marketek', express.raw({ type: 'application/json' }), (req, res) => {
  const signature = req.headers['x-hook-signature'];

  if (!signature) {
    console.error('Webhook recebido sem assinatura. Rejeitando.');
    return res.status(401).json({ error: 'Assinatura ausente' });
  }

  // O body cru como Buffer
  const rawBody = req.body;

  // Verificar a assinatura
  const isValid = verificarAssinatura(rawBody, signature, publicKey);

  if (!isValid) {
    console.error('Assinatura inválida. Requisição possivelmente falsificada.');
    return res.status(401).json({ error: 'Assinatura inválida' });
  }

  // Assinatura válida — processar o evento
  const evento = JSON.parse(rawBody.toString());
  console.log(`Evento verificado: ${evento.type}`);

  res.status(200).json({ received: true });

  // Processar de forma assíncrona
  processarEvento(evento).catch(console.error);
});

function verificarAssinatura(rawBody, signature, publicKey) {
  try {
    const verifier = crypto.createVerify('RSA-SHA256');
    verifier.update(rawBody);
    verifier.end();

    // A assinatura vem em Base64
    return verifier.verify(publicKey, signature, 'base64');
  } catch (err) {
    console.error('Erro ao verificar assinatura:', err.message);
    return false;
  }
}

async function processarEvento(evento) {
  // Sua lógica de processamento aqui
  console.log('Processando evento:', evento.type, evento.id);
}

app.listen(3000, () => {
  console.log('Servidor de webhook com validação rodando na porta 3000');
});
```

### Pontos importantes no Node.js

- Use `express.raw({ type: 'application/json' })` em vez de `express.json()` para obter o body cru. Se o body for parseado antes da validação, a assinatura não corresponderá.
- A assinatura no header está codificada em **Base64**.
- Se você usar um framework diferente (Fastify, Koa, etc.), certifique-se de acessar o body como bytes/string antes do parsing.

---

## Implementação em Python

```python
import base64
import json
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding
from flask import Flask, request, jsonify

app = Flask(__name__)

# Carregue a chave pública (faça download previamente)
with open('./webhook-public-key.pem', 'rb') as f:
    public_key = serialization.load_pem_public_key(f.read())


@app.route('/webhook/marketek', methods=['POST'])
def receber_webhook():
    signature = request.headers.get('X-Hook-Signature')

    if not signature:
        print('Webhook recebido sem assinatura. Rejeitando.')
        return jsonify({'error': 'Assinatura ausente'}), 401

    # Obter o body cru
    raw_body = request.get_data()

    # Verificar a assinatura
    if not verificar_assinatura(raw_body, signature, public_key):
        print('Assinatura inválida. Requisição possivelmente falsificada.')
        return jsonify({'error': 'Assinatura inválida'}), 401

    # Assinatura válida — processar o evento
    evento = json.loads(raw_body)
    print(f'Evento verificado: {evento["type"]}')

    # Retornar 200 imediatamente
    resposta = jsonify({'received': True})

    # Processar de forma assíncrona (em produção, use Celery, RQ, etc.)
    import threading
    thread = threading.Thread(target=processar_evento, args=(evento,))
    thread.start()

    return resposta, 200


def verificar_assinatura(raw_body, signature, public_key):
    """Verifica a assinatura RSA-SHA256 do webhook."""
    try:
        signature_bytes = base64.b64decode(signature)

        public_key.verify(
            signature_bytes,
            raw_body,
            padding.PKCS1v15(),
            hashes.SHA256()
        )
        return True

    except Exception as e:
        print(f'Erro ao verificar assinatura: {e}')
        return False


def processar_evento(evento):
    """Processa o evento de webhook."""
    print(f'Processando evento: {evento["type"]} - {evento["id"]}')
    # Sua lógica de processamento aqui


if __name__ == '__main__':
    app.run(port=3000)
```

### Dependências Python

Instale a biblioteca `cryptography` para a validação:

```bash
pip install cryptography flask
```

### Pontos importantes no Python

- Use `request.get_data()` no Flask para obter o body cru como bytes. Não use `request.json` antes da validação.
- A biblioteca `cryptography` é a recomendada para operações criptográficas em Python.
- O método `verify()` lança uma exceção se a assinatura for inválida, em vez de retornar `False`.

---

## Baixando a Chave Pública

Para fazer o download da chave pública e salvá-la no seu servidor:

### cURL

```bash
curl -o webhook-public-key.pem \
  'https://services.leadconnectorhq.com/.well-known/webhook-public-key'
```

### JavaScript (fetch)

```javascript
const fs = require('fs');

const response = await fetch(
  'https://services.leadconnectorhq.com/.well-known/webhook-public-key'
);
const publicKey = await response.text();

fs.writeFileSync('./webhook-public-key.pem', publicKey);
console.log('Chave pública salva com sucesso.');
```

### Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/.well-known/webhook-public-key'
response = requests.get(url)

with open('./webhook-public-key.pem', 'w') as f:
    f.write(response.text)

print('Chave pública salva com sucesso.')
```

---

## Por Que Validar Webhooks?

| Risco | Sem validação | Com validação |
|-------|--------------|---------------|
| **Requisições falsificadas** | Um atacante pode enviar dados falsos para sua URL | Requisições sem assinatura válida são rejeitadas |
| **Dados corrompidos** | Payload pode ser alterado por intermediários | Qualquer alteração invalida a assinatura |
| **Ações indevidas** | Seu sistema pode executar ações com base em dados falsos | Apenas eventos legítimos são processados |
| **Fraude** | Pagamentos ou contatos falsos podem ser registrados | Integridade dos dados garantida |

> **Regra de ouro:** Nunca confie em uma requisição de webhook sem validar a assinatura, especialmente se ela dispara ações importantes no seu sistema (criar registros, processar pagamentos, enviar comunicações).

---

## Checklist de Segurança

- [ ] Faça download da chave pública e armazene-a no seu servidor
- [ ] Valide o header `X-Hook-Signature` em toda requisição recebida
- [ ] Rejeite requisições sem assinatura (retorne `401`)
- [ ] Use o body cru (raw) para a validação, antes de qualquer parsing
- [ ] Use HTTPS na URL do seu webhook
- [ ] Registre tentativas de validação com falha para monitoramento
- [ ] Atualize a chave pública periodicamente (verifique se houve rotação)

---

## Próximos Passos

- [Webhooks](index.md) — Visão geral e configuração
- [Eventos de Webhook](eventos.md) — Lista completa de eventos
- [Boas Práticas](boas-praticas.md) — Recomendações para integração robusta
