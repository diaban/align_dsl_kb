---
type: Stack Component
title: Google ADK — callbacks et plugins
description: Agent Development Kit de Google, dont les callbacks interceptent les agents, les appels au modèle et les appels d'outils.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: adk-cb
  resource: https://adk.dev/callbacks/types-of-callbacks/
  title: Types of Callbacks
- id: adk-maps
  resource: https://developers.google.com/maps/architecture/rmi-adk-agent-tool-callbacks
  title: Advanced tool interception for RMI ADK agents
- id: adk-cx
  resource: https://docs.cloud.google.com/gemini-enterprise-cx/cx-agent-studio/callback
  title: Callbacks (CX Agent Studio)
x-align-port: adaptateur entrant
x-align-dependency-status: candidate
---

# Points d'accroche

- Callbacks d'agent (`before_agent_callback`, `after_agent_callback`) sur tous les agents, et callbacks de modèle et d'outil (`before/after_model_callback`, `before/after_tool_callback`, `on_tool_error_callback`) sur `LlmAgent`[^adk-cb].
- `before_tool_callback` s'exécute après le choix de l'outil par le modèle et avant son exécution ; `after_tool_callback` peut modifier la réponse avant qu'elle revienne au modèle[^adk-maps].
- Si `before_tool_callback` renvoie un résultat, l'outil n'est pas exécuté et ce résultat est transmis au modèle[^adk-cx].
- Les callbacks sont disponibles en Python, TypeScript, Go et Java, et acceptent une liste de fonctions[^adk-cb].

# Rôle dans l'architecture

Adaptateur natif pour ADK : bloquer (renvoyer un résultat de refus), modifier les arguments, injecter du contexte via `before_model_callback`. Les plugins d'ADK, attachés au runner, permettraient d'appliquer les règles à tous les agents d'une application : à vérifier dans la documentation officielle.

[^adk-cb]: Documentation ADK
[^adk-maps]: Google Maps Platform
[^adk-cx]: Documentation Google Cloud
