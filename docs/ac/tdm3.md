# Méthodes du TD 3

*Analyse et conception · fiche méthode du TD 3 — Débits, capacités et TRS · à revoir juste avant de refaire le TD*

:::box
**Où on va**

[AJOUT] Le TD 3 porte sur les capacités : calculer un TRS et trouver le levier, dimensionner le nombre de machines, voir comment les marges s'empilent, et choisir entre redondance et tampon.

On révise ici **uniquement les 6 méthodes dont ce TD a besoin** ; juste après, ouvre la fiche du TD et refais-le sans regarder le corrigé. Les méthodes des autres TD sont dans leurs propres fiches (et toutes ensemble dans « Méthodes des TD »).
:::

| Méthode | À utiliser quand… |
|---|---|
| M1. Choisir la base de temps | dès qu'un débit ou une cadence apparaît. C'est la source n° 1 d'erreurs. |
| M8. Calculer un TRS et trouver le levier | on donne un relevé de poste (arrêts, pièces). |
| M9. Nombre de machines par étape | on dimensionne une étape. |
| M10. Marges empilées | chaque étape prend sa marge sur ce que lui annonce l'aval. |
| M11. Disponibilité en série et en parallèle ; redondance ou tampon | équipements sans stock entre eux. |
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

### M8. Calculer un TRS et trouver le levier

[AJOUT] **Quand** : on donne un relevé de poste (arrêts, pièces).

**Formule générale**

\[ A=\frac{T_F}{T_R},\qquad P=\frac{n\,t_c}{T_F},\qquad Q=\frac{n_{bons}}{n},\qquad \mathrm{TRS}=A\,P\,Q=\frac{n_{bons}\,t_c}{T_R} \]
\[ \text{pertes : disponibilité } T_R-T_F,\quad \text{performance } T_F-n\,t_c,\quad \text{qualité } (n-n_{bons})\,t_c \]

Notations : n unités produites ; ici Q est le taux de **qualité** (pas une quantité) ; \(n_{bons}\) unités bonnes ; \(t_c\) temps de cycle théorique ; \(T_R\), \(T_F\) comme en M1. Les trois pertes s'additionnent : \(T_R-n_{bons}t_c\).

**Étapes**
1. \(T_R\) = ouverture − arrêts planifiés (pause). \(T_F\) = \(T_R\) − pannes, changements, attentes de l'amont.
2. \(A = T_F/T_R\), \(P = n\,t_c/T_F\), \(Q = n_{bons}/n\), TRS = A × P × Q.
3. Vérifier par la **méthode directe** : TRS = \(n_{bons}\,t_c / T_R\).
4. Pertes en minutes : disponibilité \(T_R - T_F\) ; performance \(T_F - n\,t_c\) ; qualité \((n - n_{bons})\,t_c\). Le levier prioritaire est la plus grosse perte.

**Pièges** : une attente de matière venue de l'amont compte dans \(T_F\), mais sa cause est une **interface**, pas la machine.

**Application** : \(T_R\) = 450 min, \(T_F\) = 399,6 min ; A = 0,888, P = 0,861, Q = 0,978 ; TRS ≈ 0,748 ; perte de performance 55,5 min, le premier levier.

[[sim:actrs]]

### M9. Nombre de machines par étape

[AJOUT] **Quand** : on dimensionne une étape.

**Formule générale**

\[ N=\Big\lceil\frac{D}{C_{nom}\times\mathrm{TRS}}\Big\rceil,\qquad u=\frac{D}{N\,C_{nom}\,\mathrm{TRS}},\qquad C_{nom}\ge\frac{D}{N\times\mathrm{TRS}}\ \text{(pour N imposé)} \]

Notations : D débit à assurer, ramené au **temps requis** (M1) ; \(C_{nom}\) capacité nominale d'une machine ; N nombre de machines identiques en parallèle ; u taux d'utilisation.

**Étapes**
1. Mettre le débit requis sur le **temps requis** (M1) : tonnage / heures d'ouverture.
2. \(N = D_{requis} / (C_{nom} \times TRS)\), **arrondi au-dessus**.
3. Taux d'utilisation \(u = (D/(C_{nom}\,TRS))/N\).
4. Sensibilité : refaire avec le TRS mesuré ; capacité nécessaire pour N donné : \(C_{nom} \ge D/(N \times TRS)\).

**Pièges** : débit sur temps utile (double comptage) ; oublier l'arrondi.

**Application** : broyage 303,2 / (100 × 0,88) ≈ 3,45 → 4 broyeurs, u ≈ 0,86 ; pour 3 broyeurs, \(C_{nom}\) ≥ 303,2/(3 × 0,88) ≈ 115 t/h.

[[sim:acrempl]]

### M10. Marges empilées

[AJOUT] **Quand** : chaque étape prend sa marge sur ce que lui annonce l'aval.

**Formule générale**

\[ \text{facteur cumulé}=\prod_{k=1}^{n}(1+m_k)\;=\;(1+m)^n\ \text{si toutes les marges valent } m \]

Notations : \(m_k\) marge relative prise par l'étape k sur ce que lui annonce l'aval ; n nombre d'étapes.

**Étapes** : les marges se **multiplient** : n étapes à 10 % donnent \(1{,}1^n\) pour la première.

**Application** : \(1{,}1^6 \approx 1{,}77\), soit + 77 %. Mieux : une seule marge explicite, décidée au niveau du système, placée là où elle sert.

### M11. Disponibilité en série et en parallèle ; redondance ou tampon

[AJOUT] **Quand** : équipements sans stock entre eux.

**Formule générale**

\[ A_{\text{série}}=\prod_{i=1}^{n}A_i,\qquad A_{\text{parallèle}}=1-\prod_{i=1}^{n}(1-A_i),\qquad A_i=\frac{\text{MTBF}_i}{\text{MTBF}_i+\text{MTTR}_i} \]

Notations : \(A_i\) disponibilité de l'équipement i (fraction du temps où il marche) ; pannes indépendantes, sans stock entre équipements. Parallèle : un seul des n équipements suffit. [AJOUT] La forme MTBF/(MTBF + MTTR) (temps moyen entre pannes, temps moyen de réparation) est la définition usuelle de \(A_i\).

**Étapes**
1. Série (tous doivent marcher, pannes indépendantes) : \(A = \prod A_i\).
2. Parallèle, un seul suffit : \(A = 1 - \prod (1 - A_i)\).
3. Choisir : la **redondance** couvre une panne quelle que soit sa durée ; un **tampon** ne couvre que les arrêts plus courts que son autonomie.

**Application** : 0,98 × 0,97 × 0,95 × 0,96 × 0,97 ≈ 0,841 ; échangeur doublé : 1 − 0,05² = 0,9975, chaîne ≈ 0,883.

[[sim:acdispo]]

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
- M8. Calculer un TRS et trouver le levier
- M9. Nombre de machines par étape
- M10. Marges empilées
- M11. Disponibilité en série et en parallèle ; redondance ou tampon
- M18. Comparer des implantations
- Une méthode n'est acquise que si tu sais dire **quand** l'utiliser : relis la colonne de droite du tableau du début, puis refais le TD.
:::

## Vérification des connaissances

:::qcm Méthodes du TD 3
1. Une demande de 247,6 fûts/h calculée sur temps utile se compare à…
a) la cadence réelle observée
b) la cadence théorique de la machine
c) la cadence nominale multipliée par le TRS
= b · Sur temps utile, les pertes sont déjà retirées : on compare à la cadence théorique (M1).
2. Dans le calcul du TRS, une attente de concentré venue de l'évaporateur…
a) sort du temps requis comme une pause
b) réduit le temps de fonctionnement
c) est ignorée
= b · Seuls les arrêts planifiés sortent de T_R ; l'attente réduit T_F (M8).
3. Six étapes prennent chacune 10 % de marge sur l'aval. La première est surdimensionnée de…
a) 60 %
b) environ 77 %
c) 10 %
= b · 1,1⁶ ≈ 1,77 (M10).
4. Deux échangeurs de disponibilité 0,95 en parallèle, un seul suffit. La disponibilité du couple vaut…
a) 0,9025
b) 0,9975
c) 0,95
= b · 1 − 0,05² = 0,9975 (M11).
:::
