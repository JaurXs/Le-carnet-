# Étape 4 : localiser les accumulations

*Concevoir une usine de concentré de tomate · fiche · support P2 (phase A)*

:::box
**Où on va**

[COURS] La réception suit les camions, la ligne tourne en continu : un écart de rythme **devient un stock**, et un stock **se borne par un temps**. Cette étape écrit l'équation d'accumulation, lit les courbes cumulées, établit la loi de Little et ses limites, et borne chaque tampon par un temps de séjour admissible.
:::

## 1. Des totaux égaux ne veulent pas dire « pas de stock »

[COURS] Journée de pointe : les camions livrent **714 t/h de 6 h à 18 h**, la ligne traite **357 t/h, 24 h/24**. Sur 24 h, il entre 8 568 t et il en sort 8 568 t. Réponse spontanée : « ce qui entre dans la journée ressort dans la journée ». Faux : de 6 h à 18 h, le stock gagne 357 t chaque heure, **≈ 4 280 t dans la fosse à 18 h**, et les dernières tomates attendent **≈ 12 h**. *Un bilan équilibré sur la période peut cacher une forte accumulation à l'intérieur de la période.*

## 2. Le stock et son équation

[COURS] **Stock (encours, WIP)** : quantité d'unités de flux présente dans une partie du système à un instant. Il varie selon l'écart entre débit entrant et débit sortant :

\[ \frac{dI}{dt} = R_{entrée}(t) - R_{sortie}(t), \qquad I(t) = I(0) + \int_0^t (R_{entrée} - R_{sortie})\,ds, \qquad I(t) \ge 0. \]

[COURS] Un stock est une **conséquence**, pas une cause ; il a un coût, une place et un âge ; en régime établi l'accumulation nette sur la période est nulle.

[COURS] Courbes cumulées : on trace les arrivées cumulées \(A(t)\) et les sorties cumulées \(D(t)\). **L'écart vertical est le stock**, **l'écart horizontal est le temps d'attente** (en FIFO). Étaler les apports sur 20 h au lieu de 12 h **divise le stock et l'attente par trois**.

[[sim:acfosse]]

## 3. La loi de Little

[COURS] En régime stable, **le stock moyen égale le débit moyen multiplié par le temps de séjour moyen** :

\[ \bar I = R \times \bar W. \]

Elle vaut **quelle que soit la distribution** des arrivées et des durées. On mesure deux grandeurs, on déduit la troisième ; lue à l'envers, \(\bar W = \bar I / R\).

[COURS] Exemple : la qualité limite l'attente en fosse à 4 h ; R = 358 t/h ; stock à ne pas dépasser ≈ 358 × 4 ≈ **1 430 t**.

[COURS] **Pourquoi elle est vraie.** On observe la fosse sur une période T, vide au début et à la fin ; N unités la traversent. L'aire sous la courbe \(I(t)\) compte des « unités × heures ». La même aire est la somme des temps passés par chaque unité. Donc \(\int_0^T I\,dt = W_1 + \dots + W_N\). On divise par T : \(\bar I = (N/T) \times \bar W = R\,\bar W\). Exemple du support : cinq lots restent 3, 4, 2, 4 et 3 h ; par lignes 16 lot·h, par colonnes 1+2+3+2+2+1+2+2+1+0 = 16 lot·h ; T = 10 h, R = 0,5 lot/h, \(\bar W\) = 3,2 h, \(\bar I\) = 1,6 lot.

[[sim:aclittle]]

[COURS] **Conditions et limites**

| Condition | Piège sur le cas |
|---|---|
| même frontière pour I, R et W | stock de la fosse, débit de la ligne entière |
| même unité de flux | stock de jus divisé par un débit de tomates |
| moyennes sur une période cohérente | stock de pointe comparé à un temps moyen |
| système stable | fosse qui ne se vide jamais pendant la campagne |
| ce qu'elle ne dit pas | capacité, distribution des attentes, attente maximale : « Little prouve que la ligne suffit » est faux |

[COURS] Corrigé du TD 2 : **on ne remplace pas les moyennes par des maxima**. \(I_{max} = R \times W_{max}\) n'est pas une loi générale. L'attente de la dernière tomate se calcule par un raisonnement **FIFO à débit de sortie constant** : \(W = Q_{devant}/R_{sortie}\) (4 284 / 357 = 12 h). Sur la journée de pointe, \(\bar I\) = 2 142 t et \(\bar W\) = 6 h, alors que \(W_{max}\) = 12 h : les deux sont justes, ils ne disent pas la même chose.

:::box
**À retenir**

- \(dI/dt = R_e - R_s\) explique les pics ; Little \(\bar I = R\bar W\) explique les moyennes.
- Little : même frontière, même unité, régime stable ; aucune hypothèse de loi.
- Attente maximale : courbes cumulées et FIFO, jamais Little appliquée aux maxima.
:::

## 4. Borner chaque tampon par la qualité

[COURS] Règle : **stock maximal admissible = débit × temps de séjour maximal**. Hypothèses de qualité à valider : 4 h pour les tomates en fosse, 30 min pour le jus après le break.

- Fosse : 358 t/h × 4 h ≈ **1 430 t**.
- Cuve de jus avant l'évaporateur : 336 t/h × 0,5 h ≈ **170 t**.

[COURS] Conséquence : une « grande cuve de jus » est plafonnée à ≈ 170 t ; elle couvre **au plus 30 min d'arrêt de l'amont**. Au-delà, il faut une redondance (étape 6). *Un stock se lit en heures d'attente : la qualité fixe les heures, le débit les convertit en tonnes.*

## 5. Temps de traversée et efficacité du processus

[COURS] **Temps de traversée** : temps total d'une unité dans le système (traitement + attente + transfert + contrôle + décision). C'est lui que relie Little. Traitement court ≠ traversée courte ; l'attente est souvent le plus gros terme ; on agit sur l'attente avant d'accélérer le traitement.

[COURS] Un camion à la réception : attente du pont, pesée 1,8 min, attente labo 12 min, contrôle 6 min, attente d'un quai 15 min, déchargement 40 min : **≈ 77 min, dont 48 min d'opérations (62 %)** et 29 min d'attente. Takt 2,07 min, temps de cycle 6 min, traversée 77 min. Little : 29 camions/h × 77/60 h ≈ **37 camions présents en moyenne** : c'est la taille de l'aire d'attente.

[COURS] **Efficacité du processus** = temps à valeur ajoutée / temps de traversée. Sur la ligne (frontière pesée → fût) ≈ **37 %** : l'attente en fosse (≈ 2 h) est le levier. Sur l'usine entière (pesée → client) ≈ **0,04 %**, à cause de ≈ 5 mois d'entrepôt. Ce n'est pas un gaspillage : **le stock saisonnier est une fonction du système**, décidée. *Le ratio se lit avec sa frontière.*

## 6. L'entrepôt de fin de campagne

[COURS] Production cumulée ≈ + 33 kt/mois pendant 3 mois, expéditions ≈ + 8,3 kt/mois toute l'année. Le stock (écart vertical) culmine à **75 kt fin février** ; aire 450 kt·mois sur 12 mois → stock moyen **37,5 kt** ; Little : \(W = \bar I / R\) = 37,5 / 8,3 ≈ **4,5 mois**. **On dimensionne l'entrepôt sur le pic (75 kt), pas sur la moyenne.**

[EXPLICATION] Le TD 2 donne 75 000 t comme encours *moyen* et trouve 273,75 jours ; le support donne 75 000 t comme *pic* et 37 500 t comme moyenne, d'où ≈ 4,5 mois. Le corrigé signale lui-même l'écart : lis toujours si un chiffre est un pic ou une moyenne.

[[sim:acentrepot]]

:::box
**À retenir**

- Stock admissible = débit × séjour admissible : 1 430 t de tomates, 170 t de jus.
- Little dimensionne les aires d'attente (37 camions présents) à partir du temps de traversée.
- Un temps de séjour long n'est pas toujours un gaspillage : regarder le rôle du stock.
- Volume physique : sur le pic ; pilotage : sur la moyenne ; qualité : sur l'attente maximale.
- Pièges : conclure « pas de stock » sur des totaux, ajouter des tampons avant de comprendre, « plus le tampon est gros, plus la ligne est sûre ».
:::

:::metier
- **Little en simulation.** Quand tu lanceras des simulations à événements discrets ou des modèles de files, Little sert d'audit : si le rapport donne un stock moyen, un débit et un temps moyen qui ne vérifient pas \(\bar I = R\bar W\), les KPI ne décrivent pas le même système (TD 2, exercice 1, question 3).
- **L'équation d'accumulation est un bilan de conservation.** C'est la même équation que \(\partial_t u + \nabla\cdot q = s\) en EDP, réduite à un seul volume de contrôle : variation du stock = entrées − sorties.
:::

## Vérification des connaissances

:::qcm Vérification — étape 4
1. Livraisons 714 t/h de 6 h à 18 h, traitement 357 t/h en continu, fosse vide à 6 h. Stock à 18 h ?
a) 0 t, puisque les totaux sont égaux sur 24 h
b) ≈ 4 284 t
c) ≈ 8 568 t
d) ≈ 2 142 t
= b · (714 − 357) × 12 h = 4 284 t. 2 142 t est le stock moyen sur la journée.
2. La loi de Little relie…
a) stock maximal, débit maximal et attente maximale
b) stock moyen, débit moyen et temps de séjour moyen, en régime stable
c) capacité et demande
d) takt et temps de cycle
= b · \(\bar I = R \bar W\), quelle que soit la distribution des arrivées et des durées.
3. Sur la journée de pointe, \(\bar W\) = 6 h mais la dernière tomate attend 12 h. C'est…
a) contradictoire : il y a une erreur
b) normal : Little donne une moyenne, l'attente maximale vient du raisonnement FIFO
c) dû à une erreur d'unité
d) dû à la loi de Poisson
= b · \(W_{max} = 4\,284/357 = 12\) h par FIFO à débit constant ; ce n'est pas Little.
4. La cuve de jus (336 t/h) doit garder le jus au plus 30 min. Sa taille maximale ?
a) ≈ 670 t
b) ≈ 170 t
c) ≈ 1 430 t
d) aucune limite
= b · Stock admissible = débit × séjour admissible = 336 × 0,5.
5. Peut-on diviser 2,5 t de matière sèche dans l'évaporateur par 336 t/h de jus ?
a) oui
b) non : il faut le débit de matière sèche, ≈ 15,3 t MS/h
c) oui, si l'on arrondit
d) seulement en régime transitoire
= b · Même unité de flux dans I et R ; on trouve ≈ 9,8 min.
6. Pourquoi l'efficacité de 0,04 % sur l'usine entière n'est-elle pas un gaspillage ?
a) parce que le calcul est faux
b) parce que le stock saisonnier en entrepôt est une fonction voulue : produire en 3 mois, vendre en 12
c) parce que l'entrepôt est gratuit
d) parce que la tomate fraîche se conserve
= b · Le ratio se lit avec sa frontière ; l'attente en fosse, elle, est un gaspillage à réduire.
7. On dimensionne la surface de l'entrepôt sur…
a) le stock moyen, 37,5 kt
b) le pic, 75 kt
c) la production mensuelle, 33 kt
d) les ventes mensuelles, 8,3 kt
= b · Le volume physique se dimensionne sur le pic (plus des marges justifiées).
:::
