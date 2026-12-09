---
type: Architecture
title: Matrice des adaptateurs
description: Ce que chaque adaptateur d'hôte permet de faire (bloquer, modifier, injecter, observer), avec les points à vérifier.
tags:
- architecture
- adaptateurs
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
---

Les capacités conditionnent la portabilité des règles ([H3](/vision/h3-regles-portables.md)). Les cases « à vérifier » doivent être confirmées sur la version courante de chaque hôte.

| Adaptateur | Bloquer un outil | Modifier les arguments | Injecter du contexte | Voir les appels au modèle | Couvrir les subagents |
|---|---|---|---|---|---|
| Hooks Claude Code | oui (refus avec motif) | à vérifier | oui (`additionalContext`) | non | à vérifier |
| Plugin opencode | oui | oui (`output.args`) | oui (hooks de chat et de commande) | partiel | non selon un ticket ouvert, à vérifier |
| Middleware de frameworks | selon le framework | selon le framework | selon le framework | souvent oui | selon le framework |
| SDK custom | oui | oui | oui | oui | oui |
| Proxy compatible OpenAI | non : retire l'appel d'outil de la réponse | oui (réécriture de la réponse) | oui (message ajouté à la requête) | oui | si les subagents passent par le proxy |
| Proxy MCP | oui | oui | non (sauf via le résultat d'outil) | non | si les subagents passent par le proxy |

Notes :
- Le proxy compatible OpenAI doit mettre en tampon les appels d'outils en streaming.
- Les hints s'ajoutent en fin de contexte pour ne pas casser le cache de prompt ([Q6](/questions/q6-hints-cache-compaction.md)).
- Sources : [Claude Code](/veille/claude-code.md), [opencode](/veille/opencode.md).
