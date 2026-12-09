---
type: Landscape
title: ACE — Agentic Context Engineering
description: Cadre de recherche (ICLR 2026) qui fait évoluer le contexte d'un agent comme un playbook, à partir du feedback d'exécution.
tags:
- veille
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
sources:
- id: ace-paper
  resource: https://arxiv.org/abs/2510.04618
  title: 'Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models'
---

# Ce que c'est

ACE traite le contexte comme un playbook qui accumule et affine des stratégies, via trois rôles : génération, réflexion, curation[^ace-paper]. Des mises à jour incrémentales et structurées évitent l'érosion du contexte au fil des réécritures, et le cadre s'appuie sur le feedback naturel de l'exécution plutôt que sur des étiquettes[^ace-paper].

# Pertinence pour le projet

Candidat comme backend d'optimisation des hints ([ADR-005](/decisions/adr-005-reutiliser-backends-existants.md)). Le risque d'érosion du contexte s'applique aussi à nos règles : préférer des ajouts et retraits ciblés à des réécritures globales.

[^ace-paper]: Zhang et al., ICLR 2026
