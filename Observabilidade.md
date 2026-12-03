# Observabilidade

O Gatherly é monitorado com o **Azure Application Insights**, ferramenta de monitoramento e observabilidade (APM) da Azure, ligado ao App Service `gatherly-api`.

## Application Insights

- **Como foi configurado:** habilitado direto no App Service (**Configurações → Application Insights**), conectado ao recurso `gatherly-api`. Para .NET, o App Service instrumenta a aplicação automaticamente, **sem alterar o código** da API.
- **O que é coletado:**
  - todas as requisições HTTP, com rota, status e tempo de resposta;
  - exceções não tratadas, com stack trace;
  - dependências: chamadas ao PostgreSQL, ao Blob Storage e a serviços externos;
  - métricas do servidor (CPU, memória, requisições por segundo).

## Health checks

| Endpoint | Verifica |
|---|---|
| `GET /health` | A API está no ar |
| `GET /health/db` | A API consegue conectar ao PostgreSQL |

São usados pelo `docker-compose.yml` (healthcheck do container da API) e servem de alvo para testes de disponibilidade.

## Logs

- `ILogger<T>` nos serviços: ações administrativas (suspensão, cancelamento, remoção de comentário) e falhas de armazenamento de imagem são registradas.
- Em produção, os logs aparecem no **Log Stream** do App Service.

## Métricas acompanhadas

| Métrica | Ligada a | Meta | Onde ver |
|---|---|---|---|
| Tempo de resposta | RNF01 / KPI | < 3 s | Application Insights → Desempenho |
| Disponibilidade | RNF02 | ≥ 95% | Application Insights → Disponibilidade / `/health` |
| Taxa de erros 5xx | Estabilidade | < 1% das requisições | Application Insights → Falhas |
| Falhas no `/health/db` | Banco | 0 | `/health/db` |

## Onde ver um erro em produção

1. No portal da Azure, abrir o Application Insights `gatherly-api` → **Investigar → Falhas**.
2. Filtrar pela operação (ex.: `POST /api/event/create`) ou pelo código de resposta.
3. Abrir uma ocorrência para ver a exceção, o stack trace e a sequência de chamadas (incluindo a consulta ao banco).
4. Para acompanhar em tempo real, usar **Live Metrics**; para mensagens do `ILogger`, o **Log Stream** do App Service.

## Próximos passos

- Teste de disponibilidade periódico em `/health`, com alerta por e-mail em caso de falha.
