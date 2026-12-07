Je valide la correction Vault/PostgreSQL. Le workspace lcc-models-mod-1-vault-consistency devient notre nouvelle référence cumulative.

Prépare maintenant MOD-Q :

* Configuration sécurisée et persistante de la clé HMAC, en réutilisant nos mécanismes existants.
* Vérification des permissions Vault nécessaires.
* Réutilisation de notre configuration habituelle de lancement LMC.
* Préparation d’une base isolée et d’un alias neuf pour la qualification réelle.
* Utilisation du runtime existant et de Temporal préproduction via le tunnel habituel.

Par ailleurs, nouvelle exigence fonctionnelle transverse à l’ensemble du provisioning Orq dans le LMC :

Le Project Manager doit pouvoir enregistrer une configuration même incomplète, quitter le LMC et revenir plusieurs jours après en retrouvant toutes les informations précédemment renseignées.

La sauvegarde doit être indépendante du provisioning. Les champs obligatoires manquants doivent bloquer le provisioning, mais pas l’enregistrement d’un brouillon.

Les credentials doivent être conservés dans Vault sans jamais être réexposés dans l’interface. Les modifications non provisionnées ne doivent pas affecter les ressources déjà actives.

Vérifie si ce fonctionnement existe déjà côté frontend et backend, notamment pour Budgets et Models.

Si ce n’est pas entièrement implémenté, documente précisément les éléments manquants et ajoute un chantier dédié à la roadmap après MOD-Q et avant Prompts. Cette exigence devra également être prise en compte dans les futurs chantiers.

Ne développe pas encore cette fonctionnalité.

Ne relance pas les campagnes de tests déjà réalisées. Aucun provisioning réel ni modification d’infrastructure sans autorisation.

Actualise la mémoire projet et indique-moi les éventuelles actions manuelles nécessaires pour démarrer MOD-Q.