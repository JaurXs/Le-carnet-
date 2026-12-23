# Méthodes des TD : tout ce qu'il faut savoir faire

*Analyse et conception · TD 1 à 4 · les méthodes, pas les corrections*

:::box
**Où on va**

[AJOUT] Les fiches TD donnent l'énoncé puis le corrigé. Ici, on rassemble les **18 méthodes** qu'il faut savoir appliquer pour réussir n'importe quel exercice de ce type. Chaque méthode dit **quand** l'utiliser, les **étapes**, les **pièges** et un **exemple court** tiré de tes TD. Toutes les formules viennent de ton cours et de tes TD (rappels de TD 3 et TD 4, corrigé du TD 2).

**Comment s'en servir** : face à une question, trouve son type dans le tableau ci-dessous, applique la méthode, puis vérifie avec le corrigé de la fiche TD.
:::

## 0. Quelle méthode pour quelle question ?

| La question demande… | Méthode |
|---|---|
| un takt, une cadence demandée | M1 + M2 |
| le goulot d'une ligne | M3 |
| si la ligne tient, une marge, un TRS minimal | M4 |
| un temps de traversée, une part de valeur ajoutée | M5 |
| un stock qui monte et descend, un stock maximal | M6 |
| l'attente de la dernière unité, une attente maximale | M7 |
| un TRS, A, P, Q, des pertes | M8 |
| un nombre de machines, un taux d'utilisation | M1 + M9 |
| l'effet de marges prises à chaque étape | M10 |
| la disponibilité d'une chaîne, redondance ou tampon | M11 |
| un séjour moyen, un stock moyen, vérifier des KPI | M12 |
| étaler des livraisons pour respecter une attente | M13 |
| un séjour dans un maillon où la matière change (jus, matière sèche) | M14 |
| équilibrer une ligne (LCR, RPW), efficacité, lissage | M15 |
| montrer qu'un nombre de postes est impossible | M16 |
| comparer des organisations (lignes, journées) | M17 |
| comparer des implantations, des distances, des contraintes | M18 |

## 1. Temps et cadences (TD 1, TD 3)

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

### M2. Takt time et cadence demandée

[AJOUT] **Quand** : on donne une quantité à produire et une durée.

**Formule générale**

\[ n_u=\Big\lceil \frac{M}{q_u}\Big\rceil,\qquad T_{takt}=\frac{T_{dispo}}{n_u},\qquad c=\frac{n_u}{T_{dispo}}=\frac{1}{T_{takt}}\quad\Big(=\frac{3\,600}{T_{takt}[\mathrm s]}\ \text{unités/h}\Big) \]

Notations : M quantité physique demandée (t, kg, litres…) ; \(q_u\) quantité physique par unité de flux (t par fût, pièces par carton) ; \(n_u\) nombre d'unités de flux, arrondi au-dessus ; \(T_{dispo}\) temps disponible **sur la base choisie** (M1) ; \(T_{takt}\) temps alloué par unité ; c cadence demandée.

**Étapes**
1. Convertir la quantité en **unités de flux** (fûts, cartons) et **arrondir au-dessus** (on ne livre pas un demi-fût).
2. Choisir la base de temps (M1).
3. Takt = temps disponible / nombre d'unités ; cadence = 3 600 / takt (unités/h).

**Pièges** : oublier de convertir en unités ; donner un seul takt sans dire sa base.

**Application** : 100 000 t / 0,22 t = 454 546 fûts ; sur ouverture, takt = 2 160 × 3 600 / 454 546 ≈ 17,1 s, soit 210,4 fûts/h ; sur temps utile ≈ 14,5 s, soit 247,6 fûts/h.

[[sim:actakt]]

### M3. Trouver le goulot d'une ligne

[AJOUT] **Quand** : plusieurs postes en série, temps donnés dans des unités différentes.

**Formule générale**

\[ t_k=\frac{t_{\text{lot},k}}{b_k},\qquad t_g=\max_k\,t_k,\qquad C_{th}=\frac{1}{t_g} \]

Notations : poste k ; \(t_{\text{lot},k}\) temps pour traiter un lot ; \(b_k\) nombre d'unités par lot (\(b_k=1\) si le poste traite les unités une par une) ; \(t_k\) temps **par unité** ; \(t_g\) temps du goulot ; \(C_{th}\) capacité théorique de la ligne entière, fixée par le goulot.

**Étapes**
1. Ramener chaque poste à **la même unité** (s par fût). Un poste qui traite un lot : temps du lot / taille du lot.
2. Le goulot est le poste au **plus grand temps par unité**. Il fixe la capacité de la ligne.

**Pièges** : comparer 40 s par palette à 13 s par fût sans diviser par 4.

**Application** : P5 = 40 s / 4 fûts = 10 s/fût ; temps 10, 13, 9, 8, 10 s → goulot P2 (13 s).

### M4. La ligne tient-elle ? Marge et TRS minimal

[AJOUT] **Quand** : après M2 et M3.

**Formule générale**

\[ C_{th}=\frac{1}{t_g},\qquad C_{\text{réelle}}=\mathrm{TRS}\times C_{th},\qquad m=\frac{C_{\text{réelle}}}{c_R}-1,\qquad \mathrm{TRS}_{min}=\frac{c_R}{C_{th}} \]

Notations : \(t_g\) temps du goulot (M3) ; \(c_R=n_u/T_R\) cadence demandée ramenée au **temps requis** (M1, M2) ; m marge relative (la ligne tient si m ≥ 0, c'est-à-dire si \(\mathrm{TRS}\ge\mathrm{TRS}_{min}\)). Avec \(t_g\) en secondes et c en unités/h, \(C_{th}=3\,600/t_g\).

**Étapes**
1. Capacité théorique \(C_{th}=1/t_g\) (soit \(3\,600/t_g\) unités/h si \(t_g\) est en secondes).
2. Cadence réelle prévue \(C_{\text{réelle}}=\mathrm{TRS}\times C_{th}\).
3. Comparer à la cadence demandée \(c_R\) **sur temps requis** (ici égal à l'ouverture, sans arrêt planifié) ; marge \(m=C_{\text{réelle}}/c_R-1\).
4. TRS minimal \(\mathrm{TRS}_{min}=c_R/C_{th}\).

**Pièges** : la marge repose sur un TRS **prévu** : comparer le TRS minimal au TRS **mesuré** (TD 3 : 0,748 < 0,76, la marge a disparu).

**Application** : 3 600 / 13 ≈ 276,9 fûts/h ; × 0,85 ≈ 235,4 ; marge 235,4 / 210,4 − 1 ≈ + 11,9 % ; TRS minimal 210,4 / 276,9 ≈ 0,76.

### M5. Temps de traversée et part de valeur ajoutée

[AJOUT] **Quand** : on donne des temps opératoires et des attentes.

**Formule générale**

\[ T_{op}=\sum_j t_j,\qquad T_{trav}=T_{op}+\sum_j w_j,\qquad \text{VA}=\frac{T_{op}}{T_{trav}} \]

Notations : \(t_j\) temps de l'opération j subie par **une** unité ; \(w_j\) attente avant l'opération j (file, transport, stock) ; \(T_{trav}\) temps de traversée ; VA part de valeur ajoutée.

**Étapes**
1. Temps opératoire = somme des temps des opérations que subit **une** unité (pour un lot, l'unité subit l'opération complète).
2. Traversée = opératoire + somme des attentes.
3. Part de valeur ajoutée = opératoire / traversée.
4. Où agir : sur les **attentes** les plus longues ; l'attente devant le goulot ne baisse qu'en augmentant sa capacité ; accélérer un poste non goulot ne sert à rien.

**Pièges** : préciser l'hypothèse pour un poste par lot (40 s ou 10 s par fût) et donner les deux résultats si c'est ambigu.

**Application** : 80 s d'opérations, 210 s de traversée, valeur ajoutée ≈ 38 %.

## 2. Stocks et attentes (TD 1, TD 2)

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

## 3. Capacités et fiabilité (TD 3)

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

## 4. Équilibrage et implantation (TD 4)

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

- Toujours dire la **base de temps** et l'**unité** de chaque débit (M1, M14).
- Moyennes → Little (M12) ; pics → accumulation (M6) ; attente d'une unité → FIFO (M7).
- Capacité réelle = \(C_{nom} \times TRS\) ; N arrondi au-dessus (M9) ; marges qui se multiplient (M10).
- Équilibrage : \(N_{min}\) est une borne, l'arrangement décide (M15, M16) ; implantation : coût puis contraintes (M18).
:::

## Vérification des connaissances

:::qcm Les méthodes des TD
1. Une demande de 247,6 fûts/h calculée sur temps utile se compare à…
a) la cadence réelle observée
b) la cadence théorique de la machine
c) la cadence nominale multipliée par le TRS
= b · Sur temps utile, les pertes sont déjà retirées : on compare à la cadence théorique (M1).
2. P5 palettise 4 fûts en 40 s, P2 remplit en 13 s/fût. Le goulot est…
a) P5, 40 s
b) P2, 13 s/fût
c) impossible à dire
= b · P5 ramené au fût vaut 10 s (M3).
3. Arrivées 714 t/h de 6 h à 18 h, sortie 357 t/h en continu, fosse vide à 6 h. Le stock maximal vaut…
a) 2 142 t
b) 4 284 t
c) 8 568 t
= b · (714 − 357) × 12 = 4 284 t à 18 h (M6).
4. L'attente de la dernière tomate arrivée à 18 h (FIFO, 357 t/h) vient de…
a) la loi de Little appliquée aux maxima
b) la quantité devant elle divisée par le débit de sortie
c) le stock moyen divisé par le débit
= b · W = 4 284 / 357 = 12 h : raisonnement FIFO, pas Little (M7).
5. Un rapport donne 900 t d'encours moyen et 6 h de séjour moyen pour une fosse à 357 t/h. On conclut…
a) c'est cohérent
b) le débit implicite est 150 t/h : incohérent avec 357 t/h
c) la fosse est trop petite
= b · Little sert d'audit des KPI (M12).
6. Dans le calcul du TRS, une attente de concentré venue de l'évaporateur…
a) sort du temps requis comme une pause
b) réduit le temps de fonctionnement
c) est ignorée
= b · Seuls les arrêts planifiés sortent de T_R ; l'attente réduit T_F (M8).
7. Six étapes prennent chacune 10 % de marge sur l'aval. La première est surdimensionnée de…
a) 60 %
b) environ 77 %
c) 10 %
= b · 1,1⁶ ≈ 1,77 (M10).
8. Deux échangeurs de disponibilité 0,95 en parallèle, un seul suffit. La disponibilité du couple vaut…
a) 0,9025
b) 0,9975
c) 0,95
= b · 1 − 0,05² = 0,9975 (M11).
9. En LCR, une tâche est « disponible » quand…
a) elle tient dans le temps restant du poste
b) tous ses prédécesseurs sont placés et elle tient dans le temps restant
c) elle est la plus longue de la liste
= b · Précédences d'abord, puis le temps restant ; LCR choisit ensuite la plus longue (M15).
10. Pour prouver qu'une ligne à 6 postes est impossible, on montre que…
a) N_min est supérieur à 6
b) les temps morts forcés de certains postes dépassent le temps mort total disponible
c) l'efficacité dépasse 100 %
= b · Ici N_min = 6 : la borne ne suffit pas, il faut les temps morts forcés (M16).
:::
