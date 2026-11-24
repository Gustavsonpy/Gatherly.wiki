# Observabilidade

> ⚠️ **Página com pendência.** O playbook exige uma ferramenta de **monitoramento ou observabilidade** (núcleo comum de engenharia — ex.: New Relic, Datadog, Grafana, Prometheus, Zabbix). Hoje o projeto tem health checks e logs, mas **nenhuma ferramenta de monitoramento configurada**. Complete esta página depois de configurar uma.

## O que já existe

### Health checks

| Endpoint | Verifica |
|---|---|
| `GET /health` | A API está no ar |
| `GET /health/db` | A API consegue conectar ao PostgreSQL |

São usados pelo `docker-compose.yml` (healthcheck do container da API) e podem ser usados por monitores externos de uptime.

### Logs

- `ILogger<T>` nos serviços — ações administrativas (suspensão, cancelamento, remoção de comentário) e falhas de armazenamento de imagem são registradas.
- Em produção, os logs vão para o **Log Stream** do Azure App Service.

## O que configurar `<escolha uma opção e documente>`

**Opção recomendada (menor esforço na Azure): Application Insights**
1. Criar um recurso Application Insights e ligá-lo ao App Service `gatherly-api` (e ao `gatherly-front`).
2. Adicionar o pacote `Microsoft.ApplicationInsights.AspNetCore` e `builder.Services.AddApplicationInsightsTelemetry();`.
3. Configurar `APPLICATIONINSIGHTS_CONNECTION_STRING` nas variáveis do App Service.
4. Criar um **teste de disponibilidade** apontando para `/health` e um **alerta** de falha.

**Alternativas aceitas pelo playbook:** New Relic, Datadog (ambos com plano gratuito), Grafana Cloud + Prometheus.

## Métricas a acompanhar

| Métrica | Ligada a | Meta |
|---|---|---|
| Tempo de resposta (p95) | RNF01 / KPI | < 3 s |
| Disponibilidade | RNF02 | ≥ 95% |
| Taxa de erros 5xx | Estabilidade | `<definir>` |
| Falhas no `/health/db` | Banco | 0 |

## Onde ver um erro em produção

`<preencher após configurar: ex. "Application Insights → Failures, filtrando pela operação">`
