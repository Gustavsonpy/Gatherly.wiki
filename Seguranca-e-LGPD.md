# Segurança e LGPD

## Autenticação

- Login com e-mail e senha em `POST /api/login` (`AuthController`).
- Senhas armazenadas com **BCrypt** (hash + salt); o hash nunca sai da API.
- A API emite um **JWT** assinado com HMAC-SHA256, válido por **120 minutos**, com `Issuer`/`Audience` validados e `ClockSkew = 0`.
- O frontend guarda o token e o envia em toda requisição pelo `auth.interceptor.ts`.

## Autorização

| Camada | Mecanismo |
|---|---|
| Rotas do front | `authGuard` (login) e `adminGuard` (admin) em `app.routes.ts` |
| Endpoints da API | `[Authorize]` e `[Authorize(Roles = "Admin")]` (painel admin e criação de categorias); a listagem de usuários exige login |
| Revalidação | Em `Program.cs` (`OnTokenValidated`), cada requisição confere no banco se o usuário existe, **se não está suspenso** e se ainda é admin |
| Regras de propriedade | Serviços conferem o dono do recurso (ex.: só o organizador edita/cancela/exclui o evento; cada usuário só lê/marca as próprias notificações) |

O ID do usuário vem **sempre do token** (`ICurrentUserService`), nunca do corpo da requisição — evita que alguém aja em nome de outro.

## OWASP Top 10 — mitigações

| Risco | Mitigação |
|---|---|
| Injeção (SQL) | EF Core com consultas parametrizadas |
| Quebra de controle de acesso | `[Authorize]`, papéis, checagem de dono, ID vindo do token |
| Falhas criptográficas | BCrypt, HTTPS (`UseHttpsRedirection` + HTTPS do App Service) |
| XSS | Angular escapa interpolações por padrão |
| Exposição de dados | DTOs públicos (`UserPublicDTO`) sem e-mail, data de nascimento ou flags |
| Configuração insegura | Segredos em variáveis de ambiente / App Settings; `appsettings.Local.json` no `.gitignore`; CORS restrito às origens do front |
| Negação de serviço por regex (ReDoS) | Expressões de validação (`UserFieldValidator`) com **tempo limite de 100 ms** |
| Entrada inválida | DTOs com `[Required]`/`[MaxLength]`/`[Range]` + validações nos serviços; limites de texto em avaliações e denúncias |
| Upload malicioso | `ImageFileValidator` valida tamanho, extensão e a **assinatura binária** (magic bytes) do arquivo |
| Componentes vulneráveis | Dependabot + SonarCloud |

## LGPD

### Dados coletados e finalidade

| Dado | Finalidade |
|---|---|
| Nome, foto, descrição, cidade | Perfil público e descoberta de eventos na cidade |
| E-mail | Login (não é exibido a outros usuários) |
| Data de nascimento | Garantir a idade mínima de 13 anos para usar a plataforma |
| Senha | Autenticação (somente o hash) |
| Participações, comentários, avaliações | Funcionamento do serviço |
| Denúncias | Moderação e segurança da comunidade |

**Minimização:** a plataforma não coleta documento, telefone nem localização em tempo real.

### Direitos do titular

- **Acesso e correção:** tela `/settings` (`GET/PUT /api/user/me`).
- **Exclusão:** `<implementar ou descrever o processo — a RFC promete exclusão/anonimização da conta pelas configurações ou via administradores>`.

### Consentimento e transparência

`<adicionar: termo de uso / política de privacidade aceitos no cadastro>`

## Acessibilidade (WCAG 2.1)

`<descrever: contraste, textos alternativos nas imagens, navegação por teclado, labels nos formulários>`
