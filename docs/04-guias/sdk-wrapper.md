---
título: Criando seu SDK/Wrapper
última_atualização: 2026-02-09
---

# Criando seu SDK/Wrapper

Este guia mostra como encapsular as chamadas da API Marketek em uma classe reutilizável, simplificando o uso em seus projetos.

## Por que criar um wrapper?

- **Reutilização** — Configure autenticação e headers uma vez
- **Consistência** — Padronize tratamento de erros em toda a aplicação
- **Manutenção** — Centralize a lógica de retry e rate limiting
- **Legibilidade** — Código mais limpo nos seus controladores e serviços

## JavaScript — Classe MarketekAPI

```javascript
class MarketekAPI {
  constructor({ apiKey, locationId }) {
    this.baseUrl = 'https://services.leadconnectorhq.com';
    this.apiKey = apiKey;
    this.locationId = locationId;
    this.headers = {
      'Authorization': `Bearer ${apiKey}`,
      'Version': '2021-07-28',
      'Content-Type': 'application/json',
      'Accept': 'application/json'
    };
  }

  // --- Método interno com retry ---

  async _request(method, path, { body, params } = {}) {
    let url = `${this.baseUrl}${path}`;

    if (params) {
      const searchParams = new URLSearchParams(params);
      url += `?${searchParams}`;
    }

    const options = {
      method,
      headers: this.headers
    };

    if (body) {
      options.body = JSON.stringify(body);
    }

    let delay = 2000;
    const maxRetries = 4;

    for (let attempt = 0; attempt < maxRetries; attempt++) {
      const response = await fetch(url, options);

      if (response.ok) {
        return await response.json();
      }

      if (response.status === 429 || response.status >= 500) {
        console.warn(
          `Tentativa ${attempt + 1}/${maxRetries} falhou (${response.status}). ` +
          `Aguardando ${delay}ms...`
        );
        await new Promise(resolve => setTimeout(resolve, delay));
        delay *= 2;
        continue;
      }

      // Erro não recuperável
      const errorData = await response.json().catch(() => ({}));
      const error = new Error(`HTTP ${response.status}: ${JSON.stringify(errorData)}`);
      error.status = response.status;
      error.data = errorData;
      throw error;
    }

    throw new Error('Todas as tentativas falharam');
  }

  // --- Contatos ---

  async criarContato(dados) {
    return this._request('POST', '/contacts/', {
      body: { locationId: this.locationId, ...dados }
    });
  }

  async buscarContato(contactId) {
    return this._request('GET', `/contacts/${contactId}`);
  }

  async atualizarContato(contactId, dados) {
    return this._request('PUT', `/contacts/${contactId}`, { body: dados });
  }

  async deletarContato(contactId) {
    return this._request('DELETE', `/contacts/${contactId}`);
  }

  async listarContatos({ limit = 20, query, startAfterId } = {}) {
    const params = { locationId: this.locationId, limit };
    if (query) params.query = query;
    if (startAfterId) params.startAfterId = startAfterId;

    return this._request('GET', '/contacts/', { params });
  }

  async buscarContatoPorEmail(email) {
    return this._request('GET', '/contacts/search/duplicate', {
      params: { locationId: this.locationId, email }
    });
  }

  async buscarContatoPorTelefone(phone) {
    return this._request('GET', '/contacts/search/duplicate', {
      params: { locationId: this.locationId, phone }
    });
  }

  // Upsert: busca por email, atualiza se existe, cria se não
  async upsertContato(dados) {
    if (dados.email) {
      const resultado = await this.buscarContatoPorEmail(dados.email);
      if (resultado.contact) {
        return this.atualizarContato(resultado.contact.id, dados);
      }
    }
    return this.criarContato(dados);
  }

  async adicionarTags(contactId, tags) {
    return this._request('POST', `/contacts/${contactId}/tags`, {
      body: { tags }
    });
  }

  async removerTags(contactId, tags) {
    return this._request('DELETE', `/contacts/${contactId}/tags`, {
      body: { tags }
    });
  }

  // --- Oportunidades ---

  async criarOportunidade(dados) {
    return this._request('POST', '/opportunities/', {
      body: { locationId: this.locationId, ...dados }
    });
  }

  async listarOportunidades({ pipelineId, status, limit = 20 } = {}) {
    const params = { locationId: this.locationId, limit };
    if (pipelineId) params.pipelineId = pipelineId;
    if (status) params.status = status;

    return this._request('GET', '/opportunities/search', { params });
  }

  // --- Conversas ---

  async enviarSMS(contactId, message) {
    return this._request('POST', '/conversations/messages', {
      body: { type: 'SMS', contactId, message }
    });
  }

  async enviarEmail(contactId, { subject, html }) {
    return this._request('POST', '/conversations/messages', {
      body: { type: 'Email', contactId, subject, html }
    });
  }

  // --- Utilitário: Paginação completa ---

  async listarTodosContatos() {
    const todos = [];
    let startAfterId = null;

    while (true) {
      const resultado = await this.listarContatos({
        limit: 100,
        startAfterId
      });

      if (!resultado.contacts || resultado.contacts.length === 0) break;

      todos.push(...resultado.contacts);
      startAfterId = resultado.meta?.startAfterId;

      if (!startAfterId) break;
    }

    return todos;
  }
}

module.exports = MarketekAPI;
```

### Uso do wrapper JavaScript

```javascript
const MarketekAPI = require('./marketek-api');

const api = new MarketekAPI({
  apiKey: process.env.MARKETEK_API_KEY,
  locationId: process.env.MARKETEK_LOCATION_ID
});

// Criar contato
const novoContato = await api.criarContato({
  email: 'maria@exemplo.com',
  firstName: 'Maria',
  lastName: 'Silva',
  tags: ['lead-api']
});

// Upsert (criar ou atualizar)
const contato = await api.upsertContato({
  email: 'maria@exemplo.com',
  firstName: 'Maria Eduarda'
});

// Listar todos (com paginação automática)
const todosContatos = await api.listarTodosContatos();
console.log(`Total: ${todosContatos.length} contatos`);
```

---

## Python — Classe MarketekAPI

```python
import os
import time
import requests as http_requests


class MarketekAPI:
    def __init__(self, api_key=None, location_id=None):
        self.base_url = 'https://services.leadconnectorhq.com'
        self.api_key = api_key or os.environ['MARKETEK_API_KEY']
        self.location_id = location_id or os.environ['MARKETEK_LOCATION_ID']
        self.headers = {
            'Authorization': f'Bearer {self.api_key}',
            'Version': '2021-07-28',
            'Content-Type': 'application/json',
            'Accept': 'application/json'
        }

    # --- Método interno com retry ---

    def _request(self, method, path, body=None, params=None):
        url = f'{self.base_url}{path}'
        delay = 2
        max_retries = 4

        for attempt in range(max_retries):
            response = http_requests.request(
                method=method,
                url=url,
                headers=self.headers,
                json=body,
                params=params
            )

            if response.ok:
                return response.json()

            if response.status_code in (429, 500, 502, 503, 504):
                print(
                    f'Tentativa {attempt + 1}/{max_retries} falhou '
                    f'({response.status_code}). Aguardando {delay}s...'
                )
                time.sleep(delay)
                delay *= 2
                continue

            # Erro não recuperável
            response.raise_for_status()

        raise Exception('Todas as tentativas falharam')

    # --- Contatos ---

    def criar_contato(self, **dados):
        return self._request('POST', '/contacts/', body={
            'locationId': self.location_id,
            **dados
        })

    def buscar_contato(self, contact_id):
        return self._request('GET', f'/contacts/{contact_id}')

    def atualizar_contato(self, contact_id, **dados):
        return self._request('PUT', f'/contacts/{contact_id}', body=dados)

    def deletar_contato(self, contact_id):
        return self._request('DELETE', f'/contacts/{contact_id}')

    def listar_contatos(self, limit=20, query=None, start_after_id=None):
        params = {'locationId': self.location_id, 'limit': limit}
        if query:
            params['query'] = query
        if start_after_id:
            params['startAfterId'] = start_after_id

        return self._request('GET', '/contacts/', params=params)

    def buscar_contato_por_email(self, email):
        return self._request('GET', '/contacts/search/duplicate', params={
            'locationId': self.location_id,
            'email': email
        })

    def buscar_contato_por_telefone(self, phone):
        return self._request('GET', '/contacts/search/duplicate', params={
            'locationId': self.location_id,
            'phone': phone
        })

    def upsert_contato(self, **dados):
        """Busca por email, atualiza se existe, cria se não."""
        if 'email' in dados:
            resultado = self.buscar_contato_por_email(dados['email'])
            if resultado.get('contact'):
                return self.atualizar_contato(resultado['contact']['id'], **dados)
        return self.criar_contato(**dados)

    def adicionar_tags(self, contact_id, tags):
        return self._request('POST', f'/contacts/{contact_id}/tags', body={
            'tags': tags
        })

    def remover_tags(self, contact_id, tags):
        return self._request('DELETE', f'/contacts/{contact_id}/tags', body={
            'tags': tags
        })

    # --- Oportunidades ---

    def criar_oportunidade(self, **dados):
        return self._request('POST', '/opportunities/', body={
            'locationId': self.location_id,
            **dados
        })

    def listar_oportunidades(self, pipeline_id=None, status=None, limit=20):
        params = {'locationId': self.location_id, 'limit': limit}
        if pipeline_id:
            params['pipelineId'] = pipeline_id
        if status:
            params['status'] = status

        return self._request('GET', '/opportunities/search', params=params)

    # --- Conversas ---

    def enviar_sms(self, contact_id, message):
        return self._request('POST', '/conversations/messages', body={
            'type': 'SMS',
            'contactId': contact_id,
            'message': message
        })

    def enviar_email(self, contact_id, subject, html):
        return self._request('POST', '/conversations/messages', body={
            'type': 'Email',
            'contactId': contact_id,
            'subject': subject,
            'html': html
        })

    # --- Utilitário: Paginação completa ---

    def listar_todos_contatos(self):
        """Itera por todas as páginas e retorna lista completa."""
        todos = []
        start_after_id = None

        while True:
            resultado = self.listar_contatos(
                limit=100,
                start_after_id=start_after_id
            )

            contatos = resultado.get('contacts', [])
            if not contatos:
                break

            todos.extend(contatos)
            start_after_id = resultado.get('meta', {}).get('startAfterId')

            if not start_after_id:
                break

        return todos
```

### Uso do wrapper Python

```python
from marketek_api import MarketekAPI

api = MarketekAPI()  # Usa variáveis de ambiente

# Criar contato
novo = api.criar_contato(
    email='maria@exemplo.com',
    firstName='Maria',
    lastName='Silva',
    tags=['lead-api']
)

# Upsert (criar ou atualizar)
contato = api.upsert_contato(
    email='maria@exemplo.com',
    firstName='Maria Eduarda'
)

# Listar todos (com paginação automática)
todos = api.listar_todos_contatos()
print(f'Total: {len(todos)} contatos')
```

## Próximos passos

- Adicione mais endpoints conforme sua necessidade
- Publique como pacote interno (`npm` ou `pip`) para uso em múltiplos projetos
- Adicione testes automatizados com mocks das respostas da API
- Veja os [recursos disponíveis](../02-recursos/contatos.md) para saber quais endpoints adicionar
