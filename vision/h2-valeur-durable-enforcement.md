---
type: Hypothesis
title: H2 — L'enforcement garde sa valeur entre modèles
description: Les règles de blocage métier et de sécurité restent utiles d'une génération de modèle à l'autre, contrairement aux hints qui compensent des faiblesses passagères.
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

À chaque changement de modèle, une part importante des hints devient inutile, alors que les règles d'enforcement (politiques métier, sécurité) restent nécessaires.

# Conséquence si elle se confirme

La valeur durable du projet est du côté de l'enforcement et de la gouvernance ; les hints sont un levier d'appoint à élaguer régulièrement.

# Comment la tester

Rejouer le set d'alignement avec et sans chaque règle sur deux modèles successifs ; mesurer la part de règles devenues neutres.
