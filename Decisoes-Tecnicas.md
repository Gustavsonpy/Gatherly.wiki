# Decisões Técnicas (ADRs)

Registro das principais decisões de arquitetura no formato **ADR** (*Architecture Decision Record*): contexto → decisão → consequências. Novas decisões devem ser adicionadas no fim, com número sequencial.

---

## ADR-001 — Arquitetura cliente-servidor com SPA + API REST

- **Contexto:** a aplicação precisa de uma interface web rica e de regras de negócio centralizadas e seguras.
- **Decisão:** separar frontend (Angular) e backend (ASP.NET Core) comunicando por REST/JSON.
- **Consequências:** ✅ deploy e escala independentes; ✅ a API pode servir um app mobile no futuro. ⚠️ exige CORS e gestão de token no cliente.

## ADR-002 — ASP.NET Core (.NET 10) no backend

- **Contexto:** era preciso uma stack tipada, performática e com bom suporte a APIs e ORM.
- **Decisão:** C# com ASP.NET Core.
- **Alternativas consideradas:** Spring Boot (Java). As duas stacks atenderiam o projeto; a escolha do .NET foi para aprofundar o aprendizado na plataforma, que é muito usada no mercado de trabalho.
- **Consequências:** ✅ injeção de dependência nativa, JWT e OpenAPI prontos; ✅ integração natural com a Azure.

## ADR-003 — Angular no frontend

- **Contexto:** muitas telas com formulários, rotas protegidas e estado por domínio.
- **Decisão:** Angular com standalone components, signals e lazy loading.
- **Alternativas consideradas:** React. Por ser uma biblioteca, o React deixaria rotas, injeção de dependência e chamadas HTTP para bibliotecas escolhidas à parte; o Angular já traz isso integrado (router, serviços, guards e interceptors), o que se encaixa num sistema com muitas telas e rotas protegidas.
- **Consequências:** ✅ estrutura opinativa (serviços, guards, interceptors) favorece a organização; ⚠️ curva de aprendizado maior.

## ADR-004 — PostgreSQL + Entity Framework Core (code-first)

- **Contexto:** os dados são fortemente relacionais (usuários, eventos, participações, avaliações). O playbook proíbe bancos em disco (SQLite/H2).
- **Decisão:** PostgreSQL, com schema versionado por migrations do EF Core.
- **Consequências:** ✅ integridade por FKs e índices únicos (ex.: um usuário não entra duas vezes no mesmo evento); ✅ consultas parametrizadas evitam SQL injection; ⚠️ migrations precisam ser aplicadas a cada deploy.

## ADR-005 — Camadas Controller → Service → Repository

- **Contexto:** separar HTTP, regra de negócio e acesso a dados para facilitar testes (TDD obrigatório).
- **Decisão:** três camadas com interfaces registradas no container de DI.
- **Consequências:** ✅ serviços testados com repositórios reais em banco em memória ou com dublês; ✅ trocar a persistência não afeta controllers. ⚠️ mais arquivos por funcionalidade.

## ADR-006 — `Result<T>` em vez de exceções para erros de negócio

- **Contexto:** erros de regra (evento lotado, data no passado) são esperados, não excepcionais.
- **Decisão:** serviços retornam `Result<T>` com `IsSuccess`, `Value` e lista de `Errors`; controllers traduzem para `200`/`400`.
- **Consequências:** ✅ fluxo explícito e fácil de testar; ✅ várias mensagens de validação de uma vez (`fieldErrors`).

## ADR-007 — Autenticação JWT com revalidação no banco

- **Contexto:** API stateless, mas um administrador precisa conseguir suspender um usuário imediatamente.
- **Decisão:** JWT HMAC-SHA256 com validade de 120 min; no evento `OnTokenValidated`, a API consulta o banco e **rejeita usuários suspensos** e recalcula o papel Admin a partir do banco.
- **Consequências:** ✅ suspensão e remoção de admin têm efeito na próxima requisição, sem esperar o token expirar. ⚠️ uma consulta leve ao banco por requisição autenticada.

## ADR-008 — Senhas com BCrypt

- **Decisão:** `BCrypt.Net-Next` (hash com salt e custo adaptativo).
- **Consequências:** ✅ atende RNF03 e LGPD; senhas nunca trafegam de volta nem aparecem em DTOs.

## ADR-009 — Imagens no Azure Blob Storage com fallback local (Strategy)

- **Contexto:** o App Service não é um bom lugar para guardar uploads (disco efêmero, várias instâncias).
- **Decisão:** interface `IImageStorage`; com `AzureStorage:ConnectionString` configurada usa `BlobImageStorage`, sem ela usa `LocalImageStorage` (`wwwroot/uploads`).
- **Consequências:** ✅ desenvolvimento local sem dependência da nuvem; ✅ produção persistente e escalável. Validação de tipo/tamanho centralizada em `ImageFileValidator`.

## ADR-010 — Geocodificação com OpenStreetMap (Photon → Nominatim) e Leaflet

- **Contexto:** o evento precisa de local com mapa, sem custo de API paga.
- **Decisão:** provedores gratuitos atrás da interface `PlaceProvider`, com fallback automático; mapa com Leaflet. Cidades vêm da API do IBGE.
- **Consequências:** ✅ sem chave de API nem custo; ⚠️ serviços públicos com limite de uso — por isso o fallback.

## ADR-011 — Hospedagem na Azure App Service + deploy por GitHub Actions

- **Contexto:** o playbook proíbe Vercel/Netlify/Render e deploy manual via SSH/FTP; exige CI/CD e ambiente de nuvem estável.
- **Decisão:** dois App Services (`gatherly-api` e `gatherly-front`) com deploy automatizado a cada push na `main`, usando créditos do GitHub Student Pack.
- **Consequências:** ✅ deploy rastreável e reproduzível; ⚠️ o App Service abstrai parte da infraestrutura, então o controle do ambiente é feito explicitamente:
  - **Configuração:** segredos e parâmetros ficam em *Application Settings* (`ConnectionStrings__DefaultConnection`, `Jwt__*`, `AzureStorage__ConnectionString`, `Cors__FrontendOrigin`), nunca no repositório;
  - **Deploy:** feito só pelo pipeline: a API por *zip deploy* depois de testes, SonarCloud e build das imagens Docker; o front autenticando na Azure por **OIDC**, sem senha salva;
  - **Saúde e logs:** `/health` e `/health/db` expostos pela API; logs do `ILogger` no *Log Stream* do App Service;
  - **Portabilidade:** os mesmos serviços sobem localmente por Docker Compose (ADR-012), então o sistema não depende do App Service para rodar.

## ADR-012 — Docker para ambiente local reproduzível

- **Decisão:** Dockerfiles multi-stage para API (.NET SDK → ASP.NET runtime) e frontend (Node → Nginx), orquestrados por `docker-compose.yml` com PostgreSQL e health checks.
- **Consequências:** ✅ qualquer pessoa sobe o sistema inteiro com um comando; ✅ o CI valida que as imagens buildam.

## ADR-013 — Kanban como processo

- **Contexto:** projeto individual — o playbook desaconselha Scrum e indica Kanban.
- **Decisão:** fluxo contínuo, sem sprints: cada tarefa ou bug vira uma **issue** no GitHub, é desenvolvida numa branch própria e entra na `main` por **pull request**, fechando a issue com `Closes #N`.
- **Consequências:** ✅ o histórico de issues e PRs registra o que foi feito e por quê; ✅ sem cerimônias que não fazem sentido para uma pessoa só.

## ADR-014 — Notificações dentro do app (sem e-mail/push)

- **Contexto:** RF15 pede avisar participantes quando um evento é alterado ou cancelado; e-mail e push exigem serviços externos, custo e configuração extra.
- **Decisão:** tabela `Notification` no PostgreSQL; o `EventService` chama o `NotificationService` ao editar/cancelar; o front exibe um sino com contador de não lidas.
- **Consequências:** ✅ simples, sem dependência externa e totalmente testável; ⚠️ o usuário só vê a notificação ao abrir o app — e-mail/push ficam como evolução futura.

## ADR-015 — Modo escuro com Tailwind (`dark:`) e `localStorage`

- **Decisão:** `ThemeService` alterna a classe `dark` no `<html>`; a escolha fica salva no navegador e, na primeira visita, segue `prefers-color-scheme`.
- **Consequências:** ✅ sem mudança no backend; ✅ respeita a preferência do sistema operacional; ⚠️ cada componente precisa declarar suas cores `dark:`.

## ADR-016 — Edição de evento reaproveita as regras da criação

- **Contexto:** a edição tinha um DTO próprio e validações diferentes da criação, permitindo dados que a criação rejeitava.
- **Decisão:** `UpdateEventDTO` herda de `CreateEventDTO` e o serviço aplica as mesmas checagens (título, local, vagas, imagem, categoria).
- **Consequências:** ✅ uma única fonte de regras, sem duplicação; ✅ menos bugs de inconsistência.
