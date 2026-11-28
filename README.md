Je souhaite réaliser un test simple.

En utilisant notre Management Key actuelle, crée une Product API Key avec les caractéristiques suivantes :

* Name : lmc-provisioning-service-account
* Owner : Service Account
* Project scope : All Projects

Ne cherche pas à configurer des permissions spécifiques pour l’instant. Notre objectif est uniquement de vérifier que la création d’une clé Service Account globale est possible via l’API.

Je t’autorise à créer une seule clé sur notre instance de préproduction.

Si la création réussit, conserve la clé pour que je puisse vérifier son existence et ses paramètres dans l’interface Orq. Prévois une récupération sécurisée du secret pour que je puisse le renseigner dans le .env, sans l’afficher dans la conversation ni les logs.

Ne modifie aucun code applicatif et n’utilise pas encore cette clé pour le provisioning.