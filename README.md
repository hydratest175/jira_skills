La revue technique valide les corrections, avec une réserve.

La nouvelle fonction _subjects_missing_orq_identity ne doit pas interrompre le provisioning des autres utilisateurs lorsqu'un utilisateur est invalide.

Préserve le comportement précédent : traiter les utilisateurs valides, conserver leurs associations réussies et remonter ensuite les erreurs réelles dans la saga Orq.

Applique uniquement cette correction ciblée, puis redéploie le LMC et redémarre le tunnel et le worker Temporal.

Ne réalise aucun test fonctionnel. Je vais les effectuer moi-même depuis l'interface LMC.