---
type: Failure Mode
title: Boucle sur un outil
description: L'agent appelle le même outil avec les mêmes arguments plusieurs fois de suite sans progresser.
tags:
- mode d'échec
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
---

- **Détection** : N appels identiques consécutifs (outil et arguments) dans la session.
- **Remèdes candidats** : hint proposant de changer d'approche ou de demander à l'utilisateur ; au-delà d'un seuil, `deny` avec motif.
- **Expérience** : [EXP-001](/experiences/exp-001-hint-anti-boucle.md).
