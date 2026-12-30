La revue M3 valide l'architecture générale.

Corrections ciblées :

- Adopter un budget non associé uniquement s'il est unique, de scope projet exact et conforme à la configuration LMC.
- Autoriser l'UPDATE d'un budget déjà associé au LMC.
- Ne jamais sélectionner arbitrairement budgets[0] lors du DELETE. Vérifier l'association, le scope et l'absence d'ambiguïté.
- Vérifier qu'un échec de suppression du projet après suppression du budget ne laisse pas un projet utilisable sans plafond.
- Conserver la configuration locale du budget lors du déprovisioning Orq afin de pouvoir la réappliquer lors d'une réactivation.

Aucune nouvelle table, aucun refactoring hors périmètre.

Présente les corrections avant redéploiement, ainsi que la procédure permettant de qualifier le budget via l'API LMC existante, puisque l'UI Budget n'est pas encore intégrée.