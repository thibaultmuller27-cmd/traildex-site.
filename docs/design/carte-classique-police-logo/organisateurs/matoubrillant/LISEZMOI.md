# Cartes d'organisateurs : fichiers pour MatouBrillant (impression en série)

Préparés selon la fiche « Jeux de cartes, préparer son fichier » de MatouBrillant (03/12/2026).

| Exigence MatouBrillant | Ces fichiers |
|---|---|
| PDF, 300 dpi | PDF ; recto 347 dpi, verso 694 dpi |
| CMJN (pas RVB) | CMJN (conversion Ghostscript, profil CMJN générique) |
| Fond perdu 3 à 5 mm | 3 mm (page 69 × 94 mm pour une carte 63 × 88) |
| Rien à moins de 3 mm du bord | OK sauf le logo en haut à gauche (≈ 2,2 mm) et l'étiquette du prénom (≈ 2,8 mm) |
| Un seul PDF, une face par page, recto puis verso | Oui : page 1 recto, page 2 verso, un PDF par organisation |
| Un PDF avec et un sans repères | `_avec-reperes` (traits de coupe) et `_sans-reperes` |

- **Dos sans cadre** (demande de Thibault, 03/12/2026) : le cadre arc-en-ciel, le filet blanc et les étoiles des coins du dos holo sont retirés pour l'impression, aucune ligne près du bord ne peut trahir un écart de coupe. Fond en dégradé violet → vert (version « C », choisie par Thibault le 03/12/2026) ; logo holo, étoiles et devise inchangés. Source : `verso-sans-cadre.svg` (dérivé de `docs/design/logo-dnf-cards/holo/source/verso.svg`).
- **Coins :** sans cadre au dos, le standard de 6 mm passe aussi ; 4 mm (le plus petit rayon proposé par le configurateur MatouBrillant : 4, 6 ou 10 mm) reste le plus sûr pour le logo du recto (voir `BAT-controle_coupe-3-5mm.jpg` : ligne rose = découpe à 3,5 mm, ligne bleue = marge de 3 mm).
- Rectos repris de l'aperçu validé (`../apercu.png`, carte « Marathon du Donon » et « Légende du Graoully ») ; seule la ligne prénom / N° a été remontée d'environ 1 mm pour la marge de sécurité. Les sources complètes (données, tracés) ne sont plus dans le dépôt : pour une nouvelle version, il faut refaire la carte.
- Les couleurs néon et holo perdent un peu d'éclat en CMJN : prendre l'option **BAT numérique**.
- Rien n'a été envoyé : c'est Thibault qui passe commande.

## Carte standard (identique pour tous les participants), 08/12/2026

`DNF-Cards_Legende-du-Graoully_STANDARD_recto-verso_{sans,avec}-reperes.pdf` : format Pokémon 63 × 88 mm, sans prénom, chrono ni numéro. L'étiquette du prénom devient « FINISHER » et le chrono devient « ÉDITION 2027 ». Aperçu : `apercu_Legende-du-Graoully_standard.jpg`. Source : `source-standard/` (recto retouché `base.png` + textes ajoutés par `card.html`, police `../../glyphs.js`).

Fond perdu des rectos classiques : obtenu en prolongeant les bords (plus de reflet en miroir qui recopiait des morceaux d'éléments dans le fond perdu).

## Prix relevés sur le configurateur (08/12/2026)

Produit « Cartes et jeux 100% personnalisés » (matoubrillant.fr/product/cartes-personnalises), 6,3 × 8,8 cm, recto verso, couleurs, couché mi-mat 350 g, pelliculage mat recto verso, coins 4 mm, sous film par lot, livraison incluse, délai J+8. Prix affichés comme HT ; le BAT numérique (+10 €) semble s'ajouter à part. À reconfirmer sur le site au moment de commander.

| Commande | Prix (J+8) | Par carte |
|---|---|---|
| 100 cartes identiques (100 jeux × 1) | 110,01 € | 1,10 € |
| 200 cartes identiques (200 jeux × 1) | 122,98 € | 0,61 € |
| 300 cartes identiques | 135,07 € | 0,45 € |
| 400 cartes identiques | 147,86 € | 0,37 € |
| 50 cartes toutes différentes (1 jeu × 50) | 113,33 € | 2,27 € |
| 100 cartes toutes différentes (1 jeu × 100) | 128,99 € | 1,29 € |
| 120 cartes toutes différentes (maximum par jeu) | 135,26 € | 1,13 € |

J+6 : environ +20 % ; J+3 : environ +40 %. Sans pelliculage : environ −14,60 € (200 identiques). Pelliculage brillant : environ −1,80 €. Sous film unitaire : environ +1,80 €.
