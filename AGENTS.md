# AGENTS.md (controle-financeiro-frontend)

Angular 21, standalone components, signals, reactive forms, rotas lazy, TypeScript strict. Specs: `../docs/requisitos.md`. Contrato da API: `../docs/api/openapi.json`.

## Ambiente (so no terminal atual, sem alterar o sistema)
- `. C:\dev\tools\use-node22.ps1` (Node 22.22.1; nao usar `nvm use`)

## Comandos
- Instalar: `npx --yes npm@11 ci` (o npm 10.9.4 do Node 22.22.1 falha com `Cannot read properties of null (reading 'edgesOut')`)
- Executar: `npm start`
- Testes: `npm test`
- Build: `npm run build`

## Regras
- Seguir o contrato do `openapi.json`. Sem APIs depreciadas.
- Branch `feat/Txx-descricao`; commit `feat(escopo): mensagem (Txx)`.
