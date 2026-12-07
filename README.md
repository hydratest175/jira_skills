Le plan corrigé du chantier Models est validé. Voici l’ensemble des décisions métier et architecturales retenues.

1. Configuration des modèles

* Aucun catalogue global de modèles.
* Reprendre le fonctionnement du Mock LMC : un onglet Models dans chaque projet, dans lequel le Project Manager renseigne manuellement les configurations des modèles.
* Réutiliser les champs et fonctionnalités du Mock autant que possible.
* Chaque configuration de modèle Orq est propre à un projet LMC, même lorsque plusieurs projets utilisent exactement le même LLM.
* Cette séparation est volontaire et répond à nos besoins de monitoring des coûts, tokens et requêtes par projet et par modèle.

2. Cycle de vie des modèles

Reprendre le fonctionnement natif d’Orq et du Mock :

* CREATE : nouvelle configuration de modèle.
* UPDATE : modification en place d’une configuration existante, en conservant son identifiant Orq et son mapping.
* REUSE : configuration inchangée, aucune mutation distante.
* Retrait : retirer le modèle des configurations autorisées dans le LMC, sans DELETE distant automatique pour préserver notamment l’historique du monitoring.

Privilégier systématiquement l’UPDATE natif via le contrat fournisseur correspondant à update_openai_like. Ne pas introduire de système de révisions immuables ou de remplacement systématique.

Identifier les éventuels champs non modifiables et l’impact des modifications sur les futures versions d’agents épinglées.

3. Credentials fournisseur

Analyser précisément le fonctionnement du Mock concernant la saisie, le stockage, le partage et la rotation des credentials.

Privilégier les mécanismes existants du LMC et de Vault. Ne pas inventer un nouveau système de gestion des secrets si ce n’est pas nécessaire.

Aucun secret ne doit être persisté dans PostgreSQL, Temporal ou les logs, ni être retourné par les API.

Les configurations de modèles sont distinctes par projet, mais cela n’impose pas de dupliquer les credentials fournisseur.

4. Autorisations et préférences utilisateur

* Tous les utilisateurs disposant effectivement de l’accès ENG_COMP/USE héritent des modèles autorisés dans leur projet.
* Aucun système supplémentaire d’autorisation individuelle par modèle.
* Préférence utilisateur contextualisée au projet et conservée séparément.
* Priorité future : modèle sélectionné dans le thread, préférence utilisateur, puis modèle par défaut du projet.
* Si une préférence devient invalide, la réinitialiser et proposer un modèle autorisé.
* Aucun fallback silencieux dans une conversation existante.
* Les restrictions devront être vérifiées côté backend Engineering Companion, indépendamment d’Orq Access Control.

Avant l’intégration des Agents, ne pas proposer de sélection de modèles qui n’aurait aucun effet réel sur l’exécution. Préserver le fonctionnement actuel d’Engineering Companion.

5. Architecture Temporal

Models devient le quatrième Child Workflow du Parent existant :

Project → Identity → Budget → Models.

* Réutiliser le Worker et la Task Queue Project.
* Aucun nouveau Worker, Dispatcher, chaînage externe ou bouton APPLY.
* Intégrer Models aux mécanismes existants de provisioning global et de commandes ciblées.
* Réutiliser les protections existantes : idempotence, mappings, autorisations, concurrence, UNKNOWN_OUTCOME, retry réseau borné et Repair lorsque pertinent.
* Ne pas reproduire la complexité excessive de notre ancienne architecture.

6. Prochaine étape : qualification fournisseur

Passe maintenant à MOD-Q0.

Réutilise le code du Mock, sa version du SDK et les preuves existantes pour qualifier le contrat réel Orq concernant les Models :

* LIST/GET/CREATE/UPDATE.
* Champs obligatoires, optionnels et modifiables.
* Structure réelle des requêtes et réponses HTTP.
* Conservation de l’identifiant après UPDATE.
* Comportement des credentials fournisseur.
* Attribution effective des métriques et coûts par configuration de modèle, en distinguant ce qui peut être vérifié maintenant de ce qui devra être qualifié lors du chantier Agents.

Nous voulons éviter de découvrir tardivement des incompatibilités entre le contrat supposé et les réponses réelles d’Orq, comme lors du chantier Budgets.

7. Méthode de travail

Conserve le découpage compact :

* MOD-Q0 : qualification fournisseur et derniers arbitrages.
* MOD-1 : tranche verticale intégrée (persistance, API, gateway, Temporal, UI et autorisations).
* MOD-Q : qualification intégrée réelle.

Préserve la baseline ORCH-Q et les workspaces précédents. Travaille dans un nouveau workspace isolé.

Sois autonome et sollicite-moi uniquement pour les véritables décisions métier, les manipulations opérateur indispensables et les autorisations de mutations distantes.

Aucun test exhaustif du socle Project/Identity/Budget. Effectue uniquement les vérifications pertinentes pour cette étape.

Aucune modification DNS/proxy, infrastructure, opération Git ou déploiement.

Ne commence pas encore MOD-1, ni les chantiers Prompts, Agents ou Connectors.

Actualise la documentation technique en anglais et la mémoire projet. Fournis un bilan concis en français.