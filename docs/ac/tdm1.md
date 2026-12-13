# Méthodes du TD 1

*Analyse et conception · fiche méthode du TD 1 — Analyse des flux et des temps de production · à revoir juste avant de refaire le TD*

:::box
**Où on va**

[AJOUT] Le TD 1 suit une chaîne de production d'un bout à l'autre : choisir la bonne base de temps, calculer la cadence demandée, trouver le goulot, vérifier que la ligne tient, puis suivre un stock qui monte et descend et l'attente qu'il crée.

On révise ici **uniquement les 8 méthodes dont ce TD a besoin** ; juste après, ouvre la fiche du TD et refais-le sans regarder le corrigé. Les méthodes des autres TD sont dans leurs propres fiches (et toutes ensemble dans « Méthodes des TD »).
:::

| Méthode | À utiliser quand… |
|---|---|
| M1. Choisir la base de temps | dès qu'un débit ou une cadence apparaît. C'est la source n° 1 d'erreurs. |
| M2. Takt time et cadence demandée | on donne une quantité à produire et une durée. |
| M3. Trouver le goulot d'une ligne | plusieurs postes en série, temps donnés dans des unités différentes. |
| M4. La ligne tient-elle ? Marge et TRS minimal | après M2 et M3. |
| M5. Temps de traversée et part de valeur ajoutée | on donne des temps opératoires et des attentes. |
| M6. Bilan d'accumulation : le stock qui monte et descend | arrivées et sorties à des rythmes différents dans le temps. |
| M7. Attente maximale en FIFO | on demande l'attente d'une unité précise (souvent la dernière arrivée au pic). |
| M18. Comparer des implantations | zones à placer sur une grille, flux pondérés. |

### M1. Choisir la base de temps

[AJOUT] **Quand** : dès qu'un débit ou une cadence apparaît. C'est la source n° 1 d'erreurs.

**Étapes**
1. Écrire les temps emboîtés : temps d'ouverture → temps requis \(T_R\) (ouverture − arrêts **planifiés**) → temps de fonctionnement \(T_F\) (\(T_R\) − tous les autres arrêts) → temps utile (temps passé à produire des pièces bonnes à la cadence théorique). TRS = temps utile / \(T_R\).
2. Pour chaque débit, dire sur quelle base il est calculé.
3. Comparer seulement des grandeurs de même base : **demande sur ouverture (ou \(T_R\)) ↔ cadence réelle** ; **demande sur temps utile ↔ cadence théorique**.

**Pièges** : comparer une demande sur temps utile à une cadence réelle compte les pertes deux fois (TD 1 ex. 2 : 235 contre 247 fûts/h, faux). Diviser un débit déjà sur temps utile par \(C_{nom} \times TRS\) retire aussi les pertes deux fois (TD 3 ex. 2 : 21 machines au lieu de 16).

**Exemple** : campagne 90 j × 24 h = 2 160 h d'ouverture ; avec TRS 0,85, 1 836 h utiles.

[[sim:actemps]]

### M2. Takt time et cadence demandée

[AJOUT] **Quand** : on donne une quantité à produire et une durée.

**Étapes**
1. Convertir la quantité en **unités de flux** (fûts, cartons) et **arrondir au-dessus** (on ne livre pas un demi-fût).
2. Choisir la base de temps (M1).
3. Takt = temps disponible / nombre d'unités ; cadence = 3 600 / takt (unités/h).

**Pièges** : oublier de convertir en unités ; donner un seul takt sans dire sa base.

**Exemple** : 100 000 t / 0,22 t = 454 546 fûts ; sur ouverture, takt = 2 160 × 3 600 / 454 546 ≈ 17,1 s, soit 210,4 fûts/h ; sur temps utile ≈ 14,5 s, soit 247,6 fûts/h.

[[sim:actakt]]

### M3. Trouver le goulot d'une ligne

[AJOUT] **Quand** : plusieurs postes en série, temps donnés dans des unités différentes.

**Étapes**
1. Ramener chaque poste à **la même unité** (s par fût). Un poste qui traite un lot : temps du lot / taille du lot.
2. Le goulot est le poste au **plus grand temps par unité**. Il fixe la capacité de la ligne.

**Pièges** : comparer 40 s par palette à 13 s par fût sans diviser par 4.

**Exemple** : P5 = 40 s / 4 fûts = 10 s/fût ; temps 10, 13, 9, 8, 10 s → goulot P2 (13 s).

### M4. La ligne tient-elle ? Marge et TRS minimal

[AJOUT] **Quand** : après M2 et M3.

**Étapes**
1. Capacité théorique = 3 600 / temps du goulot.
2. Cadence réelle prévue = TRS × capacité théorique.
3. Comparer à la demande **sur ouverture** ; marge = réelle / demande − 1.
4. TRS minimal = demande sur ouverture / capacité théorique.

**Pièges** : la marge repose sur un TRS **prévu** : comparer le TRS minimal au TRS **mesuré** (TD 3 : 0,748 < 0,76, la marge a disparu).

**Exemple** : 3 600 / 13 ≈ 276,9 fûts/h ; × 0,85 ≈ 235,4 ; marge 235,4 / 210,4 − 1 ≈ + 11,9 % ; TRS minimal 210,4 / 276,9 ≈ 0,76.

### M5. Temps de traversée et part de valeur ajoutée

[AJOUT] **Quand** : on donne des temps opératoires et des attentes.

**Étapes**
1. Temps opératoire = somme des temps des opérations que subit **une** unité (pour un lot, l'unité subit l'opération complète).
2. Traversée = opératoire + somme des attentes.
3. Part de valeur ajoutée = opératoire / traversée.
4. Où agir : sur les **attentes** les plus longues ; l'attente devant le goulot ne baisse qu'en augmentant sa capacité ; accélérer un poste non goulot ne sert à rien.

**Pièges** : préciser l'hypothèse pour un poste par lot (40 s ou 10 s par fût) et donner les deux résultats si c'est ambigu.

**Exemple** : 80 s d'opérations, 210 s de traversée, valeur ajoutée ≈ 38 %.

### M6. Bilan d'accumulation : le stock qui monte et descend

[AJOUT] **Quand** : arrivées et sorties à des rythmes différents dans le temps.

**Étapes**
1. Sur chaque intervalle : \(dI/dt = R_{entrée} - R_{sortie}\) (stock qui monte ou descend à vitesse constante).
2. Tracer arrivées, sorties et stock ; le stock maximal est à la fin de la phase où l'entrée dépasse la sortie.
3. Stock moyen = aire sous la courbe / durée.

**Pièges** : « totaux égaux » ne veut pas dire « pas de stock » : c'est le **calendrier** qui crée le stock.

**Exemple** : 714 t/h de 6 h à 18 h, 357 t/h en continu : le stock monte de 357 t/h, \(I_{max}\) = 357 × 12 = 4 284 t à 18 h ; triangle sur 24 h, \(\bar I\) = 2 142 t.

[[sim:acfosse]]

### M7. Attente maximale en FIFO

[AJOUT] **Quand** : on demande l'attente d'une unité précise (souvent la dernière arrivée au pic).

**Étapes**
1. Quantité devant elle \(Q_{devant}\) au moment où elle arrive.
2. FIFO à débit de sortie constant : \(W = Q_{devant} / R_{sortie}\).
3. Si le débit varie : chercher W tel que la quantité sortie pendant W égale \(Q_{devant}\).

**Pièges** : ce n'est **pas** la loi de Little (Little ne parle que de moyennes) : \(I_{max} = R \times W_{max}\) n'est pas une loi en général.

**Exemple** : 4 284 t devant à 18 h, 357 t/h → 12 h, subie par le dernier camion.

### M18. Comparer des implantations

[AJOUT] **Quand** : zones à placer sur une grille, flux pondérés.

**Étapes**
1. Matrice des distances entre cases (rectilinéaire : on suit les allées).
2. Coût \(C = \sum w_{ij}\,d_{ij}\), flux par flux.
3. Classer, puis **vérifier les contraintes** (accès route, contiguïtés interdites) ; proposer une variante par échange de deux zones et recalculer.
4. Grand nombre de zones : n! dispositions, problème NP-difficile ; heuristiques d'échange, métaheuristiques ou PLNE avec borne.

**Exemple** : D 1 960 < B 2 130 < A 2 250 < C 3 210 ; D viole la contrainte d'humidité (E sous M) ; RDM / PES coûte 2 120 et respecte tout.

[[sim:acimplant]]

:::box
**À retenir**

- M1. Choisir la base de temps
- M2. Takt time et cadence demandée
- M3. Trouver le goulot d'une ligne
- M4. La ligne tient-elle ? Marge et TRS minimal
- M5. Temps de traversée et part de valeur ajoutée
- M6. Bilan d'accumulation : le stock qui monte et descend
- M7. Attente maximale en FIFO
- M18. Comparer des implantations
- Une méthode n'est acquise que si tu sais dire **quand** l'utiliser : relis la colonne de droite du tableau du début, puis refais le TD.
:::

## Vérification des connaissances

:::qcm Méthodes du TD 1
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
:::
