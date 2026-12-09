---
type: Decision
title: ADR-007 — Rester sur le projet de base
description: Le projet reste centré sur les adaptateurs et la boucle d'apprentissage des règles ; la variante « plugin Claude Code centré sur les irritants » est écartée.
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

Une variante plus étroite a été étudiée : un plugin Claude Code captant les irritants de l'utilisateur. Ses limites de surcouche (visibilité partielle, dépendance à l'hôte, règles modifiables par l'agent, local uniquement) ont été listées.

# Décision

Le périmètre reste le projet de base. Les signaux d'irritation restent une source parmi d'autres pour la file d'échecs.

# Alternatives écartées

Plugin Claude Code dédié aux irritants.

# Conséquences

Le premier adaptateur peut quand même être Claude Code pour valider le gain avant de généraliser ([EXP-001](/experiences/exp-001-hint-anti-boucle.md)).
