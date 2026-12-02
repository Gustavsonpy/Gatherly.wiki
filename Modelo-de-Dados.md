# Modelo de Dados

Banco **PostgreSQL**, mapeado com **Entity Framework Core** (code-first). As restrições ficam em `project/API/Data/Configurations/*` (Fluent API) e o histórico do schema em `project/API/Migrations/`.

![DER](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/DER_CORRIGIDO.png)

> ⚠️ O DER acima é da RFC. Desde então o modelo evoluiu (data de fim, cancelamento, endereço detalhado, `LeftAt`, denúncia de evento, remoção de nível, notificações). **Atualize a imagem** para refletir as entidades abaixo.

## Entidades

### User
| Campo | Tipo | Observação |
|---|---|---|
| Id | Guid | PK |
| Name | string | obrigatório |
| Email | string | **único** |
| Birthday | DateTime | |
| HashPassword | string | hash BCrypt, nunca exposto |
| Description, City, UrlPhoto | string? | perfil |
| IsSuspended | bool | default `false` — suspenso não autentica |
| IsAdmin | bool | default `false` |
| RegisterDate | DateTime | |

### Event
| Campo | Tipo | Observação |
|---|---|---|
| Id | Guid | PK |
| Title, Description | string | obrigatórios |
| DateTimeStart, DateTimeEnd | DateTime | início não pode ser no passado |
| Localization, City | string | |
| PlaceName, Street, District, State | string? | endereço detalhado (geocodificação) |
| Latitude, Longitude | double? | mapa |
| MaxCapacity | int | limite de vagas |
| UrlImage | string | imagem no Blob Storage |
| CanceledAt | DateTime? | preenchido quando cancelado |
| UserId | Guid | FK → User (organizador), indexado |
| CategoryId | Guid | FK → Category, indexado |

### EventParticipant
| Campo | Tipo | Observação |
|---|---|---|
| Id | Guid | PK |
| UserId, EventId | Guid | FKs — **único (UserId, EventId)** |
| RegisterDate | DateTime | |
| LeftAt | DateTime? | saída do evento (mantém histórico) |

### Comment
`Id`, `Text`, `RegisterDate`, `EventId` (FK, indexado), `UserId` (FK).

### UserRating
`Id`, `Rate` (1–5), `Description?`, `CreatedAt`, `ReporterId` (quem avalia), `RatedUserId`, `EventId` — **único (ReporterId, RatedUserId, EventId)**: uma avaliação por pessoa por evento.

### UserReport
`Id`, `ReporterId`, `ReportedUserId?` (nulo = denúncia do evento), `EventId`, `Reason` (enum `ReportReason`), `Description`, `Status` (`Pending`, `Resolved`, `Dismissed`), `CreatedAt`. Índices únicos impedem denúncia duplicada pelo mesmo motivo.

### Notification
| Campo | Tipo | Observação |
|---|---|---|
| Id | Guid | PK |
| Message | string | obrigatório, até 300 caracteres |
| CreatedAt | DateTime | |
| ReadAt | DateTime? | nulo = não lida |
| UserId | Guid | FK → User (destinatário), indexado |
| EventId | Guid | FK → Event |

### Category
`Id`, `Name` (**único**, até 100 caracteres). Ex.: esportes, games, música, tecnologia, gastronomia, arte, variado. Só administradores criam categorias.

## Relacionamentos

```
User 1───N Event            (organiza)
User N───N Event            via EventParticipant (participa)
Event 1──N Comment ──N──1 User
Category 1──N Event
UserRating:  User (avaliador) → User (avaliado) no contexto de um Event
UserReport:  User (denunciante) → User? / Event
Notification: User 1──N Notification N──1 Event
```

## Migrations

O schema é versionado por migrations do EF Core (25 até 30/11/2026). Principais marcos:

| Migration | O que fez |
|---|---|
| `initial migration` / `usersMigration` | Estrutura inicial e usuários |
| `AddCategory`, `FixEvent` | Categorias e ajustes de evento |
| `AddComment` | Comentários |
| `AddEventParticipants` | Participação em eventos |
| `AddDateTimeEndEvents`, `AddCanceledAtEvents` | Fim do evento e cancelamento |
| `AddLeftAtToEventParticipant` | Histórico de saída |
| `AddUniqueUserReportIndex`, `AddUserRating` | Denúncia sem duplicidade, avaliações |
| `AddEventPlaceDetails` | Endereço detalhado e coordenadas |
| `AddEventReport` | Denúncia de evento |
| `RemoveEventLevel` | Remoção do campo "nível" |
| `AddNotification` | Tabela de notificações |

Comandos úteis:

```bash
cd project/API
dotnet ef migrations add NomeDaMigration
dotnet ef database update
```
