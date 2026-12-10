---
type: Landscape
title: mcp-guard
description: Petit outil open source qui synthétise des politiques d'appels d'outils à partir de failles d'injection de prompt observées, avec un harness de backtest.
tags:
- veille
- projet similaire
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
sources:
- id: mcpguard
  resource: https://pypi.org/project/mcp-guardrails/
  title: mcp-guardrails (PyPI)
---

# Ce que c'est

Il synthétise des politiques d'appels d'outils à partir de failles d'injection de prompt indirecte observées, évalue chaque appel d'outil contre ces politiques à la frontière des outils, et fournit un harness de backtest pour mesurer le taux de faux positifs[^mcpguard].

# Pertinence pour le projet

Équivalent minimal et auto-hébergeable d'une boucle « observer → synthétiser → backtester », limité à la sécurité. Le backtest de faux positifs est l'équivalent de notre replay.

[^mcpguard]: PyPI
