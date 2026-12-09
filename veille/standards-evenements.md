---
type: Landscape
title: 'Standards d''événements : OTel GenAI et AG-UI'
description: Les deux vocabulaires d'événements existants sur lesquels aligner le modèle canonique du projet.
tags:
- veille
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
sources:
- id: otel
  resource: https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/
  title: Semantic Conventions for GenAI agent and framework spans
- id: agui
  resource: https://docs.ag-ui.com/sdk/js/core/events
  title: AG-UI events
---

# Ce que c'est

- Les conventions sémantiques OpenTelemetry GenAI définissent des spans pour la création et l'invocation d'agents, les workflows, la planification et l'exécution d'outils ; elles sont encore au statut « Development »[^otel].
- AG-UI définit des événements de cycle de vie (`RUN_STARTED`, `STEP_STARTED`…), d'appels d'outils (`TOOL_CALL_START`, `TOOL_CALL_ARGS`, `TOOL_CALL_END`) et de messages[^agui].

# Pertinence pour le projet

Le modèle d'événements canonique s'y aligne ([architecture technique](/architecture/technique.md)). OTel pour les traces, AG-UI pour le flux temps réel.

[^otel]: OpenTelemetry
[^agui]: AG-UI
