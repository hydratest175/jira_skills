Merci pour ces clarifications. Voici mes décisions concernant les trois points.

1. Product Keys

Je confirme la reconduction de la décision historique pour la qualification en préproduction, avec les mêmes mécanismes et contrôles que ceux du repository fonctionnel.

L’objectif actuel n’est pas de renforcer la sécurité du provisioning, mais de restaurer sa fonctionnalité. Ne fais donc plus de la portée mono-Project et de l’expiration côté fournisseur des prérequis bloquants pour cette qualification, dans le cadre de l’exception historique.

2. Cible de qualification

Puisque tu n’as besoin d’aucun Folder ni Project pour terminer la réintégration du code, poursuis immédiatement. Nous identifierons la cible autorisée au moment du test réel.

3. Credentials et accès

Je te confirme que les credentials ont été renouvelés et que les accès sont valides. Tu peux réutiliser les références de configuration actuelles et les mécanismes historiques de récupération sécurisée des secrets. Ne me demande pas de fournir à nouveau ces informations sauf en cas d’échec concret.

Objectif

Termine intégralement la réintégration du provisioning réel des cinq domaines, Agents inclus, ainsi que tous les raccordements runtime, Temporal, Worker, Dispatcher, Vault et fournisseurs.

Préserve l’UI que nous avons validée et les derniers commits de main.

Je veux retrouver exactement le niveau fonctionnel du repository historique, sans régression et sans nouvelle complexité architecturale non demandée.

Ne t’arrête pas tant qu’il reste du travail réalisable de manière autonome. Ne me sollicite que pour un véritable blocage technique constaté ou une autorisation indispensable.

À la fin, je veux un LMC local prêt à reproduire le parcours complet de provisioning réel depuis l’UI, après validation de la cible de test.

Ne modifie ni main ni les repositories de référence.