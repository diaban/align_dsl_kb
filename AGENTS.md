# Règles pour les agents qui éditent ce dépôt

Ce dépôt est un bundle OKF v0.3. Ce fichier n'a pas de champ `type` : il n'est pas un concept.

1. **Chaque concept** a un en-tête YAML avec un `type` non vide, plus `title`, `description` (une phrase) et `status`.
2. **Nouveau contenu = `status: draft`.** Ne passe jamais un concept en `stable` sans demande explicite d'une personne.
3. **N'ajoute jamais d'entrée `verified` avec un acteur `human:`.** Seule la personne concernée l'ajoute, ou te demande explicitement de l'enregistrer en confirmant elle-même sa relecture.
4. **Renseigne `generated`** (`by: <outil>/<version>`, `at: <RFC 3339>`) quand tu crées ou réécris de façon significative un concept. Cela rend les validations précédentes historiques : c'est voulu.
5. **Ne supprime pas, déprécie.** `status: deprecated` + `superseded_by: <chemin>`. Pour un renommage, laisse un court concept déprécié à l'ancien chemin.
6. **ADR acceptées : immuables.** Pour changer une décision, crée une nouvelle ADR et déprécie l'ancienne.
7. **Champs propres au projet : préfixe `x-align-`.** Conserve tous les champs que tu ne comprends pas.
8. **Liens internes absolus depuis la racine** (`/architecture/technique.md`).
9. **Affirmations externes sourcées** : renseigne `sources` (avec `id`) et cite par note de bas de page `[^id]`. Paraphrase, ne recopie pas.
10. **Journalise** chaque modification notable en tête de `log.md` (titre `YYYY-MM-DD`, plus récent en premier) et mets à jour l'`index.md` du dossier concerné.

## Champs `x-align-` utilisés

| Champ | Valeurs | Usage |
|---|---|---|
| `x-align-confidence` | `low`, `medium`, `high` | Confiance dans une hypothèse ou une décision |
| `x-align-decision-status` | `proposed`, `accepted`, `superseded` | Statut d'une ADR |
| `x-align-hypotheses` | liste de chemins | Hypothèses concernées |
| `x-align-experiment-status` | `planned`, `running`, `done` | Avancement d'une expérience |
| `x-align-next-step` | texte | Prochaine action pour lever une question |
| `x-align-origin` | texte | D'où vient l'information (conversation, expérience…) |
| `x-align-port` | texte | Port de l'architecture servi par une brique de la stack |
| `x-align-dependency-status` | `candidate`, `evaluating`, `adopted`, `rejected` | Statut d'une dépendance potentielle |
