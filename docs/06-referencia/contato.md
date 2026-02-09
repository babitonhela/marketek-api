---
título: Contato e Suporte
última_atualização: 2026-02-09
---

# Contato e Suporte

Se você tiver dúvidas, problemas ou sugestões relacionadas à API Marketek, entre em contato com nossa equipe de suporte pelos canais abaixo.

---

## Canais de Atendimento

| Canal | Contato |
|-------|---------|
| **Email** | [suporte@marketek.com.br](mailto:suporte@marketek.com.br) |
| **WhatsApp** | [Clique aqui para iniciar uma conversa](https://wa.me/5500000000000) |
| **Documentação** | Você está aqui -- navegue pelas seções do menu lateral |

---

## Horário de Atendimento

**Segunda a Sexta-feira**, das **9h às 18h** (horário de Brasília, UTC-3).

Mensagens enviadas fora do horário de atendimento serão respondidas no próximo dia útil.

---

## Para questões técnicas sobre a API

Para que possamos ajudar de forma mais rápida e eficiente, inclua as seguintes informações na sua mensagem de suporte:

1. **Endpoint utilizado** -- Exemplo: `POST /contacts/`
2. **Método HTTP** -- GET, POST, PUT ou DELETE
3. **Corpo da requisição** -- O JSON enviado no body (para POST/PUT)
4. **Resposta recebida** -- O código de status e o corpo da resposta de erro
5. **Linguagem de programação** -- Exemplo: Python, JavaScript, cURL

> **Importante:** Nunca inclua sua API Key nas mensagens de suporte. Substitua-a por `SUA_CHAVE_API` ou remova o cabeçalho `Authorization` antes de compartilhar.

### Exemplo de mensagem de suporte

```
Olá, estou tentando criar um contato via API e recebo erro 422.

Endpoint: POST /contacts/
Método: POST
Corpo enviado:
{
  "locationId": "meu_location_id",
  "email": "teste@exemplo.com",
  "firstName": "Maria"
}

Resposta recebida:
{
  "statusCode": 422,
  "message": "Unprocessable Entity",
  "errors": [{"field": "phone", "message": "Invalid phone number"}]
}

Linguagem: Python (requests)
```

---

## Recursos adicionais

- [Introdução à API](../01-comecando/index.md) -- Primeiros passos e pré-requisitos
- [Autenticação](../01-comecando/autenticacao.md) -- Como configurar sua API Key
- [Erros e Limites](../01-comecando/erros-e-limites.md) -- Códigos de erro e rate limits
- [Perguntas Frequentes](faq.md) -- Respostas para dúvidas comuns
- [Glossário](glossario.md) -- Definição dos termos técnicos
