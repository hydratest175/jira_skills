Corrige le problème identifié concernant le parser Agents et le champ model retourné sous forme d’objet par Orq.

Ne te limite cependant pas à ce champ.

Compare intégralement les parsers Agents CREATE, GET, LIST, PATCH et Versions avec les réponses réelles conservées dans les preuves AGENT-Q0, CONT-Q et le Mock LMC.

Vérifie tous les champs, leurs types, leur structure, les champs optionnels, les identifiants, les versions et les dépendances orchestrateur/spécialistes.

Adapte les fixtures et les tests pour qu’ils reproduisent fidèlement les véritables réponses Orq. Je ne veux pas découvrir une nouvelle erreur de parsing au prochain APPLY.

Vérifie également que l’identifiant candidat d’une ressource créée peut être conservé de manière sûre même si la validation complète de son manifest échoue, sans promouvoir prématurément son mapping comme valide.

Concernant mon projet actuel :

* Recherche en lecture seule les deux spécialistes potentiellement déjà créés.
* Vérifie leur ownership, leur identité exacte et leur configuration.
* Réconcilie leurs mappings lorsque les preuves sont suffisantes.
* Ne rejoue aucun CREATE à l’aveugle.
* Prépare la reprise automatique permettant de réutiliser les spécialistes existants et de provisionner uniquement les ressources et versions manquantes.

Qualifie également la création et la confirmation de l’orchestrateur contre les véritables contrats de réponse Orq avant de me demander de refaire un test.

Préserve l’ensemble des ressources déjà provisionnées, le lancement autonome du LMC et toutes nos contraintes précédentes.

Corrige directement les défauts locaux, effectue les tests ciblés nécessaires et mets à jour la mémoire projet.

Aucune nouvelle mutation Orq distante sans autorisation.

Je veux ensuite pouvoir relancer le LMC et cliquer sur APPLY depuis le même projet, sans intervention intermédiaire de ta part.