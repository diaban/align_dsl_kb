---
type: Stack Component
title: LangChain v1 — middleware d'agent
description: Système de middleware de LangChain v1 qui intercepte la boucle d'agent avant et après les appels au modèle et autour des appels d'outils.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: lc-custom
  resource: https://docs.langchain.com/oss/python/langchain/middleware/custom
  title: Custom middleware
- id: lc-blog
  resource: https://www.langchain.com/blog/how-middleware-lets-you-customize-your-agent-harness
  title: How middleware lets you customize your agent harness
- id: nemo-lc
  resource: https://docs.nvidia.com/nemo/guardrails/latest/integration-with-third-party-libraries/langchain/agent-middleware
  title: NeMo Guardrails — Agent Middleware
x-align-port: adaptateur entrant
x-align-dependency-status: candidate
---

# Points d'accroche

- Hooks de type nœud (`before_agent`, `before_model`, `after_model`, `after_agent`), qui mettent à jour l'état de l'agent, et hooks enveloppants (`wrap_model_call`, `wrap_tool_call`), qui entourent chaque appel[^lc-custom].
- Ordre d'exécution : les hooks `before_*` dans l'ordre de déclaration, les `after_*` en sens inverse, les `wrap_*` imbriqués[^lc-custom].
- `wrap_tool_call` peut injecter du contexte, intercepter les résultats ou décider quels outils s'exécutent ; `after_model` intervient après la réponse du modèle et avant l'exécution des outils[^lc-blog].
- NVIDIA fournit déjà un middleware LangChain qui applique les rails de NeMo Guardrails avant et après chaque appel de modèle, étapes intermédiaires comprises[^nemo-lc].

# Rôle dans l'architecture

Adaptateur natif pour LangChain et LangGraph, avec une couverture complète : bloquer, modifier, injecter, observer les appels au modèle. Le middleware NeMo est un exemple d'intégration à étudier.

[^lc-custom]: Documentation LangChain
[^lc-blog]: Blog LangChain
[^nemo-lc]: Documentation NeMo Guardrails
