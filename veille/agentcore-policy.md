---
type: Landscape
title: Amazon Bedrock AgentCore Policy
description: Enforcement AWS de politiques Cedar et Dogwood sur les appels d'outils qui passent par AgentCore Gateway, hors du code de l'agent.
tags:
- veille
- projet similaire
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
sources:
- id: ac-sec
  resource: https://aws.amazon.com/blogs/security/why-policy-in-amazon-bedrock-agentcore-chose-cedar-for-securing-agentic-workflows/
  title: Why Policy in Amazon Bedrock AgentCore chose Cedar
- id: ac-docs
  resource: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html
  title: Policy in Amazon Bedrock AgentCore
- id: dw-infoq
  resource: https://infoq.com/news/2026/08/aws-dogwood-agent-policy
  title: AWS Open-Sources Dogwood (InfoQ)
- id: ac-nl
  resource: https://aws.amazon.com/blogs/machine-learning/authoring-dogwood-policies-from-natural-language-in-amazon-bedrock-agentcore/
  title: Authoring Dogwood policies from natural language in AgentCore
- id: ac-api
  resource: https://docs.amazonaws.cn/bedrock-agentcore-control/latest/APIReference/API_StartPolicyGeneration.html
  title: StartPolicyGeneration (API AgentCore)
- id: ac-ml
  resource: https://aws.amazon.com/blogs/machine-learning/secure-ai-agents-with-policy-and-lambda-interceptors-in-amazon-bedrock-agentcore-gateway/
  title: Secure AI agents with Policy and Lambda interceptors
---

# Ce que c'est

- AgentCore Gateway se place entre l'agent et les outils distants ; dès qu'une politique lui est associée, tout est bloqué par défaut. Un générateur produit le schéma Cedar à partir des descriptions d'outils MCP, et l'analyse Cedar sert pendant la rédaction des politiques[^ac-sec].
- Toute action qui passe par la Gateway est évaluée à la frontière, en dehors du code de l'agent, ce qui rend l'application indépendante de la façon dont l'agent est construit[^ac-docs].
- Depuis août 2026, AgentCore Policy prend en charge [Dogwood](/stack/dogwood.md), donc les conditions sur l'historique[^dw-infoq].
- La rédaction assistée convertit des documents de politiques en langage naturel en spécifications Dogwood[^ac-nl] ; les politiques générées sont des propositions à relire, supprimées au bout de sept jours si elles ne sont pas créées[^ac-api].
- Des intercepteurs Lambda complètent la politique déterministe pour la validation dynamique[^ac-ml].

# Pertinence pour le projet

Point d'application géré sur MCP, socle de [Greenlight](/veille/greenlight-dogwood.md). Référence pour l'adaptateur [proxy MCP](/stack/mcp.md). La rédaction assistée traduit des règles, elle n'apprend pas à partir des traces.

[^ac-sec]: Blog sécurité AWS
[^ac-docs]: Documentation AgentCore
[^dw-infoq]: InfoQ
[^ac-nl]: Blog machine learning AWS
[^ac-api]: Référence API AgentCore
[^ac-ml]: Blog machine learning AWS
