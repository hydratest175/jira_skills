Effectue une dernière review ciblée du correctif actuel, sans élargir son périmètre.

Vérifie particulièrement :

* Que le diff contient exclusivement les modifications nécessaires à l’alignement du comportement Jira sur GitLab.
* Que tous les tools Jira exploitent correctement les connecteurs de l’utilisateur sans instance_url en entrée.
* Que les succès partiels sont conservés, y compris lorsqu’une instance retourne 401 ou 403.
* Les impacts exacts sur les schémas MCP consommés par Orq, notamment la suppression d’instance_url et le nouveau format du batch.
* Les limitations de la pagination multi-instances et le risque de perte ou de duplication de résultats.
* Le temps d’exécution maximal en présence de plusieurs instances lentes.
* Que les six tests de configuration échouent effectivement de manière identique sur la baseline.

Confirme également l’auteur et la date du commit 734d92f ayant introduit allow_partial_success.

Je veux uniquement identifier les éventuels défauts bloquants avant publication. Ne propose pas de nouvelles améliorations hors périmètre.

Aucune modification supplémentaire sans justification et validation. Aucun push ni déploiement. Ne touche à aucun autre composant.