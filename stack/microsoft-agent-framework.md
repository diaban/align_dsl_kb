---
type: Stack Component
title: Microsoft Agent Framework — middleware
description: Framework d'agents de Microsoft (.NET et Python), dont le middleware intercepte les exécutions d'agent, les appels de fonctions et les appels au modèle.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: maf
  resource: https://learn.microsoft.com/agent-framework/agents/middleware
  title: Agent Middleware
- id: maf-old
  resource: https://learn.microsoft.com/en-us/agent-framework/user-guide/agents/agent-middleware
  title: Agent middleware (user guide)
x-align-port: adaptateur entrant
x-align-dependency-status: candidate
---

# Points d'accroche

- Trois types de middleware : exécution d'agent, appels de fonctions (outils) et client de chat ; ils forment une chaîne où chacun appelle le suivant[^maf].
- Le middleware d'appel de fonction peut inspecter et modifier l'appel et son résultat, et peut interrompre la boucle d'appels[^maf].
- Ce middleware de fonction n'est disponible qu'avec un agent qui s'appuie sur `FunctionInvokingChatClient`, par exemple `ChatClientAgent`[^maf-old].

# Rôle dans l'architecture

Adaptateur natif pour l'écosystème .NET et Python de Microsoft. Le middleware de client de chat permettrait l'injection de hints.

[^maf]: Documentation Microsoft Learn
[^maf-old]: Guide utilisateur
