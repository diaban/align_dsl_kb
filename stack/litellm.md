---
type: Stack Component
title: LiteLLM — proxy compatible OpenAI
description: Proxy auto-hébergé compatible OpenAI, avec des guardrails personnalisables avant, pendant et après l'appel au modèle.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: ll-custom
  resource: https://docs.litellm.ai/docs/proxy/guardrails/custom_guardrail
  title: Custom Guardrail
- id: ll-qs
  resource: https://docs.litellm.ai/docs/proxy/guardrails/quick_start
  title: Guardrails quick start
- id: ld
  resource: https://launchdarkly.com/docs/tutorials/agentcontrol-litellm-gateway
  title: LaunchDarkly AgentControl with LiteLLM
x-align-port: adaptateur entrant (proxy)
x-align-dependency-status: candidate
---

# Points d'accroche

- Un guardrail personnalisé peut modifier ou rejeter la requête avant l'appel au modèle, la rejeter en parallèle de l'appel, agir après l'appel sur l'entrée et la sortie, ou recevoir tout le flux en streaming[^ll-custom].
- Les modes `pre_call`, `during_call` et `post_call` se configurent par guardrail[^ll-qs].
- LaunchDarkly utilise ce point d'extension pour son produit AgentControl, en enregistrant le même guardrail en `pre_call` et en `post_call`[^ld].

# Rôle dans l'architecture

Base candidate pour l'adaptateur proxy compatible OpenAI, plutôt que d'écrire un proxy de zéro. Limite structurelle : le proxy ne voit que les échanges avec le modèle ; l'exécution des outils se fait côté client, donc « bloquer » revient à retirer l'appel d'outil de la réponse.

[^ll-custom]: Documentation LiteLLM
[^ll-qs]: Documentation LiteLLM
[^ld]: Tutoriel LaunchDarkly
