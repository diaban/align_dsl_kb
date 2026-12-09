---
type: Architecture
title: Architecture fonctionnelle
description: 'Vue fonctionnelle du système : runtime de l''agent, couche de contrôle hors agent et boucle d''amélioration par les traces.'
tags:
- architecture
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-09T18:10:00+01:00'
---

# Vue d'ensemble

Trois zones (schéma FigJam : https://www.figma.com/board/R0BmCtSEYgwW6vH0wFiuXd).

- **Runtime agent** : le context builder assemble un contexte minimal (instructions et skills chargés à la demande) et y ajoute résultats d'outils, refus motivés et hints.
- **Couche de contrôle, hors de portée de l'agent** : bus d'événements (vocabulaire AG-UI / OTel), [moteur de règles](/glossaire/regle.md), [décision](/glossaire/decision.md), injecteur de [hints](/glossaire/hint.md).
- **Boucle d'amélioration** : traces → évals et analyse d'erreurs → propositions → revue humaine avec replay → dépôt de règles.

```mermaid
flowchart LR
    user[/"Utilisateur"/]
    knowledge[("Instructions, skills, règles scopées")]
    subgraph runtime ["Runtime agent"]
        ctx["Context builder"]
        llm["LLM"]
        tools["Exécution des outils"]
    end
    subgraph control ["Couche de contrôle (hors agent)"]
        bus(("Bus d'événements"))
        engine["Moteur de règles DSL"]
        pep{"Autorisé ?"}
        hint["Injecteur de hints"]
    end
    subgraph improve ["Boucle d'amélioration"]
        traces[("Traces")]
        evals["Évals et analyse d'erreurs"]
        propose["Propositions de règles"]
        review[/"Revue humaine et replay"\]
        rules[("Dépôt de règles")]
    end
    user --> ctx
    knowledge -->|"Charge à la demande"| ctx
    ctx --> llm
    llm -->|"Appel d'outil"| bus
    bus --> engine
    rules --> engine
    engine --> pep
    pep -->|"allow / modify"| tools
    pep -->|"deny + motif"| ctx
    tools -->|"Résultat"| ctx
    tools -.->|"Événements"| bus
    engine -->|"inject_hint"| hint
    hint -->|"Message éphémère"| ctx
    bus -.->|"Enregistre"| traces
    traces --> evals
    evals --> propose
    propose --> review
    review -->|"Approuve"| rules
```

# Mises à jour prévues

Le schéma date d'avant une partie des décisions. À intégrer, en scindant probablement en deux schémas (runtime / boucle d'apprentissage) :

- les déclencheurs de la boucle : signaux continus, seuil de volume, événements, commandes (`/learn`, `/investigate`, `/flag`) → file d'échecs ;
- la branche d'investigation et le choix du remède (règle, correction d'outil, contexte, données d'entraînement) ;
- le cycle de vie complet et le raccourci `hotfix` ;
- la séparation proposer / approuver ([ADR-003](/decisions/adr-003-separer-proposer-approuver.md)) ;
- la mesure (holdout, stats par règle) et l'élagage ;
- les stockages : sets d'alignement et bibliothèque de modes d'échec.
