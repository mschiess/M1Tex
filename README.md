# Cours de Mathématiques — 1MA

Ce dépôt contient les sources LaTeX ainsi que les figures TikZ du cours de mathématiques destiné aux étudiants de Mathématiques au collège de Genève en première année.

##  Structure du projet

```text
.
├── mainM1.tex            # Fichier principal : cours complet (inclut les 11 chapitres)
├── mainM1.pdf            # Cours compilé
├── preambule.tex         # Préambule commun : paquets, macros, encadrés, configuration TikZ
├── 01-calcullitteral/    # Partie 1 — Algèbre
│   ├── calcullitteral.tex    # Contenu du chapitre (inclus dans mainM1.tex)
│   ├── chapitre01.tex        # Compilation de ce chapitre seul
│   ├── reponses.tex          # Solutions courtes (générées à la compilation)
│   ├── corriges.tex          # Corrigés détaillés (générés à la compilation)
│   └── tikz/                 # Figures TikZ du chapitre seul (générées)
├── 02-equations/
├── 03-inequations/
├── 04-systemes/
├── 05-fonctions/         # Partie 2 — Fonctions
├── 06-affines/
├── 07-quadratiques/
├── 08-particulieres/
├── 09-triangle/          # Partie 3 — Géométrie
├── 10-cercles/
├── 11-trigo/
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

### Un chapitre seul
Chaque chapitre peut être compilé indépendamment du cours complet, avec le même préambule et la même numérotation (chapitre, définitions, exercices). On compile depuis le dossier du chapitre ; le PDF y est créé :

```bash
cd 07-quadratiques
pdflatex --shell-escape chapitre07.tex
pdflatex --shell-escape "\def\VersionProf{}\input{chapitre07}"
```

Les réponses et corrigés sont écrits dans le dossier du chapitre (`reponses.tex`, `corriges.tex`), les mêmes fichiers que pour `mainM1.tex`. Les figures TikZ du chapitre seul sont externalisées dans le `tikz/` du dossier (TeX ne peut pas écrire dans un dossier parent). Les renvois vers un autre chapitre s'affichent « ?? » dans un chapitre seul (par exemple le théorème de Viète cité au chapitre 7).

| Fichier | Chapitre |
|---|---|
| `01-calcullitteral/chapitre01.tex` | 1. Révision des notions de base d'algèbre |
| `02-equations/chapitre02.tex` | 2. Équations polynomiales et factorisation |
| `03-inequations/chapitre03.tex` | 3. Les inéquations |
| `04-systemes/chapitre04.tex` | 4. Systèmes d'équations linéaires |
| `05-fonctions/chapitre05.tex` | 5. Généralités sur les fonctions |
| `06-affines/chapitre06.tex` | 6. Fonctions affines |
| `07-quadratiques/chapitre07.tex` | 7. Fonctions de degré 2 |
| `08-particulieres/chapitre08.tex` | 8. Autres fonctions particulières |
| `09-triangle/chapitre09.tex` | 9. Géométrie du triangle |
| `10-cercles/chapitre10.tex` | 10. Cercles et éléments de cercle |
| `11-trigo/chapitre11.tex` | 11. Trigonométrie dans le triangle |

### Sans compilation des figures
Si vous avez déjà les PDF des figures dans le dossier `tikz/` et que vous ne souhaitez pas utiliser `--shell-escape`, modifiez la ligne suivante dans `preambule.tex` :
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
