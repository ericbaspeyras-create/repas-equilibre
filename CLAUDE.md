# Repas équilibré : consignes pour Claude

- Appli web d'une seule page, sans outil de construction : tout est dans `index.html`. `sw.js` gère le mode hors ligne.
- Mise en ligne par GitHub Pages à chaque envoi sur `main` : https://ericbaspeyras-create.github.io/repas-equilibre/
- Garder tous les chemins relatifs. L'adresse est partagée avec d'autres applis : ne toucher qu'aux caches `repas-…` et aux clés `repas-…`.
- À chaque modification, augmenter le numéro dans `sw.js` (`const C='repas-vN'`).
- `PR`, `AC`, `KN` et `build()` : « Mon idée de plat », recettes construites pour le Companion et la friteuse à air. `parse()` lit une recette collée. Plats gardés dans `P.mine`.
- `ING` : ingrédients, magasin, calories, rendement à la cuisson. `D` : plats. `G` : 4 heures. `score` : règles des propositions.
- Pages : `drawDay()` (menu du jour, décongélation, pois chiches à tremper), semaine, courses, `drawCook()` (séance de cuisine), objectif. `W.e` mangé, `W.k` cuisiné, `W.f` fromage au lieu du yaourt.
- Menus de 7 jours à partir de n'importe quel jour : la clé `repas-AAAA-MM-JJ` est le jour de départ, l'indice 0 à 6 compte depuis ce jour, `J` est recalé par `load()`. `W.b` : jours entre la cuisine et le départ (0, 1 ou 2). `fg()` : réfrigérateur 3 jours après la cuisine, sinon congélateur. `ask()` et `startV()` : question à l'ouverture. Jamais de jour fixe (dimanche, lundi) dans les textes.
- `P.f` : profil de la deuxième personne (page Objectif, « Ma femme »), saisi sur le téléphone. Pas d'objectif de perte de poids pour elle.
- `reps()` : ingrédients repris dans la semaine, évités par `score()`. `BASE` : pain, laitages et condiments, non comptés.
- Ingrédients refusés, à ne jamais ajouter : champignons, boulgour, quinoa, cabillaud, crevettes, lapin, pintade, foies de volaille, maquereau, dorade, calamars, blettes, chou rouge, artichauts, blé tendre, polenta, sarrasin.
- `bilan()` : affiché dans Semaine dès que tous les plats sont validés. `range()` : fourchette de calories. `fixes()` : nombre minimum de changements, plats choisis compris, appliqués seulement si la personne accepte.
- Pas assez de calories : `quant()` garde les plats et augmente la grande part (`W.m[repas]={id,q}`, 50 % au maximum, annulé si le plat change). Trop : `fixes()` propose d'autres plats. Utiliser `un(W,s)` pour les parts d'un repas et `gk(W,s)` pour ses calories.
- Étiquette `x` : plat seulement sur demande. `W.p` : plat choisi par la personne.
- Tout en français, sans anglicismes, avec c. à café et c. à soupe. Téléphone Android : textes courts, gros boutons.
- Règle d'or : une viande ou un poisson et un seul accompagnement, le moins d'ingrédients possible. Au moins un plat d'œufs et une seule charcuterie par semaine.
- Le dépôt est public : ne jamais y mettre l'âge, le poids ou des informations de santé d'une personne.
- Ne jamais promettre une perte de poids : toujours parler d'estimation.
