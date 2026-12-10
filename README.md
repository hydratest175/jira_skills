Nous avons déjà rencontré ce problème de confirmation des capabilities Models lors d’une précédente campagne et demandé sa correction.

Il se reproduit désormais lors de la création d’un nouveau modèle.

Je veux que tu corriges définitivement l’ensemble du contrat Models, et non uniquement la combinaison de capabilities utilisée dans ce test.

* Identifie pourquoi la correction précédente ne couvre pas ce scénario.
* Vérifie l’intégralité des chemins CREATE, UPDATE, REUSE, confirmation et recovery.
* Mutualise leur logique de parsing et de comparaison lorsque cela est pertinent.
* Vérifie la représentation exacte de chaque capability dans les réponses Orq, notamment les champs top-level et metadata.
* Identifie une source fournisseur fiable permettant de confirmer Vision et Reasoning lorsque ces champs sont absents du LIST.
* Ne considère jamais arbitrairement un champ absent comme false ou comme conforme à la configuration demandée.
* Vérifie également les autres paramètres du modèle pour anticiper d’éventuels problèmes similaires.

Utilise les véritables réponses Orq, le SDK existant, les preuves des qualifications précédentes et l’implémentation du Mock LMC.

Qualifie toutes les combinaisons des quatre capabilities, aussi bien en création qu’en modification, avec des fixtures représentatives du fournisseur réel.

Si certaines capabilities ne sont pas vérifiables via les APIs disponibles, identifie précisément cette limitation et propose un traitement fiable, sans masquer une divergence ni affaiblir la validation.

Concernant mon projet actuel, le modèle existe déjà dans Orq et son candidat est persisté. Réconcilie-le lorsque sa conformité est démontrée, sans le recréer ni effectuer de PATCH inutile.

Je veux ensuite que le provisioning puisse reprendre automatiquement jusqu’aux Agents sur le même projet.

Ne modifie pas les mécanismes Temporal et Agents qui ont enfin fonctionné lors des précédentes campagnes.

Effectue les corrections et qualifications nécessaires avant de me demander un nouveau test. Préserve toutes nos contraintes précédentes et mets à jour la mémoire projet.

Aucune nouvelle mutation distante sans autorisation.