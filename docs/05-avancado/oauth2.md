---
título: OAuth 2.0
última_atualização: 2026-02-09
---

# OAuth 2.0

> **Avançado — Funcionalidade para desenvolvedores de apps de marketplace**
>
> Esta seção é relevante apenas se você está construindo um aplicativo para o marketplace. Para integrações diretas com sua subconta, use a [API Key de subconta](../01-comecando/autenticacao.md).

## Quando usar OAuth 2.0

O fluxo OAuth 2.0 é necessário quando você está desenvolvendo um **aplicativo para o marketplace do Marketek**. Esse tipo de aplicativo é instalado por outros usuários da plataforma, e o OAuth 2.0 garante que cada instalação tenha permissões controladas e revogáveis.

**Use OAuth 2.0 quando:**

- Você está construindo um app que será distribuído no marketplace
- Seu app precisa acessar dados de subcontas de outros usuários (que instalarão seu app)
- Você precisa de permissões granulares por escopo

**Não use OAuth 2.0 quando:**

- Você está integrando sua própria subconta com sistemas externos — nesse caso, use a API Key de subconta
- Você está fazendo automações internas na sua agência — nesse caso, use a API Key de agência

## Fluxo OAuth 2.0: Authorization Code Grant

O Marketek utiliza o fluxo **Authorization Code Grant**, o padrão mais seguro do OAuth 2.0. O processo funciona em quatro etapas:

```
1. Seu app redireciona o usuário para a URL de autorização
2. O usuário aprova as permissões solicitadas
3. O Marketek redireciona de volta para seu app com um "authorization code"
4. Seu app troca o code por um access_token e refresh_token
```

### Diagrama do fluxo

```
Usuário          Seu App               Marketek
  |                 |                      |
  |-- Clica em ---->|                      |
  |   "Instalar"    |                      |
  |                 |--- Redireciona ----->|
  |                 |    /oauth/authorize  |
  |                 |                      |
  |<----------------|<-- Redireciona ------|
  |                 |    com ?code=xxx     |
  |                 |                      |
  |                 |--- POST /oauth/token |
  |                 |    (troca code) ---->|
  |                 |                      |
  |                 |<-- access_token -----|
  |                 |    refresh_token     |
```

## Endpoints

| Endpoint | URL | Método |
|----------|-----|--------|
| Autorização | `https://marketplace.leadconnectorhq.com/oauth/chooselocation` | GET (redirect) |
| Token | `https://services.leadconnectorhq.com/oauth/token` | POST |
| Refresh | `https://services.leadconnectorhq.com/oauth/token` | POST |

> **Nota:** As URLs acima fazem parte da infraestrutura técnica utilizada pelo Marketek.

## Escopos disponíveis

Os escopos definem quais recursos seu app pode acessar. Solicite apenas os escopos necessários para o funcionamento do seu app.

| Escopo | Descrição |
|--------|-----------|
| `contacts.readonly` | Leitura de contatos |
| `contacts.write` | Criação e edição de contatos |
| `locations.readonly` | Leitura de dados da subconta |
| `locations.write` | Edição de dados da subconta |
| `opportunities.readonly` | Leitura de oportunidades |
| `opportunities.write` | Criação e edição de oportunidades |
| `calendars.readonly` | Leitura de calendários e eventos |
| `calendars.write` | Criação e edição de eventos |
| `conversations.readonly` | Leitura de conversas |
| `conversations.write` | Envio de mensagens |
| `campaigns.readonly` | Leitura de campanhas |
| `workflows.readonly` | Leitura de workflows |
| `forms.readonly` | Leitura de formulários |
| `surveys.readonly` | Leitura de pesquisas |
| `users.readonly` | Leitura de usuários |
| `users.write` | Criação e edição de usuários |

## Exemplo: URL de autorização

Construa a URL de autorização com os parâmetros necessários e redirecione o usuário:

```
https://marketplace.leadconnectorhq.com/oauth/chooselocation
  ?response_type=code
  &redirect_uri=https://seuapp.com/callback
  &client_id=SEU_CLIENT_ID
  &scope=contacts.readonly contacts.write opportunities.readonly
```

### Parâmetros

| Parâmetro | Obrigatório | Descrição |
|-----------|-------------|-----------|
| `response_type` | Sim | Sempre `code` |
| `redirect_uri` | Sim | URL de callback registrada no seu app |
| `client_id` | Sim | ID do seu app no marketplace |
| `scope` | Sim | Escopos separados por espaço |

## Troca do authorization code por tokens

Após o usuário autorizar, ele será redirecionado para sua `redirect_uri` com um parâmetro `code`. Use esse código para obter os tokens de acesso.

### cURL

```bash
curl -X POST "https://services.leadconnectorhq.com/oauth/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=SEU_CLIENT_ID" \
  -d "client_secret=SEU_CLIENT_SECRET" \
  -d "grant_type=authorization_code" \
  -d "code=CODIGO_RECEBIDO" \
  -d "redirect_uri=https://seuapp.com/callback"
```

### JavaScript

```javascript
const response = await fetch("https://services.leadconnectorhq.com/oauth/token", {
  method: "POST",
  headers: {
    "Content-Type": "application/x-www-form-urlencoded",
  },
  body: new URLSearchParams({
    client_id: "SEU_CLIENT_ID",
    client_secret: "SEU_CLIENT_SECRET",
    grant_type: "authorization_code",
    code: "CODIGO_RECEBIDO",
    redirect_uri: "https://seuapp.com/callback",
  }),
});

const tokens = await response.json();
console.log(tokens);
// {
//   access_token: "eyJhbGciOiJSUzI1NiIs...",
//   token_type: "Bearer",
//   expires_in: 86400,
//   refresh_token: "cSaVgr-aDQEu7i4R19u...",
//   scope: "contacts.readonly contacts.write",
//   locationId: "abc123location"
// }
```

### Python

```python
import requests

response = requests.post(
    "https://services.leadconnectorhq.com/oauth/token",
    data={
        "client_id": "SEU_CLIENT_ID",
        "client_secret": "SEU_CLIENT_SECRET",
        "grant_type": "authorization_code",
        "code": "CODIGO_RECEBIDO",
        "redirect_uri": "https://seuapp.com/callback",
    },
)

tokens = response.json()
print(tokens)
# {
#   "access_token": "eyJhbGciOiJSUzI1NiIs...",
#   "token_type": "Bearer",
#   "expires_in": 86400,
#   "refresh_token": "cSaVgr-aDQEu7i4R19u...",
#   "scope": "contacts.readonly contacts.write",
#   "locationId": "abc123location"
# }
```

### Resposta de sucesso

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 86400,
  "refresh_token": "cSaVgr-aDQEu7i4R19u...",
  "scope": "contacts.readonly contacts.write",
  "locationId": "abc123location"
}
```

| Campo | Descrição |
|-------|-----------|
| `access_token` | Token de acesso para chamadas à API (válido por 24h) |
| `token_type` | Sempre `Bearer` |
| `expires_in` | Tempo de expiração em segundos (86400 = 24 horas) |
| `refresh_token` | Token para renovar o access_token |
| `scope` | Escopos concedidos pelo usuário |
| `locationId` | ID da subconta autorizada |

## Renovação do token (refresh)

O `access_token` expira após **24 horas**. Use o `refresh_token` para obter um novo par de tokens sem solicitar autorização novamente.

### cURL

```bash
curl -X POST "https://services.leadconnectorhq.com/oauth/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=SEU_CLIENT_ID" \
  -d "client_secret=SEU_CLIENT_SECRET" \
  -d "grant_type=refresh_token" \
  -d "refresh_token=SEU_REFRESH_TOKEN"
```

### JavaScript

```javascript
const response = await fetch("https://services.leadconnectorhq.com/oauth/token", {
  method: "POST",
  headers: {
    "Content-Type": "application/x-www-form-urlencoded",
  },
  body: new URLSearchParams({
    client_id: "SEU_CLIENT_ID",
    client_secret: "SEU_CLIENT_SECRET",
    grant_type: "refresh_token",
    refresh_token: "SEU_REFRESH_TOKEN",
  }),
});

const novosTokens = await response.json();
// Salve o novo access_token e refresh_token
```

### Python

```python
import requests

response = requests.post(
    "https://services.leadconnectorhq.com/oauth/token",
    data={
        "client_id": "SEU_CLIENT_ID",
        "client_secret": "SEU_CLIENT_SECRET",
        "grant_type": "refresh_token",
        "refresh_token": "SEU_REFRESH_TOKEN",
    },
)

novos_tokens = response.json()
# Salve o novo access_token e refresh_token
```

> **Importante:** Cada `refresh_token` só pode ser usado **uma vez**. Ao fazer o refresh, você recebe um novo `refresh_token` junto com o novo `access_token`. Sempre armazene o par mais recente.

## Armazenamento seguro de tokens

Os tokens OAuth são credenciais sensíveis. Siga estas práticas para armazená-los de forma segura:

### O que fazer

- **Criptografe os tokens** antes de salvar no banco de dados (use AES-256 ou similar)
- **Use variáveis de ambiente** para `client_id` e `client_secret` — nunca hardcode no código
- **Implemente rotação automática** — renove o token antes da expiração (ex: a cada 20 horas)
- **Armazene por subconta** — cada instalação do app gera um par de tokens diferente
- **Monitore falhas de refresh** — se o refresh falhar, notifique o usuário para reautorizar

### O que não fazer

- Nunca armazene tokens em localStorage ou cookies no frontend
- Nunca exponha tokens em logs, URLs ou mensagens de erro
- Nunca compartilhe o `client_secret` publicamente
- Nunca ignore erros de refresh — um refresh falho significa acesso perdido

### Exemplo de estrutura de armazenamento

```json
{
  "locationId": "abc123location",
  "access_token": "[CRIPTOGRAFADO]",
  "refresh_token": "[CRIPTOGRAFADO]",
  "expires_at": "2026-02-10T12:00:00Z",
  "scopes": ["contacts.readonly", "contacts.write"],
  "installed_at": "2026-02-09T12:00:00Z"
}
```

## Erros comuns

| Código | Erro | Causa | Solução |
|--------|------|-------|---------|
| 400 | `invalid_grant` | Code expirado ou já utilizado | Solicite nova autorização |
| 400 | `invalid_client` | `client_id` ou `client_secret` incorretos | Verifique suas credenciais |
| 400 | `invalid_scope` | Escopo solicitado não existe | Verifique a lista de escopos |
| 401 | `unauthorized` | Token expirado | Faça refresh do token |
| 403 | `access_denied` | Usuário negou a autorização | Informe o usuário |

---

**Próximo passo:** Consulte a documentação do marketplace do Marketek para registrar seu app e obter as credenciais OAuth.
