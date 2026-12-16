Je valide le correctif actuel dans son principe. Corrige uniquement les défauts identifiés lors de ta dernière review qui résultent directement du passage à la résolution automatique multi-instances.

* Pagination : garantis une progression indépendante par source, sans perte ni duplication liée aux offsets différents. Ne réintroduis pas instance_url en entrée.
* Timeouts : assure-toi que les instances lentes ou défaillantes ne provoquent pas la perte des succès déjà obtenus à cause du timeout global. Privilégie une solution simple, avec concurrence bornée si nécessaire.
* Batch : privilégie la conservation du contrat de sortie historique si cela reste compatible avec une restitution correcte des résultats multi-instances. Justifie toute rupture de contrat indispensable.
* Préserve la provenance des résultats et ne fusionne pas arbitrairement les résultats ou credentials ambigus.
* Vérifie que les résultats partiels ne peuvent pas être interprétés comme exhaustifs.

Inspire-toi de GitLab lorsque son fonctionnement est applicable à Jira.

Exécute les tests locaux nécessaires, notamment pagination avec offsets différents, instances lentes, échecs partiels/complets, collisions d’identifiants, contrats MCP et non-régression GitLab.

Ne corrige pas les six tests OIDC préexistants. Toutes les autres améliorations précédemment envisagées restent en stand-by.

Aucune refonte, aucun nouveau tool sans nécessité démontrée. Modifications exclusivement dans ALM MCP. Ne touche pas à Engineering Companion, Orq, LMC, Vault, Kubernetes, Docker ou CI/CD. Aucun push ni déploiement.

Fournis le bilan final, le diff, les résultats des tests et les éventuelles limitations restantes.