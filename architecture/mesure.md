---
type: Architecture
title: Mesure de l'efficacité
description: Métriques et dispositifs pour savoir si une règle, et la couche entière, améliore réellement l'agent.
tags:
- architecture
- mesure
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
---

# Par règle

- **Précision** : part des déclenchements justifiés, sur échantillon.
- **Adhésion** (hints) : l'agent fait-il l'action suggérée dans les N étapes suivantes ?
- **Gain** : sessions où la règle se serait déclenchée en [shadow](/glossaire/mode-shadow.md) vs sessions où elle agit.
- **Récidive** : le mode d'échec visé revient-il après activation ?
- **Coût** : tokens ajoutés, latence.

Une règle jamais déclenchée ou sans effet est retirée à l'élagage.

# Hors ligne

Suite d'évals construite à partir des traces ; chaque règle y ajoute ses cas de test (non-régression qui grossit avec le temps). A/B avec et sans la couche, plusieurs runs par configuration.

# En production

[Holdout](/glossaire/holdout.md) permanent de 5 à 10 % des sessions sans hints. Limite : puissance statistique faible avec peu de trafic ([Q2](/questions/q2-mesure-faible-trafic.md)).

# Métriques par type d'agent

- **Code** : tests qui passent, corrections de l'utilisateur par session, code annulé ou réécrit juste après, coût et étapes par tâche.
- **Conversationnel** : taux de résolution, escalades, reformulations, abandons.
- **Commun** : taux de `deny` (dérive de l'agent ou règle trop stricte).

Attention à la loi de Goodhart : un hint « lance les tests » peut produire des tests triviaux.
