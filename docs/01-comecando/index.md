---
título: Introdução
última_atualização: 2026-02-09
---

# Introdução à API Marketek

A API Marketek permite que você integre seus sistemas diretamente com a plataforma, automatizando processos como criação de contatos, envio de mensagens, agendamentos, gerenciamento de oportunidades e muito mais.

## Para quem é esta documentação?

Esta documentação é destinada a **usuários de subconta**:

- **Desenvolvedores internos** que precisam integrar o Marketek com sistemas próprios (ERP, CRM, e-commerce)
- **Freelancers** contratados para criar integrações personalizadas
- **Equipes de TI** que gerenciam a automação de processos de negócio

## Pré-requisitos

Antes de começar, você precisa de:

1. **Conta ativa no Marketek** — Acesse o painel da sua subconta
2. **API Key (chave de API)** — Gere no painel em **Configurações > Integrações > API Keys**
3. **Location ID** — O identificador da sua subconta (disponível em **Configurações > Geral**)
4. **Conhecimento básico de APIs REST** — Familiaridade com requisições HTTP (GET, POST, PUT, DELETE)
5. **Ferramenta para testar requisições** — Recomendamos [Postman](https://www.postman.com/), [Insomnia](https://insomnia.rest/) ou cURL no terminal

## Como obter sua API Key

1. Acesse o painel do Marketek
2. Vá em **Configurações** (ícone de engrenagem)
3. Clique em **Integrações**
4. Na seção **API Keys**, clique em **Criar nova chave**
5. Dê um nome descritivo (ex: "Integração ERP")
6. Copie a chave gerada — ela não será exibida novamente

> **Importante:** Sua API Key é como uma senha. Nunca compartilhe em código público, repositórios Git ou mensagens. Use variáveis de ambiente para armazená-la.

## Como obter seu Location ID

1. No painel do Marketek, vá em **Configurações > Geral**
2. O **Location ID** aparece na seção de informações da conta
3. É um código alfanumérico (ex: `abc123XYZ456`)

## Próximos passos

- [Autenticação](autenticacao.md) — Como autenticar suas requisições
- [Padrões da API](padroes-api.md) — URL base, versionamento e formato de dados
- [Erros e limites](erros-e-limites.md) — Códigos de erro e rate limits
