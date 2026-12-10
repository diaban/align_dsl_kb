---
type: Stack Component
title: Dogwood — langage de politiques temporelles
description: Langage open source d'AWS qui étend Cedar avec des conditions sur l'historique de la session ; candidat pour exprimer nos règles d'enforcement et, étendu, nos règles de steering.
tags:
- stack
status: draft
generated:
  by: claude/opus-5.5
  at: '2026-12-10T19:45:00+01:00'
sources:
- id: dw-blog
  resource: https://aws.amazon.com/blogs/opensource/introducing-dogwood-runtime-verification-for-ai-agents/
  title: 'Introducing Dogwood: runtime verification for AI agents'
- id: dw-infoq
  resource: https://infoq.com/news/2026/08/aws-dogwood-agent-policy
  title: AWS Open-Sources Dogwood (InfoQ)
- id: dw-tns
  resource: https://thenewstack.io/aws-dogwood-agent-policies/
  title: AWS's Dogwood (The New Stack)
- id: dw-news
  resource: https://aws-news.com/article/2026-08-06-introducing-dogwood-runtime-verification-for-ai-agents
  title: Introducing Dogwood (résumé AWS News)
- id: dw-nx
  resource: https://www.nxcode.io/hu/resources/news/dogwood-agent-tool-policy-runtime-verification-2026
  title: Dogwood Remembers What an AI Agent Did (NxCode)
- id: dw-techstrong
  resource: https://techstrong.ai/articles/aws-open-sources-dogwood-language-for-programmatically-governing-ai-agents/
  title: AWS Open Sources Dogwood (Techstrong)
- id: ac-nl
  resource: https://aws.amazon.com/blogs/machine-learning/authoring-dogwood-policies-from-natural-language-in-amazon-bedrock-agentcore/
  title: Authoring Dogwood policies from natural language in AgentCore
- id: dw-neura
  resource: https://www.neura.market/news/aws-open-sources-dogwood-policy-language-agent-tool-calls
  title: AWS Open-Sources Dogwood (Neura)
- id: dw-sharp
  resource: https://www.nuget.org/packages/DogwoodSharp/
  title: DogwoodSharp
x-align-port: backend de politiques (langage)
x-align-dependency-status: candidate
---

# Ce que c'est

- Publié le 6 août 2026 sous licence Apache 2.0, avec un parseur, un validateur et un interpréteur de référence[^dw-blog].
- Sur-ensemble de Cedar : toute politique Cedar valide est une politique Dogwood valide, le refus par défaut est conservé et `forbid` l'emporte toujours sur `permit`[^dw-infoq].
- Les conditions temporelles examinent les requêtes et réponses d'outils précédentes, et le temps écoulé depuis[^dw-tns]. Le langage s'appuie sur la logique temporelle du premier ordre métrique (MFOTL)[^dw-news] et propose des opérateurs comme `formerly`, `once` et des agrégations sur fenêtre[^dw-nx].
- Des « fournisseurs d'information » permettent de définir de petites fonctions isolées qui calculent un fait lisible par une politique[^dw-techstrong].
- Le langage est utilisable dans AgentCore Policy, qui sait générer des politiques Dogwood à partir de texte en langage naturel[^ac-nl].

# Limites

- L'interpréteur de référence sert à explorer et tester le langage, pas à faire de l'autorisation en production[^dw-infoq].
- AWS n'accepte pas encore de contributions ; il prévoit de recueillir des retours avant d'ouvrir les contributions[^dw-neura].
- Une implémentation .NET indépendante existe, ce qui montre que la spécification est réimplémentable[^dw-sharp].

# Rôle dans l'architecture

Langage de référence pour l'enforcement ([ADR-009](/decisions/adr-009-deleguer-enforcement.md)) et base de notre extension de steering ([ADR-010](/decisions/adr-010-extension-hint-dogwood.md)). Validation et replay hors ligne avec la CLI et l'interpréteur ; exécution avec le [Dogwood Local Engine](/stack/dogwood-local-engine.md).

[^dw-blog]: Blog open source AWS
[^dw-infoq]: InfoQ
[^dw-tns]: The New Stack
[^dw-news]: AWS News
[^dw-nx]: NxCode
[^dw-techstrong]: Techstrong
[^ac-nl]: Blog machine learning AWS
[^dw-neura]: Neura
[^dw-sharp]: NuGet
