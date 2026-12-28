Ton analyse du code et du mapping des variables est cohérente.

Cependant, avant de solliciter l’équipe SMTP, je voudrais confirmer la configuration effective au runtime.

Peux-tu me fournir les commandes kubectl permettant de vérifier :

* La date de création du pod et la version de l’image déployée.
* La présence effective des variables SMTP dans le container.
* La correspondance entre les credentials injectés dans le pod et ceux actuellement présents dans Vault, sans afficher leurs valeurs.
* La présence éventuelle de nouvelles erreurs 535 depuis le 22 décembre.

Si ces vérifications ont déjà été effectuées, indique-moi précisément leurs résultats.

Ne modifie rien et ne redémarre pas le pod.