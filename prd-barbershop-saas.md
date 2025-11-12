# Documento de Requisitos do Produto - SaaS para Barbearias e Salões

## 1. Visão Geral do Produto

Plataforma SaaS multi-tenant para gestão completa de barbearias e salões, focada em crescimento de receita e eficiência operacional. O sistema permite que estabelecimentos gerenciem agendamentos, finanças, profissionais, clientes e estoque em uma única plataforma integrada.

**Público-alvo:** Barbearias e salões de médio a grande porte que buscam crescimento de receita e gestão eficiente.

**Valor de mercado:** Solução completa para digitalização e automação de processos em estabelecimentos de beleza, com foco em retenção de clientes e aumento de faturamento.

## 2. Funcionalidades Principais

### 2.1 Papéis de Usuário

| Papel | Método de Registro | Permissões Principais |
|------|-------------------|---------------------|
| Administrador | Convite do sistema | Acesso completo à plataforma, configuração de planos, gestão de tenants |
| Gerente/Recepcionista | Cadastro pelo administrador do salão | Gestão de agendamentos, profissionais, clientes e relatórios |
| Profissional (Barbeiro/Cabeleireiro) | Cadastro pelo gerente | Visualizar e gerenciar próprios agendamentos, atualizar disponibilidade |
| Cliente | Auto-cadastro via site/app | Agendar serviços, visualizar histórico, gerenciar perfil |

### 2.2 Módulos de Funcionalidades

O sistema de gestão para barbearias e salões consiste nos seguintes módulos principais:

1. **Dashboard Principal**: Visão geral do negócio, métricas em tempo real, gráficos de desempenho
2. **Sistema de Agendamento Inteligente**: Calendário interativo, disponibilidade de profissionais, gestão de horários
3. **Gestão Financeira**: Controle de caixa, comissões, despesas, múltiplas formas de pagamento
4. **Gestão de Profissionais**: Perfis, desempenho, metas, controle de acesso
5. **CRM e Marketing**: Histórico de clientes, automação de aniversário, programa de fidelidade
6. **Gestão de Estoque**: Controle de produtos, alertas de estoque baixo, histórico de movimentações
7. **Configurações do Sistema**: Personalização do salão, planos de assinatura, integrações

### 2.3 Detalhes das Páginas

| Nome da Página | Módulo | Descrição das Funcionalidades |
|-----------|-------------|---------------------|
| Dashboard | Visão Geral | Exibir métricas de receita, agendamentos do dia, desempenho de profissionais, gráficos de tendências |
| Calendário | Agendamento | Visualizar agenda por dia/semana/mês, arrastar e soltar para reagendar, cores por profissional, bloqueio de horários |
| Novo Agendamento | Agendamento | Selecionar cliente, profissional, serviços, data/hora, adicionar observações, enviar confirmação automática |
| Lista de Espera | Agendamento | Gerenciar lista de espera, notificações automáticas quando houver cancelamento, priorização por data |
| Financeiro | Financeiro | Registrar entradas/saídas, visualizar fluxo de caixa, calcular comissões automaticamente, gerar DRE |
| PDV | Financeiro | Venda rápida de produtos, múltiplas formas de pagamento, emissão de recibos, integração com agendamentos |
| Profissionais | Profissional | Cadastrar/editar profissionais, definir comissões, configurar horários de trabalho, acompanhar metas |
| Clientes | CRM | Visualizar histórico completo, aniversários, preferências, programa de fidelidade, segmentação para campanhas |
| Estoque | Inventário | Cadastrar produtos, controlar entradas/saídas, alertas automáticos de reposição, relatório de movimentação |
| Relatórios | Análise | Gerar relatórios de desempenho, financeiros, de clientes, exportar em PDF/Excel, gráficos interativos |
| Configurações | Sistema | Personalizar informações do salão, configurar notificações, gerenciar assinatura, integrar WhatsApp/SMS |
| Landing Page | Marketing | Página pública para agendamento online, lista de serviços, disponibilidade em tempo real, checkout simplificado |

## 3. Fluxos de Processo Principal

### Fluxo do Cliente
1. Cliente acessa landing page do salão
2. Seleciona serviço desejado
3. Escolhe profissional (opcional)
4. Visualiza disponibilidade em tempo real
5. Realiza agendamento com dados pessoais
6. Recebe confirmação por WhatsApp/SMS
7. Recebe lembrete automático antes do horário

### Fluxo do Profissional
1. Profissional acessa dashboard
2. Visualiza agenda do dia/semana
3. Atualiza disponibilidade conforme necessário
4. Gerencia próprios agendamentos
5. Marca conclusão de serviços
6. Visualiza comissões acumuladas

### Fluxo do Gerente
1. Gerente acessa dashboard administrativo
2. Gerencia todos os agendamentos
3. Acompanha desempenho de profissionais
4. Controla finanças e comissões
5. Gerencia estoque de produtos
6. Analisa relatórios de desempenho

```mermaid
graph TD
    A[Landing Page] --> B[Agendamento Online]
    B --> C[Confirmação Automática]
    C --> D[Dashboard Profissional]
    D --> E[Atendimento]
    E --> F[Finalização Serviço]
    F --> G[Pagamento/Comissão]
    
    H[Dashboard Gerente] --> I[Gestão Agendamentos]
    H --> J[Controle Financeiro]
    H --> K[Gestão Profissionais]
    H --> L[CRM Clientes]
    H --> M[Relatórios]
    
    I --> D
    J --> N[Comissões Automáticas]
    K --> O[Perfis Profissionais]
    L --> P[Marketing Automation]
```

## 4. Design da Interface do Usuário

### 4.1 Estilo de Design

**Cores Principais:**
- Primária: Azul escuro (#1a365d) - transmite confiança e profissionalismo
- Secundária: Dourado (#d4af37) - remete ao setor de beleza e elegância
- Apoio: Branco (#ffffff) e Cinza claro (#f7fafc) - limpeza e modernidade

**Estilo de Botões:**
- Bordas arredondadas (border-radius: 8px)
- Efeito hover sutil com transição suave
- Botões primários com cor principal, secundários com borda

**Tipografia:**
- Fonte principal: Inter ou Roboto - moderna e legível
- Títulos: 24-32px, peso 600-700
- Corpo: 14-16px, peso 400
- Labels: 12-14px, peso 500

**Layout:**
- Sidebar fixa para navegação principal
- Cards para organização de informações
- Sistema de grid responsivo de 12 colunas
- Espaçamento consistente (8px base)

**Ícones e Emojis:**
- Ícones do Font Awesome ou Material Design
- Uso moderado de emojis apenas em notificações
- Ícones monocromáticos para consistência

### 4.2 Visão Geral das Páginas

| Nome da Página | Módulo | Elementos de UI |
|-----------|-------------|-------------|
| Dashboard | Visão Geral | Cards de métricas com ícones, gráficos de linha/barras, calendário miniatura, lista de atividades recentes |
| Calendário | Agendamento | Visual mensal/semanal com cores por profissional, modal de detalhes ao clicar, drag-and-drop para reagendar |
| Financeiro | Financeiro | Tabela de lançamentos, gráfico de barras para comparativo mensal, cards de totais, filtros por período |
| Clientes | CRM | Tabela com busca e filtros, modal de detalhes com histórico, badge de fidelidade, foto do cliente |
| Profissionais | Profissional | Cards com foto e informações, toggle de status online/offline, badge de especialidade |

### 4.3 Responsividade

**Desktop-first com adaptação mobile:**
- Breakpoints: 320px, 768px, 1024px, 1440px
- Sidebar transforma em menu hambúrguer em telas < 768px
- Tabelas com scroll horizontal em telas pequenas
- Cards empilham verticalmente em mobile
- Touch-friendly com áreas de clique mínimas de 44px

**Otimizações específicas:**
- Calendário com visual agenda em lista para mobile
- Formulários com campos em coluna única em telas pequenas
- Botões de ação flutuantes para mobile
- Gestos de swipe para navegação entre dias no calendário