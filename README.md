Non-conformité M5 constatée : les agents sont créés
dans les folders users/user-<uuid>.

Corrige build_desired_agents() pour provisionner
les trois agents directement à la racine du projet
Orq, sans aucun sous-folder.

Vérifie le format du path racine accepté par Orq.
Conserve les clés déterministes, les mappings
et les règles de réconciliation existantes.

Fournis le diff et les tests ciblés.

Fournis également les erreurs exactes des deux
derniers workflows APPLY et DELETE : seul Jira
Specialist a été créé et le retrait utilisateur
n'a rien supprimé.

Aucune autre correction, aucun commit M5.