J’autorise explicitement une exception à l’interdiction de mutation préprod, strictement limitée à la campagne de qualification Temporal INT-4.

Identifie et vérifie l’endpoint SDK existant en lecture seule, puis utilise des Task Queues et Workflow IDs dédiés, avec des données synthétiques et des fournisseurs simulés exclusivement.

Ne touche à aucun workflow existant, service partagé, ressource Orq réelle ou configuration d’infrastructure.

Cette autorisation couvre l’exécution des workflows de qualification INT-4 et les écritures Temporal strictement nécessaires à ces tests.

Si l’isolation est confirmée, poursuis directement la qualification sans nouvelle demande de validation.