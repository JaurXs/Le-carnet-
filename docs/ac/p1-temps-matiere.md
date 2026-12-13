# En profondeur : temps et matière, du tonnage au débit

*Analyse et conception · compréhension profonde · un seul fil : pourquoi on ne mélange jamais une tonne perdue et une heure perdue*

:::box
**Où on va**

Tout le cours repose sur une distinction que le calcul « naturel » de 514 machines a ratée : **la matière** (ce qui entre, se transforme, sort) et **le temps** (pendant combien d'heures les machines produisent vraiment). On reconstruit les deux comptabilités séparément, on les relie au bon endroit (le débit), puis on lit ce même débit à l'échelle d'une unité (takt, temps de cycle, goulot).

Légende : [COURS] vient de tes supports, [EXPLICATION] développe un point des supports, [AJOUT] vient de moi.
:::

## 1. Deux comptabilités qui ne se mélangent pas

:::box
**Où on va** · *transition ajoutée*

On commence par le constat qui ouvre le cours : un calcul juste en arithmétique, faux en raisonnement. Il faut comprendre exactement où il se trompe pour ne jamais le refaire.
:::

[COURS] Le calcul naïf remonte la ligne en divisant à chaque poste par son TRS et ses taux : 1,94 Mt de tomates pour 100 000 t de concentré, soit 19,4 t par tonne. La physique en demande ≈ 6,6.

:::box
[COURS] **Le calcul naïf, en entier**

**Le principe.** On part de ce qu'on veut en sortie, **100 000 t de concentré**, et on remonte la ligne de l'aval vers l'amont. À chaque poste, on divise ce qui sort par **tous** les coefficients de la fiche : le TRS, le rendement matière η et le taux de qualité q. Ça donne ce qui doit entrer dans ce poste, qui est aussi ce qui sort du poste d'avant.

| Poste (de l'aval vers l'amont) | Ce qui sort | On divise par | Ce qui doit entrer |
|---|---|---|---|
| 8 · Remplisseuse | 100 000 t | TRS 0,80 et contrôle des fûts 0,98 | 127 551 t |
| 7 · Stérilisateur | 127 551 t | TRS 0,85 | 150 060 t |
| 6 · Évaporateur | 150 060 t | TRS 0,85, rendement massique 0,16, contrôle Brix 0,97 | 1 137 508 t |
| 5 · Raffineur | 1 137 508 t | TRS 0,88, rendement en jus 0,97 | 1 332 600 t |
| 4 · Broyeur | 1 332 600 t | TRS 0,90 | 1 480 667 t |
| 3 · Table de tri | 1 480 667 t | TRS 0,90, tomates gardées 0,97 | 1 696 068 t |
| 2 · Laveuse | 1 696 068 t | TRS 0,92 | 1 843 552 t |
| 1 · Réception | 1 843 552 t | TRS 0,95 | **1 940 581 t** |

**Puis les machines.** La campagne dure 90 jours × 24 h = **2 160 h**. Pour chaque poste : débit requis = tonnage entrant ÷ 2 160 h ; capacité nominale = débit ÷ TRS ; nombre de machines = capacité nominale ÷ capacité d'une machine, arrondi au-dessus. Exemple, la réception : 1 940 581 ÷ 2 160 ≈ 898 t/h, ÷ 0,95 ≈ 946 t/h, ÷ 12 t/h par trémie = **79 trémies**.

**Le résultat.** 1,94 Mt de tomates à acheter, dont 1,84 Mt de « pertes » (95 % de ce qui entre), ≈ 900 t/h en réception (36 camions de 25 t par heure, jour et nuit), **514 machines** et ≈ 18 000 m². Aucune erreur d'arithmétique, et pourtant c'est faux : 19,4 t de tomates par tonne de concentré, quand la physique en demande ≈ 6,6.

[EXPLICATION] **Où est la faute ?** Regarde la colonne « on divise par » : le TRS y figure à chaque ligne, avec les rendements matière. Or le TRS mesure du **temps** perdu (pannes, ralentissements), pas des tomates détruites. Le diviser dans le bilan matière gonfle le tonnage de 0,95 × 0,92 × 0,90 × 0,90 × 0,88 × 0,85 × 0,85 × 0,80 ≈ 1/2,78 : c'est l'erreur « × 2,78 » qu'on manipule juste en dessous. (La même erreur se reproduit dans la ligne « capacité nominale = débit ÷ TRS », appliquée à un débit déjà gonflé par le TRS.)
:::

[AJOUT] **Image.** Une boulangerie fait 100 baguettes par jour. Le four est en panne 10 % du temps. Faut-il acheter 10 % de farine en plus ? Non : pendant la panne, la farine attend dans le sac, elle n'est pas détruite. Il faut un four **plus rapide** (ou plus de fours), pas plus de farine. La panne coûte du **temps**, pas de la **matière**.

[EXPLICATION] Deux comptabilités, donc :

- **Le bilan matière** dit combien de tonnes entrent pour combien de tonnes qui sortent. Il ne connaît que les pertes physiques (écarts de tri, peaux et pépins, eau évaporée) et les conservations (la matière sèche).
- **Le bilan de temps** dit pendant combien d'heures la ligne produit des unités bonnes. Il ne connaît que les arrêts, les ralentissements et les rebuts, résumés par le TRS.

[EXPLICATION] Elles se rencontrent en un seul endroit : le **débit** = quantité (bilan matière) ÷ temps utile (bilan de temps). Une perte de temps augmente le débit à installer, jamais la quantité à acheter.

[COURS] Les quatre erreurs : TRS divisé comme un rendement (× 2,78), eau évaporée prise pour une perte, qualité comptée deux fois (× 1,05), unités confondues (fûts lus comme des tonnes, ÷ 5). *Les deux tiers du résultat viennent d'une confusion entre temps et matière.*

[[sim:acnaif]]

:::box
**À retenir**

- Une heure perdue se compense par de la capacité (t/h), une tonne perdue par de la matière (t).
- Bilan matière et bilan de temps se rencontrent dans le débit, nulle part ailleurs.
- Contrôler à chaque poste : t de tomates par t de concentré ≈ 6,6, pas 19.
:::

## 2. Le bilan de temps : du calendrier au temps utile

:::box
**Où on va** · *transition ajoutée*

On construit d'abord le dénominateur du débit : le temps. C'est là que vit le TRS, et c'est le seul endroit où il a le droit d'apparaître.
:::

[COURS] Temps calendaire 8 760 h → temps d'ouverture 2 160 h (la campagne : 90 j × 24 h) → temps de fonctionnement ≈ 1 944 h (après les arrêts) → temps utile ≈ 1 840 h (après les pertes de cadence et de qualité).

[COURS] Le TD 3 donne la décomposition :

\[ TRS = \underbrace{\frac{T_F}{T_R}}_{A,\ \text{disponibilité}} \times \underbrace{\frac{n\,t_c}{T_F}}_{P,\ \text{performance}} \times \underbrace{\frac{n_{bons}}{n}}_{Q,\ \text{qualité}} = \frac{n_{bons}\,t_c}{T_R}. \]

[EXPLICATION] Lis la dernière fraction : \(n_{bons}\,t_c\) est le temps qu'il aurait fallu pour produire les unités bonnes **à la cadence théorique, sans aucun arrêt**. C'est le **temps utile**. Le TRS est donc la part du temps requis réellement transformée en produit bon. Les trois facteurs ne sont que trois façons de perdre ce temps : la machine arrêtée (A), la machine qui tourne lentement ou par à-coups (P), la machine qui produit des rebuts (Q).

[AJOUT] **Pourquoi Q est du temps, pas de la matière.** Un fût rebuté a occupé la machine pendant \(t_c\) pour rien : c'est du temps perdu. Le concentré hors tolérance, lui, est recyclé : la matière n'est pas perdue. C'est pourquoi le Q de la remplisseuse ne doit pas réapparaître dans le bilan matière (erreur 3).

[COURS] Exemple (TD 3) : \(T_R\) = 450 min, \(T_F\) = 399,6 min, A = 0,888, P = 0,861, Q = 0,978, **TRS ≈ 0,748**.

[[sim:actrs]]

[COURS] D'où la règle de dimensionnement du TD 3 : \(N = D_{requis}/(C_{nom} \times TRS)\), avec \(D_{requis}\) sur le **temps requis**. Le TRS transforme une capacité nominale en capacité réelle ; il s'applique **une seule fois**, du côté des capacités.

[[sim:actemps]]

:::box
**À retenir**

- TRS = temps utile / temps requis = \(n_{bons} t_c / T_R\).
- Débit sur temps utile ↔ capacité théorique ; débit sur temps requis ↔ capacité × TRS.
- Diviser un débit déjà « utile » par le TRS compte les pertes deux fois (21 machines au lieu de 16 au TD 3).
:::

## 3. Le bilan matière : suivre ce qui se conserve

:::box
**Où on va** · *transition ajoutée*

Le numérateur du débit maintenant : la matière. La difficulté est que la matière change de nature à chaque poste ; l'astuce est de suivre ce qui, lui, ne change pas.
:::

[COURS] La matière sèche se conserve (aux pertes près) : 357 t/h de tomates à 4,5 °Brix portent 16,1 t/h de MS ; 95 % passent dans le jus (15,3 t/h) ; un concentré à 28 °Brix qui porte 15,3 t/h de MS pèse 15,3/0,28 ≈ 54,5 t/h ; l'eau évaporée est la différence 336 − 54,5 ≈ 281 t/h.

[EXPLICATION] Le °Brix est assimilé à une **fraction massique** de matière sèche : 4,5 °Brix = 4,5 % de la masse. L'évaporation enlève de l'eau, jamais de la matière sèche : la masse de MS est le fil qui relie la tomate au fût. D'où la forme générale :

\[ Q_{sortie} = Q_{entrée}\,\frac{B_{entrée}}{B_{sortie}}, \qquad E = Q_{entrée} - Q_{sortie} = Q_{entrée}\Big(1 - \frac{B_{entrée}}{B_{sortie}}\Big). \]

[COURS] La ligne dans ses vraies unités : 357 t/h de tomates, 346 t/h après tri, 336 t/h de jus, 280 t/h d'eau à évaporer, 54,5 t/h de concentré, ≈ 222 fûts/h.

[AJOUT] **Pourquoi le maximum physique est ≈ 6,6 t/t.** Pour 1 t de concentré à 28 °Brix, il faut 0,28 t de MS ; à 4,5 % dans la tomate et 95 % récupérés, il faut 0,28/(0,045 × 0,95) ≈ 6,55 t de tomates. C'est le 655 000 t pour 100 000 t du cours.

[[sim:acbilan]]

:::box
**À retenir**

- Suivre la matière sèche : \(Q_s = Q_e B_e / B_s\), eau évaporée = différence.
- L'eau évaporée est le produit de l'évaporateur, pas une perte (elle revient en condensats).
- ≈ 6,55 t de tomates par tonne de concentré à 4,5 → 28 °Brix.
:::

## 4. Quand l'entrée varie : le Brix de conception

:::box
**Où on va** · *transition ajoutée*

Le bilan matière a été fait avec un Brix moyen. Mais l'évaporateur, une fois acheté, ne sait faire qu'une chose : retirer une quantité d'eau donnée. On regarde ce qui se passe quand la tomate n'est pas moyenne.
:::

[COURS] À eau évaporée fixée E : \(Q_c = E\,B_T/(28 - B_T)\). 280 t/h d'eau donnent 54 t/h de concentré à 4,5 °Brix, 47 t/h à 4,0.

[EXPLICATION] La fonction \(B \mapsto B/(28-B)\) est **croissante et convexe** : quand la tomate est moins riche, il faut évaporer plus d'eau pour la même matière sèche, et la production chute plus vite qu'en proportion. Une tomate à 4,0 au lieu de 4,5 (− 11 % de Brix) fait perdre 13 % de concentré.

[COURS] Règle : dimensionner sur le Brix atteint ou dépassé **8 jours sur 10** (ici 4,2), d'où \(E = 54 \times (28 - 4{,}2)/4{,}2 \approx 306\) t/h. Le « 8 sur 10 » est un risque accepté, écrit et justifié.

[AJOUT] En langage statistique, 4,2 est le **quantile à 20 %** de la distribution du Brix sur la campagne. Dimensionner sur la moyenne, c'est accepter d'être en dessous de l'objectif environ un jour sur deux.

[[sim:acbrix]]

:::box
**À retenir**

- Un équipement « acheté en eau » produit moins quand l'entrée est moins riche, plus que proportionnellement.
- Brix de conception = quantile choisi (dépassé 8 jours sur 10), écrit comme un risque accepté.
:::

## 5. Lire le débit à l'échelle d'une unité : takt, temps de cycle, goulot

:::box
**Où on va** · *transition ajoutée*

On a des débits de ligne. Mais sur le terrain on connaît des durées (6 min pour contrôler un camion, 127 s pour remplir un fût). Le takt et le temps de cycle sont le même débit lu à l'envers, et leur comparaison désigne le goulot.
:::

[COURS] Takt \(TT = 1/R\) (vient de la demande), temps de cycle \(CT = 1/C\) (vient de la ressource), \(m \ge \lceil CT/TT \rceil\) ressources en parallèle, et le goulot est l'étape dont \(CT/m\) dépasse le takt.

[EXPLICATION] **Pourquoi \(CT/m\).** Si 3 laborantins contrôlent chacun un camion en 6 min, en régime établi un camion sort toutes les 2 min : la capacité est \(m/CT\) = 30 camions/h. L'étape suit la demande si \(m/CT \ge R\), soit \(CT/m \le TT\).

[EXPLICATION] **Pourquoi le goulot fixe le débit de toute la chaîne.** En série, chaque unité doit passer par toutes les étapes ; aucune ne peut sortir plus vite que l'étape la plus lente ne la laisse passer. En amont du goulot, une file grandit ; en aval, les étapes attendent. Exemple du cours : 2 laborantins (20 camions/h) pour 29 arrivées/h : la file gagne 9 camions/h, la ligne ne reçoit que 300 t/h au lieu de 357 et tourne à 84 %.

[EXPLICATION] **Le taux d'utilisation** \(u = R/(m/CT)\) mesure la tension : u > 1, la file grandit sans limite ; u proche de 1, la moindre variabilité crée des files (étape 7 du cours) ; d'où 4 laborantins (u = 0,73) plutôt que 3 (u = 0,97) si l'on veut absorber les aléas.

[[sim:actakt]]

[COURS] Le **profil** des apports est un levier : étaler la collecte de 12 h à 20 h réduit d'environ 40 % les ressources de réception (5 → 3 laborantins, 32 → 20 quais).

:::box
**À retenir**

- Le takt vient de la demande, le temps de cycle de la ressource : \(m = \lceil CT/TT \rceil\).
- Le goulot est l'étape la plus chargée, pas la plus chère.
- u proche de 1 = files dès la moindre variabilité ; garder une marge là où elle coûte peu.
:::

:::metier
- **Séparer les comptabilités, c'est la base d'un modèle propre.** En simulation énergétique d'un bâtiment, on ne mélange pas une énergie (kWh, comptabilité « matière ») et une puissance (kW, débit) ; dimensionner une chaudière sur une consommation annuelle est exactement l'erreur « tonnage annuel / 8 760 h » de l'étape 3.
- **Le goulot en calcul numérique.** Dans une chaîne de calcul (maillage, résolution, post-traitement), le temps total est fixé par l'étape la plus lente ; accélérer les autres ne sert à rien. Même raisonnement, mêmes chiffres CT/m.
:::

## Vérification des connaissances

:::qcm Vérification — temps et matière
1. Une laveuse a un TRS de 0,92. Faut-il acheter 1/0,92 fois plus de tomates ?
a) oui, pour compenser les pertes
b) non : le TRS mesure du temps perdu ; il augmente la capacité à installer, pas le tonnage à acheter
c) oui, mais seulement pour la laveuse
d) non, le TRS n'a aucun effet
= b · Pendant un arrêt, les tomates attendent ; elles ne sont pas détruites.
2. \(n_{bons}\,t_c\) représente…
a) le temps d'ouverture
b) le temps utile : le temps qu'il aurait fallu pour produire les unités bonnes à cadence théorique sans arrêt
c) le temps de fonctionnement
d) le temps de cycle
= b · D'où TRS = \(n_{bons} t_c / T_R\).
3. Pour 1 t de concentré à 28 °Brix à partir de tomates à 4,5 °Brix (95 % de MS récupérée), il faut environ…
a) 1,6 t de tomates
b) 6,55 t de tomates
c) 19,4 t de tomates
d) 28 t de tomates
= b · 0,28 / (0,045 × 0,95) ≈ 6,55.
4. Pourquoi une baisse de Brix de 11 % fait-elle perdre 13 % de concentré à évaporateur fixé ?
a) parce que \(B/(28-B)\) est croissante et convexe : il faut aussi évaporer plus d'eau par tonne de MS
b) par erreur d'arrondi
c) parce que le TRS baisse
d) parce que le fût est plus lourd
= a · Moins de MS par tonne de jus et plus d'eau à retirer pour chaque tonne de MS.
5. 3 laborantins à 6 min par camion. Capacité ?
a) 10 camions/h
b) 18 camions/h
c) 30 camions/h
d) 60 camions/h
= c · \(m/CT\) = 3/6 camions par minute = 30 camions/h.
6. Le goulot d'une chaîne en série est…
a) l'équipement le plus cher
b) l'étape dont la capacité (m/CT), rapportée à la même unité de flux, est la plus faible face au besoin
c) la première étape
d) l'étape la plus longue en temps de cycle, même si elle a beaucoup de ressources
= b · Deux laborantins peuvent brider un évaporateur de plusieurs dizaines de millions.
:::
