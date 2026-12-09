---
type: Landscape
title: OpenTelemetry — conventions sémantiques GenAI
description: Conventions OpenTelemetry pour tracer les appels de modèles, les agents et les outils ; base candidate du trace store.
tags:
- veille
- standard
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: otel-agent
  resource: https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/
  title: Semantic Conventions for GenAI agent and framework spans
- id: otel-spans
  resource: https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/
  title: Semantic conventions for generative client AI spans
---

# Ce que c'est

Les conventions GenAI d'OpenTelemetry définissent des spans pour la création et l'invocation d'agents, les workflows, la planification et l'exécution d'outils[^otel-agent]. Elles sont encore au statut « Development », avec un plan de transition avant leur stabilisation[^otel-spans].

# Pertinence pour le projet

Format cible du [trace store](/architecture/technique.md), à comparer avec [OpenInference](/stack/openinference.md). Le statut non stable impose de versionner la correspondance entre nos événements et ces conventions.

[^otel-agent]: Conventions agents
[^otel-spans]: Conventions spans
