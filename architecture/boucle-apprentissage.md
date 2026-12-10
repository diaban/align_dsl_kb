---
type: Architecture
title: Boucle d'apprentissage des règles
description: Comment et à quel rythme les règles sont proposées, validées, activées, révisées et retirées, y compris l'investigation des cas uniques.
tags:
- architecture
- apprentissage
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
---

# Déclencheurs

| Déclencheur | Rythme | Effet |
|---|---|---|
| Signaux d'échec dans les traces (tâche ratée, boucle, `deny` répétés, correction de l'utilisateur, régression en éval) | continu | alimente la file d'échecs, ne crée aucune règle |
| Seuil de volume (~30 à 50 nouveaux échecs) | au volume | lance un cycle de propositions |
| Revue humaine des propositions | hebdomadaire | plafond pratique |
| Événements : nouvel outil ou serveur MCP, changement de modèle, politique métier modifiée, incident | sur événement | cycle ciblé |
| Élagage : règles jamais déclenchées, sans effet ou trop coûteuses en contexte | mensuel | retrait |
| Commandes opérateur | à la demande | voir plus bas |

En début de projet, un cycle quotidien se justifie ; le rythme ralentit quand les échecs récurrents sont couverts.

# Pipeline

1. **Collecte** des échecs marqués.
2. **Regroupement** par cause (un LLM classe, sur le modèle de l'analyse d'erreurs manuelle) ; on ne traite que les groupes récurrents, sauf investigation.
3. **Proposition** : brouillon en DSL et cas de test tirés des traces (à attraper / à laisser passer).
4. **Validation** : replay sur l'historique (faux positifs), détection des conflits, évals A/B sur plusieurs runs.
5. **Revue humaine** sous forme de PR dans le dépôt de règles ; l'approbation est le merge ([ADR-003](/decisions/adr-003-separer-proposer-approuver.md)).
6. **Déploiement progressif** : shadow, puis canary, puis actif.

Hints et blocages n'ont pas le même tempo : un hint peut suivre un cycle court (shadow quelques jours, canary) ; une règle de blocage exige replay complet et validation stricte. En cas d'incident de sécurité, `deny` manuel immédiat, reformalisé au cycle suivant.

# Commandes

- `/learn "<intention>"` : rédige une règle à partir de la session courante et de l'intention.
- `/investigate <session>` : lance une investigation (voir plus bas).
- `/rules mine [--since 7d]` : cycle de regroupement immédiat.
- `/rules revise <id>` : nouvelle version d'une règle à partir de ses faux positifs et faux négatifs, avec diff et replay comparé.
- `/rules audit` : élagage à la demande.
- `/rules hotfix "<condition>"` : seul raccourci, réservé aux urgences de sécurité.
- `/flag` (utilisateur) : marque un moment raté.

Tout le monde peut proposer ; seuls les opérateurs approuvent.

# Investigation

Un cas unique peut révéler un problème de fond ([H5](/vision/h5-cas-unique.md), [ADR-006](/decisions/adr-006-cas-unique-investigation.md)).

1. **Diagnostic** : hypothèse abstraite sur le [mode d'échec](/glossaire/mode-echec.md), en séparant traits de surface et facteurs causaux.
2. **Génération synthétique ancrée dans l'agent** : variations (formulation, persona, langue, état, difficulté), vrais schémas d'outils avec réponses simulées, simulateur d'utilisateur, cas contrastés où rien ne doit se déclencher.
3. **Mesure de référence** : plusieurs runs par scénario ; taux d'échec × gravité = priorité.
4. **Choix du remède** : correction d'outil, ajout de contexte, hint ou `deny`, ou données d'entraînement.
5. **Capitalisation** : la règle vise la famille de cas ; le jeu synthétique rejoint le [set d'alignement](/glossaire/set-alignement.md) ; le mode d'échec rejoint la [bibliothèque](/modes-echec/index.md).

Pièges : scénarios trop propres (ancrer sur de vraies traces, vérifier un échantillon à la main) ; biais circulaire (modèles différents pour générer et juger, labels humains) ; surapprentissage déplacé sur le synthétique (garder une partie de côté).

# Deux voies de validation

- **Enforcement** : délégué ([ADR-009](/decisions/adr-009-deleguer-enforcement.md)). Avec Greenlight, sa propre boucle prouve les propriétés. En auto-hébergé, rédaction par LLM puis validation par replay avec la CLI Dogwood, sans preuve formelle ([Q8](/questions/q8-preuves-auto-hebergees.md)).
- **Steering** : notre cœur. Un hint ne se prouve pas, il se mesure : évals sur plusieurs runs, shadow, holdout, récidive, élagage après changement de modèle.

# Équivalents existants

- [Greenlight](/veille/greenlight-dogwood.md) : boucle complète pour l'enforcement, non auto-hébergeable.
- [AgentGuard, AgentGuardian, Sapien, LeanGuard](/veille/recherche-apprentissage-garde-fous.md) : prototypes de recherche proches.
- [mcp-guard](/veille/mcp-guard.md) : boucle minimale observer → synthétiser → backtester, limitée à la sécurité.
- [GEPA](/veille/gepa.md) et [ACE](/veille/ace.md) : optimisation de contexte à partir des traces.

Recomposition sans cloud : [auto-hébergement](/architecture/auto-hebergement.md).
