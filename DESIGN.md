# DESIGN — Courses (Bourogne)

Direction validée le 19/12/2026 : **signalétique de rayon**.

L'app sert surtout en magasin, téléphone en main. Elle emprunte donc ses codes aux panneaux de rayons et à la signalétique suisse (Otl Aicher) : on doit trouver « Frais » ou « Sec » d'un coup d'œil, comme on repère un rayon.

## Principe de composition

- Chaque zone s'ouvre sur un **bandeau plein**, comme un panneau de rayon : le nom de la zone à gauche, en très gros, et le nombre d'articles restants à droite.
- Les articles sont des **lignes entre deux filets**. Pas de cartes ni de conteneurs bordés pour chaque information.
- La grille est visible : des filets d'encre de 1 px structurent l'en-tête, les onglets, les formulaires et la séparation des colonnes.
- Asymétrie : le texte des onglets et des bandeaux est aligné à gauche, le nombre est poussé à droite.

## Typographie

| Rôle | Police | Pourquoi |
|---|---|---|
| Titrage (titre, onglets, bandeaux, chiffres, boutons principaux) | **Benz Grotesk** Heavy (`Benz Grotesk.ttf`, graisse unique 800) | Police déjà choisie pour le projet, assez lourde pour un panneau |
| Texte (articles, méta, champs) | **Helvetica Neue** → Helvetica → Arial | Référence directe au graphisme suisse ; présente sur iPhone et Mac, rien à charger |

Jamais de Benz Grotesk en texte courant : elle n'existe qu'en Heavy.

## Couleurs (aplats, jamais de dégradé)

| Jeton | Valeur | Usage |
|---|---|---|
| `--bg` | `#ECECE8` | Fond (gris neutre, jamais de `#fff`) |
| `--paper` | `#F6F6F3` | Champs de saisie, cases |
| `--ink` | `#161616` | Texte, filets de structure, onglet actif |
| `--ink-2` | `#55554F` | Texte secondaire (6,3:1 sur le fond) |
| `--line-soft` | `#C4C4BD` | Filets entre les articles |
| `--frais` | `#1F4FA8` | Bandeau Frais, focus clavier |
| `--sec` | `#E3AE1E` | Bandeau Sec (texte encre) |
| `--alerte` | `#C8321E` | Ruptures et stock bas, **uniquement** |

Rayons (petits carrés de couleur, toujours accompagnés du libellé) : fruits et légumes `#2F7D3A`, viande et poisson `#8E2C3A`, crèmerie `#9CB9DA`, boulangerie `#A8692F`, boissons `#2A8C9E`, épicerie `#D9822B`, surgelés `#86CFE0`, maison `#6A4F9C`, autre `#8A8A84`.

## Règles

- Angles droits partout. Aucun `border-radius`.
- Pas d'ombre, de flou, de glassmorphism ni d'animation en boucle.
- Pas d'emojis dans l'interface. Les rayons s'identifient par un carré de couleur et un mot.
- Zones tactiles de 44 px minimum (cases, −/+, supprimer).
- Focus visible : contour de 3 px `--frais`.
- `prefers-reduced-motion` : aucune transition.
