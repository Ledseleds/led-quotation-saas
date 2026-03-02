# API Documentation

Documentação completa da API REST do Sistema de Orçamentos LED.

## 🔐 Autenticação

Todas as rotas (exceto login e portal do cliente) requerem autenticação via JWT.

### Headers Obrigatórios

```http
Authorization: Bearer {jwt_token}
Content-Type: application/json
```

---

## 📍 Endpoints

### Authentication

#### POST /api/auth/login
Login de usuário

**Request:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response 200:**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "user_123",
    "name": "João Silva",
    "email": "user@example.com",
    "storeId": "store_456",
    "role": "admin"
  }
}
```

#### POST /api/auth/register
Registro de nova loja (admin only)

**Request:**
```json
{
  "storeName": "Loja LED Premium",
  "cnpj": "12.345.678/0001-90",
  "legalName": "LED Premium Iluminação LTDA",
  "email": "contato@ledpremium.com",
  "phone": "(11) 98765-4321",
  "userName": "Admin",
  "userEmail": "admin@ledpremium.com",
  "password": "senha123"
}
```

---

### Stores (Lojas)

#### GET /api/stores/me
Obter dados da loja atual

**Response 200:**
```json
{
  "id": "store_456",
  "storeName": "Loja LED Premium",
  "logoUrl": "https://...",
  "cnpj": "12.345.678/0001-90",
  "legalName": "LED Premium Iluminação LTDA",
  "email": "contato@ledpremium.com",
  "phone": "(11) 98765-4321",
  "brandColor": "#3B82F6",
  "address": {
    "street": "Rua das Luzes",
    "number": "123",
    "city": "São Paulo",
    "state": "SP"
  }
}
```

#### PUT /api/stores/me
Atualizar dados da loja

**Request:**
```json
{
  "storeName": "LED Premium - Matriz",
  "phone": "(11) 91234-5678",
  "brandColor": "#FF5733"
}
```

---

### Clients (Clientes)

#### GET /api/clients
Listar clientes da loja

**Query Parameters:**
- `page` (opcional): Número da página (default: 1)
- `limit` (opcional): Itens por página (default: 20)
- `search` (opcional): Busca por nome, email ou CPF/CNPJ

**Response 200:**
```json
{
  "clients": [
    {
      "id": "client_789",
      "name": "Empresa ABC Ltda",
      "cpfCnpj": "12.345.678/0001-00",
      "email": "contato@abc.com",
      "phone": "(11) 98765-4321",
      "clientType": {
        "id": "type_1",
        "name": "PERFIL ENGENHARIA"
      },
      "marginPercent": 25.5,
      "quotationsCount": 15,
      "lastQuotationDate": "2026-03-01T10:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 45,
    "totalPages": 3
  }
}
```

#### POST /api/clients
Criar novo cliente

**Request:**
```json
{
  "name": "Empresa XYZ Ltda",
  "cpfCnpj": "98.765.432/0001-00",
  "email": "contato@xyz.com",
  "phone": "(11) 91234-5678",
  "clientTypeId": "type_1",
  "marginPercent": 30,
  "zipCode": "01310-100",
  "street": "Av. Paulista",
  "number": "1000",
  "neighborhood": "Bela Vista",
  "city": "São Paulo",
  "state": "SP"
}
```

#### GET /api/clients/:id
Obter cliente específico

**Response 200:**
```json
{
  "id": "client_789",
  "name": "Empresa ABC Ltda",
  "email": "contato@abc.com",
  "phone": "(11) 98765-4321",
  "clientType": { "id": "type_1", "name": "PERFIL ENGENHARIA" },
  "marginPercent": 25.5,
  "quotations": [
    {
      "id": "quot_1",
      "quotationNumber": 503,
      "version": "v002",
      "projectName": "P209 - SOCICAM BARRETOS",
      "totalValue": 15750.00,
      "status": "sent",
      "createdAt": "2026-03-01T10:30:00Z"
    }
  ]
}
```

#### PUT /api/clients/:id
Atualizar cliente

#### DELETE /api/clients/:id
Deletar cliente

---

### Products (Produtos)

#### GET /api/products
Listar produtos

**Query Parameters:**
- `search`: Busca por nome, código ou marca
- `page`, `limit`

**Response 200:**
```json
{
  "products": [
    {
      "id": "prod_123",
      "code": "PRD-2026-ABC",
      "name": "Luminária LED 60W Branco Frio",
      "brand": "Intral",
      "baseCost": 85.50,
      "imageUrl": "https://..."
    }
  ]
}
```

#### POST /api/products
Criar produto

**Request:**
```json
{
  "name": "Luminária LED 60W Branco Frio",
  "code": "PRD-2026-ABC",
  "brand": "Intral",
  "baseCost": 85.50,
  "imageUrl": "https://..."
}
```

#### POST /api/products/search-images
Buscar imagens para produto

**Request:**
```json
{
  "query": "luminária led 60w"
}
```

**Response 200:**
```json
{
  "images": [
    {
      "id": "img_1",
      "url": "https://images.unsplash.com/...",
      "thumbnail": "https://images.unsplash.com/...",
      "description": "Modern LED light fixture",
      "alt": "luminária led 60w"
    }
  ]
}
```

---

### Quotations (Orçamentos)

#### GET /api/quotations
Listar orçamentos

**Query Parameters:**
- `clientId`: Filtrar por cliente
- `status`: draft, sent, approved, rejected
- `search`: Busca por nome da obra

**Response 200:**
```json
{
  "quotations": [
    {
      "id": "quot_1",
      "quotationNumber": 503,
      "version": "v002",
      "projectName": "P209 - SOCICAM BARRETOS",
      "client": {
        "id": "client_789",
        "name": "Empresa ABC Ltda"
      },
      "totalValue": 15750.00,
      "status": "sent",
      "itemsCount": 12,
      "createdAt": "2026-03-01T10:30:00Z",
      "updatedAt": "2026-03-02T14:20:00Z"
    }
  ]
}
```

#### POST /api/quotations
Criar novo orçamento

**Request:**
```json
{
  "clientId": "client_789",
  "projectName": "P210 - SHOPPING CENTER SP",
  "projectAddress": "Av. das Nações, 1000 - São Paulo/SP",
  "paymentMethodId": "payment_1",
  "items": [
    {
      "productId": "prod_123",
      "productName": "Luminária LED 60W",
      "environmentId": "env_1",
      "code": "PRD-2026-ABC",
      "brand": "Intral",
      "quantity": 10,
      "unitPrice": 120.50,
      "totalPrice": 1205.00,
      "imageUrl": "https://...",
      "observation": "Incluir garantia estendida",
      "order": 1
    }
  ]
}
```

**Response 201:**
```json
{
  "id": "quot_2",
  "quotationNumber": 504,
  "version": "v001",
  "projectName": "P210 - SHOPPING CENTER SP",
  "totalValue": 1205.00,
  "status": "draft"
}
```

#### GET /api/quotations/:id
Obter orçamento completo

**Response 200:**
```json
{
  "id": "quot_1",
  "quotationNumber": 503,
  "version": "v002",
  "projectName": "P209 - SOCICAM BARRETOS",
  "projectAddress": "Rua Barretos, 500 - Barretos/SP",
  "client": {
    "id": "client_789",
    "name": "Empresa ABC Ltda",
    "email": "contato@abc.com",
    "phone": "(11) 98765-4321",
    "clientType": { "name": "PERFIL ENGENHARIA" }
  },
  "paymentMethod": {
    "type": "pix",
    "details": "Chave: 12.345.678/0001-00"
  },
  "items": [
    {
      "id": "item_1",
      "order": 1,
      "imageUrl": "https://...",
      "code": "PRD-2026-ABC",
      "productName": "Luminária LED 60W",
      "environment": { "name": "SALA 01" },
      "brand": "Intral",
      "quantity": 10,
      "unitPrice": 120.50,
      "totalPrice": 1205.00,
      "observation": "Incluir garantia estendida"
    }
  ],
  "totalValue": 15750.00,
  "status": "sent",
  "createdAt": "2026-03-01T10:30:00Z",
  "updatedAt": "2026-03-02T14:20:00Z"
}
```

#### PUT /api/quotations/:id
Atualizar orçamento (cria nova versão)

**Request:** Mesmo formato do POST

**Response 200:**
```json
{
  "id": "quot_1",
  "quotationNumber": 503,
  "version": "v003",
  "message": "Nova versão criada com sucesso"
}
```

#### GET /api/quotations/:id/versions
Listar histórico de versões

**Response 200:**
```json
{
  "versions": [
    {
      "version": "v003",
      "totalValue": 16250.00,
      "itemsCount": 15,
      "createdAt": "2026-03-02T14:20:00Z",
      "user": {
        "name": "João Silva"
      }
    },
    {
      "version": "v002",
      "totalValue": 15750.00,
      "itemsCount": 12,
      "createdAt": "2026-03-01T15:30:00Z"
    },
    {
      "version": "v001",
      "totalValue": 14500.00,
      "itemsCount": 10,
      "createdAt": "2026-03-01T10:30:00Z"
    }
  ]
}
```

#### POST /api/quotations/:id/generate-pdf
Gerar PDF do orçamento

**Response 200:**
```json
{
  "success": true,
  "pdfUrl": "https://s3.amazonaws.com/.../P209-SOCICAM-v002.pdf",
  "fileName": "P209 - SOCICAM BARRETOS - Nº 503 - v002.pdf"
}
```

#### POST /api/quotations/:id/send-whatsapp
Enviar orçamento via WhatsApp

**Request:**
```json
{
  "phone": "(11) 98765-4321",
  "message": "Olá! Segue o orçamento atualizado.",
  "pdfUrl": "https://..."
}
```

**Response 200:**
```json
{
  "success": true,
  "message": "Enviado com sucesso via WhatsApp"
}
```

#### POST /api/quotations/:id/send-email
Enviar orçamento via Email

**Request:**
```json
{
  "email": "cliente@email.com",
  "subject": "Orçamento #503 - v002",
  "message": "Segue em anexo o orçamento atualizado.",
  "pdfUrl": "https://..."
}
```

---

### Comments (Comentários)

#### GET /api/quotations/:id/comments
Listar comentários do orçamento

**Response 200:**
```json
{
  "comments": [
    {
      "id": "comment_1",
      "authorType": "cliente",
      "authorName": "Maria Silva",
      "comment": "Item 3 está muito caro, pode reduzir?",
      "quotationItem": {
        "id": "item_3",
        "productName": "Refletor LED 100W"
      },
      "createdAt": "2026-03-02T09:15:00Z"
    }
  ]
}
```

#### POST /api/quotations/:id/comments
Adicionar comentário

**Request:**
```json
{
  "quotationItemId": "item_3",
  "authorType": "lojista",
  "authorName": "João Silva",
  "comment": "Posso fazer por R$ 150 cada"
}
```

---

### Utilities

#### GET /api/cep/:cep
Buscar endereço por CEP

**Example:** GET /api/cep/01310-100

**Response 200:**
```json
{
  "cep": "01310-100",
  "street": "Avenida Paulista",
  "neighborhood": "Bela Vista",
  "city": "São Paulo",
  "state": "SP"
}
```

---

## ❌ Error Responses

### 400 Bad Request
```json
{
  "error": "Validation error",
  "details": [
    {
      "field": "email",
      "message": "Invalid email format"
    }
  ]
}
```

### 401 Unauthorized
```json
{
  "error": "Unauthorized",
  "message": "Invalid or expired token"
}
```

### 403 Forbidden
```json
{
  "error": "Forbidden",
  "message": "You don't have permission to access this resource"
}
```

### 404 Not Found
```json
{
  "error": "Not found",
  "message": "Resource not found"
}
```

### 500 Internal Server Error
```json
{
  "error": "Internal server error",
  "message": "An unexpected error occurred"
}
```

---

## 📊 Rate Limiting

- **Autenticados:** 100 requests/minuto
- **Não autenticados:** 20 requests/minuto
- **PDF Generation:** 10 requests/minuto

Headers de rate limit:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1709384400
```

---

## 🔄 Webhook Events (Futuro)

Eventos disponíveis:
- `quotation.created`
- `quotation.updated`
- `quotation.sent`
- `quotation.approved`
- `comment.created`

---

## 📝 Notas

- Todas as datas são em formato ISO 8601
- Valores monetários são em centavos (BRL)
- Paginação usa cursor-based pagination para performance
- Ordenação padrão: mais recente primeiro

---

**Versão da API:** 1.0.0
**Última atualização:** 2026-03-02
