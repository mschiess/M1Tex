# Fiches d'autonomie — Algèbre (1MA)

Version du cours M1 à travailler en autonomie, pour des classes hétérogènes.
Chaque thème contient trois dossiers de difficulté croissante (parcours
progressif) ; chaque dossier se termine par une évaluation de 45 minutes.

| Dossier | Niveau | Contenu |
|---|---|---|
| `dossierN.tex` | ★ / ★★ / ★★★ | objectifs, théorie, exemples résolus, exercices, bilan |
| `dossierN-correction.tex` | — | réponses et corrigés détaillés du dossier N |
| `evaluationNA.tex`, `evaluationNB.tex` | — | versions A et B, 30 points, réussite à 16,5 points (55 %) ; corrigé et barème en version prof |

## Thèmes

1. `01-expressions` :
   - dossier 1 (★) : calcul littéral, polynômes, identités remarquables, premières factorisations ;
   - dossier 2 (★★) : développer et factoriser au maximum (niveau des évaluations 1MA) ;
   - dossier 3 (★★★) : factorisations difficiles, changement de variable, regroupement,
     identités du 3e degré, identification, démonstrations.
2. `02-equations` :
   - dossier 1 (★) : vocabulaire, équations du 1er degré (fractions, cas particuliers),
     équations-produits, $x^2=a$, mise en équation ;
   - dossier 2 (★★) : équations longues et littérales, résolution par factorisation,
     formule du discriminant, factorisation par $\Delta$, problèmes du 2e degré ;
   - dossier 3 (★★★) : changement de variable, 3e degré (regroupement, identification),
     complétion du carré, somme et produit des solutions, paramètres, problèmes.
3. `03-inequations` :
   - dossier 1 (★) : intervalles, réunion/intersection/différence, inéquations du 1er degré ;
   - dossier 2 (★★) : doubles inéquations, tableau des signes, inéquations du 2e degré
     et de degré supérieur ;
   - dossier 3 (★★★) : inéquations-quotients, systèmes d'inéquations, paramètres.
4. `04-systemes` :
   - dossier 1 (★) : systèmes 2×2 (triangulés, combinaison, substitution, cas particuliers),
     problèmes ;
   - dossier 2 (★★) : 2×2 avec fractions et racines, systèmes 3×3, interprétation, problèmes ;
   - dossier 3 (★★★) : méthode de Cramer, paramètres, systèmes non linéaires.

## Compilation

Depuis le dossier du thème (le préambule commun est `../preambule-fiches.tex`) :

    pdflatex dossier1.tex                                   # dossier élève
    pdflatex dossier1-correction.tex                        # réponses + corrigés (après dossier1)
    pdflatex evaluation1A.tex                               # évaluation, version élève
    pdflatex "\def\VersionProf{}\input{evaluation1A}"       # évaluation, corrigé et barème
    pdflatex "\def\VersionMA{}\input{dossier3}"             # parties * (MA2)

Compiler deux fois (réponses et nombre de pages). Les fichiers
`dossierN-reponses.tex` et `dossierN-corriges.tex` sont générés à la
compilation : ne pas les versionner.
