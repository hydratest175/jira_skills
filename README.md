J’ai créé manuellement une Product API Key Restricted, Identities=Read, rattachée à un projet de test.

L’interface Orq utilise :

* POST /v3/rpc/platform/orq.platform.v1.ApiKeysService/CreateApiKey
* Format binaire Protobuf, réponse application/proto.
* HTTP 200.

Elle utilise donc une API différente de notre REST V2.

Recherche le contrat compatible avec notre instance, notamment les différences entre V2 et V3 et le rôle de project_scope.

Privilégie une API officiellement supportée avec notre Management Key. N’utilise jamais de token de session navigateur ni d’API interne non supportée.

Si tu identifies une solution compatible, implémente-la, teste-la et poursuis directement la qualification dans le périmètre autorisé. Sinon, identifie précisément la limitation fournisseur.

Aucun fallback ALL. Actualise la mémoire projet et ne commence pas les Budgets.