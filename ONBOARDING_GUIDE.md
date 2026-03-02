# Guia de Onboarding - Sistema de Orçamentos LED

## 🎯 Fluxo Completo do Usuário

Este guia descreve o fluxo completo de onboarding (integração) que o lojista segue ao usar o sistema pela primeira vez.

---

## 📝 Passo a Passo

### **PASSO 1: Login ou Cadastro**
**Tela:** `/login`

O lojista começa na tela de login/cadastro.

#### Opção A: Cadastro (Novo Lojista)
1. Clica em "Cadastrar"
2. Preenche:
   - Nome Completo
   - Email
   - Senha (mínimo 6 caracteres)
   - Confirmar Senha
3. Clica em "Criar Conta"
4. Sistema cria:
   - Conta do usuário
   - Loja vazia (sem configuração)
   - Token JWT de autenticação
5. **Redireciona para:** `/onboarding/store-profile`

#### Opção B: Login (Lojista Existente)
1. Preenche email e senha
2. Clica em "Entrar"
3. Sistema verifica:
   - Se loja está configurada → vai para `/dashboard`
   - Se loja NÃO está configurada → vai para `/onboarding/store-profile`

---

### **PASSO 2: Configurar Perfil da Loja**
**Tela:** `/onboarding/store-profile`

**Progresso:** [1] → 2 → 3

O lojista configura todos os dados comerciais da loja.

#### Seções do Formulário:

**1. Logo da Loja (Opcional)**
- Upload de imagem (PNG, JPG, SVG)
- Máximo 2MB
- Exibida em orçamentos e PDFs

**2. Dados Básicos (Obrigatórios)**
- Nome da Loja
- CNPJ (formatação automática: 00.000.000/0001-00)
- Razão Social
- Tipo de Empresa (MEI, ME, EPP, LTDA, SA)
- Email Comercial
- Telefone/WhatsApp (formatação automática)

**3. Endereço Comercial (Obrigatório)**
- CEP → **Busca automática** ao digitar 8 dígitos!
- Rua (preenchida automaticamente)
- Número
- Complemento
- Bairro (preenchido automaticamente)
- Cidade (preenchida automaticamente)
- Estado (preenchido automaticamente)

**4. Personalização**
- Cor Principal da Marca
  - Escolhe UMA cor (ex: #3B82F6)
  - Sistema gera tema completo automaticamente:
    - Cores de contraste
    - Tons claros/escuros
    - Garantia de acessibilidade

#### Ações:
- **Voltar** → Retorna para `/login`
- **Continuar** → Salva dados e vai para `/onboarding/first-client`

**Dados salvos:**
- Tabela `stores`
- Logo (se enviado)
- Tema gerado a partir da cor principal

---

### **PASSO 3: Cadastrar Primeiro Cliente**
**Tela:** `/onboarding/first-client`

**Progresso:** ✓ → [2] → 3

O lojista cadastra o primeiro cliente da loja.

#### Seções do Formulário:

**1. Dados Básicos (Obrigatórios)**
- Nome do Cliente / Empresa
- CPF ou CNPJ (opcional, formatação automática)
- Tipo de Cliente (dropdown):
  - PERFIL ENGENHARIA
  - Arquiteto
  - Lojista
  - Construtor
  - Cliente Final
  - Revendedor
- Email (opcional - usado para enviar PDFs)
- Celular/WhatsApp (opcional - usado para enviar orçamentos)

**2. Configuração de Preços**
- **Margem de Lucro (%)**
  - Slider de 0% a 100%
  - Valor padrão: 30%
  - Exibição visual com número grande
  - Será aplicada automaticamente aos orçamentos

**3. Endereço (Opcional)**
- CEP → **Busca automática**
- Rua, Número, Complemento
- Bairro, Cidade, Estado

#### Ações:
- **Pular (fazer depois)** → Vai direto para `/dashboard`
- **Voltar** → Retorna para `/onboarding/store-profile`
- **Continuar** → Salva cliente e vai para `/onboarding/first-quotation`

**Dados salvos:**
- Tabela `clients`
- Tipo de cliente (tabela `client_types` se novo)
- ID do cliente salvo no `localStorage` para usar no próximo passo

---

### **PASSO 4: Criar Primeiro Orçamento**
**Tela:** `/onboarding/first-quotation`

**Progresso:** ✓ → ✓ → [3]

O lojista cria seu primeiro orçamento usando o cliente cadastrado.

#### Informações Exibidas:
```
Cliente: [Nome do Cliente]
📧 [Email] | 📱 [Telefone] | 💰 Margem: [XX]%
```

#### Seções do Formulário:

**1. Dados da Obra**
**NAVEGAÇÃO POR ENTER ATIVA!**

- **Nome da Obra** (obrigatório)
  - Ex: "P209 - SOCICAM BARRETOS"
  - Pressione ENTER → vai para próximo campo

- **Endereço da Obra** (opcional)
  - Ex: "Rua Barretos, 500 - Barretos/SP"
  - Pressione ENTER → vai para próximo campo

- **Forma de Pagamento**
  - PIX (padrão)
  - Cartão de Crédito
  - Boleto - À Vista
  - Boleto - 28 dias
  - Boleto - 58 dias
  - Pressione ENTER → vai para adicionar produtos

**2. Adicionar Produtos**
**NAVEGAÇÃO POR ENTER EM TODOS OS CAMPOS!**

Campos em sequência (todos com ENTER):
1. **Nome do Produto** (obrigatório) → ENTER
2. **Ambiente** (padrão: "SALA 01") → ENTER
3. **Código** (opcional) → ENTER
4. **Marca** (opcional) → ENTER
5. **Quantidade** (padrão: 1) → ENTER
6. **Valor Unitário** (obrigatório)
7. **Total Calculado Automaticamente**
8. Botão **+ Adicionar**

**Fluxo:**
```
Digite produto → ENTER → Digite ambiente → ENTER →
Digite código → ENTER → Digite marca → ENTER →
Digite quantidade → ENTER → Digite valor →
Clique Adicionar (ou pressione botão)
```

**Botão Especial:**
- **Aplicar Margem ([XX]%)**
  - Aplica margem do cliente a TODOS os itens
  - Recalcula valores automaticamente
  - Exibe mensagem de sucesso

**3. Lista de Itens Adicionados**

Tabela com colunas:
- Nº | Produto | Ambiente | Marca | Qtd | Vlr. Und | Total | Ações

Cada linha tem:
- Botão "Remover" para excluir item

Rodapé:
- **VALOR TOTAL: R$ [TOTAL CALCULADO]**

#### Ações:
- **Pular (fazer depois)** → Vai para `/dashboard`
- **Voltar** → Retorna para `/onboarding/first-client`
- **✓ Finalizar Configuração** (botão verde)
  - Só ativo se tiver pelo menos 1 item
  - Cria orçamento com versão v001
  - Limpa `localStorage`
  - Redireciona para `/dashboard?welcome=true`

**Dados salvos:**
- Tabela `quotations` (quotationNumber sequencial, version="v001")
- Tabela `quotation_items` (todos os produtos)
- Tabela `quotation_version_history` (snapshot inicial)

---

### **PASSO 5: Dashboard**
**Tela:** `/dashboard`

**Mensagem de boas-vindas:**
```
🎉 Parabéns!
Sua loja foi configurada com sucesso!
```
(Exibida por 5 segundos se `?welcome=true`)

#### Conteúdo do Dashboard:

**Ações Rápidas:**
- 📄 Novo Orçamento
- 👥 Novo Cliente
- 💡 Novo Produto

**Estatísticas:**
- Total de Clientes: 1
- Orçamentos: 1
- Produtos: 0
- Valor Total: R$ [valor do primeiro orçamento]

**Atividades Recentes:**
- Orçamentos Recentes (lista os últimos)
- Clientes Recentes (lista os últimos)

**Links Úteis:**
- Ver todos os clientes
- Ver todos os orçamentos
- Ver catálogo de produtos
- Configurações da loja
- Conectar WhatsApp
- Central de ajuda

---

## 🎯 Recursos Especiais

### 1. **Busca Automática de CEP**
- Ao digitar 8 dígitos no campo CEP
- Sistema chama API ViaCEP
- Preenche automaticamente:
  - Rua
  - Bairro
  - Cidade
  - Estado
- Usuário só precisa digitar número e complemento

### 2. **Formatação Automática**
- **CNPJ:** 00.000.000/0001-00
- **CPF:** 000.000.000-00
- **Telefone:** (11) 98765-4321
- **CEP:** 00000-000

### 3. **Navegação por ENTER**
Ativada em todos os formulários com classe `enter-navigation`:
- ENTER = próximo campo
- TAB = próximo campo
- Shift+TAB = campo anterior
- Foco visual com anel azul

### 4. **Tema Automático**
Algoritmo de geração de tema:
```
Entrada: #3B82F6 (azul)
↓
Conversão para HSL
↓
Gera automaticamente:
- primary: cor original
- primary-foreground: contraste (preto/branco)
- secondary: -20% saturação, +20% luminosidade
- accent: +180° matiz (cor complementar)
- background, foreground, border, etc.
↓
Resultado: Tema completo e acessível!
```

### 5. **Validações em Tempo Real**
- Senhas devem coincidir
- Email válido
- Campos obrigatórios destacados
- Mensagens de erro claras

---

## 💾 Dados Persistidos

### Durante o Onboarding:
**localStorage:**
- `token` - JWT de autenticação
- `user` - Dados do usuário (id, name, email, storeId, role)
- `firstClientId` - ID do cliente criado (usado no passo 4)

### Após Completar:
**Database (PostgreSQL via Prisma):**
- `stores` - Loja configurada
- `users` - Usuário lojista
- `clients` - Primeiro cliente
- `client_types` - Tipo do cliente
- `quotations` - Primeiro orçamento
- `quotation_items` - Itens do orçamento
- `quotation_version_history` - Versão v001

---

## 🔄 Fluxo de Redirecionamento

```
/login (cadastro)
    ↓
/onboarding/store-profile
    ↓
/onboarding/first-client
    ↓
/onboarding/first-quotation
    ↓
/dashboard?welcome=true
```

**Voltar:**
Cada tela permite voltar para a anterior sem perder dados.

**Pular:**
Passos 2 e 3 podem ser pulados, indo direto para `/dashboard`.

---

## 🎨 Design e UX

### Barra de Progresso
```
Passo 1: [1] → 2 → 3  (Perfil da Loja)
Passo 2: ✓ → [2] → 3  (Primeiro Cliente)
Passo 3: ✓ → ✓ → [3] (Primeiro Orçamento)
```

### Cores:
- **Ativo:** Azul (#3B82F6)
- **Completo:** Verde (#10B981)
- **Pendente:** Cinza (#D1D5DB)

### Feedback Visual:
- Loading states em todos os botões
- Mensagens de erro em vermelho
- Mensagens de sucesso em verde
- Campos com foco destacados

---

## 🚀 Próximos Passos Após Onboarding

Usuário pode:
1. Criar mais clientes
2. Criar mais orçamentos
3. Cadastrar produtos no catálogo
4. Configurar WhatsApp
5. Gerar PDFs
6. Enviar orçamentos
7. Configurar formas de pagamento
8. Adicionar ambientes

---

## 📊 Métricas de Sucesso

**Onboarding Completo:**
- Loja configurada ✓
- Pelo menos 1 cliente ✓
- Pelo menos 1 orçamento ✓

**Taxa de Conclusão:**
- Meta: >80% dos usuários completam os 3 passos
- Tempo médio: 5-10 minutos

---

## 🐛 Tratamento de Erros

### Erros Comuns:
1. **Email já cadastrado**
   - Mensagem: "Este email já está em uso"
   - Ação: Sugerir login

2. **CNPJ inválido**
   - Validação no frontend
   - Mensagem clara

3. **CEP não encontrado**
   - Permite continuar manualmente
   - Mensagem: "CEP não encontrado, preencha manualmente"

4. **Perda de conexão**
   - Auto-retry (3 tentativas)
   - Salvar rascunho localmente

---

## 💡 Dicas para o Usuário

Exibidas durante o fluxo:
- "Use ENTER para navegar rapidamente entre os campos"
- "A margem será aplicada automaticamente aos orçamentos"
- "Escolha sua cor principal - o tema será gerado automaticamente"
- "Você pode pular e completar depois no dashboard"

---

**Última atualização:** 2026-03-02
**Versão:** 1.0.0
