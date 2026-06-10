# Query: Usuários em CORE que não estão no KYX

Usada no Passo 5 do skill.md. Identifica a causa #1 de divergência:
usuários que existem nas fontes CORE mas não foram registrados no KYX histórico.

Substituir antes de executar:
- `{DATE_START}` — data início
- `{DATE_END}` — data fim
- `{ACTIVITY_METRIC_IDS}` — IDs das métricas de atividade (descobertos no Passo 2)

---

## Query principal: quais usuários estão no CORE mas não no KYX?

```sql
WITH core_users AS (

  -- Todos os usuários ativos nas fontes CORE para métricas de atividade
  -- Fonte 1: BT_GENPROD_CLAUDE_DAILY_TOOL_USAGE (claude-code, claude-ai, cowork, etc.)
  SELECT
    CASE TOOL
      WHEN 'claude-code'      THEN 1566
      WHEN 'claude-ai'        THEN 1695
      WHEN 'cowork'           THEN 1696
      WHEN 'sheet_agent'      THEN 1697
      WHEN 'claude-slack'     THEN 1698
      WHEN 'claude-browser-use' THEN 1699
    END AS METRIC_ID,
    TOOL,
    USERNAME AS KEY,
    REF_DATE_DT
  FROM `meli-bi-data.WHOWNER.BT_GENPROD_CLAUDE_DAILY_TOOL_USAGE`
  WHERE ACTIVITY_FLAG = 1
    AND REF_DATE_DT BETWEEN '{DATE_START}' AND '{DATE_END}'
    AND USERNAME IS NOT NULL
    AND TOOL IN ('claude-code','claude-ai','cowork','sheet_agent','claude-slack','claude-browser-use')

  UNION ALL

  -- Fonte 2: entrada manual/premium (apenas claude-code, até fev/2026)
  SELECT
    1566 AS METRIC_ID,
    'claude-code' AS TOOL,
    USERNAME AS KEY,
    DATE(INFORMATION_DATE) AS REF_DATE_DT
  FROM `meli-bi-data.WHOWNER.BT_GENPROD_CLAUDE_CODE_USAGE_REPORT_METRICS`
  WHERE AUD_INS_SOURCE = 'Manual Entry – Premium Users Usage'
    AND DATE(INFORMATION_DATE) <= '2026-02-01'
    AND DATE(INFORMATION_DATE) BETWEEN '{DATE_START}' AND '{DATE_END}'
    AND USERNAME IS NOT NULL
),

-- Usuários distintos por métrica no CORE
core_distinct AS (
  SELECT
    METRIC_ID,
    TOOL,
    KEY,
    MIN(REF_DATE_DT) AS FIRST_SEEN_CORE,
    MAX(REF_DATE_DT) AS LAST_SEEN_CORE,
    COUNT(DISTINCT REF_DATE_DT) AS DAYS_ACTIVE_CORE
  FROM core_users
  WHERE METRIC_ID IS NOT NULL
  GROUP BY 1, 2, 3
),

-- Usuários registrados no KYX no mesmo período
kyx_users AS (
  SELECT
    METRIC_ID,
    KEY,
    MIN(REF_DATE_DT) AS FIRST_SEEN_KYX,
    MAX(REF_DATE_DT) AS LAST_SEEN_KYX,
    COUNT(DISTINCT REF_DATE_DT) AS DAYS_IN_KYX
  FROM `meli-bi-data.WHOWNER.BT_GOV_KYX_HIST`
  WHERE METRIC_ID IN ({ACTIVITY_METRIC_IDS})
    AND REF_DATE_DT BETWEEN '{DATE_START}' AND '{DATE_END}'
    AND METRIC_VIG_FLAG = 1
  GROUP BY 1, 2
),

-- Totais por métrica para calcular %
totals AS (
  SELECT
    METRIC_ID,
    COUNT(DISTINCT KEY) AS TOTAL_CORE_USERS
  FROM core_distinct
  GROUP BY 1
)

SELECT
  c.METRIC_ID,
  c.TOOL,
  c.KEY             AS USERNAME,
  c.FIRST_SEEN_CORE,
  c.LAST_SEEN_CORE,
  c.DAYS_ACTIVE_CORE,
  k.FIRST_SEEN_KYX,
  k.LAST_SEEN_KYX,
  k.DAYS_IN_KYX,
  CASE
    WHEN k.KEY IS NULL THEN 'MISSING_IN_KYX'           -- existe no CORE, ausente no KYX
    WHEN c.DAYS_ACTIVE_CORE > k.DAYS_IN_KYX THEN 'PARTIAL_IN_KYX'  -- KYX tem menos dias que CORE
    ELSE 'OK'
  END AS STATUS,
  t.TOTAL_CORE_USERS
FROM core_distinct c
LEFT JOIN kyx_users k
  ON c.METRIC_ID = k.METRIC_ID
  AND c.KEY = k.KEY
JOIN totals t ON c.METRIC_ID = t.METRIC_ID
WHERE k.KEY IS NULL OR c.DAYS_ACTIVE_CORE > k.DAYS_IN_KYX  -- mostrar só os problemáticos
ORDER BY c.METRIC_ID, STATUS, c.DAYS_ACTIVE_CORE DESC
```

---

## Query de resumo: contagem agregada por métrica

Para ver o impacto por métrica sem listar cada usuário:

```sql
WITH core_users AS (
  SELECT
    CASE TOOL
      WHEN 'claude-code'        THEN 1566
      WHEN 'claude-ai'          THEN 1695
      WHEN 'cowork'             THEN 1696
      WHEN 'sheet_agent'        THEN 1697
      WHEN 'claude-slack'       THEN 1698
      WHEN 'claude-browser-use' THEN 1699
    END AS METRIC_ID,
    USERNAME AS KEY
  FROM `meli-bi-data.WHOWNER.BT_GENPROD_CLAUDE_DAILY_TOOL_USAGE`
  WHERE ACTIVITY_FLAG = 1
    AND REF_DATE_DT BETWEEN '{DATE_START}' AND '{DATE_END}'
    AND USERNAME IS NOT NULL
    AND TOOL IN ('claude-code','claude-ai','cowork','sheet_agent','claude-slack','claude-browser-use')
),
kyx_users AS (
  SELECT METRIC_ID, KEY
  FROM `meli-bi-data.WHOWNER.BT_GOV_KYX_HIST`
  WHERE METRIC_ID IN ({ACTIVITY_METRIC_IDS})
    AND REF_DATE_DT BETWEEN '{DATE_START}' AND '{DATE_END}'
    AND METRIC_VIG_FLAG = 1
)
SELECT
  c.METRIC_ID,
  COUNT(DISTINCT c.KEY)                                              AS CORE_USERS,
  COUNT(DISTINCT k.KEY)                                              AS KYX_USERS,
  COUNT(DISTINCT CASE WHEN k.KEY IS NULL THEN c.KEY END)            AS MISSING_IN_KYX,
  ROUND(
    SAFE_DIVIDE(
      COUNT(DISTINCT CASE WHEN k.KEY IS NULL THEN c.KEY END),
      COUNT(DISTINCT c.KEY)
    ) * 100, 2
  )                                                                  AS MISSING_PCT
FROM core_users c
LEFT JOIN kyx_users k ON c.METRIC_ID = k.METRIC_ID AND c.KEY = k.KEY
WHERE c.METRIC_ID IS NOT NULL
GROUP BY 1
ORDER BY MISSING_PCT DESC
```

## Interpretação dos resultados

| STATUS          | Significado                                                    | Ação recomendada                              |
|-----------------|----------------------------------------------------------------|-----------------------------------------------|
| MISSING_IN_KYX  | Usuário ativo no CORE, nunca aparece no KYX                    | Verificar se job KYX processa esse usuário    |
| PARTIAL_IN_KYX  | KYX tem menos dias do que o CORE para esse usuário             | Possível delay ou falha pontual de ingestão   |
| OK              | Usuário está em ambas as fontes com mesma cobertura            | Nenhuma ação necessária                       |

## Notas importantes

- **Métrica 1566 (ClaudeCode)**: tem duas fontes — `BT_GENPROD_CLAUDE_DAILY_TOOL_USAGE` e entrada manual até fev/2026. Usuários podem aparecer apenas na fonte manual e não ser capturados pelo job KYX principal.
- Um `MISSING_PCT` alto (> 5%) geralmente indica que o job KYX tem um filtro de usuário diferente da fonte CORE (ex: filtra por `METRIC_VIG_FLAG` com critério diferente).
- Usuários com `DAYS_ACTIVE_CORE = 1` e `MISSING_IN_KYX` podem ser usuários novos que ainda não foram processados (delay de T+1).
