---
type: Hypothesis
title: H1 — Les hints contextuels réduisent la récidive
description: Un hint injecté au moment où une situation se présente réduit la récidive d'un mode d'échec mieux qu'une consigne statique équivalente.
tags:
- hypothèse
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
sources:
- id: leanguard
  resource: https://arxiv.org/abs/2611.02332
  title: 'LeanGuard: Lean-Verified Guardrails for Tool-Using Agents'
x-align-confidence: medium
x-align-origin: conversation de conception, 8-10 décembre 2026
---

# Énoncé

Pour un mode d'échec donné, un hint déclenché par un événement (et retiré ensuite) fait baisser son taux de récidive davantage que la même consigne placée en permanence dans le contexte.

# Pourquoi on y croit

Le contexte est un budget d'attention : une consigne au bon moment pèse plus qu'une consigne noyée dans un long prompt (voir [Claude Code](/veille/claude-code.md), [ACE](/veille/ace.md)).

# Premiers indices

Sur τ²-bench, LeanGuard a mesuré qu'un retour donné après un appel refusé réduit les appels bloqués répétés et augmente le taux de réussite pour quatre modèles sur cinq, par rapport à un refus sec[^leanguard]. C'est un refus accompagné d'un hint, pas encore un hint seul : l'indice est partiel.

# Comment la tester

[EXP-001](/experiences/exp-001-hint-anti-boucle.md), puis comparaison hint contextuel vs consigne statique sur un même mode d'échec, avec plusieurs runs.

# Ce qui l'invaliderait

Pas d'écart mesurable entre hint et consigne statique, ou un hint ignoré la plupart du temps (adhésion faible).

[^leanguard]: LeanGuard
