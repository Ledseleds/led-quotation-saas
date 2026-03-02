# Arquitetura do Sistema

Este documento descreve a arquitetura técnica do Sistema SaaS de Orçamentos LED.

## 📐 Visão Geral

O sistema é construído usando uma arquitetura moderna full-stack com Next.js, seguindo o padrão de SaaS multi-tenant com isolamento completo de dados.

```
┌─────────────────────────────────────────────────────────────┐
│                      Frontend (Next.js)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  Dashboard   │  │  Quotations  │  │ Client Portal│     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    API Layer (Next.js API Routes)           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │     Auth     │  │   Business   │  │  Integration │     │
│  │   Middleware │  │    Logic     │  │     APIs     │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   Data Layer (Prisma ORM)                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  Multi-tenant│  │   Relations  │  │   Migrations │     │
│  │   Isolation  │  │   Management │  │   & Schema   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    PostgreSQL Database                      │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
    ┌──────────┐      ┌──────────┐     ┌──────────┐
    │ WhatsApp │      │   CEP    │     │  Image   │
    │   API    │      │   API    │     │  Search  │
    └──────────┘      └──────────┘     └──────────┘
```

---

## 🏗️ Stack Tecnológico

### Frontend
- **Next.js 14** - React Framework com App Router
- **React 18** - UI Library
- **TypeScript** - Type Safety
- **TailwindCSS** - Styling
- **React Hook Form** - Form Management
- **Zod** - Schema Validation

### Backend
- **Next.js API Routes** - Serverless API
- **Prisma ORM** - Database ORM
- **JWT** - Authentication
- **bcrypt** - Password Hashing

### Database
- **PostgreSQL** - Primary Database
- **Prisma Migrations** - Schema Management

### Integrações
- **Puppeteer** - PDF Generation
- **Axios** - HTTP Client
- **ViaCEP API** - Address Lookup
- **Unsplash API** - Image Search
- **WhatsApp Business API** - Message Sending

---

## 🔐 Multi-Tenant Architecture

### Isolamento de Dados

Cada loja (tenant) tem seus dados completamente isolados através do campo `storeId`:

```typescript
// Exemplo de query com isolamento
const clients = await prisma.client.findMany({
  where: {
    storeId: currentStoreId, // Sempre filtrado por loja
  },
})
```

### Middleware de Autenticação

```typescript
// Fluxo de autenticação
1. Login → Gera JWT com { userId, storeId, email, role }
2. Requests → Middleware verifica JWT
3. Query → Adiciona filtro automático por storeId
4. Response → Retorna apenas dados da loja
```

### Hierarquia de Dados

```
Store (Loja)
├── Users (Usuários da loja)
├── Clients (Clientes da loja)
│   └── Quotations (Orçamentos do cliente)
│       ├── QuotationItems (Itens do orçamento)
│       ├── QuotationVersions (Histórico de versões)
│       └── QuotationComments (Comentários)
├── Products (Catálogo da loja)
├── Environments (Ambientes da loja)
└── PaymentMethods (Formas de pagamento da loja)
```

---

## 🔄 Fluxo de Dados

### 1. Autenticação

```
┌──────────┐      ┌──────────┐      ┌──────────┐
│  Client  │─────▶│   API    │─────▶│    DB    │
│          │◀─────│  /login  │◀─────│          │
└──────────┘      └──────────┘      └──────────┘
    │                   │
    │ JWT Token         │
    ▼                   ▼
[Store in localStorage/Cookie]
```

### 2. CRUD de Orçamentos

```
┌──────────┐      ┌──────────┐      ┌──────────┐
│Dashboard │─────▶│   API    │─────▶│ Prisma   │
│  (UI)    │      │/quotations│      │  Client  │
└──────────┘      └──────────┘      └──────────┘
                        │
                        ▼
              ┌──────────────────┐
              │ Middleware Auth  │
              │ Extract storeId  │
              └──────────────────┘
                        │
                        ▼
              ┌──────────────────┐
              │ Business Logic   │
              │ - Validation     │
              │ - Versioning     │
              │ - Calculations   │
              └──────────────────┘
```

### 3. Geração de PDF

```
┌──────────┐      ┌──────────┐      ┌──────────┐
│  Client  │─────▶│   API    │─────▶│Puppeteer │
│          │      │/generate │      │  Engine  │
└──────────┘      │   -pdf   │      └──────────┘
                  └──────────┘            │
                        ▲                 │
                        │                 ▼
                        │         ┌──────────┐
                        └─────────│PDF Buffer│
                                  └──────────┘
                                        │
                                        ▼
                              ┌────────────────┐
                              │ Save to S3 or  │
                              │ Return as File │
                              └────────────────┘
```

---

## 🗄️ Database Schema Highlights

### Principais Relações

```sql
-- Store → Users (1:N)
Store.id → User.storeId

-- Store → Clients (1:N)
Store.id → Client.storeId

-- Client → Quotations (1:N)
Client.id → Quotation.clientId

-- Quotation → QuotationItems (1:N)
Quotation.id → QuotationItem.quotationId

-- Product → QuotationItems (1:N)
Product.id → QuotationItem.productId (nullable)

-- Environment → QuotationItems (1:N)
Environment.id → QuotationItem.environmentId (nullable)
```

### Índices Importantes

```sql
-- Performance otimizada
CREATE INDEX idx_quotations_store ON quotations(storeId);
CREATE INDEX idx_quotations_client ON quotations(clientId);
CREATE INDEX idx_quotations_number ON quotations(quotationNumber);
CREATE INDEX idx_items_quotation ON quotation_items(quotationId);
```

---

## 🎯 Funcionalidades Chave

### 1. Versionamento de Orçamentos

```typescript
// Estrutura de versão
{
  quotationNumber: 503,      // Único por loja
  version: "v001",            // Incremental
  storeId: "store_123",
  // ... dados do orçamento
}

// Ao editar orçamento existente
const latestVersion = await getLatestVersion(quotationNumber)
const newVersion = incrementVersion(latestVersion) // v001 → v002

// Salvar snapshot no histórico
await saveVersionSnapshot({
  quotationId,
  version: newVersion,
  snapshotJson: JSON.stringify(quotationData),
})
```

### 2. Navegação por ENTER

```typescript
// Hook customizado para navegação
const useEnterNavigation = () => {
  const handleKeyPress = (e: KeyboardEvent) => {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault()
      focusNextField()
    }
  }

  return { handleKeyPress }
}

// Aplicado em formulários
<form className="enter-navigation">
  <input onKeyPress={handleKeyPress} />
</form>
```

### 3. Auto-save

```typescript
// Hook de auto-save
const useAutoSave = (data, interval = 30000) => {
  useEffect(() => {
    const timer = setInterval(() => {
      saveDraft(data)
    }, interval)

    return () => clearInterval(timer)
  }, [data])
}

// Uso
useAutoSave(quotationData, 30000) // Save a cada 30s
```

### 4. Busca Inteligente de Imagens

```typescript
// Flow de busca de imagens
1. Usuário digita descrição do produto
2. Debounce de 500ms
3. API call para Unsplash/Pexels
4. Retorna 5 imagens relevantes
5. Usuário seleciona ou continua digitando
6. Imagem salva com o produto
```

---

## 🔒 Segurança

### Autenticação JWT

```typescript
// Token Structure
{
  userId: "user_123",
  storeId: "store_456",
  email: "user@example.com",
  role: "admin",
  iat: 1234567890,
  exp: 1234999999
}

// Verificação em cada request
const verifyAuth = async (request) => {
  const token = extractToken(request)
  const payload = verifyToken(token)

  if (!payload) throw new UnauthorizedError()

  return payload
}
```

### Data Validation

```typescript
// Zod schemas para validação
const QuotationSchema = z.object({
  projectName: z.string().min(1).max(200),
  clientId: z.string().cuid(),
  items: z.array(QuotationItemSchema).min(1),
  totalValue: z.number().positive(),
})

// Uso na API
const validatedData = QuotationSchema.parse(requestBody)
```

### SQL Injection Protection

```typescript
// Prisma ORM previne SQL Injection automaticamente
const client = await prisma.client.findFirst({
  where: {
    email: userInput, // Safe - Prisma sanitiza
  },
})
```

---

## 📊 Performance Optimizations

### 1. Database Query Optimization

```typescript
// Include relations apenas quando necessário
const quotation = await prisma.quotation.findUnique({
  where: { id },
  include: {
    items: true,           // Eager loading
    client: {
      select: {            // Select apenas campos necessários
        name: true,
        email: true,
      },
    },
  },
})
```

### 2. Caching Strategy

```typescript
// Cache de dados estáticos
const cachedProducts = useMemo(() => {
  return products.filter(p => p.storeId === currentStoreId)
}, [products, currentStoreId])
```

### 3. Image Optimization

```typescript
// Next.js Image component
<Image
  src={product.imageUrl}
  alt={product.name}
  width={150}
  height={150}
  loading="lazy"
  quality={80}
/>
```

---

## 🧪 Testing Strategy

### Unit Tests
```typescript
// Funções utilitárias
describe('generateQuotationVersion', () => {
  it('should format version correctly', () => {
    expect(generateQuotationVersion(1)).toBe('v001')
    expect(generateQuotationVersion(42)).toBe('v042')
  })
})
```

### Integration Tests
```typescript
// API endpoints
describe('POST /api/quotations', () => {
  it('should create quotation with version v001', async () => {
    const response = await createQuotation(validData)
    expect(response.version).toBe('v001')
  })
})
```

---

## 🚀 Deployment Architecture

### Produção Recomendada

```
┌─────────────────────────────────────────┐
│         CDN (Vercel Edge Network)       │
└─────────────────────────────────────────┘
                  ▼
┌─────────────────────────────────────────┐
│      Next.js App (Vercel Functions)     │
└─────────────────────────────────────────┘
                  ▼
┌─────────────────────────────────────────┐
│    PostgreSQL (Supabase/Neon/Railway)   │
└─────────────────────────────────────────┘
                  ▲
                  │
    ┌─────────────┼─────────────┐
    ▼             ▼             ▼
┌────────┐  ┌────────┐    ┌────────┐
│   S3   │  │ Redis  │    │ Sentry │
│(Files) │  │(Cache) │    │(Errors)│
└────────┘  └────────┘    └────────┘
```

---

## 📈 Escalabilidade

### Horizontal Scaling
- Next.js serverless functions escalam automaticamente
- Database connection pooling com Prisma
- CDN para assets estáticos

### Vertical Scaling
- Upgrade de database instance conforme necessidade
- Otimização de queries com explain analyze
- Implementação de read replicas se necessário

---

## 🔄 CI/CD Pipeline

```yaml
# Exemplo GitHub Actions
name: Deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - Checkout code
      - Install dependencies
      - Run tests
      - Build application
      - Run migrations
      - Deploy to Vercel
```

---

## 📚 Referências

- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs)
- [PostgreSQL Best Practices](https://wiki.postgresql.org/wiki/Don%27t_Do_This)
- [Multi-Tenant Architecture Patterns](https://aws.amazon.com/blogs/architecture/)

---

**Última atualização:** 2026-03-02
