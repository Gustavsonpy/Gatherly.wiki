# Requisitos

Legenda de status: ✅ implementado · 🟡 parcial · ❌ não implementado

## Requisitos Funcionais

| Código | Requisito | Status | Onde está |
|---|---|---|---|
| RF01 | Cadastro com nome, e-mail, senha e informações básicas de perfil | ✅ | `POST /api/user/create` · tela `/register` |
| RF02 | Login com e-mail e senha | ✅ | `POST /api/login` · tela `/login` |
| RF03 | Editar perfil (foto, descrição, cidade) | ✅ | `PUT /api/user/me`, `POST /api/user/me/photo` · tela `/settings` |
| RF04 | Criar evento (título, descrição, data, horário, local, categoria, limite) | ✅ | `POST /api/event/create` · tela `/newEvent` |
| RF05 | Organizador edita evento | ✅ | `PUT /api/event/{id}` · tela `/events/:id/edit` |
| RF06 | Organizador exclui evento | ✅ | `DELETE /api/event/{id}` |
| RF07 | Visualizar eventos disponíveis | ✅ | `GET /api/event/future-events`, `GET /api/event/my-city` · `/homepage`, `/events` |
| RF08 | Pesquisar eventos por nome, categoria ou cidade | ✅ | Busca na tela `/events` |
| RF09 | Filtrar por categoria, data, localização e vagas | ✅ | Filtros na tela `/events` |
| RF10 | Confirmar participação | ✅ | `POST /api/event/{id}/join` |
| RF11 | Cancelar participação antes do evento | ✅ | `DELETE /api/event/{id}/join` |
| RF12 | Bloquear participação ao atingir o limite | ✅ | `EventService.JoinAsync` |
| RF13 | Organizador vê lista de participantes | ✅ | `GET /api/event/{id}/participants` |
| RF14 | Participantes comentam em eventos | ✅ | `POST /api/comment/create` |
| RF15 | Notificações (confirmação, cancelamento, alteração) | ✅ | Alteração e cancelamento geram notificação no app (`/api/notification` · sino na sidebar); confirmação de participação aparece no toaster. E-mail/push ficam como trabalho futuro |
| RF16 | Denunciar usuários | ✅ | `POST /api/report/create` |
| RF17 | Denunciar eventos | ✅ | `POST /api/report/event` |
| RF18 | Admin analisa denúncias e modera | ✅ | `GET/PATCH /api/admin/reports` · tela `/admin` |
| RF19 | Organizador cancela evento | ✅ | `POST /api/event/{id}/cancel` |
| RF20 | Ver eventos passados (participados/organizados) | ✅ | Tela `/history` |
| RF21 | Categorização de eventos | ✅ | `GET /api/category` |
| RF22 | Detalhes completos do evento | ✅ | `GET /api/event/{id}` · tela `/events/:id` |
| RF23 | Admin gerencia usuários, eventos e denúncias | ✅ | `/api/admin/*` · tela `/admin` |
| — | Avaliar usuários após o evento (caso de uso) | ✅ | `POST /api/rate/create`, `GET /api/rate/{userId}/score` |

## Requisitos Não Funcionais

| Código | Requisito | Como é atendido |
|---|---|---|
| RNF01 | Resposta em até 3 s | Tempo de resposta de cada rota monitorado no Application Insights (ver [Observabilidade](Observabilidade)) |
| RNF02 | Disponibilidade mínima de 95% | Azure App Service + health checks (`/health`, `/health/db`), acompanhados pelo Application Insights |
| RNF03 | Senhas criptografadas e dados protegidos | Hash BCrypt, HTTPS, JWT |
| RNF04 | Responsivo (mobile e desktop) | Tailwind CSS com breakpoints `md:`; tema claro/escuro |
| RNF05 | Navegadores modernos | Build Angular para navegadores evergreen |
| RNF06 | Suportar crescimento gradual | API stateless (JWT), banco gerenciado, App Service escalável |
| RNF07 | Interface intuitiva | Protótipos no Figma, feedback por toaster, modais de confirmação, modo escuro |
| RNF08 | Integridade dos dados | Constraints e índices únicos no PostgreSQL (EF Core configurations) |
| RNF09 | Backup periódico | Backup automático do Banco de Dados do Azure para PostgreSQL (servidor flexível), com retenção padrão de 7 dias e restauração para qualquer ponto nesse período (*point-in-time restore*) |
| RNF10 | Registrar ações importantes, inclusive administrativas | `ILogger` nos serviços (ex.: `AdminService`) |
| RNF11 | Arquitetura cliente-servidor com banco relacional | Angular + ASP.NET Core + PostgreSQL |

## Regras de Negócio

| Código | Regra | Onde é garantida |
|---|---|---|
| RN01 | Só usuários autenticados criam, editam ou participam de eventos | `[Authorize]` nos endpoints + `authGuard` no front |
| RN02 | ~~Só participantes confirmados comentam~~ **Revisada:** qualquer usuário logado pode comentar, para tirar dúvidas antes de decidir participar | `CommentService.CreateAsync` exige login e bloqueia comentários em eventos cancelados |
| RN03 | Eventos têm limite máximo de participantes | `Event.MaxCapacity` (entre 2 e 1000) |
| RN04 | Limite atingido bloqueia novas inscrições | `EventService.JoinAsync` |
| RN05 | Organizador edita/cancela antes da realização | `EventService.UpdateAsync` / `CancelAsync` |
| RN06 | Participante cancela presença antes do início | `EventService.LeaveAsync` |
| RN07 | Usuários denunciados são analisados pela moderação | `AdminService.UpdateReportStatusAsync` |
| RN08 | Conteúdo inadequado pode ser removido pela administração | `AdminService.DeleteCommentAsync` / `CancelEventAsync` |
| RN09 | Evento exige título, descrição, data, horário e local | Validações do `CreateEventDTO`, reaproveitadas na edição (`UpdateEventDTO` herda dele) |
| RN10 | Não permite eventos com data retroativa | `EventService.CreateAsync` |
| RN11 | Só o criador gerencia o evento | Verificação do `UserId` no `EventService` |
| RN12 | Notificações de eventos | `NotificationService` chamado em `EventService.UpdateAsync` / `CancelAsync` |
| RN13 | Filtros por categoria, localização ou data | Tela `/events` |
| RN14 | Registrar interações principais (auditoria) | Logs da aplicação |
| RN15 | Usuários suspensos não usam funcionalidades sociais | `OnTokenValidated` em `Program.cs` rejeita token de suspensos |
| RN16 | Usuário precisa ter entre 13 e 120 anos | `UserService` (cadastro e edição de perfil) |
| RN17 | Cada pessoa avalia outra só uma vez por evento | `UserRatingService` + índice único |
| RN18 | Denúncia com motivo "Outro" exige descrição | `UserReportService` |
| RN19 | Só administradores criam categorias | `[Authorize(Roles = "Admin")]` no `CategoryController` |
| RN20 | O cadastro exige o aceite dos termos de uso e da política de privacidade | `Validators.requiredTrue` no formulário de `/register` · termos na página pública `/termos` |
