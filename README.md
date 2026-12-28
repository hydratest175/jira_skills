Très bien. Maintenant, passons à la qualification réelle du provisioning.

Retrouve la configuration fonctionnelle utilisée lors du dernier provisioning réel réussi dans le repository historique. Réutilise les accès actuels, dont je t’ai confirmé la validité, ainsi que les mécanismes existants pour Orq.ai, Vault, SSO/SDA et Temporal.

Identifie une cible de test dédiée en préproduction et propose-la-moi. Effectue la preflight en lecture seule autorisée, puis prépare et démarre le LMC INT-6 avec son runtime réel, dans le périmètre autorisé.

L’objectif est que je puisse reproduire manuellement depuis l’interface LMC le parcours historique complet :

* Création d’un nouveau projet LMC.
* Ajout des utilisateurs.
* Configuration des budgets.
* Configuration des modèles, de leurs credentials et du modèle par défaut.
* Provisioning des cinq domaines, Agents inclus.
* Vérification des ressources réellement créées dans Orq.ai.

Prépare tout jusqu’au point où je pourrai déclencher APPLY après validation de la cible.

Ne rajoute pas de nouvelles exigences architecturales ni de nouvelles couches de qualification sans nécessité démontrée. Notre objectif est de retrouver la parité fonctionnelle avec le repository historique tout en conservant les évolutions de main.

Ne modifie ni main ni le repository historique. Aucun push, MR ou déploiement.

Si un blocage subsiste, indique précisément ce qui manque et l’action concrète que je dois effectuer pour le résoudre.