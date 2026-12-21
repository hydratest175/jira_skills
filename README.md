Je valide la simplification proposée.

Notre architecture cible repose désormais sur un Orq initialement vierge de projets et sur le LMC comme unique point de création des projets Orq.

Intègre cette décision dans la mémoire projet et adapte le design Project en conséquence. Ne développe aucun mécanisme d’adoption par nom ni nouvelle migration d’attestation.

J’autorise le contrat dormant minimal entre Project et le futur Parent/Activity dès INT-3. Conserve la réservation durable, la corrélation exacte du résultat CREATE, la vérification ciblée par ID, l’idempotence, le verrouillage et la réconciliation sans rejeu aveugle.

Qualifie localement ce design sous l’hypothèse explicite d’exclusivité du LMC. La vérification effective de cette exclusivité et de l’état initial d’Orq sera un prérequis bloquant avant toute activation réelle du provisioning, et non avant la poursuite d’INT-3.

Une fois Project qualifié localement, enchaîne Identity, Budget, Models, Agents et la qualification cumulée conformément au GO précédent.

Respecte les contraintes existantes concernant le main, les migrations, les workspaces et la préproduction. Aucun appel réel à Orq ni activation de Temporal. Ne commence pas INT-4 sans mon autorisation.