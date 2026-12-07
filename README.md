Je valide les deux protocoles de qualification.

CONT-Q

J’autorise l’exécution complète de la campagne A1 à A4 telle que documentée, exclusivement sur les ressources de test dédiées :

* Preflight.
* Création du Project, des deux Models, de la Product Key temporaire et de l’Agent de test.
* Publication des trois versions.
* Invocations synthétiques et qualification de la continuité conversationnelle.
* Nettoyage des ressources créées exclusivement pour cette campagne, après vérification de leur ownership et de leurs dépendances.

Aucun DELETE/RECREATE intermédiaire ni modification des ressources Mock existantes.

MCP-Q

J’autorise conditionnellement la campagne B0 à B3 telle que documentée.

Commence par B0 en lecture seule. Si la topologie déployée ne permet pas de prouver la propagation de l’identité utilisateur et du LMC Project ID, arrête cette campagne et explique le blocage.

Si B0 passe, poursuis avec les ressources exclusivement dédiées aux tests et les appels métier read-only, après identification des cibles et credentials de test autorisés.

Ne modifie aucun connecteur, PAT ou secret existant. Les créations, rotations et suppressions sont limitées aux ressources exclusivement dédiées à MCP-Q.

Concernant Jira, vérifie et documente précisément la limitation de l’autorisation au niveau de l’instance. Ne considère pas l’isolation projet comme validée si elle repose uniquement sur un PAT disposant d’un périmètre plus large.

Règles générales

Les deux campagnes sont indépendantes : un blocage MCP ne doit pas empêcher la qualification de la continuité conversationnelle.

Effectue toutes les opérations accessibles de manière autonome. Sollicite-moi uniquement pour les credentials à saisir de manière sécurisée, les interventions manuelles indispensables ou les véritables blocages.

Ne divulgue aucun secret dans les diagnostics, logs ou rapports.

Aucun retry automatique après une mutation au résultat ambigu.

Aucune modification de code applicatif, de connecteurs, Git ou infrastructure. Aucun déploiement préproduction.

Ne commence pas encore AGENT-1/2.

Actualise la documentation et la mémoire projet, puis présente les résultats des deux campagnes.