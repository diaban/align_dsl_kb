---
type: Stack Component
title: Claude Agent SDK
description: SDK d'Anthropic pour construire des agents sur le harness de Claude Code, avec des hooks programmatiques au même format que les hooks de la CLI.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: sdk-hooks
  resource: https://code.claude.com/docs/en/agent-sdk/hooks
  title: Intercept and control agent behavior with hooks
- id: sdk-perms
  resource: https://docs.claude.com/en/api/agent-sdk/permissions
  title: SDK Permissions
x-align-port: adaptateur entrant
x-align-dependency-status: candidate
---

# Points d'accroche

- Le SDK émet des événements quand un outil va être appelé (`PreToolUse`, qui peut bloquer ou modifier l'appel), quand un outil a répondu (`PostToolUse`), quand un subagent démarre ou s'arrête, quand l'agent est inactif ou quand l'exécution se termine[^sdk-hooks].
- Un hook `PostToolUse` peut ajouter du contexte au résultat d'outil ; un `PreToolUse` peut différer un appel pour le reprendre plus tard[^sdk-hooks].
- Les callbacks utilisent le même format JSON que les hooks shell de Claude Code[^sdk-hooks].
- Les hooks gardent la main sur les outils même en mode sans permission, et un refus explicite l'emporte sur tous les modes[^sdk-perms]. Un callback `can_use_tool` gère en plus les demandes d'autorisation.

# Rôle dans l'architecture

Adaptateur natif pour les agents construits sur le SDK, et référence de format pour l'adaptateur Claude Code. Les événements de subagents existent ; reste à vérifier que les hooks d'outils s'appliquent bien aux appels des subagents ([matrice](/architecture/adaptateurs.md)).

[^sdk-hooks]: Documentation des hooks du SDK
[^sdk-perms]: Documentation des permissions du SDK
