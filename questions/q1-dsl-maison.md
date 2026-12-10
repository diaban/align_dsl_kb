---
type: Open Question
title: Q1 — DSL maison ou langages existants ?
description: Faut-il un DSL propre au projet, ou Dogwood étendu d'un effet hint suffit-il ?
tags:
- question
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
x-align-next-step: Mener EXP-002.
---

# Contexte

Un DSL maison coûte cher (parseur, outillage, débogage, documentation). La piste privilégiée est désormais [Dogwood](/stack/dogwood.md) pour l'enforcement, étendu d'un effet `hint` compilé vers Dogwood pur ([ADR-010](/decisions/adr-010-extension-hint-dogwood.md)). Reste à savoir si la compilation suffit ou si un fork de la grammaire est nécessaire.

# Prochaine étape

Mener [EXP-002](/experiences/exp-002-dle-steering.md).
