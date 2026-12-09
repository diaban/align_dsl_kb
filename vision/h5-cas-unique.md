---
type: Hypothesis
title: H5 — Un cas unique peut révéler un mode d'échec général
description: Une seule interaction problématique peut signaler un problème de fond, que la génération de données synthétiques permet de confirmer ou d'écarter.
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

Un cas isolé ne doit pas être écarté comme du bruit : après diagnostic, des scénarios synthétiques ancrés dans l'agent révèlent souvent une famille d'échecs plus large.

# Conséquence

Un cas unique déclenche une [investigation](/architecture/boucle-apprentissage.md#investigation), pas un simple shadow prolongé ([ADR-006](/decisions/adr-006-cas-unique-investigation.md)).

# Comment la tester

Sur plusieurs cas uniques signalés : proportion pour laquelle le jeu synthétique montre un taux d'échec significatif.
