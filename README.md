Corrige les deux défauts identifiés.

1. Confirmation de l’orchestrateur

L’orchestrateur 1.0.0 existe déjà dans Orq. Aucun nouveau CREATE ou PATCH ne doit être effectué tant que sa configuration réelle n’a pas été comparée précisément avec le manifest attendu.

* Relis le candidat existant et identifie la divergence exacte entre les objets tools attendus et observés.
* Rends leur comparaison indépendante de l’ordre si celui-ci n’a effectivement aucune incidence fonctionnelle.
* Vérifie précisément le champ requires_approval et les autres propriétés. Ne masque aucune divergence réelle de configuration ou de sécurité.
* Applique une comparaison canonique cohérente aux tools natifs et MCP, conformément à leurs contrats respectifs.
* Vérifie les dépendances réelles vers les spécialistes GitLab 1.0.1 et Jira 1.0.2.
* Réconcilie l’orchestrateur existant lorsque sa conformité est démontrée, puis persiste correctement son mapping, sa version et ses dépendances.

Aucune nouvelle version ne doit être créée si la configuration actuelle est conforme.

2. Runtime resolver

Corrige l’incohérence concernant les spécialistes issus d’une opération PARTIAL.

Une ressource individuellement confirmée, publiée, disposant d’un mapping ACTIVE et d’une version valide doit pouvoir constituer une dépendance, même si son opération d’origine est globalement PARTIAL.

Préserve les vérifications d’ownership, d’autorisation, de version et de validité des mappings.

Maintiens executionQualified=false et l’exécution runtime désactivée.

3. Qualification finale

Vérifie intégralement le manifest réel des trois agents désormais existants, ainsi que leurs tools, modèles, prompts, versions et dépendances.

Utilise ces véritables réponses Orq comme fixtures de régression, après assainissement des informations sensibles.

Ne me demande pas de refaire un APPLY uniquement pour découvrir une nouvelle divergence de représentation.

Si toutes les ressources distantes sont déjà conformes, je souhaite que le prochain APPLY soit exclusivement une opération de convergence et de réutilisation, sans aucune création ou modification d’agent.

Vérifie que le statut global peut enfin atteindre SUCCEEDED et qu’un second APPLY inchangé ne provoque aucune mutation supplémentaire.

Préserve mon projet actuel, toutes les ressources existantes et nos contraintes précédentes. Aucune nouvelle mutation Orq sans autorisation.

Mets à jour la mémoire projet et fournis les preuves de conformité avant le prochain test UI.