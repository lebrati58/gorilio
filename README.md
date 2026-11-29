# GORILIO

Remake web de **GORILLAS.BAS** (QBasic, MS-DOS, 1991), dans un seul fichier `index.html` : pas de dépendance, pas de build.
Le même jeu est rendu dans **5 époques graphiques**, pour montrer l'évolution de la technologie.

Jouer : https://lebrati58.github.io/gorilio/

## Les époques
| Année | Technologie | Ce qui change à l'écran |
|---|---|---|
| 1981 | IBM PC · CGA | 4 couleurs, gros pixels, bips du haut-parleur PC |
| 1991 | MS-DOS · EGA | 16 couleurs : la version originale |
| 1995 | Windows 95 · VGA | 256 couleurs, ciel en dégradé, immeubles en relief |
| 2000 | Flash | dessin vectoriel lissé, nuages qui suivent le vent, soleil cartoon |
| 2006 | **3D temps réel** | polygones low-poly, textures basse résolution, lumière simple, débris physiques |
| 2026 | **Jeu mobile cartoon** (style Castle Busters) | contours épais, ciel ardoise et neige, montagnes, collines et sapins en parallaxe, tours de pierre à créneaux, explosions en étoile, débris de pierre qui rebondissent, nuages de fumée, caméra qui suit la banane et zoome sur l'impact, boutons-cartes |

- La 3D de 2006 utilise Three.js (chargé depuis jsDelivr). Sans WebGL, le jeu repasse automatiquement en rendu 2D.
- **Mode Évolution** (par défaut) : 6 manches, une par époque. Celui qui gagne le plus de manches l'emporte.
- Le bouton **⏩** (ou la touche **E**) change d'époque à tout moment, sur la même ville.

## Défense et déplacement (nouveau)
À ton tour, tu choisis **une** action : lancer une banane, **Bouclier** (touche B) ou **Se déplacer** (touche D, puis ◀ ou ▶).
- **Bouclier :** une bulle qui arrête le prochain tir adverse, ou te sauve d'une explosion trop proche.
- **Se déplacer :** tu sautes sur l'immeuble voisin.
- **Esquive :** pendant le tir adverse, le bouton ESQUIVE (ou la touche Espace) te fait sauter sur l'immeuble voisin en plein vol de la banane.
- Bouclier, déplacement et esquive : **1 fois chacun par manche**. Les pastilles à côté du nom montrent ce qu'il reste à chaque joueur.
- L'ordinateur s'en sert aussi.

## Jouer
- À ton tour, tape l'**angle** (0–90, jusqu'à 180 pour un lob en arrière) puis Entrée, ensuite la **vitesse** (1–200) puis Entrée.
- Entrée sur un champ vide reprend ta dernière valeur.
- Sur mobile, un pavé numérique s'affiche. Échap : retour au menu.
- La gravité est réglable (9,8 par défaut), le vent est aléatoire, les bananes creusent les immeubles et le soleil fait une tête surprise s'il est touché.
- Un gorille touché par l'explosion est éliminé, et l'autre fait sa danse de la victoire.
- Il y a aussi un mode « Joueur 2 = ordinateur ».
