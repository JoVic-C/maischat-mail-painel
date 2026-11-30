# AGENTS.md — painel do mMail (frontend)

Regras para quem altera este repositório, pessoa ou agente de IA de qualquer modelo.
Leia antes de implementar. Como o painel é organizado está no [README](README.md); aqui
fica *como trabalhar* e o que não pode quebrar. A API e suas regras estão no repositório
`backend` (README e AGENTS.md de lá).

## Fluxo de trabalho

1. **Issue antes do código**, com uma label: `fix` (correção), `improvement` (melhoria)
   ou `feature` (nova função). Uma entrega por Issue.
2. Funcionalidade nova ou grande tem PRD no backend (`docs/prd-<tema>.md`). Tela nova
   segue o que o PRD define.
3. Branch a partir da `main`. **Nunca commitar direto na `main`.** Commits em
   Conventional Commits.
4. Antes do PR: `npm run verify` (build + E2E). O CI roda o mesmo e a auditoria.
5. O PR traz: `Closes #N`, o que mudou, como foi validado (com print da tela), riscos e
   limitações, próximos passos. Só entra com o CI verde.
6. Quando uma convenção mudar, atualize este arquivo no mesmo PR.

## Componentes e padrões: use o que existe

Antes de criar componente, procure em `src/app/shared/`. Os padrões estão detalhados no
README (**Padrões de tela**):

- Listagem: `<app-data-state>` (carregando com skeleton, erro com tentar de novo, vazio)
  e `<app-paginator>`.
- Formulário: ReactiveForms + `ServerErrorsHandler`. O 400 da API
  (`{ errors: [{ field, message }] }`) aparece **no campo**.
- Botões com `<app-button [loading]>`, modais com `<app-modal>`, avisos com
  `ToastService`, confirmações com `ConfirmService`. Nada de `alert`/`confirm`/`prompt` nativos.
- Status com `<app-status-badge>`. Rótulos, cores e textos de status ficam em
  `models/labels.ts`, num lugar só.
- Contratos da API em `models/interfaces.ts`. Mudou a resposta no backend, mude aqui.

Toda tela precisa de estado de carregando, vazio e erro, feedback em cada ação e
validação visível no formulário. Funcionar no celular faz parte do pronto.

## Segurança

- **Autorização é do backend.** Guards (`authGuard`, `tenantGuard`, `adminGuard`,
  `superadminGuard`) só organizam a navegação. Esconder um botão não protege nada.
- HTML escrito por usuário (templates) só entra no DOM depois de passar por
  `sanitizeEmailHtml` / `sanitizeEmailDocument` (`shared/html/sanitize-html.ts`). `e2e/templates.spec.ts` é a regressão de XSS e não
  pode ser removido nem enfraquecido.
- Nenhum segredo no código do painel: tudo que vai para `src/` é público no navegador.

## Testes E2E

- Playwright em `e2e/`, com a API **dublada no navegador** por `e2e/fixtures/api-mock.ts`.
  Nada de depender de Mongo, Redis, SMTP ou DNS reais.
- Rota não dublada responde 501 de propósito. Se o teste quebrar por isso, dublar a rota
  é parte da tarefa.
- Fluxo novo ou alterado ganha cenário no spec da tela correspondente.
- Primeira vez na máquina: `npm run e2e:install` baixa o Chromium.

## Ambiente local

- A API é lida de `src/environments/environment.ts` (`http://localhost:3000/api`). Se
  precisar apontar para outra porta, **não comite essa troca**.
