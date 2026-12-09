# Glossaire

- [Règle](/glossaire/regle.md) — Condition sur les événements du runtime, assortie d'une décision (allow, deny, modify, inject_hint), écrite dans le DSL et versionnée.
- [Hint](/glossaire/hint.md) — Message éphémère injecté dans le contexte de l'agent quand une situation se présente, pour l'orienter sans le contraindre.
- [Décision](/glossaire/decision.md) — Réponse du moteur de règles à un événement : allow, deny avec motif, modify avec un patch, ou inject_hint.
- [Adaptateur](/glossaire/adaptateur.md) — Composant qui relie un hôte d'agent (Claude Code, opencode, proxy, SDK) au cœur, en traduisant ses événements et en appliquant les décisions.
- [Capacité canonique](/glossaire/capacite-canonique.md) — Nom d'action indépendant de l'hôte (shell.exec, file.write…) sur lequel portent les règles, pour qu'un même pack tourne partout.
- [Cycle de vie d'une règle](/glossaire/cycle-de-vie.md) — Étapes d'une règle : brouillon, validation, shadow, canary, active, retirée.
- [Mode shadow](/glossaire/mode-shadow.md) — Règle évaluée et journalisée sans effet sur l'agent, pour mesurer ce qu'elle aurait fait avant de l'activer.
- [Holdout](/glossaire/holdout.md) — Part fixe des sessions (5 à 10 %) qui tourne sans hints, pour mesurer en continu le gain réel de la couche de règles.
- [Mode d'échec](/glossaire/mode-echec.md) — Description abstraite et réutilisable d'une manière dont un agent échoue, indépendante d'une interaction particulière.
- [Set d'alignement](/glossaire/set-alignement.md) — Jeu de scénarios propre à un agent (réels et synthétiques) qui sert de non-régression pour ses règles.
