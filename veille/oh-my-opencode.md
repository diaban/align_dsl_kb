---
type: Landscape
title: oh-my-opencode
description: Plugin communautaire d'opencode qui regroupe des dizaines de hooks proches de nos règles de type hint ; catalogue réel de règles à étudier.
tags:
- veille
- projet similaire
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: omo-hooks
  resource: https://www.mintlify.com/code-yeongyu/oh-my-opencode/api/features/hooks
  title: oh-my-opencode — Hooks
---

# Ce que c'est

Le plugin attache ses hooks aux événements d'opencode. Exemples : un hook sur `session.idle` force l'agent à continuer tant que des todos restent ouverts ; un hook sur `tool.execute.after` repère les erreurs de parsing JSON et injecte un rappel de correction[^omo-hooks].

# Pertinence pour le projet

Catalogue concret de règles de type hint écrites à la main : source de [modes d'échec](/modes-echec/index.md) et de cas de test pour le DSL. Montre aussi la limite d'une approche sans gouvernance : règles codées en dur, sans mesure ni cycle de vie.

[^omo-hooks]: Documentation des hooks
