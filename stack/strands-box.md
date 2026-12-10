---
type: Stack Component
title: Strands Box
description: Sandbox d'agent open source d'AWS, utilisé par Greenlight comme point d'application des politiques en dehors du harness.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
sources:
- id: gl-reg
  resource: https://www.theregister.com/a/5313531
  title: The Register
- id: gl-beri
  resource: https://www.beri.net/tools/aws-greenlight
  title: AWS Greenlight (Beri)
- id: gl-tns
  resource: https://thenewstack.io/aws-greenlight-automated-reasoning/
  title: AWS Greenlight proves what your AI agents can't do (The New Stack)
x-align-port: sandbox / point d'application
x-align-dependency-status: candidate
---

# Ce que c'est

- Sandbox d'agent open source d'AWS ; Greenlight peut y déployer les règles approuvées, dans un moteur d'application situé hors du harness, que l'agent ne peut pas modifier[^gl-reg].
- C'est l'alternative à AgentCore Gateway pour appliquer les politiques Greenlight[^gl-beri].
- AWS recommande de commencer par Strands Box pendant le développement, avant d'empiler AgentCore Runtime, un VPC et un accès aux outils par AgentCore Gateway en production[^gl-tns].

# À vérifier

Licence exacte, dépôt, et possibilité d'y brancher un moteur de règles tiers.

# Rôle dans l'architecture

Candidat pour l'isolation au niveau du système ([Q4](/questions/q4-fuite-capacites.md)) et pour un point d'application local des politiques Dogwood.

[^gl-reg]: The Register
[^gl-beri]: Beri
[^gl-tns]: The New Stack
