# Align DSL — knowledge base

Base de connaissances du projet **Align DSL** : une couche de contrôle d'agents indépendante du harness (Claude Code, opencode, frameworks, agent perso, API compatible OpenAI) qui transforme les événements du runtime en décisions (`allow`, `deny`, `modify`, `inject_hint`) et fait évoluer ses règles à partir des traces.

Le dépôt est un bundle [Open Knowledge Format (OKF)](https://github.com/open-knowledge-format/open-knowledge-format) v0.3 : des fichiers markdown avec un en-tête YAML, lisibles par les humains comme par les agents, versionnés avec git. Ce README n'a pas de champ `type`, il est donc ignoré par les outils OKF.

## Par où commencer

1. [`index.md`](index.md) — la carte du bundle
2. [`vision/vision.md`](vision/vision.md) — le problème et la proposition
3. [`questions/index.md`](questions/index.md) — ce qui reste à trancher

## Conventions (résumé)

- La vision est écrite en **hypothèses** ; une expérience les confirme ou les invalide.
- Les **décisions** sont des ADR : on ne réécrit jamais une ADR acceptée, on la remplace (`status: deprecated` + `superseded_by`).
- Chaque concept porte un `status` (`draft`, `stable`, `deprecated`) ; tout commence en `draft`.
- `generated` dit qui a écrit, `verified` qui a validé. Seule une personne (`human:<id>`) donne le niveau « relu par un humain ». Toute réécriture significative met à jour `generated.at` et rend les validations antérieures historiques.
- Les champs propres au projet sont préfixés `x-align-`.
- Chaque modification notable ajoute une entrée en tête de [`log.md`](log.md).

Les règles détaillées pour les agents qui éditent ce dépôt sont dans [`AGENTS.md`](AGENTS.md).

## Outillage

- Spécification et skills `okf-generate` / `okf-consume` : https://github.com/open-knowledge-format/open-knowledge-format
- CLI Rust `okf` (validate, lint, graph, diff) : https://docs.rs/crate/okf
- Schémas FigJam : https://www.figma.com/board/R0BmCtSEYgwW6vH0wFiuXd
