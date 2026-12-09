---
type: Open Question
title: Q6 — Placement des hints, cache et compaction
description: Où injecter les hints pour ne pas casser le cache de prompt, et comment éviter qu'ils soient perdus à la compaction ?
tags:
- question
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
x-align-next-step: Mesurer l'impact sur le cache d'un hint en fin de contexte vs dans le prompt système.
---

# Contexte

Injecter en fin de contexte préserve le cache. Après compaction, l'état du moteur et ce dont le modèle se souvient divergent ; il faut décider quels hints réinjecter.

# Prochaine étape

Mesurer l'impact sur le cache d'un hint en fin de contexte vs dans le prompt système.
