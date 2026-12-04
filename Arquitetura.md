# Arquitetura

O Gatherly segue uma arquitetura **cliente-servidor**: uma SPA em Angular consome uma API REST em ASP.NET Core, que persiste os dados em PostgreSQL. O backend é organizado em **camadas** (Controller → Service → Repository), com inversão de dependência por interfaces.

## C4 — Nível 1: Contexto

Três atores usam o sistema: **Participante**, **Organizador** e **Administrador**.

![C4 nível 1](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/nivel_1_corrigido.png)

## C4 — Nível 2: Containers

![C4 nível 2](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/nivel_2_corrigido.png)

| Container | Tecnologia | Hospedagem | Responsabilidade |
|---|---|---|---|
| Web App | Angular 22 + Tailwind | Azure App Service (`gatherly-front`) | Interface do usuário |
| API | ASP.NET Core / .NET 10 | Azure App Service (`gatherly-api`) | Regras de negócio, autenticação, REST/JSON |
| Banco de dados | PostgreSQL 17 | Banco de Dados do Azure para servidor flexível do PostgreSQL(`gatherly-db`) | Persistência relacional |
| Armazenamento de imagens | Azure Blob Storage (container `uploads`) | Azure Storage | Fotos de perfil e imagens de eventos |
| Serviços externos | Photon / Nominatim (OpenStreetMap), IBGE | Terceiros | Busca de endereço e lista de cidades |

Comunicação: navegador ↔ front e front ↔ API via **HTTPS**, API REST com **JSON** e autenticação **Bearer JWT**.

## C4 — Nível 3: Componentes da API

![C4 nível 3](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/nivel_3_corrigido.png)

### Camadas do backend (`project/API`)

```
API/
├── Controllers/     # Recebem HTTP, extraem o usuário do token, devolvem status codes
├── Services/        # Regras de negócio; devolvem Result<T> (sucesso ou lista de erros)
├── Repositories/    # Acesso a dados com EF Core (consultas, includes, projeções)
├── Interfaces/      # Contratos de Services e Repositories (injeção de dependência)
├── Models/          # Entidades do domínio (mapeadas pelo EF Core)
├── DTO/             # Objetos de entrada/saída da API (nunca expõem a entidade direto)
├── Data/
│   ├── AppDbContext.cs
│   └── Configurations/  # Fluent API: chaves, tamanhos, índices únicos, relacionamentos
├── Migrations/      # Histórico versionado do schema
├── Common/          # Result<T>, validação de imagem, setup do storage
├── Enums/           # Motivos de denúncia
└── Program.cs       # Composição: DI, JWT, CORS, health checks, pipeline HTTP
```

**Fluxo de uma requisição** (ex.: participar de um evento):

```
Angular (EventService.join)
   │  POST /api/event/{id}/join  + Authorization: Bearer <jwt>
   ▼
JwtBearer middleware ── valida assinatura/expiração e, em OnTokenValidated,
   │                    consulta o banco: usuário existe? está suspenso? é admin?
   ▼
EventController.Join ── chama o serviço
   ▼
EventService.JoinAsync ── regras: cancelado? já começou? já participa? lotado?
   ▼
EventParticipantRepository ── grava em event_participants (índice único user+event)
   ▼
PostgreSQL
```

### Padrões aplicados

| Padrão / princípio | Onde |
|---|---|
| **Layered architecture** | Controllers → Services → Repositories |
| **Repository** | `Repositories/*` isolam o EF Core dos serviços |
| **Dependency Injection / DIP (SOLID)** | Tudo registrado por interface em `Program.cs` |
| **Result pattern** | `Common/Result.cs` — serviços não lançam exceção para erro de negócio |
| **DTO** | `DTO/*` — controla o que entra e sai (ex.: `UserPublicDTO` sem e-mail) |
| **Strategy** | `IImageStorage` com `BlobImageStorage` (produção) e `LocalImageStorage` (dev), escolhido em `ImageStorageSetup` |
| **Strategy + fallback** | `place-provider.ts` no front: Photon → Nominatim via `fallback-place.provider.ts` |

## Organização do frontend (`project/frontend/src/app`)

```
app/
├── core/          # Serviços HTTP e estado por domínio (auth, event, user, comments, rating,
│                  #  report, admin, category, places, notification, theme, confirm, forms),
│                  #  guards e interceptor de autenticação
├── pages/         # Telas roteadas: homepage, events, my-events, history, settings, register, terms, admin
├── features/auth/ # Tela de login
├── components/    # Componentes reutilizáveis: card-event, event-carousel, mini-map, report-modal,
│                  #  user-rating-modal, confirm-modal, notification-bell, sidebar, toaster,
│                  #  input, buttons...
├── enum/          # Tipos do toaster
├── testing/       # Helpers de teste
└── app.routes.ts  # Rotas com lazy loading (loadComponent) e guards
```

- **Standalone components** + **lazy loading** em todas as rotas;
- **Guards:** `authGuard` (exige login) e `adminGuard` (exige papel admin);
- **Tema claro/escuro:** `ThemeService` aplica a classe `dark` no `<html>` (variante `dark:` do Tailwind), salva a escolha no `localStorage` e, na primeira visita, segue a preferência do sistema operacional;
- **Confirmação de ações:** `ConfirmService` + `confirm-modal` pedem confirmação antes de ações destrutivas (cancelar ou excluir evento, suspender usuário, remover comentário no painel admin);
- **Ambientes:** `src/environments/environment.ts` (API local) e `environment.prod.ts` (API na Azure).

## Visão de implantação

```
GitHub (main) ──► GitHub Actions ──► Azure App Service: gatherly-api  ──► PostgreSQL
                                 └─► Azure App Service: gatherly-front     Azure Blob Storage
```

Detalhes em [Deploy e CI/CD](Deploy-e-CI-CD).
