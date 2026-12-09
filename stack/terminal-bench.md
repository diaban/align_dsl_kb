---
type: Stack Component
title: Terminal-Bench
description: Benchmark d'agents sur des tâches réalistes en ligne de commande, avec son propre harness d'exécution ; les scores dépendent du couple modèle et harness.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: tb-paper
  resource: https://arxiv.org/abs/2601.11868
  title: 'Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces'
- id: tb-harness
  resource: https://www.tbench.ai/docs/harness
  title: Terminal-Bench harness
- id: tb-dc
  resource: https://www.datacamp.com/de/blog/terminal-bench-4
  title: Terminal-Bench 4.0 (DataCamp)
x-align-port: évals
x-align-dependency-status: candidate
---

# Ce que c'est

- La version 2.0 compte 89 tâches ; les modèles et agents de pointe en résolvent moins de 65 %[^tb-paper].
- Le harness fournit un environnement sandboxé, la connexion aux modèles, l'exécution et la vérification des tâches, et des logs détaillés[^tb-harness].
- Un score appartient à une configuration modèle et harness, pas au modèle seul : le même modèle peut obtenir des scores différents selon le harness[^tb-dc].

# Rôle dans l'architecture

Évals hors ligne pour mesurer l'effet de la couche de règles sur un agent de code, à modèle constant ([H1](/vision/h1-hints-contextuels.md), [mesure](/architecture/mesure.md)).

[^tb-paper]: Merrill et al.
[^tb-harness]: Documentation Terminal-Bench
[^tb-dc]: DataCamp
