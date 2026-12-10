---
type: Vision
title: Vision du produit
description: Ce que le projet cherche à résoudre, ce qu'il propose et ce qu'il ne fera pas ; la vision n'est pas figée et évolue avec les hypothèses.
tags:
- vision
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
x-align-confidence: medium
x-align-origin: conversation de conception, 8-9 décembre 2026
---

# Problème

Les agents, de code comme conversationnels, répètent des erreurs connues : boucles sur un outil, conclusions sans vérification, consignes ignorées. Les consignes statiques (prompt système, CLAUDE.md) ne garantissent rien et alourdissent le contexte. Chaque harness propose son propre système d'accroches, incompatible avec les autres.

# Proposition

Une couche de contrôle indépendante du harness, en deux parties :

1. **Au runtime** : les événements de l'agent sont normalisés, un moteur de règles les évalue et rend une décision — `allow`, `deny` (avec motif), `modify` ou `inject_hint` (message éphémère au tour suivant). Voir [architecture fonctionnelle](/architecture/fonctionnel.md).
2. **Hors ligne** : une [boucle d'apprentissage](/architecture/boucle-apprentissage.md) produit, révise et retire les règles à partir des traces, avec validation (replay, évals) et approbation humaine.

Le tout dans une [architecture hexagonale](/architecture/technique.md) : un adaptateur par hôte, un SDK pour un agent perso, un proxy compatible OpenAI pour le reste.

# Hypothèses à prouver

- [H1](/vision/h1-hints-contextuels.md) — un hint au bon moment réduit la récidive mieux qu'une consigne statique
- [H2](/vision/h2-valeur-durable-enforcement.md) — les règles d'enforcement gardent leur valeur entre générations de modèles
- [H3](/vision/h3-regles-portables.md) — des packs de règles portables entre hôtes sont faisables
- [H4](/vision/h4-boucle-apprentissage.md) — la boucle produit des règles assez précises avec une revue humaine légère
- [H5](/vision/h5-cas-unique.md) — un cas unique peut révéler un mode d'échec général

# Non-objectifs

- Modifier les poids du modèle. La boucle peut produire des données d'entraînement, mais leur exploitation est hors périmètre.
- Mettre un LLM sur le chemin critique ([ADR-002](/decisions/adr-002-pas-de-llm-chemin-critique.md)).
- Un plugin Claude Code centré sur les irritants ([ADR-007](/decisions/adr-007-perimetre-projet-de-base.md)).
- Remplacer les tests et les évals : la couche les complète.
- Reconstruire l'enforcement et sa boucle : ils sont délégués ([ADR-009](/decisions/adr-009-deleguer-enforcement.md)).

# Critères d'arrêt

À chiffrer ([Q7](/questions/q7-critere-arret.md)) : si le holdout ne montre pas de gain mesurable après une période définie, on arrête ou on pivote.

# Ce que le projet réutilise plutôt que reconstruire

Voir [veille](/veille/index.md), [ADR-005](/decisions/adr-005-reutiliser-backends-existants.md) et [ADR-009](/decisions/adr-009-deleguer-enforcement.md). Le cœur du produit est le steering (hints, `modify`, contexte) : une boucle empirique, une gouvernance unifiée, des packs portables entre hôtes et le pipeline d'investigation. Détail : [positionnement](/vision/positionnement.md).
