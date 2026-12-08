Je valide le correctif du parser MCP_OIDC_AUDIENCE et autorise la préparation de son déploiement en préproduction.

* Conserve strictement les trois audiences existantes et tous les autres contrôles JWT.
* Vérifie que le candidat diagnostic correspond bien au dernier main distant, sans écraser d’éventuelles modifications amont.
* Confirme que le delta se limite au parser, aux tests associés et à la documentation.
* Vérifie que les tokens avec une audience non autorisée, une signature invalide ou une expiration dépassée restent refusés.
* Confirme la disponibilité des deux points de rollback : image diagnostic 780586 et version historique 750170, en distinguant leurs usages.
* Donne-moi les commandes Git exactes pour commit/push et déploiement selon notre processus habituel.
* Donne-moi les commandes post-déploiement pour vérifier le rollout, l’image, les probes et les logs mcp_auth_audit.

Après déploiement, nous effectuerons une requête GitLab naturelle depuis Engineering Companion pour vérifier la disparition du 401 et identifier l’éventuel prochain blocage dans la chaîne MCP → BFF → LMC → Vault → GitLab.

Aucune modification Vault, Keycloak, Orq, BFF, LMC ou infrastructure. Aucun affaiblissement des contrôles de sécurité. Ne réalise aucune opération Git ou déploiement toi-même. Ne relance pas les campagnes précédemment validées sans nécessité.

Actualise la mémoire projet.