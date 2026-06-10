# Referência: Métricas de Atividade (ACTIVE_FLAG_*)

> **Este arquivo é apenas referência.** A execução usa o `METRIC_QUERY` do catálogo
> de forma dinâmica — ver `references/query-dynamic.md`.

---

## Mapeamento conhecido: METRIC_ID → TOOL → fonte

| METRIC_ID | METRIC_NAME                    | TOOL               | Tabela fonte                               | Observação                                      |
|-----------|--------------------------------|--------------------|--------------------------------------------|-------------------------------------------------|
| 1566      | ACTIVE_FLAG_CLAUDECODE         | claude-code        | BT_GENPROD_CLAUDE_DAILY_TOOL_USAGE         | Segunda fonte: BT_GENPROD_CLAUDE_CODE_USAGE_REPORT_METRICS (Manual Entry, até fev/2026) |
| 1695      | ACTIVE_FLAG_CLAUDEAI           | claude-ai          | BT_GENPROD_CLAUDE_DAILY_TOOL_USAGE         |                                                 |
| 1696      | ACTIVE_FLAG_CLAUDE_COWORK      | cowork             | BT_GENPROD_CLAUDE_DAILY_TOOL_USAGE         |                                                 |
| 1697      | ACTIVE_FLAG_CLAUDE_SHEET_AGENT | sheet_agent        | BT_GENPROD_CLAUDE_DAILY_TOOL_USAGE         |                                                 |
| 1698      | ACTIVE_FLAG_CLAUDE_SLACK       | claude-slack       | BT_GENPROD_CLAUDE_DAILY_TOOL_USAGE         |                                                 |
| 1699      | ACTIVE_FLAG_CLAUDE_BROWSER_USE | claude-browser-use | BT_GENPROD_CLAUDE_DAILY_TOOL_USAGE         |                                                 |

Para outros provedores (copilot, codex, cursor, v0, github coding agent):
consultar `LK_GOV_KYX_METRICS` — o campo `METRIC_QUERY` tem a fonte correta.

---

## Lógica de agregação para atividade

- Campo de chave: `KEY` (username do usuário ativo)
- Agrupamento: `COUNT(DISTINCT KEY)` por período
- O KYX armazena `VALUE = 1` por usuário por dia → `SUM(VALUE)` no KYX ≠ usuários únicos
- Para comparar corretamente: usar `COUNT(DISTINCT KEY)` no KYX também quando possível

## Causa especial: métrica 1566 com duas fontes

O job KYX da 1566 combina:
1. `BT_GENPROD_CLAUDE_DAILY_TOOL_USAGE` (dados diários via tool usage)
2. `BT_GENPROD_CLAUDE_CODE_USAGE_REPORT_METRICS` com `AUD_INS_SOURCE = 'Manual Entry – Premium Users Usage'` — válida apenas até `2026-02-01`

Se `DIFF < 0` em jan-fev/2026 para a 1566, investigar sobreposição entre as duas fontes.
