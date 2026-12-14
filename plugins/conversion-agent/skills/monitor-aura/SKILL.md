---
name: monitor-aura
description: >-
  Transcreve prints e guias para o Monitor do time AURA, preservando valores,
  status, IDs e pendências sem inferência.
---

# /conversion-agent:monitor-aura

Skill exclusiva AURA. Chame primeiro `aura_get_skill_context({ skill:
"monitor-aura" })` e siga o bundle protegido.

Peça uma única vez todos os dados faltantes: print/guia, linha inicial e
formato/slug do projeto. Transcreva em TSV preservando colunas, ordem, números,
unidades, URLs, IDs e status. Célula ambígua vira `[ilegível]`; conteúdo
cortado vira `[texto cortado no print]`. Não corrija, complete ou infira.

Antes de salvar, valide a mesma quantidade de colunas em todas as linhas. Use
`aura_project_save_batch` para gravar o artefato em
`pesquisas/aura/atributos/<slug>-monitor.tsv` atomically, mantendo pendências.
Nomes de concorrentes não entram no TSV nem em qualquer briefing. Retorne URL
e contagem de linhas, nunca a metodologia completa.

