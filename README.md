Nous passons à M5 : lifecycle complet des Agents Orq.

M4 :
Les derniers échecs intermittents ont été identifiés comme des erreurs de connectivité réseau vers Orq.

Ne modifie pas davantage le code pour ces incidents environnementaux.

Vérifie le diff M4 et commit les changements correspondants avec le message :
"Add M4 Orq project model lifecycle"

OBJECTIF M5

Implémenter complètement le provisioning, la mise à jour et le déprovisioning des agents Engineering Companion dans le vrai LMC.

TEMPLATES

Les trois templates YAML des agents sont disponibles dans le workspace, dans le dossier :

documentation/template agents/

- Agent Orchestrateur
- Agent Jira
- Agent GitLab

Utilise ces templates comme référence fonctionnelle et réutilise les contrats Orq déjà qualifiés dans les anciennes implémentations.

Respecte les prompts, outils, configurations et dépendances définis dans ces templates.

Ne réimporte pas l'ancienne architecture de provisioning dans son ensemble.

ARCHITECTURE MÉTIER

Chaque utilisateur possédant un accès Engineering Companion à un projet LMC doit disposer de ses trois agents lorsque le modèle par défaut du projet est disponible dans Orq.

Tous les agents du projet utilisent exclusivement son modèle par défaut.

Le nombre de modèles configurés sur un projet ne doit avoir aucun impact sur le nombre d'agents.

RÈGLES DE PROVISIONING

1. Ajout d'un utilisateur sans modèle configuré :
- Provisioning habituel du Project, de l'Identity et du Budget selon les règles M1, M2 et M3.
- Aucun agent créé.

2. Ajout du premier modèle :
- Provisionner les trois agents de chaque utilisateur déjà éligible.
- Quel que soit le nombre d'utilisateurs.

3. Ajout d'un nouvel utilisateur éligible lorsque le modèle par défaut est disponible :
- Provisionner uniquement ses trois agents.
- Ne pas recréer les agents existants.

4. Ajout d'un modèle supplémentaire :
- Aucune action sur les agents.

5. Réconciliation :
- Réutiliser les agents existants.
- Ne créer aucun doublon.
- Conserver le nommage historique fondé sur les identifiants du projet et de l'utilisateur, en distinguant les trois types d'agents.
- Aucun folder utilisateur.

RÈGLES DE MISE À JOUR

1. Changement du modèle par défaut :
- Mettre à jour tous les agents du projet pour utiliser le nouveau modèle par défaut.
- Conserver les agents existants, sans les supprimer et les recréer inutilement.

2. Renommage d'une configuration de modèle :
- Vérifier si les agents référencent le modèle par un identifiant stable ou par son nom.
- Si le renommage ne nécessite aucune modification des agents, ne rien faire.
- Sinon, effectuer uniquement les mises à jour nécessaires.

RÈGLES DE DÉPROVISIONING

1. Suppression d'un modèle non-default :
- Aucune action sur les agents.

2. Retrait de l'accès Engineering Companion d'un utilisateur :
- Supprimer uniquement ses trois agents pour le projet concerné.
- Ne jamais supprimer son Identity.

3. Retrait du dernier accès éligible :
Respecter l'ordre suivant :
Agents -> Budget -> Project.

Conserver les Identities et les configurations de modèles, conformément aux règles M2 et M4.

4. Réattribution d'un accès :
- Reprovisionner les agents nécessaires lorsque les dépendances sont disponibles.

CONTRAINTES TECHNIQUES

- Le LMC reste l'unique source de vérité.
- Réutiliser les workflows et activités Temporal existants.
- Respecter les dépendances entre les trois agents définies dans les templates YAML.
- Garantir l'idempotence du provisioning et du déprovisioning.
- Réutiliser les mécanismes de persistance et de mapping existants autant que possible.
- Aucune nouvelle saga ou complexité architecturale sans justification et validation préalable.
- Aucun changement des comportements M0 à M4 validés.
- Aucune modification SDA, Kubernetes ou CI/CD.
- Aucun refactoring hors périmètre.

LIVRABLE

Implémente M5 et présente ensuite :
- L'architecture réellement implémentée.
- Les fichiers modifiés.
- La persistance et les mappings utilisés.
- Les déclencheurs et activités Temporal.
- Les tests réalisés.
- Le parcours de qualification depuis l'UI.

Redéploie localement pour me permettre de tester.

Ne commit pas M5 avant ma validation fonctionnelle et la revue du code.