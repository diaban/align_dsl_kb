---
type: Term
title: Décision
description: 'Réponse du moteur de règles à un événement : allow, deny avec motif, modify avec un patch, ou inject_hint.'
tags:
- glossaire
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
---

- `allow` : l'action continue.
- `deny(motif)` : l'action est refusée et le motif renvoyé au modèle.
- `modify(patch)` : les arguments sont réécrits.
- `inject_hint(texte, durée)` : un [hint](/glossaire/hint.md) est ajouté au tour suivant.
