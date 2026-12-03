Je souhaite refaire une qualification nominale avec les mêmes comptes IVV, dont les anciennes ressources Orq de test ont été supprimées manuellement.

Réutilise notre procédure existante de qualification avec une base PostgreSQL locale isolée et neuve, initialisée normalement jusqu’au head Alembic actuel, ainsi qu’un état SpiceDB isolé et cohérent.

Préserve intégralement notre environnement actuel, ses volumes et ses preuves. Garantit l’isolation des anciennes opérations Temporal.

Ne modifie aucun code applicatif, aucune migration, aucun trigger et aucun mécanisme de sécurité. Ne change pas notre méthode habituelle de lancement.

Vérifie en lecture seule l’absence des anciennes ressources Orq associées aux comptes IVV avant toute nouvelle mutation.

Je veux la solution la plus simple possible, en capitalisant sur ce que nous avons déjà fait. Ne reconstruis pas inutilement toute notre infrastructure.

Prépare et vérifie l’environnement, puis enchaîne la qualification nominale si toutes les vérifications passent. Arrête-toi si une modification applicative ou une intervention destructive devient nécessaire.