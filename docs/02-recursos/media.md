---
título: Mídia
última_atualização: 2026-02-09
---

# Mídia

A API de Mídia permite fazer upload e gerenciar arquivos na biblioteca de mídia da sua subconta Marketek. Utilize-a para enviar imagens, documentos e outros arquivos que podem ser usados em campanhas, funis, emails e postagens em redes sociais.

## Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/medias/` | Listar arquivos |
| `POST` | `/medias/upload` | Upload de arquivo |
| `DELETE` | `/medias/{mediaId}` | Deletar arquivo |

---

## Tipos de Arquivo Suportados

| Categoria | Extensões | Tamanho Máximo |
|-----------|-----------|----------------|
| Imagens | `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.svg` | 25 MB |
| Documentos | `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.csv` | 25 MB |
| Vídeos | `.mp4`, `.mov`, `.avi`, `.webm` | 100 MB |
| Áudio | `.mp3`, `.wav`, `.ogg` | 25 MB |

> **Nota:** O tamanho máximo pode variar conforme o plano da sua conta. Os limites acima são referência para a maioria dos planos.

---

## Listar Arquivos

**Endpoint:** `GET /medias/`

**Parâmetros de query:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `locationId` | `string` | Sim | ID da subconta |
| `limit` | `integer` | Não | Resultados por página (padrão: 20, máx: 100) |
| `offset` | `integer` | Não | Deslocamento para paginação (padrão: 0) |
| `sortBy` | `string` | Não | Campo para ordenação (ex: `createdAt`, `name`) |
| `sortOrder` | `string` | Não | Ordem: `asc` (crescente) ou `desc` (decrescente) |

### Exemplo: cURL

```bash
curl -X GET 'https://services.leadconnectorhq.com/medias/?locationId=SEU_LOCATION_ID&limit=20&offset=0&sortBy=createdAt&sortOrder=desc' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const params = new URLSearchParams({
  locationId: 'SEU_LOCATION_ID',
  limit: '20',
  offset: '0',
  sortBy: 'createdAt',
  sortOrder: 'desc'
});

const response = await fetch(
  `https://services.leadconnectorhq.com/medias/?${params}`,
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

url = 'https://services.leadconnectorhq.com/medias/'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
}
params = {
    'locationId': 'SEU_LOCATION_ID',
    'limit': 20,
    'offset': 0,
    'sortBy': 'createdAt',
    'sortOrder': 'desc'
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Resposta de Sucesso (200 OK)

```json
{
  "medias": [
    {
      "id": "media_abc123",
      "name": "banner-campanha.png",
      "url": "https://storage.leadconnectorhq.com/location/SEU_LOCATION_ID/media/banner-campanha.png",
      "type": "image/png",
      "size": 245760,
      "createdAt": "2026-02-09T12:00:00Z"
    },
    {
      "id": "media_def456",
      "name": "catalogo-produtos.pdf",
      "url": "https://storage.leadconnectorhq.com/location/SEU_LOCATION_ID/media/catalogo-produtos.pdf",
      "type": "application/pdf",
      "size": 1048576,
      "createdAt": "2026-02-08T09:30:00Z"
    }
  ],
  "total": 47,
  "limit": 20,
  "offset": 0
}
```

---

## Upload de Arquivo

**Endpoint:** `POST /medias/upload`

> **Importante:** Este endpoint utiliza `multipart/form-data` como Content-Type, diferente dos demais endpoints da API que usam `application/json`. Não inclua o header `Content-Type: application/json` nesta requisição.

**Parâmetros do formulário (form-data):**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `file` | `file` | Sim | O arquivo a ser enviado |
| `locationId` | `string` | Sim | ID da subconta |
| `name` | `string` | Não | Nome personalizado para o arquivo |

### Exemplo: cURL

```bash
curl -X POST 'https://services.leadconnectorhq.com/medias/upload' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28' \
  -F 'file=@/caminho/para/banner-campanha.png' \
  -F 'locationId=SEU_LOCATION_ID' \
  -F 'name=banner-campanha-fevereiro'
```

> **Nota sobre cURL:** O flag `-F` envia automaticamente a requisição como `multipart/form-data`. O prefixo `@` antes do caminho indica que é um arquivo local.

### Exemplo: JavaScript (fetch)

```javascript
const formData = new FormData();
formData.append('file', arquivoSelecionado); // File object (ex: de um input type="file")
formData.append('locationId', 'SEU_LOCATION_ID');
formData.append('name', 'banner-campanha-fevereiro');

const response = await fetch('https://services.leadconnectorhq.com/medias/upload', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
    // Não defina Content-Type manualmente — o FormData configura automaticamente
  },
  body: formData
});

const data = await response.json();
console.log(data);
```

> **Importante (JavaScript):** Ao usar `FormData`, **não defina** o header `Content-Type` manualmente. O navegador ou runtime (Node.js) irá configurar automaticamente com o boundary correto para `multipart/form-data`.

### Exemplo: Python (requests)

```python
import requests

url = 'https://services.leadconnectorhq.com/medias/upload'
headers = {
    'Authorization': 'Bearer SUA_CHAVE_API',
    'Version': '2021-07-28'
    # Não inclua Content-Type — a biblioteca requests configura automaticamente para multipart
}

with open('/caminho/para/banner-campanha.png', 'rb') as arquivo:
    files = {
        'file': ('banner-campanha.png', arquivo, 'image/png')
    }
    data = {
        'locationId': 'SEU_LOCATION_ID',
        'name': 'banner-campanha-fevereiro'
    }

    response = requests.post(url, headers=headers, files=files, data=data)
    print(response.json())
```

> **Importante (Python):** Ao usar o parâmetro `files` da biblioteca `requests`, **não inclua** o header `Content-Type`. A biblioteca irá configurar automaticamente como `multipart/form-data` com o boundary correto.

### Resposta de Sucesso (200 OK)

```json
{
  "media": {
    "id": "media_xyz789",
    "name": "banner-campanha-fevereiro",
    "url": "https://storage.leadconnectorhq.com/location/SEU_LOCATION_ID/media/banner-campanha.png",
    "type": "image/png",
    "size": 245760,
    "createdAt": "2026-02-09T15:30:00Z"
  }
}
```

### Erros Comuns no Upload

| Código | Motivo | Solução |
|--------|--------|---------|
| `400` | Arquivo não enviado | Verifique se o campo `file` está presente no form-data |
| `400` | Tipo de arquivo não suportado | Verifique a lista de tipos suportados acima |
| `413` | Arquivo excede o tamanho máximo | Reduza o tamanho do arquivo antes do envio |
| `401` | Token inválido ou expirado | Verifique sua chave de API |

---

## Deletar Arquivo

**Endpoint:** `DELETE /medias/{mediaId}`

> **Atenção:** Esta ação é irreversível. O arquivo será removido permanentemente da biblioteca de mídia. Se o arquivo estiver sendo utilizado em campanhas, funis ou emails, os links associados deixarão de funcionar.

### Exemplo: cURL

```bash
curl -X DELETE 'https://services.leadconnectorhq.com/medias/media_abc123' \
  -H 'Authorization: Bearer SUA_CHAVE_API' \
  -H 'Version: 2021-07-28'
```

### Exemplo: JavaScript (fetch)

```javascript
const mediaId = 'media_abc123';
const response = await fetch(
  `https://services.leadconnectorhq.com/medias/${mediaId}`,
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

media_id = 'media_abc123'
url = f'https://services.leadconnectorhq.com/medias/{media_id}'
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
  "message": "Media deleted successfully"
}
```

---

## Casos de uso comuns

- **Upload automatizado de imagens:** Envie banners e imagens de produtos diretamente do seu sistema para a biblioteca de mídia.
- **Limpeza periódica:** Liste e remova arquivos antigos ou não utilizados para manter a biblioteca organizada.
- **Integração com CMS:** Sincronize arquivos do seu CMS ou DAM (Digital Asset Management) com a biblioteca de mídia Marketek.
- **Preparação para campanhas:** Faça upload de todos os ativos visuais antes de criar campanhas de email ou postagens em redes sociais.
