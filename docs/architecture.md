# Recurr — Documento de Arquitetura Técnica

**Versão:** 1.0

## 1. Visão geral

Recurr é uma plataforma SaaS para gerenciamento de clientes, planos, mensalidades, cobranças e pagamentos recorrentes.

O MVP terá como foco a organização e o controle financeiro dos negócios, com registro manual de pagamentos.

## 2. Stack tecnológica

| Camada | Tecnologia |
|---|---|
| Frontend | Next.js |
| Backend | Node.js + Express |
| Linguagem | TypeScript |
| Banco de dados | PostgreSQL |
| ORM | Prisma |
| Design | Google Stitch |
| Editor | Cursor |
| Ambiente | WSL 2 + Ubuntu |

## 3. Organização do projeto

```text
recurr/
├── docs/
├── front/
└── back/
```

Frontend e backend serão projetos separados, dentro do mesmo repositório.

## 4. Arquitetura do backend

O backend utilizará Express organizado por módulos e camadas.

```text
back/
├── prisma/
│   └── schema.prisma
└── src/
    ├── config/
    ├── middlewares/
    ├── modules/
    │   ├── auth/
    │   ├── users/
    │   ├── businesses/
    │   ├── clients/
    │   ├── plans/
    │   ├── subscriptions/
    │   ├── charges/
    │   └── payments/
    ├── shared/
    ├── app.ts
    └── server.ts
```

Cada módulo seguirá inicialmente esta organização:

```text
clients/
├── clients.routes.ts
├── clients.controller.ts
├── clients.service.ts
└── clients.repository.ts
```

Responsabilidades:

- Routes: definição dos endpoints.
- Controller: tratamento das requisições e respostas.
- Service: regras de negócio.
- Repository: acesso aos dados por meio do Prisma.

`app.ts` configura o Express. `server.ts` inicializa o servidor.

## 5. Arquitetura do frontend

O frontend utilizará Next.js com App Router.

```text
front/
└── src/
    ├── app/
    │   ├── login/
    │   ├── dashboard/
    │   ├── clients/
    │   ├── plans/
    │   ├── charges/
    │   └── payments/
    ├── components/
    ├── services/
    ├── hooks/
    ├── types/
    └── lib/
```

Responsabilidades:

- `app/`: páginas e rotas.
- `components/`: componentes reutilizáveis.
- `services/`: comunicação com a API.
- `hooks/`: lógica reutilizável.
- `types/`: tipos TypeScript.
- `lib/`: configurações e utilitários.

## 6. Módulos do sistema

| Módulo | Responsabilidade |
|---|---|
| auth | Cadastro, login e autenticação |
| users | Usuários |
| businesses | Negócios |
| clients | Clientes |
| plans | Planos |
| subscriptions | Vínculos |
| charges | Cobranças |
| payments | Pagamentos |

## 7. Modelo de dados

### User
- id
- name
- email
- password
- businessId

### Business
- id
- name
- segment
- createdAt

### Client
- id
- businessId
- name
- phone
- email (opcional)
- startDate
- notes (opcional)

### Plan
- id
- businessId
- name
- description (opcional)
- monthlyPrice
- isActive

### Subscription
- id
- businessId
- clientId
- planId
- startDate
- monthlyPrice
- status

### Charge
- id
- businessId
- subscriptionId
- amount
- dueDate
- status

### Payment
- id
- businessId
- chargeId
- amount
- paymentDate
- method

As entidades terão identificadores únicos e campos de criação e atualização quando aplicáveis.

## 8. Relacionamentos

- Business possui vários Users.
- Business possui vários Clients.
- Business possui vários Plans.
- Client possui vários Subscriptions.
- Plan possui vários Subscriptions.
- Subscription possui várias Charges.
- Charge possui no máximo um Payment no MVP.

## 9. Autenticação e segurança

O MVP utilizará:

- Cadastro e login com e-mail e senha.
- Senhas armazenadas com hash.
- JWT para autenticação.
- Cookie HttpOnly para armazenamento do token.
- Middleware de autenticação.
- Validação de acesso aos dados de cada negócio.

A recuperação de senha ficará para uma evolução futura.

## 10. Multi-tenancy

O sistema será multi-tenant.

Cada negócio terá seus próprios dados, separados dos demais.

O backend identificará o negócio pelo usuário autenticado e validará o acesso em todas as operações.

O frontend não poderá determinar livremente o negócio ao qual terá acesso.

## 11. Regras de integridade

1. Cada registro pertence a um negócio.
2. Os relacionamentos devem respeitar o mesmo negócio.
3. Clientes com histórico financeiro serão arquivados, não excluídos definitivamente.
4. O histórico de cobranças e pagamentos será preservado.
5. Cobranças mantêm o valor registrado no momento da geração.
6. Cada vínculo gera cobranças independentes.
7. Encerrar um vínculo impede novas cobranças, preservando as anteriores.
8. Desativar um plano impede novas vinculações, sem interromper as existentes.

## 12. Comunicação entre as camadas

```text
Usuário
   ↓
Next.js
   ↓ HTTP
Express
   ↓
Routes
   ↓
Controller
   ↓
Service
   ↓
Repository / Prisma
   ↓
PostgreSQL
```

O frontend consumirá a API HTTP do Express.

## 13. Diretrizes de desenvolvimento

- Desenvolver gradualmente, por módulos.
- Utilizar TypeScript no frontend e backend.
- Manter responsabilidades separadas.
- Implementar validações e tratamento de erros.
- Criar testes durante o desenvolvimento.
- Utilizar Git em checkpoints naturais.
- Consultar a documentação oficial antes de instalar dependências.
- Manter o código simples, organizado e fácil de manter.

## 14. Fora do MVP

- Recuperação de senha por e-mail.
- Pagamentos automáticos.
- Integração com gateways.
- Geração automática de Pix e boletos.
- Portal de acesso para clientes.
- Gestão de equipes e permissões avançadas.
- Relatórios avançados.

## 15. Objetivo

Construir uma base segura, organizada e extensível, compreendendo cada decisão técnica durante o desenvolvimento.