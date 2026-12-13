# TD 2 : loi de Little et dimensionnement des flux

*Analyse et conception · TD 2 · d'après ton corrigé détaillé (support enseignant)*

:::box
**Où on va**

[COURS] Le corrigé distingue trois relations à ne jamais confondre : **Little** \(\bar I = R \times \bar W\) (moyennes, régime stable), **l'accumulation** \(dI/dt = R_{entrée} - R_{sortie}\) (évolution du stock), et la **vidange FIFO** à débit constant \(W_{attente} = Q_{devant}/R_{sortie}\) (attente d'une unité derrière une quantité connue).

Légende : [COURS] = ton corrigé ; [AJOUT] = mes remarques.

**Comment travailler ce TD** : chaque exercice donne ton énoncé, puis le corrigé **replié**. Cherche d'abord avec la fiche « Méthodes des TD » (méthodes M1 à M18 indiquées sous chaque énoncé), puis ouvre le corrigé.
:::

## 1. Les grandeurs

| Terme | Définition | À quoi il sert |
|---|---|---|
| débit R | quantité traversant un point par unité de temps | capacité des équipements, cadences |
| encours I(t) | quantité présente à l'instant t | suivre une fosse, une cuve |
| encours moyen \(\bar I\) | moyenne temporelle du stock | séjour moyen par Little |
| encours maximal \(I_{max}\) | plus grande quantité présente | volume physique à construire |
| séjour W | durée entre entrée et sortie d'une unité | attente, dégradation, délai |
| \(\bar W\) / \(W_{max}\) | moyenne / plus longue durée | pilotage / garantie de qualité pour chaque lot |
| FIFO | premier entré, premier sorti | relier position dans la file et heure de sortie |

## 2. La démonstration de Little

[COURS] On observe un système pendant T, vide au début et à la fin ; N unités le traversent, l'unité j entre en \(a_j\), sort en \(d_j\), séjourne \(W_j = d_j - a_j\).

1. **Compter par le temps** : \(\text{Aire} = \int_0^T I(t)\,dt\) (3 lots présents pendant 2 h = 6 lots·h).
2. **Compter par les unités** : l'unité j contribue pendant exactement \(W_j\). Avec \(\mathbf 1_j(t)\) = 1 quand j est présente, \(I(t) = \sum_j \mathbf 1_j(t)\) ; en intégrant et en échangeant somme et intégrale : \(\int_0^T I\,dt = W_1 + \dots + W_N\).
3. **Passer aux moyennes** : \(\bar I = \frac1T\int_0^T I\,dt\), \(\bar W = \frac1N\sum_j W_j\), \(R = N/T\), donc \(\bar I = \frac NT \cdot \frac1N\sum_j W_j = R\,\bar W\).

[COURS] Exemple : 5 lots, séjours 3, 4, 2, 4, 3 h ; 16 lots·h ; R = 5/10 = 0,5 lot/h ; \(\bar W\) = 3,2 h ; \(\bar I\) = 1,6 lot.

[COURS] **Plus général** : si le système n'est pas vide aux bords, les séjours tronqués deviennent négligeables sur une longue période d'un système stable. **Aucune hypothèse de loi de Poisson ni de distribution** n'est nécessaire, mais même population, même frontière, moyennes cohérentes. **Ce que Little ne dit pas** : \(I_{max} = R \times W_{max}\) n'est pas une loi ; Little ne calcule ni capacité maximale, ni file de pointe, ni garantie de délai pour chaque tomate.

## 3. Exercice 1 : la fosse

[COURS] *(questions reprises des titres de ton corrigé)* Fosse de réception : débit de traitement 357 t/h ; encours moyen mesuré 1 430 t ; régime stable.

1. Calculer le temps de séjour moyen d'une tomate.
2. Les tomates se dégradent après huit heures : quel encours moyen correspond à une attente moyenne de 8 h ? Cela suffit-il ?
3. Un rapport de simulation annonce un encours moyen de 900 t et un séjour moyen de 6 h. Est-ce cohérent ?

*Méthodes : M12 Little.*

:::corrige Corrigé de ton support (à ouvrir après avoir cherché)
[COURS] R = 357 t/h, \(\bar I\) = 1 430 t, régime stable.

1. \(\bar W\) = 1 430 / 357 ≈ **4,01 h**. Une tonne passe en moyenne 4 h dans la fosse ; cela ne veut pas dire que toutes attendent 4 h.
2. Encours moyen pour \(\bar W\) = 8 h : 357 × 8 = **2 856 t**. Mais « dégradation après 8 h » est une contrainte **individuelle**, plus forte qu'une contrainte sur la moyenne : 2 856 t en moyenne ne garantit pas que chaque tomate attend moins de 8 h.
3. Rapport de simulation : \(\bar I\) = 900 t, \(\bar W\) = 6 h → débit implicite 900/6 = **150 t/h**, incompatible avec 357 t/h (à 357 t/h, 900 t donneraient 2,52 h). Soit la simulation traite vraiment 150 t/h, soit les indicateurs ne couvrent pas la même frontière, la même période ou un régime stable. *Little sert d'audit des KPI.*
:::

## 4. Exercice 2 : une journée de pointe

[COURS] *(questions reprises des titres de ton corrigé)* Livraisons de 714 t/h de 6 h à 18 h ; transformation continue de 357 t/h pendant 24 h ; fosse vide à 6 h ; service FIFO.

1. et 2. Calculer les stocks instantanés et le stock moyen.
3. Calculer le temps de séjour moyen et le temps d'attente maximal.
4. Sur quelle durée H faut-il étaler les livraisons (même tonnage) pour imposer une attente maximale de 8 h ?
5. Calculer les nouvelles grandeurs pour H = 16 h.
6. Que dimensionne chaque indicateur (stock maximal, stock moyen, attente maximale) ?

*Méthodes : M6 accumulation, M7 attente maximale FIFO, M12 Little, M13 étaler les arrivées.*

:::corrige Corrigé de ton support (à ouvrir après avoir cherché)
[COURS] 714 t/h de 6 h à 18 h, 357 t/h en continu, fosse vide à 6 h, FIFO.

1. \(I_{max}\) = (714 − 357) × 12 = **4 284 t** à 18 h ; \(I_{min}\) = 0.
2. Le stock est un triangle de base 24 h : aire = 24 × 4 284 / 2 = 51 408 t·h ; \(\bar I\) = 51 408 / 24 = **2 142 t**.
3. \(\bar W\) = 2 142 / 357 = **6 h** (vérification : 8 568 t × 6 h = 51 408 t·h). La dernière tomate attend pourtant **12 h** : moyenne et maximum ne décrivent pas la même chose.

[COURS] **Pourquoi \(W_{max} = I_{max}/357\) ici, sans Little.** À 18 h, la dernière tomate a 4 284 t devant elle ; en FIFO, elle sort quand ces tonnes sont traitées ; à 357 t/h constant : 4 284 / 357 = 12 h. Par les cumuls : à 18 h, 8 568 t arrivées, 4 284 t sorties ; 4 284 + 357 W = 8 568 ⇒ W = 12 h. *C'est un raisonnement de file FIFO à débit constant, pas la loi de Little.* Si le débit varie, on cherche W tel que la quantité sortie pendant W égale la quantité devant.

[COURS] **Étaler les livraisons sur H heures** (même tonnage 8 568 t) : \(I_{max} = (8\,568/H - 357)\,H = 8\,568 - 357\,H\) et \(W_{max} = I_{max}/357 = 24 - H\). Imposer \(W_{max} \le 8\) h donne **H ≥ 16 h** : livrer au moins de 6 h à 22 h.

| Indicateur | Livraisons 12 h | Livraisons 16 h |
|---|---|---|
| cadence de livraison | 714 t/h | 535,5 t/h |
| stock maximal | 4 284 t | 2 856 t |
| stock moyen | 2 142 t | 1 428 t |
| séjour moyen | 6 h | 4 h |
| attente maximale | 12 h | 8 h |

[COURS] Que dimensionne chaque indicateur ? **Volume de la fosse** : le stock de pointe, plus des marges justifiées. **Qualité** : l'attente maximale. **Pilotage** : stock et séjour moyens. Passer à 16 h réduit le stock maximal d'un tiers sans toucher à la capacité de l'usine.

[[sim:acfosse]]
:::

## 5. Exercice 3 : l'usine entière

[COURS] *(questions reprises des titres de ton corrigé)* Encours moyens et débits de cinq maillons :

| Maillon | Encours moyen | Débit traversant |
|---|---|---|
| Fosse | 1 430 t de tomates | 357 t/h de tomates |
| Cuve de jus | 170 t de jus | 336 t/h de jus |
| Évaporateur | 2,5 t de matière sèche | à déterminer (Brix initial 4,5 %, rendement en matière sèche 95 %) |
| Tampon avant remplissage | 20 t de concentré | 54 t/h de concentré |
| Entrepôt | 75 000 t de concentré | 100 000 t/an, ventes régulières |

1. Séjour moyen dans la fosse et dans la cuve de jus.
2. Séjour dans l'évaporateur : raisonner en matière sèche.
3. Séjour dans le tampon de concentré et dans l'entrepôt.
4. Temps de traversée hors entrepôt.
5. Sensibilité de la fosse : encours + 20 %, puis débit − 10 %.
6. Où se trouve l'essentiel du temps total ?

*Méthodes : M12 Little, M14 même unité physique.*

:::corrige Corrigé de ton support (à ouvrir après avoir cherché)
[COURS] Même unité physique dans chaque quotient I/R :

| Maillon | Encours moyen | Débit | Séjour moyen |
|---|---|---|---|
| fosse | 1 430 t de tomates | 357 t/h de tomates | 4,01 h (79 %) |
| cuve de jus | 170 t de jus | 336 t/h de jus | 30,4 min (10 %) |
| évaporateur | 2,5 t de **matière sèche** | 357 × 0,045 × 0,95 ≈ 15,26 t MS/h | 9,83 min (3 %) |
| tampon de concentré | 20 t | 54 t/h | 22,2 min (7 %) |

[COURS] Hors entrepôt : 4,006 + 0,506 + 0,164 + 0,370 ≈ **5,05 h** ; la fosse en fait près de 80 % : le levier est la gestion des apports, pas l'évaporateur. Le jus attend ≈ 30 min, à la limite qualité de 30 min : préciser si la limite porte sur la moyenne ou sur chaque lot.

[COURS] Entrepôt : ventes 100 000 t/an régulières, soit 273,97 t/j ; avec 75 000 t pris comme encours **moyen** (convention du TD), W ≈ **273,75 jours ≈ 9 mois**. Le support P2 donne 75 000 t comme **pic** et 37 500 t comme moyenne, d'où ≈ 136,9 jours ≈ 4,5 mois. Le corrigé demande de clarifier la convention.

[COURS] Sensibilité de la fosse : encours + 20 % → 4,807 h (+ 48 min) ; débit − 10 % → 4,451 h (+ 26,7 min). Une vraie perturbation peut changer débit et stock à la fois : recalculer les deux.

[COURS] *Un temps de séjour élevé n'est pas automatiquement un gaspillage* : quelques heures dégradent la tomate fraîche ; plusieurs mois de concentré aseptique sont une fonction voulue du système.
:::

:::box
**À retenir**

- Volume de fosse → stock de pointe. Séjour moyen → Little. Garantie « aucune tomate > 8 h » → attente maximale en FIFO.
- Même unité dans I et R : 2,5 t de MS se divisent par des t MS/h.
- Little explique les moyennes, l'accumulation explique les pics, la qualité impose des bornes individuelles.
:::

:::qcm Questions orales du corrigé
1. Pourquoi l'égalité des tonnages livrés et traités sur 24 h n'empêche-t-elle pas un stock de 4 284 t à 18 h ?
a) parce que les débits ne sont pas simultanés : 714 t/h entrent pendant 12 h alors que 357 t/h sortent
b) parce que Little est fausse
c) parce que la fosse fuit
d) parce que les camions sont en retard
= a · Le bilan est équilibré sur la journée, pas à l'intérieur de la journée.
2. Pourquoi 6 h de séjour moyen alors que la dernière tomate attend 12 h ?
a) erreur de calcul
b) Little donne une moyenne ; la dernière tomate est l'unité qui attend le plus
c) parce que la fosse n'est pas en régime stable
d) parce que le débit varie
= b · Les premières tomates du matin attendent très peu, la dernière 12 h : la moyenne vaut 6 h.
3. Avant d'écrire \(W_{max} = I_{max}/R\), il faut vérifier…
a) rien
b) que le service est FIFO et que le débit de sortie est constant pendant l'attente
c) que les arrivées suivent une loi de Poisson
d) que le stock moyen est nul
= b · Sinon on cherche W tel que la quantité sortie pendant W égale la quantité devant.
4. Pour respecter une attente maximale de 8 h, on modifie en priorité…
a) la capacité de l'usine
b) la durée des livraisons (au moins 16 h)
c) la taille de la fosse
d) le Brix
= b · On réduit l'attente sans investir dans la transformation.
5. Pourquoi 75 000 t donnent-elles 9 mois ou 4,5 mois ?
a) selon qu'on les lit comme stock moyen ou comme pic
b) selon le Brix
c) selon le nombre de fûts
d) selon la saison
= a · Little demande le stock moyen ; un pic n'est pas une moyenne.
:::
