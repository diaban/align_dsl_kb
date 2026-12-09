---
type: Landscape
title: Invariant Guardrails
description: Couche de règles inspirées de Python pour détecter des comportements d'agents dans les traces, déployée en proxy LLM ou MCP.
tags:
- veille
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
sources:
- id: inv-pypi
  resource: https://pypi.org/project/invariant-ai/
  title: invariant-ai
---

# Ce que c'est

Les règles décrivent des motifs sur les messages et appels d'outils, y compris des séquences entre deux appels ; le système s'insère comme proxy entre l'application et le LLM ou les serveurs MCP et intercepte les appels selon les règles[^inv-pypi].

# Pertinence pour le projet

Modèle pour l'expression de séquences dans le DSL et pour l'adaptateur proxy MCP.

[^inv-pypi]: Page PyPI du projet
