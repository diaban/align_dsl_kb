---
type: Landscape
title: AWS Greenlight et Dogwood
description: Service AWS en preview qui applique hors de l'agent des règles déterministes dérivées du langage naturel et des traces ; Dogwood est son langage de politiques open source.
tags:
- veille
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
sources:
- id: gl-page
  resource: https://aws.amazon.com/greenlight/
  title: AWS Greenlight
- id: gl-tns
  resource: https://thenewstack.io/aws-greenlight-automated-reasoning/
  title: AWS Greenlight proves what your AI agents can't do (The New Stack)
- id: gl-secnews
  resource: https://www.secnews.gr/en/755647/aws-greenlight-ai-agents-policy-controls/
  title: 'AWS Greenlight: New checks before every action of AI agents'
- id: gl-reg
  resource: https://www.theregister.com/a/5313531
  title: The Register
---

# Ce que c'est

Annoncé en preview à re:Invent le 1er décembre 2026, Greenlight convertit des règles écrites en langage naturel en contrôles déterministes, appliqués en dehors de l'agent[^gl-page]. L'accès aux outils et au réseau est refusé par défaut[^gl-secnews].

Les politiques sont écrites en Dogwood, un langage open source qui étend Cedar avec des conditions sur ce que l'agent a déjà fait[^gl-tns]. Le service part de traces (évals ou production), de documentation ou d'un échange avec le développeur, propose une propriété, génère les politiques, prouve qu'elles tiennent et attend l'accord du développeur ; il continue ensuite de proposer de nouvelles règles[^gl-tns]. Avant d'accepter un changement, on voit les scénarios et appels d'outils enregistrés qu'il bloquerait[^gl-page]. Il est disponible comme plugin pour Claude Code et Codex[^gl-reg].

# Pertinence pour le projet

Recouvre une grande partie de l'enforcement et de la boucle d'apprentissage côté blocage. Candidat sérieux comme backend de politiques ([ADR-005](/decisions/adr-005-reutiliser-backends-existants.md)). Dogwood est une source d'inspiration pour les conditions sur l'historique ([Q1](/questions/q1-dsl-maison.md)). Ne traite pas les hints.

[^gl-page]: AWS Greenlight
[^gl-tns]: The New Stack
[^gl-secnews]: SecNews
[^gl-reg]: The Register
