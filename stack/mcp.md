---
type: Stack Component
title: Model Context Protocol (MCP)
description: Protocole ouvert qui relie les applications LLM à des serveurs exposant outils, ressources et prompts ; base de l'adaptateur proxy MCP.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: mcp-spec
  resource: https://modelcontextprotocol.io/specification/latest
  title: MCP Specification (latest)
- id: mcp-2025
  resource: https://modelcontextprotocol.io/specification/2025-03-26/index
  title: MCP Specification 2025-03-26
x-align-port: adaptateur entrant (proxy)
x-align-dependency-status: candidate
---

# Points d'accroche

- Messages JSON-RPC 2.0 entre hôtes (applications LLM), clients (connecteurs dans l'hôte) et serveurs, qui exposent ressources, prompts et outils[^mcp-spec].
- Les extensions sont optionnelles et négociées à l'initialisation entre client et serveur[^mcp-spec].
- La spécification traite les outils comme de l'exécution de code arbitraire et considère leurs descriptions comme non fiables, sauf si elles viennent d'un serveur de confiance[^mcp-2025].

# Rôle dans l'architecture

Fondation de l'adaptateur proxy MCP : intercepter `tools/call` entre l'agent et les serveurs. C'est aussi le point d'application choisi par AWS ([AgentCore Policy](/veille/agentcore-policy.md)) et par [Invariant](/veille/invariant.md).

[^mcp-spec]: Spécification MCP
[^mcp-2025]: Spécification MCP 2025-03-26
