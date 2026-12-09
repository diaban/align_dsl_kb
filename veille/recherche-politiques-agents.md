---
type: Landscape
title: 'Recherche : politiques pour agents'
description: 'Travaux de recherche récents sur l''application de politiques déterministes aux agents : compilateur de politiques sur graphe de dépendances et DSL de permissions d''outils.'
tags:
- veille
- recherche
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: pcas
  resource: https://arxiv.org/abs/2602.16708
  title: Policy Compiler for Secure Agentic Systems
- id: pfdsl
  resource: https://arxiv.org/abs/2603.18059
  title: 'Guardrails as Infrastructure: Policy-First Control for Tool-Orchestrated Workflows'
---

# Ce que c'est

- **PCAS** modélise l'état du système agentique comme un graphe de dépendances entre événements (appels d'outils, résultats, messages) ; un moniteur intercepte chaque action avant exécution et la bloque si les conditions de la politique ne sont pas réunies[^pcas]. Les politiques sont écrites dans un langage dérivé de Datalog, qui tient compte des flux d'information transitifs et de la provenance entre agents[^pcas].
- **Guardrails as Infrastructure** propose un DSL de politiques avec règles d'autorisation et de refus, contraintes sur les arguments, budgets, validations humaines et masquage des sorties ; son point d'application intercepte les appels d'outils et renvoie des indications de correction exploitables[^pfdsl].

# Pertinence pour le projet

Inspiration directe pour le DSL ([Q1](/questions/q1-dsl-maison.md)) : conditions sur la provenance et l'historique (PCAS), refus accompagnés d'indications de correction (un `deny` qui sert aussi de hint).

[^pcas]: Policy Compiler for Secure Agentic Systems
[^pfdsl]: Guardrails as Infrastructure
