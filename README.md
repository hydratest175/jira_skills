Enregistre l’état actuel validé dans un commit local, puis implémente le cycle de vie du projet Orq via Temporal.

* Create : provisionner le projet Orq correspondant au projet LMC.
* Reuse : réutiliser le projet existant lors d’un nouvel Apply ou d’une relance.
* Delete : déprovisionner le projet Orq vide.

Le LMC est l’unique source de vérité. Réutilise ses mécanismes existants et privilégie une association simple entre le projet LMC et le projet Orq.

Aucun folder, identity, budget, modèle, agent ou changement d’UI à ce stade. Si une nouvelle table PostgreSQL te paraît nécessaire, soumets-nous d’abord ta proposition.

Présente ensuite le code modifié et tes choix d’implémentation pour notre revue technique, avant la qualification fonctionnelle.