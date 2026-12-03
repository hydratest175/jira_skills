Avant de redémarrer le Dev Container, je souhaite étudier une autre possibilité : revenir à une exécution directement depuis mon DevEnv.

Étant donné les problèmes réseau intermittents rencontrés depuis le début du chantier, y compris historiquement avec le Mock LMC :

* Penses-tu qu’une exécution directement depuis le DevEnv permettrait d’améliorer significativement la stabilité réseau vers Orq ?
* Quelles difficultés réseau propres au Dev Container seraient ainsi éliminées ?
* Est-il possible d’exécuter le backend LMC et les Workers Temporal directement depuis le DevEnv tout en conservant les services Docker nécessaires ?
* Quels seraient les impacts sur notre fonctionnement actuel et nos dépendances ?

Donne-moi également les commandes simples à exécuter depuis le DevEnv pour comparer la stabilité DNS, TCP, TLS et HTTPS avec le Dev Container, sur plusieurs connexions consécutives, sans credential ni mutation distante.

L’objectif est de déterminer si notre environnement de développement est responsable de nos difficultés.

Analyse uniquement. Aucun changement de code, d’infrastructure, de base de données, aucun provisioning et aucune campagne de tests applicatifs.