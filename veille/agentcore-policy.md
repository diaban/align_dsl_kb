---
type: Landscape
title: Amazon Bedrock AgentCore Policy
description: Enforcement AWS de politiques Cedar sur les appels d'outils qui passent par AgentCore Gateway, hors du code de l'agent.
tags:
- veille
- projet similaire
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: ac-sec
  resource: https://aws.amazon.com/blogs/security/why-policy-in-amazon-bedrock-agentcore-chose-cedar-for-securing-agentic-workflows/
  title: Why Policy in Amazon Bedrock AgentCore chose Cedar
- id: ac-docs
  resource: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html
  title: Policy in Amazon Bedrock AgentCore
- id: ac-toolkit
  resource: https://aws.github.io/bedrock-agentcore-starter-toolkit/user-guide/policy/overview.html
  title: AgentCore starter toolkit — Policy
- id: ac-ml
  resource: https://aws.amazon.com/blogs/machine-learning/secure-ai-agents-with-policy-and-lambda-interceptors-in-amazon-bedrock-agentcore-gateway/
  title: Secure AI agents with Policy and Lambda interceptors
---

# Ce que c'est

- AgentCore Gateway se place entre l'agent et les outils distants ; dès qu'une politique lui est associée, tout est bloqué par défaut. Un générateur produit le schéma Cedar à partir des descriptions d'outils MCP, et l'analyse Cedar sert pendant la rédaction des politiques[^ac-sec].
- Toute action qui passe par la Gateway est évaluée à la frontière, en dehors du code de l'agent, ce qui rend l'application indépendante de la façon dont l'agent est construit[^ac-docs].
- Les politiques peuvent être rédigées en langage naturel puis converties en Cedar[^ac-toolkit].
- Des intercepteurs Lambda complètent la politique déterministe pour la validation dynamique[^ac-ml].

# Pertinence pour le projet

Exemple le plus proche d'un point d'application externe sur MCP, et précurseur de [Greenlight](/veille/greenlight-dogwood.md). Candidat comme backend de politiques ou comme référence pour l'adaptateur [proxy MCP](/stack/mcp.md).

[^ac-sec]: Blog sécurité AWS
[^ac-docs]: Documentation AgentCore
[^ac-toolkit]: Starter toolkit AgentCore
[^ac-ml]: Blog machine learning AWS
