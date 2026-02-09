---
título: Perguntas Frequentes (FAQ)
última_atualização: 2026-02-09
---

# Perguntas Frequentes (FAQ)

Respostas para as dúvidas mais comuns sobre a API Marketek, voltadas para usuários de subconta.

---

## 1. Como obtenho minha API Key?

No painel da sua subconta, acesse **Configurações > Integrações > API Keys** e clique em **Criar nova chave**. Dê um nome descritivo (ex: "Integração ERP") e copie a chave gerada imediatamente -- ela não será exibida novamente.

> Veja o passo a passo completo em [Introdução](../01-comecando/index.md#como-obter-sua-api-key).

---

## 2. Qual é a URL base da API?

A URL base é:

```
https://services.leadconnectorhq.com
```

Esta é a URL da infraestrutura de serviços utilizada pela plataforma Marketek. Todas as requisições da API v2 devem usar este prefixo.

**Exemplo de URL completa:**

```
https://services.leadconnectorhq.com/contacts/?locationId=SEU_LOCATION_ID
```

---

## 3. Preciso enviar o header Version?

**Sim, sempre.** O cabeçalho `Version` é obrigatório em todas as requisições:

```
Version: 2021-07-28
```

Sem este cabeçalho, a requisição pode retornar erro ou comportamento inesperado. A versão `2021-07-28` é a versão estável atual da API v2.

---

## 4. Como evito contatos duplicados?

Use o endpoint de busca por duplicados **antes** de criar um novo contato:

```
GET /contacts/search/duplicate?locationId=SEU_LOCATION_ID&email=maria@exemplo.com
```

Se o contato já existe, a resposta retorna os dados dele. Se não existe, retorna `"contact": null` e você pode criar com segurança.

**Fluxo recomendado:**

1. Busque por email ou telefone com `GET /contacts/search/duplicate`
2. Se encontrado, atualize com `PUT /contacts/{contactId}`
3. Se não encontrado, crie com `POST /contacts/`

> Veja o guia completo em [Buscar contato antes de criar](../04-guias/buscar-contato.md).

---

## 5. Qual o limite de requisições?

O limite é de **100 requisições por minuto por subconta**. A API retorna os seguintes cabeçalhos para ajudar a monitorar seu uso:

| Cabeçalho | Descrição |
|-----------|-----------|
| `X-RateLimit-Limit` | Número máximo de requisições permitidas |
| `X-RateLimit-Remaining` | Requisições restantes na janela atual |
| `X-RateLimit-Reset` | Timestamp (Unix) de quando o limite será resetado |

> Veja detalhes em [Erros e Limites](../01-comecando/erros-e-limites.md#rate-limits-limites-de-taxa).

---

## 6. Recebi erro 429, o que fazer?

O erro `429 Too Many Requests` significa que você excedeu o limite de requisições. Implemente **retry com exponential backoff**:

1. Aguarde 2 segundos e tente novamente
2. Se falhar, aguarde 4 segundos
3. Se falhar, aguarde 8 segundos
4. Continue dobrando o tempo de espera até um máximo de tentativas

```python
import time

def requisicao_com_retry(fazer_requisicao, max_tentativas=4):
    delay = 2
    for i in range(max_tentativas):
        response = fazer_requisicao()
        if response.status_code != 429:
            return response
        print(f'Rate limit atingido. Aguardando {delay}s...')
        time.sleep(delay)
        delay *= 2
    raise Exception('Rate limit excedido após todas as tentativas')
```

**Dicas para evitar o erro 429:**

- Adicione pausas entre requisições em loops (ex: `time.sleep(0.7)` para ficar abaixo de 100/min)
- Monitore o cabeçalho `X-RateLimit-Remaining`
- Agrupe operações quando possível

> Veja exemplos completos em [Erros e Limites](../01-comecando/erros-e-limites.md#1-implemente-retry-com-exponential-backoff).

---

## 7. Como envio SMS via API?

Use o endpoint de envio de mensagens com `type: SMS`:

```bash
curl -X POST 'https://services.leadconnectorhq.com/conversations/messages' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -H 'Content-Type: application/json' \
  -d '{
    "type": "SMS",
    "contactId": "ID_DO_CONTATO",
    "message": "Olá! Sua consulta está confirmada para amanhã às 10h."
  }'
```

**Tipos de mensagem suportados:**

| Tipo | Descrição |
|------|-----------|
| `SMS` | Mensagem de texto via SMS |
| `Email` | Mensagem via email |
| `WhatsApp` | Mensagem via WhatsApp (requer integração configurada) |
| `Live_Chat` | Mensagem via chat ao vivo |

> **Importante:** O contato deve ter um número de telefone válido com código do país (ex: `+5511999999999`) para receber SMS.

---

## 8. Posso criar webhooks via API?

Webhooks são configurados diretamente no **painel da sua subconta**, na seção **Configurações > Webhooks**. Não há endpoint de API para criação de webhooks.

No painel, você pode definir:

- A URL de destino que receberá as notificações
- Os eventos que disparam o webhook (ex: contato criado, agendamento confirmado)

> Veja mais detalhes na documentação de [Webhooks](../03-webhooks/index.md).

---

## 9. Como pagino os resultados?

A API utiliza paginação baseada em cursor com os parâmetros `limit` e `startAfterId`:

| Parâmetro | Descrição |
|-----------|-----------|
| `limit` | Número de resultados por página (padrão: 20, máximo: 100) |
| `startAfterId` | ID do último item da página anterior |

**Exemplo de paginação:**

```
# Primeira página
GET /contacts/?locationId=SEU_ID&limit=20

# Segunda página (use o último ID retornado)
GET /contacts/?locationId=SEU_ID&limit=20&startAfterId=ultimo_id_da_pagina_anterior
```

A resposta inclui o campo `meta.startAfterId` e `meta.nextPageUrl` para facilitar a navegação.

> Veja o guia completo em [Paginação](../05-avancado/paginacao.md).

---

## 10. Posso usar OAuth 2.0?

OAuth 2.0 **só é necessário** se você estiver construindo um aplicativo para o marketplace da plataforma. Para integrações diretas na sua subconta, a **API Key** gerada no painel é suficiente e recomendada.

| Método | Quando usar |
|--------|-------------|
| **API Key (Bearer Token)** | Integração direta da sua subconta (recomendado) |
| **OAuth 2.0** | Apps de marketplace que acessam múltiplas contas |

> Se precisar de OAuth 2.0, veja [OAuth 2.0](../05-avancado/oauth2.md).

---

## 11. O que é locationId?

O `locationId` é o **identificador único da sua subconta**. É um código alfanumérico (ex: `abc123XYZ456`) obrigatório na maioria dos endpoints da API.

**Como encontrar:**

1. No painel do Marketek, vá em **Configurações > Geral**
2. O Location ID aparece na seção de informações da conta

**Onde usar:** Como parâmetro de query em endpoints de listagem (`GET /contacts/?locationId=...`) e no corpo de requisições de criação (`POST /contacts/`).

---

## 12. A API suporta importação em massa (bulk)?

**Não há endpoint específico de importação em massa.** Para importar múltiplos registros, use um loop com o endpoint individual, respeitando o rate limit.

**Exemplo em Python:**

```python
import requests
import time

contatos_para_importar = [
    {'email': 'maria@exemplo.com', 'firstName': 'Maria'},
    {'email': 'joao@exemplo.com', 'firstName': 'João'},
    # ... mais contatos
]

for contato in contatos_para_importar:
    contato['locationId'] = 'SEU_LOCATION_ID'
    response = requests.post(
        'https://services.leadconnectorhq.com/contacts/',
        json=contato,
        headers={
            'Authorization': 'Bearer SUA_CHAVE_API',
            'Version': '2021-07-28',
            'Content-Type': 'application/json'
        }
    )
    print(f'{contato["email"]}: {response.status_code}')
    time.sleep(0.7)  # ~85 req/min, abaixo do limite de 100/min
```

**Dicas para importações grandes:**

- Use `time.sleep(0.7)` entre requisições para ficar abaixo do rate limit
- Implemente retry para erros `429` e `5xx`
- Verifique duplicados com `GET /contacts/search/duplicate` antes de criar
- Registre erros em log para reprocessamento posterior

---

## 13. Em que formato devo enviar telefones?

Sempre use o **formato internacional com o prefixo `+`** seguido do código do país:

| Formato | Exemplo | Correto? |
|---------|---------|----------|
| Internacional com `+` | `+5511999999999` | Sim |
| Internacional sem `+` | `5511999999999` | Evitar |
| Nacional | `(11) 99999-9999` | Nao |
| Somente número | `99999-9999` | Nao |

**Formato recomendado para números brasileiros:**

```
+55 + DDD (2 dígitos) + número (8 ou 9 dígitos)
```

**Exemplos:**

- Celular SP: `+5511999999999`
- Fixo RJ: `+552133334444`
- Celular MG: `+5531988887777`

---

## 14. Onde encontro meus Custom Field IDs?

Use o endpoint de listagem de campos personalizados da sua subconta:

```bash
curl -X GET 'https://services.leadconnectorhq.com/locations/SEU_LOCATION_ID/customFields' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

A resposta retorna todos os campos com seus IDs:

```json
{
  "customFields": [
    {
      "id": "campo_cpf_id",
      "name": "CPF",
      "fieldKey": "contact.cpf",
      "dataType": "TEXT"
    },
    {
      "id": "campo_plano_id",
      "name": "Plano",
      "fieldKey": "contact.plano",
      "dataType": "SINGLE_OPTIONS",
      "options": ["Básico", "Pro", "Enterprise"]
    }
  ]
}
```

Use o valor do campo `id` ao enviar `customFields` na criação ou atualização de contatos.

> Veja mais detalhes em [Contatos -- Campos Personalizados](../02-recursos/contatos.md#campos-personalizados).

---

## Veja também

- [Introdução](../01-comecando/index.md) -- Primeiros passos com a API
- [Autenticação](../01-comecando/autenticacao.md) -- Como autenticar requisições
- [Erros e Limites](../01-comecando/erros-e-limites.md) -- Rate limits e tratamento de erros
- [Glossário](glossario.md) -- Definição dos termos utilizados na documentação
- [Contato e Suporte](contato.md) -- Canais de suporte para dúvidas adicionais
