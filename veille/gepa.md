---
type: Landscape
title: GEPA — Genetic-Pareto
description: Optimiseur qui fait évoluer des artefacts textuels (prompts, configurations, politiques) en réfléchissant sur les traces d'exécution.
tags:
- veille
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
sources:
- id: gepa-paper
  resource: https://arxiv.org/abs/2507.19457
  title: 'GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning'
- id: gepa-repo
  resource: https://github.com/gepa-ai/gepa
  title: gepa-ai/gepa
---

# Ce que c'est

GEPA échantillonne des trajectoires, les analyse en langage naturel pour diagnostiquer les problèmes, propose et teste des modifications, et combine les meilleures pistes[^gepa-paper]. Il est intégré à DSPy et peut optimiser tout artefact textuel, y compris des configurations et des politiques[^gepa-repo].

# Pertinence pour le projet

Autre candidat comme backend d'optimisation ([ADR-005](/decisions/adr-005-reutiliser-backends-existants.md)), utile aussi pour réviser des règles à partir de leurs faux positifs.

[^gepa-paper]: Agrawal et al.
[^gepa-repo]: Dépôt GEPA
