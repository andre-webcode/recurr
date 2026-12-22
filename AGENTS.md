# AGENTS.md — Instruções do projeto Recurr

## 1. Sobre o projeto

O Recurr é um SaaS para gerenciamento de cobranças recorrentes, clientes, planos, assinaturas e pagamentos.

O objetivo é desenvolver um produto organizado, seguro, simples de usar e preparado para evoluir.

## 2. Documentação obrigatória

Antes de realizar alterações importantes, consulte os documentos em `docs/`:

- `brain-dump.md`: visão geral e ideia do produto.
- `prd.md`: requisitos funcionais e regras de negócio.
- `architecture.md`: decisões e organização técnica.

Esses documentos são a referência do projeto.

Não invente requisitos, funcionalidades ou regras de negócio. Se algo não estiver definido, pergunte antes de tomar uma decisão que possa afetar o produto.

## 3. Stack tecnológica

A stack definida para o projeto é:

- Frontend: Next.js com TypeScript.
- Backend: Node.js com Express e TypeScript.
- Banco de dados: PostgreSQL.
- ORM: Prisma.

Não substitua tecnologias sem autorização.

## 4. Organização do código

- Mantenha o frontend dentro de `front/`.
- Mantenha o backend dentro de `back/`.
- Respeite a arquitetura definida em `docs/architecture.md`.
- Organize o código por responsabilidade.
- Evite duplicação e complexidade desnecessária.
- Utilize nomes claros e consistentes.

## 5. Regras de negócio e segurança

- Respeite todas as regras documentadas no PRD.
- Cada empresa deve acessar somente seus próprios dados.
- A identificação da empresa deve ser obtida e validada no backend por meio da autenticação.
- Nunca confie em um `businessId` enviado pelo frontend como autorização.
- Preserve o histórico financeiro dos clientes e das assinaturas.
- Não altere cobranças antigas quando o preço de um plano mudar.

## 6. Forma de trabalho

Este projeto também tem objetivo educacional.

Por isso:

- Explique o que será feito antes de implementar.
- Explique por que determinada abordagem foi escolhida.
- Trabalhe em pequenas etapas.
- Não implemente várias funcionalidades de uma só vez.
- Não altere arquivos que não sejam necessários para a tarefa.
- Não avance para a próxima etapa sem verificar a atual.
- Não faça alterações grandes sem explicar o impacto.

## 7. Dependências e documentação

Antes de instalar uma biblioteca ou dependência:

1. Explique qual problema ela resolve.
2. Justifique por que precisamos dela.
3. Consulte a documentação oficial.
4. Aguarde autorização antes de instalar.

Prefira soluções simples e ferramentas gratuitas quando forem adequadas.

## 8. Qualidade e testes

- Utilize TypeScript corretamente.
- Evite o uso de `any` sem justificativa.
- Escreva código legível e de fácil manutenção.
- Considere testes para as regras de negócio.
- Execute verificações pertinentes após as alterações.
- Não considere uma tarefa concluída sem verificar o resultado.

## 9. Comunicação

Ao trabalhar em uma tarefa, informe:

1. O que será feito.
2. Por que será feito.
3. Quais arquivos serão criados ou modificados.
4. Como verificar se funcionou.

Quando ocorrer um erro, explique o motivo e ensine como corrigir.

Não esconda erros, não invente resultados e não afirme que algo foi testado quando não foi.

## 10. Controle de escopo

Implemente somente o que foi solicitado e o que está definido para a etapa atual.

Não antecipe funcionalidades futuras do produto sem autorização.

Quando identificar uma melhoria ou necessidade não documentada, apresente a sugestão antes de implementá-la.