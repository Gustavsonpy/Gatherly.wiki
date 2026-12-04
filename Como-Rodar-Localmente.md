# Como Rodar Localmente

Há duas formas: **Docker Compose** (mais rápido, sobe tudo) ou **manual** (melhor para desenvolver com hot reload).

## Pré-requisitos

| Ferramenta | Versão |
|---|---|
| Git | qualquer |
| Docker + Docker Compose | recente |
| .NET SDK | 10.0 (modo manual) |
| Node.js | 22.x (modo manual) |
| PostgreSQL | 17 (modo manual, ou use o container) |

```bash
git clone https://github.com/Gustavsonpy/Gatherly.git
cd Gatherly/project
```

---

## Opção A — Docker Compose

1. Crie o arquivo `project/.env` a partir do exemplo:

   ```bash
   cp .env-example .env
   ```

   ```env
   DB_NAME=gatherly
   DB_USER=postgres
   DB_PASSWORD=uma_senha_forte
   ```

2. A API exige `Jwt:Key` e `Jwt:Issuer`. Adicione-os ao serviço `backend` do `docker-compose.yml` (ou num `docker-compose.override.yml`, que não deve ser commitado):

   ```yaml
   environment:
     - Jwt__Key=uma_chave_com_pelo_menos_32_caracteres
     - Jwt__Issuer=gatherly
   ```

3. Suba:

   ```bash
   docker compose up --build
   ```

| Serviço | URL |
|---|---|
| Frontend | http://localhost:4200 |
| API | http://localhost:8080 (`/health`) |
| PostgreSQL | `localhost:5433` |

> As migrations precisam ser aplicadas no banco e as categorias cadastradas (ver passos 4 e 6 da opção B, apontando para `localhost:5433`).

---

## Opção B — Manual

### 1. Banco de dados

Suba só o Postgres pelo compose ou use uma instalação local:

```bash
docker compose up -d postgres
```

### 2. Configurar a API

Crie `project/API/appsettings.Local.json` (já ignorado pelo Git; carregado só em Development):

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5433;Database=gatherly;Username=postgres;Password=uma_senha_forte"
  },
  "Jwt": {
    "Key": "uma_chave_com_pelo_menos_32_caracteres",
    "Issuer": "gatherly"
  }
}
```

Variáveis opcionais:

| Chave | Para quê | Sem ela |
|---|---|---|
| `AzureStorage:ConnectionString` | Salvar imagens no Azure Blob | Salva em `wwwroot/uploads` |
| `Cors:FrontendOrigin` | Liberar outra origem além de `http://localhost:4200` | Só localhost:4200 |

### 3. Ferramenta do EF Core

```bash
dotnet tool install --global dotnet-ef
```

### 4. Aplicar migrations e rodar a API

```bash
cd project/API
dotnet ef database update
dotnet run
```

A API sobe em `http://localhost:5008` (perfil de `Properties/launchSettings.json`).

### 5. Rodar o frontend

```bash
cd project/frontend
npm ci
npm start
```

Acesse http://localhost:4200. O front aponta para `http://localhost:5008/api` (`src/environments/environment.ts`).

### 6. Cadastrar as categorias

As migrations criam a tabela de categorias vazia, e não há tela para cadastrá-las. Sem categorias, não é possível criar eventos. Rode uma vez no banco:

```sql
INSERT INTO "Categories" ("Id", "Name")
SELECT gen_random_uuid(), nome
FROM unnest(ARRAY['Arte', 'Esportes', 'Games', 'Gastronomia', 'Música', 'Tecnologia', 'Variado']) AS nome
ON CONFLICT ("Name") DO NOTHING;
```

> Os nomes precisam ser exatamente esses: o ícone de cada categoria na página inicial vem do nome (ex.: `Esportes` → `public/icons/esportes.svg`). Rodar de novo não duplica nada.

### 7. Criar um administrador

Cadastre um usuário pela tela e promova-o no banco:

```sql
UPDATE "Users" SET "IsAdmin" = true WHERE "Email" = 'seu@email.com';
```

> Confira o nome exato da tabela/colunas no `AppDbContextModelSnapshot.cs`.

---

## Rodando os testes

```bash
# Backend (xUnit) com cobertura
cd project
dotnet test Tests/API.Tests --collect:"XPlat Code Coverage" --settings Tests/API.Tests/coverlet.runsettings

# Frontend (Vitest) com cobertura
cd project/frontend
npm run test:coverage
```

Mais detalhes em [Testes e Qualidade](Testes-e-Qualidade).
