# Méthodes du TD 2

*Analyse et conception · fiche méthode du TD 2 — Loi de Little et dimensionnement des flux · à revoir juste avant de refaire le TD*

:::box
**Où on va**

[AJOUT] Le TD 2 porte sur les stocks et les attentes : bilan d'accumulation, attente FIFO de la dernière unité, loi de Little (et quand elle ne s'applique pas), étalement des arrivées, et le piège des unités qui changent d'un maillon à l'autre.

On révise ici **uniquement les 7 méthodes dont ce TD a besoin** ; juste après, ouvre la fiche du TD et refais-le sans regarder le corrigé. Les méthodes des autres TD sont dans leurs propres fiches (et toutes ensemble dans « Méthodes des TD »).
:::

| Méthode | À utiliser quand… |
|---|---|
| M1. Choisir la base de temps | dès qu'un débit ou une cadence apparaît. C'est la source n° 1 d'erreurs. |
| M6. Bilan d'accumulation : le stock qui monte et descend | arrivées et sorties à des rythmes différents dans le temps. |
| M7. Attente maximale en FIFO | on demande l'attente d'une unité précise (souvent la dernière arrivée au pic). |
| M12. Loi de Little | on relie stock **moyen**, débit et séjour **moyen**. |
| M13. Étaler les arrivées pour respecter une attente maximale | on veut borner l'attente maximale sans changer le tonnage du jour. |
| M14. Même unité physique dans chaque quotient | la matière change le long de l'usine (tomates, jus, eau, matière sèche, concentré). |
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

### M6. Bilan d'accumulation : le stock qui monte et descend

[AJOUT] **Quand** : arrivées et sorties à des rythmes différents dans le temps.

**Formule générale**

\[ I(t)=I(t_0)+\int_{t_0}^{t}\big(R_e(u)-R_s(u)\big)\,du,\qquad \bar I=\frac{1}{T}\int_0^T I(t)\,dt \]

Sur un intervalle de durée Δt où les débits sont constants : \(\Delta I=(R_e-R_s)\,\Delta t\). Notations : I stock (encours) ; \(R_e\), \(R_s\) débits d'entrée et de sortie ; T période étudiée. Le stock est maximal à la fin d'une phase où \(R_e>R_s\).

**Étapes**
1. Sur chaque intervalle : \(dI/dt = R_{entrée} - R_{sortie}\) (stock qui monte ou descend à vitesse constante).
2. Tracer arrivées, sorties et stock ; le stock maximal est à la fin de la phase où l'entrée dépasse la sortie.
3. Stock moyen = aire sous la courbe / durée.

**Pièges** : « totaux égaux » ne veut pas dire « pas de stock » : c'est le **calendrier** qui crée le stock.

**Application** : 714 t/h de 6 h à 18 h, 357 t/h en continu : le stock monte de 357 t/h, \(I_{max}\) = 357 × 12 = 4 284 t à 18 h ; triangle sur 24 h, \(\bar I\) = 2 142 t.

[[sim:acfosse]]

### M7. Attente maximale en FIFO

[AJOUT] **Quand** : on demande l'attente d'une unité précise (souvent la dernière arrivée au pic).

**Formule générale**

\[ \int_{t_a}^{t_a+W}R_s(u)\,du=Q_{devant}\qquad\Longrightarrow\qquad W=\frac{Q_{devant}}{R_s}\ \text{si } R_s \text{ est constant} \]

Notations : \(t_a\) instant d'arrivée de l'unité suivie ; \(Q_{devant}\) quantité déjà présente devant elle (FIFO) à cet instant ; \(R_s\) débit de sortie ; W son attente.

**Étapes**
1. Quantité devant elle \(Q_{devant}\) au moment où elle arrive.
2. FIFO à débit de sortie constant : \(W = Q_{devant} / R_{sortie}\).
3. Si le débit varie : chercher W tel que la quantité sortie pendant W égale \(Q_{devant}\).

**Pièges** : ce n'est **pas** la loi de Little (Little ne parle que de moyennes) : \(I_{max} = R \times W_{max}\) n'est pas une loi en général.

**Application** : 4 284 t devant à 18 h, 357 t/h → 12 h, subie par le dernier camion.

### M12. Loi de Little

[AJOUT] **Quand** : on relie stock **moyen**, débit et séjour **moyen**.

**Formule générale**

\[ \bar I=R\times\bar W \]

Notations : \(\bar I\) encours moyen à l'intérieur d'une frontière ; R débit moyen qui la traverse (entrée = sortie en régime stable) ; \(\bar W\) séjour moyen. Valable pour toute loi d'arrivée et de service, à condition que les trois grandeurs portent sur la **même frontière**, la **même unité** et la **même période**.

**Étapes**
1. Fixer la frontière, l'unité de flux et la période.
2. \(\bar I = R \times \bar W\) (régime stable, mêmes population et frontière ; aucune hypothèse de loi de probabilité).
3. **Audit de KPI** : à partir de deux grandeurs annoncées, calculer la troisième et la comparer à la vraie.

**Pièges** : une contrainte **individuelle** (« aucune tomate plus de 8 h ») ne se règle pas avec une moyenne : 357 × 8 = 2 856 t en moyenne ne garantit rien pour chaque tomate.

**Application** : 1 430 / 357 ≈ 4,01 h. Rapport 900 t et 6 h → débit implicite 150 t/h, incompatible avec 357 t/h.

[[sim:aclittle]]

### M13. Étaler les arrivées pour respecter une attente maximale

[AJOUT] **Quand** : on veut borner l'attente maximale sans changer le tonnage du jour.

**Formule générale** (sortie continue sur la journée, arrivées uniformes sur H heures, H ≤ 24 h)

\[ R_s=\frac{M_j}{24},\quad R_e=\frac{M_j}{H},\quad I_{max}=(R_e-R_s)\,H=M_j\Big(1-\frac{H}{24}\Big),\quad W_{max}=\frac{I_{max}}{R_s}=24-H \]
\[ W_{max}\le W^*\iff H\ge 24-W^*,\qquad \bar W=\frac{24-H}{2} \]

Notations : \(M_j\) quantité physique livrée et traitée par jour (t) ; H durée de la fenêtre de livraison (h) ; \(W^*\) attente maximale admise. \(\bar W\) : le stock monte puis redescend en triangle, sa moyenne est \(I_{max}/2\), et Little (M12) donne \(\bar W=\bar I/R_s\).

**Étapes**
1. Écrire les deux débits : sortie \(M_j/24\), entrée \(M_j/H\).
2. Stock maximal à la fin des livraisons (M6) : \(I_{max}=(R_e-R_s)H\).
3. Attente du dernier arrivé (M7) : \(W_{max}=I_{max}/R_s=24-H\), puis imposer \(W_{max}\le W^*\).

**Application** (\(M_j\) = 8 568 t/j, \(R_s\) = 357 t/h) : \(W_{max} \le 8\) h ⇒ H ≥ 16 h ; pour H = 16 h : 535,5 t/h, \(I_{max}\) = 2 856 t, \(\bar W\) = 4 h.

### M14. Même unité physique dans chaque quotient

[AJOUT] **Quand** : la matière change le long de l'usine (tomates, jus, eau, matière sèche, concentré).

**Formule générale**

\[ W_k=\frac{I_k}{R_k}\ \ (I_k,\ R_k\ \text{dans la même unité}),\qquad R_{MS}=R\times x\times\eta,\qquad T_{trav}=\sum_k W_k \]

Notations : maillon k de la chaîne ; \(I_k\) encours, \(R_k\) débit et \(W_k\) séjour dans ce maillon ; R débit de matière brute ; x teneur (fraction de matière sèche, Brix) ; η rendement d'extraction ; \(R_{MS}\) débit de matière sèche.

**Étapes**
1. Mettre l'encours et le débit **dans la même unité**.
2. Matière sèche : débit MS = débit de tomates × Brix × rendement.
3. Additionner les séjours des maillons en série pour la traversée.

**Application** : 357 × 0,045 × 0,95 ≈ 15,26 t MS/h ; 2,5 / 15,26 ≈ 0,164 h ≈ 9,8 min. Traversée hors entrepôt ≈ 5,05 h, dont la fosse ≈ 80 %.

[[sim:acbrix]]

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
- M6. Bilan d'accumulation : le stock qui monte et descend
- M7. Attente maximale en FIFO
- M12. Loi de Little
- M13. Étaler les arrivées pour respecter une attente maximale
- M14. Même unité physique dans chaque quotient
- M18. Comparer des implantations
- Une méthode n'est acquise que si tu sais dire **quand** l'utiliser : relis la colonne de droite du tableau du début, puis refais le TD.
:::

## Vérification des connaissances

:::qcm Méthodes du TD 2
1. Arrivées 714 t/h de 6 h à 18 h, sortie 357 t/h en continu, fosse vide à 6 h. Le stock maximal vaut…
a) 2 142 t
b) 4 284 t
c) 8 568 t
= b · (714 − 357) × 12 = 4 284 t à 18 h (M6).
2. L'attente de la dernière tomate arrivée à 18 h (FIFO, 357 t/h) vient de…
a) la loi de Little appliquée aux maxima
b) la quantité devant elle divisée par le débit de sortie
c) le stock moyen divisé par le débit
= b · W = 4 284 / 357 = 12 h : raisonnement FIFO, pas Little (M7).
3. Un rapport donne 900 t d'encours moyen et 6 h de séjour moyen pour une fosse à 357 t/h. On conclut…
a) c'est cohérent
b) le débit implicite est 150 t/h : incohérent avec 357 t/h
c) la fosse est trop petite
= b · Little sert d'audit des KPI (M12).
:::
