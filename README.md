# Sistema SaaS de Orçamentos - Iluminação LED e Elétrica

Sistema completo multi-tenant para gestão de orçamentos de iluminação LED e elétrica. Inclui gestão de clientes, produtos, orçamentos com versionamento, geração de PDF, envio por WhatsApp/Email, portal do cliente, e muito mais.

## 🚀 Funcionalidades Principais

### Multi-tenant (SaaS)
- Cada loja tem sua própria instância isolada
- Logo personalizada por loja
- Dados comerciais próprios (CNPJ, endereço, contatos)
- Sistema de convites para novos lojistas
- Painel administrativo central

### Gestão de Clientes
- Cadastro completo com CPF/CNPJ, email, telefone
- Tipos de cliente personalizados (Engenharia, Arquiteto, Lojista, etc.)
- Margem de lucro personalizada por cliente
- Busca automática de endereço por CEP
- Histórico de orçamentos por cliente

### Gestão de Produtos
- Catálogo completo de produtos
- **Busca inteligente de imagens** na web ao cadastrar produtos
- Código automático ou manual
- Marca, custo base, descrição
- Cadastro inline (sem sair da tela de orçamento)

### Sistema de Orçamentos
- **Versionamento automático** (v001, v002, v003...)
- Mesmo número de orçamento para todas as versões
- Navegação completa por ENTER (super produtivo!)
- Cadastro inline de clientes, produtos, ambientes
- Busca inteligente de produtos ao adicionar itens
- Auto-cálculo de valores e totais
- **Auto-save** - nunca perde dados

### Geração e Envio de PDF
- PDFs profissionais e personalizados
- Envio por WhatsApp
- Envio por Email
- Download local
- Impressão direta
- Nome do arquivo: `[Nome da Obra] - Nº #[XXX] - v[YYY].pdf`

### Portal do Cliente
- Acesso via link único e seguro
- Visualização de orçamentos
- Comentários por item
- Feedback de preços
- Aprovação ou solicitação de alterações
- Histórico de versões

### Integrações
- **WhatsApp Business API** - envio automático
- **API de CEP** (ViaCEP) - busca de endereço
- **Busca de Imagens** (Unsplash) - para produtos
- Armazenamento em nuvem (S3 compatível)

---

## 📋 Requisitos

- Node.js 18+
- PostgreSQL 14+
- npm ou yarn

---

## 🛠️ Instalação

### 1. Clone o repositório

```bash
git clone <repository-url>
cd led-quotation-saas
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure as variáveis de ambiente

```bash
cp .env.example .env
```

Edite o arquivo `.env` e configure:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/led_quotation_saas"

# JWT Secret (use um valor forte em produção)
JWT_SECRET="your-super-secret-jwt-key-change-in-production"

# Unsplash (opcional - para busca de imagens)
UNSPLASH_ACCESS_KEY="your-unsplash-access-key"

# Outros...
```

### 4. Configure o banco de dados

```bash
# Gerar Prisma Client
npm run prisma:generate

# Executar migrations
npm run prisma:migrate

# (Opcional) Abrir Prisma Studio para visualizar dados
npm run prisma:studio
```

### 5. Inicie o servidor de desenvolvimento

```bash
npm run dev
```

Acesse: http://localhost:3000

---

## 🏗️ Estrutura do Projeto

```
led-quotation-saas/
├── prisma/
│   └── schema.prisma          # Schema do banco de dados
├── public/                     # Arquivos estáticos
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── api/               # API Routes
│   │   ├── dashboard/         # Dashboard pages
│   │   ├── login/             # Login page
│   │   ├── globals.css        # Estilos globais
│   │   ├── layout.tsx         # Layout raiz
│   │   └── page.tsx           # Página inicial
│   ├── components/            # Componentes React
│   │   ├── ui/               # Componentes de UI
│   │   ├── forms/            # Formulários
│   │   └── layouts/          # Layouts
│   ├── lib/                   # Bibliotecas e utilitários
│   │   ├── prisma.ts         # Prisma client
│   │   ├── auth.ts           # Autenticação JWT
│   │   ├── utils.ts          # Funções utilitárias
│   │   ├── cep.ts            # Integração CEP
│   │   ├── image-search.ts   # Busca de imagens
│   │   ├── whatsapp.ts       # Integração WhatsApp
│   │   └── pdf-generator.ts  # Geração de PDF
│   ├── types/                 # TypeScript types
│   └── hooks/                 # React hooks customizados
├── .env.example               # Exemplo de variáveis de ambiente
├── next.config.js             # Configuração Next.js
├── tailwind.config.ts         # Configuração Tailwind
├── tsconfig.json              # Configuração TypeScript
└── package.json
```

---

## 📊 Modelo de Dados (Database Schema)

### Principais Tabelas

- **stores** - Lojas (tenants)
- **users** - Usuários/lojistas
- **clients** - Clientes das lojas
- **client_types** - Tipos de cliente
- **products** - Catálogo de produtos
- **environments** - Ambientes (sala, cozinha, etc.)
- **payment_methods** - Formas de pagamento
- **quotations** - Orçamentos
- **quotation_items** - Itens dos orçamentos
- **quotation_version_history** - Histórico de versões
- **quotation_comments** - Comentários (lojista + cliente)
- **generated_pdfs** - PDFs gerados
- **quotation_sends** - Envios (Email/WhatsApp)

---

## 🎯 Fluxo de Uso

### 1. Cadastro da Loja
1. Admin cria nova loja
2. Lojista recebe convite por email
3. Define senha e configura dados comerciais
4. Faz upload do logo
5. Escolhe cor principal (tema automático)

### 2. Cadastro de Cliente
1. Acessa "Clientes" > "Novo Cliente"
2. Preenche dados (nome, CPF/CNPJ, email, telefone)
3. Define tipo e margem personalizada
4. Digita CEP → endereço preenchido automaticamente
5. Salva

### 3. Cadastro de Produto
1. Acessa "Produtos" > "Novo Produto"
2. Digita descrição do produto
3. **Sistema busca 5 imagens relacionadas na web**
4. Seleciona a imagem desejada
5. Preenche código, marca, custo
6. Salva no catálogo

### 4. Criar Orçamento (Fluxo Principal)

**Navegação por ENTER:**

1. Nome da obra → ENTER
2. Seleciona cliente (ou cria inline) → ENTER
3. Tipo de cliente → ENTER
4. Margem → ENTER
5. Forma de pagamento → ENTER
6. Ambiente (opcional) → ENTER

**Adicionar Produtos - 2 formas:**

**Opção 1: Selecionar do catálogo**
- Busca produtos
- Marca checkbox
- Adiciona à lista

**Opção 2: Adicionar novo (Busca Inteligente)**
1. Descrição → começa a digitar
2. Sistema busca produtos similares na WEB em tempo real
3. Seleciona ou continua digitando
4. ENTER → Ambiente
5. ENTER → Código
6. ENTER → Marca
7. ENTER → Quantidade
8. ENTER → Valor Unitário
9. Total calculado automaticamente
10. ENTER → Nova linha
11. Opção: "Salvar no catálogo"

**Finalizar:**
- Botão "Ativar Margem" → aplica margem do cliente
- Sistema salva como v001
- Auto-save em intervalos

### 5. Gerar e Enviar PDF

1. Clica "Gerar PDF" no orçamento
2. Sistema gera PDF profissional
3. Modal de envio com opções:
   - 📱 **Enviar WhatsApp** → envia para celular do cliente
   - 📧 **Enviar Email** → envia para email do cliente
   - 💾 **Baixar** → download local
   - 🖨️ **Imprimir** → imprime direto

### 6. Versionamento

1. Cliente recebe orçamento v001
2. Solicita alteração
3. Lojista edita orçamento
4. Ao salvar → cria v002 automaticamente
5. Mesmo número de orçamento (#503)
6. Histórico completo mantido
7. Última versão sempre no topo

### 7. Portal do Cliente

1. Cliente recebe link por WhatsApp/Email
2. Acessa orçamento sem login
3. Visualiza itens e valores
4. Adiciona comentários por item:
   - "Muito caro, pode reduzir?"
   - "Produto incorreto, preciso outro"
5. Lojista recebe notificação
6. Lojista ajusta e cria nova versão
7. Envia v002 para cliente

---

## 🎨 Temas e Personalização

### Sistema de Cores Automático

O sistema usa **1 COR PRINCIPAL** definida pela loja e gera automaticamente:

- Variações de tom (claro, médio, escuro)
- Cores de contraste para textos (acessibilidade WCAG)
- Cores secundárias complementares
- Backgrounds neutros
- Garantia de legibilidade

**Benefício:** Design sempre profissional, configuração em segundos!

---

## 🔐 Segurança

- Autenticação JWT
- Isolamento multi-tenant completo
- Hash de senhas com bcrypt
- Validação de dados em todas as camadas
- Proteção contra SQL Injection (Prisma ORM)
- HTTPS obrigatório em produção

---

## 📱 API Endpoints (Exemplos)

### Autenticação
```
POST /api/auth/login
POST /api/auth/register
POST /api/auth/refresh
```

### Clientes
```
GET    /api/clients
POST   /api/clients
GET    /api/clients/:id
PUT    /api/clients/:id
DELETE /api/clients/:id
```

### Produtos
```
GET    /api/products
POST   /api/products
POST   /api/products/search-images
GET    /api/products/:id
PUT    /api/products/:id
DELETE /api/products/:id
```

### Orçamentos
```
GET    /api/quotations
POST   /api/quotations
GET    /api/quotations/:id
PUT    /api/quotations/:id
POST   /api/quotations/:id/generate-pdf
POST   /api/quotations/:id/send-whatsapp
POST   /api/quotations/:id/send-email
GET    /api/quotations/:id/versions
```

### Utilitários
```
GET /api/cep/:cep
```

---

## 🚀 Deploy

### Produção com Vercel

```bash
# 1. Instalar Vercel CLI
npm i -g vercel

# 2. Deploy
vercel

# 3. Configurar variáveis de ambiente no Vercel dashboard
# 4. Configurar banco de dados PostgreSQL (Supabase, Neon, Railway, etc.)
```

### Produção com Docker

```bash
# Build
docker build -t led-quotation-saas .

# Run
docker run -p 3000:3000 led-quotation-saas
```

---

## 🧪 Desenvolvimento

### Scripts úteis

```bash
# Desenvolvimento
npm run dev

# Build de produção
npm run build
npm run start

# Prisma
npm run prisma:generate   # Gerar Prisma Client
npm run prisma:migrate    # Executar migrations
npm run prisma:studio     # Abrir Prisma Studio

# Lint
npm run lint
```

---

## 📝 Licença

MIT License - veja LICENSE para detalhes.

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

---

## 📞 Suporte

Para dúvidas ou suporte:
- Abra uma issue no GitHub
- Email: support@example.com

---

## ✨ Principais Diferenciais

✅ Multi-tenant (SaaS) - múltiplas lojas independentes
✅ Navegação por ENTER - super produtivo
✅ Cadastro inline - nunca sai da tela principal
✅ Busca inteligente de produtos na web - acelera criação
✅ Busca inteligente de imagens - produtos com foto automaticamente
✅ Versionamento automático - histórico completo
✅ Auto-save - nunca perde dados
✅ Portal do cliente - interação e feedback
✅ Envio multi-canal - WhatsApp + Email + Download
✅ CEP inteligente - auto-preenchimento
✅ Cálculo automático - valores e totais
✅ Margem personalizada - por cliente
✅ Design moderno e profissional - PDFs de qualidade
✅ Tema personalizado - 1 cor principal gera tema completo

---

**Desenvolvido com ❤️ usando Next.js, TypeScript, Prisma, TailwindCSS e Puppeteer**
