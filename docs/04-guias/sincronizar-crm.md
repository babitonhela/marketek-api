---
título: "Sincronizar CRM Externo"
última_atualização: 2026-02-09
---

# Sincronizar CRM Externo

Guia para manter contatos sincronizados entre um CRM externo e o Marketek. Voce aprendera a configurar sincronizacao unidirecional e bidirecional usando webhooks e middleware.

---

## Visao Geral das Estrategias

Existem tres abordagens para sincronizacao de contatos:

| Estrategia | Direcao | Complexidade | Quando Usar |
|------------|---------|--------------|-------------|
| **Marketek para CRM** | Unidirecional | Baixa | Marketek e a fonte principal de contatos |
| **CRM para Marketek** | Unidirecional | Baixa | CRM externo e a fonte principal de contatos |
| **Bidirecional** | Ambas | Alta | Ambos os sistemas recebem novos contatos |

---

## Diagrama de Arquitetura

### Marketek para CRM Externo

```
┌─────────────────┐      Webhook         ┌──────────────┐       API        ┌──────────────┐
│                 │  ContactCreate  /     │              │    do CRM        │              │
│    Marketek     │  ContactUpdate        │  Seu         │ ──────────────►  │  CRM         │
│                 │ ───────────────────►  │  Middleware   │  Criar/Atualizar │  Externo     │
│                 │                       │  (servidor)   │                  │              │
└─────────────────┘                       └──────────────┘                  └──────────────┘
```

### CRM Externo para Marketek

```
┌──────────────┐      Webhook        ┌──────────────┐      API Marketek    ┌─────────────────┐
│              │   do CRM            │              │                       │                 │
│  CRM         │ ──────────────────► │  Seu         │  Buscar/Criar/       │    Marketek     │
│  Externo     │  Evento de          │  Middleware   │  Atualizar           │                 │
│              │  contato             │  (servidor)   │ ────────────────►   │                 │
└──────────────┘                     └──────────────┘                      └─────────────────┘
```

### Bidirecional (com flag de origem)

```
┌─────────────────┐                    ┌──────────────────────────┐                    ┌──────────────┐
│                 │   Webhook          │                          │   API do CRM       │              │
│    Marketek     │ ────────────────►  │     Seu Middleware       │ ──────────────────► │  CRM         │
│                 │                    │                          │                     │  Externo     │
│                 │   API Marketek     │  ┌────────────────────┐  │   Webhook do CRM   │              │
│                 │ ◄──────────────── │  │ Verificar flag de  │  │ ◄────────────────── │              │
│                 │                    │  │ origem para evitar │  │                     │              │
└─────────────────┘                    │  │ loops infinitos    │  │                     └──────────────┘
                                       │  └────────────────────┘  │
                                       └──────────────────────────┘
```

---

## Estrategia 1 — Marketek para CRM Externo

Quando um contato e criado ou atualizado no Marketek, um webhook envia os dados para o seu servidor, que repassa ao CRM externo.

### Configurar o Webhook no Marketek

Registre um webhook para os eventos `ContactCreate` e `ContactUpdate`:

#### cURL

```bash
curl -s -X POST \
  "https://services.leadconnectorhq.com/webhooks/" \
  -H "Authorization: Bearer SUA_CHAVE_API" \
  -H "Version: 2021-07-28" \
  -H "Content-Type: application/json" \
  -d '{
    "locationId": "SEU_LOCATION_ID",
    "url": "https://seu-servidor.com/webhooks/marketek",
    "events": ["ContactCreate", "ContactUpdate"]
  }'
```

#### JavaScript (fetch)

```javascript
const response = await fetch("https://services.leadconnectorhq.com/webhooks/", {
  method: "POST",
  headers: {
    "Authorization": "Bearer SUA_CHAVE_API",
    "Version": "2021-07-28",
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    locationId: "SEU_LOCATION_ID",
    url: "https://seu-servidor.com/webhooks/marketek",
    events: ["ContactCreate", "ContactUpdate"]
  })
});

const webhookData = await response.json();
console.log("Webhook registrado:", webhookData);
```

#### Python (requests)

```python
import requests

response = requests.post(
    "https://services.leadconnectorhq.com/webhooks/",
    headers={
        "Authorization": "Bearer SUA_CHAVE_API",
        "Version": "2021-07-28",
        "Content-Type": "application/json"
    },
    json={
        "locationId": "SEU_LOCATION_ID",
        "url": "https://seu-servidor.com/webhooks/marketek",
        "events": ["ContactCreate", "ContactUpdate"]
    }
)

webhook_data = response.json()
print("Webhook registrado:", webhook_data)
```

### Payload do Webhook Recebido

Quando o evento e disparado, seu endpoint recebe um POST com este formato:

```json
{
  "type": "ContactCreate",
  "locationId": "SEU_LOCATION_ID",
  "id": "contato_abc123",
  "firstName": "Joao",
  "lastName": "Silva",
  "email": "joao@exemplo.com",
  "phone": "+5511999990000",
  "tags": ["novo-lead"],
  "dateAdded": "2026-02-09T10:30:00Z",
  "source": "Formulario do site"
}
```

### Middleware — Node.js/Express

```javascript
const express = require("express");
const app = express();

app.use(express.json());

// Simulando API do CRM externo
async function createOrUpdateInExternalCRM(contactData) {
  const response = await fetch("https://api.seu-crm.com/contacts", {
    method: "POST",
    headers: {
      "Authorization": "Bearer TOKEN_DO_CRM",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      name: `${contactData.firstName} ${contactData.lastName}`,
      email: contactData.email,
      phone: contactData.phone,
      tags: contactData.tags,
      externalId: contactData.id,            // ID do Marketek como referencia
      source: "marketek"                     // Flag de origem
    })
  });

  if (!response.ok) {
    throw new Error(`Erro ao sincronizar com CRM: ${response.status}`);
  }

  return response.json();
}

// Endpoint que recebe webhooks do Marketek
app.post("/webhooks/marketek", async (req, res) => {
  const event = req.body;

  console.log(`Evento recebido: ${event.type} para contato ${event.id}`);

  // Validar que o evento e de contato
  if (!["ContactCreate", "ContactUpdate"].includes(event.type)) {
    return res.status(200).json({ message: "Evento ignorado" });
  }

  try {
    const result = await createOrUpdateInExternalCRM(event);
    console.log("Contato sincronizado com CRM externo:", result);
    res.status(200).json({ success: true, crmId: result.id });
  } catch (error) {
    console.error("Erro ao sincronizar:", error.message);
    // Retornar 200 para evitar que o webhook seja reenviado em loop
    // Registrar o erro para reprocessamento posterior
    res.status(200).json({ success: false, error: error.message });
  }
});

app.listen(3000, () => {
  console.log("Middleware rodando na porta 3000");
});
```

### Middleware — Python/Flask

```python
from flask import Flask, request, jsonify
import requests as http_requests
import logging

app = Flask(__name__)
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

CRM_API_URL = "https://api.seu-crm.com/contacts"
CRM_API_TOKEN = "TOKEN_DO_CRM"


def create_or_update_in_external_crm(contact_data: dict) -> dict:
    """Cria ou atualiza contato no CRM externo."""
    payload = {
        "name": f"{contact_data.get('firstName', '')} {contact_data.get('lastName', '')}",
        "email": contact_data.get("email"),
        "phone": contact_data.get("phone"),
        "tags": contact_data.get("tags", []),
        "externalId": contact_data.get("id"),   # ID do Marketek como referencia
        "source": "marketek",                   # Flag de origem
    }

    response = http_requests.post(
        CRM_API_URL,
        headers={
            "Authorization": f"Bearer {CRM_API_TOKEN}",
            "Content-Type": "application/json",
        },
        json=payload,
    )

    if not response.ok:
        raise Exception(f"Erro ao sincronizar com CRM: {response.status_code} - {response.text}")

    return response.json()


@app.route("/webhooks/marketek", methods=["POST"])
def handle_marketek_webhook():
    """Recebe webhooks do Marketek e sincroniza com CRM externo."""
    event = request.json

    logger.info(f"Evento recebido: {event.get('type')} para contato {event.get('id')}")

    # Validar que o evento e de contato
    if event.get("type") not in ("ContactCreate", "ContactUpdate"):
        return jsonify({"message": "Evento ignorado"}), 200

    try:
        result = create_or_update_in_external_crm(event)
        logger.info(f"Contato sincronizado com CRM externo: {result}")
        return jsonify({"success": True, "crmId": result.get("id")}), 200
    except Exception as e:
        logger.error(f"Erro ao sincronizar: {e}")
        # Retornar 200 para evitar reenvio em loop
        return jsonify({"success": False, "error": str(e)}), 200


if __name__ == "__main__":
    app.run(port=3000, debug=True)
```

---

## Estrategia 2 — CRM Externo para Marketek

Quando um contato e criado ou atualizado no CRM externo, o webhook do CRM envia os dados para o seu middleware, que chama a API Marketek.

### Middleware — Node.js/Express

```javascript
const express = require("express");
const app = express();

app.use(express.json());

const MARKETEK_BASE_URL = "https://services.leadconnectorhq.com";
const MARKETEK_API_KEY = "SUA_CHAVE_API";
const LOCATION_ID = "SEU_LOCATION_ID";

const markitekHeaders = {
  "Authorization": `Bearer ${MARKETEK_API_KEY}`,
  "Version": "2021-07-28",
  "Content-Type": "application/json"
};

async function upsertInMarketek(contactData) {
  // Passo 1 — Buscar por email
  const searchUrl = new URL(`${MARKETEK_BASE_URL}/contacts/search/duplicate`);
  searchUrl.searchParams.set("locationId", LOCATION_ID);
  searchUrl.searchParams.set("email", contactData.email);

  const searchResponse = await fetch(searchUrl.toString(), {
    method: "GET",
    headers: {
      "Authorization": `Bearer ${MARKETEK_API_KEY}`,
      "Version": "2021-07-28"
    }
  });

  if (!searchResponse.ok) {
    throw new Error(`Erro na busca: ${searchResponse.status}`);
  }

  const searchData = await searchResponse.json();

  if (searchData.contact) {
    // Passo 2 — Atualizar existente
    const contactId = searchData.contact.id;
    const updateResponse = await fetch(
      `${MARKETEK_BASE_URL}/contacts/${contactId}`,
      {
        method: "PUT",
        headers: markitekHeaders,
        body: JSON.stringify({
          firstName: contactData.firstName,
          lastName: contactData.lastName,
          phone: contactData.phone,
          tags: [...(contactData.tags || []), "sync-crm-externo"]
        })
      }
    );

    if (!updateResponse.ok) {
      throw new Error(`Erro ao atualizar: ${updateResponse.status}`);
    }

    return { action: "updated", contactId };
  }

  // Passo 3 — Criar novo
  const createResponse = await fetch(`${MARKETEK_BASE_URL}/contacts/`, {
    method: "POST",
    headers: markitekHeaders,
    body: JSON.stringify({
      locationId: LOCATION_ID,
      firstName: contactData.firstName,
      lastName: contactData.lastName,
      email: contactData.email,
      phone: contactData.phone,
      source: "CRM Externo",
      tags: ["sync-crm-externo"]
    })
  });

  if (!createResponse.ok) {
    throw new Error(`Erro ao criar: ${createResponse.status}`);
  }

  const createData = await createResponse.json();
  return { action: "created", contactId: createData.contact.id };
}

// Endpoint que recebe webhooks do CRM externo
app.post("/webhooks/crm-externo", async (req, res) => {
  const event = req.body;

  console.log(`Evento do CRM externo: ${event.type}`);

  // Ignorar eventos que vieram originalmente do Marketek (evitar loop)
  if (event.source === "marketek") {
    console.log("Evento ignorado (origem: marketek)");
    return res.status(200).json({ message: "Ignorado - origem marketek" });
  }

  // Mapear dados do CRM externo para formato Marketek
  const contactData = {
    firstName: event.data?.first_name || event.data?.name?.split(" ")[0] || "",
    lastName: event.data?.last_name || event.data?.name?.split(" ").slice(1).join(" ") || "",
    email: event.data?.email,
    phone: event.data?.phone,
    tags: event.data?.tags || []
  };

  if (!contactData.email) {
    return res.status(400).json({ error: "Email obrigatorio" });
  }

  try {
    const result = await upsertInMarketek(contactData);
    console.log(`Contato ${result.action} no Marketek: ${result.contactId}`);
    res.status(200).json({ success: true, ...result });
  } catch (error) {
    console.error("Erro ao sincronizar com Marketek:", error.message);
    res.status(200).json({ success: false, error: error.message });
  }
});

app.listen(3000, () => {
  console.log("Middleware rodando na porta 3000");
});
```

### Middleware — Python/Flask

```python
from flask import Flask, request, jsonify
import requests as http_requests
import logging

app = Flask(__name__)
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

MARKETEK_BASE_URL = "https://services.leadconnectorhq.com"
MARKETEK_API_KEY = "SUA_CHAVE_API"
LOCATION_ID = "SEU_LOCATION_ID"

MARKETEK_HEADERS = {
    "Authorization": f"Bearer {MARKETEK_API_KEY}",
    "Version": "2021-07-28",
    "Content-Type": "application/json",
}


def upsert_in_marketek(contact_data: dict) -> dict:
    """Busca, cria ou atualiza contato no Marketek."""
    # Passo 1 — Buscar por email
    search_response = http_requests.get(
        f"{MARKETEK_BASE_URL}/contacts/search/duplicate",
        params={"locationId": LOCATION_ID, "email": contact_data["email"]},
        headers={
            "Authorization": f"Bearer {MARKETEK_API_KEY}",
            "Version": "2021-07-28",
        },
    )

    if not search_response.ok:
        raise Exception(f"Erro na busca: {search_response.status_code}")

    search_data = search_response.json()

    if search_data.get("contact"):
        # Passo 2 — Atualizar existente
        contact_id = search_data["contact"]["id"]
        tags = contact_data.get("tags", []) + ["sync-crm-externo"]

        update_response = http_requests.put(
            f"{MARKETEK_BASE_URL}/contacts/{contact_id}",
            headers=MARKETEK_HEADERS,
            json={
                "firstName": contact_data.get("firstName", ""),
                "lastName": contact_data.get("lastName", ""),
                "phone": contact_data.get("phone", ""),
                "tags": tags,
            },
        )

        if not update_response.ok:
            raise Exception(f"Erro ao atualizar: {update_response.status_code}")

        return {"action": "updated", "contactId": contact_id}

    # Passo 3 — Criar novo
    create_response = http_requests.post(
        f"{MARKETEK_BASE_URL}/contacts/",
        headers=MARKETEK_HEADERS,
        json={
            "locationId": LOCATION_ID,
            "firstName": contact_data.get("firstName", ""),
            "lastName": contact_data.get("lastName", ""),
            "email": contact_data["email"],
            "phone": contact_data.get("phone", ""),
            "source": "CRM Externo",
            "tags": ["sync-crm-externo"],
        },
    )

    if not create_response.ok:
        raise Exception(f"Erro ao criar: {create_response.status_code}")

    create_data = create_response.json()
    return {"action": "created", "contactId": create_data["contact"]["id"]}


@app.route("/webhooks/crm-externo", methods=["POST"])
def handle_external_crm_webhook():
    """Recebe webhooks do CRM externo e sincroniza com Marketek."""
    event = request.json

    logger.info(f"Evento do CRM externo: {event.get('type')}")

    # Ignorar eventos que vieram originalmente do Marketek (evitar loop)
    if event.get("source") == "marketek":
        logger.info("Evento ignorado (origem: marketek)")
        return jsonify({"message": "Ignorado - origem marketek"}), 200

    # Mapear dados do CRM externo para formato Marketek
    data = event.get("data", {})
    name_parts = data.get("name", "").split(" ", 1)

    contact_data = {
        "firstName": data.get("first_name") or (name_parts[0] if name_parts else ""),
        "lastName": data.get("last_name") or (name_parts[1] if len(name_parts) > 1 else ""),
        "email": data.get("email"),
        "phone": data.get("phone"),
        "tags": data.get("tags", []),
    }

    if not contact_data["email"]:
        return jsonify({"error": "Email obrigatorio"}), 400

    try:
        result = upsert_in_marketek(contact_data)
        logger.info(f"Contato {result['action']} no Marketek: {result['contactId']}")
        return jsonify({"success": True, **result}), 200
    except Exception as e:
        logger.error(f"Erro ao sincronizar com Marketek: {e}")
        return jsonify({"success": False, "error": str(e)}), 200


if __name__ == "__main__":
    app.run(port=3000, debug=True)
```

---

## Estrategia 3 — Sincronizacao Bidirecional

A sincronizacao bidirecional combina as duas estrategias anteriores, com uma protecao fundamental: o **flag de origem** para evitar loops infinitos.

### O Problema dos Loops

Sem protecao, o seguinte ocorre:

```
1. Contato criado no Marketek
2. Webhook envia para middleware
3. Middleware cria no CRM externo
4. CRM externo dispara webhook
5. Middleware recebe e cria/atualiza no Marketek
6. Marketek dispara webhook novamente
7. Loop infinito!
```

### A Solucao: Flag de Origem

Adicione um campo identificando a origem da alteracao. O middleware verifica esse campo e ignora eventos que vieram do outro sistema.

### Middleware Bidirecional Completo — Node.js/Express

```javascript
const express = require("express");
const app = express();

app.use(express.json());

const MARKETEK_BASE_URL = "https://services.leadconnectorhq.com";
const MARKETEK_API_KEY = "SUA_CHAVE_API";
const LOCATION_ID = "SEU_LOCATION_ID";

const CRM_API_URL = "https://api.seu-crm.com";
const CRM_API_TOKEN = "TOKEN_DO_CRM";

const markitekHeaders = {
  "Authorization": `Bearer ${MARKETEK_API_KEY}`,
  "Version": "2021-07-28",
  "Content-Type": "application/json"
};

const crmHeaders = {
  "Authorization": `Bearer ${CRM_API_TOKEN}`,
  "Content-Type": "application/json"
};

// Registro de eventos recentes para deduplicacao adicional
const recentEvents = new Map();

function isDuplicateEvent(email, direction) {
  const key = `${email}:${direction}`;
  const lastTime = recentEvents.get(key);
  const now = Date.now();

  if (lastTime && now - lastTime < 5000) {
    // Mesmo evento nos ultimos 5 segundos — ignorar
    return true;
  }

  recentEvents.set(key, now);
  return false;
}

// Limpar registros antigos a cada minuto
setInterval(() => {
  const now = Date.now();
  for (const [key, time] of recentEvents.entries()) {
    if (now - time > 60000) {
      recentEvents.delete(key);
    }
  }
}, 60000);

// Marketek → CRM Externo
app.post("/webhooks/marketek", async (req, res) => {
  const event = req.body;

  // Filtro 1: tipo de evento
  if (!["ContactCreate", "ContactUpdate"].includes(event.type)) {
    return res.status(200).json({ message: "Evento ignorado" });
  }

  // Filtro 2: flag de origem — se veio do CRM externo, ignorar
  if ((event.tags || []).includes("sync-crm-externo")) {
    console.log("Ignorado: contato originado do CRM externo");
    return res.status(200).json({ message: "Ignorado - origem CRM externo" });
  }

  // Filtro 3: deduplicacao temporal
  if (isDuplicateEvent(event.email, "marketek-to-crm")) {
    return res.status(200).json({ message: "Evento duplicado ignorado" });
  }

  try {
    const result = await fetch(`${CRM_API_URL}/contacts`, {
      method: "POST",
      headers: crmHeaders,
      body: JSON.stringify({
        name: `${event.firstName} ${event.lastName}`,
        email: event.email,
        phone: event.phone,
        externalId: event.id,
        source: "marketek"       // Flag de origem
      })
    });

    const data = await result.json();
    console.log(`Marketek → CRM: sincronizado (${event.email})`);
    res.status(200).json({ success: true, crmId: data.id });
  } catch (error) {
    console.error("Erro Marketek → CRM:", error.message);
    res.status(200).json({ success: false, error: error.message });
  }
});

// CRM Externo → Marketek
app.post("/webhooks/crm-externo", async (req, res) => {
  const event = req.body;

  // Filtro 1: flag de origem — se veio do Marketek, ignorar
  if (event.source === "marketek" || event.data?.source === "marketek") {
    console.log("Ignorado: contato originado do Marketek");
    return res.status(200).json({ message: "Ignorado - origem Marketek" });
  }

  const data = event.data || {};
  const email = data.email;

  if (!email) {
    return res.status(400).json({ error: "Email obrigatorio" });
  }

  // Filtro 2: deduplicacao temporal
  if (isDuplicateEvent(email, "crm-to-marketek")) {
    return res.status(200).json({ message: "Evento duplicado ignorado" });
  }

  try {
    // Buscar contato existente
    const searchUrl = new URL(`${MARKETEK_BASE_URL}/contacts/search/duplicate`);
    searchUrl.searchParams.set("locationId", LOCATION_ID);
    searchUrl.searchParams.set("email", email);

    const searchResponse = await fetch(searchUrl.toString(), {
      method: "GET",
      headers: {
        "Authorization": `Bearer ${MARKETEK_API_KEY}`,
        "Version": "2021-07-28"
      }
    });

    const searchData = await searchResponse.json();

    const nameparts = (data.name || "").split(" ", 2);

    if (searchData.contact) {
      // Atualizar
      await fetch(`${MARKETEK_BASE_URL}/contacts/${searchData.contact.id}`, {
        method: "PUT",
        headers: markitekHeaders,
        body: JSON.stringify({
          firstName: data.first_name || nameparts[0] || "",
          lastName: data.last_name || nameparts[1] || "",
          phone: data.phone,
          tags: [...(data.tags || []), "sync-crm-externo"]
        })
      });
      console.log(`CRM → Marketek: atualizado (${email})`);
    } else {
      // Criar
      await fetch(`${MARKETEK_BASE_URL}/contacts/`, {
        method: "POST",
        headers: markitekHeaders,
        body: JSON.stringify({
          locationId: LOCATION_ID,
          firstName: data.first_name || nameparts[0] || "",
          lastName: data.last_name || nameparts[1] || "",
          email: email,
          phone: data.phone,
          source: "CRM Externo",
          tags: ["sync-crm-externo"]
        })
      });
      console.log(`CRM → Marketek: criado (${email})`);
    }

    res.status(200).json({ success: true });
  } catch (error) {
    console.error("Erro CRM → Marketek:", error.message);
    res.status(200).json({ success: false, error: error.message });
  }
});

// Health check
app.get("/health", (req, res) => {
  res.status(200).json({ status: "ok", timestamp: new Date().toISOString() });
});

app.listen(3000, () => {
  console.log("Middleware bidirecional rodando na porta 3000");
});
```

### Middleware Bidirecional Completo — Python/Flask

```python
import time
from flask import Flask, request, jsonify
import requests as http_requests
import logging
from threading import Lock

app = Flask(__name__)
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

MARKETEK_BASE_URL = "https://services.leadconnectorhq.com"
MARKETEK_API_KEY = "SUA_CHAVE_API"
LOCATION_ID = "SEU_LOCATION_ID"

CRM_API_URL = "https://api.seu-crm.com"
CRM_API_TOKEN = "TOKEN_DO_CRM"

MARKETEK_HEADERS = {
    "Authorization": f"Bearer {MARKETEK_API_KEY}",
    "Version": "2021-07-28",
    "Content-Type": "application/json",
}

CRM_HEADERS = {
    "Authorization": f"Bearer {CRM_API_TOKEN}",
    "Content-Type": "application/json",
}

# Registro de eventos recentes para deduplicacao
recent_events: dict[str, float] = {}
events_lock = Lock()


def is_duplicate_event(email: str, direction: str) -> bool:
    """Verifica se o mesmo evento foi processado nos ultimos 5 segundos."""
    key = f"{email}:{direction}"
    now = time.time()

    with events_lock:
        last_time = recent_events.get(key)
        if last_time and now - last_time < 5:
            return True
        recent_events[key] = now

        # Limpar entradas antigas
        expired_keys = [k for k, v in recent_events.items() if now - v > 60]
        for k in expired_keys:
            del recent_events[k]

    return False


@app.route("/webhooks/marketek", methods=["POST"])
def handle_marketek_webhook():
    """Marketek → CRM Externo."""
    event = request.json

    # Filtro 1: tipo de evento
    if event.get("type") not in ("ContactCreate", "ContactUpdate"):
        return jsonify({"message": "Evento ignorado"}), 200

    # Filtro 2: flag de origem
    tags = event.get("tags", [])
    if "sync-crm-externo" in tags:
        logger.info("Ignorado: contato originado do CRM externo")
        return jsonify({"message": "Ignorado - origem CRM externo"}), 200

    email = event.get("email", "")

    # Filtro 3: deduplicacao temporal
    if is_duplicate_event(email, "marketek-to-crm"):
        return jsonify({"message": "Evento duplicado ignorado"}), 200

    try:
        result = http_requests.post(
            f"{CRM_API_URL}/contacts",
            headers=CRM_HEADERS,
            json={
                "name": f"{event.get('firstName', '')} {event.get('lastName', '')}",
                "email": email,
                "phone": event.get("phone"),
                "externalId": event.get("id"),
                "source": "marketek",        # Flag de origem
            },
        )

        data = result.json()
        logger.info(f"Marketek -> CRM: sincronizado ({email})")
        return jsonify({"success": True, "crmId": data.get("id")}), 200
    except Exception as e:
        logger.error(f"Erro Marketek -> CRM: {e}")
        return jsonify({"success": False, "error": str(e)}), 200


@app.route("/webhooks/crm-externo", methods=["POST"])
def handle_external_crm_webhook():
    """CRM Externo → Marketek."""
    event = request.json

    # Filtro 1: flag de origem
    source = event.get("source") or event.get("data", {}).get("source", "")
    if source == "marketek":
        logger.info("Ignorado: contato originado do Marketek")
        return jsonify({"message": "Ignorado - origem Marketek"}), 200

    data = event.get("data", {})
    email = data.get("email")

    if not email:
        return jsonify({"error": "Email obrigatorio"}), 400

    # Filtro 2: deduplicacao temporal
    if is_duplicate_event(email, "crm-to-marketek"):
        return jsonify({"message": "Evento duplicado ignorado"}), 200

    name_parts = (data.get("name") or "").split(" ", 1)

    try:
        # Buscar contato existente
        search_response = http_requests.get(
            f"{MARKETEK_BASE_URL}/contacts/search/duplicate",
            params={"locationId": LOCATION_ID, "email": email},
            headers={
                "Authorization": f"Bearer {MARKETEK_API_KEY}",
                "Version": "2021-07-28",
            },
        )

        search_data = search_response.json()

        first_name = data.get("first_name") or (name_parts[0] if name_parts else "")
        last_name = data.get("last_name") or (name_parts[1] if len(name_parts) > 1 else "")

        if search_data.get("contact"):
            # Atualizar
            contact_id = search_data["contact"]["id"]
            http_requests.put(
                f"{MARKETEK_BASE_URL}/contacts/{contact_id}",
                headers=MARKETEK_HEADERS,
                json={
                    "firstName": first_name,
                    "lastName": last_name,
                    "phone": data.get("phone", ""),
                    "tags": data.get("tags", []) + ["sync-crm-externo"],
                },
            )
            logger.info(f"CRM -> Marketek: atualizado ({email})")
        else:
            # Criar
            http_requests.post(
                f"{MARKETEK_BASE_URL}/contacts/",
                headers=MARKETEK_HEADERS,
                json={
                    "locationId": LOCATION_ID,
                    "firstName": first_name,
                    "lastName": last_name,
                    "email": email,
                    "phone": data.get("phone", ""),
                    "source": "CRM Externo",
                    "tags": ["sync-crm-externo"],
                },
            )
            logger.info(f"CRM -> Marketek: criado ({email})")

        return jsonify({"success": True}), 200
    except Exception as e:
        logger.error(f"Erro CRM -> Marketek: {e}")
        return jsonify({"success": False, "error": str(e)}), 200


@app.route("/health", methods=["GET"])
def health_check():
    """Endpoint de health check."""
    return jsonify({"status": "ok", "timestamp": time.strftime("%Y-%m-%dT%H:%M:%SZ")}), 200


if __name__ == "__main__":
    app.run(port=3000, debug=True)
```

---

## Checklist de Configuracao

### Antes de Comecar

- [ ] Chave de API Marketek com permissoes de contatos e webhooks
- [ ] Servidor acessivel publicamente (ou ngrok para testes)
- [ ] Credenciais da API do CRM externo
- [ ] Definir qual sistema e a fonte principal de dados

### Configuracao dos Webhooks

- [ ] Registrar webhook no Marketek para `ContactCreate` e `ContactUpdate`
- [ ] Configurar webhook no CRM externo para eventos de contato
- [ ] Testar endpoints com payloads de exemplo

### Protecoes Anti-Loop

- [ ] Implementar flag de origem (`source` ou tag) em ambos os sistemas
- [ ] Adicionar deduplicacao temporal para eventos repetidos
- [ ] Testar criacao de contato em ambas as direcoes e confirmar que nao gera loop

### Monitoramento

- [ ] Configurar logs estruturados no middleware
- [ ] Alertas para falhas de sincronizacao
- [ ] Dashboard com metricas (contatos sincronizados por hora, erros, latencia)

---

## Boas Praticas

| Pratica | Descricao |
|---------|-----------|
| **Sempre retornar 200** | Mesmo em caso de erro interno, retorne HTTP 200 ao webhook para evitar reenvios |
| **Flag de origem** | Obrigatorio em sincronizacao bidirecional para evitar loops |
| **Deduplicacao** | Use janela temporal + chave unica (email) para ignorar eventos duplicados |
| **Fila de processamento** | Para alto volume, use fila (Redis, RabbitMQ, SQS) entre webhook e processamento |
| **Idempotencia** | Garanta que processar o mesmo evento duas vezes nao cause problemas |
| **Retry com backoff** | Se a chamada ao sistema destino falhar, reprocesse com delay exponencial |

---

## Proximos Passos

- [Buscar Contato Antes de Criar](./buscar-contato.md) — Padrao upsert detalhado
- [Onboarding de Lead](./onboarding-lead.md) — Fluxo completo apos a sincronizacao
- [Criando seu SDK/Wrapper](./sdk-wrapper.md) — Encapsular chamadas em classe reutilizavel
