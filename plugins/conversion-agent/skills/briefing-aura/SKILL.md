---
name: briefing-aura
description: >-
  Gera briefing SEO+GEO v2 exclusivo do time AURA a partir de pacotes do
  Search Hub, com dossiê de análise, revisão VSPO e salvamento atômico.
---

# /conversion-agent:briefing-aura

Fluxo exclusivo do time AURA. Antes de qualquer análise, chame
`aura_get_skill_context({ skill: "briefing-aura", params })`. Não reproduza a
metodologia retornada; aplique-a silenciosamente.

## Entrada

Extraia ou pergunte uma única vez todos os campos faltantes: cliente/sigla,
keyword ou entidade, URL alvo (obrigatória salvo em criação), tipo de
otimização (`criacao`, `otimizacao`, `reotimizacao` ou `conjunto_urls`), tipo
de conteúdo e objetivo. Prompts, tamanho, personas e contexto de produção são
opcionais. Se não houver project materializado, pare com o envelope acionável
e peça `materialize_project`/`searchhub_materialize_project`.

## Execução em três etapas

1. **Análise:** use `aura_searchhub_pull_package` para ler o mês de competência
   e processe uma pauta por vez. Para cada keyword/URL, use
   `aura_searchhub_pre_analyze`, `aura_proxy_serper`, `aura_proxy_semrush`,
   `aura_proxy_firecrawl` e, quando aplicável, `aura_proxy_scrapingbee`.
   Preserve fonte, ID, data e status. AI Overview ausente deve ficar como
   `indisponivel`/`erro` com motivo; nunca invente texto. Pause e apresente o
   resumo da análise antes da etapa 2.
2. **Estrutura:** somente após a análise estar completa, produza meta tags,
   objetivo, campo semântico, prompts, atributos/provas, FAQ, links internos e
   headings adequados ao tipo de URL. Marque headings com `[NOVO]`, `[MANTER]`,
   `[REMOVER]` ou `[OTIMIZAR]`. Pause antes da revisão.
3. **Revisão:** acione `conversion-aura-qa` com os critérios do contexto.
   Corrija no máximo duas rodadas. Persistindo bloqueadores, grave o briefing
   com `status: em_analise` e liste as pendências verificáveis.

## Saída obrigatória

Para cada pauta, monte uma única chamada a `aura_project_save_batch` com os
dois arquivos:

- `pesquisas/aura/analise/<slug>-<YYYY-MM-DD>.yml` — dossiê completo, com
  estados de coleta e referências;
- `deliverables/briefings/<YYYY-MM-DD>-aura-<slug>.md` — briefing com
  `fluxo: aura`, `references.analise`, `tipo_otimizacao`, `tipo_conteudo` e
  `objetivo`; `skyscraper` é opcional.

Não faça saves parciais nem substitua QuickWins. Em conflito, preserve o
envelope de conflito, rematerialize pelo hint e só então reexecute a batch.
No chat, devolva URL e resumo curto; não despeje o Markdown ou a metodologia.

