---
name: genprod-kyx-checker
description: >
  Validates metric divergences for Coding and AI Agents (claude, copilot, codex, cursor, v0,
  github coding agent) between CORE sources and KYX historical data. Also identifies users present
  in CORE but missing from KYX and confirms root cause via LK_MELI_PEOPLE.
  Use when the user asks about metric divergence, kyx not matching, checar kyx, validar metricas,
  divergencia de atividade, tokens divergindo, usuarios faltando no kyx, kyx nao bate,
  data quality check between BT_GOV_KYX_HIST and source tables. Trigger on /genprod-kyx-checker.
---

# GenProd KYX Checker — Coding and AI Agents

Valida divergências entre as métricas de **Coding and AI Agents** (Claude, GitHub Copilot, Codex, V0, Cursor, GitHub Coding Agent) registradas no KYX histórico (`BT_GOV_KYX_HIST`) e os valores calculados diretamente nas fontes originais (CORE).

Cobre três tipos de checagem:
1. **Divergência de valor** — CORE vs KYX (diferença absoluta e percentual)
2. **Usuários fantasma** — usuários que existem no CORE mas não têm registro no KYX (causa mais comum de divergência)
3. **Verificação de People** — confirma se usuários faltando no KYX existem em `LK_MELI_PEOPLE`, determinando se a causa raiz é um bug de ingestão KYX ou um dado órfão na fonte

## Quando ativar

Ativar quando o usuário mencionar:
- `/genprod-kyx-checker` (apresentar as capacidades e pedir os inputs)
- "divergência de métrica", "kyx não bate", "checar kyx", "conferir métricas"
- "validar dados de atividade", "tokens divergindo", "linhas de código erradas"
- "usuário não está no kyx", "falta usuário no kyx", "usuário em core sem kyx"
- "checagem de consistência", "comparar fonte core com kyx"
- qualquer ferramenta: claude, copilot, codex, cursor, v0, github coding agent
- `/genprod-kyx-checker`

---

## Execução

### Passo 0 — Apresentação da skill (executar SEMPRE ao ativar)

Ao ser ativada — seja pelo comando `/genprod-kyx-checker` ou por qualquer trigger de divergência —
apresentar as capacidades e solicitar os inputs necessários em linguagem natural:

---

> **GenProd KYX Checker** — Coding and AI Agents
>
> Sou responsável por validar a consistência entre as métricas de Coding and AI Agents
> (Claude, Copilot, Codex, Cursor, V0, GitHub Coding Agent) nas fontes CORE e no KYX histórico.
>
> **O que posso fazer:**
> - **Checar divergências de valor** — comparo os totais CORE vs KYX e calculo diferença absoluta e percentual por período
> - **Identificar usuários faltando no KYX** — listo usuários que existem na fonte CORE mas não foram registrados no KYX (causa #1 de divergência)
> - **Confirmar a causa raiz via People** — verifico se os usuários faltando existem em `LK_MELI_PEOPLE`, determinando se é um bug de ingestão do KYX ou um dado órfão na fonte
> - **Gerar um diagnóstico completo** — ao final, entrego um resumo com causa raiz, severidade e próximos passos por métrica
>
> **Para começar, me diga:**
>
> 1. **Qual período?**
>    Ex: `hoje`, `esta semana`, `este mês`, `mês passado`, `últimos 3 meses`, `histórico` ou uma data específica como `2026-01-01 a 2026-05-31`
>
> 2. **Qual granularidade de agrupamento?** *(opcional, padrão: mês)*
>    Ex: `por dia`, `por semana`, `por mês`
>
> 3. **Qual ferramenta ou provedor?** *(opcional, padrão: todas)*
>    Ex: `só claude`, `só copilot`, `codex e cursor`, ou `todas`
>
> 4. **Que tipo de checagem?** *(opcional, padrão: todas)*
>    Ex: `só divergência de valor`, `só usuários faltando`, ou `checagem completa`
>
> 5. **Como quer receber o relatório final?**
>    - `md` → arquivo `.md` salvo localmente (padrão)
>    - `csv` → arquivo `.csv` com os dados brutos para abrir no Excel/Sheets

---

Se o usuário já passou algum desses parâmetros na mensagem inicial, não perguntar de novo — usar o que foi informado e preencher os demais com os padrões.

### Passo 1 — Coletar parâmetros

Perguntar ao usuário (se não informado na mensagem):

**Período:**
- `hoje` → T-1 (último dia disponível)
- `semana` → últimos 7 dias
- `mes` → mês corrente do dia 1 até T-1
- `mes_passado` → mês anterior completo
- `ultimos_N_meses` → ex: "últimos 3 meses"
- `historico` → 2026-01-01 até T-1
- `custom` → pedir data início e data fim explicitamente

**Granularidade do agrupamento:**
- `dia` → DATE_TRUNC(col, DAY)
- `semana` → DATE_TRUNC(col, WEEK)
- `mes` → DATE_TRUNC(col, MONTH) ← padrão

**Tipo de checagem:**
- `valor` → compara totais CORE vs KYX (DIFF e DIFF_PCT)
- `usuarios` → encontra usuários em CORE que não estão no KYX
- `todas` → valor + usuarios ← padrão

**Filtro de ferramenta (opcional):**
- Se o usuário especificar uma ferramenta (ex: "só claude", "só copilot"), filtrar o METRIC_DIMENSION no Passo 2.
- Padrão: todas as dimensões de Coding and AI Agents.

**Formato de saída:**
- `md` → gerar arquivo `.md` com relatório completo formatado ← padrão
- `csv` → gerar arquivo `.csv` com dados brutos (uma linha por métrica/período)

Se o usuário não especificar nada, usar: período = `historico`, granularidade = `mes`, tipo = `todas`, ferramentas = todas, formato = `md`.

---

### Passo 2 — Descobrir métricas ativas do catálogo

Consultar o catálogo para obter métricas ativas com suas queries CORE prontas:

```sql
SELECT
  METRIC_ID,
  METRIC_NAME,
  METRIC_TYPE,
  METRIC_DIMENSION,
  METRIC_QUERY
FROM `meli-bi-data.WHOWNER.LK_GOV_KYX_METRICS`
WHERE METRIC_ACTIVE_FLAG = 1
  AND METRIC_VIG_FLAG    = 1
  AND METRIC_EXEC_FLAG   = 1
  AND METRIC_QUERY IS NOT NULL
  AND METRIC_DIMENSION IN (
    'git copilot', 'codex', 'v0', 'cursor',
    'github coding agent', 'claude'
  )
ORDER BY METRIC_DIMENSION, METRIC_ID
```

**O campo `METRIC_QUERY` contém a query CORE pronta para cada métrica.**
Usar esse campo para executar queries dinamicamente no Passo 4 e 5.

Apresentar ao usuário a lista agrupada por `METRIC_DIMENSION` e confirmar antes de prosseguir.

---

### Passo 3 — Calcular datas e montar placeholders

Com base no período informado, calcular as datas e definir os valores dos placeholders que serão substituídos nas queries:

| Período          | {DATE_START}              | {DATE_END}               |
|------------------|---------------------------|--------------------------|
| hoje             | DATE_SUB(CURRENT_DATE,1)  | DATE_SUB(CURRENT_DATE,1) |
| semana           | DATE_SUB(CURRENT_DATE,7)  | DATE_SUB(CURRENT_DATE,1) |
| mes              | DATE_TRUNC(CURRENT_DATE, MONTH) | DATE_SUB(CURRENT_DATE,1) |
| mes_passado      | DATE_TRUNC(DATE_SUB(CURRENT_DATE, INTERVAL 1 MONTH), MONTH) | LAST_DAY(DATE_SUB(CURRENT_DATE, INTERVAL 1 MONTH)) |
| ultimos_3_meses  | DATE_TRUNC(DATE_SUB(CURRENT_DATE, INTERVAL 3 MONTH), MONTH) | DATE_SUB(CURRENT_DATE,1) |
| historico        | 2026-01-01                | DATE_SUB(CURRENT_DATE,1) |
| custom           | informado pelo usuário    | informado pelo usuário   |

Placeholders a substituir em todas as queries:
- `{DATE_START}` → data início
- `{DATE_END}` → data fim
- `{GRANULARITY}` → DAY, WEEK ou MONTH

---

### Passo 4 — Checagem de VALOR (CORE vs KYX)

Executar somente quando `tipo = valor` ou `todas`.

**Todo o processo é dinâmico usando `METRIC_QUERY` do catálogo.** Consultar `references/query-dynamic.md` para o passo a passo completo. Resumo:

**4a — Separar as métricas em dois grupos:**

| Grupo | Critério | Agrupamento |
|-------|----------|-------------|
| ATIVIDADE | `METRIC_TYPE = 'activity'` ou `METRIC_NAME LIKE 'ACTIVE_%'` | COUNT DISTINCT KEY |
| SOMA | todos os outros (tokens, linhas, licença, custo, conversas) | SUM VALUE |

**4b — Para cada métrica:**
1. Pegar o `METRIC_QUERY` retornado no Passo 2
2. Substituir o filtro de data (padrão `CURRENT_DATE - 1`) pelo intervalo `{DATE_START}` e `{DATE_END}` — ver tabela de padrões em `references/query-dynamic.md` Passo A
3. Envolver com o wrapper de agregação correspondente (Passo B ou C em `references/query-dynamic.md`)

**4c — Montar a query final:**
- UNION ALL de todos os CTEs CORE
- FULL OUTER JOIN com `BT_GOV_KYX_HIST` agrupado por `{GRANULARITY}`
- Calcular DIFF e DIFF_PCT

Ver template completo em `references/query-dynamic.md` Passo D.

---

### Passo 5 — Checagem de USUÁRIOS EM CORE SEM KYX

Executar somente quando `tipo = usuarios` ou `todas`.

Esta é a causa mais comum de divergência: o usuário existe na fonte CORE mas nunca foi registrado no KYX.

**Usar somente métricas de ATIVIDADE** (Grupo A do Passo 4).

Para cada métrica de atividade:
1. Pegar o `METRIC_QUERY` do catálogo
2. Substituir `CURRENT_DATE - 1` pelo intervalo `{DATE_START}` e `{DATE_END}` (mesma lógica do Passo 4b)
3. Usar o wrapper de missing users em `references/query-dynamic.md` Passo E

Reportar por métrica:
- Total de usuários distintos no CORE no período
- Total de usuários distintos no KYX no período
- Lista de usuários `MISSING_IN_KYX` (ou contagem se > 50)
- `MISSING_PCT`

---

### Passo 6 — Verificação de usuários em LK_MELI_PEOPLE

Executar somente se o Passo 5 encontrou usuários `MISSING_IN_KYX`.

Este passo confirma se a divergência é um **bug de ingestão do KYX** ou um **dado órfão na fonte CORE**.

Carregar e executar a query em `references/query-people-lookup.md`, passando a lista de usernames faltando do Passo 5.

**Classificação por ROOT_CAUSE retornado:**

| ROOT_CAUSE                  | Conclusão                                                  |
|-----------------------------|------------------------------------------------------------|
| `ACTIVE_MISSING_KYX`        | Bug confirmado no KYX — usuário ativo, fonte ok, KYX falhou |
| `GHOST_USER`                | Problema na fonte CORE — username não existe em People     |
| `DEACTIVATED_DURING_PERIOD` | Inconclusivo — usuário desligado durante o período         |
| `INACTIVE_BEFORE_ACTIVITY`  | Dado retroativo suspeito na fonte CORE                     |
| `INACTIVE_MISSING_KYX`      | Verificar política de retenção do KYX                      |

**Campos chave para reportar do People:**
- `FULL_NAME`, `STATUS`, `START_DATE`, `END_DATE`, `COUNTRY`, `HIRING_TYPE`, `DEPARTMENT`

---

### Passo 7 — Analisar causas das divergências

Para cada métrica com `|DIFF_PCT| > 0` ou `MISSING_PCT > 0`, consolidar as causas:

1. **Usuários ACTIVE_MISSING_KYX** ← bug de ingestão confirmado
   - Qtd de usuários ativos em People que não entraram no KYX
   - Verificar se o job KYX aplica filtro de People diferente da fonte CORE

2. **GHOST_USER** ← problema na fonte, não no KYX
   - Username inválido ou dado de sistema externo não mapeado

3. **Delay de pipeline**
   - Sinal: `MAX(REF_DATE_DT)` do KYX atrasado
   ```sql
   SELECT METRIC_ID, MAX(REF_DATE_DT) AS ULTIMO_DIA_KYX
   FROM `meli-bi-data.WHOWNER.BT_GOV_KYX_HIST`
   WHERE METRIC_ID IN ({IDS_COM_DIVERGENCIA})
   GROUP BY 1
   ```

4. **Fonte duplicada** (ex: 1566 ClaudeCode com Manual Entry)
   - Sinal: `DIFF < 0` — KYX maior que CORE

5. **Filtro de data incompatível**
   - KYX usa `REF_DATE_DT`; fonte pode usar `INFORMATION_DATE`

6. **METRIC_VIG_FLAG intermitente**
   - Gaps no KYX para o período analisado

---

### Passo 8 — Relatório final para o usuário

Montar o conteúdo do relatório em três blocos e exportar no formato escolhido no Passo 1.

---

**BLOCO 1 — Divergências de valor (CORE vs KYX)**

> **Convenção de sinal do DIFF:**
> - DIFF = KYX - CORE
> - **Negativo** (ex: -200) → KYX está FALTANDO 200 em relação ao CORE
> - **Positivo** (ex: +200) → KYX tem 200 a MAIS que o CORE
> - **Zero** → perfeito alinhamento

```
metric_id | metric_name            | ferramenta | período  | CORE          | KYX           | DIFF (KYX-CORE) | DIFF%  | status
----------+------------------------+------------+----------+---------------+---------------+-----------------+--------+-------
1566      | ACTIVE_FLAG_CLAUDECODE | claude     | 2026-01  | 1250          | 1230          | -20             | -1.60% | 🔴
1575      | TOKENS_INPUT_CLAUDE    | claude     | 2026-01  | 1223946985    | 1223946985    | 0               | 0.00%  | 🟢
1567      | ACTIVE_LICENSE_CLAUDE  | claude     | 2026-01  | 66967         | 68095         | +1128           | +1.68% | 🔴
```

**BLOCO 2 — Usuários faltando no KYX + verificação People**
```
metric_id | username    | people_status | root_cause          | kyx_bug | days_active
----------+-------------+---------------+---------------------+---------+------------
1566      | joao.silva  | Active        | ACTIVE_MISSING_KYX  | ✅ SIM  | 45
1566      | ghost.user  | —             | GHOST_USER          | ❌ NÃO  | 3
```

**BLOCO 3 — Resumo executivo**

```
╔══════════════════════════════════════════════════════╗
║  RESUMO DA ANÁLISE — Período: {DATE_START} a {DATE_END}
║  Granularidade: {GRANULARITY}  |  Ferramentas: {TOOLS}
╠══════════════════════════════════════════════════════╣
║  DIVERGÊNCIAS DE VALOR
║    🟢 OK (DIFF=0)     : N métricas
║    🟡 Alerta (0<|%|≤1%): N métricas
║    🔴 Crítico (|%|>1%) : N métricas
╠══════════════════════════════════════════════════════╣
║  USUÁRIOS FALTANDO NO KYX
║    Total missing      : N usuários
║    Bug de ingestão KYX: N usuários (ACTIVE_MISSING_KYX)
║    Dado órfão (source): N usuários (GHOST_USER)
║    Inconclusivo       : N usuários
╠══════════════════════════════════════════════════════╣
║  CAUSA RAIZ PRINCIPAL
║    [descrever com base nos resultados]
╠══════════════════════════════════════════════════════╣
║  PRÓXIMOS PASSOS RECOMENDADOS
║    1. [ação concreta para o maior problema]
║    2. [ação para o segundo problema]
║    3. [ação para casos inconclusivos]
╚══════════════════════════════════════════════════════╝
```

**Escala de severidade:**

| Status | Critério | Significado |
|---|---|---|
| 🟢 OK | DIFF = 0 exato | Alinhamento perfeito — zero divergência |
| 🟡 ALERTA | 0 < \|DIFF_PCT\| ≤ 1% | Qualquer divergência, mesmo que mínima |
| 🔴 CRÍTICO | \|DIFF_PCT\| > 1% | Divergência relevante — requer investigação |

---

### Exportar relatório

Após montar os três blocos, salvar o arquivo localmente e confirmar o caminho ao usuário.

**Se formato = `md`:**

Salvar em `~/Downloads/kyx-checker-{DATE_START}-{DATE_END}.md` com o conteúdo completo dos Blocos 1, 2 e 3 formatados em Markdown.

**Se formato = `csv`:**

Gerar dois arquivos:
1. `~/Downloads/kyx-checker-valores-{DATE_START}-{DATE_END}.csv` — uma linha por métrica/período com colunas:
   `metric_id,metric_name,ferramenta,periodo,value_core,value_kyx,diff,diff_pct,status`
2. `~/Downloads/kyx-checker-missing-users-{DATE_START}-{DATE_END}.csv` — uma linha por usuário faltando com colunas:
   `metric_id,username,people_status,root_cause,kyx_bug,days_active`

Usar o Write tool para criar os arquivos. Confirmar ao usuário: `"✅ Relatório salvo em ~/Downloads/kyx-checker-..."`.

---

## 🔑 Regras de Ouro

1. **Números SEMPRE abertos — nunca abreviar com K ou M.**
   Escrever `1250` e não `1.25K`. Escrever `1223946985` e não `1.2B` ou `1.2B tokens`.
   O usuário precisa ver o número exato para calcular diferenças e confirmar divergências.
   Esta regra se aplica a VALUE_CORE, VALUE_KYX, DIFF e a qualquer número no relatório.

2. **DIFF = KYX - CORE — sempre.**
   Negativo = KYX está faltando dados (ex: -200 → faltam 200 no KYX).
   Positivo = KYX tem dados a mais (ex: +200 → KYX tem 200 a mais que o CORE).
   NUNCA inverter o sinal. A query deve calcular `KYX - CORE`, não `CORE - KYX`.

3. **Verde APENAS quando DIFF = 0 exato.**
   Qualquer divergência, mesmo 1 registro ou 0.01%, já é 🟡 ALERTA.
   Acima de 1%: 🔴 CRÍTICO. Não existe "praticamente zero" — ou é zero ou não é.

4. **MCP calls são GATES** — chamar BigQuery antes de qualquer resposta sobre dados.

5. **Erros do BigQuery são FINAIS** — nunca inventar dados se a query falhar.

6. **Sempre exportar o arquivo** — nunca apenas mostrar na tela sem salvar.
