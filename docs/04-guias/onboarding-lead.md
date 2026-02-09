---
título: "Onboarding de Lead — Guia Prático"
última_atualização: 2026-02-09
---

# Onboarding de Lead — Guia Prático

Guia passo a passo mostrando como automatizar o onboarding de um novo lead usando a API Marketek. Ao final, você terá um fluxo completo que verifica duplicatas, cria o contato, aplica tags, registra notas, matricula em um workflow de boas-vindas e cria uma oportunidade no pipeline.

---

## Visão Geral do Fluxo

```
Lead chega
  │
  ▼
1. Buscar duplicata (GET /contacts/search/duplicate)
  │
  ├─ Encontrou → usar ID existente
  │
  └─ Não encontrou → 2. Criar contato (POST /contacts/)
                          │
                          ▼
                     3. Adicionar tags (POST /contacts/{id}/tags)
                          │
                          ▼
                     4. Criar nota de registro (POST /contacts/{id}/notes)
                          │
                          ▼
                     5. Matricular em workflow (POST /workflows/{id}/enroll)
                          │
                          ▼
                     6. Criar oportunidade (POST /opportunities/)
```

---

## Pré-requisitos

- Chave de API válida com permissões de leitura e escrita em contatos, workflows e oportunidades
- `locationId` da sua conta
- ID do workflow de boas-vindas configurado previamente
- ID do pipeline e do estágio onde a oportunidade será criada

---

## Passo 1 — Buscar se o Contato Já Existe

Antes de criar qualquer contato, verifique se ele já existe para evitar duplicatas.

**Endpoint:** `GET /contacts/search/duplicate`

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
```

**Resposta esperada (contato encontrado):**

```json
{
  "contact": {
    "id": "abc123",
    "email": "lead@exemplo.com",
    "firstName": "João",
    "lastName": "Silva"
  }
}
```

**Resposta esperada (contato não encontrado):**

```json
{
  "contact": null
}
```

---

## Passo 2 — Criar Contato (se não existir)

Se o passo anterior retornou `contact: null`, crie o contato.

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
    "firstName": "João",
    "lastName": "Silva",
    "email": "lead@exemplo.com",
    "phone": "+5511999990000",
    "source": "API - Onboarding"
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
    firstName: "João",
    lastName: "Silva",
    email: "lead@exemplo.com",
    phone: "+5511999990000",
    source: "API - Onboarding"
  })
});

const data = await response.json();
const contactId = data.contact.id;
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
        "firstName": "João",
        "lastName": "Silva",
        "email": "lead@exemplo.com",
        "phone": "+5511999990000",
        "source": "API - Onboarding"
    }
)

data = response.json()
contact_id = data["contact"]["id"]
```

**Resposta esperada:**

```json
{
  "contact": {
    "id": "novo_id_123",
    "firstName": "João",
    "lastName": "Silva",
    "email": "lead@exemplo.com"
  }
}
```

---

## Passo 3 — Adicionar Tags

Aplique tags ao contato para segmentação e automações futuras.

**Endpoint:** `POST /contacts/{contactId}/tags`

### cURL

```bash
curl -s -X POST \
  "https://services.leadconnectorhq.com/contacts/CONTACT_ID/tags" \
  -H "Authorization: Bearer SUA_CHAVE_API" \
  -H "Version: 2021-07-28" \
  -H "Content-Type: application/json" \
  -d '{
    "tags": ["novo-lead", "onboarding", "canal-api"]
  }'
```

### JavaScript (fetch)

```javascript
const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/${contactId}/tags`,
  {
    method: "POST",
    headers: {
      "Authorization": "Bearer SUA_CHAVE_API",
      "Version": "2021-07-28",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      tags: ["novo-lead", "onboarding", "canal-api"]
    })
  }
);

const tagsData = await response.json();
```

### Python (requests)

```python
response = requests.post(
    f"https://services.leadconnectorhq.com/contacts/{contact_id}/tags",
    headers={
        "Authorization": "Bearer SUA_CHAVE_API",
        "Version": "2021-07-28",
        "Content-Type": "application/json"
    },
    json={
        "tags": ["novo-lead", "onboarding", "canal-api"]
    }
)

tags_data = response.json()
```

**Resposta esperada:**

```json
{
  "tags": ["novo-lead", "onboarding", "canal-api"]
}
```

---

## Passo 4 — Criar Nota de Registro

Registre uma nota no contato com informações sobre a origem e contexto do lead.

**Endpoint:** `POST /contacts/{contactId}/notes`

### cURL

```bash
curl -s -X POST \
  "https://services.leadconnectorhq.com/contacts/CONTACT_ID/notes" \
  -H "Authorization: Bearer SUA_CHAVE_API" \
  -H "Version: 2021-07-28" \
  -H "Content-Type: application/json" \
  -d '{
    "body": "Lead criado via API de onboarding automático. Origem: formulário do site. Data de entrada: 2026-02-09."
  }'
```

### JavaScript (fetch)

```javascript
const response = await fetch(
  `https://services.leadconnectorhq.com/contacts/${contactId}/notes`,
  {
    method: "POST",
    headers: {
      "Authorization": "Bearer SUA_CHAVE_API",
      "Version": "2021-07-28",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      body: "Lead criado via API de onboarding automático. Origem: formulário do site. Data de entrada: 2026-02-09."
    })
  }
);

const noteData = await response.json();
```

### Python (requests)

```python
response = requests.post(
    f"https://services.leadconnectorhq.com/contacts/{contact_id}/notes",
    headers={
        "Authorization": "Bearer SUA_CHAVE_API",
        "Version": "2021-07-28",
        "Content-Type": "application/json"
    },
    json={
        "body": "Lead criado via API de onboarding automático. Origem: formulário do site. Data de entrada: 2026-02-09."
    }
)

note_data = response.json()
```

**Resposta esperada:**

```json
{
  "note": {
    "id": "note_abc123",
    "body": "Lead criado via API de onboarding automático. Origem: formulário do site. Data de entrada: 2026-02-09.",
    "contactId": "CONTACT_ID"
  }
}
```

---

## Passo 5 — Matricular em Workflow de Boas-Vindas

Inscreva o contato em um workflow previamente configurado para disparar a sequência de boas-vindas.

**Endpoint:** `POST /workflows/{workflowId}/enroll`

### cURL

```bash
curl -s -X POST \
  "https://services.leadconnectorhq.com/workflows/WORKFLOW_ID/enroll" \
  -H "Authorization: Bearer SUA_CHAVE_API" \
  -H "Version: 2021-07-28" \
  -H "Content-Type: application/json" \
  -d '{
    "contactId": "CONTACT_ID"
  }'
```

### JavaScript (fetch)

```javascript
const workflowId = "ID_DO_WORKFLOW_BOAS_VINDAS";

const response = await fetch(
  `https://services.leadconnectorhq.com/workflows/${workflowId}/enroll`,
  {
    method: "POST",
    headers: {
      "Authorization": "Bearer SUA_CHAVE_API",
      "Version": "2021-07-28",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      contactId: contactId
    })
  }
);

const enrollData = await response.json();
```

### Python (requests)

```python
workflow_id = "ID_DO_WORKFLOW_BOAS_VINDAS"

response = requests.post(
    f"https://services.leadconnectorhq.com/workflows/{workflow_id}/enroll",
    headers={
        "Authorization": "Bearer SUA_CHAVE_API",
        "Version": "2021-07-28",
        "Content-Type": "application/json"
    },
    json={
        "contactId": contact_id
    }
)

enroll_data = response.json()
```

---

## Passo 6 — Criar Oportunidade

Crie uma oportunidade vinculada ao contato no pipeline desejado.

**Endpoint:** `POST /opportunities/`

### cURL

```bash
curl -s -X POST \
  "https://services.leadconnectorhq.com/opportunities/" \
  -H "Authorization: Bearer SUA_CHAVE_API" \
  -H "Version: 2021-07-28" \
  -H "Content-Type: application/json" \
  -d '{
    "pipelineId": "ID_DO_PIPELINE",
    "locationId": "SEU_LOCATION_ID",
    "name": "João Silva - Novo Lead",
    "pipelineStageId": "ID_DO_ESTAGIO",
    "contactId": "CONTACT_ID",
    "status": "open",
    "monetaryValue": 5000
  }'
```

### JavaScript (fetch)

```javascript
const response = await fetch("https://services.leadconnectorhq.com/opportunities/", {
  method: "POST",
  headers: {
    "Authorization": "Bearer SUA_CHAVE_API",
    "Version": "2021-07-28",
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    pipelineId: "ID_DO_PIPELINE",
    locationId: "SEU_LOCATION_ID",
    name: "João Silva - Novo Lead",
    pipelineStageId: "ID_DO_ESTAGIO",
    contactId: contactId,
    status: "open",
    monetaryValue: 5000
  })
});

const opportunityData = await response.json();
```

### Python (requests)

```python
response = requests.post(
    "https://services.leadconnectorhq.com/opportunities/",
    headers={
        "Authorization": "Bearer SUA_CHAVE_API",
        "Version": "2021-07-28",
        "Content-Type": "application/json"
    },
    json={
        "pipelineId": "ID_DO_PIPELINE",
        "locationId": "SEU_LOCATION_ID",
        "name": "João Silva - Novo Lead",
        "pipelineStageId": "ID_DO_ESTAGIO",
        "contactId": contact_id,
        "status": "open",
        "monetaryValue": 5000
    }
)

opportunity_data = response.json()
```

**Resposta esperada:**

```json
{
  "opportunity": {
    "id": "opp_xyz789",
    "name": "João Silva - Novo Lead",
    "pipelineId": "ID_DO_PIPELINE",
    "pipelineStageId": "ID_DO_ESTAGIO",
    "contactId": "CONTACT_ID",
    "status": "open",
    "monetaryValue": 5000
  }
}
```

---

## Fluxo Completo com Tratamento de Erros

Os exemplos abaixo reúnem todos os passos em um único script reutilizável com tratamento de erros robusto.

### cURL (script Bash)

```bash
#!/bin/bash
set -e

API_KEY="SUA_CHAVE_API"
LOCATION_ID="SEU_LOCATION_ID"
BASE_URL="https://services.leadconnectorhq.com"
WORKFLOW_ID="ID_DO_WORKFLOW_BOAS_VINDAS"
PIPELINE_ID="ID_DO_PIPELINE"
STAGE_ID="ID_DO_ESTAGIO"

LEAD_EMAIL="lead@exemplo.com"
LEAD_FIRST_NAME="João"
LEAD_LAST_NAME="Silva"
LEAD_PHONE="+5511999990000"

HEADERS=(
  -H "Authorization: Bearer $API_KEY"
  -H "Version: 2021-07-28"
  -H "Content-Type: application/json"
)

echo "=== Passo 1: Buscando contato duplicado ==="
SEARCH_RESPONSE=$(curl -s -w "\n%{http_code}" -X GET \
  "$BASE_URL/contacts/search/duplicate?locationId=$LOCATION_ID&email=$LEAD_EMAIL" \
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
contact = data.get('contact')
print(contact['id'] if contact else '')
")

if [ -n "$CONTACT_ID" ]; then
  echo "Contato já existe: $CONTACT_ID"
else
  echo "=== Passo 2: Criando contato ==="
  CREATE_RESPONSE=$(curl -s -w "\n%{http_code}" -X POST \
    "$BASE_URL/contacts/" \
    "${HEADERS[@]}" \
    -d "{
      \"locationId\": \"$LOCATION_ID\",
      \"firstName\": \"$LEAD_FIRST_NAME\",
      \"lastName\": \"$LEAD_LAST_NAME\",
      \"email\": \"$LEAD_EMAIL\",
      \"phone\": \"$LEAD_PHONE\",
      \"source\": \"API - Onboarding\"
    }")

  HTTP_CODE=$(echo "$CREATE_RESPONSE" | tail -1)
  BODY=$(echo "$CREATE_RESPONSE" | head -n -1)

  if [ "$HTTP_CODE" -ne 200 ] && [ "$HTTP_CODE" -ne 201 ]; then
    echo "Erro ao criar contato (HTTP $HTTP_CODE): $BODY"
    exit 1
  fi

  CONTACT_ID=$(echo "$BODY" | python3 -c "
import sys, json
data = json.load(sys.stdin)
print(data['contact']['id'])
")
  echo "Contato criado: $CONTACT_ID"
fi

echo "=== Passo 3: Adicionando tags ==="
curl -s -X POST "$BASE_URL/contacts/$CONTACT_ID/tags" \
  "${HEADERS[@]}" \
  -d '{"tags": ["novo-lead", "onboarding", "canal-api"]}' > /dev/null

echo "Tags adicionadas."

echo "=== Passo 4: Criando nota ==="
curl -s -X POST "$BASE_URL/contacts/$CONTACT_ID/notes" \
  "${HEADERS[@]}" \
  -d "{\"body\": \"Lead onboarded via API. Email: $LEAD_EMAIL. Data: $(date +%Y-%m-%d).\"}" > /dev/null

echo "Nota criada."

echo "=== Passo 5: Matriculando em workflow ==="
curl -s -X POST "$BASE_URL/workflows/$WORKFLOW_ID/enroll" \
  "${HEADERS[@]}" \
  -d "{\"contactId\": \"$CONTACT_ID\"}" > /dev/null

echo "Matriculado no workflow."

echo "=== Passo 6: Criando oportunidade ==="
curl -s -X POST "$BASE_URL/opportunities/" \
  "${HEADERS[@]}" \
  -d "{
    \"pipelineId\": \"$PIPELINE_ID\",
    \"locationId\": \"$LOCATION_ID\",
    \"name\": \"$LEAD_FIRST_NAME $LEAD_LAST_NAME - Novo Lead\",
    \"pipelineStageId\": \"$STAGE_ID\",
    \"contactId\": \"$CONTACT_ID\",
    \"status\": \"open\",
    \"monetaryValue\": 5000
  }" > /dev/null

echo "Oportunidade criada."
echo "=== Onboarding concluído para $CONTACT_ID ==="
```

### JavaScript (fetch)

```javascript
const BASE_URL = "https://services.leadconnectorhq.com";
const API_KEY = "SUA_CHAVE_API";
const LOCATION_ID = "SEU_LOCATION_ID";
const WORKFLOW_ID = "ID_DO_WORKFLOW_BOAS_VINDAS";
const PIPELINE_ID = "ID_DO_PIPELINE";
const STAGE_ID = "ID_DO_ESTAGIO";

const headers = {
  "Authorization": `Bearer ${API_KEY}`,
  "Version": "2021-07-28",
  "Content-Type": "application/json"
};

async function apiRequest(method, path, body = null) {
  const options = { method, headers };
  if (body) {
    options.body = JSON.stringify(body);
  }

  const response = await fetch(`${BASE_URL}${path}`, options);

  if (!response.ok) {
    const errorBody = await response.text();
    throw new Error(
      `Erro na API [${response.status}] ${method} ${path}: ${errorBody}`
    );
  }

  return response.json();
}

async function onboardLead(leadData) {
  const {
    firstName,
    lastName,
    email,
    phone,
    source = "API - Onboarding"
  } = leadData;

  console.log("Passo 1: Buscando contato duplicado...");
  let contactId;

  try {
    const searchResult = await apiRequest(
      "GET",
      `/contacts/search/duplicate?locationId=${LOCATION_ID}&email=${encodeURIComponent(email)}`
    );

    if (searchResult.contact) {
      contactId = searchResult.contact.id;
      console.log(`Contato existente encontrado: ${contactId}`);
    }
  } catch (error) {
    console.error("Erro ao buscar duplicata:", error.message);
    throw error;
  }

  if (!contactId) {
    console.log("Passo 2: Criando contato...");
    try {
      const createResult = await apiRequest("POST", "/contacts/", {
        locationId: LOCATION_ID,
        firstName,
        lastName,
        email,
        phone,
        source
      });
      contactId = createResult.contact.id;
      console.log(`Contato criado: ${contactId}`);
    } catch (error) {
      console.error("Erro ao criar contato:", error.message);
      throw error;
    }
  }

  console.log("Passo 3: Adicionando tags...");
  try {
    await apiRequest("POST", `/contacts/${contactId}/tags`, {
      tags: ["novo-lead", "onboarding", "canal-api"]
    });
    console.log("Tags adicionadas.");
  } catch (error) {
    console.warn("Aviso: falha ao adicionar tags:", error.message);
    // Continua o fluxo mesmo se tags falharem
  }

  console.log("Passo 4: Criando nota...");
  try {
    await apiRequest("POST", `/contacts/${contactId}/notes`, {
      body: `Lead onboarded via API. Email: ${email}. Data: ${new Date().toISOString().split("T")[0]}.`
    });
    console.log("Nota criada.");
  } catch (error) {
    console.warn("Aviso: falha ao criar nota:", error.message);
  }

  console.log("Passo 5: Matriculando em workflow...");
  try {
    await apiRequest("POST", `/workflows/${WORKFLOW_ID}/enroll`, {
      contactId
    });
    console.log("Matriculado no workflow.");
  } catch (error) {
    console.warn("Aviso: falha ao matricular no workflow:", error.message);
  }

  console.log("Passo 6: Criando oportunidade...");
  try {
    const oppResult = await apiRequest("POST", "/opportunities/", {
      pipelineId: PIPELINE_ID,
      locationId: LOCATION_ID,
      name: `${firstName} ${lastName} - Novo Lead`,
      pipelineStageId: STAGE_ID,
      contactId,
      status: "open",
      monetaryValue: 5000
    });
    console.log(`Oportunidade criada: ${oppResult.opportunity.id}`);
  } catch (error) {
    console.error("Erro ao criar oportunidade:", error.message);
    throw error;
  }

  console.log(`Onboarding concluído para contato ${contactId}`);
  return contactId;
}

// Uso
onboardLead({
  firstName: "João",
  lastName: "Silva",
  email: "lead@exemplo.com",
  phone: "+5511999990000"
})
  .then((id) => console.log("Sucesso! ID:", id))
  .catch((err) => console.error("Falha no onboarding:", err.message));
```

### Python (requests)

```python
import requests
from datetime import date

BASE_URL = "https://services.leadconnectorhq.com"
API_KEY = "SUA_CHAVE_API"
LOCATION_ID = "SEU_LOCATION_ID"
WORKFLOW_ID = "ID_DO_WORKFLOW_BOAS_VINDAS"
PIPELINE_ID = "ID_DO_PIPELINE"
STAGE_ID = "ID_DO_ESTAGIO"

HEADERS = {
    "Authorization": f"Bearer {API_KEY}",
    "Version": "2021-07-28",
    "Content-Type": "application/json",
}


class OnboardingError(Exception):
    """Erro durante o processo de onboarding."""
    pass


def api_request(method: str, path: str, json_body: dict = None, params: dict = None) -> dict:
    """Faz uma requisição à API com tratamento de erros."""
    url = f"{BASE_URL}{path}"
    response = requests.request(
        method=method,
        url=url,
        headers=HEADERS,
        json=json_body,
        params=params,
    )

    if not response.ok:
        raise OnboardingError(
            f"Erro na API [{response.status_code}] {method} {path}: {response.text}"
        )

    return response.json()


def onboard_lead(
    first_name: str,
    last_name: str,
    email: str,
    phone: str,
    source: str = "API - Onboarding",
) -> str:
    """
    Executa o fluxo completo de onboarding de um lead.

    Retorna o ID do contato criado ou encontrado.
    """
    # Passo 1: Buscar duplicata
    print("Passo 1: Buscando contato duplicado...")
    contact_id = None

    try:
        search_result = api_request(
            "GET",
            "/contacts/search/duplicate",
            params={"locationId": LOCATION_ID, "email": email},
        )
        if search_result.get("contact"):
            contact_id = search_result["contact"]["id"]
            print(f"  Contato existente encontrado: {contact_id}")
    except OnboardingError as e:
        print(f"  Erro ao buscar duplicata: {e}")
        raise

    # Passo 2: Criar contato se não existir
    if not contact_id:
        print("Passo 2: Criando contato...")
        try:
            create_result = api_request("POST", "/contacts/", json_body={
                "locationId": LOCATION_ID,
                "firstName": first_name,
                "lastName": last_name,
                "email": email,
                "phone": phone,
                "source": source,
            })
            contact_id = create_result["contact"]["id"]
            print(f"  Contato criado: {contact_id}")
        except OnboardingError as e:
            print(f"  Erro ao criar contato: {e}")
            raise

    # Passo 3: Adicionar tags
    print("Passo 3: Adicionando tags...")
    try:
        api_request("POST", f"/contacts/{contact_id}/tags", json_body={
            "tags": ["novo-lead", "onboarding", "canal-api"],
        })
        print("  Tags adicionadas.")
    except OnboardingError as e:
        print(f"  Aviso: falha ao adicionar tags: {e}")
        # Continua o fluxo

    # Passo 4: Criar nota
    print("Passo 4: Criando nota...")
    try:
        api_request("POST", f"/contacts/{contact_id}/notes", json_body={
            "body": f"Lead onboarded via API. Email: {email}. Data: {date.today().isoformat()}.",
        })
        print("  Nota criada.")
    except OnboardingError as e:
        print(f"  Aviso: falha ao criar nota: {e}")

    # Passo 5: Matricular em workflow
    print("Passo 5: Matriculando em workflow...")
    try:
        api_request("POST", f"/workflows/{WORKFLOW_ID}/enroll", json_body={
            "contactId": contact_id,
        })
        print("  Matriculado no workflow.")
    except OnboardingError as e:
        print(f"  Aviso: falha ao matricular no workflow: {e}")

    # Passo 6: Criar oportunidade
    print("Passo 6: Criando oportunidade...")
    try:
        opp_result = api_request("POST", "/opportunities/", json_body={
            "pipelineId": PIPELINE_ID,
            "locationId": LOCATION_ID,
            "name": f"{first_name} {last_name} - Novo Lead",
            "pipelineStageId": STAGE_ID,
            "contactId": contact_id,
            "status": "open",
            "monetaryValue": 5000,
        })
        print(f"  Oportunidade criada: {opp_result['opportunity']['id']}")
    except OnboardingError as e:
        print(f"  Erro ao criar oportunidade: {e}")
        raise

    print(f"Onboarding concluído para contato {contact_id}")
    return contact_id


# Uso
if __name__ == "__main__":
    try:
        resultado = onboard_lead(
            first_name="João",
            last_name="Silva",
            email="lead@exemplo.com",
            phone="+5511999990000",
        )
        print(f"Sucesso! ID do contato: {resultado}")
    except OnboardingError as e:
        print(f"Falha no onboarding: {e}")
```

---

## Boas Práticas

| Prática | Descrição |
|---------|-----------|
| **Sempre buscar antes de criar** | Evita duplicatas e mantém a base limpa |
| **Tratar erros em cada passo** | Permite que o fluxo continue mesmo se passos secundários falharem |
| **Usar `source` no contato** | Facilita rastrear a origem dos leads |
| **Registrar notas** | Cria histórico auditável das ações realizadas via API |
| **Tags padronizadas** | Use uma convenção de nomenclatura consistente para tags |

---

## Erros Comuns

| Código | Causa | Solução |
|--------|-------|---------|
| `400` | Campos obrigatórios ausentes | Verifique se `locationId`, `email` ou `phone` estão presentes |
| `401` | Chave de API inválida ou expirada | Gere uma nova chave de API |
| `409` | Contato duplicado (criação) | Use o fluxo de busca antes de criar |
| `422` | Dados inválidos (email malformado, etc.) | Valide os dados antes de enviar |
| `429` | Rate limit excedido | Implemente retry com backoff exponencial |

---

## Próximos Passos

- [Buscar Contato Antes de Criar](./buscar-contato.md) — Padrão upsert detalhado
- [Sincronizar CRM Externo](./sincronizar-crm.md) — Manter dados sincronizados em tempo real
- [Criando seu SDK/Wrapper](./sdk-wrapper.md) — Encapsular chamadas em uma classe reutilizável
