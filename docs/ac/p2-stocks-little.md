# En profondeur : stocks, attentes et loi de Little

*Analyse et conception · compréhension profonde · trois relations, trois questions différentes*

:::box
**Où on va**

L'étape 3 a donné des débits ; mais la réception suit les camions et la ligne tourne lisse : entre les deux, la matière **attend**. On construit pas à pas les trois outils du cours, chacun pour une question : l'**équation d'accumulation** (combien de stock à chaque instant ?), la **loi de Little** (combien de temps en moyenne ?), le **raisonnement FIFO** (combien de temps au pire ?). Puis on s'en sert pour borner les tampons et lire les temps de traversée.

Légende : [COURS] vient de tes supports (P2 étape 4, corrigé du TD 2), [EXPLICATION] développe, [AJOUT] vient de moi.
:::

## 1. Un stock naît d'un écart de rythme

:::box
**Où on va** · *transition ajoutée*

Avant toute formule : pourquoi y a-t-il un stock alors que l'usine traite exactement ce qu'on lui livre ? La réponse tient dans un mot : **quand**.
:::

[COURS] 714 t/h de 6 h à 18 h, 357 t/h en continu : 8 568 t entrent, 8 568 t sortent sur 24 h ; pourtant 4 284 t attendent à 18 h.

[AJOUT] **Image.** Une baignoire avec le robinet grand ouvert 12 h et la bonde à moitié ouverte 24 h. Au bout de la journée, toute l'eau est partie ; mais à mi-journée la baignoire déborde peut-être. Le niveau dépend de l'**écart instantané** entre robinet et bonde, pas des totaux.

[COURS] L'équation d'accumulation :

\[ \frac{dI}{dt} = R_{entrée}(t) - R_{sortie}(t), \qquad I(t) \ge 0. \]

[EXPLICATION] Elle s'intègre : \(I(t) = I(0) + A(t) - D(t)\), où \(A(t)\) et \(D(t)\) sont les quantités **cumulées** arrivées et sorties depuis l'origine. Sur un graphique des cumulés, le stock est l'**écart vertical** entre les deux courbes. C'est elle qui donne les pics.

[[sim:acfosse]]

:::box
**À retenir**

- Stock = arrivées cumulées − sorties cumulées : écart vertical des courbes cumulées.
- Des totaux égaux n'empêchent pas un pic : c'est le calendrier des débits qui compte.
:::

## 2. La loi de Little, démontrée en comptant deux fois

:::box
**Où on va** · *transition ajoutée*

L'accumulation donne le stock à chaque instant, mais pas combien de temps chaque tonne attend. Little relie les deux en moyenne, par un argument de comptage presque enfantin.
:::

[COURS] On colorie l'aire sous la courbe \(I(t)\) sur la période T. **Par colonnes** (heure par heure) : on additionne le nombre d'unités présentes, c'est \(\int_0^T I\,dt\). **Par lignes** (unité par unité) : chaque unité occupe une bande de longueur \(W_j\), c'est \(\sum_j W_j\). Même aire, donc

\[ \int_0^T I\,dt = \sum_{j=1}^N W_j \quad\Rightarrow\quad \frac1T\int_0^T I\,dt = \frac NT \cdot \frac1N\sum_j W_j \quad\Rightarrow\quad \bar I = R\,\bar W. \]

[EXPLICATION] Le cœur est l'échange somme-intégrale : \(I(t) = \sum_j \mathbf 1_j(t)\), donc \(\int I = \sum_j \int \mathbf 1_j = \sum_j W_j\). On n'a rien supposé sur la forme des arrivées, l'ordre de service, la distribution des durées : c'est pourquoi Little est vraie « quelle que soit la distribution ».

[COURS] Ce qu'on a supposé : la période commence et finit avec le système vide (sinon des séjours sont tronqués, négligeables sur une longue période d'un système stable) ; I, R et W portent sur **la même frontière** et **la même population**.

[[sim:aclittle]]

:::box
**À retenir**

- Little = une même aire comptée par le temps et par les unités.
- Aucune hypothèse de loi ; mais même frontière, même unité, régime stable.
:::

## 3. Ce que Little ne dit pas : l'attente maximale

:::box
**Où on va** · *transition ajoutée*

La qualité ne s'intéresse pas à la tonne moyenne, mais à la pire. Little est muette là-dessus ; il faut un autre raisonnement, et le corrigé du TD 2 insiste pour qu'on ne les confonde pas.
:::

[COURS] Journée de pointe : \(\bar I\) = 2 142 t, \(\bar W\) = 6 h ; la dernière tomate attend 12 h. **\(I_{max} = R \times W_{max}\) n'est pas une loi générale.**

[COURS] Le bon raisonnement : en **FIFO**, une unité sort quand tout ce qui est devant elle est sorti. À débit de sortie **constant** \(R_s\) : \(W = Q_{devant}/R_s\). À 18 h, 4 284 t devant, 357 t/h : 12 h. Sur les cumulés : c'est l'**écart horizontal** entre la courbe des arrivées et celle des sorties, au niveau de la tonne considérée.

[EXPLICATION] Pourquoi ça coïncide ici avec \(I_{max}/R\) : la dernière tonne arrive exactement au moment du pic (18 h), et la sortie reste constante pendant toute son attente. Si la sortie variait (arrêt de ligne la nuit), il faudrait chercher W tel que \(D(18\text{ h} + W) = A(18\text{ h})\).

[COURS] Application (TD 2) : livrer sur H heures donne \(W_{max} = 24 - H\) ; \(W_{max} \le 8\) h impose **H ≥ 16 h**. On respecte la qualité en réorganisant les camions, sans un euro de capacité de transformation.

[[sim:acflux]]

:::box
**À retenir**

- Moyenne → Little. Pire cas → FIFO et cumulés (écart horizontal).
- \(W_{max} = Q_{devant}/R_s\) seulement si FIFO et sortie constante.
- Étaler les apports : moins de stock, moins d'attente, même capacité.
:::

## 4. Borner les tampons : la qualité fixe des heures, le débit les convertit en tonnes

:::box
**Où on va** · *transition ajoutée*

On sait maintenant mesurer stocks et temps. La conception renverse la question : on part du temps admissible et on en déduit la taille maximale de chaque stock.
:::

[COURS] Stock maximal admissible = débit × séjour admissible : fosse 358 × 4 ≈ 1 430 t ; cuve de jus 336 × 0,5 ≈ 170 t. Une « grande cuve de jus » ne couvre que 30 min d'arrêt de l'amont ; au-delà, redondance.

[EXPLICATION] Lis-le comme une conversion d'unités : la **qualité** parle en heures (combien de temps la tomate supporte d'attendre), l'**ingénieur** construit en tonnes ou en m³. Le débit traversant est le taux de change. C'est pour cela que la même demi-heure donne 170 t de jus mais 1 430 t de tomates pour 4 h.

[COURS] Piège classique : « plus le tampon est gros, plus la ligne est sûre ». Faux pour une matière périssable : un tampon trop gros, c'est une attente trop longue.

## 5. Le temps de traversée et ce qu'il dimensionne

:::box
**Où on va** · *transition ajoutée*

Dernière lecture de Little : à l'envers, elle convertit un temps de traversée en nombre d'unités présentes, donc en surface d'attente.
:::

[COURS] Un camion : ≈ 77 min sur le site (48 min d'opérations, 29 d'attentes) ; 29 camions/h × 77/60 h ≈ **37 camions présents en moyenne** : la taille de l'aire d'attente. Ligne pesée → fût : ≈ 37 % de valeur ajoutée, le levier est l'attente en fosse. Usine pesée → client : ≈ 0,04 %, à cause de ≈ 5 mois d'entrepôt, qui est une **fonction voulue** (stock saisonnier).

[COURS] Entrepôt : production 3 mois, ventes 12 mois ; pic 75 kt, moyenne 37,5 kt, séjour moyen ≈ 4,5 mois. **Surface sur le pic.**

[[sim:acentrepot]]

[COURS] Corrigé du TD 2, usine entière : fosse 4,01 h, jus 30,4 min, évaporateur 9,8 min (en **matière sèche** : 2,5 t MS / 15,26 t MS/h), tampon de concentré 22,2 min ; la fosse fait ≈ 80 % du séjour hors entrepôt.

## 6. Quand le stock ne peut pas exister : la pointe hebdomadaire

:::box
**Où on va** · *transition ajoutée*

Tout ce qui précède suppose qu'un écart de rythme peut devenir un stock. Pour la tomate, ce n'est vrai qu'à l'échelle de quelques heures. À l'échelle de la semaine, le stock est impossible : l'écart devient une perte.
:::

[COURS] Profil des apports : moyenne 8 600 t/j, pointe 12 500 t/j. Une ligne calée sur la moyenne perd 12,4 % des apports et tourne à 88 % ; sur la pointe, 0 % perdu mais 69 % d'utilisation. *Ce qui dépasse la capacité est perdu, pas différé.*

[EXPLICATION] La fosse lisse la **journée** (12 h d'apports, 24 h de traitement), pas la **semaine** : elle ne peut pas garder des tomates plusieurs jours. Le choix de capacité devient un arbitrage entre trois prix : capacité, matière perdue, apports organisés.

[[sim:acprofil]]

:::box
**À retenir**

- Tampon admissible = débit × séjour admissible.
- Little à l'envers dimensionne les aires d'attente (37 camions).
- Un stock long n'est pas forcément un gaspillage ; une pointe qu'on ne peut pas stocker se paie en capacité ou en matière.
:::

:::metier
- **Little est l'outil d'audit de toute simulation de flux.** Quand un modèle te donne un stock moyen, un débit et un délai qui ne vérifient pas \(\bar I = R\bar W\), il y a une erreur de frontière, d'unité ou de régime.
- **Cumulés, écart vertical, écart horizontal** : c'est la même lecture que les courbes de charge et de décharge d'un stockage thermique (ballon d'eau chaude, inertie d'un bâtiment) : l'énergie stockée est l'écart entre apports et soutirages cumulés.
:::

## Vérification des connaissances

:::qcm Vérification — stocks et Little
1. Sur un graphique des cumulés \(A(t)\) et \(D(t)\), le stock à l'instant t est…
a) l'écart horizontal
b) l'écart vertical \(A(t) - D(t)\)
c) la pente de A
d) l'aire sous D
= b · L'écart horizontal, en FIFO, est le temps d'attente.
2. Dans la démonstration de Little, l'étape clé est…
a) supposer des arrivées de Poisson
b) compter la même aire de deux façons : par le temps et par les unités
c) supposer un service FIFO
d) supposer un débit constant
= b · Aucune hypothèse de loi n'est nécessaire.
3. Peut-on écrire \(I_{max} = R \times W_{max}\) en général ?
a) oui, c'est Little
b) non ; on calcule l'attente maximale par FIFO et cumulés
c) oui, si le système est stable
d) oui, si l'unité est la tonne
= b · Ici \(W_{max} = I_{max}/R_s\) coïncide parce que FIFO et sortie constante, pas par Little.
4. Livraisons étalées sur 16 h au lieu de 12 h (même tonnage, même usine) : l'attente maximale passe de…
a) 12 h à 8 h
b) 12 h à 16 h
c) 6 h à 4 h
d) elle ne change pas
= a · \(W_{max} = 24 - H\).
5. 29 camions/h, traversée 77 min. Camions présents en moyenne ?
a) ≈ 2
b) ≈ 37
c) ≈ 77
d) ≈ 29
= b · Little à l'envers : 29 × 77/60.
6. Pourquoi une ligne calée sur la moyenne perd-elle des tomates alors qu'il existe une fosse ?
a) la fosse lisse la journée, pas la semaine : les tomates ne se gardent que quelques heures
b) la fosse est trop petite
c) Little l'interdit
d) le Brix baisse
= a · L'excès d'une semaine pleine ne se reporte pas sur une semaine creuse.
:::
