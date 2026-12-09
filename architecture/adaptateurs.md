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
  at: '2026-12-09T19:20:00+01:00'
---

Les capacités conditionnent la portabilité des règles ([H3](/vision/h3-regles-portables.md)). Les cases « à vérifier » doivent être confirmées sur la version courante de chaque hôte.

| Adaptateur | Bloquer un outil | Modifier les arguments | Injecter du contexte | Voir les appels au modèle | Couvrir les subagents |
|---|---|---|---|---|---|
| Hooks Claude Code | oui (refus avec motif) | probable : le SDK, au même format, le permet ; à confirmer côté CLI | oui (`additionalContext`) | non | à vérifier |
| [Claude Agent SDK](/stack/claude-agent-sdk.md) | oui | oui | oui (contexte ajouté au résultat d'outil) | à vérifier | événements de subagents disponibles ; couverture des outils à vérifier |
| Plugin opencode | oui | oui (`output.args`) | oui (hooks de chat et de commande) | partiel | non selon un ticket ouvert, à vérifier |
| [LangChain v1](/stack/langchain-middleware.md) | oui (`wrap_tool_call`) | oui | oui | oui (`wrap_model_call`) | à vérifier selon la composition des graphes |
| [Google ADK](/stack/google-adk.md) | oui (résultat renvoyé à la place de l'outil) | oui | oui (`before_model_callback`) | oui | par `LlmAgent` ; plugins de runner à vérifier |
| [OpenAI Agents SDK](/stack/openai-agents-sdk.md) | oui, sauf handoffs et outils intégrés | non documenté (sortie remplaçable) | à vérifier | observation (`RunHooks`) | si l'outil appelé est gardé |
| [Microsoft Agent Framework](/stack/microsoft-agent-framework.md) | oui (middleware de fonction) | oui | probable (middleware de client de chat) | oui | à vérifier |
| SDK custom | oui | oui | oui | oui | oui |
| Proxy compatible OpenAI ([LiteLLM](/stack/litellm.md)) | non : retire l'appel d'outil de la réponse | oui (réécriture de la réponse) | oui (message ajouté à la requête) | oui | si les subagents passent par le proxy |
| Proxy [MCP](/stack/mcp.md) | oui | oui | non (sauf via le résultat d'outil) | non | si les subagents passent par le proxy |

Notes :
- Le proxy compatible OpenAI doit mettre en tampon les appels d'outils en streaming.
- Les hints s'ajoutent en fin de contexte pour ne pas casser le cache de prompt ([Q6](/questions/q6-hints-cache-compaction.md)).
- Sources : fiches [Claude Code](/veille/claude-code.md), [opencode](/veille/opencode.md) et le dossier [stack](/stack/index.md).
