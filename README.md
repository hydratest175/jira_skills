J’ai terminé la comparaison des versions Vault.

v23 → v24 (16 décembre, 13:38) :

* Ajout de LMC_SMTP_FROM.
* Ajout de LMC_SMTP_HOST.
* Ajout de LMC_SMTP_PORT = 25.
* Ajout de LMC_SMTP_STARTTLS = false.

v24 → v25 (17 décembre, 14:02) :

* Ajout de LMC_SMTP_USERNAME.
* Ajout de LMC_SMTP_PASSWORD.
* Passage de LMC_SMTP_STARTTLS à true.

v25 → v26 :

* Modification de la configuration SpiceDB URL.

v26 → v27 :

* Ajout de LMC_SECRETS_CONFIG_SOURCE avec Vault comme source.

v27 → v28 :

* Ajout de LMC_OPENBAO_PASSWORD et LMC_OPENBAO_USERNAME.

Aucune modification directe des variables SMTP depuis la v25.

Pour rappel, les premières erreurs 535 identifiées datent des 18 et 21 décembre. Les credentials ont, selon ma collègue, été validés avec notre Cloud Architect.

Vérifie notamment la correspondance exacte des noms des variables Vault avec ceux attendus par le code, ainsi que la configuration effective de l’authentification SMTP sur le port 25 avec STARTTLS activé.

Poursuis librement ton investigation en tenant compte de ces nouvelles informations. Ne modifie rien pour le moment.