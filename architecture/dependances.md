---
type: Architecture
title: Carte des dépendances candidates
description: Pour chaque port de l'architecture hexagonale, les briques existantes candidates, avec leur fiche et leur disponibilité en auto-hébergement ; toutes au statut candidat.
tags:
- architecture
- dépendances
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
---

Vue d'ensemble des dépendances potentielles. Aucune n'est adoptée : le choix se fera par expérience et sera tracé dans une ADR. Disponibilité sans cloud : [auto-hébergement](/architecture/auto-hebergement.md).

| Port ou besoin | Candidats | Fiches |
|---|---|---|
| Adaptateur Claude Code | hooks de Claude Code, Claude Agent SDK (même format) | [Claude Code](/veille/claude-code.md), [Claude Agent SDK](/stack/claude-agent-sdk.md) |
| Adaptateur opencode | plugins TypeScript d'opencode | [opencode](/veille/opencode.md), [oh-my-opencode](/veille/oh-my-opencode.md) |
| Adaptateurs de frameworks | LangChain v1, Google ADK, OpenAI Agents SDK, Microsoft Agent Framework | [LangChain](/stack/langchain-middleware.md), [ADK](/stack/google-adk.md), [Agents SDK](/stack/openai-agents-sdk.md), [Agent Framework](/stack/microsoft-agent-framework.md) |
| Proxy compatible OpenAI | LiteLLM | [LiteLLM](/stack/litellm.md) |
| Proxy MCP | spécification MCP ; références AgentCore Gateway et Invariant | [MCP](/stack/mcp.md), [AgentCore Policy](/veille/agentcore-policy.md), [Invariant](/veille/invariant.md) |
| SDK custom (référence) | mini-swe-agent | [mini-swe-agent](/stack/mini-swe-agent.md) |
| Modèle d'événements | AG-UI (temps réel), OTel GenAI et OpenInference (traces) | [AG-UI](/veille/ag-ui.md), [OTel GenAI](/veille/otel-genai.md), [OpenInference](/stack/openinference.md) |
| Langage de règles | Dogwood (enforcement) étendu d'un effet hint (steering) | [Dogwood](/stack/dogwood.md), [ADR-010](/decisions/adr-010-extension-hint-dogwood.md) |
| Backend de politiques | Dogwood Local Engine (local), Greenlight et AgentCore Policy (AWS), Cedar (sans historique) | [DLE](/stack/dogwood-local-engine.md), [Greenlight](/veille/greenlight-dogwood.md), [AgentCore Policy](/veille/agentcore-policy.md), [Cedar](/stack/cedar.md) |
| Isolation système | Strands Box ; piste de recherche ActPlane | [Strands Box](/stack/strands-box.md), [recherche](/veille/recherche-apprentissage-garde-fous.md) |
| Boucle d'apprentissage | GEPA, ACE ; références AgentGuard, Sapien, mcp-guard | [GEPA](/veille/gepa.md), [ACE](/veille/ace.md), [recherche](/veille/recherche-apprentissage-garde-fous.md), [mcp-guard](/veille/mcp-guard.md) |
| Inspiration pour le DSL | Colang, Invariant, PCAS, DSL « policy-first » | [Colang](/veille/colang.md), [Invariant](/veille/invariant.md), [recherche](/veille/recherche-politiques-agents.md) |
| Évals et simulateur | Terminal-Bench (code), τ-bench / τ²-bench (conversationnel) | [Terminal-Bench](/stack/terminal-bench.md), [τ-bench](/stack/tau-bench.md) |
| Knowledge base | OKF v0.3 | [OKF](/veille/okf.md) |

Points de vigilance :
- Les services gérés (Greenlight, AgentCore) lient le projet à AWS ; Dogwood, le DLE et Cedar restent utilisables en open source.
- Les capacités réelles de chaque adaptateur sont suivies dans la [matrice](/architecture/adaptateurs.md).
