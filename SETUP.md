# Guia de Instalação e Configuração

Este guia detalha passo a passo como configurar e executar o Sistema de Orçamentos LED.

## 📋 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- **Node.js** 18.x ou superior ([Download](https://nodejs.org/))
- **PostgreSQL** 14.x ou superior ([Download](https://www.postgresql.org/download/))
- **npm** ou **yarn** (incluído com Node.js)
- **Git** ([Download](https://git-scm.com/))

---

## 🚀 Instalação Passo a Passo

### 1. Clone o Repositório

```bash
git clone <repository-url>
cd led-quotation-saas
```

### 2. Instale as Dependências

```bash
npm install
```

ou com Yarn:

```bash
yarn install
```

### 3. Configure o Banco de Dados PostgreSQL

#### Opção A: PostgreSQL Local

1. Instale o PostgreSQL
2. Crie um novo database:

```bash
# Acesse o PostgreSQL
psql -U postgres

# Crie o database
CREATE DATABASE led_quotation_saas;

# Crie um usuário (opcional)
CREATE USER led_user WITH ENCRYPTED PASSWORD 'sua_senha_aqui';
GRANT ALL PRIVILEGES ON DATABASE led_quotation_saas TO led_user;

# Sair
\q
```

#### Opção B: PostgreSQL na Nuvem

Recomendamos:
- **Supabase** - https://supabase.com (Free tier generoso)
- **Neon** - https://neon.tech (Serverless PostgreSQL)
- **Railway** - https://railway.app
- **Heroku Postgres** - https://www.heroku.com/postgres

### 4. Configure as Variáveis de Ambiente

```bash
cp .env.example .env
```

Edite o arquivo `.env`:

```env
# ======================
# DATABASE
# ======================
DATABASE_URL="postgresql://usuario:senha@localhost:5432/led_quotation_saas?schema=public"

# Para Supabase:
# DATABASE_URL="postgresql://postgres:[YOUR-PASSWORD]@db.[YOUR-PROJECT-REF].supabase.co:5432/postgres"

# Para Neon:
# DATABASE_URL="postgresql://[user]:[password]@[endpoint].neon.tech/neondb"

# ======================
# JWT & AUTH
# ======================
JWT_SECRET="gere-um-hash-seguro-aqui-use-openssl-rand-base64-32"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="outro-hash-seguro-aqui"

# ======================
# APIs EXTERNAS (Opcional)
# ======================

# Unsplash - Para busca de imagens de produtos
# Obtenha em: https://unsplash.com/developers
UNSPLASH_ACCESS_KEY="sua-chave-aqui"

# ======================
# WHATSAPP (Opcional)
# ======================
# Configure com seu provedor (Evolution API, WPPConnect, etc.)
WHATSAPP_API_URL="https://api.seu-provedor.com"

# ======================
# FILE STORAGE (Opcional)
# ======================
# AWS S3 ou compatível (DigitalOcean Spaces, etc.)
AWS_ACCESS_KEY_ID="sua-access-key"
AWS_SECRET_ACCESS_KEY="sua-secret-key"
AWS_REGION="us-east-1"
AWS_S3_BUCKET="led-quotation-files"

# ======================
# APP SETTINGS
# ======================
NEXT_PUBLIC_APP_NAME="Sistema de Orçamentos LED"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

**Dica:** Para gerar secrets seguros:

```bash
# No terminal Linux/Mac
openssl rand -base64 32

# No Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

### 5. Execute as Migrations do Banco de Dados

```bash
# Gerar o Prisma Client
npm run prisma:generate

# Executar migrations (criar tabelas)
npm run prisma:migrate
```

Se solicitado um nome para a migration, use algo descritivo como: `initial_setup`

### 6. (Opcional) Visualize o Banco de Dados

```bash
npm run prisma:studio
```

Isso abrirá o Prisma Studio em http://localhost:5555 onde você pode visualizar e editar dados.

### 7. Inicie o Servidor de Desenvolvimento

```bash
npm run dev
```

Acesse: **http://localhost:3000**

---

## 🔧 Configurações Adicionais

### API de Busca de Imagens (Unsplash)

1. Acesse: https://unsplash.com/developers
2. Crie uma aplicação
3. Copie o **Access Key**
4. Cole no `.env` em `UNSPLASH_ACCESS_KEY`

**Alternativas:**
- Pexels API - https://www.pexels.com/api/
- Pixabay API - https://pixabay.com/api/docs/
- Google Custom Search - https://developers.google.com/custom-search

### WhatsApp Business API

O sistema suporta várias implementações de WhatsApp:

#### Opção 1: Evolution API (Recomendado)
```bash
# Docker
docker run -d \
  --name evolution-api \
  -p 8080:8080 \
  atendai/evolution-api

# Configure no .env
WHATSAPP_API_URL="http://localhost:8080"
```

#### Opção 2: WPPConnect
```bash
npm install @wppconnect-team/wppconnect
```

#### Opção 3: Baileys
```bash
npm install @whiskeysockets/baileys
```

### CEP API

O sistema usa a API pública ViaCEP por padrão (sem necessidade de configuração).

Alternativas:
- BrasilAPI - https://brasilapi.com.br/docs#tag/CEP
- API CEP - https://apicep.com/
- Postmon - http://postmon.com.br/

### Armazenamento de Arquivos (S3)

Para armazenar PDFs e imagens em produção:

#### AWS S3
```bash
# Configure no .env
AWS_ACCESS_KEY_ID="sua-access-key"
AWS_SECRET_ACCESS_KEY="sua-secret-key"
AWS_REGION="us-east-1"
AWS_S3_BUCKET="led-quotation-files"
```

#### DigitalOcean Spaces (compatível com S3)
```bash
AWS_ACCESS_KEY_ID="sua-spaces-key"
AWS_SECRET_ACCESS_KEY="sua-spaces-secret"
AWS_REGION="nyc3"
AWS_S3_BUCKET="seu-space-name"
# Adicione endpoint personalizado no código
```

#### Cloudflare R2 (sem custos de egress)
```bash
AWS_ACCESS_KEY_ID="sua-r2-access-key"
AWS_SECRET_ACCESS_KEY="sua-r2-secret-key"
AWS_REGION="auto"
AWS_S3_BUCKET="seu-bucket-r2"
```

---

## 🏗️ Build para Produção

### Build Local

```bash
# Build
npm run build

# Testar build
npm run start
```

### Deploy no Vercel (Recomendado)

1. Instale a CLI do Vercel:
```bash
npm i -g vercel
```

2. Deploy:
```bash
vercel
```

3. Configure variáveis de ambiente no dashboard do Vercel

4. Configure o banco de dados:
   - Recomendamos Supabase ou Neon para PostgreSQL serverless
   - Configure `DATABASE_URL` nas variáveis de ambiente

### Deploy no Railway

1. Acesse https://railway.app
2. Crie novo projeto
3. Conecte repositório GitHub
4. Adicione PostgreSQL plugin
5. Configure variáveis de ambiente
6. Deploy automático!

### Deploy com Docker

```dockerfile
# Dockerfile já incluído no projeto
docker build -t led-quotation-saas .
docker run -p 3000:3000 led-quotation-saas
```

---

## 🗄️ Seeding (Dados Iniciais)

Crie um arquivo `prisma/seed.ts` para popular dados iniciais:

```typescript
import { PrismaClient } from '@prisma/client'
import { hashPassword } from '../src/lib/auth'

const prisma = new PrismaClient()

async function main() {
  // Criar loja demo
  const store = await prisma.store.create({
    data: {
      storeName: 'Loja Demo LED',
      cnpj: '00.000.000/0001-00',
      legalName: 'Demo LED Iluminação LTDA',
      email: 'contato@demoled.com',
      phone: '(11) 98765-4321',
      brandColor: '#3B82F6',
    },
  })

  // Criar usuário admin
  const hashedPassword = await hashPassword('admin123')
  await prisma.user.create({
    data: {
      storeId: store.id,
      name: 'Admin Demo',
      email: 'admin@demoled.com',
      passwordHash: hashedPassword,
      role: 'admin',
    },
  })

  console.log('✅ Seed concluído!')
}

main()
  .catch((e) => {
    console.error(e)
    process.exit(1)
  })
  .finally(async () => {
    await prisma.$disconnect()
  })
```

Execute:
```bash
npx ts-node prisma/seed.ts
```

---

## 🐛 Troubleshooting

### Erro: "Can't reach database server"

**Solução:**
- Verifique se o PostgreSQL está rodando
- Confirme a `DATABASE_URL` no `.env`
- Teste a conexão: `psql "postgresql://usuario:senha@localhost:5432/led_quotation_saas"`

### Erro: "Module not found"

**Solução:**
```bash
rm -rf node_modules package-lock.json
npm install
```

### Erro no Prisma Generate

**Solução:**
```bash
npx prisma generate
npx prisma migrate reset  # ⚠️ Apaga dados!
```

### Puppeteer não funciona no Docker/Linux

**Solução:**
```bash
# Instale dependências do Chrome
apt-get update
apt-get install -y chromium
```

---

## 📊 Monitoramento

### Logs de Desenvolvimento
```bash
# Prisma query logs já estão habilitados no dev
# Veja em lib/prisma.ts
```

### Produção
- Use serviços como:
  - **Sentry** - Error tracking
  - **LogRocket** - Session replay
  - **Datadog** - Monitoring completo

---

## 🔒 Segurança em Produção

### Checklist Pré-Deploy

- [ ] Alterar `JWT_SECRET` e `NEXTAUTH_SECRET`
- [ ] Usar HTTPS (SSL/TLS)
- [ ] Configurar CORS adequadamente
- [ ] Validar todas as entradas de usuário
- [ ] Implementar rate limiting
- [ ] Configurar backup automático do banco
- [ ] Habilitar logs de auditoria
- [ ] Revisar permissões de banco de dados

---

## 📈 Performance

### Otimizações Recomendadas

1. **Next.js Image Optimization**
   - Já configurado no `next.config.js`

2. **Database Indexing**
   - Índices já criados no schema Prisma

3. **Caching**
   - Implemente Redis para cache de sessões
   - Use Next.js ISR para páginas estáticas

4. **CDN**
   - Use Vercel Edge Network (automático)
   - Ou CloudFlare para assets

---

## ✅ Verificação Final

Após configurar tudo, verifique:

```bash
# 1. Database está acessível
npm run prisma:studio

# 2. Build funciona
npm run build

# 3. Tests (se implementados)
npm test

# 4. Lint passa
npm run lint
```

---

## 🆘 Suporte

Problemas? Veja:

1. Documentação: `README.md`
2. Issues no GitHub
3. Discussões da comunidade
4. Email: support@example.com

---

**Pronto! Seu sistema está configurado e rodando. Boa sorte! 🚀**
