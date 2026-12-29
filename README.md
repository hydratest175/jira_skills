Vérifie si les 34 opérations V1 présentes dans la base locale correspondent uniquement à des données de développement et de test.

Si c’est le cas, ne construis pas de mécanisme de coexistence V1/V2 ni de migration complexe des historiques. Privilégie une transition directe vers l’architecture cible sur une base isolée, sans supprimer les données existantes sans validation.

Concernant Temporal, identifie précisément la cause de son inaccessibilité et les prérequis nécessaires pour rétablir la connexion.

Poursuis le refactoring et les tests locaux sans attendre la disponibilité des services distants.

Pour ORQ, conserve la règle de rattachement précédemment définie.

Ne bloque pas l’implémentation sur les prérequis de qualification. Nous effectuerons ensuite la validation réelle depuis l’UI LMC lorsque les services seront accessibles.

Évite d’introduire des feature flags, des mécanismes de rétrocompatibilité ou des couches transitoires sans besoin démontré.

Le déprovisioning reste en pause.