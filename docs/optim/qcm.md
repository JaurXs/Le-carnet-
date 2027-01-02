# QCM d'entraînement · tout le cours (40 questions)

*Optimisation stochastique · à faire à la fin, chronométré : 40 min, 1 min par question, sans les fiches · puis « Vérifier » et relire la fiche de chaque erreur*

:::box
**Mode d'emploi**

Les questions mélangent les cinq fiches, dans le désordre, comme le jour J. Elles ne reprennent pas mot pour mot les contrôles express des fiches. Note ton score ; dimanche, refais seulement celles que tu as ratées.
:::

## Le QCM

:::qcm Entraînement · 40 questions
1. Le gradient ∇f(w) indique…
a) la direction de plus forte baisse de f
b) la direction de plus forte hausse de f
c) le minimum de f
d) la courbure de f
= b · On descend donc dans le sens −∇f. (Fiche 1)
2. Taux d'apprentissage très grand : risque principal ?
a) convergence trop lente
b) dépasser le minimum, osciller, diverger
c) rester bloqué dans un point selle
d) aucun
= b · (Fiche 1)
3. f(x) = x², x₀ = 5, α = 0,1. Valeur de x après 2 itérations ?
a) 4
b) 3,2
c) 2,56
d) 3
= b · x ← 0,8x : 5 → 4 → 3,2. (Fiche 1, TD 1)
4. f(x, y) = (x − 2)² + (y + 1)², départ (0, 0), α = 0,1. Premier point obtenu ?
a) (0,4 ; −0,2)
b) (−0,4 ; 0,2)
c) (0,2 ; −0,1)
d) (4 ; −2)
= a · ∇f(0,0) = (−4, 2). (TD 1)
5. f(x) = x⁴ − 3x³ + 2 : la descente partant de x₀ = 0,5 avec α = 0,01 converge vers…
a) x = 0
b) x = 9/4
c) x = 3
d) elle diverge
= b · f'(x) = x²(4x − 9) ; 0 n'est pas un minimum (point d'inflexion). (TD 1)
6. Quel critère n'est PAS un critère d'arrêt du cours ?
a) ‖∇f‖ < ε
b) |f(w_{t+1}) − f(w_t)| < ε(1 + |f(w_t)|)
c) nombre maximal d'itérations T
d) f(w) < 0
= d · (Fiche 1)
7. Le sous-différentiel de |x| en 0 est…
a) {0}
b) {−1, 1}
c) [−1, 1]
d) vide
= c · (Fiche 1)
8. Le SGD utilise à chaque pas…
a) le gradient exact sur toutes les données
b) le gradient d'une donnée tirée au hasard
c) la dérivée seconde
d) aucun gradient
= b · (Fiche 1)
9. Pourquoi dit-on que le gradient stochastique est « sans biais » ?
a) sa variance est nulle
b) son espérance est égale au vrai gradient
c) il est toujours positif
d) il ne dépend pas des données
= b · (Fiche 1)
10. La « boule de bruit » du SGD désigne…
a) la zone autour du minimum où le SGD continue de tourner
b) le point de départ
c) l'ensemble des points selles
d) la mémoire d'Adam
= a · (Fiche 1)
11. Quelle méthode garde une moyenne glissante des gradients (l'« élan ») ?
a) AdaGrad
b) momentum
c) First Fit
d) descente par coordonnée
= b · (Fiche 1)
12. RMSProp modifie AdaGrad en…
a) remplaçant la somme des g² par une moyenne glissante ρs + (1 − ρ)g²
b) supprimant le taux d'apprentissage
c) ajoutant le momentum
d) utilisant la dérivée seconde
= a · (Fiche 1)
13. Dans Adam, m̂ = m/(1 − β₁ᵗ) sert à…
a) augmenter le taux
b) corriger le biais dû à l'initialisation à 0
c) calculer le regret
d) choisir ε
= b · (Fiche 1)
14. D'après le récapitulatif du poly, le premier choix pour un petit modèle est…
a) le GD complet
b) le mini-batch
c) AdaGrad
d) le sous-gradient
= b · (Fiche 1, diapo 58)
15. Quel ensemble de données caractérise l'optimisation en ligne ?
a) une loi de probabilité connue
b) des scénarios sans probabilités
c) des données révélées au fur et à mesure, sans rien savoir du futur
d) des données parfaitement connues
= c · (Fiches 0 et 2)
16. Le ratio de compétitivité compare l'algorithme en ligne à…
a) l'algorithme aléatoire
b) l'optimum hors ligne, qui connaît toute l'instance
c) la moyenne des instances
d) le pire algorithme
= b · (Fiche 2)
17. Ski, B = 10, acheter le jour 10. Ratio ?
a) 2
b) 1,9
c) 1,1
d) 10
= b · 2 − 1/B. (Fiche 2)
18. Ski, achat le jour K avec K < B. Ratio ?
a) 1 + (B − 1)/K
b) (K + B − 1)/B
c) 2
d) B/K
= a · Pire cas D = K : (K − 1 + B)/K. (Fiche 2)
19. Cloud, achat 500 €, location 100 €/semaine, on loue 5 semaines puis on achète. Ratio ?
a) 1,8
b) 2
c) 1,5
d) non borné
= b · Pire cas n = 6 : 500 + 500 = 1 000 contre 500. (Fiche 2)
20. Best Fit place un objet dans…
a) la première boîte où il tient
b) la boîte où il tient le plus juste
c) une nouvelle boîte
d) la boîte la plus vide
= b · (Fiche 2)
21. Avec N contraintes actives indépendantes et des coefficients remplacés par leur moyenne, la probabilité que la solution soit irréalisable vaut…
a) (1/2)ᴺ
b) 1 − (1/2)ᴺ
c) N/2
d) 0
= b · (Fiche 2, diapo 77)
22. Le « horizon glissant » consiste à…
a) planifier une fois pour toutes
b) planifier sur un horizon, appliquer le début, puis replanifier
c) ignorer le futur
d) minimiser la variance
= b · (Fiche 2)
23. Ordonnancement p = 23, 24, 25, 27 dans cet ordre : ΣC ?
a) 99
b) 241
c) 253
d) 222
= b · 23 + 47 + 72 + 99. (Fiche 2)
24. En optimisation stochastique, l'objectif standard est…
a) min max f
b) min E[f(x, ω)]
c) min ratio de compétitivité
d) max Var f
= b · (Fiche 3)
25. Dans un problème à deux étapes, les variables de recours sont choisies…
a) avant l'aléa
b) après l'aléa, pour corriger
c) au hasard
d) une seule fois pour tous les scénarios
= b · (Fiche 3)
26. Production du poly : D = 100 (p = 0,4) ou 150 (p = 0,6), S₀ = 50. Quelle quantité minimale faut-il de toute façon ?
a) 0
b) 50 de plus que le stock
c) 150
d) 100 de plus que le stock
= b · La demande est au moins 100 et le stock vaut 50. (Fiche 3)
27. Fermier, rendements moyens : solution optimale ?
a) 120 ha de pommes de terre, 80 de tomates, 300 de betteraves
b) 170, 80, 250
c) 100, 25, 375
d) 183, 67, 250
= a · Profit 118 600 Dhs. (Fiche 3, TD 3-4)
28. Fermier : le fait que la solution optimale change entre le bon et le mauvais scénario montre…
a) que la variabilité n'a pas d'effet
b) que la variabilité affecte la décision optimale
c) que le problème est irréalisable
d) que la moyenne suffit
= b · (Fiche 3)
29. Portefeuille du TD : rendement espéré de l'actif x₃ (15 %, 10 %, 5 % avec 30 %, 50 %, 20 %) ?
a) 10 %
b) 10,5 %
c) 8,2 %
d) 15 %
= b · (Fiche 3, TD 3-4)
30. Optimisation robuste : que sait-on des données ?
a) leur loi exacte
b) un ensemble d'incertitude (scénarios, intervalles) sans probabilités
c) rien du tout
d) leur valeur exacte
= b · (Fiche 4)
31. Regret relatif de la solution x dans le scénario s ?
a) f(x, s) − min_y f(y, s)
b) (f(x, s) − min_y f(y, s)) / min_y f(y, s)
c) max_s f(x, s)
d) f(x, s) / max_s f
= b · (Fiche 4)
32. Ordre stochastique 1-2-3-4, réalisation p = 24, 27, 20, 5 : ΣC = 222, optimum 155. Regret absolu ?
a) 52
b) 67
c) 43,2
d) 155
= b · (Fiche 4)
33. Dans l'exemple du poly, quel ordre a un regret absolu de 52 pour cette réalisation ?
a) 1-2-4-3
b) 4-3-1-2
c) 1-2-3-4
d) 2-1-3-4
= a · ΣC = 207. (Fiche 4)
34. Ski robuste (B − 3 ou B + 2 jours), B = 8 : regret relatif maximal de « acheter dès le début » ?
a) 0,25
b) 0,6
c) 3
d) 0,375
= b · 3/(B − 3) = 3/5. (Fiche 4)
35. Box : pour une contrainte de type ≥ avec x ≥ 0, le pire cas prend les coefficients…
a) hauts (ā + â)
b) bas (ā − â)
c) nominaux
d) nuls
= b · (Fiche 4, diapo 174 : x₁ + 5x₂ ≥ 30)
36. Exemple box du poly : solution robuste (3,75 ; 5,25) de valeur 8,25 contre 18 pour la nominale. Cela illustre…
a) que l'approche box est très conservatrice
b) une erreur de calcul
c) que la robustesse est gratuite
d) que la solution nominale est irréalisable
= a · (Fiche 4)
37. Un MDP contient, entre autres, une fonction R(s, a, s') qui donne…
a) la probabilité de transition
b) la récompense
c) la politique
d) le taux d'apprentissage
= b · (Fiche 5)
38. Une politique π est…
a) une fonction S → A
b) une fonction A → S
c) une probabilité sur S
d) une récompense
= a · (Fiche 5)
39. Mise à jour du Q-learning : le « quelque chose de nouveau » vaut…
a) r₀ + γ max_a Q(s₁, a)
b) r₀ − γ Q(s₀, a₀)
c) γ r₀
d) max_a Q(s₀, a)
= a · (Fiche 5)
40. Dans le labyrinthe du poly (−1 par pas, γ = 1), la valeur d'une case vaut…
a) +1
b) moins le nombre de pas jusqu'au but
c) 0 partout
d) le nombre de murs voisins
= b · (Fiche 5, diapo 191)
:::
