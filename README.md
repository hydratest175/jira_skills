Je veux vérifier pourquoi notre LMC local ne pourrait pas appeler directement Temporal préproduction sans tunnel kubectl.

Analyse la configuration Temporal existante, notamment celle utilisée par les workflows documents de l’Engineering Companion.

Identifie l’endpoint SDK/gRPC réel, distinct de l’interface Web Temporal, et vérifie depuis notre Dev Container :

* Résolution DNS.
* Connectivité réseau et TCP.
* TLS et authentification.
* Connexion effective via le SDK Temporal.

Vérifie si un endpoint accessible existe déjà sur le réseau interne de mon entreprise.

Ne pars pas du principe que le tunnel kubectl est obligatoire simplement parce que nous l’avons utilisé précédemment.

Aucune modification d’infrastructure, aucun contournement réseau, aucune mutation distante.

Si un accès direct fonctionne, indique-moi comment activer nos Workers et Dispatchers pour reprendre l’opération PENDING existante.