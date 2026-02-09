---
título: "Buscar Contato Antes de Criar"
última_atualização: 2026-02-09
---

# Buscar Contato Antes de Criar

Caso de uso critico: antes de criar um contato, verificar se ele ja existe para evitar duplicatas. Este guia apresenta o padrao **upsert** (update or insert) — buscar, atualizar se existir, criar se nao existir — com funcoes reutilizaveis em tres linguagens.

---

## Por Que Isso e Importante?

Criar contatos duplicados gera diversos problemas:

- **Comunicacoes duplicadas** — o lead recebe a mesma mensagem varias vezes
- **Metricas incorretas** — relatorios com numeros inflados
- **Experiencia ruim** — o lead percebe desorganizacao
- **Custo desnecessario** — workflows e automacoes disparados em dobro

O padrao upsert resolve tudo isso com uma verificacao simples antes da criacao.

---

## Fluxo do Upsert

```
Dados do lead chegam
       │
       ▼
Buscar por email (GET /contacts/search/duplicate)
       │
       ├── Encontrou contato?
       │       │
       │       ├── SIM → Atualizar (PUT /contacts/{id})
       │       │
       │       └── NAO → Criar (POST /contacts/)
       │
       ▼
  Retornar contato (criado ou atualizado)
```

---

## Passo 1 — Buscar por Email

**Endpoint:** `GET /contacts/search/duplicate`

| Parametro | Tipo | Obrigatorio | Descricao |
|-----------|------|-------------|-----------|
| `locationId` | string | Sim | ID da localizacao |
| `email` | string | Condicional | Email para busca (use `email` ou `phone`) |
| `phone` | string | Condicional | Telefone para busca (use `email` ou `phone`) |

### cURL

```bash
curl -s -X GET \
  "https://services.leadconnectorhq.com/contacts/search/duplicate?locationId=SEU_LOCATION_ID&email=lead@exemplo.com" \
  -H "Authorization: Bearer SUA_CHAVE_API" \
  -H "Version: 2021-07-28"
```

### JavaScript (fetch)

```javascript
const response = await fetch(
  "https://services.leadconnectorhq.com/contacts/search/duplicate?locationId=SEU_LOCATION_ID&email=lead@exemplo.com",
  {
    method: "GET",
    headers: {
      "Authorization": "Bearer SUA_CHAVE_API",
      "Version": "2021-07-28"
    }
  }
);

const data = await response.json();
// data.contact sera null se nao encontrar
```

### Python (requests)

```python
import requests

response = requests.get(
    "https://services.leadconnectorhq.com/contacts/search/duplicate",
    params={"locationId": "SEU_LOCATION_ID", "email": "lead@exemplo.com"},
    headers={
        "Authorization": "Bearer SUA_CHAVE_API",
        "Version": "2021-07-28"
    }
)

data = response.json()
# data["contact"] sera None se nao encontrar
```

**Resposta — contato encontrado:**

```json
{
  "contact": {
    "id": "abc123def456",
    "locationId": "SEU_LOCATION_ID",
    "firstName": "Joao",
    "lastName": "Silva",
    "email": "lead@exemplo.com",
    "phone": "+5511999990000",
    "tags": ["cliente"]
  }
}
```

**Resposta — contato nao encontrado:**

```json
{
  "contact": null
}
```

---

## Passo 2 — Atualizar Contato Existente

Se o contato foi encontrado, atualize os dados que mudaram.

**Endpoint:** `PUT /contacts/{contactId}`

### cURL

```bash
curl -s -X PUT \
  "https://services.leadconnectorhq.com/contacts/abc123def456" \
  -H "Authorization: Bearer SUA_CHAVE_API" \
  -H "Version: 2021-07-28" \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Joao",
    "lastName": "Silva",
    "phone": "+5511988880000",
    "tags": ["cliente", "atualizado-api"]
  }'
```

### JavaScript (fetch)

```javascript
const contactId = "abc123def456";

const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/${contactId}`,
  {
    method: "PUT",
    headers: {
      "Authorization": "Bearer SUA_CHAVE_API",
      "Version": "2021-07-28",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      firstName: "Joao",
      lastName: "Silva",
      phone: "+5511988880000",
      tags: ["cliente", "atualizado-api"]
    })
  }
);

const updatedContact = await response.json();
```

### Python (requests)

```python
contact_id = "abc123def456"

response = requests.put(
    f"https://services.leadconnectorhq.com/contacts/{contact_id}",
    headers={
        "Authorization": "Bearer SUA_CHAVE_API",
        "Version": "2021-07-28",
        "Content-Type": "application/json"
    },
    json={
        "firstName": "Joao",
        "lastName": "Silva",
        "phone": "+5511988880000",
        "tags": ["cliente", "atualizado-api"]
    }
)

updated_contact = response.json()
```

---

## Passo 3 — Criar Contato Novo

Se o contato nao foi encontrado, crie um novo.

**Endpoint:** `POST /contacts/`

### cURL

```bash
curl -s -X POST \
  "https://services.leadconnectorhq.com/contacts/" \
  -H "Authorization: Bearer SUA_CHAVE_API" \
  -H "Version: 2021-07-28" \
  -H "Content-Type: application/json" \
  -d '{
    "locationId": "SEU_LOCATION_ID",
    "firstName": "Joao",
    "lastName": "Silva",
    "email": "lead@exemplo.com",
    "phone": "+5511999990000",
    "source": "API - Upsert"
  }'
```

### JavaScript (fetch)

```javascript
const response = await fetch("https://services.leadconnectorhq.com/contacts/", {
  method: "POST",
  headers: {
    "Authorization": "Bearer SUA_CHAVE_API",
    "Version": "2021-07-28",
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    locationId: "SEU_LOCATION_ID",
    firstName: "Joao",
    lastName: "Silva",
    email: "lead@exemplo.com",
    phone: "+5511999990000",
    source: "API - Upsert"
  })
});

const newContact = await response.json();
```

### Python (requests)

```python
response = requests.post(
    "https://services.leadconnectorhq.com/contacts/",
    headers={
        "Authorization": "Bearer SUA_CHAVE_API",
        "Version": "2021-07-28",
        "Content-Type": "application/json"
    },
    json={
        "locationId": "SEU_LOCATION_ID",
        "firstName": "Joao",
        "lastName": "Silva",
        "email": "lead@exemplo.com",
        "phone": "+5511999990000",
        "source": "API - Upsert"
    }
)

new_contact = response.json()
```

---

## Funcao Reutilizavel de Upsert — Codigo Completo

### cURL (script Bash)

```bash
#!/bin/bash
# upsert_contato.sh — Busca, atualiza ou cria contato no Marketek
#
# Uso: ./upsert_contato.sh "Joao" "Silva" "lead@exemplo.com" "+5511999990000"

set -e

API_KEY="SUA_CHAVE_API"
LOCATION_ID="SEU_LOCATION_ID"
BASE_URL="https://services.leadconnectorhq.com"

FIRST_NAME="$1"
LAST_NAME="$2"
EMAIL="$3"
PHONE="$4"

if [ -z "$EMAIL" ]; then
  echo "Erro: uso: $0 <nome> <sobrenome> <email> [telefone]"
  exit 1
fi

AUTH_HEADERS=(
  -H "Authorization: Bearer $API_KEY"
  -H "Version: 2021-07-28"
  -H "Content-Type: application/json"
)

# Passo 1 — Buscar
echo "Buscando contato: $EMAIL"
SEARCH_RESPONSE=$(curl -s -w "\n%{http_code}" -X GET \
  "$BASE_URL/contacts/search/duplicate?locationId=$LOCATION_ID&email=$(python3 -c "import urllib.parse; print(urllib.parse.quote('$EMAIL'))")" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Version: 2021-07-28")

HTTP_CODE=$(echo "$SEARCH_RESPONSE" | tail -1)
BODY=$(echo "$SEARCH_RESPONSE" | head -n -1)

if [ "$HTTP_CODE" -ne 200 ]; then
  echo "Erro na busca (HTTP $HTTP_CODE): $BODY"
  exit 1
fi

CONTACT_ID=$(echo "$BODY" | python3 -c "
import sys, json
data = json.load(sys.stdin)
c = data.get('contact')
print(c['id'] if c else '')
" 2>/dev/null)

if [ -n "$CONTACT_ID" ]; then
  # Passo 2 — Atualizar
  echo "Contato encontrado ($CONTACT_ID). Atualizando..."
  UPDATE_RESPONSE=$(curl -s -w "\n%{http_code}" -X PUT \
    "$BASE_URL/contacts/$CONTACT_ID" \
    "${AUTH_HEADERS[@]}" \
    -d "{
      \"firstName\": \"$FIRST_NAME\",
      \"lastName\": \"$LAST_NAME\",
      \"phone\": \"$PHONE\"
    }")

  HTTP_CODE=$(echo "$UPDATE_RESPONSE" | tail -1)
  if [ "$HTTP_CODE" -ne 200 ]; then
    echo "Erro ao atualizar (HTTP $HTTP_CODE)"
    exit 1
  fi

  echo "Contato atualizado: $CONTACT_ID"
else
  # Passo 3 — Criar
  echo "Contato nao encontrado. Criando..."
  CREATE_RESPONSE=$(curl -s -w "\n%{http_code}" -X POST \
    "$BASE_URL/contacts/" \
    "${AUTH_HEADERS[@]}" \
    -d "{
      \"locationId\": \"$LOCATION_ID\",
      \"firstName\": \"$FIRST_NAME\",
      \"lastName\": \"$LAST_NAME\",
      \"email\": \"$EMAIL\",
      \"phone\": \"$PHONE\",
      \"source\": \"API - Upsert\"
    }")

  HTTP_CODE=$(echo "$CREATE_RESPONSE" | tail -1)
  BODY=$(echo "$CREATE_RESPONSE" | head -n -1)

  if [ "$HTTP_CODE" -ne 200 ] && [ "$HTTP_CODE" -ne 201 ]; then
    echo "Erro ao criar (HTTP $HTTP_CODE): $BODY"
    exit 1
  fi

  CONTACT_ID=$(echo "$BODY" | python3 -c "
import sys, json
data = json.load(sys.stdin)
print(data['contact']['id'])
")

  echo "Contato criado: $CONTACT_ID"
fi

echo "$CONTACT_ID"
```

### JavaScript (fetch)

```javascript
const BASE_URL = "https://services.leadconnectorhq.com";
const API_KEY = "SUA_CHAVE_API";
const LOCATION_ID = "SEU_LOCATION_ID";

const headers = {
  "Authorization": `Bearer ${API_KEY}`,
  "Version": "2021-07-28",
  "Content-Type": "application/json"
};

/**
 * Busca, atualiza ou cria um contato no Marketek.
 *
 * @param {Object} leadData - Dados do lead
 * @param {string} leadData.firstName - Nome
 * @param {string} leadData.lastName - Sobrenome
 * @param {string} leadData.email - Email (usado para busca de duplicata)
 * @param {string} [leadData.phone] - Telefone
 * @param {string} [leadData.source] - Origem do contato
 * @returns {Promise<{contact: Object, action: "created"|"updated"}>}
 */
async function upsertContact(leadData) {
  const { firstName, lastName, email, phone, source = "API - Upsert" } = leadData;

  if (!email) {
    throw new Error("O campo 'email' e obrigatorio para o upsert.");
  }

  // Passo 1 — Buscar duplicata
  const searchUrl = new URL(`${BASE_URL}/contacts/search/duplicate`);
  searchUrl.searchParams.set("locationId", LOCATION_ID);
  searchUrl.searchParams.set("email", email);

  const searchResponse = await fetch(searchUrl.toString(), {
    method: "GET",
    headers: {
      "Authorization": `Bearer ${API_KEY}`,
      "Version": "2021-07-28"
    }
  });

  if (!searchResponse.ok) {
    throw new Error(
      `Erro ao buscar contato [${searchResponse.status}]: ${await searchResponse.text()}`
    );
  }

  const searchData = await searchResponse.json();

  // Passo 2 — Se encontrou, atualizar
  if (searchData.contact) {
    const contactId = searchData.contact.id;
    console.log(`Contato encontrado (${contactId}). Atualizando...`);

    const updateResponse = await fetch(
      `${BASE_URL}/contacts/${contactId}`,
      {
        method: "PUT",
        headers,
        body: JSON.stringify({ firstName, lastName, phone })
      }
    );

    if (!updateResponse.ok) {
      throw new Error(
        `Erro ao atualizar contato [${updateResponse.status}]: ${await updateResponse.text()}`
      );
    }

    const updatedData = await updateResponse.json();
    console.log(`Contato atualizado: ${contactId}`);
    return { contact: updatedData.contact, action: "updated" };
  }

  // Passo 3 — Se nao encontrou, criar
  console.log("Contato nao encontrado. Criando...");

  const createResponse = await fetch(`${BASE_URL}/contacts/`, {
    method: "POST",
    headers,
    body: JSON.stringify({
      locationId: LOCATION_ID,
      firstName,
      lastName,
      email,
      phone,
      source
    })
  });

  if (!createResponse.ok) {
    throw new Error(
      `Erro ao criar contato [${createResponse.status}]: ${await createResponse.text()}`
    );
  }

  const createdData = await createResponse.json();
  console.log(`Contato criado: ${createdData.contact.id}`);
  return { contact: createdData.contact, action: "created" };
}

// --- Exemplo de uso ---

async function main() {
  try {
    const resultado = await upsertContact({
      firstName: "Joao",
      lastName: "Silva",
      email: "lead@exemplo.com",
      phone: "+5511999990000"
    });

    console.log(`Acao realizada: ${resultado.action}`);
    console.log(`ID do contato: ${resultado.contact.id}`);
  } catch (error) {
    console.error("Erro no upsert:", error.message);
  }
}

main();
```

### Python (requests)

```python
import requests
from typing import Optional
from dataclasses import dataclass

BASE_URL = "https://services.leadconnectorhq.com"
API_KEY = "SUA_CHAVE_API"
LOCATION_ID = "SEU_LOCATION_ID"

HEADERS = {
    "Authorization": f"Bearer {API_KEY}",
    "Version": "2021-07-28",
    "Content-Type": "application/json",
}


class UpsertError(Exception):
    """Erro durante a operacao de upsert."""
    pass


@dataclass
class UpsertResult:
    """Resultado da operacao de upsert."""
    contact: dict
    action: str  # "created" ou "updated"


def upsert_contact(
    first_name: str,
    last_name: str,
    email: str,
    phone: Optional[str] = None,
    source: str = "API - Upsert",
) -> UpsertResult:
    """
    Busca, atualiza ou cria um contato no Marketek.

    Parametros:
        first_name: Nome do contato
        last_name: Sobrenome do contato
        email: Email (usado como chave de busca)
        phone: Telefone (opcional)
        source: Origem do contato (padrao: "API - Upsert")

    Retorna:
        UpsertResult com o contato e a acao realizada ("created" ou "updated")

    Levanta:
        UpsertError: se qualquer chamada a API falhar
    """
    if not email:
        raise UpsertError("O campo 'email' e obrigatorio para o upsert.")

    # Passo 1 — Buscar duplicata
    search_response = requests.get(
        f"{BASE_URL}/contacts/search/duplicate",
        params={"locationId": LOCATION_ID, "email": email},
        headers={
            "Authorization": f"Bearer {API_KEY}",
            "Version": "2021-07-28",
        },
    )

    if not search_response.ok:
        raise UpsertError(
            f"Erro ao buscar contato [{search_response.status_code}]: {search_response.text}"
        )

    search_data = search_response.json()

    # Passo 2 — Se encontrou, atualizar
    if search_data.get("contact"):
        contact_id = search_data["contact"]["id"]
        print(f"Contato encontrado ({contact_id}). Atualizando...")

        update_payload = {
            "firstName": first_name,
            "lastName": last_name,
        }
        if phone:
            update_payload["phone"] = phone

        update_response = requests.put(
            f"{BASE_URL}/contacts/{contact_id}",
            headers=HEADERS,
            json=update_payload,
        )

        if not update_response.ok:
            raise UpsertError(
                f"Erro ao atualizar contato [{update_response.status_code}]: {update_response.text}"
            )

        updated_data = update_response.json()
        print(f"Contato atualizado: {contact_id}")
        return UpsertResult(contact=updated_data["contact"], action="updated")

    # Passo 3 — Se nao encontrou, criar
    print("Contato nao encontrado. Criando...")

    create_payload = {
        "locationId": LOCATION_ID,
        "firstName": first_name,
        "lastName": last_name,
        "email": email,
        "source": source,
    }
    if phone:
        create_payload["phone"] = phone

    create_response = requests.post(
        f"{BASE_URL}/contacts/",
        headers=HEADERS,
        json=create_payload,
    )

    if not create_response.ok:
        raise UpsertError(
            f"Erro ao criar contato [{create_response.status_code}]: {create_response.text}"
        )

    created_data = create_response.json()
    contact_id = created_data["contact"]["id"]
    print(f"Contato criado: {contact_id}")
    return UpsertResult(contact=created_data["contact"], action="created")


# --- Exemplo de uso ---

if __name__ == "__main__":
    try:
        resultado = upsert_contact(
            first_name="Joao",
            last_name="Silva",
            email="lead@exemplo.com",
            phone="+5511999990000",
        )

        print(f"Acao realizada: {resultado.action}")
        print(f"ID do contato: {resultado.contact['id']}")
    except UpsertError as e:
        print(f"Erro no upsert: {e}")
```

---

## Busca por Telefone

Voce tambem pode buscar por telefone em vez de email. Basta substituir o parametro `email` por `phone`:

### cURL

```bash
curl -s -X GET \
  "https://services.leadconnectorhq.com/contacts/search/duplicate?locationId=SEU_LOCATION_ID&phone=%2B5511999990000" \
  -H "Authorization: Bearer SUA_CHAVE_API" \
  -H "Version: 2021-07-28"
```

### JavaScript (fetch)

```javascript
const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/search/duplicate?locationId=SEU_LOCATION_ID&phone=${encodeURIComponent("+5511999990000")}`,
  {
    method: "GET",
    headers: {
      "Authorization": "Bearer SUA_CHAVE_API",
      "Version": "2021-07-28"
    }
  }
);

const data = await response.json();
```

### Python (requests)

```python
response = requests.get(
    "https://services.leadconnectorhq.com/contacts/search/duplicate",
    params={"locationId": "SEU_LOCATION_ID", "phone": "+5511999990000"},
    headers={
        "Authorization": "Bearer SUA_CHAVE_API",
        "Version": "2021-07-28"
    }
)

data = response.json()
```

> **Dica:** O telefone deve estar no formato E.164 (exemplo: `+5511999990000`). Lembre-se de fazer URL encoding do `+` como `%2B` ao usar em query strings.

---

## Processamento em Lote

Quando voce tem muitos leads para processar de uma vez, use a funcao de upsert dentro de um loop com controle de rate limit.

### JavaScript (fetch)

```javascript
async function upsertBatch(leads, delayMs = 500) {
  const results = [];

  for (const lead of leads) {
    try {
      const result = await upsertContact(lead);
      results.push({ email: lead.email, ...result });
    } catch (error) {
      results.push({ email: lead.email, error: error.message });
    }

    // Aguardar entre requisicoes para respeitar rate limits
    await new Promise((resolve) => setTimeout(resolve, delayMs));
  }

  return results;
}

// Uso
const leads = [
  { firstName: "Joao", lastName: "Silva", email: "joao@exemplo.com", phone: "+5511999990001" },
  { firstName: "Maria", lastName: "Santos", email: "maria@exemplo.com", phone: "+5511999990002" },
  { firstName: "Pedro", lastName: "Oliveira", email: "pedro@exemplo.com", phone: "+5511999990003" },
];

const resultados = await upsertBatch(leads);
console.log("Resultados:", JSON.stringify(resultados, null, 2));
```

### Python (requests)

```python
import time
from typing import List

def upsert_batch(leads: List[dict], delay_seconds: float = 0.5) -> List[dict]:
    """Processa uma lista de leads com upsert, respeitando rate limits."""
    results = []

    for lead in leads:
        try:
            result = upsert_contact(**lead)
            results.append({
                "email": lead["email"],
                "action": result.action,
                "contact_id": result.contact["id"],
            })
        except UpsertError as e:
            results.append({
                "email": lead["email"],
                "error": str(e),
            })

        time.sleep(delay_seconds)

    return results


# Uso
leads = [
    {"first_name": "Joao", "last_name": "Silva", "email": "joao@exemplo.com", "phone": "+5511999990001"},
    {"first_name": "Maria", "last_name": "Santos", "email": "maria@exemplo.com", "phone": "+5511999990002"},
    {"first_name": "Pedro", "last_name": "Oliveira", "email": "pedro@exemplo.com", "phone": "+5511999990003"},
]

resultados = upsert_batch(leads)
for r in resultados:
    print(r)
```

---

## Erros Comuns

| Codigo | Causa | Solucao |
|--------|-------|---------|
| `400` | `locationId` ausente na busca | Sempre inclua `locationId` como parametro |
| `400` | Nem `email` nem `phone` informados | Informe pelo menos um dos dois na busca |
| `401` | Chave de API invalida | Verifique a chave no painel Marketek |
| `422` | Email em formato invalido | Valide o formato antes de enviar |
| `429` | Muitas requisicoes | Adicione delay entre chamadas (recomendado: 500ms) |

---

## Proximos Passos

- [Onboarding de Lead](./onboarding-lead.md) — Fluxo completo apos criar o contato
- [Sincronizar CRM Externo](./sincronizar-crm.md) — Usar o upsert em integracao bidirecional
- [Criando seu SDK/Wrapper](./sdk-wrapper.md) — Encapsular o upsert em uma classe
