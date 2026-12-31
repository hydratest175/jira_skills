Le diagnostic du code M5 est établi.

L'échec intervient dans _create_temporary_key(), avant
tout appel de création d'agent.

M5 a introduit un champ projects dans le payload POST
/v2/api-keys et une validation de projects ou
scope.project_id dans la réponse, alors que l'ancien
contrat qualifié Agents utilisait le profil
name_only_all_projects_defaults_verified=True.

Applique la correction minimale :

1. Vérifie le contrat fournisseur déjà qualifié dans
   l'ancienne implémentation Agents.

2. Si le scope projet est effectivement supporté par
   notre instance Orq, utilise sa représentation réelle.
   Sinon, confirme que le profil historique name-only
   reste applicable aux Agents et réutilise le mécanisme
   temporaire M2 existant, sans inventer de champ scope.

3. Préserve l'isolation des opérations Agents :
   projet explicitement ciblé, clés déterministes,
   vérification d'appartenance avant update et delete.

4. Conserve l'expiration et le nettoyage des clés
   temporaires. Ne réintroduis aucune table de leases,
   nouvelle saga ou couche d'abstraction.

5. Ajoute un test de non-régression reproduisant le
   contrat fournisseur réel et mon parcours :
   modèle créé avant le premier utilisateur éligible.

Ne contourne pas simplement la validation du scope.
Si un élargissement de permissions non couvert par
l'ancien contrat est nécessaire, demande ma validation.

Ne modifie pas les autres parties de M5.
Redéploie localement et laisse-moi tester depuis l'UI.
Ne commit pas M5.

Fournis uniquement le diagnostic final, le diff ciblé
et les résultats des tests.