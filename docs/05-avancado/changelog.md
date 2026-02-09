---
título: Changelog
última_atualização: 2026-02-09
---

# Changelog

Registro de alterações da API do Marketek.

## Versão atual

| Campo | Valor |
|-------|-------|
| **Versão da API** | `2021-07-28` |
| **Header obrigatório** | `Version: 2021-07-28` |

## Header de versão

Todas as requisições à API devem incluir o header `Version` com a data da versão:

```
Version: 2021-07-28
```

Requisições sem esse header podem receber comportamento inesperado ou erro. Sempre inclua o header para garantir compatibilidade.

## Compatibilidade

A API do Marketek segue princípios de **compatibilidade retroativa** dentro da mesma versão. Isso significa que:

- **Novos campos** podem ser adicionados às respostas sem alterar a versão
- **Novos endpoints** podem ser criados sem alterar a versão
- **Campos existentes** não serão removidos ou renomeados dentro da mesma versão
- **Comportamentos existentes** não serão alterados dentro da mesma versão

> **Recomendação:** Ao processar respostas da API, ignore campos desconhecidos em vez de lançar erros. Isso garante que seu código continue funcionando quando novos campos forem adicionados.

## Como se manter atualizado

- Acompanhe a documentação oficial do Marketek para novidades
- Verifique periodicamente se há novas versões da API disponíveis
- Teste sua integração regularmente para garantir compatibilidade

## Histórico de alterações

### 2021-07-28 — API v2 (versão atual)

- Lançamento da API v2 com endpoints RESTful padronizados
- Autenticação via Bearer token (API Key e OAuth 2.0)
- Paginação por cursor com `startAfterId`
- Suporte a escopos granulares para OAuth 2.0

---

*Esta página será atualizada conforme novas alterações forem lançadas.*
