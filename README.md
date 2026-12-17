Je valide le plan INT-2. Tu peux procéder à son implémentation complète dans le workspace prévu.
J'ai arrêté le LMC ainsi que les services Docker entre-temps. Relance l'environnement local nécessaire en respectant notre mode de lancement habituel. Vérifie son état et reprends exactement là où nous nous étions arrêtés, en tenant compte des éventuels travaux réalisés depuis nos derniers échanges.
Complète les critères d'acceptation avec les garanties suivantes :
Prouver l'équivalence structurelle avec notre baseline 0038 figée, au-delà du seul alignement ORM/catalogue PostgreSQL.
Respecter notre configuration des modèles au niveau projet, avec un seul modèle par défaut.
Qualifier une installation propre ainsi qu'un scénario local représentatif de la préprod avec métadonnées divergentes et données synthétiques existantes. Réutiliser D/E sans les réimplémenter.
Prouver la préservation des données, contraintes et permissions existantes du main.
Tester explicitement le cloisonnement interprojet de la nouvelle permission SpiceDB.
Garantir qu'un downgrade refusé ne provoque aucune suppression partielle.
Respecte strictement le périmètre INT-2, l'allowlist et les décisions déjà approuvées. Challenge les éventuelles incohérences avant implémentation.
Exécute les tests, corrige les anomalies dans le périmètre autorisé, documente les résultats et actualise la mémoire projet.
Aucun push, MR, déploiement, mutation préprod ou modification de la configuration d'infrastructure.
Termine par un rapport STOP/GO argumenté avec les preuves de qualification. Ne commence pas INT-3 sans mon autorisation.