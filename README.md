Le diagnostic identifie une incompatibilité dans le parsing de la réponse GET /v2/budgets.

Vérifie dans le SDK Orq utilisé et l'ancienne implémentation comment sont représentées les listes vides et non vides.

Corrige uniquement list_project_budgets() pour supporter la représentation valide d'une liste vide retournée par Orq.

Ne considère pas arbitrairement toute réponse sans data comme une liste vide : conserve la détection des réponses réellement invalides et la protection contre les doublons.

Conserve intégralement la logique d'éligibilité, le workflow, la saga et les mécanismes de retry.

Redéploie le correctif et laisse-moi reprendre la qualification.