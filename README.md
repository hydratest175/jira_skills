Je souhaite réorienter le diagnostic avant de poursuivre les tests réseau.

Je n’ai jamais vu ni configuré cette deuxième instance Jira LEA interne. La seule instance Jira que j’utilise personnellement est Jira DSS.

Ma priorité absolue est de comprendre la provenance de cette instance et pourquoi le MCP résout trois connecteurs Jira pour mon utilisateur.

Je veux que tu investigues les points suivants :

* Où cette URL a-t-elle été introduite pour la première fois ?
* Quand, par qui et via quel mécanisme le connecteur correspondant a-t-il été créé ?
* Où est-il actuellement stocké et à quel utilisateur ou projet est-il associé ?
* Quelle est la provenance du troisième connecteur ?
* Pourquoi le MCP récupère-t-il ces trois connecteurs lors de mes requêtes ?
* Est-ce le comportement historique du MCP ou une régression récente ?
* Nos modifications relatives au LMC Project ID, leurs reverts ou les mécanismes de synchronisation des connecteurs ont-ils pu introduire, conserver ou rendre accessibles ces connecteurs ?

Recherche dans les repositories, l’historique Git, les anciens workspaces, la project-memory, les mécanismes de création et de synchronisation des connecteurs, ainsi que les métadonnées et audit logs Vault accessibles avec les permissions existantes.

Je veux une chronologie documentée, avec les dates, commits, auteurs ou identités techniques, fichiers et mécanismes concernés. Distingue bien la première apparition de l’URL dans le code, la création effective du connecteur et sa première utilisation par le MCP.

Ne te limite pas à me proposer des commandes : réalise toi-même toutes les investigations auxquelles tu as accès. Si certaines informations nécessitent une intervention manuelle de ma part ou d’un administrateur, indique précisément lesquelles.

Une fois la provenance établie, propose un plan d’action minimal et sécurisé pour résoudre le problème sans affecter les autres utilisateurs ni les fonctionnalités opérationnelles.

Ne considère pas le lien avec notre chantier Project ID comme définitivement exclu tant que la provenance et le comportement de résolution des connecteurs ne sont pas expliqués.

Investigation strictement read-only. Aucune modification, suppression de connecteur, intervention sur les secrets, modification Kubernetes, rollback ou redéploiement. Aucun test sur une instance dont l’autorisation n’est pas établie. Ne touche pas au chantier de provisioning LMC. Aucun secret exposé.

Attends ma validation explicite avant toute correction.