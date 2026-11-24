# API — Endpoints

Base URL em produção: `https://gatherly-api-ewffe4anekgee5c0.chilecentral-01.azurewebsites.net/api`
Base URL local: `http://localhost:5008/api`

Autenticação: header `Authorization: Bearer <token>` (obtido em `POST /api/login`, válido por **120 min**).
🔒 = exige login · 👑 = exige papel **Admin**

Erros de validação retornam `400` no formato:

```json
{ "errors": ["mensagem 1", "mensagem 2"], "fieldErrors": { "title": ["mensagem 1"] } }
```

## Autenticação e usuários

| Método | Rota | | Descrição |
|---|---|---|---|
| POST | `/login` | | Login com e-mail e senha → JWT |
| POST | `/user/create` | | Cadastro |
| GET | `/user` | | Lista perfis públicos |
| GET | `/user/{id}` | | Perfil público (sem e-mail) |
| GET | `/user/me` | 🔒 | Dados do usuário logado |
| PUT | `/user/me` | 🔒 | Atualiza perfil |
| POST | `/user/me/photo` | 🔒 | Envia foto de perfil (multipart) |

## Eventos

| Método | Rota | | Descrição |
|---|---|---|---|
| POST | `/event/create` | 🔒 | Cria evento |
| POST | `/event/upload-image` | 🔒 | Envia imagem do evento |
| GET | `/event` | 🔒 | Lista eventos |
| GET | `/event/future-events` | 🔒 | Eventos futuros |
| GET | `/event/my-city` | 🔒 | Eventos da cidade do usuário |
| GET | `/event/mine` | 🔒 | Eventos em que o usuário está participando |
| GET | `/event/{id}` | 🔒 | Detalhe |
| PUT | `/event/{id}` | 🔒 | Edita (só organizador, antes do início) |
| DELETE | `/event/{id}` | 🔒 | Exclui (só organizador) |
| POST | `/event/{id}/cancel` | 🔒 | Cancela (só organizador) |
| POST | `/event/{id}/join` | 🔒 | Participa |
| DELETE | `/event/{id}/join` | 🔒 | Sai do evento |
| GET | `/event/{id}/participants` | 🔒 | Lista participantes |

## Comentários, categorias, avaliações e denúncias

| Método | Rota | | Descrição |
|---|---|---|---|
| POST | `/comment/create` | 🔒 | Comenta em um evento |
| GET | `/comment` | | Lista comentários |
| GET | `/comment/{eventId}` | | Comentários de um evento |
| GET | `/category` | | Lista categorias |
| POST | `/category/create` | 🔒 | Cria categoria |
| POST | `/rate/create` | 🔒 | Avalia um participante (1–5) |
| GET | `/rate/user/{userId}` | 🔒 | Avaliações recebidas |
| GET | `/rate/{userId}/score` | | Nota média |
| GET | `/report-reasons` | | Motivos de denúncia |
| POST | `/report/create` | 🔒 | Denuncia usuário |
| POST | `/report/event` | 🔒 | Denuncia evento |

## Administração 👑

| Método | Rota | Descrição |
|---|---|---|
| GET | `/admin/stats` | Indicadores do painel |
| GET | `/admin/reports?status=` | Denúncias |
| PATCH | `/admin/reports/{id}/status` | Atualiza status da denúncia |
| GET | `/admin/users?search=` | Usuários |
| PATCH | `/admin/users/{id}/suspended` | Suspende/reativa usuário |
| PATCH | `/admin/users/{id}/admin` | Concede/remove papel admin |
| GET | `/admin/events?search=` | Eventos |
| POST | `/admin/events/{id}/cancel` | Cancela evento |
| GET | `/admin/comments?search=` | Comentários |
| DELETE | `/admin/comments/{id}` | Remove comentário |

## Health checks (fora de `/api`)

| Rota | Resposta |
|---|---|
| `GET /health` | `"Healthy"` — API no ar |
| `GET /health/db` | `"Database connected"` ou `500` — conexão com o banco |

> Em desenvolvimento, o documento OpenAPI fica em `GET /openapi/v1.json`.
