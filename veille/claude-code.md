---
type: Landscape
title: Le harness de Claude Code
description: 'Mécanismes de Claude Code utiles au projet : hooks, contexte non contraignant, règles scopées, skills chargés à la demande, plugins.'
tags:
- veille
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
sources:
- id: cc-hooks
  resource: https://code.claude.com/docs/en/hooks
  title: Hooks reference
- id: cc-memory
  resource: https://code.claude.com/docs/en/memory
  title: How Claude remembers your project
- id: cc-skills
  resource: https://code.claude.com/docs/en/skills
  title: Skills
- id: cc-plugins
  resource: https://code.claude.com/docs/en/plugins
  title: Plugins overview
---

# Ce que c'est

- Un hook `PreToolUse` peut refuser un appel d'outil ; Claude Code transmet alors le motif au modèle[^cc-hooks]. Un hook peut aussi ajouter du contexte.
- CLAUDE.md et les règles sont du contexte, pas de la configuration appliquée ; ce qui doit être garanti passe par les hooks et les permissions. La documentation recommande moins de 200 lignes par fichier et propose des règles scopées par chemin, chargées seulement quand des fichiers correspondants sont touchés[^cc-memory].
- Seuls le nom et la description d'un skill sont chargés en permanence ; son contenu arrive à l'invocation[^cc-skills].
- Un plugin regroupe skills, subagents, hooks et serveurs MCP ; les descriptions de ses skills occupent le contexte à chaque tour[^cc-plugins].

# Pertinence pour le projet

Premier adaptateur probable ([EXP-001](/experiences/exp-001-hint-anti-boucle.md)). Modèle de séparation entre contexte et enforcement. Limites de surcouche : voir [ADR-007](/decisions/adr-007-perimetre-projet-de-base.md).

[^cc-hooks]: Hooks reference
[^cc-memory]: Memory
[^cc-skills]: Skills
[^cc-plugins]: Plugins overview
