---
type: Stack Component
title: τ-bench et τ²-bench
description: Benchmarks d'agents conversationnels avec outils, politiques métier et utilisateur simulé par un LLM.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: tau-repo
  resource: https://github.com/sierra-research/tau-bench
  title: sierra-research/tau-bench
- id: tau2-paper
  resource: https://arxiv.org/abs/2506.07982
  title: τ²-bench
- id: tau-sim2real
  resource: https://arxiv.org/abs/2603.11245
  title: Sim2Real gap in user simulation
x-align-port: évals et simulateur
x-align-dependency-status: candidate
---

# Ce que c'est

- τ-bench simule des conversations entre un utilisateur joué par un modèle de langage et un agent qui dispose d'outils et de règles métier propres au domaine ; τ²-bench en est la version à utiliser[^tau-repo].
- τ²-bench ajoute un domaine où l'utilisateur agit aussi avec des outils, et un simulateur d'utilisateur contraint par l'environnement pour plus de fidélité[^tau2-paper].
- Une étude avec de vrais participants montre un écart notable entre utilisateurs simulés et humains sur τ-bench[^tau-sim2real].

# Rôle dans l'architecture

Évals pour agents conversationnels, et modèle pour le port simulateur du pipeline d'investigation. Les politiques métier de τ-bench sont un terrain idéal pour tester des règles. L'écart simulé/réel confirme un piège du synthétique ([boucle](/architecture/boucle-apprentissage.md#investigation)).

[^tau-repo]: Dépôt τ-bench
[^tau2-paper]: Barres et al.
[^tau-sim2real]: Étude Sim2Real
