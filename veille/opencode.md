---
type: Landscape
title: opencode
description: Agent de code open source, indépendant du fournisseur de modèle, en architecture client/serveur, extensible par des plugins TypeScript.
tags:
- veille
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
sources:
- id: oc-plugins
  resource: https://opencode.ai/docs/plugins/
  title: opencode plugins
- id: oc-issue
  resource: https://github.com/anomalyco/opencode/issues/5894
  title: 'Plugin hooks and subagents (issue #5894)'
---

# Ce que c'est

Les plugins exposent des hooks typés, comme `tool.execute.before` et `tool.execute.after`, ainsi qu'un callback d'événements générique (`session.idle`, etc.)[^oc-plugins]. Un ticket signalait que `tool.execute.before` n'interceptait pas les appels des subagents lancés via l'outil task[^oc-issue].

# Pertinence pour le projet

Deuxième adaptateur natif candidat. Vérifier l'état du ticket sur les subagents avant de compter sur cet adaptateur pour de l'enforcement ([matrice](/architecture/adaptateurs.md)).

[^oc-plugins]: Documentation des plugins
[^oc-issue]: Ticket GitHub
