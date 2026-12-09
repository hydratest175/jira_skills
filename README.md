Avant de lancer la campagne réelle de qualification du provisioning, nous allons effectuer la refonte UI du LMC.

Je te fournis les photos des maquettes réalisées par notre UX designer. Elles constituent la référence visuelle à respecter très fidèlement.

Pars de la baseline lcc-agents-provisioning-completion et crée un nouvel espace de travail cumulatif isolé, en préservant la baseline actuelle.

1. Fidélité graphique

Reproduis aussi précisément que possible les maquettes fournies :

* Structure générale des pages.
* Header et navigation.
* Breadcrumbs.
* Positionnement des éléments.
* Typographie, couleurs, bordures et espacements.
* Bandeau de synthèse du projet.
* Onglets, icônes et compteurs.
* Tables, colonnes, badges de statut et actions.
* Barres de recherche et boutons d’ajout.
* Menus, dropdowns et modales.

Ne réalise pas une interprétation personnelle du design. L’objectif est de respecter les maquettes à la lettre, à l’exception des adaptations fonctionnelles explicitement demandées ci-dessous.

Privilégie la réutilisation des composants existants et du design system.

2. Sélecteur de projet — Header gauche

Les deux premières photos représentent le sélecteur de projet situé en haut à gauche :

* Dropdown des projets.
* Accès à All projects.
* Modale de sélection.
* Recent projects.
* My projects.
* Favorites.
* Browse folders.
* Recherche et ouverture d’un projet.

Cette expérience existe déjà dans l’Engineering Companion UI WIP.

Inspecte son implémentation en lecture seule et réutilise autant que possible ses composants, son style et sa logique, en les adaptant au contexte LMC et à ses autorisations existantes.

3. Header droit et sélecteur d’applications

Les éléments situés en haut à droite existent également dans l’Engineering Companion UI WIP :

* Icône de recherche.
* Icône en forme de grille permettant d’accéder aux applications.
* Avatar ou initiales de l’utilisateur.
* Menu du profil utilisateur.

Réutilise autant que possible les composants existants du WIP pour garantir une expérience visuelle cohérente entre les deux applications.

Au clic sur l’icône en forme de grille, nous devons pouvoir retrouver les deux applications :

* LEA Management Center.
* Engineering Companion.

Reproduis le sélecteur d’applications représenté dans la maquette supplémentaire et utilise les URLs configurées pour l’environnement concerné.

Ne modifie pas le repository Engineering Companion WIP. Il sert de référence graphique et technique.

4. Onglets du projet

Respecte l’ordre et le design des maquettes, avec l’ajout de Budgets :

* Connectors : reprendre les fonctionnalités existantes.
* Documents : consultation des documents existants, selon les précisions ci-dessous.
* LLMs : reprendre les fonctionnalités de configuration des modèles actuellement implémentées.
* APIs : afficher uniquement Work in progress.
* Users : reprendre les fonctionnalités existantes de gestion des utilisateurs et de leurs accès.
* Budgets : intégrer les fonctionnalités de configuration des budgets déjà implémentées.
* Logs : reprendre les journaux réellement disponibles.

L’onglet Budgets doit reprendre naturellement les conventions visuelles des autres onglets.

Ne présente jamais les données fictives des maquettes comme des données réelles.

5. Documents — Intégration avec Engineering Companion WIP

Une fonctionnalité de gestion des documents existe déjà dans Engineering Companion UI WIP et est déployée en préproduction.

Les utilisateurs peuvent ajouter des documents, renseigner leur sensibilité, et les documents sont stockés dans GCS avec un mécanisme de traitement et d’indexation existant.

Notre objectif est de pouvoir consulter ces documents depuis le LMC, dans le contexte du projet sélectionné.

Reproduis précisément la maquette Documents avec les colonnes suivantes :

* Document : nom, icône, format et taille du fichier.
* Sensitivity : niveau de sensibilité.
* Added by : nom de la personne ayant ajouté le document.
* Added on : date et heure d’ajout.
* Status : statut réel du document et de son traitement.
* Actions : icône Edit et menu d’actions.

Conserve également la barre de recherche et le bouton Upload document représentés dans la maquette.

Pour cette première version :

* Consultation et recherche uniquement.
* Bouton Upload document visible mais désactivé.
* Action Edit visible mais désactivée.
* Action Delete visible mais désactivée.
* Aucun upload, changement de métadonnées ou suppression de fichier.

Procède en deux temps.

A. Refonte graphique

Implémente l’onglet Documents conformément à la maquette, avec les états loading, empty et error appropriés.

B. Récupération des données réelles

Inspecte le repository Engineering Companion UI WIP en lecture seule pour comprendre :

* Le modèle de données des documents.
* Leur association aux projets LMC.
* Les métadonnées réellement disponibles.
* Les APIs existantes permettant de les récupérer.
* Les mécanismes d’authentification et d’autorisation.
* La distinction éventuelle entre documents personnels, documents de conversation et documents associés au projet.

Si une API existante permet une intégration sécurisée en lecture seule, sans modification importante de l’architecture ni intervention sur Engineering Companion, réalise cette intégration côté LMC.

Respecte les autorisations du projet et la visibilité effective des documents. Un utilisateur ne doit pas pouvoir consulter les métadonnées de documents auxquels il n’est pas autorisé à accéder.

Ne contourne aucun contrôle d’accès. Ne récupère pas directement les objets GCS si les métadonnées sont déjà gérées par le backend Engineering Companion.

Ne duplique pas le stockage ou la base documentaire. Engineering Companion reste la source des données documentaires existantes.

Ne modifie pas les workflows, Workers Temporal, mécanismes d’indexation, buckets GCS ou configurations de stockage existants.

Si l’intégration nécessite un nouvel endpoint côté Engineering Companion, une modification de son modèle de données, une évolution des autorisations, une HTTPRoute ou un changement d’infrastructure, arrête uniquement cette partie fonctionnelle et documente précisément le besoin. Termine néanmoins toute la refonte UI.

Nous déciderons ensuite de l’implémentation dans un chantier séparé.

N’invente aucune métadonnée manquante et ne présente pas un échec de récupération comme une liste vide de documents.

6. Users et LLMs

Préserve les fonctionnalités existantes :

* Ajout et gestion des utilisateurs.
* Gestion des rôles.
* Gestion du Product Access.
* Configuration des modèles au niveau du projet.
* Choix du modèle par défaut du projet.
* Préférence de modèle par utilisateur, parmi les modèles autorisés dans le projet.

Intègre ces fonctionnalités naturellement dans les onglets Users et LLMs.

Pour le moment, nous ne souhaitons exposer aucune interface spécifique de configuration des agents.

* Aucun onglet Agents.
* Aucune catégorie Agents dans Users.
* Aucun panneau de configuration des agents.
* Aucune gestion des Skills ou des Tools.

La préférence de modèle utilisateur reste une simple configuration utilisateur.

Le provisioning des agents reste entièrement automatisé en arrière-plan, conformément à l’architecture existante.

7. Préservation du provisioning

Cette refonte est principalement frontend.

Préserve intégralement :

* Le provisioning Project, Identities, Budgets, Models et Agents.
* Le bouton unique de provisioning explicite.
* La progression et les statuts des opérations.
* Les mécanismes de Repair existants.
* La persistance des configurations.
* Les contrôles d’autorisation.
* L’architecture Temporal et les mappings.
* Les protections et feature flags existants.

Le bouton de provisioning doit être intégré proprement au nouveau design, sans changer son comportement.

Les modifications backend doivent être évitées, sauf nécessité concrète et justifiée, notamment pour l’éventuelle intégration documentaire en lecture seule.

8. Contraintes

* Aucun nouveau chantier fonctionnel au-delà des demandes explicites.
* Aucun appel ou provisioning Orq réel.
* Aucun changement MCP, BFF ou Engineering Companion.
* Aucun changement d’infrastructure.
* Aucun changement Alembic.
* Aucune mutation GCS.
* Aucun Git, commit, push ou déploiement.
* Conserver le mode habituel de lancement du LMC.
* Préserver toutes les fonctionnalités du LMC non concernées par cette refonte.

9. Validation attendue

Implémente la refonte et lance le LMC localement pour permettre une revue visuelle.

Vérifie les pages et interactions par rapport aux photos originales.

Réalise les tests frontend ciblés, le contrôle TypeScript et le build de production.

Vérifie la non-régression des fonctionnalités de provisioning et de configuration déjà présentes, sans relancer inutilement les campagnes de qualification backend précédentes.

Pour les documents, valide également les états de chargement, les erreurs, les listes vides et, si l’intégration est réalisée, les restrictions de visibilité par projet.

Fournis ensuite :

* Des captures d’écran de chaque onglet.
* Des captures du sélecteur de projet et de sa modale.
* Des captures du header droit et du sélecteur d’applications.
* Les composants réutilisés depuis Engineering Companion UI WIP.
* Les modifications réalisées.
* Les conclusions techniques concernant l’intégration des documents.
* Les éventuels écarts par rapport aux maquettes et leur justification.
* Les résultats des tests.
* Les commandes habituelles pour que je puisse inspecter personnellement le résultat.

Mets à jour la mémoire projet.

La priorité est la fidélité aux maquettes UX. Ne cherche pas à enrichir ou à réinventer l’interface au-delà de mes demandes.

Nous effectuerons ensemble une revue visuelle avant de lancer la campagne réelle de provisioning global.