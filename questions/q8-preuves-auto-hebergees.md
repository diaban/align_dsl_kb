---
type: Open Question
title: Q8 — Des preuves formelles en auto-hébergé ?
description: Sans le service Greenlight, comment prouver des propriétés sur des règles temporelles Dogwood ?
tags:
- question
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
x-align-next-step: Rechercher un prouveur MFOTL compatible Dogwood ; sinon documenter la limite.
---

# Contexte

L'analyse symbolique de [Cedar](/stack/cedar.md) couvre les règles sans historique. Aucun prouveur open source pour les conditions temporelles de [Dogwood](/stack/dogwood.md) n'a été identifié. Pour le steering, ce n'est pas bloquant (un hint se mesure). Pour l'enforcement auto-hébergé, la validation se limite au replay.

# Prochaine étape

Rechercher un prouveur ou un model checker MFOTL utilisable avec Dogwood ; sinon, documenter la limite.
