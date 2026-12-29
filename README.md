LMC sera l’unique source de vérité et le seul point de création des projets ORQ.

Lors d’un Apply ou Retry, réutilise le mapping existant. En son absence, vérifie si le projet correspondant existe dans ORQ et récupère-le lorsque son rattachement au projet LMC peut être établi de manière fiable. Sinon, crée-le s’il est absent.

Étudie la possibilité d’utiliser le project_ref LMC dans un identifiant déterministe côté ORQ pour simplifier cette récupération.

Les anciens projets ORQ non mappés dont l’origine ne peut pas être établie doivent être traités comme des conflits.

Réutilise les mécanismes existants. Ne construis pas un nouveau système complexe de rattachement ou de réconciliation pour gérer ce cas exceptionnel.

Poursuis ensuite le refactoring validé.