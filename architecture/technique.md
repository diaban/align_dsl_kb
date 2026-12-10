---
type: Architecture
title: Architecture technique (hexagonale)
description: 'Découpage hexagonal : cœur pur, ports entrants et sortants, un adaptateur par hôte d''agent, SDK custom et proxy compatible OpenAI.'
tags:
- architecture
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
---

# Le cœur (domaine pur, sans I/O)

- Modèle d'événements canonique (`ToolCallRequested`, `ToolCallCompleted`, `ModelCallFinished`, `SessionIdle`…), avec correspondances vers AG-UI et OTel.
- Moteur de règles : parseur DSL, évaluation, historique de session.
- [Décisions](/glossaire/decision.md) et [cycle de vie des règles](/glossaire/cycle-de-vie.md).

# Ports

- **Entrants** : `evaluate(event) → Decision` (synchrone, chemin critique), `observe(event)` (asynchrone), `RuleAdmin` (`learn`, `investigate`, `revise`, `approve`, `replay`).
- **Sortants** : `RuleRepository` (git), `TraceStore`, `LLM` (boucle d'apprentissage uniquement), `AgentRunner` et `Simulator` (évals, synthétique), `Approval` (PR, Slack).

# Adaptateurs entrants

Natifs (hooks Claude Code, plugin opencode, middleware de frameworks), SDK custom pour un agent perso, proxy compatible OpenAI (universel, via `base_url`), proxy MCP. Leurs capacités : [matrice](/architecture/adaptateurs.md). Briques candidates pour chaque port : [carte des dépendances](/architecture/dependances.md).

# Principes

- **Capacités déclarées** : chaque adaptateur annonce ce qu'il sait faire ; la validation signale une règle inapplicable sur l'adaptateur déployé.
- **Règles portables** : elles visent des [capacités canoniques](/glossaire/capacite-canonique.md).
- **Aucun LLM sur le chemin critique** ([ADR-002](/decisions/adr-002-pas-de-llm-chemin-critique.md)) ; comportement en cas d'indisponibilité (laisser passer ou bloquer) choisi par règle.
- **Déploiement** : bibliothèque embarquée ou sidecar partagé ; configuration par profil d'agent en YAML.

```mermaid
flowchart LR
    subgraph client ["Agents hôtes"]
        claudeCode["Claude Code"]
        opencodeHost["opencode"]
        frameworks["LangChain / ADK / Agents SDK"]
        customAgent["Agent perso"]
        anyAgent["Agent OpenAI-compatible"]
        operator["Opérateur (CLI, slash)"]
    end
    subgraph gateway ["Adaptateurs entrants"]
        nativeAdapter["Adaptateurs natifs"]
        sdkAdapter["SDK custom"]
        openaiProxy["Proxy OpenAI-compatible"]
        adminApi["API admin"]
    end
    subgraph service ["Cœur hexagonal"]
        normalizer["Normaliseur et capacités"]
        engine["Moteur de règles"]
        modelRelay["Relais modèle"]
        lifecycle["Cycle de vie des règles"]
        learning["Boucle d'apprentissage"]
        evalRunner["Replay et évals"]
        traceWriter["Collecteur de traces"]
    end
    subgraph datastore ["Ports sortants : stockage"]
        ruleRepo["Dépôt de règles (git)"]
        traceStore["Trace store (OTel)"]
        alignSet["Sets d'alignement"]
    end
    subgraph external ["Ports sortants : externes"]
        llmProviders["Providers LLM"]
        approval["Approbation"]
    end
    subgraph async ["Asynchrone"]
        eventBus["Bus d'événements"]
    end
    claudeCode -->|"Hooks HTTP"| nativeAdapter
    opencodeHost -->|"Plugin TS"| nativeAdapter
    frameworks -->|"Middleware"| nativeAdapter
    customAgent -->|"SDK"| sdkAdapter
    anyAgent -->|"base_url"| openaiProxy
    operator -->|"learn / investigate"| adminApi
    nativeAdapter -->|"Événements"| normalizer
    sdkAdapter -->|"Événements"| normalizer
    openaiProxy -->|"Requêtes et réponses"| normalizer
    adminApi -->|"Commandes"| lifecycle
    normalizer <-->|"evaluate / décision"| engine
    normalizer -->|"Relaie"| modelRelay
    lifecycle -->|"Lance"| learning
    learning -->|"Valide"| evalRunner
    engine -->|"Lit règles actives"| ruleRepo
    lifecycle -->|"Écrit brouillons"| ruleRepo
    evalRunner -->|"Rejoue traces"| traceStore
    evalRunner -->|"Lit et enrichit"| alignSet
    traceWriter -->|"Écrit"| traceStore
    normalizer -.->|"Publie"| eventBus
    eventBus -.->|"Consomme"| traceWriter
    eventBus -.->|"Signaux d'échec"| learning
    modelRelay -.->|"Providers: inférence"| llmProviders
    learning -.->|"LLM: diagnostic et synthèse"| llmProviders
    lifecycle -.->|"GitHub: PR"| approval
```

# Mises à jour prévues

- Port sortant **backend de politiques** auquel le moteur délègue l'enforcement : Dogwood Local Engine en auto-hébergé, Greenlight ou AgentCore sur AWS ([ADR-009](/decisions/adr-009-deleguer-enforcement.md)) ; le même moteur sert de détecteur pour le steering via des politiques consultatives ([ADR-010](/decisions/adr-010-extension-hint-dogwood.md)). Port **backend d'optimisation** (GEPA ou ACE) pour les hints ([ADR-005](/decisions/adr-005-reutiliser-backends-existants.md)).
- Port **simulateur** (utilisateur simulé, environnements simulés) pour le synthétique.
- Composant **mesure et holdout** qui répartit le trafic et nourrit l'élagage.
- Adaptateur **proxy MCP**.
- Protections : dépôt de règles hors de portée de l'agent, sandbox au niveau du système ([Q4](/questions/q4-fuite-capacites.md)).
