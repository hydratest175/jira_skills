Nous changeons de stratégie. Je souhaite abandonner toutes les modifications locales réalisées jusqu’ici dans ALM MCP et repartir de la dernière version de la branche main sur GitLab.

1. Restauration de la baseline

* Récupère la dernière version de origin/main et annule nos modifications locales précédentes, sans modifier le repository distant ni supprimer le travail de mes collègues.
* Vérifie que le code local correspond exactement à origin/main.
* Si tu ne peux pas effectuer cette opération, indique-moi les commandes nécessaires pour que je le fasse moi-même.

2. Correction ciblée Jira

Suite à un échange avec mon collègue, nous souhaitons aligner la résolution des connecteurs Jira sur celle de GitLab.

* Analyse le fonctionnement actuel de GitLab et reproduis sa logique de résolution des instances pour Jira.
* Supprime le paramètre instance_url des tools MCP Jira exposés à l’agent. Le LLM ne doit plus avoir à déterminer l’URL de l’instance.
* Le MCP doit récupérer les connecteurs Jira de l’utilisateur authentifié, déduire leurs URL et itérer sur l’ensemble des instances concernées.
* Si une instance échoue, les résultats des autres instances doivent rester exploitables.
* Si toutes les instances échouent, retourne une erreur explicite.
* Conserve la provenance des résultats et vérifie les éventuels cas d’ambiguïté entre plusieurs instances.
* Vérifie également l’origine et le comportement du booléen relatif aux résultats partiels.

Inspire-toi au maximum de l’implémentation GitLab existante. Privilégie une correction minimale et cohérente avec l’architecture actuelle.

3. Qualification locale

Teste les scénarios nominaux, les échecs partiels, les échecs complets et la non-régression GitLab. Documente les éventuels impacts sur les contrats MCP utilisés par Orq.

Tu es autorisé à réaliser directement ces modifications et les tests locaux.

Toutes les autres améliorations précédemment envisagées sont mises en stand-by : nouveaux tools, refonte des réponses, optimisation des performances, modification du client Vault, filtrage des pseudo-PAT, etc.

Le périmètre est exclusivement limité à cette correction dans ALM MCP. Ne modifie ni Engineering Companion, ni LMC, ni Orq, ni Vault, ni Kubernetes, ni Docker, ni CI/CD. Aucun push ni déploiement.

À la fin, présente-moi le diff fonctionnel, les fichiers modifiés, les résultats des tests et les éventuelles limitations restantes.