Cause identifiée : Orq retire le newline final
dans instructions et system_prompt.

Normalise les prompts des trois agents à leur
chargement avec rstrip("\n"), avant construction
du payload et calcul du hash.

Préserve le reste du contenu et tous les contrôles
d'agent_matches().

Ajoute un test de non-régression reproduisant
la réponse Orq observée.

Redéploie localement et fournis le diff.
Aucune autre modification. Aucun commit M5.