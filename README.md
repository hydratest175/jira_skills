Voici mes arbitrages :

1. Binding credential : alias Vault partagé, opaque et réutilisable entre projets explicitement autorisés. Associer chaque alias aux endpoints fournisseur autorisés. Réutiliser les mécanismes Vault existants.
2. Rotation credential : privilégier une rotation opérateur manuelle dans Orq Studio si elle permet de conserver le refId. Vérifier cette faisabilité. Sinon, documenter la limitation et reporter le mécanisme de remplacement exceptionnel. Aucun remapping automatique pour l’instant.
3. Agents épinglés : conserver l’UPDATE natif des configurations Models. Notre stratégie de versions épinglées vise principalement la sélection du modèle et la continuité conversationnelle, pas nécessairement l’immutabilité absolue des configurations fournisseur. Reporter au chantier Agents la qualification de l’impact réel des UPDATE et les éventuelles restrictions sur les champs d’exécution.

Ne pas introduire maintenant de système de révisions immuables ou de remplacement automatique des modèles.

Clôture MOD-Q0 et passe à MOD-1 dans un nouveau workspace cumulatif isolé, conformément au plan validé.

Privilégie une implémentation simple, fidèle au Mock LMC et intégrée à notre architecture Parent/Child existante.

Effectue les tests ciblés nécessaires, sans nouvelle campagne exhaustive Project/Identity/Budget ni provisioning réel. Préserve ORCH-Q et actualise la documentation et la mémoire projet.

Ne commence pas les chantiers Prompts, Agents ou Connectors.