# Consultas SQL Utilizadas no Painel Ferrosider

Estas são as duas consultas SQL originais que originaram a base de dados consolidada para o painel de BI de Produtividade vs Perdas. Você pode utilizá-las diretamente no seu banco de dados (ex: PostgreSQL) para extrair os dados atualizados das ordens de produção e apontamentos de máquinas.

---

## 1. Produção e Refugos consolidados por Departamento

Esta consulta consolida as OPs e calcula a soma de produção conforme, o total de refugos e o percentual de perdas agrupados por Centro de Custo/Atividade (Departamento) para o dia de referência **21/05/2026**.

```sql
WITH ordens AS (
    SELECT
        ordem_producao.fil_id,
        ordem_producao.opd_id,
        ordem_producao.opd_numero,
        ordem_producao.ite_id,
        ordem_producao.pni_id 
    FROM ordem_producao
    WHERE (ordem_producao.fil_id = 1 OR 1 = 0)
      AND ordem_producao.opd_situacao = 4 
),
apontamentos_base AS (
    SELECT
        ordem_prod_apontamento.opd_id,
        ordem_prod_apontamento.ccu_id,
        ordem_prod_apontamento.ati_id,
        CAST(ordem_prod_apontamento.apt_datahora AS DATE) AS data_apont,
        SUM(CASE WHEN ordem_prod_apontamento.apt_tipo = 1 THEN ordem_prod_apontamento.apt_quantidade ELSE 0 END) AS soma_prod_conforme,
        SUM(CASE WHEN ordem_prod_apontamento.apt_tipo = 5 THEN ordem_prod_apontamento.apt_quantidade ELSE 0 END) AS soma_refugo_apara
    FROM ordem_prod_apontamento
    WHERE ordem_prod_apontamento.apt_tipo IN (1, 5)
      AND ordem_prod_apontamento.mtp_id IS NULL
      AND CAST(ordem_prod_apontamento.apt_datahora AS DATE) = '2026-05-21'::DATE
    GROUP BY 1, 2, 3, 4
)
SELECT 
    -- Prioridade invertida: ccu_descricao primeiro, seguido por ati_descricao
    COALESCE(NULLIF(cc.ccu_descricao, ''), atv.ati_descricao) AS "Departamento",
    STRING_AGG(DISTINCT o.opd_numero::TEXT, ', ') AS "OPs Consolidadas",
    SUM(a.soma_prod_conforme) AS "Qtd Prod. Conforme",
    SUM(a.soma_refugo_apara) AS "Refugo/Apara",
    SUM(a.soma_prod_conforme + a.soma_refugo_apara) AS "Prod. Total",
    ROUND((SUM(a.soma_refugo_apara) / NULLIF(SUM(a.soma_prod_conforme + a.soma_refugo_apara), 0) * 100)::NUMERIC, 2) AS "Perda %"
FROM apontamentos_base a
JOIN ordens o ON a.opd_id = o.opd_id
LEFT JOIN centro_custo cc ON a.ccu_id = cc.ccu_id
LEFT JOIN atividade atv ON a.ati_id = atv.ati_id
GROUP BY COALESCE(NULLIF(cc.ccu_descricao, ''), atv.ati_descricao)
ORDER BY "Departamento";
```

---

## 2. Produção, Refugos e Paradas por Máquina / Ativo

Esta consulta correlaciona a produção, os refugos, a contagem de paradas operacionais e o tempo trabalhado/parado por máquina imobilizada entre as datas de referência.

```sql
WITH ordens AS (
    SELECT
        ordem_producao.fil_id,
        ordem_producao.opd_id
    FROM ordem_producao
    WHERE (ordem_producao.fil_id = 1 OR 1 = 0)
),
apontamentos AS (
    SELECT
        ordem_prod_apontamento.ite_id_imobilizado,
        item_imobilizado.ite_numero,
        item_imobilizado.ite_descricao,
        ordem_prod_apontamento.opd_id,
        SUM(CASE WHEN ordem_prod_apontamento.apt_tipo = 1 THEN ordem_prod_apontamento.apt_quantidade ELSE 0 END) AS soma_prod_conforme,
        SUM(CASE WHEN ordem_prod_apontamento.apt_tipo = 5 THEN ordem_prod_apontamento.apt_quantidade ELSE 0 END) AS soma_refugo_apara,
        COUNT(CASE WHEN ordem_prod_apontamento.mtp_id IS NOT NULL THEN 1 END) AS contagem_paradas,
        SUM(CASE WHEN ordem_prod_apontamento.apt_tipo = 3 THEN ordem_prod_apontamento.apt_tempototal ELSE 0 END) AS tempo_parada,
        SUM(CASE WHEN ordem_prod_apontamento.apt_tipo = 2 THEN ordem_prod_apontamento.apt_quantidade ELSE 0 END) AS tempo_trabalhado
    FROM ordem_prod_apontamento
    JOIN ordens ON ordem_prod_apontamento.opd_id = ordens.opd_id
    LEFT JOIN item item_imobilizado ON ordem_prod_apontamento.ite_id_imobilizado = item_imobilizado.ite_id
    WHERE (ordem_prod_apontamento.apt_tipo IN (1, 2, 3, 5))
      AND CAST(ordem_prod_apontamento.apt_datahora AS DATE) BETWEEN '2026-05-21' AND '2026-05-21'
    GROUP BY 1, 2, 3, 4
)
SELECT 
    a.ite_id_imobilizado AS "ID Máquina",
    COALESCE(a.ite_descricao, 'SEM IMOBILIZADO') AS "Máquina",
    STRING_AGG(DISTINCT o.opd_numero::TEXT, ', ') AS "OPs Consolidadas",
    SUM(a.soma_prod_conforme) AS "Produção (kg)",
    SUM(a.soma_refugo_apara) AS "Refugo (kg)",
    SUM(a.soma_prod_conforme + a.soma_refugo_apara) AS "Total Processado (kg)",
    ROUND((SUM(a.soma_refugo_apara) / NULLIF(SUM(a.soma_prod_conforme + a.soma_refugo_apara), 0) * 100)::NUMERIC, 2) AS "% Perda",
    SUM(a.contagem_paradas) AS "Qtd. Paradas",
    ROUND(SUM(a.tempo_parada) / 60.0, 2) AS "Tempo Parado (h)",
    ROUND(SUM(a.tempo_trabalhado) / 60.0, 2) AS "Tempo Trabalhado (h)"
FROM apontamentos a
JOIN ordem_producao o ON a.opd_id = o.opd_id
GROUP BY a.ite_id_imobilizado, a.ite_descricao
ORDER BY "Produção (kg)" DESC;
```
