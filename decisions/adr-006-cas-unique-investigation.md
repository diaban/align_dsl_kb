---
type: Decision
title: ADR-006 — Un cas unique déclenche une investigation
description: 'Un cas isolé n''est ni écarté ni simplement laissé en shadow : il déclenche un diagnostic et une génération de données synthétiques adaptée à l''agent.'
tags:
- décision
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
x-align-decision-status: accepted
x-align-origin: conversation de conception, 8-9 décembre 2026
---

# Contexte

Une seule interaction peut révéler un problème de fond ([H5](/vision/h5-cas-unique.md)).

# Décision

Commande `/investigate` et pipeline dédié : diagnostic, synthétique ancré dans l'agent, mesure de référence, choix du remède, capitalisation dans le set d'alignement et la bibliothèque de modes d'échec.

# Alternatives écartées

Ignorer les cas uniques, ou les traiter par un shadow prolongé.

# Conséquences

Coût de génération et d'exécution ; pièges du synthétique à maîtriser ([boucle](/architecture/boucle-apprentissage.md#investigation)).
