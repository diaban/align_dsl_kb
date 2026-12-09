---
type: Experiment
title: EXP-001 — Hint anti-boucle dans Claude Code
description: 'Plus petite expérience utile : un hook qui repère un outil appelé trois fois avec les mêmes arguments et injecte un hint, sur deux semaines de sessions réelles.'
tags:
- expérience
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
x-align-experiment-status: planned
x-align-hypotheses:
- /vision/h1-hints-contextuels.md
---

# Hypothèse testée

[H1](/vision/h1-hints-contextuels.md) — un hint au bon moment aide l'agent à sortir d'une boucle.

# Protocole

1. Hook Claude Code sur les appels d'outils : si le même outil est appelé trois fois de suite avec les mêmes arguments, injecter un hint via `additionalContext` (proposer de changer d'approche ou de demander à l'utilisateur).
2. Journaliser chaque déclenchement : contexte, hint, actions suivantes.
3. Deux semaines sur les sessions réelles du porteur du projet.
4. Pour chaque déclenchement, noter à la main : le hint a-t-il aidé, été ignoré, ou gêné ?

Pas de DSL, pas d'architecture hexagonale, pas de pipeline : uniquement de quoi répondre à la question.

# Critère de succès

À fixer avant de démarrer : par exemple, une majorité de déclenchements jugés utiles et aucun cas gênant grave.

# Mode d'échec visé

[Boucle sur un outil](/modes-echec/boucle-outil.md).

# Résultats

Non démarrée.
