L’objectif est de rendre l’intégration Jira dans Engineering Companion fiable, robuste et fonctionnelle une bonne fois pour toutes, sans surengineering ni régression GitLab.

Poursuis directement les implémentations locales en capitalisant sur le travail déjà réalisé.

CI/CD :
Annule uniquement tes modifications relatives à la CI/CD et restaure sa configuration initiale, sans annuler le travail des collègues. Nous ne touchons pas à la CI/CD. Tous les tests seront exécutés localement.

MCP :

* Conserve les améliorations pertinentes déjà réalisées : gestion des erreurs par instance, rétrocompatibilité, tools détaillés, concurrence bornée, timeouts, pagination, observabilité et tests.
* Challenge les changements introduisant des risques ou une complexité inutile, notamment sur les composants partagés avec GitLab.
* Vérifie l’ensemble des tools Jira et corrige les problèmes fonctionnels identifiés : résultats incomplets, erreurs silencieuses, pagination, paramètres, performances et interprétation des réponses.

Connecteurs :

* Reprends le diagnostic déjà réalisé sur les pseudo-PAT et la synchronisation automatique LMC/EC.
* Implémente la correction minimale et durable nécessaire pour empêcher la génération et l’utilisation de faux PAT, tout en préservant les véritables credentials et les comportements légitimes.
* Si une modification ciblée d’EC UI est nécessaire, réalise-la localement.
* Ne modifie pas les données Vault existantes. Si une protection fiable côté MCP permet de traiter les documents historiques sans migration, privilégie cette approche.
* Ne réintroduis pas le Project ID et ne refonds pas l’architecture des connecteurs.

Qualification :

* Répare et exécute les tests locaux nécessaires.
* Utilise des mocks représentatifs de Vault, Jira et GitLab pour reproduire les cas nominaux et les erreurs.
* Vérifie les contrats MCP et la sérialisation réelle des réponses.
* Vérifie les résultats partiels, les échecs complets, la pagination, les connecteurs invalides et les non-régressions GitLab.
* Identifie les éventuelles adaptations nécessaires du Jira Specialist Orq et prépare les instructions correspondantes, sans modifier Orq.

Tu es autorisé à implémenter, corriger et tester localement. Privilégie les solutions simples et éprouvées. Ne bloque pas les développements locaux sur l’impossibilité de qualifier la préproduction.

À la fin, fournis un bilan des modifications, leur justification, les résultats des tests réellement exécutés, les éventuels blocages restants et les étapes nécessaires pour la qualification end-to-end.

Aucun changement CI/CD, aucun push, aucun déploiement, aucune modification Kubernetes, Vault ou Orq. Préserve les développements des collègues. Le provisioning LMC et l’isolation par Project ID restent hors périmètre.