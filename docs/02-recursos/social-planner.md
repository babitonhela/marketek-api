---
título: Social Planner
última_atualização: 2026-02-09
---

# Social Planner

A API do Social Planner permite criar e agendar postagens em redes sociais conectadas à sua subconta Marketek. Gerencie publicações no Facebook, Instagram, Google Meu Negócio, LinkedIn e outras plataformas diretamente via API.

## Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/social-media-posting/` | Listar postagens |
| `POST` | `/social-media-posting/post` | Criar/agendar postagem |
| `GET` | `/social-media-posting/{postId}` | Buscar postagem por ID |
| `DELETE` | `/social-media-posting/{postId}` | Deletar postagem |
| `GET` | `/social-media-posting/oauth/{locationId}/accounts` | Listar contas sociais conectadas |

---

## Pré-requisito: Conectar Contas Sociais

> **Importante:** Antes de utilizar a API do Social Planner, você precisa conectar pelo menos uma conta de rede social à sua subconta. A conexão é feita pela interface do Marketek em **Configurações > Integrações Sociais**. A API não permite conectar novas contas -- apenas publicar nas contas já conectadas.

---

## Listar Contas Sociais Conectadas

**Endpoint:** `GET /social-media-posting/oauth/{locationId}/accounts`

Utilize este endpoint para obter os IDs das contas sociais conectadas. Esses IDs são necessários para criar postagens.

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/social-media-posting/oauth/SEU_LOCATION_ID/accounts' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const locationId = 'SEU_LOCATION_ID';
const response = await fetch(
  `https://services.leadconnectorhq.com/social-media-posting/oauth/${locationId}/accounts`,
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

location_id = 'SEU_LOCATION_ID'
url = f'https://services.leadconnectorhq.com/social-media-posting/oauth/{location_id}/accounts'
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
  "accounts": [
    {
      "id": "acc_fb_123",
      "platform": "facebook",
      "name": "Minha Empresa - Facebook",
      "avatar": "https://exemplo.com/avatar-fb.jpg",
      "active": true
    },
    {
      "id": "acc_ig_456",
      "platform": "instagram",
      "name": "minha_empresa",
      "avatar": "https://exemplo.com/avatar-ig.jpg",
      "active": true
    },
    {
      "id": "acc_gmb_789",
      "platform": "google",
      "name": "Minha Empresa - Google",
      "avatar": null,
      "active": true
    }
  ]
}
```

---

## Listar Postagens

**Endpoint:** `GET /social-media-posting/`

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/social-media-posting/?locationId=SEU_LOCATION_ID' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/social-media-posting/?${params}`,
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

url = 'https://services.leadconnectorhq.com/social-media-posting/'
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
  "posts": [
    {
      "id": "post_abc123",
      "accountIds": ["acc_fb_123", "acc_ig_456"],
      "status": "published",
      "type": "post",
      "content": "Confira nossas novidades de fevereiro!",
      "mediaUrls": ["https://storage.leadconnectorhq.com/location/SEU_LOCATION_ID/media/banner.png"],
      "publishedDate": "2026-02-08T10:00:00Z",
      "createdAt": "2026-02-07T15:00:00Z"
    },
    {
      "id": "post_def456",
      "accountIds": ["acc_fb_123"],
      "status": "scheduled",
      "type": "post",
      "content": "Promoção especial neste fim de semana!",
      "mediaUrls": [],
      "scheduledDate": "2026-02-15T12:00:00Z",
      "createdAt": "2026-02-09T09:00:00Z"
    }
  ]
}
```

---

## Criar/Agendar Postagem

**Endpoint:** `POST /social-media-posting/post`

**Parâmetros obrigatórios:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `locationId` | `string` | ID da subconta |
| `accountIds` | `array` | Lista de IDs das contas sociais onde a postagem será publicada |
| `type` | `string` | Tipo da postagem (ex: `post`, `story`, `reel`) |
| `content` | `string` | Texto da postagem |

**Parâmetros opcionais:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `mediaUrls` | `array` | Lista de URLs das mídias a incluir (imagens ou vídeos da biblioteca de mídia) |
| `scheduledDate` | `string` | Data e hora para publicação agendada (formato ISO 8601). Se não informado, a postagem é publicada imediatamente. |
| `tags` | `array` | Tags para organização interna |

### Exemplo: Publicação Imediata

#### cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/social-media-posting/post' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "locationId": "SEU_LOCATION_ID",
    "accountIds": ["acc_fb_123", "acc_ig_456"],
    "type": "post",
    "content": "Confira nossos novos produtos! Acesse o link na bio para saber mais.",
    "mediaUrls": [
      "https://storage.leadconnectorhq.com/location/SEU_LOCATION_ID/media/produto-novo.jpg"
    ]
  }'
```

#### JavaScript (fetch)

```javascript
const response = await fetch('https://services.leadconnectorhq.com/social-media-posting/post', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    locationId: 'SEU_LOCATION_ID',
    accountIds: ['acc_fb_123', 'acc_ig_456'],
    type: 'post',
    content: 'Confira nossos novos produtos! Acesse o link na bio para saber mais.',
    mediaUrls: [
      'https://storage.leadconnectorhq.com/location/SEU_LOCATION_ID/media/produto-novo.jpg'
    ]
  })
});

const data = await response.json();
console.log(data);
```

#### Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/social-media-posting/post'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'locationId': 'SEU_LOCATION_ID',
    'accountIds': ['acc_fb_123', 'acc_ig_456'],
    'type': 'post',
    'content': 'Confira nossos novos produtos! Acesse o link na bio para saber mais.',
    'mediaUrls': [
        'https://storage.leadconnectorhq.com/location/SEU_LOCATION_ID/media/produto-novo.jpg'
    ]
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Exemplo: Agendar Postagem para Data Futura

Para agendar uma postagem, inclua o campo `scheduledDate` com a data e hora desejadas no formato ISO 8601.

#### cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/social-media-posting/post' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "locationId": "SEU_LOCATION_ID",
    "accountIds": ["acc_fb_123", "acc_ig_456", "acc_gmb_789"],
    "type": "post",
    "content": "Promoção especial de Carnaval! 🎉 Até 40% de desconto em todos os produtos. Válido de 28/02 a 05/03. Aproveite!",
    "mediaUrls": [
      "https://storage.leadconnectorhq.com/location/SEU_LOCATION_ID/media/promo-carnaval.jpg"
    ],
    "scheduledDate": "2026-02-28T09:00:00-03:00"
  }'
```

#### JavaScript (fetch)

```javascript
const response = await fetch('https://services.leadconnectorhq.com/social-media-posting/post', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    locationId: 'SEU_LOCATION_ID',
    accountIds: ['acc_fb_123', 'acc_ig_456', 'acc_gmb_789'],
    type: 'post',
    content: 'Promoção especial de Carnaval! Até 40% de desconto em todos os produtos. Válido de 28/02 a 05/03. Aproveite!',
    mediaUrls: [
      'https://storage.leadconnectorhq.com/location/SEU_LOCATION_ID/media/promo-carnaval.jpg'
    ],
    scheduledDate: '2026-02-28T09:00:00-03:00'
  })
});

const data = await response.json();
console.log(data);
```

#### Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/social-media-posting/post'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28',
    'Content-Type': 'application/json'
}
payload = {
    'locationId': 'SEU_LOCATION_ID',
    'accountIds': ['acc_fb_123', 'acc_ig_456', 'acc_gmb_789'],
    'type': 'post',
    'content': 'Promoção especial de Carnaval! Até 40% de desconto em todos os produtos. Válido de 28/02 a 05/03. Aproveite!',
    'mediaUrls': [
        'https://storage.leadconnectorhq.com/location/SEU_LOCATION_ID/media/promo-carnaval.jpg'
    ],
    'scheduledDate': '2026-02-28T09:00:00-03:00'
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

> **Dica sobre fuso horário:** Utilize o offset `-03:00` para o horário de Brasília (BRT). Se preferir, envie em UTC e o sistema fará a conversão: `2026-02-28T12:00:00Z` equivale a 09:00 BRT.

### Resposta de Sucesso (201 Created)

```json
{
  "post": {
    "id": "post_xyz789",
    "locationId": "SEU_LOCATION_ID",
    "accountIds": ["acc_fb_123", "acc_ig_456", "acc_gmb_789"],
    "type": "post",
    "status": "scheduled",
    "content": "Promoção especial de Carnaval! Até 40% de desconto em todos os produtos. Válido de 28/02 a 05/03. Aproveite!",
    "mediaUrls": [
      "https://storage.leadconnectorhq.com/location/SEU_LOCATION_ID/media/promo-carnaval.jpg"
    ],
    "scheduledDate": "2026-02-28T12:00:00Z",
    "createdAt": "2026-02-09T14:30:00Z"
  }
}
```

---

## Buscar Postagem por ID

**Endpoint:** `GET /social-media-posting/{postId}`

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/social-media-posting/post_xyz789' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const postId = 'post_xyz789';
const response = await fetch(
  `https://services.leadconnectorhq.com/social-media-posting/${postId}`,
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

post_id = 'post_xyz789'
url = f'https://services.leadconnectorhq.com/social-media-posting/{post_id}'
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
  "post": {
    "id": "post_xyz789",
    "locationId": "SEU_LOCATION_ID",
    "accountIds": ["acc_fb_123", "acc_ig_456", "acc_gmb_789"],
    "type": "post",
    "status": "scheduled",
    "content": "Promoção especial de Carnaval! Até 40% de desconto em todos os produtos. Válido de 28/02 a 05/03. Aproveite!",
    "mediaUrls": [
      "https://storage.leadconnectorhq.com/location/SEU_LOCATION_ID/media/promo-carnaval.jpg"
    ],
    "scheduledDate": "2026-02-28T12:00:00Z",
    "createdAt": "2026-02-09T14:30:00Z"
  }
}
```

---

## Deletar Postagem

**Endpoint:** `DELETE /social-media-posting/{postId}`

> **Nota:** Postagens já publicadas nas redes sociais não serão removidas das plataformas. Esta ação remove apenas o registro da postagem no Marketek. Postagens agendadas que ainda não foram publicadas serão canceladas.

### Exemplo: cURL

```bash
curl -X DELETE 'https://services.leadconnectorhq.com/social-media-posting/post_xyz789' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const postId = 'post_xyz789';
const response = await fetch(
  `https://services.leadconnectorhq.com/social-media-posting/${postId}`,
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

post_id = 'post_xyz789'
url = f'https://services.leadconnectorhq.com/social-media-posting/{post_id}'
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
  "message": "Post deleted successfully"
}
```

---

## Status das Postagens

As postagens podem ter os seguintes status:

| Status | Descrição |
|--------|-----------|
| `scheduled` | Postagem agendada, aguardando a data de publicação |
| `published` | Postagem publicada com sucesso nas redes sociais |
| `failed` | Falha na publicação (ex: token expirado, conta desconectada) |
| `in_review` | Postagem em revisão pela plataforma social |

---

## Casos de uso comuns

- **Agendamento em massa:** Crie um calendário de postagens programando conteúdo para o mês inteiro via API.
- **Integração com ferramentas de conteúdo:** Conecte seu CMS ou ferramenta de design (como Canva) para publicar automaticamente após a aprovação do conteúdo.
- **Postagens multi-plataforma:** Envie o mesmo conteúdo para Facebook, Instagram e Google Meu Negócio em uma única chamada, utilizando múltiplos `accountIds`.
- **Monitoramento de status:** Consulte periodicamente o status das postagens agendadas para identificar falhas e reenviar quando necessário.
- **Automação sazonal:** Programe postagens para datas comemorativas (Carnaval, Black Friday, Natal) com antecedência.
