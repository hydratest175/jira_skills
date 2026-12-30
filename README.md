Corrige uniquement le script de test temporaire.

Isole la définition du workflow dans un module distinct, important uniquement temporalio.workflow. Ce workflow doit simplement retourner "OK".

Dans un second module, utilise notre client et notre worker existants pour exécuter ce workflow. Assure-toi que le worker démarre correctement avant de poursuivre le test.

Réutilise le mécanisme de connexion à Temporal préprod déjà fonctionnel et une task queue de test distincte.

Ne désactive pas la sandbox et ne modifie pas le code applicatif.

Communique uniquement le statut final et le résultat obtenu. En cas d’échec, fournis le traceback exact.