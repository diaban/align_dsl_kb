---
type: Open Question
title: Q4 — Comment gérer la fuite des capacités canoniques ?
description: 'Une règle sur file.write se contourne par shell.exec : quelle part de l''enforcement repose sur un sandbox système ?'
tags:
- question
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
sources:
- id: actplane
  resource: https://arxiv.org/abs/2606.25189
  title: 'ActPlane: Programmable OS-Level Policy Enforcement for Agent Harnesses'
x-align-next-step: Lister les capacités sensibles et leur protection système ; évaluer Strands Box.
---

# Contexte

Analyser les commandes shell reste incomplet. ActPlane montre que les garde-fous au niveau des appels d'outils ratent les actions système indirectes, comme un commit déclenché depuis un script écrit plus tôt par l'agent, et plaide pour un enforcement au niveau du système d'exploitation[^actplane]. Candidat côté AWS : [Strands Box](/stack/strands-box.md). La protection du dépôt de règles contre l'agent reste nécessaire.

# Prochaine étape

Lister les capacités sensibles et, pour chacune, la protection système correspondante ; évaluer Strands Box.

[^actplane]: ActPlane
