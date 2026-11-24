# Deploy e CI/CD

Todo o deploy é **automatizado pelo GitHub Actions** — não há deploy manual por SSH/FTP.

## Ambientes

| Ambiente | Onde | Como é atualizado |
|---|---|---|
| **Desenvolvimento** | Máquina local (Docker Compose ou `dotnet run` + `ng serve`) | Manualmente pelo desenvolvedor |
| **Produção** | Azure App Service `gatherly-api` + `gatherly-front` | Push/merge na `main` |
| **Staging** | `<não existe — ver "pendências">` | — |

Configuração por ambiente:
- **API:** `appsettings.json` (base) + `appsettings.Local.json` em dev; em produção, **Application Settings** do App Service (`ConnectionStrings__DefaultConnection`, `Jwt__Key`, `Jwt__Issuer`, `AzureStorage__ConnectionString`, `Cors__FrontendOrigin`). Nenhum segredo fica no repositório.
- **Frontend:** `environment.ts` (dev) e `environment.prod.ts` (produção), trocados no build `--configuration production`.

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

A API **não** aplica migrations automaticamente na inicialização. `<descrever como você aplica: ex. "dotnet ef database update" apontando para o banco de produção, ou script SQL gerado com "dotnet ef migrations script">`.

## Rollback

`<descrever — sugestões:>`
- Reverter o commit problemático na `main` (`git revert`) → o pipeline publica a versão anterior;
- Ou reexecutar (Re-run) o workflow de um commit anterior pela aba **Actions**;
- Migrations com quebra de schema exigem uma migration de reversão.

## Executar o deploy manualmente (em vez de a cada merge)

- Frontend: já possui `workflow_dispatch` — basta usar **Actions → Run workflow**.
- Backend: trocar/adicionar o gatilho `workflow_dispatch:` em `ci-cd.yml` e remover a condição `github.event_name == 'push'` do job `deploy-backend`.
