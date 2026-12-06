ORCH-Q est accepté. Nous clôturons le socle Project/Identity/Budget et prenons la dernière version cumulative qualifiée comme baseline.

Nous passons maintenant au chantier Models.

Commence par une analyse ciblée du Mock LMC, du LMC actuel et de la mémoire projet afin de déterminer :

* Le fonctionnement exact du catalogue de modèles et du provisioning Models dans le Mock.
* Les fonctionnalités, structures, API et composants UI déjà présents dans le vrai LMC et réutilisables.
* La distinction entre catalogue global, configuration Orq par projet, modèles autorisés et préférence utilisateur.
* Les mappings nécessaires et le contrat fournisseur réellement utilisé.
* La gestion des ajouts, modifications et retraits de modèles autorisés.
* L’application effective des restrictions côté backend Engineering Companion, sans dépendre d’Orq Access Control.
* La compatibilité avec notre future stratégie d’agents par modèle et de versions épinglées.
* L’intégration Models dans le Parent Workflow existant, sans recréer de Dispatcher ni de chaînage externe.

Privilégie la réutilisation maximale du code, des patterns et des protections existantes. Challenge toute complexité supplémentaire : nous ne voulons pas reproduire le surdimensionnement de l’ancienne orchestration.

Propose un plan d’implémentation compact, en regroupant les tâches cohérentes afin de limiter le nombre d’étapes et de qualifications intermédiaires.

Identifie clairement les décisions métier ou architecturales qui nécessitent réellement mon arbitrage.

Préserve la baseline ORCH-Q, travaille dans un nouveau workspace isolé et actualise la mémoire projet.

Pour cette étape : analyse et planning uniquement. Aucun développement Models, aucun test exhaustif, aucun appel distant mutatif, aucune opération Git, aucun changement d’infrastructure. Ne commence pas les Prompts, Agents ou Connectors.

Fournis une synthèse concise en français et une documentation technique en anglais.