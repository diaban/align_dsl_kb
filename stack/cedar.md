---
type: Stack Component
title: Cedar — langage de politiques
description: Langage et moteur d'autorisation open source, conçus pour être rapides et analysables formellement ; base de Dogwood et d'AgentCore Policy.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T19:20:00+01:00'
sources:
- id: cedar-oss
  resource: https://aws.amazon.com/blogs/opensource/using-open-source-cedar-to-write-and-enforce-custom-authorization-policies
  title: Using Open Source Cedar
- id: cedar-cncf
  resource: https://www.cncf.io/projects/cedar/
  title: Cedar (CNCF)
- id: cedar-cncf-blog
  resource: https://aws.amazon.com/blogs/opensource/cedar-joins-cncf-as-a-sandbox-project
  title: Cedar Joins CNCF as a Sandbox Project
- id: cedar-paper
  resource: https://arxiv.org/abs/2403.04651
  title: 'Cedar: A New Language for Expressive, Fast, Safe, and Analyzable Authorization'
x-align-port: backend de politiques
x-align-dependency-status: candidate
---

# Ce que c'est

- Langage et SDK open source ; l'application interroge le moteur d'autorisation, qui refuse par défaut : une requête n'est autorisée que si une politique `permit` l'accorde[^cedar-oss].
- Son encodage logique est conçu pour être décidable, ce qui permet de vérifier automatiquement, par exemple, qu'un refactoring de politiques préserve les permissions existantes[^cedar-cncf].
- Projet sandbox de la CNCF ; sa spécification est vérifiée formellement avec Lean[^cedar-cncf-blog].
- Ses auteurs le comparent à OpenFGA et Rego : lisibilité équivalente ou meilleure, performances nettement supérieures[^cedar-paper].

# Rôle dans l'architecture

Backend de politiques pour les règles d'enforcement ([ADR-005](/decisions/adr-005-reutiliser-backends-existants.md)). Ne couvre pas les conditions sur l'historique : c'est ce qu'ajoute [Dogwood](/veille/greenlight-dogwood.md).

[^cedar-oss]: Blog open source AWS
[^cedar-cncf]: Page CNCF
[^cedar-cncf-blog]: Blog open source AWS
[^cedar-paper]: Cutler et al.
