# Journal

## 2026-12-10

**Update** Recentrage et auto-hébergement. Nouvelles fiches stack : langage Dogwood, Dogwood Local Engine, Strands Box. Fiche Greenlight réécrite (ce qui tourne en local, ce qui dépend d'AWS, application possible par Strands Box, boucle relancée à la main) ; AgentCore Policy corrigé (prise en charge de Dogwood depuis août). Nouvelles fiches de veille : recherche sur l'apprentissage de garde-fous (AgentGuard, AgentGuardian, Sapien, LeanGuard, ActPlane) et mcp-guard. Nouveaux concepts : auto-hébergement, positionnement, ADR-009 (déléguer l'enforcement, cœur sur le steering), ADR-010 (effet hint compilé vers Dogwood pur, non-interférence, fork minimal comme prototype), EXP-002, Q8 (preuves formelles en auto-hébergé), Q9 (proposition amont). Mises à jour : H1 (premier indice LeanGuard), Q1, Q4, ADR-005, vision, boucle d'apprentissage (deux voies de validation, équivalents), architecture technique, carte des dépendances, Cedar, LiteLLM et GEPA (auto-hébergement).

## 2026-12-09

**Update** Ajout de la stack et des dépendances : dossier `stack/` (Claude Agent SDK, middleware LangChain v1, Google ADK, OpenAI Agents SDK, Microsoft Agent Framework, LiteLLM, MCP, Cedar, OpenInference, Terminal-Bench, τ-bench, mini-swe-agent), carte des dépendances par port (`architecture/dependances.md`), matrice des adaptateurs étendue. Veille : nouvelles fiches AG-UI, OpenTelemetry GenAI, AgentCore Policy, oh-my-opencode et recherche sur les politiques pour agents ; `standards-evenements` déprécié au profit d'AG-UI et d'OTel GenAI. Nouveaux champs `x-align-port` et `x-align-dependency-status`.

**Creation** Création du bundle à partir des échanges de conception du 8 et 9 décembre 2026 : vision en hypothèses, glossaire, architecture fonctionnelle et technique (avec mises à jour prévues), boucle d'apprentissage, mesure, matrice des adaptateurs, ADR-001 à ADR-008, expérience EXP-001, questions ouvertes Q1 à Q7, veille sourcée et trois premiers modes d'échec. Tous les concepts sont en `draft` et non vérifiés : aucune relecture humaine n'est encore enregistrée.
