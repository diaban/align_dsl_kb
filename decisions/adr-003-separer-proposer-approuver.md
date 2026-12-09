---
type: Decision
title: ADR-003 — Séparer proposer et approuver
description: Tout le monde peut proposer une règle ; seuls les opérateurs l'approuvent, par merge d'une PR dans le dépôt de règles.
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

Sans séparation, les règles reflètent les préférences individuelles plutôt que les vrais échecs, et la boucle devient une surface d'attaque.

# Décision

Les propositions (`/learn`, `/flag`, cycle automatique) produisent des PR ; l'approbation est le merge par un opérateur. Le dépôt est versionné (historique, rollback).

# Alternatives écartées

Activation directe des règles proposées.

# Conséquences

Délai entre proposition et activation ; risque de validation « les yeux fermés » à surveiller ([Q3](/questions/q3-securite-boucle.md)).
