---
type: Decision
title: ADR-005 — Réutiliser l'existant comme adaptateurs sortants
description: Plutôt que tout reconstruire, brancher les moteurs de politiques et les optimiseurs de prompts existants derrière des ports sortants.
tags:
- décision
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
x-align-decision-status: proposed
x-align-origin: conversation de conception, 8-10 décembre 2026
---

# Contexte

Presque chaque brique existe déjà ([veille](/veille/index.md)) : enforcement à base de règles prouvées, moteur temporel local, optimisation de contexte à partir des traces.

# Décision

Port backend de politiques (Dogwood Local Engine en auto-hébergé ; Greenlight ou AgentCore Policy sur AWS ; Cedar pour les règles sans historique) et port backend d'optimisation des hints (GEPA, ACE). L'effort propre porte sur le steering, la gouvernance unifiée, les packs portables et le pipeline d'investigation. Candidats par port : [carte des dépendances](/architecture/dependances.md). Précisé par [ADR-009](/decisions/adr-009-deleguer-enforcement.md).

# Alternatives écartées

DSL et moteur entièrement maison.

# Conséquences

Dépendance à des projets tiers et à leurs évolutions, en particulier Dogwood, encore en développement.
