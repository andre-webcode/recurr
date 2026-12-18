# Recurr — Product Requirements Document (PRD)

**Versão:** 1.0  
**Status:** Em revisão

## 1. Objetivo do produto

Desenvolver uma plataforma SaaS para gerenciamento de clientes, planos, cobranças recorrentes e pagamentos.

O objetivo é facilitar o controle financeiro de profissionais e pequenos negócios que trabalham com mensalidades.

## 2. Público-alvo

- Personal trainers.
- Professores particulares.
- Academias.
- Estúdios de Pilates.
- Outros profissionais e pequenos negócios.

O sistema deverá ser flexível para diferentes segmentos.

## 3. Usuários do sistema

### Responsável pelo negócio
- Criar uma conta.
- Cadastrar e gerenciar clientes.
- Criar e gerenciar planos.
- Vincular clientes aos planos.
- Acompanhar cobranças.
- Registrar pagamentos.
- Visualizar informações financeiras no dashboard.

### Cliente
O cliente deverá ter acesso a algumas informações relacionadas aos seus serviços e pagamentos em uma evolução do produto.

## 4. Escopo do MVP

### Autenticação
- Cadastro de conta.
- Login.
- Autenticação segura.

### Clientes
- Cadastrar clientes.
- Consultar clientes.
- Editar informações.
- Arquivar clientes.

### Planos
- Cadastrar planos.
- Editar planos.
- Consultar planos.
- Ativar e desativar planos.

### Vínculos
- Associar clientes aos planos.
- Permitir mais de um vínculo por cliente.
- Encerrar vínculos.

### Cobranças
- Gerenciar cobranças recorrentes.
- Consultar cobranças.
- Acompanhar vencimentos.
- Identificar cobranças pendentes, pagas e atrasadas.
- Preservar o valor registrado na cobrança.

### Pagamentos
- Registrar pagamentos manualmente.
- Associar pagamentos às cobranças.
- Registrar data, valor e método de pagamento.
- Não permitir pagamentos parciais no MVP.

Métodos de pagamento:
- Pix.
- Dinheiro.
- Transferência.
- Cartão.
- Outro.

### Dashboard
- Visualizar informações financeiras.
- Acompanhar cobranças.
- Consultar próximos pagamentos.
- Identificar valores pendentes.

## 5. Regras de negócio

1. Cada negócio terá seus próprios dados.
2. Um cliente poderá possuir vários vínculos com planos.
3. Um plano poderá estar associado a vários clientes.
4. Cada vínculo terá suas próprias cobranças.
5. Uma cobrança poderá ter no máximo um pagamento.
6. O valor de uma cobrança não será alterado por reajustes posteriores do plano.
7. Clientes com histórico financeiro serão arquivados, não excluídos definitivamente.
8. O encerramento de um vínculo não apagará cobranças anteriores.
9. A desativação de um plano impedirá novas vinculações, sem interromper as existentes.
10. O acesso aos dados será validado pelo backend conforme o negócio do usuário autenticado.

## 6. Fora do MVP

As seguintes funcionalidades ficarão para etapas futuras:

- Relatórios avançados.
- Configurações avançadas.
- Recuperação de senha por e-mail.
- Integração com gateways de pagamento.
- Geração automática de Pix e boletos.
- Portal completo para clientes.
- Automatizações avançadas de cobrança.

## 7. Critérios gerais de qualidade

O sistema deverá:

- Ser responsivo.
- Ter interface simples e intuitiva.
- Proteger os dados dos negócios.
- Validar as operações no backend.
- Preservar o histórico financeiro.
- Ter código organizado e testável.
- Permitir evolução gradual da plataforma.

## 8. Objetivo da primeira entrega

Entregar uma aplicação funcional na qual um negócio consiga cadastrar clientes e planos, criar vínculos, acompanhar cobranças e registrar pagamentos.

O foco inicial é oferecer controle e organização financeira, deixando automatizações e funcionalidades avançadas para etapas posteriores.