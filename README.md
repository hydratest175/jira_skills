En complément de la correction actuellement en cours, je souhaite que tu alignes la configuration des modèles dans le LMC avec celle d’Orq, en te référant aux captures fournies.

Capabilities

Les options actuellement proposées dans le LMC ne correspondent pas exactement à celles d’Orq.

Orq expose :

* Function calling
* Vision
* Structured Output
* Reasoning

Vérifie la correspondance exacte entre les champs du LMC et le contrat API Orq.

Aligne les options affichées dans le LMC avec celles réellement supportées par Orq. Vérifie toute la chaîne : frontend, backend, persistance, snapshots, payloads CREATE/PATCH et confirmation distante.

Une capacité cochée ou décochée dans le LMC doit être correctement répercutée dans Orq.

Ne considère pas un champ absent de la réponse LIST comme une valeur false. Utilise le mécanisme de confirmation fournisseur approprié.

Conserve Project default séparément, puisqu’il s’agit d’une configuration propre au LMC et non d’une capability Orq.

Modifications UI supplémentaires

* Remplacer « Provider API key (optional) » par « Provider API key ». Conserver le comportement actuel permettant de laisser le champ vide lors d’une modification pour conserver la clé existante.
* Remplacer « Provider model » par « Model ID », dans les formulaires de création et de modification.
* Harmoniser les libellés des capabilities avec ceux d’Orq.

Intègre ces modifications à la correction actuellement en cours, sans créer un nouveau chantier.

Vérifie que la modification des capabilities fonctionne également sur un modèle déjà provisionné, sans recréer le modèle ni bloquer inutilement le provisioning des agents.

Préserve toutes nos protections et contraintes précédentes.