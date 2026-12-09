---
type: Stack Component
title: OpenInference
description: Conventions sémantiques et instrumentations open source pour tracer les applications LLM et agents, en complément d'OpenTelemetry.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: oi-repo
  resource: https://github.com/Arize-ai/openinference
  title: Arize-ai/openinference
- id: oi-kinds
  resource: https://www.arize.com/docs/phoenix/tracing/concepts-tracing/otel-openinference/semantic-conventions
  title: OpenInference semantic conventions (Phoenix)
x-align-port: télémétrie
x-align-dependency-status: candidate
---

# Ce que c'est

- Ensemble de conventions et de plugins qui complète OpenTelemetry pour tracer les applications d'IA, utilisable avec tout backend compatible OTel ; des instrumentations existent pour de nombreux SDK[^oi-repo].
- Ses types de spans incluent `LLM`, `TOOL`, `AGENT`, `GUARDRAIL` et `EVALUATOR`[^oi-kinds].

# Rôle dans l'architecture

Alternative ou complément aux [conventions OTel GenAI](/veille/otel-genai.md) pour le trace store. Le type `GUARDRAIL` est un candidat naturel pour tracer les décisions du moteur de règles.

[^oi-repo]: Dépôt OpenInference
[^oi-kinds]: Documentation Phoenix
