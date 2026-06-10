# Query: Verificação de usuários em LK_MELI_PEOPLE

Usada no Passo 6 do skill.md. Após identificar usuários que estão em CORE mas não no KYX,
verificar se esses usuários existem na tabela de People da MELI para determinar
a causa raiz da divergência.

---

## Schema relevante de LK_MELI_PEOPLE

| Campo              | Tipo    | Descrição                                           |
|--------------------|---------|-----------------------------------------------------|
| USERNAME           | STRING  | Username do colaborador (chave de join)              |
| FULL_NAME          | STRING  | Nome completo                                       |
| EMAIL              | STRING  | E-mail corporativo                                  |
| STATUS             | STRING  | Status de emprego: `Active` ou `Inactive`           |
| START_DATE         | DATE    | Data de início na empresa                           |
| END_DATE           | DATE    | Data de desligamento (NULL se ainda ativo)           |
| COUNTRY            | STRING  | País do colaborador                                 |
| HIRING_TYPE        | STRING  | `Internal` ou `External` (terceirizado)             |
| TITLE              | STRING  | Cargo / função                                      |
| DEPARTMENT         | STRING  | Departamento                                        |
| MANAGER_USERNAME   | STRING  | Username do gestor direto                           |
| SENIORITY_LEVEL    | STRING  | Nível de senioridade                                |

---

## Query principal: cruzar usuários faltando no KYX com People

```sql
-- Substituir {MISSING_USERS_LIST} pela lista de usernames do Passo 5
-- Exemplo: ('user1', 'user2', 'user3')

WITH missing_users AS (
  -- Lista de usuários em CORE mas não no KYX (resultado do Passo 5)
  SELECT
    METRIC_ID,
    USERNAME,
    FIRST_SEEN_CORE,
    LAST_SEEN_CORE,
    DAYS_ACTIVE_CORE
  FROM (
    -- Injetar aqui o resultado da query de missing users do Passo 5
    -- ou passar diretamente como VALUES se já tiver o resultado
    VALUES {MISSING_USERS_LIST}
    -- ex: ('user1', '2026-01-05', '2026-03-20', 45),
    --     ('user2', '2026-02-01', '2026-02-28', 10)
  ) AS t(METRIC_ID, USERNAME, FIRST_SEEN_CORE, LAST_SEEN_CORE, DAYS_ACTIVE_CORE)
),

people_lookup AS (
  SELECT
    p.USERNAME,
    p.FULL_NAME,
    p.EMAIL,
    p.STATUS,
    p.START_DATE,
    p.END_DATE,
    p.COUNTRY,
    p.HIRING_TYPE,
    p.TITLE,
    p.DEPARTMENT,
    p.SENIORITY_LEVEL,
    p.MANAGER_USERNAME
  FROM `meli-bi-data.WHOWNER.LK_MELI_PEOPLE` p
  WHERE p.USERNAME IN (SELECT USERNAME FROM missing_users)
)

SELECT
  m.METRIC_ID,
  m.USERNAME,
  m.FIRST_SEEN_CORE,
  m.LAST_SEEN_CORE,
  m.DAYS_ACTIVE_CORE,
  -- Dados de People
  p.FULL_NAME,
  p.STATUS                                                        AS PEOPLE_STATUS,
  p.START_DATE                                                    AS PEOPLE_START_DATE,
  p.END_DATE                                                      AS PEOPLE_END_DATE,
  p.COUNTRY,
  p.HIRING_TYPE,
  p.TITLE,
  p.DEPARTMENT,
  -- Diagnóstico de causa raiz
  CASE
    WHEN p.USERNAME IS NULL
      THEN 'GHOST_USER'
      -- Usuário não existe em People → dado órfão na fonte CORE
    WHEN p.STATUS = 'Inactive'
      AND p.END_DATE < m.FIRST_SEEN_CORE
      THEN 'INACTIVE_BEFORE_ACTIVITY'
      -- Desligado antes do período de atividade → possível dado retroativo ou erro de fonte
    WHEN p.STATUS = 'Inactive'
      AND p.END_DATE BETWEEN m.FIRST_SEEN_CORE AND m.LAST_SEEN_CORE
      THEN 'DEACTIVATED_DURING_PERIOD'
      -- Desligado durante o período → KYX pode ter parado de capturar após desligamento
    WHEN p.STATUS = 'Active'
      THEN 'ACTIVE_MISSING_KYX'
      -- Usuário ativo na empresa, existe na fonte, mas KYX não capturou → BUG DE INGESTÃO
    WHEN p.STATUS = 'Inactive'
      THEN 'INACTIVE_MISSING_KYX'
      -- Usuário inativo mas ainda gerou atividade → verificar janela de retenção do KYX
    ELSE 'UNKNOWN'
  END                                                             AS ROOT_CAUSE,
  -- Confirma se a divergência é atribuível ao People
  CASE
    WHEN p.USERNAME IS NULL THEN FALSE  -- problema na fonte CORE, não no KYX
    WHEN p.STATUS = 'Active' THEN TRUE  -- definitivamente KYX deveria ter esse usuário
    ELSE NULL                           -- inconclusivo, investigar caso a caso
  END                                   AS KYX_INGESTION_BUG

FROM missing_users m
LEFT JOIN people_lookup p ON m.USERNAME = p.USERNAME
ORDER BY ROOT_CAUSE, m.DAYS_ACTIVE_CORE DESC
```

---

## Interpretação por ROOT_CAUSE

| ROOT_CAUSE                  | O que significa                                                          | Ação recomendada                                               |
|-----------------------------|--------------------------------------------------------------------------|----------------------------------------------------------------|
| `ACTIVE_MISSING_KYX`        | Usuário ativo, existe na fonte, mas KYX não capturou ✅ causa confirmada  | Abrir investigação no job KYX — filtro de People divergente?  |
| `GHOST_USER`                | Username não existe em People — dado órfão na fonte CORE                 | Investigar se USERNAME é válido na fonte de origem            |
| `DEACTIVATED_DURING_PERIOD` | Usuário foi desligado durante o período de análise                        | Verificar se KYX parou de capturar após o desligamento         |
| `INACTIVE_BEFORE_ACTIVITY`  | Usuário já estava inativo quando gerou atividade — dado retroativo?       | Verificar se a fonte CORE tem dados históricos pós-desligamento|
| `INACTIVE_MISSING_KYX`      | Inativo mas gerou atividade — normal dependendo da janela de retenção     | Conferir política de retenção do job KYX                       |

---

## Query de resumo por ROOT_CAUSE (para o relatório final)

```sql
SELECT
  ROOT_CAUSE,
  COUNT(DISTINCT USERNAME)  AS QTY_USERS,
  COUNT(DISTINCT METRIC_ID) AS QTY_METRICS,
  MIN(FIRST_SEEN_CORE)      AS EARLIEST_ACTIVITY,
  MAX(LAST_SEEN_CORE)       AS LATEST_ACTIVITY,
  COUNTIF(KYX_INGESTION_BUG = TRUE)  AS CONFIRMED_KYX_BUGS,
  COUNTIF(KYX_INGESTION_BUG = FALSE) AS SOURCE_DATA_ISSUES
FROM (
  -- resultado da query principal acima
)
GROUP BY 1
ORDER BY QTY_USERS DESC
```
