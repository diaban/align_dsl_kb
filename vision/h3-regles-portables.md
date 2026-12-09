---
type: Hypothesis
title: H3 — Des règles portables entre hôtes sont faisables
description: Un même pack de règles exprimé en capacités canoniques peut tourner sur plusieurs hôtes avec un comportement suffisamment cohérent.
tags:
- hypothèse
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
x-align-confidence: low
x-align-origin: conversation de conception, 8-9 décembre 2026
---

# Énoncé

En exprimant les règles sur des [capacités canoniques](/glossaire/capacite-canonique.md) et en déclarant les capacités de chaque [adaptateur](/glossaire/adaptateur.md), on obtient un comportement acceptable sur Claude Code, opencode et un proxy compatible OpenAI.

# Risques connus

- Les capacités diffèrent fortement d'un hôte à l'autre ([matrice](/architecture/adaptateurs.md)).
- Les capacités fuient : `shell.exec` contourne une règle sur `file.write` ([Q4](/questions/q4-fuite-capacites.md)).
- La matrice de tests explose ([Q5](/questions/q5-coherence-adaptateurs.md)).

# Comment la tester

Un pack de 5 règles, deux adaptateurs, le même set de scénarios : comparer les décisions rendues.
