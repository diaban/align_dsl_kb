---
type: Architecture
title: 'Auto-hébergement : ce qui tourne sans cloud'
description: Pour chaque brique candidate, ce qui s'auto-héberge, ce qui dépend d'un service géré, et comment recomposer la boucle d'apprentissage sans cloud.
tags:
- architecture
- auto-hébergement
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
---

# Par brique

| Brique | Auto-hébergeable ? | Détail |
|---|---|---|
| [Greenlight](/veille/greenlight-dogwood.md) | partiellement | Plugin et pages en local, vérifications par le service AWS, application par AgentCore Gateway (cloud) ou Strands Box |
| [AgentCore Policy](/veille/agentcore-policy.md) | non | Service géré AWS |
| [Dogwood](/stack/dogwood.md) (langage, CLI, interpréteur) | oui | Apache 2.0 ; interpréteur réservé à l'exploration et aux tests |
| [Dogwood Local Engine](/stack/dogwood-local-engine.md) | oui | Apache 2.0, Rust ; pas présenté comme prêt pour la production |
| [Strands Box](/stack/strands-box.md) | oui (open source) | Détails de licence à vérifier |
| [Cedar](/stack/cedar.md) | oui | Apache 2.0, fonctionne hors ligne |
| [GEPA](/veille/gepa.md) | oui | Nécessite un LLM, local possible via LiteLLM |
| [LiteLLM](/stack/litellm.md) | oui | MIT ; offre Enterprise commerciale à côté |
| [mcp-guard](/veille/mcp-guard.md) | oui | Limité à la sécurité |

# La boucle d'apprentissage sans cloud

Aucun équivalent clé en main de la boucle de Greenlight n'existe en open source. On la recompose :

| Étape | Brique |
|---|---|
| Rédaction des règles | n'importe quel LLM (local ou API) avec le schéma d'outils et les traces |
| Validation et replay | CLI Dogwood et interpréteur de référence |
| Shadow et runtime | Dogwood Local Engine |
| Optimisation des hints | GEPA |
| Isolation système | Strands Box ou sandbox équivalent |
| Preuves formelles | trou : analyse symbolique Cedar pour les règles sans historique, rien d'identifié pour le temporel ([Q8](/questions/q8-preuves-auto-hebergees.md)) |

# Conséquence

En auto-hébergé, la boucle a deux voies ([boucle d'apprentissage](/architecture/boucle-apprentissage.md#deux-voies-de-validation)) : enforcement validé par replay, sans preuve ; steering validé par évals et holdout.
