# Contribuindo com a Documentação da API Marketek

Obrigado por contribuir com a documentação! Siga estas diretrizes para manter a qualidade e consistência.

## Regras de conteúdo

### Marcas e referências

- **Nunca** mencione "GoHighLevel", "GHL" ou "HighLevel" em nenhum conteúdo
- Minimize referências a "LeadConnector" — use apenas onde for tecnicamente inevitável (URL base da API, chave pública de webhook)
- Quando "LeadConnector" ou "leadconnectorhq" for mencionado, contextualize como: _"infraestrutura técnica utilizada pelo Marketek"_

### Idioma

- Todo conteúdo deve ser em **português brasileiro (pt-BR)**
- Termos técnicos em inglês (API, endpoint, webhook, etc.) podem ser mantidos sem tradução

### Público-alvo

- O foco principal é **usuários de subconta** (desenvolvedores, freelancers, equipes de TI)
- Conteúdo específico de agência deve ficar na seção `05-avancado/` e ser claramente marcado

## Estrutura dos arquivos

### Frontmatter

Todo arquivo `.md` deve incluir frontmatter YAML:

```yaml
---
título: Nome do Recurso
última_atualização: YYYY-MM-DD
---
```

### Exemplos de código

Cada endpoint deve incluir exemplos em **três linguagens**:

1. **cURL** (bash)
2. **JavaScript** (fetch)
3. **Python** (requests)

Use os language hints corretos nos blocos de código:

- `` ```bash `` para cURL
- `` ```javascript `` para JavaScript
- `` ```python `` para Python
- `` ```json `` para respostas JSON

### Placeholders

Use estes placeholders consistentemente:

| Placeholder | Descrição |
|-------------|-----------|
| `SUA_CHAVE_API` | API Key do usuário |
| `SEU_LOCATION_ID` | Location ID da subconta |
| `abc123xyz` | IDs de exemplo (contato, oportunidade, etc.) |

## Estrutura de um arquivo de recurso

```markdown
# Nome do Recurso

Descrição breve.

## Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| ...    | ...      | ...       |

## Operação X

**Endpoint:** `METHOD /path/`

**Parâmetros:**
- Tabela de parâmetros

### Exemplo: cURL
### Exemplo: JavaScript (fetch)
### Exemplo: Python (requests)
### Resposta de Sucesso
```

## Como contribuir

1. Faça um fork do repositório
2. Crie uma branch com nome descritivo (`docs/adicionar-endpoint-X`)
3. Faça suas alterações seguindo as diretrizes acima
4. Teste os links internos
5. Abra um Pull Request com descrição clara das mudanças

## Verificações antes do PR

- [ ] Nenhuma menção a "GoHighLevel", "GHL" ou "HighLevel"
- [ ] "LeadConnector" apenas em contextos técnicos inevitáveis
- [ ] Todo conteúdo em PT-BR
- [ ] Exemplos em cURL, JavaScript e Python
- [ ] Language hints corretos nos code blocks
- [ ] Links internos funcionando (caminhos relativos)
- [ ] Frontmatter YAML presente
