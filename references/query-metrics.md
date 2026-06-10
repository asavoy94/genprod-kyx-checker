# Referência: Métricas de Soma (tokens, linhas, licença, custo, conversas)

> **Este arquivo é apenas referência.** A execução usa o `METRIC_QUERY` do catálogo
> de forma dinâmica — ver `references/query-dynamic.md`.

---

## Mapeamento conhecido: METRIC_ID → tipo → fonte

### Tokens (todos os tools combinados)

| METRIC_ID | METRIC_NAME          | Campo fonte                      |
|-----------|----------------------|----------------------------------|
| 1575      | TOKENS_INPUT_ALL     | TOKENS_INPUT                     |
| 1576      | TOKENS_OUTPUT_ALL    | TOKENS_OUTPUT                    |
| 1671      | TOKENS_CACHE_WRITE   | TOKENS_CACHE_WRITE               |
| 1672      | TOKENS_CACHE_READ    | TOKENS_CACHE_READ                |

**Tabela fonte:** `BT_GENPROD_CLAUDE_DAILY_TOOL_USAGE` — sem filtro de TOOL (todos combinados)

### Tokens por tool

| Faixa de IDs | TOOL               |
|--------------|--------------------|
| 1770–1773    | claude-code        |
| 1774–1777    | claude-ai          |
| 1778–1781    | cowork             |
| 1782–1785    | sheet_agent        |
| 1786–1789    | claude-slack       |
| 1790–1793    | claude-browser-use |

Sequência dentro de cada faixa: INPUT, OUTPUT, CACHE_WRITE, CACHE_READ

### Linhas de código Claude Code

| METRIC_ID | METRIC_NAME               | Tabelas fonte                                                                          |
|-----------|---------------------------|----------------------------------------------------------------------------------------|
| 1577      | LINES_SUGGESTED           | BT_GENPROD_CLAUDE_CODE_USAGE_REPORT_METRICS + BT_GENPROD_CLAUDE_CODE_ANALYTICS_USERS  |
| 1578      | LINES_ACCEPTED            | idem                                                                                   |
| 1579      | LINES_REJECTED            | idem                                                                                   |
| 1580      | EDIT_TOOL_ACCEPTED        | idem                                                                                   |
| 1581      | MULTI_EDIT_TOOL_ACCEPTED  | idem                                                                                   |
| 1582      | NOTEBOOK_EDIT_ACCEPTED    | idem                                                                                   |
| 1583      | WRITE_TOOL_ACCEPTED       | idem                                                                                   |

**Atenção:** métricas 1577-1583 têm **duas fontes que se somam** — `USAGE_REPORT_METRICS`
e `ANALYTICS_USERS`. Verificar sobreposição de período se `DIFF` for grande.

### Licença

| METRIC_ID | METRIC_NAME                      | Lógica                                              |
|-----------|----------------------------------|-----------------------------------------------------|
| 1567      | ACTIVE_LICENSE_FLAG_CLAUDECODE   | User-days: 1 por usuário por dia com licença ativa  |

**Tabelas fonte:** `LK_GENPROD_CLAUDE_CODE_USERS` + `LK_GENPROD_CLAUDE_STAND_PREMIUM_USERS`

---

## Lógica de agregação para soma

- Agrupamento: `SUM(VALUE)` por período e granularidade
- O KYX armazena o valor do dia — somar por período é correto
- Para licença: o valor cresce linearmente com o número de dias no período (é user-days, não usuários únicos)
