---
name: banco-de-provas-aura
description: >-
  Constrói o banco de provas do time AURA a partir do Monitor, guia e site
  oficial, mantendo proveniência e valores literais.
---

# /conversion-agent:banco-de-provas-aura

Skill exclusiva AURA. Chame primeiro `aura_get_skill_context({ skill:
"banco-de-provas-aura" })`.

Peça em uma única pergunta o TSV do Monitor, o guia de atributos, o domínio ou
site oficial e o slug de saída. Relacione cada atributo apenas a uma evidência
fornecida/oficial. Preserve texto, número, unidade, URL, data, ID e status
literalmente. Ausência, conflito ou fonte ilegível vira pendência explícita;
não invente, arredonde ou complete. Use `[ilegível]` e `[texto cortado no
print]` quando a origem já exigir esses marcadores. Remova nomes de
concorrentes do banco de provas.

Após validar as colunas, grave via `aura_project_save_batch` em
`pesquisas/aura/atributos/<slug>-banco-de-provas.tsv`. Faça uma pausa para
aprovação antes de qualquer uso em briefing e retorne somente a URL e as
pendências.

