---
type: Decision
title: ADR-001 — Architecture hexagonale avec un adaptateur par hôte
description: Le cœur (événements, règles, décisions) est indépendant de tout harness ; chaque hôte est relié par un adaptateur.
tags:
- décision
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
x-align-decision-status: accepted
x-align-origin: conversation de conception, 8-9 décembre 2026
---

# Contexte

Le système doit fonctionner avec Claude Code, opencode, des frameworks, un agent perso et toute API compatible OpenAI.

# Décision

Architecture hexagonale : cœur pur, ports entrants (`evaluate`, `observe`, `RuleAdmin`) et sortants (stockage, LLM, simulation, approbation), adaptateurs natifs, SDK custom, proxy compatible OpenAI, proxy MCP.

# Alternatives écartées

Un système propre à un seul hôte (plus simple, mais non portable).

# Conséquences

Capacités hétérogènes à gérer ([matrice](/architecture/adaptateurs.md)) ; matrice de tests plus large. Mitigation proposée : commencer avec un seul adaptateur ([Q5](/questions/q5-coherence-adaptateurs.md)).
