Je valide le provisioning indépendant des modèles.

Le paramètre All Projects dans Orq est accepté. Le LMC est la source de vérité et les utilisateurs n'accèdent pas directement à Orq. L'utilisation des modèles sera déterminée par les configurations des agents.

Il n'est donc pas nécessaire d'introduire une restriction supplémentaire côté Orq.

Règles validées :
- Provisioning immédiat des configurations de modèles, indépendamment de l'existence du projet Orq.
- Identifiant unique par configuration de modèle LMC.
- Conservation des modèles lors du déprovisioning du projet Orq.
- Suppression effective lors d'une suppression volontaire depuis le LMC.
- Conservation des règles du modèle par défaut.
- Réutilisation des mécanismes Temporal existants.

Ne modifie pas la politique de retry de Project DELETE pour l'instant, l'incident semblant environnemental.

Implémente ces ajustements sans complexité supplémentaire, redéploie et laisse-moi retester depuis l'UI.

Ne commence pas M5.