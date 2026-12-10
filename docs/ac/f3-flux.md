# Étape 3 : quantifier les flux

*Concevoir une usine de concentré de tomate · fiche · support P2 (phase A)*

:::box
**Où on va**

[COURS] L'équipe n'a qu'un tonnage annuel ; une machine se choisit sur un **débit**. Cette étape passe de « 100 000 t/an » à un débit de conception **par poste, dans l'unité du poste**, puis vérifie qu'il résiste à la variabilité de la tomate et des apports. Elle installe aussi le vocabulaire takt / temps de cycle / goulot.
:::

## 1. Le débit se calcule sur le temps utile

[COURS] **Débit (throughput)** : quantité d'unités de flux qui traverse un point par unité de temps. Le débit de conception se calcule sur le **temps utile**, celui où la ligne produit réellement.

[COURS] Réponse spontanée : « 100 000 / 2 920 h ≈ 34 t/h ». Erreur : diviser par le calendrier. La tomate ne se stocke que quelques heures (on ne transforme que pendant les apports) et l'évaporateur supporte mal les arrêts (24 h/24 pendant la campagne).

| Temps | Valeur | Ce qu'on a retiré |
|---|---|---|
| calendaire | 8 760 h | — |
| d'ouverture | 2 160 h | hors campagne : 90 j × 24 h |
| de fonctionnement | ≈ 1 944 h | les arrêts |
| utile | ≈ 1 840 h | les pertes de cadence et de qualité |

[COURS] On dimensionne sur le temps utile : **21 % du temps calendaire**.

[EXPLICATION] Exemple du support : temps utile = 0,85 × 2 160 = 1 836 h ; tomates 655 000 / 1 836 ≈ **357 t/h** ; concentré 100 000 / 1 836 ≈ **54,5 t/h**. Variante 120 jours : 2 448 h utiles, 268 t/h de tomates.

[[sim:actemps]]

## 2. Le bilan matière, poste par poste

[COURS] Données : 357 t/h de tomates à 4,5 °Brix ; rendement en matière sèche 95 % ; pertes de masse au tri et à l'extraction 6 % ; concentré à 28 °Brix ; fût de 220 L ≈ 0,245 t net.

1. Matière sèche entrante : 357 × 0,045 ≈ **16,1 t/h**.
2. Jus : 357 × 0,94 ≈ **336 t/h** ; MS récupérée 16,1 × 0,95 ≈ **15,3 t/h**.
3. Concentré à 28 °Brix : 15,3 / 0,28 ≈ **54,5 t/h**.
4. Eau à évaporer : 336 − 54,5 ≈ **281 t/h**.
5. Fûts : 54,5 / 0,245 ≈ **222 fûts/h**, un fût toutes les 3 600 / 222 ≈ **16 s**.
6. Bouclage : 21 (pertes) + 281 (eau) + 54,5 (concentré) ≈ 357 t/h.

[COURS] Pour 1 t de tomates : 0,15 t de concentré, 0,79 t d'eau évaporée, 0,06 t de pertes. Lien avec l'exigence : 100 000 / 54,5 ≈ 1 835 h de marche, pour 1 836 h disponibles : **l'exigence est tenue, sans aucune marge**.

[COURS] **La ligne dans ses vraies unités** : réception et lavage 357 t/h de tomates ; tri 357 → 346 ; extraction 346 t/h → 336 t/h de jus ; évaporation **280 t/h d'eau à évaporer** ; stérilisation et remplissage 54,5 t/h de concentré, ≈ 220 fûts/h. De l'entrée à la sortie, le débit est divisé par plus de 6 : « 10 % de marge » n'a pas la même portée partout, et **l'évaporateur ne se mesure même pas en débit de produit**.

[[sim:acbilan]]

:::box
**À retenir**

- Débit = quantité / temps utile, jamais / calendrier.
- La matière sèche se conserve : c'est elle qui relie les postes.
- Chaque poste a sa grandeur dimensionnante : t/h de tomates, t/h de jus, t/h d'eau évaporée, fûts/h.
:::

## 3. L'évaporateur est acheté en eau : le Brix de conception

[COURS] Une fois construit, l'évaporateur retire au plus \(E = 280\) t/h d'eau. Avec une tomate de Brix \(B_T\) (Brix du jus assimilé à celui de la tomate) :

- la matière sèche se conserve : \(Q_{jus}\,B_T = Q_c \times 28\) ;
- l'eau évaporée est la différence : \(E = Q_{jus} - Q_c\) ;
- on élimine \(Q_{jus}\) : \[ Q_c = E\,\frac{B_T}{28 - B_T}. \]

[COURS] Vérification à 4,5 °Brix : 280 × 4,5 / 23,5 ≈ 54 t/h. À 4,0 °Brix : 47 t/h, **13 % de concentré en moins**. Or le Brix réel est sous la moyenne environ une fois sur deux.

[COURS] **La règle** : calculer l'évaporateur avec le Brix que les tomates atteignent ou dépassent **8 jours sur 10**, pas avec la moyenne. Exemple de 10 jours (3,9 · 4,1 · 4,2 · 4,3 · 4,4 · 4,6 · 4,7 · 4,8 · 4,9 · 5,1, moyenne 4,5) : Brix de conception 4,2, d'où \(E = 54 \times (28 - 4{,}2)/4{,}2 \approx 306\) t/h (+ 9 %). Sur la moyenne, 5 jours sur 10 sous les 54 t/h ; sur 4,2, 2 jours sur 10. Le « 8 sur 10 » est le **risque accepté** : on l'écrit et on le justifie.

[[sim:acbrix]]

## 4. Moyenne, pointe et débit de conception

[COURS] **Débit de conception** : débit retenu pour dimensionner un poste, choisi sur un **profil**, selon le rôle du poste et le risque accepté. Ce qui reçoit suit la pointe ; ce qui transforme lisse ; l'écart entre les deux sera un stock (étape 4).

[COURS] Profil hebdomadaire des apports (illustratif) : moyenne 8 600 t/j, pointe 12 500 t/j en semaine 5 (**1,45 × la moyenne**), 8 semaines sur 13 au-dessus de la moyenne. Une capacité calée sur la moyenne refuse ≈ 97 300 t de tomates (**12,4 %** des apports, ≈ 14 900 t de concentré) et ne tourne pourtant qu'à **88 %** d'utilisation : les semaines creuses ne rattrapent pas les pleines, car la tomate ne se garde que quelques heures. *Ce qui dépasse la capacité est perdu, pas différé.*

[COURS] Arbitrage : sur la pointe (12 500 t/j), 0 % perdu, +45 % de capacité, 69 % d'utilisation ; à 10 000 t/j, 5,3 % perdus, +16 %, 81 %. Trois prix au choix : de la capacité, de la matière perdue, ou des apports organisés (contrats, calendrier de récolte, second bassin). Écrêter la pointe coûte souvent moins que la servir.

[COURS] **Deux logiques.** Réception : suivre la pointe (on ne commande pas les arrivées, la tomate est périssable, la marge coûte peu). Transformation : rester lisse (l'évaporateur est le poste le plus cher, il marche bien en régime stable, sur la pointe il serait sous-utilisé). *On met la marge là où elle coûte le moins, et on protège le poste cher à débit constant.*

[[sim:acprofil]]

:::box
**À retenir**

- Dimensionner l'évaporateur sur un Brix de conception (dépassé 8 jours sur 10), pas sur la moyenne.
- La moyenne dit combien, le profil dit quand.
- Pour un produit qui ne se stocke pas, une capacité calée sur la moyenne se paie en matière perdue.
:::

## 5. Takt, temps de cycle, goulot

[COURS] Le même débit, lu à l'échelle d'une unité :

- **takt time** \(TT = 1/R\) : temps disponible pour chaque unité, il vient de la **demande** (222 fûts/h → 16 s/fût) ;
- **temps de cycle** \(CT = 1/C\) : temps qu'une ressource passe sur une unité, il vient de la **ressource** (une tête de remplissage à 60 fûts/h → 60 s) ;
- avec \(m\) ressources en parallèle, l'étape sort une unité toutes les \(CT/m\) ; il en faut \(m \ge \lceil CT / TT \rceil\) (60 / 16 ≈ 3,7 → 4 têtes) ;
- l'étape dont \(CT/m\) dépasse le takt est le **goulot** : le débit de la chaîne est celui de son étape la plus lente.

[COURS] Réception, apports étalés sur 20 h : 8 560 t/20 h → 428 t/h ; ÷ 15 t par camion → 29 camions/h ; takt 60/29 ≈ **2,07 min**. Pesée 1,8 min, contrôle labo 6 min, déchargement 40 min : 1 pont-bascule suffit (on en garde 2), 6/2,07 ≈ 2,9 → **3 laborantins**, 29 × 40/60 ≈ 20 postes de déchargement. Apports concentrés sur 12 h : 714 t/h, 48 camions/h, takt 1,25 min : 2 ponts, 5 laborantins, 32 postes. **Étaler la collecte réduit d'environ 40 % les ressources de réception.**

[COURS] Avec **2 laborantins** au lieu de 3 : capacité 20 camions/h (u = 29/20 = 1,45 > 1). La réception ne sort que 300 t/h ; la file gagne 9 camions/h (180 camions, ≈ 2 700 t au soleil après 20 h, le dernier attend ≈ 9 h) ; la ligne tourne à 84 %, ≈ 16 000 t de concentré perdues. Avec 3 : CT/m = 2,0 min < takt, mais u = 0,97 (file à la moindre variabilité) ; avec 4 : u = 0,73. *Le goulot n'est pas forcément la machine la plus chère.*

[COURS] Vocabulaire : unité de flux, temps de cycle, temps de réglage (setup : NEP, changement de format), débit, capacité (\(m/CT\)), takt, **temps de traversée** (temps total d'une unité dans le processus), temps de transfert.

[[sim:actakt]]

:::box
**À retenir**

- Le takt vient de la demande, le temps de cycle de la ressource ; leur rapport donne le nombre de ressources.
- Le goulot est l'étape dont CT/m dépasse le takt ; il peut coûter quelques milliers d'euros.
- Viser u proche de 1 crée des files dès la moindre variabilité.
- Pièges : diviser par 8 760 h, un seul débit pour toute la ligne, additionner des pointes non simultanées, « sur l'année ça se compense ».
:::

:::metier
- **Le Brix de conception est un quantile.** Dimensionner sur la valeur dépassée 8 jours sur 10, c'est choisir le quantile à 20 % d'une entrée aléatoire. En quantification d'incertitude, on dimensionne exactement ainsi : sur un quantile ou une probabilité de défaillance acceptée, jamais sur la moyenne d'une entrée qui varie.
- **Moyenne contre profil.** En thermique du bâtiment, une installation dimensionnée sur la température moyenne d'hiver ne chauffe pas les jours froids. La puissance se calcule sur une température de base (un quantile), comme ici la capacité sur la pointe.
:::

## Vérification des connaissances

:::qcm Vérification — étape 3
1. Sur quel temps calcule-t-on le débit de conception de la ligne ?
a) l'année civile, 8 760 h
b) le temps d'ouverture de la campagne, sans retirer les pertes
c) le temps utile, où la ligne produit réellement
d) 250 jours de 8 h
= c · Ici ≈ 1 840 h, soit 21 % du calendrier.
2. Quelle grandeur dimensionne l'évaporateur ?
a) les t/h de tomates reçues
b) les t/h de concentré produit
c) les t/h d'eau à évaporer
d) les fûts/h
= c · Environ 280 t/h d'eau au Brix moyen ; il « s'achète en eau ».
3. À eau évaporée fixée, si le Brix de la tomate baisse de 4,5 à 4,0…
a) le concentré produit augmente
b) le concentré produit baisse d'environ 13 %
c) rien ne change
d) le concentré produit baisse de 50 %
= b · \(Q_c = E\,B_T/(28 - B_T)\) : 54 → 47 t/h.
4. Le Brix de conception recommandé est…
a) la moyenne de la campagne
b) le Brix maximal observé
c) le Brix atteint ou dépassé 8 jours sur 10, choix justifié comme risque accepté
d) 28 °Brix
= c · Ici 4,2 au lieu de 4,5, soit un évaporateur de 306 t/h au lieu de 280.
5. Une capacité de ligne calée sur la moyenne des apports…
a) traite tout, car les semaines creuses compensent
b) perd la matière des semaines de pointe et reste sous-utilisée
c) est toujours la bonne décision
d) n'a pas d'effet sur la réception
= b · La tomate ne se reporte pas d'une semaine sur l'autre : 12,4 % perdus pour 88 % d'utilisation.
6. 29 camions/h arrivent ; un contrôle dure 6 min. Combien de laborantins au minimum ?
a) 2
b) 3
c) 5
d) 29
= b · Takt 60/29 ≈ 2,07 min ; ⌈6/2,07⌉ = ⌈2,9⌉ = 3.
7. Avec 2 laborantins seulement, que se passe-t-il ?
a) rien, la fosse absorbe
b) le laboratoire devient le goulot : 20 camions/h sortent, la file grandit de 9 camions/h
c) l'évaporateur devient le goulot
d) les ponts-bascules saturent
= b · CT/m = 3 min > takt 2,07 min : u = 1,45, la réception bride toute l'usine.
8. Pourquoi la réception suit-elle la pointe alors que l'évaporateur reste lisse ?
a) parce que la réception coûte peu à surdimensionner et ne peut pas commander les arrivées, alors que l'évaporateur est cher et marche bien en régime stable
b) parce que l'évaporateur est plus rapide
c) parce que la réception n'a pas de capacité
d) c'est une convention sans raison
= a · On place la marge là où elle coûte le moins ; l'écart devient un stock (étape 4).
:::
