---
type: Stack Component
title: mini-swe-agent
description: Agent de code minimal (environ 100 lignes de Python, bash comme seul outil) servant de harness de référence pour les expériences.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: msa-repo
  resource: https://github.com/SWE-agent/mini-swe-agent
  title: SWE-agent/mini-swe-agent
- id: msa-pypi
  resource: https://pypi.org/project/mini-swe-agent/1.5.1/
  title: mini-swe-agent (PyPI)
- id: msa-docs
  resource: https://docsearch.algolia.com/mcp/docs/repo/swe-agent/mini-swe-agent
  title: mini-swe-agent documentation index
x-align-port: harness de référence
x-align-dependency-status: candidate
---

# Ce que c'est

- Agent minimal créé par l'équipe de SWE-bench et SWE-agent[^msa-repo].
- Il n'utilise aucun outil autre que bash, sans même passer par l'interface d'appel d'outils des modèles[^msa-pypi].
- Il s'appuie sur LiteLLM pour la compatibilité avec les modèles et tourne en local, sous Docker ou d'autres environnements isolés[^msa-docs].

# Rôle dans l'architecture

Harness de référence pour les expériences, et exemple concret pour le SDK custom : une boucle assez petite pour y brancher le moteur de règles à la main.

[^msa-repo]: Dépôt mini-swe-agent
[^msa-pypi]: PyPI
[^msa-docs]: Index de documentation
