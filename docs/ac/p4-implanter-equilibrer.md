# En profondeur : implanter dans l'espace, équilibrer dans le temps

*Analyse et conception · compréhension profonde · supports P4, P5 (LabNord) et TD 4*

:::box
**Où on va**

Deux problèmes qui se ressemblent : **placer** des zones sur une surface pour que les flux parcourent peu de chemin, et **répartir** des tâches entre postes pour qu'aucun ne dépasse le takt. Dans les deux, le nombre d'éléments donne une borne et **l'arrangement** décide si on l'atteint. On apprend à les modéliser, à les résoudre et à prouver (ou non) qu'une solution est la meilleure.

Légende : [COURS] vient de tes supports, [EXPLICATION] développe, [AJOUT] vient de moi.
:::

## 1. Ce qu'on minimise : des mètres pondérés par des flux

:::box
**Où on va** · *transition ajoutée*

Avant de placer quoi que ce soit, il faut une mesure de la qualité d'un plan. Le cours en choisit une simple et assume ses limites.
:::

[COURS] Coût d'un plan : \(C = \sum_{(a,b)} f_{ab}\,d_{ab}\), flux (déplacements/jour) × distance rectilinéaire entre centres de zones. LabNord : 278 déplacements/jour sur 16 paires ; six paires en font 59 %.

[EXPLICATION] **Pourquoi rectilinéaire** (\(|x_a - x_b| + |y_a - y_b|\)) : dans un bâtiment on circule le long de couloirs orthogonaux, pas à vol d'oiseau. **Pourquoi entre centres** : c'est simple et linéarisable ; le cours prévient que c'est bon pour **classer** des plans, pas pour prédire les mètres réels (il faudrait les distances de porte à porte).

[COURS] Ce que les flux ne disent pas : les **X** du tableau relationnel (PCH–MIC, DEC avec PRE, STK, BUR), qui viennent de la norme ISO/IEC 17025 et de la marche en avant (MIC → LAV → DEC ne traverse ni PRE ni STK). Ils deviennent des **contraintes**, pas des coûts.

[[sim:acimplant]]

:::box
**À retenir**

- Coût = Σ flux × distance ; rectilinéaire entre centres, bon pour classer.
- Les exigences sanitaires sont des contraintes (X), pas des termes du coût.
:::

## 2. M1 : écrire « qui va où » en variables binaires

:::box
**Où on va** · *transition ajoutée*

Pour résoudre à l'optimum, il faut écrire le problème comme un programme linéaire en nombres entiers. Trois difficultés : une distance non linéaire, un centre qui dépend de la décision, et « d'un seul tenant ».
:::

[COURS] \(u_{zc} = 1\) si le module c va à la zone z. Partition (\(\sum_z u_{zc} = 1\)), surface (\(\sum_c u_{zc} = n_z\)), séparations (\(u_{ac} + u_{bc'} \le 1\)), accès (\(\sum_{c\in\partial} u_{zc} \ge 1\)).

[EXPLICATION] **Le centre linéaire.** Un centre est une moyenne : \(X_z = \sum_c x_c u_{zc} / \sum_c u_{zc}\). En général c'est un quotient de variables, non linéaire. Mais la surface est **fixée** : \(\sum_c u_{zc} = n_z\), une constante. Le quotient devient une somme pondérée, linéaire.

[EXPLICATION] **La valeur absolue.** \(|X_a - X_b|\) n'est pas linéaire. On introduit \(\delta \ge X_a - X_b\) et \(\delta \ge X_b - X_a\) : \(\delta \ge |X_a - X_b|\). Comme on **minimise** une somme à coefficients positifs, l'optimum pousse chaque \(\delta\) contre sa borne : \(\delta = |X_a - X_b|\) exactement. (En maximisant, l'astuce ne marcherait pas.)

[EXPLICATION] **D'un seul tenant, par un flot.** Chaque zone choisit une source \(s_{zc}\) qui émet \(n_z - 1\) unités ; chaque autre module de la zone en consomme une ; le flot ne circule qu'entre modules voisins de la même zone (\(g \le (n_z - 1)u\) aux deux bouts). Si la zone était en deux morceaux, le morceau sans source ne pourrait recevoir aucune unité : la conservation serait violée. La contrainte interdit donc exactement les zones coupées.

[COURS] Résultat : 1 024 variables (384 binaires), 2 625,9 m/jour en 400 s, sans preuve (borne ≈ 328, relaxation trop faible), formes en C et en L.

[EXPLICATION] **Pourquoi la borne est si mauvaise.** En relaxant \(u \in [0,1]\), le solveur peut mettre « un peu de chaque zone » partout : tous les centres coïncident au centre de la grille, les distances s'effondrent. La borne (≈ 328) est loin de la solution (2 626) : on ne peut rien prouver.

## 3. M2 : la méthode des bandes, ou comment rendre le problème petit

:::box
**Où on va** · *transition ajoutée*

Puisque les formes libres sont difficiles à résoudre et à construire, on restreint : les zones se suivent le long d'un chemin imposé. On perd de la liberté, on gagne la preuve.
:::

[COURS] Un chemin serpente sur la grille de 6 × 4 modules ; chaque zone occupe \(n_z\) positions consécutives ; décision : la position de départ de chaque zone (\(v_{zk}\)). Surface et connexité sont automatiques. 176 binaires, résolu en 6 s : **2 820,8 m/jour**, séquence REC → PRE → BUR → MIC → DEC → LAV → PCH → STK, confirmé par l'énumération (20 160 séquences, 652 faisables).

[EXPLICATION] **Une séquence = un plan.** Comme les zones remplissent le chemin dans l'ordre, choisir les positions de départ revient à choisir un ordre des 8 zones : 8! = 40 320 ordres, dont la moitié sont des retournements (20 160 à examiner). C'est assez petit pour tout énumérer, ce qui donne une **preuve indépendante** de l'optimum de la PLNE.

[COURS] Prix de la régularité ≥ 7,4 % (M1 → M2) ; prix du couloir 1,2 % ; prix de l'enveloppe existante 12 %. Heuristiques : glouton CORELAP 3 697,4 (et infaisable), échanges 3 214,6 (optimum local), échanges avec 100 départs 2 820,8 (10 fois sur 100).

[[sim:aclabnord]]

:::box
**À retenir**

- Surface fixée ⇒ centre linéaire ; minimisation ⇒ valeur absolue linéarisée exactement ; flot ⇒ connexité.
- Restreindre (bandes) rend le problème petit, prouvable, constructible à la main, au prix chiffré de ≥ 7,4 %.
- Sans preuve, on dit « la meilleure trouvée » et on donne l'écart à la borne.
:::

## 4. Équilibrer une ligne : le takt comme couvercle

:::box
**Où on va** · *transition ajoutée*

Même structure dans le temps : des tâches de durées données, liées par des précédences, à ranger dans des postes dont la charge ne dépasse pas le takt. Moins de postes, c'est moins d'opérateurs.
:::

[COURS] TD 4 : takt 30 s, 168 s de travail, \(N_{min}\) = 6 ; LCR et RPW donnent 7 postes (E = 80 %).

[EXPLICATION] **Pourquoi \(N_{min}\) est une borne et non un objectif atteignable.** Elle suppose qu'on peut couper le travail en morceaux quelconques. Mais les tâches sont **indivisibles** et **ordonnées** : un poste qui contient une tâche de 22 s ne peut recevoir qu'une tâche de 8 s au plus, et il se trouve qu'aucune ne convient (TD 4, question 6). C'est exactement l'analogue du « prix de la régularité » en implantation.

[EXPLICATION] **LCR contre RPW.** LCR remplit chaque poste avec les plus grosses tâches disponibles (comme ranger d'abord les gros cartons). RPW regarde plus loin : une tâche courte qui bloque beaucoup de travail derrière elle passe avant une tâche longue sans suite. Les deux sont des **heuristiques** : aucune ne garantit l'optimum ; on vérifie par une borne ou une preuve.

[EXPLICATION] **Indice de lissage.** \(SI = \sqrt{\sum_k (S_{max} - S_k)^2}\) mesure l'inégalité des charges : 0 si tous les postes ont la même charge. À nombre de postes égal, un SI faible veut dire des opérateurs également chargés et moins de temps d'attente subi au poste le plus lent.

[COURS] À 150 cartons/h : takt 24 s, 9 postes (E ≈ 78 %). Deux lignes au takt 48 s : 64 h-op contre 72 pour une ligne unique et 70 pour la ligne actuelle prolongée. Un takt plus long laisse plus de place pour regrouper les tâches : l'efficacité remonte (87,5 %).

[[sim:acequil]]

:::box
**À retenir**

- \(N_{min} = \lceil \sum t_i / T_{takt} \rceil\) est une borne ; indivisibilité et précédences peuvent l'interdire.
- LCR et RPW sont des heuristiques ; une preuve d'impossibilité se fait par le temps mort minimal.
- Doubler la ligne au takt double peut économiser des heures-opérateur, contre un second équipement.
:::

:::metier
- **Modéliser, c'est choisir ce qu'on restreint.** Formes libres contre bandes, c'est le même arbitrage que maillage fin contre maillage grossier ou modèle détaillé contre modèle réduit : on paie en précision ce qu'on gagne en résolubilité, et on chiffre ce prix.
- **Une heuristique propose, une preuve tranche.** En calcul scientifique, une méthode itérative qui converge ne dit pas qu'elle a trouvé le minimum global ; une borne (dualité, relaxation) donne l'écart garanti. Même discipline ici.
:::

## Vérification des connaissances

:::qcm Vérification — implanter et équilibrer
1. Pourquoi la linéarisation \(\delta \ge X_a - X_b\), \(\delta \ge X_b - X_a\) est-elle exacte ici ?
a) parce qu'on minimise une somme à coefficients positifs : chaque \(\delta\) descend contre sa borne
b) parce que X est entier
c) parce que la distance est euclidienne
d) parce que les flux sont symétriques
= a · En maximisant, \(\delta\) partirait à l'infini.
2. Que se passerait-il sans la contrainte de flot dans M1 ?
a) les zones seraient trop grandes
b) le solveur pourrait couper une zone en morceaux sans rien perdre
c) les centres ne seraient plus linéaires
d) REC ne toucherait plus le bord
= b · La connexité, évidente pour un humain, est la contrainte la plus dure à écrire.
3. Pourquoi M2 se prouve-t-il facilement et pas M1 ?
a) M2 est petit (une séquence de 8 zones) : on peut l'énumérer et sa PLNE se résout en 6 s
b) M2 a une meilleure solution
c) M1 n'a pas de contraintes
d) M2 utilise la distance euclidienne
= a · M1 a une relaxation trop faible (borne ≈ 328 pour 2 626).
4. Avec 6 postes au takt 30 s et 168 s de travail, le temps mort total vaut…
a) 0 s
b) 12 s
c) 42 s
d) 30 s
= b · 6 × 30 − 168 ; or deux postes en imposent déjà au moins 17 : 6 postes est impossible.
5. RPW priorise une tâche selon…
a) sa durée seule
b) sa durée plus celle de toutes les tâches qui en dépendent
c) son nombre de prédécesseurs
d) l'ordre alphabétique
= b · Elle libère d'abord ce qui bloque le plus de travail.
6. Pourquoi deux lignes au takt 48 s sont-elles plus efficaces qu'une ligne au takt 24 s ?
a) le takt plus long permet de regrouper les tâches en moins de postes par ligne, avec moins de temps mort
b) parce qu'il y a deux fois plus d'opérateurs
c) parce que les tâches durent moins
d) elles ne le sont pas
= a · 87,5 % contre 77,8 % d'efficacité, 64 contre 72 h-op.
:::
