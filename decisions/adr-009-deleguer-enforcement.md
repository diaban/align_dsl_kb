---
type: Decision
title: ADR-009 — Déléguer l'enforcement, concentrer le produit sur le steering
description: L'enforcement et sa boucle d'apprentissage sont délégués à Greenlight ou au Dogwood Local Engine ; le produit se concentre sur le steering, la gouvernance, la portabilité et l'investigation.
tags:
- décision
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
x-align-decision-status: proposed
x-align-origin: conversation du 9 et 10 décembre 2026
---

# Contexte

[Greenlight](/veille/greenlight-dogwood.md) gère déjà une boucle d'apprentissage pour les règles de blocage : rédaction à partir des traces, preuves, simulation, approbation. Le [Dogwood Local Engine](/stack/dogwood-local-engine.md) fournit un moteur temporel auto-hébergé. Reconstruire l'un ou l'autre serait du travail en double.

# Décision

- **Enforcement** : délégué. Greenlight ou AgentCore Policy sur AWS ; Dogwood Local Engine en auto-hébergé, avec une boucle minimale (rédaction par LLM, validation par replay avec la CLI Dogwood, sans preuve formelle).
- **Cœur du produit** : le steering (hints, `modify`, contexte) avec une boucle empirique (évals, shadow, holdout, récidive, élagage), la gouvernance unifiée des règles, la portabilité entre harnesses et l'investigation des cas uniques.

# Alternatives écartées

- Reconstruire une boucle complète d'enforcement.
- S'aligner uniquement sur Greenlight, ce qui exclut l'auto-hébergement et les hints.

# Conséquences

- Le produit devient un complément de Greenlight ([positionnement](/vision/positionnement.md)).
- Dépendance forte à Dogwood ([ADR-010](/decisions/adr-010-extension-hint-dogwood.md)).
- [H2](/vision/h2-valeur-durable-enforcement.md) est à relire : si l'enforcement garde sa valeur, cette valeur est captée en partie par Greenlight.
- Risque : qu'AWS ajoute des hints à Greenlight.
