# DESIGN — Courses (Bourogne)

Direction choisie le 22/12/2026 d'après l'inspiration envoyée par Nina (capture d'une app bancaire mobile) : **vert pétrole et menthe, formes douces**.

Elle remplace la direction « signalétique de rayon » (angles droits, filets noirs), jugée pas belle. Les arrondis et la barre flottante viennent d'une demande explicite. Ils l'emportent sur les règles anti-slop par défaut pour ce projet.

## Principe de composition

- C'est une app de téléphone : une colonne, et une **barre d'onglets flottante en bas** (Liste, Recettes, Stock). L'onglet actif est posé sur un rond menthe.
- Chaque onglet s'ouvre sur une **carte résumé crème** : un libellé, un grand chiffre (articles à prendre, recettes, articles en stock), une légende grise et un bouton gélule.
- Le stock bas s'affiche dans une **carte presque noire**, avec le nombre surligné en menthe et des gélules menthe pour ajouter un article en un geste.
- Les listes vivent dans des **panneaux clairs très arrondis** : une pastille ronde pour l'icône de la zone, le titre, puis un compteur en gélule. Les lignes sont séparées par un filet en retrait, aligné sur le texte.
- Sur ordinateur (960 px et plus), deux colonnes : la carte résumé et les formulaires à gauche (collés en haut au défilement), les listes à droite.

## Typographie

Police système : SF Pro sur iPhone et Mac, Roboto sur Android. C'est la police native des téléphones de la famille, celle de l'app d'inspiration, et il n'y a rien à charger. Graisses : 700 pour les titres, 600 pour le grand chiffre et les boutons, 500 pour les noms d'articles. Chiffres tabulaires pour les quantités.

Benz Grotesk n'est plus utilisée : elle était trop lourde pour ce style.

## Couleurs

| Jeton | Valeur | Usage |
|---|---|---|
| `--bg` | `#F2F3EE` | Fond (jamais de `#fff`) |
| `--panel` | `#FAFAF7` | Panneaux, champs, gélules de rayon |
| `--cream` / `--cream-2` | `#EEE9E0` / `#E3DDD2` | Carte résumé et son bouton |
| `--green` | `#17463F` | Boutons ronds, bouton principal, article coché, pastille « Pris » |
| `--mint` / `--mint-strong` | `#C8EEE2` / `#A3E4D1` | Sélection (onglet, rayon), surlignage, gélules de la carte sombre |
| `--dark` | `#151917` | Carte stock bas |
| `--ink` / `--ink-2` | `#13201D` / `#5A6561` | Texte / texte secondaire (au moins 5:1) |
| `--alerte` sur `--alerte-bg` | `#B93A26` sur `#F7E0DA` | Rupture |
| `--warn` sur `--warn-bg` | `#855708` sur `#F4E8CF` | Stock bas |

Ingrédients d'une recette comparés au stock : l'état s'écrit en gras et en couleur, toujours en toutes lettres. « Plus rien » en `--alerte`, « Stock bas » en `--warn`, « En stock » en `--teal` (`#2C7A6B`, 4,9:1 ; le vert `--ok` n'atteint que 3,4:1 sur un panneau et reste réservé au point de synchronisation), « Déjà sur la liste » en `--green` avec une pastille ronde menthe à la place du bouton +. « Pas dans le stock » reste en texte secondaire. Pas de case à cocher ici : dans la liste, une case cochée veut dire « pris ».

Rayons : une petite pastille ronde de couleur, toujours accompagnée de son nom. Dans la liste, les articles sont groupés par rayon, dans l'ordre du magasin : la pastille et le nom servent de sous-titre au groupe, avec le nombre d'articles. Ce qui est coché descend dans « Déjà pris ». « Rayon » sous un article ouvre le menu natif du téléphone pour le ranger ailleurs ; il passe en vert (« Choisir le rayon ») quand l'app n'a pas deviné.

## Formes

- Cartes : rayon de 28 px. Panneaux : 24 px. Champs : 16 px. Boutons et étiquettes : gélules (`999px`). Boutons d'action et cases à cocher : cercles.
- Pas d'ombre, sauf une ombre légère sous la barre d'onglets, parce qu'elle flotte au-dessus du contenu.
- Icônes : trait fin (1,8), dessinées dans la page, réservées à la navigation et aux actions. Jamais en illustration, jamais d'emojis.

## Qualité

- Zones tactiles de 40 à 48 px. Les cases à cocher sont de vrais boutons (`role="checkbox"`).
- Focus visible : contour de 3 px `--teal` (`#2C7A6B`).
- `prefers-reduced-motion` : aucune transition.
