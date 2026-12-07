Je valide la préparation MOD-Q ainsi que l’ajout du chantier Configuration Draft/Publish Boundary après MOD-Q et avant Prompts.

Concernant MOD-Q, réalise toi-même toutes les actions préparatoires locales qui sont techniquement accessibles depuis le Dev Container :

* Réutilisation sécurisée du .env habituel, sans afficher ses valeurs et sans réutiliser de credentials compromis.
* Génération et conservation sécurisée de la clé HMAC stable pour cette campagne.
* Configuration des bases isolées et de Redis, après vérification de leur isolation.
* Initialisation du schéma et des relations SpiceDB minimales sur la base isolée.
* Régénération de la configuration runtime.
* Préparation du lancement habituel du LMC.

Ne modifie pas les bases, secrets ou configurations des environnements existants.

Tu peux effectuer les vérifications locales nécessaires sans me solliciter. Demande-moi uniquement les interventions réellement impossibles depuis ton environnement, notamment le tunnel Temporal, les authentifications et la saisie sécurisée du credential fournisseur.

Conserve les gates fermées pour le secret PUT, les appels Orq, le runtime de provisioning et APPLY jusqu’à autorisation explicite.

Notre objectif MOD-Q reste une qualification nominale depuis l’interface du vrai LMC : Project → Identity → Budget → Models, avec vérification des mappings, de l’idempotence, du stockage Vault et de l’absence de doublons.

Ne commence pas encore le chantier Draft/Publish ni les Agents. Ne relance pas les campagnes de tests déjà réalisées.

Prépare tout ce qui peut l’être et indique-moi précisément les seules actions qui nécessitent mon intervention.