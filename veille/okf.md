---
type: Landscape
title: Open Knowledge Format (OKF)
description: Format ouvert de base de connaissances en markdown et YAML, utilisé pour ce dépôt.
tags:
- veille
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
sources:
- id: okf-v03
  resource: https://cloud.google.com/blog/products/data-analytics/introducing-okf-v0-3
  title: What's new in OKF v0.3
- id: okf-repo
  resource: https://github.com/open-knowledge-format/open-knowledge-format
  title: open-knowledge-format
---

# Ce que c'est

La v0.3 ajoute des règles de conformité, des niveaux de confiance qui ne comptent que les validations postérieures à la dernière modification significative, `superseded_by` pour déprécier ou déplacer un concept, des clés d'extension préfixées `x-`, et la résolution des chemins relative au fichier[^okf-v03]. Deux skills d'agent, `okf-generate` et `okf-consume`, sont publiés dans le dépôt du projet[^okf-repo].

# Pertinence pour le projet

Format de ce dépôt ([ADR-008](/decisions/adr-008-kb-okf.md)). Candidat pour la bibliothèque de modes d'échec et les packs de règles.

[^okf-v03]: Blog Google Cloud
[^okf-repo]: Dépôt OKF
