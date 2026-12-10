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
2. `02-equations` : équations du 1er et du 2e degré, de degré supérieur (à venir)
3. `03-inequations` : intervalles, inéquations (à venir)
4. `04-systemes` : systèmes d'équations linéaires (à venir)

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
