# Deploy e CI/CD

Todo o deploy é **automatizado pelo GitHub Actions** — não há deploy manual por SSH/FTP.

## Ambientes

| Ambiente | Onde | Como é atualizado |
|---|---|---|
| **Desenvolvimento** | Máquina local (Docker Compose ou `dotnet run` + `ng serve`) | Manualmente pelo desenvolvedor |
| **Produção** | Azure App Service `gatherly-api` + `gatherly-front` | Push/merge na `main` |
| **Staging** | Não há ambiente de staging separado | — |

Configuração por ambiente:
- **API:** `appsettings.json` (base) + `appsettings.Local.json` em dev; em produção, **Application Settings** do App Service (`ConnectionStrings__DefaultConnection`, `Jwt__Key`, `Jwt__Issuer`, `AzureStorage__ConnectionString`, `Cors__FrontendOrigin`). Nenhum segredo fica no repositório.
- **Frontend:** `environment.ts` (dev) e `environment.prod.ts` (produção), trocados no build `--configuration production`.

**Por que não há staging:** o projeto é individual e a versão que chega à produção já passou por toda a validação do pipeline: testes do back e do front, análise do SonarCloud e build das imagens Docker, rodados em cada pull request antes do merge na `main`. O ambiente de desenvolvimento local, com Docker Compose, reproduz a mesma composição de produção (API, front e PostgreSQL).

## Pipelines

### `ci-cd.yml` — CI/CD principal

Dispara em **push** e **pull request** para `main` e `develop`.

```
┌──────────────────────────────┐   ┌──────────────────────────┐
│ backend                      │   │ frontend                 │
│ • restore / build (Release)  │   │ • npm ci                 │
│ • testes xUnit + cobertura   │   │ • lint (se existir)      │
│ • cobertura do frontend      │   │ • testes Vitest          │
│ • análise SonarCloud         │   │ • build de produção      │
│ • publish + zip (só main)    │   │ • artefato dist (main)   │
└──────────────┬───────────────┘   └────────────┬─────────────┘
               └──────────────┬─────────────────┘
                              ▼
               ┌──────────────────────────────┐
               │ docker-build                 │
               │ • valida imagens API e front │
               └──────────────┬───────────────┘
                              ▼  (só push na main)
               ┌──────────────────────────────┐
               │ deploy-backend               │
               │ • Azure App Service          │
               │   gatherly-api (zip deploy)  │
               └──────────────────────────────┘
```

Se qualquer teste falhar, o job quebra e **o deploy não acontece**. O status da análise do SonarCloud aparece no PR.

### `main_gatherly-front.yml` — deploy do frontend

Dispara em push na `main` (ou manualmente via `workflow_dispatch`): instala dependências, roda os testes, faz o build de produção e publica `dist/frontend/browser` no App Service `gatherly-front`, autenticando na Azure por **OIDC** (sem senha salva).

### Dependabot

`.github/dependabot.yml` abre PRs semanais atualizando as GitHub Actions (fixadas por SHA).

## Segredos do repositório

| Secret | Uso |
|---|---|
| `SONAR_TOKEN` | Análise no SonarCloud |
| `AZURE_WEBAPP_PUBLISH_PROFILE` | Deploy da API |
| `AZUREAPPSERVICE_CLIENTID_*`, `_TENANTID_*`, `_SUBSCRIPTIONID_*` | Login OIDC para deploy do front |

## Migrations em produção

A API **não** aplica migrations automaticamente na inicialização: alterar o schema de produção é uma ação deliberada, separada do deploy do código. Para aplicar as migrations pendentes no banco da Azure:

```bash
cd project/API
dotnet ef database update --connection "<connection string do banco de produção>"
```

Como alternativa, `dotnet ef migrations script --idempotent` gera um script SQL que pode ser revisado antes e executado no banco.

## Rollback

Como o deploy só acontece pelo pipeline, voltar para uma versão anterior também passa por ele:

1. **Reverter o commit** problemático com `git revert <sha>` e fazer push na `main`. O pipeline roda os testes e publica a versão anterior. É o caminho preferido, porque fica registrado no histórico.
2. **Republicar uma versão anterior sem novo commit:** na aba **Actions**, abrir a execução do último commit bom e usar **Re-run all jobs**. O workflow refaz o build daquele commit e o publica de novo (vale tanto para `ci-cd.yml` quanto para `main_gatherly-front.yml`).
3. **Banco de dados:** voltar o código não desfaz migrations. Se uma migration quebrou o schema, é preciso criar uma migration de reversão (ou aplicar `dotnet ef database update <MigrationAnterior>`) antes de republicar a versão antiga da API.

## Executar o deploy manualmente (em vez de a cada merge)

- Frontend: já possui `workflow_dispatch` — basta usar **Actions → Run workflow**.
- Backend: trocar/adicionar o gatilho `workflow_dispatch:` em `ci-cd.yml` e remover a condição `github.event_name == 'push'` do job `deploy-backend`.
