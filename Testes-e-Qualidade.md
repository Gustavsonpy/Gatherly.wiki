# Testes e Qualidade

O projeto é desenvolvido com **TDD** (teste primeiro, vermelho → verde → refatora), requisito obrigatório da linha Web Apps.

## Cobertura

Meta do playbook (Web Apps): **75% no backend** e **25% no frontend**.

| Parte | Medido em 22/11/2026 | Meta | Situação |
|---|---|---|---|
| Backend (linhas) | **91,6%** (branches 82,8%) — 255 testes | 75% | ✅ |
| Frontend (linhas) | **62,4%** (statements 64,2%) | 25% | ✅ |

> Atualize esta tabela antes da prova de autoria. O valor oficial também aparece no [SonarCloud](https://sonarcloud.io/project/overview?id=Gustavsonpy_Gatherly).

## Backend — xUnit (`project/Tests/API.Tests`)

| Pasta | O que testa |
|---|---|
| `Services/` | Regras de negócio de cada serviço (eventos, usuários, comentários, avaliações, denúncias, storage de imagens) |
| `Repositories/` | Consultas do EF Core |
| `Controllers/` | Status HTTP e mapeamento de `Result<T>` |
| `Admin/` | Moderação |
| `Integration/` | Requisições HTTP reais contra a API em memória (`WebApplicationFactory`) — inclui autenticação JWT e papéis |
| `Common/` | `Result`, validação de imagem, contratos dos DTOs |
| `Helpers/` | Banco InMemory isolado por teste, dados de teste, fábricas de arquivos |

```bash
cd project
dotnet test Tests/API.Tests --collect:"XPlat Code Coverage" --settings Tests/API.Tests/coverlet.runsettings
```

Migrations são excluídas da cobertura (código gerado).

## Frontend — Vitest + jsdom

Specs (`*.spec.ts`) ao lado de cada componente, serviço, guard e interceptor.

```bash
cd project/frontend
npm test                 # modo watch
npm run test:coverage    # relatório em coverage/frontend (html + lcov)
```

O `angular.json` define um piso de 30% em statements/linhas — abaixo disso o comando falha.

## Análise estática — SonarCloud

- Projeto `Gustavsonpy_Gatherly`, organização `gustavsonpy`.
- Roda a cada push/PR no job `backend` do CI, enviando a cobertura do back (OpenCover) e do front (LCOV).
- Issues de bugs/code smells apontadas pelo Sonar são tratadas em PRs próprios (ex.: PRs #30 e #36).

## Revisão por pares (PAC VIII)

- Todo código entra por **Pull Request** usando o template em `.github/pull_request_template.md`.
- Colegas do squad revisaram PRs com comentários técnicos. `<listar links de PRs revisados por colegas>`
- Bugs encontrados nos testes cruzados viram **issues** e são corrigidos com `Closes #N`. `<listar links>`
- Revisões que fiz nos repositórios dos colegas: `<listar links>`

## Testes de usabilidade

`<se houver: datas, quantas pessoas testaram, o que foi apontado e quais issues geraram>`
