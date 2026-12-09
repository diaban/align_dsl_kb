---
type: Hypothesis
title: H4 — La boucle d'apprentissage produit des règles précises
description: Le pipeline traces → regroupement → proposition → validation produit des règles à précision acceptable avec une revue humaine légère.
tags:
- hypothèse
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
x-align-confidence: medium
x-align-origin: conversation de conception, 8-9 décembre 2026
---

# Énoncé

La majorité des règles proposées automatiquement passent la validation (replay, conflits, évals) et sont acceptées en revue sans réécriture lourde.

# Comment la tester

Sur un lot de traces réelles : proportion de propositions acceptées, précision mesurée en shadow, temps de revue par règle.

# Ce qui l'invaliderait

Des propositions trop spécifiques, trop nombreuses ou contradictoires, au point que la revue coûte plus que l'écriture manuelle.

Voir [boucle d'apprentissage](/architecture/boucle-apprentissage.md) et [GEPA](/veille/gepa.md), [ACE](/veille/ace.md), [Greenlight](/veille/greenlight-dogwood.md).
