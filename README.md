# Cours de Mathématiques — 1MA

Ce dépôt contient les sources LaTeX ainsi que les figures TikZ du cours de mathématiques destiné aux étudiants de Mathématiques au collège de Genève en première année.

##  Structure du projet

```text
.
├── mainM1.tex            # Fichier principal du document (préambule, macros, configuration TikZ)
├── mainM1.pdf            # Cours compilé
├── calcullitteral.tex    # Partie 1 — Algèbre
├── equations.tex
├── inequations.tex
├── systemes.tex
├── fonctions.tex         # Partie 2 — Fonctions
├── affines.tex
├── quadratiques.tex
├── particulieres.tex
├── triangle.tex          # Partie 3 — Géométrie
├── cercles.tex
├── trigo.tex
├── fiches/               # Fiches d'autonomie : dossiers, corrections et évaluations (voir fiches/README.md)
├── tikz/                 # Dossier contenant les figures TikZ compilées (PDF)
├── images/               # Dossier contenant les images au format png, jpg ou pdf
└── README.md             # Ce fichier de présentation
```

##  Prérequis

Pour compiler ce document localement, vous aurez besoin d'une distribution LaTeX complète :

* **Linux :** `texlive-full`

##  Compilation

Ce projet utilise la bibliothèque `tikz` avec l'option **`external`** pour accélérer le temps de compilation. L'option `--shell-escape` est donc requise.

### Via le terminal
Assurez-vous que le dossier `tikz/` existe à la racine du projet, puis exécutez (deux fois, pour la table des matières, les réponses et les corrigés) :

```bash
pdflatex --shell-escape mainM1.tex
```

### Versions du cours
Les versions enseignant (corrigés détaillés, exemples complétés) et MA2 (parties marquées *) se choisissent depuis la ligne de commande :

```bash
pdflatex --shell-escape "\def\VersionProf{}\input{mainM1}"
pdflatex --shell-escape "\def\VersionProf{}\def\VersionMA{}\input{mainM1}"
```

### Sans compilation des figures
Si vous avez déjà les PDF des figures dans le dossier `tikz/` et que vous ne souhaitez pas utiliser `--shell-escape`, modifiez la ligne suivante dans `mainM1.tex` :
```latex
\tikzexternalize[mode=only graphics, prefix=tikz/]
```

### Fiches d'autonomie
Les fiches se compilent séparément, sans `--shell-escape`, depuis le dossier de chaque thème (`fiches/01-expressions`, …). Les instructions sont dans [`fiches/README.md`](fiches/README.md).

##  Contribution et Signalement d'erreurs

Si vous repérez une coquille, une erreur de calcul ou un problème d'affichage dans un schéma :
1. Ouvrez une **Issue** sur ce dépôt en précisant le numéro de page ou le chapitre concerné.
2. Ou proposez directement une correction via une **Pull Request**.

## Licence

Ce support de cours est mis à disposition sous licence [Creative Commons BY-NC-SA 4.0](https://creativecommons.org) *(Utilisation non commerciale, partage dans les mêmes conditions)*.
