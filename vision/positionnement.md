---
type: Positioning
title: Positionnement par rapport à l'existant
description: 'Ce que couvre chaque projet similaire, ce qui lui manque, et ce que notre produit ajoute : un complément de Greenlight centré sur le steering, pas un concurrent.'
tags:
- vision
- positionnement
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
x-align-confidence: medium
x-align-origin: conversation du 9 et 10 décembre 2026
---

# Ce que couvrent les projets similaires

| Projet | Couvre | Ne couvre pas |
|---|---|---|
| [Greenlight et Dogwood](/veille/greenlight-dogwood.md) | Enforcement temporel prouvé, boucle de rédaction à partir des traces, simulation | Hints et `modify` ; boucle non auto-hébergeable ; un agent par projet en preview |
| [AgentCore Policy](/veille/agentcore-policy.md) | Cedar et Dogwood sur une Gateway MCP, rédaction en langage naturel | Outils hors Gateway ; apprentissage à partir des traces |
| [Dogwood Local Engine](/stack/dogwood-local-engine.md) | Moteur temporel local et embarquable | Uniquement allow/deny ; aucune boucle |
| [Colang](/veille/colang.md) | DSL événementiel riche | Règles écrites à la main, sans mesure ; version 2.0 en bêta |
| [Invariant](/veille/invariant.md) | Règles sur les traces, proxy MCP ou LLM | Hints ; apprentissage |
| [oh-my-opencode](/veille/oh-my-opencode.md) | De vraies règles de type hint | Portabilité, cycle de vie, mesure |
| [ACE](/veille/ace.md), [GEPA](/veille/gepa.md) | Apprentissage du contexte à partir des traces | Déclenchement sur événement ; enforcement |
| [Recherche](/veille/recherche-apprentissage-garde-fous.md) | Induction de garde-fous, retour après refus | Ce sont des prototypes |

# Ce que notre produit ajoute (à prouver)

1. Blocages et hints dans un même langage et un même cycle de vie ([ADR-010](/decisions/adr-010-extension-hint-dogwood.md)).
2. Des hints déclenchés par événement et appris des traces : l'intersection que personne ne couvre.
3. La portabilité des packs de règles entre harnesses ([H3](/vision/h3-regles-portables.md)).
4. Une gouvernance mesurée : proposer / approuver, shadow, canary, holdout, élagage.
5. L'investigation des cas uniques avec données synthétiques et bibliothèque de modes d'échec.
6. Un cœur ouvert, qui branche Greenlight, le DLE ou GEPA comme backends.

# Recentrage

L'enforcement et sa boucle sont délégués à Greenlight ou au Dogwood Local Engine ([ADR-009](/decisions/adr-009-deleguer-enforcement.md)). Le cœur du produit est le steering, avec une boucle empirique : un hint se mesure, il ne se prouve pas. Le produit devient un complément de Greenlight : il améliore la qualité de l'agent là où Greenlight garantit qu'il reste dans les règles.

# Risques

- La différenciation tient à l'assemblage, pas à une brique unique.
- AWS pourrait étendre Greenlight aux hints ; il resterait alors la portabilité et l'indépendance vis-à-vis d'AWS.
