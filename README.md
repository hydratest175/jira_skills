Récupère le Jira Specialist déjà créé via GET,
sans aucune mutation.

Évalue séparément chaque condition de
agent_matches() et présente un tableau :
champ, valeur attendue, valeur reçue, MATCH/MISMATCH.

Utilise le path d'origine pour diagnostiquer
l'échec historique, et distingue le nouveau path
racine introduit par notre correctif.

Indique également le statut HTTP exact du GET.
Masque les données sensibles et les prompts.

Aucune modification de code.