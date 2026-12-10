---
type: Decision
title: ADR-010 — Étendre Dogwood avec un effet hint, compilé vers Dogwood pur
description: Les règles de steering s'écrivent dans un sur-ensemble de Dogwood (effet hint), compilé vers des politiques Dogwood pures ; un fork minimal sert de prototype pour une proposition à AWS.
tags:
- décision
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
x-align-decision-status: proposed
x-align-origin: conversation du 10 décembre 2026
---

# Contexte

Dogwood est un sur-ensemble de Cedar ; on peut appliquer le même principe pour ajouter le steering. La licence Apache 2.0 autorise modification et redistribution, à condition de conserver la licence et les mentions ; elle ne donne aucun droit sur la marque (une version modifiée ne peut pas s'appeler « Dogwood »). Point à faire vérifier par un juriste en cas d'usage commercial. AWS n'accepte pas encore de contributions mais sollicite des retours sur le langage ([Dogwood](/stack/dogwood.md)).

# Décision

1. **Syntaxe** : un effet `hint` (puis `modify`) dont la condition reprend la grammaire Dogwood sans modification :

   ```
   @id("anti-boucle")
   hint("Tu répètes le même appel. Change d'approche ou demande à l'utilisateur.")
   when temporal { /* condition temporelle Dogwood */ };
   ```

2. **Compilation** : les règles d'enforcement sortent en Dogwood pur (DLE, Greenlight, AgentCore) ; les règles de steering deviennent des politiques consultatives évaluées par le même moteur, dont le déclenchement est traduit en hint par notre couche.
3. **Sémantique de non-interférence** : retirer tous les hints ne change aucun verdict. L'analyse formelle de l'enforcement reste valable. La combinaison des hints (simultanéité, ordre, durée de vie, fréquence) est définie par notre couche.
4. **Fork minimal comme prototype** si la compilation atteint ses limites (validé par [EXP-002](/experiences/exp-002-dle-steering.md)) ; proposition du design à AWS sous forme de discussion, appuyée sur les résultats mesurés ([Q9](/questions/q9-proposition-amont.md)).
5. **Migration** : si AWS adopte une autre syntaxe, notre compilateur traduit les règles existantes.

# Alternatives écartées

- DSL entièrement maison.
- Fork complet de la grammaire et du moteur dès le départ : divergence avec l'amont, perte de compatibilité avec l'outillage AWS, moteur à maintenir.

# Conséquences

- Un seul langage pour écrire toutes les règles ; les packs d'enforcement restent portables.
- Dépendance au rythme d'évolution de Dogwood ; rebase à prévoir en cas de fork.
