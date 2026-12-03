# Gatherly — Wiki

> Plataforma web para **criar, descobrir e participar de eventos informais** (futebol entre amigos, jogos, encontros, atividades culturais), com controle de vagas, comentários, avaliação entre usuários e moderação.

**Projeto de Portfólio — Engenharia de Software, Católica SC**
**Autor:** Gustavo Mafra Paluski · **Linha de projeto:** Web Apps

| | |
|---|---|
| 🌐 Aplicação em produção | https://gatherly-front-c2bghkabgvaraefc.belgiumcentral-01.azurewebsites.net |
| 🔌 API (health check) | https://gatherly-api-ewffe4anekgee5c0.chilecentral-01.azurewebsites.net/health |
| 📦 Repositório | https://github.com/Gustavsonpy/Gatherly |
| 🔎 Qualidade (SonarCloud) | https://sonarcloud.io/project/overview?id=Gustavsonpy_Gatherly |
| 📄 RFC (planejamento do 7º semestre) | [README do repositório](https://github.com/Gustavsonpy/Gatherly#readme) |

---

## O problema em uma frase

Eventos informais são cancelados por falta de participantes, e a organização acontece espalhada em grupos de mensagens onde confirmações se perdem. Pessoas recém-chegadas a uma cidade não têm onde descobrir essas atividades.

## A solução

Um único lugar onde o organizador publica o evento (data, local no mapa, categoria e limite de vagas) e as pessoas da cidade confirmam presença, conversam nos comentários, são **notificadas** de alterações ou cancelamentos e, depois do evento, avaliam umas às outras — criando confiança para o próximo encontro.

---

## Mapa da Wiki

| Página | Conteúdo |
|---|---|
| [Visão do Produto](Visao-do-Produto) | Problema, evidências, público-alvo, objetivos e KPIs |
| [Requisitos](Requisitos) | Requisitos funcionais, não funcionais e regras de negócio, com status de implementação |
| [Casos de Uso e Fluxos de Negócio](Casos-de-Uso-e-Fluxos) | Os fluxos completos do sistema, passo a passo |
| [Arquitetura](Arquitetura) | Diagramas C4, camadas do backend, organização do frontend |
| [Modelo de Dados](Modelo-de-Dados) | DER, entidades e migrations |
| [API — Endpoints](API-Endpoints) | Referência das rotas REST |
| [Decisões Técnicas (ADRs)](Decisoes-Tecnicas) | Por que cada tecnologia/padrão foi escolhido e os trade-offs |
| [Como Rodar Localmente](Como-Rodar-Localmente) | Setup de desenvolvimento passo a passo |
| [Deploy e CI/CD](Deploy-e-CI-CD) | Pipeline, ambientes, deploy na Azure e rollback |
| [Testes e Qualidade](Testes-e-Qualidade) | TDD, cobertura, SonarCloud, peer review |
| [Observabilidade](Observabilidade) | Health checks, logs e monitoramento |
| [Segurança e LGPD](Seguranca-e-LGPD) | Autenticação, autorização, OWASP e privacidade |
| [Como Contribuir](Como-Contribuir) | Fluxo de branches, PRs e padrão de commits |

---

## Stack em resumo

| Camada | Tecnologia |
|---|---|
| Frontend | Angular 22 (standalone components, signals), Tailwind CSS 4 (com modo escuro), Leaflet (mapa) |
| Backend | ASP.NET Core (.NET 10), Entity Framework Core, JWT, BCrypt |
| Banco de dados | PostgreSQL 17 |
| Armazenamento de imagens | Azure Blob Storage (produção) / disco local (desenvolvimento) |
| Testes | xUnit + coverlet (backend), Vitest + jsdom (frontend) |
| CI/CD | GitHub Actions → Azure App Service |
| Qualidade | SonarCloud, Dependabot |
| Containers | Docker + Docker Compose |
