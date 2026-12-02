Ton analyse révèle un problème d’intégration important : les flags de démarrage ne suffisent pas et le Dispatcher Identity ne compose pas automatiquement les services de chaînage.

Analyse et corrige ce problème.

Je veux que le fonctionnement normal du LMC permette le chaînage automatique Project → Identity → Budget, sans harness, injection manuelle de services ou intervention spécifique à une qualification.

Vérifie les entrypoints, la composition des dépendances, les Workers, les Dispatchers et leur configuration de démarrage.

Préserve notre méthode habituelle de lancement du LMC et toutes nos garanties existantes.

Teste réellement tout ce qui peut l’être sans Temporal distant. Conserve l’opération PENDING actuelle sans la modifier ni la consommer.

Travaille dans une étape isolée, documente les corrections et actualise la mémoire projet.

Aucune modification d’infrastructure, aucun déploiement, aucune mutation Orq et aucun nouveau chantier fonctionnel.