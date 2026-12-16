Suite à un échange avec mon collègue, nous souhaitons réévaluer l’architecture des tools Jira en nous appuyant sur le fonctionnement de GitLab.

D’après lui, les tools GitLab ne nécessitent pas d’instance_url fournie par l’agent : le MCP récupère les connecteurs GitLab de l’utilisateur, déduit leurs instances et itère dessus. À l’inverse, les tools Jira exposent instance_url, ce qui peut conduire l’agent à sélectionner une mauvaise instance et rendre la gestion des résultats partiels inefficace.

Je veux que tu :

* Vérifies précisément cette différence dans le code actuel Jira/GitLab.
* Identifies l’origine du booléen permettant les résultats partiels : commit, auteur, date et comportement exact.
* Analyses la suppression du paramètre instance_url des tools Jira exposés au LLM, en déléguant la résolution des instances au MCP comme pour GitLab.
* Vérifies les cas particuliers nécessitant une désambiguïsation, notamment les mêmes clés de projets ou de tickets sur plusieurs instances.
* Proposes une gestion systématique des résultats partiels : exploiter toutes les instances utilisables, conserver la provenance des résultats et signaler les erreurs sans perdre les succès.
* Réévalues la nécessité des tools redondants, notamment jira_list_projects et jira_list_projects_detailed, dans cette architecture.
* Identifies les impacts sur les contrats MCP existants et leur compatibilité avec Orq.

Challenge cette proposition si certaines différences fonctionnelles entre Jira et GitLab justifient un comportement distinct.

Capitalise sur toutes les investigations et implémentations précédentes. Je veux une recommandation argumentée et un plan de correction minimal, sans surengineering.

Aucune nouvelle implémentation avant validation. Périmètre strictement limité à ALM MCP. Aucune modification Engineering Companion, LMC, Orq, Vault, Kubernetes ou CI/CD. Aucun push ni déploiement.