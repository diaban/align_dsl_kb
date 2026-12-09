---
type: Landscape
title: AG-UI — protocole d'événements agent ↔ interface
description: Protocole ouvert d'événements entre agents et interfaces utilisateur ; vocabulaire candidat pour le flux temps réel du modèle d'événements canonique.
tags:
- veille
- standard
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: agui-events
  resource: https://docs.ag-ui.com/sdk/js/core/events
  title: AG-UI events
- id: agui-tanstack
  resource: https://tanstack.com/ai/latest/docs/protocol/chunk-definitions
  title: TanStack AI — AG-UI chunk definitions
---

# Ce que c'est

AG-UI définit des événements de cycle de vie (`RUN_STARTED`, `RUN_FINISHED`, `RUN_ERROR`, `STEP_STARTED`, `STEP_FINISHED`), de messages, de raisonnement et d'appels d'outils (`TOOL_CALL_START`, `TOOL_CALL_ARGS`, `TOOL_CALL_END`)[^agui-events]. TanStack AI l'implémente comme protocole de streaming, ce qui montre son adoption au-delà de CopilotKit[^agui-tanstack].

# Pertinence pour le projet

Vocabulaire de référence pour les événements temps réel du [modèle canonique](/architecture/technique.md). Couvre la boucle de l'agent, mais pas les décisions d'un moteur de règles : nos événements de décision devront passer par les événements personnalisés ou une extension.

[^agui-events]: Documentation AG-UI
[^agui-tanstack]: TanStack AI
