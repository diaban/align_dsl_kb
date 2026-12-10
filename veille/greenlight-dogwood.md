---
type: Landscape
title: AWS Greenlight et Dogwood
description: Service AWS en preview qui rédige des règles à partir des traces et des procédures, les prouve, puis les fait appliquer hors de l'agent ; découpage précis entre ce qui tourne en local et ce qui dépend d'AWS.
tags:
- veille
- projet similaire
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
sources:
- id: gl-page
  resource: https://aws.amazon.com/greenlight/
  title: AWS Greenlight
- id: gl-tns
  resource: https://thenewstack.io/aws-greenlight-automated-reasoning/
  title: AWS Greenlight proves what your AI agents can't do (The New Stack)
- id: gl-infoq
  resource: https://infoq.com/news/2026/12/aws-greenlight-agents
  title: AWS Greenlight (InfoQ)
- id: gl-beri2
  resource: https://www.beri.net/article/aws-greenlight-preview-automated-reasoning-agent-guardrails-tool-call-rules-agentcore-gateway-strands-box-deny-by-default-no-pricing-pilot-checklist
  title: AWS Greenlight Uses Math to Block AI Agent Calls (Beri)
- id: gl-data
  resource: https://docs.aws.amazon.com/greenlight/latest/userguide/data-handling.md
  title: Greenlight — Data handling
- id: gl-clean
  resource: https://docs.aws.amazon.com/greenlight/latest/userguide/clean-up.md
  title: Greenlight — Clean up
- id: gl-beri
  resource: https://www.beri.net/tools/aws-greenlight
  title: AWS Greenlight (Beri)
- id: gl-const
  resource: https://www.constellationr.com/insights/news/aws-makes-holistic-ai-governance-play-greenlight
  title: AWS makes holistic AI governance play with Greenlight
---

# Ce que c'est

Annoncé en preview à re:Invent le 1er décembre 2026, Greenlight convertit des règles écrites en langage naturel en contrôles déterministes, appliqués en dehors de l'agent[^gl-page]. Les politiques sont écrites en [Dogwood](/stack/dogwood.md)[^gl-tns].

# La boucle d'apprentissage

- Un LLM rédige les règles à partir des documents et des traces de l'agent ; Greenlight vérifie qu'elles tiennent, et une fois approuvées, il contrôle chaque appel d'outil de façon déterministe[^gl-page].
- Une commande lance une boucle de revue : rédaction à partir de procédures, de réglementations et de traces (y compris des règles non écrites), puis recherche de trous, de conflits et de combinaisons d'accès risquées[^gl-infoq].
- Le service part de traces d'évals ou de production, propose une propriété, génère les politiques, prouve qu'elle tient et attend l'accord du développeur[^gl-tns].
- La simulation rejoue les appels d'outils enregistrés contre les politiques[^gl-beri2].
- Pour faire évoluer les règles, on lui apporte les dernières traces et il propose des règles mises à jour à comparer et approuver[^gl-page].

# Ce qui tourne en local, ce qui dépend d'AWS

- Greenlight ne fait tourner aucun serveur : ses pages s'ouvrent depuis des fichiers sur l'ordinateur du développeur[^gl-data].
- Il s'installe comme plugin dans Kiro, Claude Code ou Codex, avec la CLI Dogwood en local[^gl-clean].
- Les vérifications passent par le service AWS, qui dit ne pas conserver les appels d'outils, politiques et schémas envoyés et ne s'en servir que pour répondre à chaque vérification[^gl-data].
- Les politiques approuvées sont appliquées par AgentCore Gateway ou par [Strands Box](/stack/strands-box.md), le sandbox open source d'AWS[^gl-beri].
- Greenlight fonctionne aussi hors d'AWS, avec moins de garanties, par exemple depuis Claude[^gl-const].

# Limites de la preview

Pas de prix publié, sept régions, un agent par projet[^gl-beri2]. Le dossier `.greenlight` du projet contient des copies non masquées des appels d'outils de l'agent[^gl-data].

# Pertinence pour le projet

Couvre l'enforcement et sa boucle d'apprentissage : on délègue plutôt que de reconstruire ([ADR-009](/decisions/adr-009-deleguer-enforcement.md)). Ne produit ni hint ni `modify`, et sa boucle n'est pas auto-hébergeable ([auto-hébergement](/architecture/auto-hebergement.md)). Positionnement : [fiche dédiée](/vision/positionnement.md).

[^gl-page]: AWS Greenlight
[^gl-tns]: The New Stack
[^gl-infoq]: InfoQ
[^gl-beri2]: Beri
[^gl-data]: Documentation Greenlight
[^gl-clean]: Documentation Greenlight
[^gl-beri]: Beri
[^gl-const]: Constellation Research
