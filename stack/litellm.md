---
type: Stack Component
title: LiteLLM — proxy compatible OpenAI
description: Proxy open source et auto-hébergeable compatible OpenAI, avec des guardrails personnalisables avant, pendant et après l'appel au modèle.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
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
- id: ll-aur
  resource: https://aur.archlinux.org/packages/litellm
  title: litellm (AUR)
- id: ll-review
  resource: https://www.promptquorum.com/power-local-llm/litellm-review
  title: LiteLLM Review 2026
x-align-port: adaptateur entrant (proxy)
x-align-dependency-status: candidate
---

# Points d'accroche

- Un guardrail personnalisé peut modifier ou rejeter la requête avant l'appel au modèle, la rejeter en parallèle de l'appel, agir après l'appel sur l'entrée et la sortie, ou recevoir tout le flux en streaming[^ll-custom].
- Les modes `pre_call`, `during_call` et `post_call` se configurent par guardrail[^ll-qs].
- LaunchDarkly utilise ce point d'extension pour son produit AgentControl, en enregistrant le même guardrail en `pre_call` et en `post_call`[^ld].

# Auto-hébergement

- Passerelle open source sous licence MIT, conçue pour être auto-hébergée[^ll-aur].
- Deux produits : le SDK Python et le serveur proxy (installable par pip ou Docker) ; une offre Enterprise commerciale existe à côté[^ll-review].

# Rôle dans l'architecture

Base candidate pour l'adaptateur proxy compatible OpenAI, plutôt que d'écrire un proxy de zéro. Limite structurelle : le proxy ne voit que les échanges avec le modèle ; l'exécution des outils se fait côté client, donc « bloquer » revient à retirer l'appel d'outil de la réponse.

[^ll-custom]: Documentation LiteLLM
[^ll-qs]: Documentation LiteLLM
[^ld]: Tutoriel LaunchDarkly
[^ll-aur]: AUR
[^ll-review]: PromptQuorum
