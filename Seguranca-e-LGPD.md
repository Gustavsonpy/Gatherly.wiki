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

### Termos de uso e consentimento

- Os **termos de uso e a política de privacidade** ficam na página pública `/termos` (`pages/terms`), acessível sem login.
- No cadastro (`/register`), o usuário só cria a conta depois de marcar **"Li e estou de acordo com os Termos de uso e a Política de privacidade"** (`Validators.requiredTrue`). Sem o aceite, o formulário não é enviado e mostra uma mensagem de erro (RN20).
- Os links do checkbox abrem `/termos` em **nova aba**, para o usuário não perder o que já preencheu.
- A política descreve os dados coletados e a finalidade de cada um (tabela acima), o que não é coletado, a segurança aplicada e os direitos do titular.
- Contato para dúvidas e pedidos sobre dados pessoais: **gatherlyctl@gmail.com**.

### Direitos do titular

- **Acesso e correção:** tela `/settings` (`GET/PUT /api/user/me`).
- **Bloqueio:** administradores podem suspender uma conta, que deixa de autenticar na próxima requisição (RN15).
- **Exclusão:** por enquanto, solicitada pelo e-mail de contato (gatherlyctl@gmail.com), como informado na política de privacidade.

### Trabalho futuro

- **Exclusão da conta pelo próprio usuário**, prevista na seção 6.1 da RFC: remoção ou anonimização dos dados pessoais pela tela de configurações. Ainda não implementada.
- **Registro do aceite dos termos** no banco (data e versão aceita), para comprovar o consentimento. Hoje o aceite é validado só no formulário de cadastro.

## Acessibilidade (WCAG 2.1)

O que já está aplicado na interface:

| Critério | Como é atendido |
|---|---|
| Idioma da página | `<html lang="pt-BR">` em `index.html`, para leitores de tela usarem a pronúncia correta |
| Textos alternativos | Imagens com conteúdo têm `alt` descritivo (logo, preview da imagem do evento); imagens decorativas usam `alt=""` para serem ignoradas por leitores de tela |
| Botões só com ícone | `aria-label` no menu da barra lateral ("Abrir menu") e no sino ("Notificações"), com `aria-expanded` indicando se estão abertos; textos `sr-only` onde o rótulo visual é só um ícone |
| Formulários | Campos com `<label>` associados por `for`/`id`; erros de validação exibidos junto de cada campo |
| Modais | O modal de confirmação usa `role="dialog"`, `aria-modal="true"` e `aria-labelledby` |
| Mensagens dinâmicas | O toaster usa `aria-live="polite"`, então leitores de tela anunciam sucesso e erro |
| Teclado | Elementos interativos são botões e links nativos (`<button type="button">`), alcançáveis por Tab; a tecla **Esc** fecha o menu lateral |
| Contraste | Paleta definida para os temas claro e escuro (variante `dark:` do Tailwind), seguindo a preferência do sistema operacional |

**Limitações conhecidas:** o mini-mapa (Leaflet) é só ilustrativo e não é navegável por teclado; o endereço do evento aparece também em texto, então a informação não depende do mapa.

## Licenças e software de terceiros

O Gatherly é distribuído sob a **licença MIT** (arquivo `LICENSE` do repositório). Componentes e dados de terceiros:

| Componente | Licença / termos | Como é respeitado |
|---|---|---|
| Angular, Tailwind CSS, Leaflet | MIT / BSD-2 (Leaflet) | Uso como dependências npm, sem alteração do código delas |
| ASP.NET Core, EF Core, Npgsql, Azure Storage SDK | MIT | Pacotes NuGet |
| BCrypt.Net-Next | MIT | Pacote NuGet |
| Mapas do **OpenStreetMap** | ODbL — exige crédito | O mini-mapa mostra "© OpenStreetMap" (`mini-map.ts`), conforme a política de uso dos tiles |
| Geocodificação **Photon** e **Nominatim** | Dados OpenStreetMap (ODbL) | Uso dentro da política de uso: chamadas sob demanda e fallback entre provedores |
| Lista de cidades do **IBGE** | Dados públicos do governo federal | Consulta à API pública de localidades |
