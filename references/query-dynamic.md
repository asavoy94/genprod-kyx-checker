# Query Dinâmica: Como usar METRIC_QUERY do catálogo

Este arquivo explica o padrão para transformar qualquer `METRIC_QUERY` do catálogo
(`LK_GOV_KYX_METRICS`) em uma query de checagem parametrizada por período e granularidade.

---

## Por que é dinâmico

O campo `METRIC_QUERY` já tem a query CORE pronta para cada métrica, mas sempre filtra
por um único dia: `CURRENT_DATE - 1`.

Para comparar com o KYX em qualquer período (semana, mês, histórico), precisamos:
1. **Substituir** o filtro de data pelo intervalo desejado
2. **Envolver** a query em um CTE que agrega por granularidade
3. **Juntar** com o KYX para calcular a divergência

---

## Passo A — Substituição de data no METRIC_QUERY

Antes de executar, aplicar as seguintes substituições de string no texto de cada `METRIC_QUERY`:

| Padrão original (CURRENT_DATE-1)                        | Substituir por                              |
|---------------------------------------------------------|---------------------------------------------|
| `= DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)`            | `BETWEEN '{DATE_START}' AND '{DATE_END}'`   |
| `= DATE_SUB(CURRENT_DATE, INTERVAL 1 DAY)`              | `BETWEEN '{DATE_START}' AND '{DATE_END}'`   |
| `= CURRENT_DATE - 1`                                    | `BETWEEN '{DATE_START}' AND '{DATE_END}'`   |
| `= CURRENT_DATE() - 1`                                  | `BETWEEN '{DATE_START}' AND '{DATE_END}'`   |
| `>= DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)`           | `BETWEEN '{DATE_START}' AND '{DATE_END}'`   |

> Se o `METRIC_QUERY` usar `DATE(coluna)` como campo de data, o `BETWEEN` se aplica ao mesmo campo:
> `DATE(INFORMATION_DATE) = CURRENT_DATE - 1` → `DATE(INFORMATION_DATE) BETWEEN '{DATE_START}' AND '{DATE_END}'`

---

## Passo B — Wrapper para métricas de ATIVIDADE (COUNT DISTINCT)

Usar quando `METRIC_TYPE = 'activity'` ou `METRIC_NAME LIKE 'ACTIVE_FLAG_%'`.
O `METRIC_QUERY` retorna uma linha por usuário ativo com o campo `KEY` (username).

```sql
-- Template para UMA métrica de atividade
-- Substituir: {METRIC_ID}, {METRIC_QUERY_MODIFICADO}, {GRANULARITY}
WITH metric_raw_{METRIC_ID} AS (
  {METRIC_QUERY_MODIFICADO}
)
SELECT
  {METRIC_ID}                                AS metric_id,
  DATE_TRUNC(REF_DATE_DT, {GRANULARITY})    AS PERIODO,
  COUNT(DISTINCT KEY)                        AS VALUE_CORE
FROM metric_raw_{METRIC_ID}
GROUP BY 1, 2
```

---

## Passo C — Wrapper para métricas de SOMA (SUM)

Usar para tokens, linhas de código, licenças, conversas, custo, etc.
O `METRIC_QUERY` retorna uma linha por dia com o campo `VALUE` (numérico).

```sql
-- Template para UMA métrica de soma
-- Substituir: {METRIC_ID}, {METRIC_QUERY_MODIFICADO}, {GRANULARITY}
WITH metric_raw_{METRIC_ID} AS (
  {METRIC_QUERY_MODIFICADO}
)
SELECT
  {METRIC_ID}                                AS metric_id,
  DATE_TRUNC(REF_DATE_DT, {GRANULARITY})    AS PERIODO,
  SUM(VALUE)                                 AS VALUE_CORE
FROM metric_raw_{METRIC_ID}
GROUP BY 1, 2
```

---

## Passo D — Query completa de comparação CORE vs KYX

Após gerar o CTE de cada métrica (Passos B ou C), montar a query final:

```sql
-- ── KYX (fonte de referência) ──────────────────────────────────────────
WITH kyx AS (
  SELECT
    METRIC_ID,
    METRIC_NAME,
    DATE_TRUNC(REF_DATE_DT, {GRANULARITY}) AS PERIODO,
    -- Atividade: COUNT DISTINCT KEY; Soma: SUM(CAST(VALUE AS NUMERIC))
    -- (o KYX já armazena o valor agregado por dia — somar é seguro)
    SUM(CAST(VALUE AS NUMERIC)) AS VALUE_KYX
  FROM `meli-bi-data.WHOWNER.BT_GOV_KYX_HIST`
  WHERE METRIC_ID IN ({LISTA_DE_METRIC_IDS})
    AND REF_DATE_DT BETWEEN '{DATE_START}' AND '{DATE_END}'
    AND METRIC_VIG_FLAG = 1
  GROUP BY 1, 2, 3
),

-- ── CORE (um CTE por métrica, gerados nos Passos B/C) ─────────────────
{CTE_METRICA_1},
{CTE_METRICA_2},
-- ... repetir para cada métrica

-- ── UNION de todos os CTEs CORE ───────────────────────────────────────
core AS (
  SELECT * FROM metric_raw_{METRIC_ID_1}
  UNION ALL
  SELECT * FROM metric_raw_{METRIC_ID_2}
  -- ...
)

-- ── RESULTADO FINAL ───────────────────────────────────────────────────
SELECT
  COALESCE(c.metric_id,  k.METRIC_ID)   AS metric_id,
  k.METRIC_NAME                         AS metric_name,
  COALESCE(c.PERIODO,    k.PERIODO)     AS PERIODO,
  c.VALUE_CORE,
  k.VALUE_KYX,
  c.VALUE_CORE - k.VALUE_KYX            AS DIFF,
  ROUND(
    SAFE_DIVIDE(c.VALUE_CORE - k.VALUE_KYX, k.VALUE_KYX) * 100,
    2
  )                                     AS DIFF_PCT
FROM core c
FULL OUTER JOIN kyx k
  ON  c.metric_id = k.METRIC_ID
  AND c.PERIODO   = k.PERIODO
ORDER BY metric_id, PERIODO
```

---

## Passo E — Wrapper para MISSING USERS (atividade)

Para checar usuários em CORE sem KYX, o METRIC_QUERY é usado para extrair
a lista de KEYs distintos no período e comparar com o KYX.

```sql
-- Template de missing users para UMA métrica de atividade
WITH core_keys_{METRIC_ID} AS (
  SELECT DISTINCT KEY, REF_DATE_DT
  FROM (
    {METRIC_QUERY_MODIFICADO}
  )
),
kyx_keys_{METRIC_ID} AS (
  SELECT DISTINCT KEY
  FROM `meli-bi-data.WHOWNER.BT_GOV_KYX_HIST`
  WHERE METRIC_ID = {METRIC_ID}
    AND REF_DATE_DT BETWEEN '{DATE_START}' AND '{DATE_END}'
    AND METRIC_VIG_FLAG = 1
)
SELECT
  {METRIC_ID}                                      AS metric_id,
  c.KEY                                            AS username,
  MIN(c.REF_DATE_DT)                               AS first_seen_core,
  MAX(c.REF_DATE_DT)                               AS last_seen_core,
  CASE WHEN k.KEY IS NULL THEN 'MISSING_IN_KYX'
       ELSE 'OK' END                               AS status
FROM core_keys_{METRIC_ID} c
LEFT JOIN kyx_keys_{METRIC_ID} k ON c.KEY = k.KEY
WHERE k.KEY IS NULL   -- remover esta linha para ver todos
GROUP BY 1, 2, 5
ORDER BY first_seen_core DESC
```

---

## Notas de implementação

- **Múltiplas métricas de uma vez**: gerar um CTE por métrica e fazer UNION ALL no final.
  Para períodos longos com muitas métricas, executar em lotes por `METRIC_DIMENSION`.
- **Campo de data variável**: algumas queries usam `REF_DATE_DT`, outras `INFORMATION_DATE`.
  O `METRIC_QUERY` já usa o campo correto para cada fonte — a substituição de string funciona
  independentemente do nome da coluna.
- **Atividade vs Soma — como distinguir**:
  - `METRIC_TYPE = 'activity'` → COUNT DISTINCT KEY
  - `METRIC_NAME LIKE 'ACTIVE_%'` → COUNT DISTINCT KEY
  - Qualquer outro → SUM VALUE
- **KYX para atividade**: o KYX armazena `VALUE = 1` por usuário por dia para métricas
  de atividade. `SUM(VALUE)` no KYX equivale a COUNT de user-days, não usuários únicos.
  Para comparar corretamente, o KYX deve ser `COUNT(DISTINCT KEY)` também — verificar
  se o job KYX usa deduplicação antes de gravar.
