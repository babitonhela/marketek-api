---
título: Snapshots
última_atualização: 2026-02-09
---

# Snapshots

> **Avançado — Funcionalidade exclusiva de agência**
>
> Snapshots são templates completos de subconta que permitem replicar configurações. Este recurso requer uma API Key de agência e não está disponível para usuários de subconta.

## O que são Snapshots

Snapshots são **templates completos de configuração** que capturam o estado de uma subconta — incluindo funis, workflows, calendários, formulários, pipelines e outras configurações. Funcionam como "fotografias" de uma subconta que podem ser aplicadas a outras subcontas.

Pense em Snapshots como modelos reutilizáveis: você configura uma subconta da maneira ideal e salva um Snapshot que pode ser replicado quantas vezes forem necessárias.

## Para que servem

| Caso de uso | Descrição |
|-------------|-----------|
| **Onboarding de clientes** | Aplique uma configuração padrão a cada nova subconta criada |
| **Templates por nicho** | Mantenha Snapshots diferentes para cada vertical (ex: imobiliárias, clínicas, restaurantes) |
| **Padronização** | Garanta que todas as subcontas da sua agência sigam a mesma estrutura |
| **Backup de configuração** | Salve o estado atual de uma subconta antes de fazer alterações |

## Autenticação

Todos os endpoints de Snapshots requerem uma **API Key de agência** no header `Authorization`.

```
Authorization: Bearer SUA_API_KEY_DE_AGENCIA
```

> **Atenção:** API Keys de subconta **não** têm acesso a esses endpoints. Consulte a [documentação de autenticação](../01-comecando/autenticacao.md) para entender a diferença entre os tipos de chave.

## Endpoints da API de Snapshots

### Listar Snapshots

Retorna todos os Snapshots disponíveis na sua agência.

**Endpoint:**

```
GET https://services.leadconnectorhq.com/snapshots/
```

**Headers obrigatórios:**

| Header | Valor |
|--------|-------|
| `Authorization` | `Bearer SUA_API_KEY_DE_AGENCIA` |
| `Version` | `2021-07-28` |

**cURL:**

```bash
curl -X GET "https://services.leadconnectorhq.com/snapshots/" \
  -H "Authorization: Bearer SUA_API_KEY_DE_AGENCIA" \
  -H "Version: 2021-07-28"
```

**Resposta de sucesso (200):**

```json
{
  "snapshots": [
    {
      "id": "snap_abc123",
      "name": "Template Imobiliária",
      "type": "agency",
      "createdAt": "2026-01-15T10:30:00Z",
      "updatedAt": "2026-01-20T14:00:00Z"
    },
    {
      "id": "snap_def456",
      "name": "Template Clínica",
      "type": "agency",
      "createdAt": "2026-01-18T09:00:00Z",
      "updatedAt": "2026-01-18T09:00:00Z"
    }
  ]
}
```

---

### Obter Snapshot por ID

Retorna os detalhes de um Snapshot específico.

**Endpoint:**

```
GET https://services.leadconnectorhq.com/snapshots/{snapshotId}
```

**Parâmetros de rota:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `snapshotId` | string | ID do Snapshot |

**cURL:**

```bash
curl -X GET "https://services.leadconnectorhq.com/snapshots/snap_abc123" \
  -H "Authorization: Bearer SUA_API_KEY_DE_AGENCIA" \
  -H "Version: 2021-07-28"
```

**Resposta de sucesso (200):**

```json
{
  "snapshot": {
    "id": "snap_abc123",
    "name": "Template Imobiliária",
    "type": "agency",
    "createdAt": "2026-01-15T10:30:00Z",
    "updatedAt": "2026-01-20T14:00:00Z"
  }
}
```

---

### Criar Snapshot

Cria um novo Snapshot a partir do estado atual de uma subconta.

**Endpoint:**

```
POST https://services.leadconnectorhq.com/snapshots/
```

**Headers obrigatórios:**

| Header | Valor |
|--------|-------|
| `Authorization` | `Bearer SUA_API_KEY_DE_AGENCIA` |
| `Version` | `2021-07-28` |
| `Content-Type` | `application/json` |

**Body:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `locationId` | string | Sim | ID da subconta de origem |
| `name` | string | Sim | Nome do Snapshot |

**cURL:**

```bash
curl -X POST "https://services.leadconnectorhq.com/snapshots/" \
  -H "Authorization: Bearer SUA_API_KEY_DE_AGENCIA" \
  -H "Version: 2021-07-28" \
  -H "Content-Type: application/json" \
  -d '{
    "locationId": "location_abc123",
    "name": "Template Imobiliária v2"
  }'
```

**Resposta de sucesso (200):**

```json
{
  "snapshot": {
    "id": "snap_ghi789",
    "name": "Template Imobiliária v2",
    "type": "agency",
    "createdAt": "2026-02-09T12:00:00Z",
    "updatedAt": "2026-02-09T12:00:00Z"
  }
}
```

## Códigos de resposta

| Código | Descrição |
|--------|-----------|
| 200 | Sucesso |
| 400 | Requisição inválida — verifique os parâmetros |
| 401 | Não autorizado — verifique sua API Key de agência |
| 404 | Snapshot não encontrado |
| 422 | Erro de validação — verifique o body da requisição |

## Observações importantes

- Snapshots capturam **configurações**, não dados de contatos ou conversas
- O processo de criação de Snapshot pode levar alguns minutos para subcontas com muitas configurações
- Snapshots são recursos da **agência** — eles ficam disponíveis para todas as subcontas da agência
- A aplicação de um Snapshot a uma subconta é feita pela interface do Marketek, não pela API

---

**Consulte também:** Para gerenciamento completo de subcontas via API, veja a documentação de agência do Marketek.
