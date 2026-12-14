---
name: cofre-de-provas-aura
description: >-
  Consolida o banco de provas do time AURA em Markdown auditável, preservando
  números, fontes, IDs, status e pendências sem inferências.
---

# /conversion-agent:cofre-de-provas-aura

Skill exclusiva AURA. Chame primeiro `aura_get_skill_context({ skill:
"cofre-de-provas-aura" })`.

Peça em uma única pergunta o banco de provas, o slug do projeto e qualquer
metadado ausente. Converta para Markdown mantendo exatamente números, textos,
unidades, URLs, IDs, datas, status e pendências. Não transforme ausência em
zero, não corrija silenciosamente e não invente contexto. Preserve
`[ilegível]` e `[texto cortado no print]`, e não inclua nomes de concorrentes em
provas ou briefings.

Grave atomicamente via `aura_project_save_batch` em
`deliverables/aura/cofres-de-provas/<slug>.md`. Faça uma pausa para validação,
retorne URL e resumo das pendências, e mantenha o artefato auditável.

