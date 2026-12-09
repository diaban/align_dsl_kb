---
type: Stack Component
title: OpenAI Agents SDK — guardrails et hooks
description: SDK d'agents d'OpenAI, avec des garde-fous d'entrée, de sortie et d'outil, et des hooks de cycle de vie.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: oa-guard
  resource: https://openai.github.io/openai-agents-python/guardrails/
  title: Guardrails (Python)
- id: oa-js
  resource: https://openai.github.io/openai-agents-js/ja/guides/guardrails
  title: Guardrails (JS)
- id: oa-life
  resource: https://openai.github.io/openai-agents-python/ref/lifecycle/
  title: Lifecycle
- id: oa-guide
  resource: https://developers.openai.com/api/docs/guides/agents/guardrails-approvals
  title: Guardrails and human review
x-align-port: adaptateur entrant
x-align-dependency-status: candidate
---

# Points d'accroche

- Garde-fous d'outil autour de chaque appel de function tool : avant l'exécution, ils peuvent sauter l'appel, remplacer la sortie par un message ou déclencher un tripwire ; après, ils peuvent remplacer la sortie[^oa-guard].
- Ils ne s'appliquent pas aux handoffs[^oa-guard], ni aux outils hébergés et outils d'exécution intégrés (shell, ordinateur, application de patch)[^oa-js].
- `RunHooks` et `AgentHooks` donnent accès au cycle de vie, par exemple au démarrage d'un appel au modèle[^oa-life].
- Les applications construites avec l'API Responses ou ce SDK n'héritent pas de la revue automatique de Codex : l'enforcement est à ajouter dans son propre harness[^oa-guide].

# Rôle dans l'architecture

Adaptateur natif, avec des trous de couverture à documenter dans la [matrice](/architecture/adaptateurs.md) : handoffs et outils intégrés échappent aux garde-fous d'outil.

[^oa-guard]: Documentation Python
[^oa-js]: Documentation JS
[^oa-life]: Référence du cycle de vie
[^oa-guide]: Guide OpenAI
