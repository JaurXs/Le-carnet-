# TD 4 : équilibrage de ligne et implantation

*Analyse et conception · TD 4 · énoncé de ton TD, méthode et corrigé*

:::box
**Où on va**

[COURS] Rappel du TD : \(N_{min} = \lceil \sum_i t_i / T_{takt} \rceil\), \(E = \sum_i t_i / (N \times T_{takt})\), \(SI = \sqrt{\sum_k (S_{max} - S_k)^2}\), \(C = \sum_{i,j} w_{ij} d_{ij}\). LCR : parmi les tâches disponibles qui tiennent dans le temps restant, la plus longue. RPW : celle dont le temps plus celui de toutes ses suivantes est le plus grand.

Légende : [COURS] = ton énoncé ; [AJOUT] = mon corrigé (pas de corrigé fourni). Les équilibrages ont été refaits par programme, et le classement des implantations par énumération des 720 dispositions.
:::

## Exercice 1 : la ligne de bag-in-box

[COURS] 120 cartons/h. Tâches (s) et prédécesseurs : A 12 (—), B 18 (A), C 10 (A), D 22 (B), E 15 (B, C), F 9 (C), G 20 (D, E), H 14 (E, F), I 11 (G), J 16 (G, H), K 8 (I, J), L 13 (K).

[AJOUT]
1. **Graphe** : A → B, C ; B → D, E ; C → E, F ; D, E → G ; E, F → H ; G → I, J ; H → J ; I, J → K ; K → L.
2. Takt = 3 600/120 = **30 s** ; contenu de travail \(\sum t_i\) = **168 s** ; \(N_{min}\) = ⌈168/30⌉ = ⌈5,6⌉ = **6**.
3. **LCR** :

| Poste | Tâches | Charge |
|---|---|---|
| 1 | A, B | 30 |
| 2 | D | 22 |
| 3 | C, E | 25 |
| 4 | G, F | 29 |
| 5 | H, J | 30 |
| 6 | I, K | 19 |
| 7 | L | 13 |

(Poste 2 : disponibles C 10 et D 22, on prend D ; il reste 8 s, rien ne tient. Poste 4 : G 20, puis F 9.)

4. \(E\) = 168/(7 × 30) = **80 %** ; temps perdu par cycle = 210 − 168 = **42 s** ; \(SI = \sqrt{0 + 64 + 25 + 1 + 0 + 121 + 289} = \sqrt{500}\) ≈ **22,4 s**.
5. **Poids RPW** : A 168, B 137, C 116, E 97, D 90, G 68, F 60, H 51, J 37, I 32, K 21, L 13. Équilibrage : (A, B) 30 · (C, E) 25 · (D) 22 · (G, F) 29 · (H, J) 30 · (I, K) 19 · (L) 13. **Mêmes postes, ordre différent** des postes 2 et 3 : 7 postes, E = 80 %, même SI. Les deux règles butent sur la même difficulté.
6. **6 postes est impossible.** Avec 6 postes, le temps mort total vaut exactement 6 × 30 − 168 = **12 s**. Or :
   - le poste qui contient **D** (22 s) ne peut rien accueillir d'autre : B est avant D et B + D = 40 ; C (10), E (15), F (9), H (14) sont indépendantes de D mais toutes dépassent les 8 s restantes ; la seule tâche de 8 s, K, vient après G qui vient après D. Ce poste a donc **au moins 8 s** de temps mort ;
   - le poste qui contient **L** (13 s), la dernière tâche, ne peut contenir que des tâches dont tous les successeurs y sont aussi : {L}, {K, L} = 21 s ; ajouter I ou J donne 32 ou 37 s. Ce poste a **au moins 9 s** de temps mort ;
   - ce sont deux postes différents, donc au moins 8 + 9 = **17 s > 12 s**. Contradiction.

[[sim:acequil]]

## Exercice 2 : monter à 150 cartons/h

[AJOUT]
1. Takt = 3 600/150 = **24 s** ; \(N_{min}\) = ⌈168/24⌉ = **7**.
2. 9 postes (LCR : AC 22 · B 18 · D 22 · EF 24 · G 20 · H 14 · J 16 · IK 19 · L 13) : \(E\) = 168/(9 × 24) ≈ **77,8 %**. Tâches critiques : celles proches du takt, qui ne peuvent plus être combinées : **D (22 s), G (20 s), B (18 s)**, et le poste E + F à 24 s exactement (aucune marge).
3. Heures-opérateur pour 1 200 cartons :
   - ligne unique de 9 postes au takt 24 s, 8 h : 9 × 8 = **72 h-op** ;
   - deux lignes de 4 postes (AB 30, CEFH 48, DG 42, IJKL 48 s) au takt 48 s : 2 × 75 = 150 cartons/h, 8 h : 2 × 4 × 8 = **64 h-op** ;
   - la ligne de 7 postes au takt 30 s : 120 cartons/h, il faut 10 h : 7 × 10 = **70 h-op**.
   Le moins de main-d'œuvre : **deux lignes en parallèle** (efficacité 168/(4 × 48) = 87,5 %).
4. Autres coûts : un **second équipement** (tête de remplissage pondérale, convoyeurs) et sa surface pour deux lignes ; les **heures supplémentaires** ou une équipe décalée pour la journée de 10 h ; encadrement, formation et polyvalence ; maintenance ; qualité (plus de postes, plus de manipulations) ; énergie et flexibilité.

## Exercice 3 : comparer des implantations

[COURS] Grille de 2 rangées de 3 cases (40 m de large, 30 m de profondeur), distance rectilinéaire entre centres ; rangée du haut sur la route. Flux : R→P 10, P→E 10, S→D 9, E→S 8, M→S 6, P→R 3, M→R 2, D→R 1.

[AJOUT]
1. **Distances** (cases 1, 2, 3 en haut, 4, 5, 6 en bas, de gauche à droite) : même rangée voisines 40 m, extrêmes 80 m ; l'une au-dessus de l'autre 30 m ; diagonale voisine 70 m ; diagonale opposée 110 m.

| | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 1 | 0 | 40 | 80 | 30 | 70 | 110 |
| 2 | 40 | 0 | 40 | 70 | 30 | 70 |
| 3 | 80 | 40 | 0 | 110 | 70 | 30 |

(symétrique ; les lignes 4 à 6 s'en déduisent.)

2. **Coûts** (w × d, flux R-P, P-E, S-D, E-S, M-S, P-R, M-R, D-R) :
   - A (RPE / MSD) : 400 + 400 + 360 + 560 + 240 + 120 + 60 + 110 = **2 250**
   - B (RPE / MDS) : 400 + 400 + 360 + 240 + 480 + 120 + 60 + 70 = **2 130**
   - C (REP / SMD) : 800 + 400 + 720 + 560 + 240 + 240 + 140 + 110 = **3 210**
   - D (RMD / PES) : 300 + 400 + 270 + 320 + 420 + 90 + 80 + 80 = **1 960**
3. Classement : **D 1 960 < B 2 130 < A 2 250 < C 3 210**. L'écart D–C (1 250) vient surtout de R→P (300 contre 800), S→D (270 contre 720), E→S (320 contre 560) : les flux lourds de la chaîne principale. D est aussi l'optimum sans contrainte (énumération des 720 dispositions).
4. R et D sur la route (rangée du haut) : seule **D** (RMD en haut) respecte la contrainte.
5. Dans D, E (bas, milieu) est sous M (haut, milieu) : elles se touchent, **D viole la contrainte d'humidité**. Variante : échanger M et D en haut, **RDM / PES** : R–P 30, P–E 40, S–D 70, E–S 40, M–S 30, D–R 40, M–R 80 → coût **2 120**, R et D sur la route, E et M non contiguës. C'est la meilleure disposition qui respecte les deux contraintes (énumération).
6. Avec 6 zones : 6! = 720 dispositions, énumérables. Avec 12 ateliers : 12! ≈ **479 millions**, et le problème est NP-difficile (affectation quadratique) : heuristiques d'échange (type CRAFT), métaheuristiques, ou une PLNE qui donne une borne (cours P4), en annonçant l'écart à la borne.

[[sim:acimplant]]

## Synthèse

[AJOUT] Dans le temps comme dans l'espace, **le nombre** (postes, cases) fixe une borne, **l'arrangement** décide si on l'atteint : 6 postes suffiraient en charge totale mais pas avec les précédences ; les mêmes 6 zones coûtent de 1 960 à 3 210 selon leur place. Dans les deux cas, ce sont les **gros éléments** (D et G de 20 s et plus, les flux de poids 8 à 10) qui contraignent tout le reste.

:::box
**À retenir**

- \(N_{min}\) est une borne ; une preuve d'impossibilité se fait par le temps mort minimal de certains postes.
- Monter en cadence : comparer en heures-opérateur, puis ajouter équipements, surface, heures sup.
- Coût d'implantation = Σ poids × distance ; vérifier les contraintes (route, humidité) avant de classer.
:::
