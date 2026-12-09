---
type: Failure Mode
title: Conclusion sans vérification
description: L'agent annonce la tâche terminée sans avoir vérifié le résultat (tests, relecture, résultat d'outil partiel).
tags:
- mode d'échec
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
---

- **Détection** : fin de tâche sans événement de vérification attendu (par exemple, aucun lancement de tests après une modification de code).
- **Remèdes candidats** : vérification au moment de la fin de tâche, avec relance motivée ; hint en amont.
- **Piège** : loi de Goodhart, l'agent peut lancer des vérifications triviales.
