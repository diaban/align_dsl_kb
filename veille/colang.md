---
type: Landscape
title: Colang 2.0 (NVIDIA NeMo Guardrails)
description: Langage événementiel de modélisation d'interactions, où des flows réagissent à des événements par des actions.
tags:
- veille
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: colang-docs
  resource: https://docs.nvidia.com/nemo/guardrails/configure-guardrails/colang.md
  title: Colang Guide
---

# Ce que c'est

Colang décrit des interactions comme des séquences d'événements regroupées en flows : des instructions `match` attendent un événement, des instructions `send` en émettent[^colang-docs]. La version 2.0 est encore en bêta.

# Pertinence pour le projet

Source d'inspiration pour la partie « matcher des situations » du DSL, notamment le matching partiel sur les paramètres d'un événement. NeMo Guardrails propose aussi un middleware pour LangChain : voir [LangChain v1](/stack/langchain-middleware.md).

[^colang-docs]: Documentation NeMo Guardrails
