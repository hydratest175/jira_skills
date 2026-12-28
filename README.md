Commence par analyser en profondeur le repository LEA_Workspace/lcc-orq-provisioning-final-reliability afin de comprendre l’architecture actuelle et l’ensemble de l’intégration LMC–ORQ.

Mets en pause le déprovisioning. Nous allons d’abord simplifier l’existant.

1. Supprimer les budgets individuels

Le Project Manager doit uniquement pouvoir définir un budget au niveau du projet.

Supprime cette fonctionnalité de bout en bout ainsi que toute logique devenue inutile. Conserve les Identities pour le monitoring et le suivi de la consommation individuelle.

2. LMC comme unique source de vérité

Il ne sera désormais plus possible de créer un projet directement depuis ORQ.

Le fonctionnement cible est le suivant :

* À la création d’un projet LMC, vérifier son unicité uniquement dans PostgreSQL en réutilisant les mécanismes existants.
* Lors d’un Apply ou d’un Retry, vérifier si le projet correspondant existe dans ORQ. S’il existe, le réutiliser et poursuivre le provisioning. Sinon, le créer.
* Supprimer les vérifications et mécanismes devenus redondants.

Le même workflow doit gérer l’Apply et le Retry tout en garantissant l’idempotence.

3. Audit complet du surengineering

Analyse exhaustivement l’intégration LMC–ORQ en tenant compte des nouvelles décisions métier.

Nous avons notamment créé environ 35 tables PostgreSQL, ce qui mérite d’être challengé. Ne limite cependant pas ton analyse à la base de données.

Identifie tout ce qui pourrait être supprimé, fusionné ou simplifié : tables, services, abstractions, workflows Temporal, appels API, logique métier, frontend, configurations, code mort, etc.

Remets en question les choix architecturaux existants. Privilégie la réutilisation de l’existant et les solutions les plus simples répondant aux besoins réels.

Pour chaque proposition, présente l’existant, le problème identifié, la simplification proposée, ses bénéfices et ses risques.

Fournis également un inventaire exhaustif des tables introduites par l’intégration ORQ et challenge la nécessité de chacune.

Consignes d’exécution

Implémente uniquement le point 1.

Pour les points 2 et 3, réalise l’analyse et propose un plan de refactoring priorisé. Attends ma validation avant toute implémentation.

L’objectif est de réduire significativement la complexité de l’intégration sans compromettre sa fiabilité, sa sécurité ni son idempotence.

Ne commence pas le déprovisioning.