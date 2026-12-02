Je valide la clôture du chantier Identity et le plan Budgets actualisé.

Commence directement BUD-Q0 dans une nouvelle étape isolée.

Prends impérativement le code fonctionnel du Mock LMC comme référence, notamment orq_budgets.py et les payloads réellement envoyés.

Je t’autorise à qualifier les endpoints Budget list/get/create/update sur des ressources exclusivement dédiées aux tests en préproduction, via la Management Key.

Vérifie notamment :

* Budget projet : montant financier, période de renouvellement et RPM.
* Budget Identity global : RPM uniquement, sans montant financier ni limite de tokens.
* Création, relecture et modification des deux types de budgets.
* Formats, unités, valeurs acceptées et éventuels champs obligatoires imposés par Orq.
* Identification unique des budgets par scope.

Ne modifie aucun budget existant hors qualification. Aucun DELETE distant. Documente précisément les ressources de test créées.

Ne réinvente pas les contrats API et n’introduis aucune contrainte fournisseur non démontrée.

Pas encore de migration, de nouvelle persistance ni d’implémentation Temporal Budget.

Exécute les tests nécessaires, documente les résultats réels et actualise la mémoire projet. Présente-moi les résultats de BUD-Q0 avant de commencer BUD-0.