---
type: Stack Component
title: Cedar — langage de politiques
description: Langage et moteur d'autorisation open source, conçus pour être rapides et analysables formellement ; base de Dogwood et d'AgentCore Policy, utilisable entièrement en local.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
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
- id: cedar-2023
  resource: https://aws.amazon.com/about-aws/whats-new/2023/05/cedar-open-source-language-access-control/
  title: Introducing Cedar, an open-source language for access control
x-align-port: backend de politiques
x-align-dependency-status: candidate
---

# Ce que c'est

- Langage et SDK open source ; l'application interroge le moteur d'autorisation, qui refuse par défaut : une requête n'est autorisée que si une politique `permit` l'accorde[^cedar-oss].
- Son encodage logique est conçu pour être décidable, ce qui permet de vérifier automatiquement, par exemple, qu'un refactoring de politiques préserve les permissions existantes[^cedar-cncf].
- Projet sandbox de la CNCF ; sa spécification est vérifiée formellement avec Lean[^cedar-cncf-blog].
- Ses auteurs le comparent à OpenFGA et Rego : lisibilité équivalente ou meilleure, performances nettement supérieures[^cedar-paper].

# Auto-hébergement

Le langage et le moteur sont sous licence Apache 2.0, et les bibliothèques open source permettent de tester et valider les politiques localement, y compris dans une application déconnectée du réseau[^cedar-2023].

# Rôle dans l'architecture

Backend de politiques pour les règles sans historique, et base de [Dogwood](/stack/dogwood.md), qui ajoute les conditions temporelles. Son analyse symbolique couvre les règles sans historique ; aucun équivalent open source n'a été identifié pour les conditions temporelles ([Q8](/questions/q8-preuves-auto-hebergees.md)).

[^cedar-oss]: Blog open source AWS
[^cedar-cncf]: Page CNCF
[^cedar-cncf-blog]: Blog open source AWS
[^cedar-paper]: Cutler et al.
[^cedar-2023]: Annonce AWS, mai 2023
