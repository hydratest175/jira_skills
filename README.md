BUD-1 validée. Passe directement à BUD-2 dans une nouvelle étape isolée.

Implémente l’API de lecture et de configuration des Budget Policies projet en réutilisant les patterns API et SpiceDB existants du LMC.

Points de vigilance :

* Autorisations de lecture et de modification conformes au modèle LMC.
* Montant financier, période de renouvellement et RPM uniquement.
* Validation des entrées et gestion des conflits de version.
* Configuration identique sans nouvelle écriture.
* Distinction claire entre configuration locale et provisioning effectif dans Orq.
* Audit selon les mécanismes existants.
* Aucun appel Orq ni déclenchement Temporal à cette étape.

Exécute les tests API, autorisations, PostgreSQL et non-régression nécessaires.

Préserve les étapes précédentes, documente les modifications et actualise la mémoire projet.

Ne modifie pas le lancement habituel du LMC. Arrête-toi après validation de BUD-2.