# Et, dans la salle suivante

Une machine de bande dessinée aléatoire de **Martin Guillaumie**.

**Lire la BD : https://guillaumiemartin-lgtm.github.io/et-dans-la-salle-suivante/**

![Exemple de bande générée](apercu.png)

Le lecteur choisit de monter, d'avancer ou de descendre. À chaque choix, la page tire au sort ce qui attend le barbare dans la salle suivante (combat, piège, coffre, rencontre, boss, princesse ou rien du tout) et compose les cases à partir de dessins faits à la main. Chaque histoire est unique.

## Le projet

La première version a été créée en 2014 avec Processing, dans le cadre d'un diplôme à l'École supérieure d'art et de design. Elle ne s'affichait pas sur un écran : la BD s'imprimait au fur et à mesure des choix du lecteur. Cette version web cherche à retrouver cette expérience, avec une bande de papier qui se déroule entre deux rouleaux.

## Commandes

- Boutons ou flèches haut, droite et bas : choisir où aller
- Flèche gauche, molette, souris ou doigt : revenir en arrière sur la bande
- « Enregistrer » : garder toute l'histoire en une longue image horizontale

## Les fichiers

- `index.html` : la page et tout le programme, sans dépendance ni étape de construction
- `dessins/catalogue.json` : la liste des dessins et leurs dimensions
- `dessins/*.json` : les dessins vectoriels, regroupés par thème, et les textures

Les chances de chaque événement se règlent en haut du script, dans `CHANCES`.

Pour l'essayer sur son ordinateur : `python3 -m http.server` dans ce dossier, puis ouvrir http://localhost:8000.

## Crédits

Dessins, textes et concept : Martin Guillaumie. Police : Sanfourche. Version web réalisée avec Claude.
