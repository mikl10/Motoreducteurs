# Équivalences motoréducteurs

Outil web pour trouver l'équivalent d'un motoréducteur ou d'un réducteur entre SEW, Nord, Bonfiglioli, Motovario et les réducteurs génériques NMRV (Leroy Merlin, Sermes…), et vérifier si les **fixations de sortie** sont compatibles.

Le site est publié avec GitHub Pages : `https://mikl10.github.io/Motoreducteurs/`

## Ce que fait la page

- **Calcul** : puissance, vitesse, facteur de service → rapport, couple, taille proposée par marque.
- **Décodeur** : colle une désignation (ex. `KA47 DRN90L4`, `VF49 F1 28 P71 B14`) → type, taille, moteur.
- **Comparateur de fixations** : pour un réducteur en place, indique chez chaque marque le modèle de couple équivalent et celui qui a le même diamètre d'arbre (plein k6 / creux H7), avec la clavette DIN 6885.
- **Catalogue** : une fiche par marque et par série, avec photo ou schéma.

## Ajouter des photos

Déposer des fichiers **.jpg** dans le dossier `images/` :

| Nom du fichier | Utilisé pour |
|---|---|
| `images/<id>.jpg` | un modèle précis, ex. `images/sew-k47.jpg`, `images/bonfiglioli-vf49.jpg` |
| `images/<marque>-<serie>.jpg` | toute une série, ex. `images/sew-k.jpg`, `images/bonfiglioli-vf-w.jpg`, `images/nord-si-universel.jpg`, `images/generique-nmrv-rv-nmrv.jpg` |

L'`id` de chaque modèle est dans `data/modeles.json`. Sans photo, la page affiche un schéma du type de réducteur.
N'utilisez que des photos que vous avez le droit de publier (vos propres photos, ou images autorisées par le fabricant).

## Compléter les cotes mécaniques

Toutes les données sont dans `data/modeles.json` (un modèle par ligne) :

```json
{"id":"sew-k47","marque":"SEW","serie":"K","type":"cone","taille":"K47","mn":400,
 "plein":30,"creux":35,
 "bride":{"p":160,"m":130,"n":110,"s":9},
 "pattes":{"a":0,"b":0,"trous":0},
 "h":0,
 "source":"catalogue"}
```

- `mn` : couple nominal de sortie (Nm) ; `plein` / `creux` : Ø d'arbre de sortie (mm).
- `bride` : `p` Ø extérieur, `m` entraxe des trous, `n` Ø de centrage, `s` Ø des trous. Quand deux modèles ont une bride renseignée, le comparateur indique si elle est identique.
- `pattes`, `h` (hauteur d'axe) : à remplir de la même façon.
- `source` : `indicatif` (ordre de grandeur à vérifier) ou `catalogue` (valeur vérifiée).

**Les valeurs fournies au départ sont indicatives** : vérifiez-les dans les catalogues des fabricants avant toute commande.

`type` : `coax` coaxial, `par` arbres parallèles, `cone` orthogonal conique, `vish` roue et vis + hélicoïdal, `vis` roue et vis.

## Tester en local

```
python3 -m http.server
```
puis ouvrir http://localhost:8000 (la page lit le JSON, elle ne fonctionne pas en double-cliquant sur le fichier).

## Noms des photos de série

- `images/sew-r.jpg`
- `images/sew-f.jpg`
- `images/sew-k.jpg`
- `images/sew-s.jpg`
- `images/sew-w-spiroplan.jpg`
- `images/nord-nordbloc-1.jpg`
- `images/nord-arbres-paralleles.jpg`
- `images/nord-orthogonal.jpg`
- `images/nord-roue-et-vis-helicoidal.jpg`
- `images/nord-si-universel.jpg`
- `images/bonfiglioli-c.jpg`
- `images/bonfiglioli-f.jpg`
- `images/bonfiglioli-a.jpg`
- `images/bonfiglioli-vfr-wr.jpg`
- `images/bonfiglioli-vf-w.jpg`
- `images/motovario-nmrv.jpg`
- `images/motovario-pc-nmrv.jpg`
- `images/generique-nmrv-rv-nmrv.jpg`
- `images/generique-nmrv-pc-nmrv.jpg`
