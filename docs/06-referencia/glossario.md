---
título: Glossário
última_atualização: 2026-02-09
---

# Glossário

Referência rápida dos termos mais utilizados na documentação da API Marketek. Este glossário é voltado para usuários de subconta que estão integrando seus sistemas com a plataforma.

---

| Termo | Definição |
|-------|-----------|
| **API (Application Programming Interface)** | Interface que permite a comunicação entre sistemas. A API Marketek permite que seu software envie e receba dados da plataforma de forma programática. |
| **API Key** | Chave de autenticação gerada no painel da sua subconta em **Configurações > Integrações > API Keys**. Funciona como uma senha para acessar a API. Nunca compartilhe em código público. |
| **Bearer Token** | Formato de autenticação usado no cabeçalho `Authorization`. Toda requisição deve incluir `Authorization: Bearer SUA_CHAVE_API`. |
| **Contato** | Registro de um lead ou cliente na sua subconta. É o recurso central da API, contendo informações como nome, email, telefone, tags e campos personalizados. |
| **Custom Field (Campo Personalizado)** | Campo adicional configurável que você cria na sua subconta para armazenar dados específicos do seu negócio (ex: CPF, plano, data de nascimento). Os IDs dos campos são obtidos via `GET /locations/{locationId}/customFields`. |
| **Endpoint** | URL específica para acessar um recurso da API. Exemplo: `/contacts/` é o endpoint para gerenciar contatos. Cada endpoint aceita métodos HTTP específicos (GET, POST, PUT, DELETE). |
| **JSON (JavaScript Object Notation)** | Formato de dados utilizado em todas as requisições e respostas da API. Os dados são estruturados em pares de chave-valor. Exemplo: `{"firstName": "Maria", "email": "maria@exemplo.com"}`. |
| **Location ID** | Identificador único da sua subconta. É um código alfanumérico encontrado em **Configurações > Geral** no painel. Obrigatório na maioria dos endpoints. |
| **Oportunidade** | Registro de um negócio ou venda potencial associado a um contato e a um pipeline. Representa o andamento de uma venda nos estágios do funil. |
| **Pipeline** | Funil de vendas composto por estágios sequenciais (ex: Novo Lead, Qualificado, Proposta Enviada, Fechado). As oportunidades percorrem os estágios do pipeline conforme avançam no processo comercial. |
| **Rate Limit** | Limite de requisições por período imposto pela API para garantir estabilidade. O limite padrão é de **100 requisições por minuto** por subconta. Ao exceder, a API retorna erro `429`. |
| **REST (Representational State Transfer)** | Estilo de arquitetura utilizado pela API. Recursos são acessados via URLs e manipulados através de métodos HTTP padrão: GET (ler), POST (criar), PUT (atualizar) e DELETE (remover). |
| **Subconta** | Sua conta individual na plataforma Marketek. Cada subconta possui seu próprio Location ID, contatos, pipelines, calendários e configurações. É o escopo principal de acesso via API Key. |
| **Tag** | Etiqueta de texto usada para categorizar e segmentar contatos. Exemplos: `lead-quente`, `cliente-vip`, `evento-2026`. Tags podem ser adicionadas e removidas via API. |
| **Webhook** | Notificação automática enviada pela plataforma quando um evento ocorre (ex: contato criado, agendamento confirmado). Webhooks são configurados no painel da subconta e enviam dados via HTTP POST para uma URL definida por você. |
| **Workflow** | Sequência automatizada de ações configurada na interface visual do Marketek. Exemplos: enviar email de boas-vindas, aguardar 3 dias, enviar SMS de seguimento. Via API, você pode listar workflows e matricular contatos neles. |

---

## Termos técnicos adicionais

| Termo | Definição |
|-------|-----------|
| **camelCase** | Convenção de nomenclatura usada nos campos da API, onde a primeira palavra é minúscula e as seguintes iniciam com maiúscula. Exemplos: `firstName`, `lastName`, `locationId`. |
| **Cabeçalho (Header)** | Informação enviada junto com a requisição HTTP. Os cabeçalhos obrigatórios da API são: `Authorization`, `Version` e `Content-Type` (para POST/PUT). |
| **ISO 8601** | Formato padrão internacional para datas e horários usado pela API. Exemplo: `2026-02-09T14:30:00-03:00` (horário de Brasília). |
| **Paginação** | Mecanismo para navegar por grandes listas de resultados. A API usa os parâmetros `limit` (quantidade por página) e `startAfterId` (cursor para a próxima página). |
| **Query Parameter** | Parâmetro enviado na URL da requisição após o caractere `?`. Exemplo: `/contacts/?locationId=abc123&limit=20`. |
| **Status Code** | Código numérico retornado pela API indicando o resultado da requisição. Exemplos: `200` (sucesso), `201` (criado), `400` (requisição inválida), `401` (não autenticado), `429` (rate limit excedido). |
| **URL Base** | Endereço raiz da API: `https://services.leadconnectorhq.com`. Todos os endpoints são prefixados com esta URL. |
| **Version Header** | Cabeçalho obrigatório `Version: 2021-07-28` que deve ser incluído em todas as requisições para garantir compatibilidade com a versão estável da API. |

---

## Veja também

- [Autenticação](../01-comecando/autenticacao.md) -- Como autenticar suas requisições
- [Padrões da API](../01-comecando/padroes-api.md) -- URL base, versionamento e formato de dados
- [Erros e Limites](../01-comecando/erros-e-limites.md) -- Códigos de erro e rate limits
- [Perguntas Frequentes](faq.md) -- Respostas para dúvidas comuns
