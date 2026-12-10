---
type: Stack Component
title: Dogwood Local Engine (DLE)
description: Bibliothèque open source d'AWS, embarquable dans un harness, qui évalue chaque appel d'outil contre des politiques Dogwood en tenant un historique durable de la session.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
sources:
- id: dle-xeno
  resource: https://xenospectrum.com/en/aws-dogwood-local-engine-policy/
  title: AWS Dogwood Local Engine (XenoSpectrum)
- id: dle-reg
  resource: https://theregister.com/ai-and-ml/2026/10/01/aws-offers-local-open-source-leash-for-agent-harnesses/5300578
  title: AWS offers local, open source leash for agent harnesses (The Register)
- id: dle-news
  resource: https://aws-news.com/article/2026-09-30-introducing-the-dogwood-local-engine-temporal-governance-for-agent-actions
  title: Dogwood Local Engine (résumé AWS News)
- id: dle-blog
  resource: https://aws.amazon.com/blogs/opensource/introducing-the-dogwood-local-engine-temporal-governance-for-agent-actions
  title: Introducing the Dogwood Local Engine
x-align-port: backend de politiques (moteur)
x-align-dependency-status: candidate
---

# Ce que c'est

- Publié le 30 septembre 2026 sous licence Apache 2.0 ; il autorise ou refuse les appels d'outils d'un agent en les confrontant à l'historique d'exécution[^dle-xeno].
- Il ne fait pas l'enforcement lui-même : c'est au harness de bloquer ; le moteur vérifie chaque appel contre les politiques et devient ainsi directement embarquable dans un harness[^dle-reg].
- L'historique comprend deux types d'événements : la demande d'appel d'outil (sur laquelle tombe le verdict) et le résultat de l'exécution (ajouté à l'historique pour les décisions suivantes)[^dle-xeno].
- Il tient un journal ordonné et durable, linéarise les requêtes concurrentes en les persistant sur disque, et accepte des mises à jour de politiques en cours de session[^dle-news].
- Implémentation en Rust, avec un stockage clé-valeur embarqué ; snapshots, élagage et rejeu du journal après redémarrage[^dle-blog].

# Limites

- Verdicts ALLOW ou DENY uniquement : ni `modify`, ni hint[^dle-xeno].
- Pas d'isolation au niveau du système ; l'intégrité des événements est à la charge du harness[^dle-blog].
- Une nouvelle clause temporelle ne s'applique pas rétroactivement aux événements passés, et la latence dépend fortement de la taille des fenêtres temporelles et de la granularité du schéma d'actions[^dle-blog].
- Le moteur n'est pas présenté comme prêt pour la production : le langage et le moteur sont encore en développement[^dle-blog].

# Rôle dans l'architecture

Backend de politiques auto-hébergé ([ADR-009](/decisions/adr-009-deleguer-enforcement.md)) et détecteur de situations pour le steering via des politiques consultatives ([ADR-010](/decisions/adr-010-extension-hint-dogwood.md), [EXP-002](/experiences/exp-002-dle-steering.md)).

[^dle-xeno]: XenoSpectrum
[^dle-reg]: The Register
[^dle-news]: AWS News
[^dle-blog]: Blog open source AWS
