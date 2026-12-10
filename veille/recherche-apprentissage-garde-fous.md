---
type: Landscape
title: 'Recherche : apprendre des garde-fous à partir des traces'
description: Travaux récents qui induisent, synthétisent ou vérifient des garde-fous d'agents, proches de notre boucle d'apprentissage ; disponibilité du code à vérifier pour chacun.
tags:
- veille
- recherche
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
sources:
- id: agentguard
  resource: https://arxiv.org/abs/2609.16287
  title: 'AgentGuard: Learning Execution Guardrails from Anomalous Coding-Agent Trajectories'
- id: agentguardian
  resource: https://arxiv.org/abs/2601.10440
  title: 'AgentGuardian: Learning Access Control Policies to Govern AI Agent Behavior'
- id: sapien
  resource: https://arxiv.org/abs/2610.00797
  title: 'Sapien: A Stateful Policy Engine for Autonomous AI Agents'
- id: leanguard
  resource: https://arxiv.org/abs/2611.02332
  title: 'LeanGuard: Lean-Verified Guardrails for Tool-Using Agents'
- id: actplane
  resource: https://arxiv.org/abs/2606.25189
  title: 'ActPlane: Programmable OS-Level Policy Enforcement for Agent Harnesses'
---

# Travaux

- **AgentGuard** apprend des garde-fous réutilisables à partir de traces d'agents de code en échec, relues au préalable : il repère les schémas d'exécution récurrents, les abstrait en contraintes conditionnelles, fusionne les règles redondantes et n'active que celles qui concernent l'instruction en cours[^agentguard]. C'est très proche de notre pipeline de steering.
- **AgentGuardian** observe les traces d'exécution pendant une phase de staging contrôlée pour apprendre les comportements légitimes de l'agent et en dériver des politiques[^agentguardian].
- **Sapien** propose un langage de politiques à états et un moteur à automates qui synthétise des politiques à partir des prompts de confiance de l'utilisateur et les applique aux appels d'outils, avec un retour exploitable pour se corriger[^sapien].
- **LeanGuard** vérifie chaque appel d'outil contre une politique écrite en Lean 4, avec des opérateurs temporels sur l'historique. Le retour donné après un refus réduit les appels bloqués répétés et augmente le taux de réussite pour quatre modèles sur cinq, par rapport à un refus sec[^leanguard].
- **ActPlane** montre que les garde-fous au niveau des appels d'outils ratent les actions système indirectes (par exemple un commit déclenché depuis un script écrit plus tôt par l'agent) et plaide pour un enforcement au niveau du système d'exploitation[^actplane].

# Pertinence pour le projet

- AgentGuard et Sapien : références directes pour la boucle de steering et la consolidation des règles.
- LeanGuard : premier indice en faveur de [H1](/vision/h1-hints-contextuels.md).
- ActPlane : argument pour [Q4](/questions/q4-fuite-capacites.md).

[^agentguard]: AgentGuard
[^agentguardian]: AgentGuardian
[^sapien]: Sapien
[^leanguard]: LeanGuard
[^actplane]: ActPlane
