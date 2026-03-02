# 🧪 Guia de Teste - Sistema de Orçamentos LED

## 📋 Pré-requisitos

Antes de começar o teste, certifique-se de ter:

1. ✅ Node.js 18+ instalado
2. ✅ PostgreSQL rodando
3. ✅ Dependências instaladas (`npm install`)
4. ✅ Database configurado (migrations rodadas)
5. ✅ Arquivo `.env` configurado

---

## 🚀 Passo a Passo para Testar

### **1. Preparar o Ambiente**

```bash
# 1. Entre no diretório do projeto
cd led-quotation-saas

# 2. Instale as dependências (se ainda não instalou)
npm install

# 3. Copie o arquivo de exemplo de ambiente
cp .env.example .env

# 4. Edite o .env e configure o banco de dados
# DATABASE_URL="postgresql://usuario:senha@localhost:5432/led_quotation_saas"
```

### **2. Configurar o Banco de Dados**

```bash
# Gerar Prisma Client
npm run prisma:generate

# Executar migrations (criar tabelas)
npm run prisma:migrate

# Quando solicitado nome da migration, digite: "initial_setup"
```

### **3. Iniciar o Servidor**

```bash
# Iniciar em modo desenvolvimento
npm run dev

# Aguarde aparecer:
# ✓ Ready in 2.5s
# ○ Local: http://localhost:3000
```

---

## 🧪 Teste do Fluxo Completo

### **PASSO 1: Cadastro de Lojista** 📝

1. Abra o navegador: **http://localhost:3000/login**

2. Clique em **"Cadastrar"**

3. Preencha:
   - **Nome:** João Silva
   - **Email:** joao@lojaled.com
   - **Senha:** senha123
   - **Confirmar Senha:** senha123

4. Clique em **"Criar Conta"**

**✅ Resultado Esperado:**
- Sistema cria conta
- Redireciona para `/onboarding/store-profile`
- Barra de progresso: **[1] → 2 → 3**

---

### **PASSO 2: Configurar Perfil da Loja** 🏪

**Você está em:** `/onboarding/store-profile`

#### **2.1 Dados Básicos**

Preencha:
- **Nome da Loja:** LED Premium Iluminação
- **CNPJ:** 12.345.678/0001-90 (formatação automática)
- **Razão Social:** LED Premium Iluminação LTDA
- **Tipo de Empresa:** ME - Microempresa
- **Email Comercial:** contato@ledpremium.com
- **Telefone:** (11) 98765-4321 (formatação automática)

#### **2.2 Endereço**

- **CEP:** 01310-100
  - ⏳ **Aguarde:** Sistema busca automaticamente!
  - ✅ **Resultado:** Rua, Bairro, Cidade, Estado preenchidos
- **Número:** 1000
- **Complemento:** Sala 10
- **Bairro:** (já preenchido)
- **Cidade:** (já preenchido)
- **Estado:** (já preenchido)

#### **2.3 Cor da Marca**

- Clique no seletor de cor
- Escolha uma cor (ex: **#FF5733** - laranja)
- Veja o código hex atualizar

#### **2.4 Logo (Opcional)**

- Clique em "Escolher Logo"
- Selecione uma imagem do seu computador
- ✅ Preview aparece

**Clique em "Continuar →"**

**✅ Resultado Esperado:**
- Dados salvos no banco
- Redireciona para `/onboarding/first-client`
- Barra de progresso: **✓ → [2] → 3**

---

### **PASSO 3: Cadastrar Primeiro Cliente** 👥

**Você está em:** `/onboarding/first-client`

#### **3.1 Dados do Cliente**

Preencha:
- **Nome do Cliente:** Construtora ABC Ltda
- **CPF ou CNPJ:** 98.765.432/0001-00 (formatação automática)
- **Tipo de Cliente:** PERFIL ENGENHARIA
- **Email:** contato@construtorabc.com
- **Celular:** (11) 91234-5678

#### **3.2 Margem de Lucro**

- Mova o slider para: **30%**
- Veja o número grande atualizar

#### **3.3 Endereço (Opcional)**

- **CEP:** 04101-300
  - ⏳ Sistema busca automaticamente
- **Número:** 456
- **Complemento:** Andar 2

**Clique em "Continuar →"**

**✅ Resultado Esperado:**
- Cliente salvo no banco
- Redireciona para `/onboarding/first-quotation`
- Barra de progresso: **✓ → ✓ → [3]**

---

### **PASSO 4: Criar Primeiro Orçamento** 📄

**Você está em:** `/onboarding/first-quotation`

**Info exibida:**
```
Cliente: Construtora ABC Ltda
📧 contato@construtorabc.com | 📱 (11) 91234-5678 | 💰 Margem: 30%
```

#### **4.1 Dados da Obra**

**🎯 USE O ENTER PARA NAVEGAR!**

1. **Nome da Obra:** "REFORMA ESCRITÓRIO - 3º ANDAR"
   - Pressione **ENTER**

2. **Endereço:** "Av. Paulista, 1000 - São Paulo/SP"
   - Pressione **ENTER**

3. **Forma de Pagamento:** PIX (já selecionado)
   - Pressione **ENTER**

#### **4.2 Adicionar Produtos - TEXTO LIVRE!**

**💡 Não precisa cadastrar produto antes!**

**Produto 1:**
```
Descrição: Painel LED embutir 36W 60x60cm branco frio
[ENTER]
Ambiente: SALA 01
[ENTER]
Código: (deixe vazio ou digite algo)
[ENTER]
Marca: Intral
[ENTER]
Quantidade: 12
[ENTER]
Valor Unitário: 78.50

Total calculado: R$ 942,00

Clique "+ Adicionar"
```

**Produto 2:**
```
Descrição: Fita LED 5050 RGB 5m com controle remoto
[ENTER]
Ambiente: RECEPÇÃO
[ENTER]
Código: (vazio)
[ENTER]
Marca: (vazio)
[ENTER]
Quantidade: 3
[ENTER]
Valor Unitário: 145.00

Total calculado: R$ 435,00

Clique "+ Adicionar"
```

**Produto 3:**
```
Descrição: Spot LED direcionável 7W 3000K
[ENTER]
Ambiente: CORREDOR
[ENTER]
Código: (vazio)
[ENTER]
Marca: Avant
[ENTER]
Quantidade: 20
[ENTER]
Valor Unitário: 32.90

Total calculado: R$ 658,00

Clique "+ Adicionar"
```

#### **4.3 Lista de Itens**

**Você verá:**
```
Nº | Produto                                | Ambiente  | Marca  | Qtd | Vlr. Und  | Total     | Ações
1  | Painel LED embutir 36W...              | SALA 01   | Intral | 12  | R$ 78,50  | R$ 942,00 | [💾 Salvar] [🗑️ Remover]
2  | Fita LED 5050 RGB...                   | RECEPÇÃO  | -      | 3   | R$ 145,00 | R$ 435,00 | [💾 Salvar] [🗑️ Remover]
3  | Spot LED direcionável...               | CORREDOR  | Avant  | 20  | R$ 32,90  | R$ 658,00 | [💾 Salvar] [🗑️ Remover]

VALOR TOTAL: R$ 2.035,00
```

#### **4.4 (Opcional) Aplicar Margem**

- Clique em **"Aplicar Margem (30%)"**
- ✅ Todos os valores aumentam 30%
- **NOVO TOTAL:** R$ 2.645,50

#### **4.5 (Opcional) Salvar Produto no Catálogo**

- Clique em **"💾 Salvar"** no produto 1
- ✅ Mensagem: "Produto salvo no catálogo!"
- Status muda para **"✓ Salvo"**

#### **4.6 Finalizar**

**Clique em "✓ Finalizar Configuração"**

**✅ Resultado Esperado:**
- Orçamento criado no banco
  - Número: 1
  - Versão: v001
  - Status: draft
- Itens salvos
- Histórico criado
- Redireciona para `/dashboard?welcome=true`

---

### **PASSO 5: Dashboard** 🎉

**Você está em:** `/dashboard`

**Mensagem de boas-vindas (5 segundos):**
```
🎉 Parabéns!
Sua loja foi configurada com sucesso!
```

**Dashboard mostra:**
- ✅ Total de Clientes: **1**
- ✅ Orçamentos: **1**
- ✅ Valor Total: **R$ 2.645,50** (com margem)

**Ações Rápidas:**
- 📄 Novo Orçamento
- 👥 Novo Cliente
- 💡 Novo Produto

---

## 🎯 Verificação no Banco de Dados

### **Via Prisma Studio**

```bash
npm run prisma:studio
```

Acesse: **http://localhost:5555**

**Verifique:**

1. **stores** → 1 registro
   - storeName: "LED Premium Iluminação"
   - cnpj: "12.345.678/0001-90"
   - brandColor: "#FF5733"

2. **users** → 1 registro
   - name: "João Silva"
   - email: "joao@lojaled.com"
   - role: "admin"

3. **clients** → 1 registro
   - name: "Construtora ABC Ltda"
   - marginPercent: 30

4. **client_types** → 1 registro
   - name: "PERFIL ENGENHARIA"

5. **quotations** → 1 registro
   - quotationNumber: 1
   - version: "v001"
   - projectName: "REFORMA ESCRITÓRIO - 3º ANDAR"
   - totalValue: 2645.50

6. **quotation_items** → 3 registros
   - Item 1: Painel LED...
   - Item 2: Fita LED...
   - Item 3: Spot LED...

7. **environments** → 3 registros
   - SALA 01
   - RECEPÇÃO
   - CORREDOR

8. **quotation_version_history** → 1 registro
   - version: "v001"
   - snapshotJson: (JSON completo)

---

## ✅ Checklist de Sucesso

- [ ] Cadastro funcionou
- [ ] Redirecionamento para perfil da loja
- [ ] Busca de CEP funcionou
- [ ] Formatação automática (CNPJ, telefone) funcionou
- [ ] Loja foi salva
- [ ] Redirecionamento para cliente
- [ ] Cliente foi salvo
- [ ] Margem foi configurada
- [ ] Redirecionamento para orçamento
- [ ] Navegação por ENTER funcionou
- [ ] Produtos foram adicionados sem cadastro prévio
- [ ] Cálculo de totais correto
- [ ] Margem foi aplicada corretamente
- [ ] Botão "Salvar no Catálogo" funcionou
- [ ] Orçamento foi criado (v001)
- [ ] Redirecionamento para dashboard
- [ ] Mensagem de boas-vindas apareceu
- [ ] Estatísticas corretas no dashboard

---

## 🐛 Troubleshooting

### **Erro: "Cannot connect to database"**
```bash
# Verifique se PostgreSQL está rodando
# Linux/Mac:
sudo systemctl status postgresql

# Teste a conexão
psql -U usuario -d led_quotation_saas
```

### **Erro: "Prisma Client not found"**
```bash
npm run prisma:generate
```

### **Erro: "Table does not exist"**
```bash
npm run prisma:migrate
```

### **Erro 401 Unauthorized**
- Limpe localStorage do navegador (F12 → Application → Local Storage → Clear)
- Faça login novamente

### **CEP não preenche automaticamente**
- Verifique conexão com internet
- API ViaCEP pode estar temporariamente indisponível
- Preencha manualmente

---

## 📊 Tempo Esperado

- **Preparação inicial:** 5 minutos
- **Cadastro:** 30 segundos
- **Perfil da Loja:** 1-2 minutos
- **Cliente:** 1 minuto
- **Orçamento:** 2-3 minutos
- **TOTAL:** ~8-10 minutos

---

## 🎯 Próximos Testes

Após completar o fluxo básico, teste:

1. **Logout e Login novamente**
   - Deve ir direto para dashboard
   - Não mostrar onboarding

2. **Criar segundo cliente**
   - Dashboard → "Novo Cliente"
   - Salvar e voltar

3. **Criar segundo orçamento**
   - Dashboard → "Novo Orçamento"
   - Escolher cliente existente
   - Adicionar produtos diferentes

4. **Editar orçamento**
   - Abrir orçamento criado
   - Fazer alteração
   - Salvar → deve criar v002

---

**Boa sorte no teste! 🚀**

**Última atualização:** 2026-03-02
