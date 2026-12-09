---
type: Term
title: Cycle de vie d'une règle
description: 'Étapes d''une règle : brouillon, validation, shadow, canary, active, retirée.'
tags:
- glossaire
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
---

brouillon → replay, conflits, évals → revue humaine → shadow (log seulement) → canary (part des sessions) → active → retirée lors de l'élagage. Exception : `hotfix` pour une urgence de sécurité. Voir [boucle d'apprentissage](/architecture/boucle-apprentissage.md).
