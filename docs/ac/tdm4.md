# Méthodes du TD 4

*Analyse et conception · fiche méthode du TD 4 — Équilibrage de ligne et implantation · à revoir juste avant de refaire le TD*

:::box
**Où on va**

[AJOUT] Le TD 4 porte sur l'équilibrage (LCR, RPW, efficacité, lissage), la preuve qu'un nombre de postes est impossible, la comparaison d'organisations, et le choix d'une implantation sous contraintes.

On révise ici **uniquement les 5 méthodes dont ce TD a besoin** ; juste après, ouvre la fiche du TD et refais-le sans regarder le corrigé. Les méthodes des autres TD sont dans leurs propres fiches (et toutes ensemble dans « Méthodes des TD »).
:::

| Méthode | À utiliser quand… |
|---|---|
| M1. Choisir la base de temps | dès qu'un débit ou une cadence apparaît. C'est la source n° 1 d'erreurs. |
| M15. Équilibrer une ligne (LCR, RPW) | tâches avec temps et précédences, une cadence demandée. |
| M16. Prouver qu'un nombre de postes est impossible | « montrer qu'une ligne à N postes est impossible ». |
| M17. Comparer des organisations | plusieurs façons de produire la même quantité (une ligne, deux lignes, journée allongée). |
| M18. Comparer des implantations | zones à placer sur une grille, flux pondérés. |

### M1. Choisir la base de temps

[AJOUT] **Quand** : dès qu'un débit ou une cadence apparaît. C'est la source n° 1 d'erreurs.

**Formule générale**

\[ T_R=T_O-T_{\text{arrêts planifiés}},\qquad T_F=T_R-T_{\text{autres arrêts}},\qquad T_U=n_{bons}\,t_c,\qquad \mathrm{TRS}=\frac{T_U}{T_R} \]

Pour une demande de \(n_u\) unités de flux, on vérifie **une** des deux inégalités suivantes (elles sont équivalentes) :

\[ c_R=\frac{n_u}{T_R}\;\le\;C_{\text{réelle}}=\mathrm{TRS}\times C_{th} \]

\[ c_U=\frac{n_u}{T_U}\;\le\;C_{th}=\frac{1}{t_c} \]

Ce sont des **inégalités à vérifier**, pas des définitions : \(c_R\) et \(c_U\) sont des **exigences** (la cadence demandée, ramenée à \(T_R\) ou à \(T_U\)) ; \(C_{\text{réelle}}\) et \(C_{th}\) sont des **propriétés** de la ligne. Les deux tests sont équivalents car, en prévision, \(T_U=\mathrm{TRS}\times T_R\).

Notations : \(T_O\) temps d'ouverture ; \(T_R\) temps requis ; \(T_F\) temps de fonctionnement ; \(T_U\) temps utile ; \(t_c\) temps de cycle théorique par unité ; \(n_{bons}\) unités bonnes ; \(n_u\) nombre d'unités de flux demandées (M2) ; \(C_{th}\) capacité théorique (unités par unité de temps). Une demande ne se compare qu'à une capacité **de même base**.

**Étapes**
1. Écrire les temps emboîtés : temps d'ouverture → temps requis \(T_R\) (ouverture − arrêts **planifiés**) → temps de fonctionnement \(T_F\) (\(T_R\) − tous les autres arrêts) → temps utile (temps passé à produire des pièces bonnes à la cadence théorique). TRS = temps utile / \(T_R\).
2. Pour chaque débit, dire sur quelle base il est calculé.
3. Comparer seulement des grandeurs de même base : vérifier \(c_R\le C_{\text{réelle}}\) (demande ramenée à \(T_R\), face à ce que la ligne fournit en moyenne) **ou** \(c_U\le C_{th}\) (demande ramenée à \(T_U\), face à la capacité théorique), jamais un mélange des deux.

**Pièges** : comparer une demande sur temps utile à une cadence réelle compte les pertes deux fois (TD 1 ex. 2 : 235 contre 247 fûts/h, faux). Diviser un débit déjà sur temps utile par \(C_{nom} \times TRS\) retire aussi les pertes deux fois (TD 3 ex. 2 : 21 machines au lieu de 16).

**Application** : campagne 90 j × 24 h = 2 160 h d'ouverture ; avec TRS 0,85, 1 836 h utiles.

[[sim:actemps]]

### M15. Équilibrer une ligne (LCR, RPW)

[AJOUT] **Quand** : tâches avec temps et précédences, une cadence demandée.

**Formule générale**

\[ T_{takt}=\frac{T_{dispo}}{n},\qquad N_{min}=\Big\lceil\frac{\sum_i t_i}{T_{takt}}\Big\rceil,\qquad PW_i=t_i+\sum_{j\in\mathrm{Succ}(i)}t_j \]
\[ E=\frac{\sum_i t_i}{N\,T_{takt}},\qquad T_{perdu}=N\,T_{takt}-\sum_i t_i,\qquad SI=\sqrt{\sum_{k=1}^{N}(S_{max}-S_k)^2} \]

Notations : n demande sur \(T_{dispo}\) ; \(t_i\) temps de la tâche i ; Succ(i) toutes les tâches qui suivent i, directement ou non ; \(PW_i\) poids positionnel (RPW) ; N postes obtenus ; \(S_k\) charge du poste k ; \(S_{max}\) la plus grande charge (en pratique \(S_{max}\le T_{takt}\)) ; E efficacité ; SI indice de lissage.

**Étapes**
1. Graphe de précédence.
2. Takt = temps disponible / demande ; contenu de travail \(\sum t_i\) ; \(N_{min} = \lceil \sum t_i / T_{takt} \rceil\).
3. **LCR** : remplir les postes un par un ; parmi les tâches disponibles (prédécesseurs faits) qui tiennent dans le temps restant, prendre la **plus longue**. **RPW** : même chose en prenant la tâche au plus grand poids (son temps + celui de toutes ses suivantes).
4. Évaluer : \(E = \sum t_i/(N \times T_{takt})\) ; temps perdu = \(N \times T_{takt} - \sum t_i\) ; \(SI = \sqrt{\sum_k (S_{max} - S_k)^2}\).

**Pièges** : une tâche « disponible » doit avoir **tous** ses prédécesseurs déjà placés ; \(N_{min}\) n'est qu'une borne.

**Application** : takt 30 s, contenu 168 s, \(N_{min}\) = 6 ; LCR et RPW donnent 7 postes, E = 80 %, temps perdu 42 s, SI ≈ 22,4 s.

[[sim:acequil]]

### M16. Prouver qu'un nombre de postes est impossible

[AJOUT] **Quand** : « montrer qu'une ligne à N postes est impossible ».

**Formule générale**

\[ \text{N postes impossibles si}\qquad \sum_{k}\delta_k^{min}\;>\;N\,T_{takt}-\sum_i t_i \]

Notations : \(N\,T_{takt}-\sum_i t_i\) temps mort total disponible avec N postes ; \(\delta_k^{min}\) temps mort que le poste k aura **forcément**, quelle que soit l'affectation (déduit des précédences et des temps).

**Étapes**
1. Temps mort total disponible avec N postes : \(N \times T_{takt} - \sum t_i\).
2. Trouver des postes qui ont **forcément** du temps mort : une longue tâche qu'aucune autre ne peut compléter (précédences, temps trop longs), la dernière tâche (son poste ne contient que des tâches dont tous les successeurs y sont).
3. Si la somme de ces temps morts minimaux dépasse le temps mort total : contradiction.

**Application** : 6 postes laissent 12 s ; le poste de D (22 s) en perd au moins 8 s, celui de L (13 s) au moins 9 s : 17 s > 12 s, impossible.

### M17. Comparer des organisations

[AJOUT] **Quand** : plusieurs façons de produire la même quantité (une ligne, deux lignes, journée allongée).

**Formule générale**

\[ D_o=\frac{n_u}{c_o},\qquad H_o=\sum_{\ell}n_{op,\ell}\times D_{o,\ell},\qquad \text{coût}_o=H_o\times\text{coût horaire}+\text{coûts hors main-d'œuvre}_o \]

Notations : organisation o ; \(n_u\) nombre d'unités à produire ; \(c_o\) cadence de l'organisation ; \(D_o\) durée nécessaire ; ligne ℓ de l'organisation ; \(n_{op,\ell}\) opérateurs sur cette ligne ; \(H_o\) heures-opérateur.

**Étapes**
1. Pour chacune : cadence, durée nécessaire, nombre d'opérateurs.
2. Heures-opérateur = opérateurs × heures.
3. Ajouter les coûts hors main-d'œuvre : équipements doublés, surface, heures supplémentaires, encadrement, maintenance, qualité.

**Application** : 1 200 cartons : 9 postes × 8 h = 72 h-op ; deux lignes de 4 postes = 64 h-op ; 7 postes × 10 h = 70 h-op.

### M18. Comparer des implantations

[AJOUT] **Quand** : zones à placer sur une grille, flux pondérés.

**Formule générale**

\[ C(\pi)=\sum_{i<j}w_{ij}\,d\big(\pi(i),\pi(j)\big),\qquad d\big((x,y),(x',y')\big)=\lvert x-x'\rvert+\lvert y-y'\rvert\ \text{(rectilinéaire)} \]

Notations : zones i, j ; \(w_{ij}\) flux entre elles (nombre de trajets, tonnes…) ; π implantation (la case attribuée à chaque zone) ; d distance entre deux cases. On cherche π de coût minimal **parmi celles qui respectent les contraintes** ; avec n zones il y a n! implantations.

**Étapes**
1. Matrice des distances entre cases (rectilinéaire : on suit les allées).
2. Coût \(C = \sum w_{ij}\,d_{ij}\), flux par flux.
3. Classer, puis **vérifier les contraintes** (accès route, contiguïtés interdites) ; proposer une variante par échange de deux zones et recalculer.
4. Grand nombre de zones : n! dispositions, problème NP-difficile ; heuristiques d'échange, métaheuristiques ou PLNE avec borne.

**Application** : D 1 960 < B 2 130 < A 2 250 < C 3 210 ; D viole la contrainte d'humidité (E sous M) ; RDM / PES coûte 2 120 et respecte tout.

[[sim:acimplant]]

:::box
**À retenir**

- M1. Choisir la base de temps
- M15. Équilibrer une ligne (LCR, RPW)
- M16. Prouver qu'un nombre de postes est impossible
- M17. Comparer des organisations
- M18. Comparer des implantations
- Une méthode n'est acquise que si tu sais dire **quand** l'utiliser : relis la colonne de droite du tableau du début, puis refais le TD.
:::

## Vérification des connaissances

:::qcm Méthodes du TD 4
1. En LCR, une tâche est « disponible » quand…
a) elle tient dans le temps restant du poste
b) tous ses prédécesseurs sont placés et elle tient dans le temps restant
c) elle est la plus longue de la liste
= b · Précédences d'abord, puis le temps restant ; LCR choisit ensuite la plus longue (M15).
2. Pour prouver qu'une ligne à 6 postes est impossible, on montre que…
a) N_min est supérieur à 6
b) les temps morts forcés de certains postes dépassent le temps mort total disponible
c) l'efficacité dépasse 100 %
= b · Ici N_min = 6 : la borne ne suffit pas, il faut les temps morts forcés (M16).
3. Takt 30 s, contenu de travail 168 s. Le nombre minimal de postes N_min vaut…
a) 5
b) 6
c) 7
d) 5,6
= b · \(N_{min} = \lceil 168/30 \rceil = \lceil 5{,}6 \rceil = 6\) : on arrondit au-dessus, et ce n'est qu'une borne (M15).
4. La même ligne équilibrée sur 7 postes a une efficacité de…
a) 80 %
b) 93 %
c) 70 %
d) 56 %
= a · \(E = 168/(7 \times 30) = 0{,}80\) ; temps perdu 210 − 168 = 42 s (M15).
5. En RPW, le poids d'une tâche est…
a) son temps seul
b) son temps plus celui de toutes ses suivantes
c) le nombre de ses suivantes
d) le temps de ses prédécesseurs
= b · « Ranked Positional Weight » : on place d'abord ce qui bloque le plus de travail en aval (M15).
6. Deux lignes de 4 postes sur 8 h (64 h-opérateur) contre une ligne de 9 postes sur 8 h (72 h-opérateur). Pour conclure, il manque…
a) rien, 64 < 72
b) les coûts hors main-d'œuvre : équipements doublés, surface, encadrement
c) le takt
d) le TRS de la première ligne
= b · Les heures-opérateur ne sont qu'une partie du coût (M17).
7. Implantations : D coûte 1 960, RDM/PES 2 120, mais D viole la contrainte d'humidité. On retient…
a) D, la moins chère
b) RDM/PES, la moins chère parmi celles qui respectent toutes les contraintes
c) la moyenne des deux
d) aucune
= b · Coût d'abord, puis contraintes : une solution infaisable ne se retient pas (M18).
:::
