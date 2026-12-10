---
type: Experiment
title: EXP-002 — Le DLE comme détecteur de situations pour le steering
description: Vérifier que le Dogwood Local Engine peut servir de détecteur pour des règles de steering écrites comme politiques consultatives.
tags:
- expérience
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
x-align-experiment-status: planned
x-align-hypotheses:
- /vision/h1-hints-contextuels.md
---

# Décision testée

[ADR-010](/decisions/adr-010-extension-hint-dogwood.md) : steering compilé vers Dogwood pur, sans fork.

# Protocole

1. Écrire cinq règles de steering comme politiques Dogwood consultatives, dont l'anti-boucle d'[EXP-001](/experiences/exp-001-hint-anti-boucle.md).
2. Les faire évaluer par le DLE sur des traces rejouées.
3. Vérifier :
   - **Politique déterminante** : le verdict indique-t-il quelle politique s'est déclenchée ? Indispensable pour savoir quel hint injecter.
   - **Annotations** : les annotations (`@id`, `@hint`) sont-elles conservées par le parseur et accessibles au moteur ?
   - **Événements hors outils** : `SessionIdle`, message de l'utilisateur, sortie du modèle peuvent-ils être modélisés comme pseudo-actions ?
   - **Latence** : temps d'évaluation par requête selon la taille des fenêtres temporelles.

# Critère de succès

Les trois premières vérifications passent, et la latence reste compatible avec le chemin critique. Sinon, envisager le fork minimal.

# Résultats

Non démarrée.
