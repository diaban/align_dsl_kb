---
type: Decision
title: ADR-008 — Knowledge base au format OKF v0.3 versionnée avec git
description: La documentation du projet est un bundle OKF v0.3 dans un dépôt git, avec statut, provenance et validation par document.
tags:
- décision
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
x-align-decision-status: accepted
x-align-origin: conversation de conception, 8-9 décembre 2026
---

# Contexte

La vision n'est pas figée : il faut des documents qui évoluent, gardent leur historique et soient lisibles par des agents.

# Décision

Bundle OKF v0.3 ; vision en hypothèses ; décisions en ADR immuables ; extensions `x-align-` ; règles d'édition dans `AGENTS.md`.

# Alternatives écartées

Documents libres sans métadonnées ; outil de wiki propriétaire.

# Conséquences

Discipline à tenir (statuts, log, dépréciation plutôt que suppression). La bibliothèque de modes d'échec et les packs de règles pourraient eux-mêmes devenir des bundles OKF.
