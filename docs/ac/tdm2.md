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

**Étapes**
1. Écrire les temps emboîtés : temps d'ouverture → temps requis \(T_R\) (ouverture − arrêts **planifiés**) → temps de fonctionnement \(T_F\) (\(T_R\) − tous les autres arrêts) → temps utile (temps passé à produire des pièces bonnes à la cadence théorique). TRS = temps utile / \(T_R\).
2. Pour chaque débit, dire sur quelle base il est calculé.
3. Comparer seulement des grandeurs de même base : **demande sur ouverture (ou \(T_R\)) ↔ cadence réelle** ; **demande sur temps utile ↔ cadence théorique**.

**Pièges** : comparer une demande sur temps utile à une cadence réelle compte les pertes deux fois (TD 1 ex. 2 : 235 contre 247 fûts/h, faux). Diviser un débit déjà sur temps utile par \(C_{nom} \times TRS\) retire aussi les pertes deux fois (TD 3 ex. 2 : 21 machines au lieu de 16).

**Exemple** : campagne 90 j × 24 h = 2 160 h d'ouverture ; avec TRS 0,85, 1 836 h utiles.

[[sim:actemps]]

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

### M12. Loi de Little

[AJOUT] **Quand** : on relie stock **moyen**, débit et séjour **moyen**.

**Étapes**
1. Fixer la frontière, l'unité de flux et la période.
2. \(\bar I = R \times \bar W\) (régime stable, mêmes population et frontière ; aucune hypothèse de loi de probabilité).
3. **Audit de KPI** : à partir de deux grandeurs annoncées, calculer la troisième et la comparer à la vraie.

**Pièges** : une contrainte **individuelle** (« aucune tomate plus de 8 h ») ne se règle pas avec une moyenne : 357 × 8 = 2 856 t en moyenne ne garantit rien pour chaque tomate.

**Exemple** : 1 430 / 357 ≈ 4,01 h. Rapport 900 t et 6 h → débit implicite 150 t/h, incompatible avec 357 t/h.

[[sim:aclittle]]

### M13. Étaler les arrivées pour respecter une attente maximale

[AJOUT] **Quand** : on veut borner l'attente maximale sans changer le tonnage du jour.

**Étapes**
1. Livraisons uniformes sur H heures : débit 8 568 / H.
2. Stock maximal à la fin des livraisons : \(I_{max} = (8\,568/H - 357)\,H = 8\,568 - 357\,H\).
3. \(W_{max} = I_{max}/357 = 24 - H\) (M7), puis imposer la borne.

**Exemple** : \(W_{max} \le 8\) h ⇒ H ≥ 16 h ; pour H = 16 h : 535,5 t/h, \(I_{max}\) = 2 856 t, \(\bar W\) = 4 h.

### M14. Même unité physique dans chaque quotient

[AJOUT] **Quand** : la matière change le long de l'usine (tomates, jus, eau, matière sèche, concentré).

**Étapes**
1. Mettre l'encours et le débit **dans la même unité**.
2. Matière sèche : débit MS = débit de tomates × Brix × rendement.
3. Additionner les séjours des maillons en série pour la traversée.

**Exemple** : 357 × 0,045 × 0,95 ≈ 15,26 t MS/h ; 2,5 / 15,26 ≈ 0,164 h ≈ 9,8 min. Traversée hors entrepôt ≈ 5,05 h, dont la fosse ≈ 80 %.

[[sim:acbrix]]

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
