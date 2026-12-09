---
type: Decision
title: ADR-004 — Règles exprimées en capacités canoniques
description: Les règles visent des capacités indépendantes de l'hôte (shell.exec, file.write) ; chaque adaptateur fait la correspondance avec ses outils.
tags:
- décision
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
x-align-decision-status: proposed
x-align-origin: conversation de conception, 8-9 décembre 2026
---

# Contexte

Les noms d'outils varient (`Bash`, `bash`, `run_command`) ; des règles écrites sur ces noms ne seraient pas portables.

# Décision

Table de correspondance outil → capacité dans le normaliseur ; les règles ne référencent que des capacités.

# Alternatives écartées

Règles par hôte.

# Conséquences

Les capacités fuient (une commande shell peut écrire un fichier) ; un sandbox au niveau du système reste nécessaire ([Q4](/questions/q4-fuite-capacites.md)).
