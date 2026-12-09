---
type: Decision
title: ADR-002 — Aucun LLM sur le chemin critique
description: L'évaluation des règles au runtime reste déterministe et rapide ; les LLM ne servent que dans la boucle hors ligne.
tags:
- décision
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
x-align-decision-status: proposed
x-align-origin: conversation de conception, 8-9 décembre 2026
---

# Contexte

`evaluate` est appelé à chaque événement interceptable ; un LLM ajouterait latence, coût et non-déterminisme.

# Décision

Le moteur est déterministe. Les LLM servent aux propositions, au diagnostic, à la génération synthétique et au jugement, hors ligne. Chaque règle précise si elle laisse passer ou bloque quand le moteur ne répond pas.

# Alternatives écartées

Classifieur LLM en ligne pour détecter des situations floues.

# Conséquences

Certaines situations sémantiques ne sont pas détectables au runtime ; elles relèvent des hints générés hors ligne ou d'un classifieur léger à évaluer plus tard.
