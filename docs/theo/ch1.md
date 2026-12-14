# Chapitre 1 · Incertitude et information

*Théorie de l'information · cours de Ph. Dufourcq (Centrale Casablanca), version native*

:::box
**Où on va**

Ce chapitre construit **une seule idée** : mesurer une incertitude, c'est compter le **nombre de questions oui/non** qu'il faut poser pour la lever. Avec des choix équiprobables, cela donne \(\log_2 m\) ; avec des probabilités connues, cela donne l'**entropie** \(H = -\sum p_i \log_2 p_i\). Tout le reste du cours (sources, canaux, codage, cryptographie) réutilise cette mesure.

Légende : [COURS] vient de ton polycopié, [EXPLICATION] développe, [AJOUT] vient de moi (corrections signalées comme telles).
:::

## 0. Qu'est-ce qu'une information ?

:::box
**Où on va** · *transition ajoutée*

Avant les formules, le cours donne l'image qui guide tout le chapitre : l'information s'obtient par un **dialogue** de questions et de réponses.
:::

[COURS] Au sens étymologique, l'information est ce qui donne une forme à ce que l'on cherche à décrire (latin *informare*, « donner forme à », « se former une idée de »). La prise d'information est permanente dans le métier d'ingénieur ; la qualité de l'information est directement reliée à la qualité de la prise de décision.

[COURS] Dans les systèmes complexes, l'information est ce qui permet d'appréhender la formation interne du système : chercher ses variables **intensives**, là où il ne nous livre que ses variables **extensives**.

[COURS] **La marionnette et Pinocchio.** Une marionnette aux fils emmêlés : on tire sur chaque fil, on regarde ce qui bouge, puis l'inverse ; on finit par associer chaque fil à une partie. C'est l'approche cartésienne (trouver les « dimensions propres », comme les valeurs propres d'un opérateur linéaire). Mais si, en tirant une partie, une autre bouge sans qu'aucun fil ne le fasse, ce n'est plus une marionnette : c'est **Pinocchio**. Il ne suffit plus de démêler les fils, il faut **dialoguer** avec lui, car il maîtrise une partie de sa commande. On entre dans le traitement de l'information, qui passe par un problème de **codage** et de **cryptographie**.

[COURS] Tout système a cette double nature : une façade (propriétés extensives, les fils) par laquelle on peut le commander, et une partie intensive qu'il se réserve, accessible seulement en dialoguant. Comme une maison vue par la fenêtre de la cuisine : une cuisine sale peut venir d'un dîner en cours dans une autre pièce, ou d'un départ précipité au travail ; il faut multiplier les points de vue, formuler des hypothèses, les confirmer ou les infirmer : c'est la **dialogique**.

[COURS] La dialogique est au cœur de la théorie de l'information, qui consiste à **reconstituer une information existante par un jeu de questions-réponses** (un algorithme), avec des réponses codées (0 et 1 pour non et oui).

:::box
**À retenir**

- Information = ce qu'on obtient en levant une incertitude par un **jeu de questions-réponses**.
- Les réponses oui/non se codent 0/1 : questionner, c'est déjà **coder**.
:::

## 1. Entropie, choix et incertitude

:::box
**Où on va** · *transition ajoutée*

On rend l'idée précise : un ensemble de possibilités, une est choisie, on ne sait pas laquelle. Combien de questions faut-il ? La réponse donne la première mesure de l'incertitude, \(h = \log_2 |S|\).
:::

### 1.1 Schéma de choix et quantité d'incertitude

[COURS] Toute situation d'incertitude est une situation où il existe plusieurs possibilités sans que l'on sache laquelle sera sélectionnée. On note ces possibilités \(e_1,\dots,e_m\) ; l'ensemble \(S = \{e_1,\dots,e_m\}\) est un **schéma de choix** (fini). Une personne, un processus ou un mécanisme en sélectionne une ; l'incertitude vient de ce qu'on ignore laquelle.

[COURS] Intuitivement, plus \(|S|\) (le nombre d'éléments de \(S\)) est grand, plus l'incertitude est grande. Pourquoi ne pas prendre \(|S|\) comme mesure ? On suit une autre approche : le **jeu du dialogue avec Pinocchio**. Je choisis une possibilité, numérotée \(1,\dots,m\) ; vous me posez des questions auxquelles je ne réponds que par oui ou non (« est-il impair ? », « est-il inférieur à 10 ? »). **Plus il faut de questions, plus l'incertitude est grande.**

[COURS] Il faut des questions habiles. Demander « est-ce 1 ? », puis « est-ce 2 ? »… peut coûter \(m\) questions. Demander d'abord « est-il inférieur à \(m/2\) ? » élimine la moitié des possibilités à chaque réponse.

:::box
**Définition (cours) · Quantité d'incertitude**

C'est le **plus petit nombre de questions** permettant de trouver l'information.
:::

[COURS] Cette définition ressemble à la **complexité de Kolmogorov** : la taille du plus petit algorithme capable d'engendrer un nombre ou une suite de caractères. On ne peut généralement pas la calculer exactement ; elle dépend de la stratégie.

[AJOUT] **Précision.** La ressemblance est réelle (« le plus court moyen de désigner l'objet »), mais ce sont deux notions différentes : \(\log_2|S|\) mesure l'incertitude sur **un choix parmi un ensemble connu**, la complexité de Kolmogorov mesure **un objet seul**, sans ensemble ni probabilité, et elle n'est pas calculable. Le résumé du cours dit plus loin « rigoureusement égale » : ce n'est vrai qu'en moyenne et à une constante près, dans un cadre précis (sources aléatoires, théorème de type « l'espérance de la complexité ≈ entropie »). Retiens : **ressemblance, pas égalité**.

### 1.2 Stratégie binaire équiprobable

[COURS] Supposons \(m = 2^n\). Une première question coupe \(S\) en deux moitiés \(\{1,\dots,2^{n-1}\}\) et \(\{2^{n-1}+1,\dots,2^n\}\) ; la deuxième coupe la moitié restante en deux, etc. Chaque question est un nœud de l'arbre, chaque réponse un arc : « non » = 0, « oui » = 1. Après exactement \(n\) étapes on a trouvé, et \(n = \log_2 m\), **largement inférieur à \(m\)**.

[[img:docs/theo/fig11.png]]

*Fig. 1.1 (cours) · L'arbre des questions-réponses pour \(2^n\) possibilités.*

[COURS] Cas général : un nœud peut contenir un nombre impair \(2k+1\) de possibilités ; la question le coupe en \(k+1\) et \(k\).

[[img:docs/theo/fig12.png]]

*Fig. 1.2 (cours) · Un nœud typique dans le cas général.*

[COURS] Comme \(2^n \le |S| < 2^{n+1}\), il faut entre \(n\) et \(n+1\) questions, et \(n \le \log_2|S| < n+1\). On garde donc \(h(|S|) = \log_2|S|\) dans le cas général, même si ce n'est plus un entier.

:::box
**Définition 1.1 (cours) · Quantité d'incertitude d'un schéma de choix**

\[ h(|S|) = \log_2 |S| \]

Log en base 2 parce que les questions appellent une réponse binaire.
:::

[COURS] **Exemple 1.1 (échiquier).** 64 = 2⁶ cases : \(h = \log_2 64 = 6\) bits.

[[sim:thquest]]

### 1.3 Stratégie quelconque, changement de base

[COURS] Avec des questions à \(k\) réponses, chaque question divise l'ensemble en \(k\) parts ; si \(|S| = k^n\), il faut \(n = \log_k |S|\) questions. Or \(\log_k|S| = \log_k 2 \cdot \log_2|S|\) : **changer de base revient à changer d'unité**, rien d'essentiel. Dans la suite, « log » sans base = \(\log_2\).

### 1.4 Codage de l'information

[COURS] Un arbre de questions donne **en même temps un code** : on concatène les 0 et 1 du chemin de la racine à la possibilité. Avec des questions binaires, le code est binaire ; la longueur de chaque mot est l'entier inférieur ou supérieur à \(\log|S|\). Le **code** définit le type de questions, le **codage** les réponses.

[COURS] **Exemple 1.2.** \(S = \{1,2,3,4,5\}\), \(h = \log 5 \approx 2{,}32\) bits. Dans l'arbre ci-dessous, \(\{2\}\) a le code 001 (longueur 3, l'entier supérieur), \(\{3\}\) et \(\{4\}\) ont des codes de longueur 2.

[[img:docs/theo/fig13.png]]

*Fig. 1.3 (cours) · Arbre de questions pour 5 possibilités.*

[COURS] **Propriétés de \(h\).**
1. Seul le **nombre** de possibilités compte, pas leur nature.
2. \(h\) croît avec \(|S|\), mais **logarithmiquement**.
3. Doubler les possibilités ajoute **1 bit** : \(h(2|S|) = h(|S|) + 1\).
4. Deux possibilités : \(h = 1\) **bit** (*binary information unit*).

:::box
**À retenir**

- Incertitude = **plus petit nombre de questions oui/non** pour trouver le choix.
- Pour \(m\) choix : \(h = \log_2 m\) bits ; doubler \(m\) ajoute 1 bit.
- L'arbre des questions **est** un code binaire : la longueur des mots ≈ \(\log_2 m\).
:::

## 2. Systèmes indépendants de choix

:::box
**Où on va** · *transition ajoutée*

Deux choix faits indépendamment : leurs incertitudes s'additionnent. C'est la raison profonde du logarithme (il transforme un produit de possibilités en somme de bits).
:::

[COURS] Deux schémas \(S_1\) (\(n\) choix) et \(S_2\) (\(m\) choix) se combinent en le **produit cartésien** \(S_1 \times S_2\) de toutes les \(n\cdot m\) paires. Si les choix sont faits indépendamment :

:::box
**Théorème 1.1 (cours) · Additivité de l'incertitude**

\[ h(|S_1\times S_2|) = h(|S_1|) + h(|S_2|) \]

Preuve : \(\log(|S_1|\cdot|S_2|) = \log|S_1| + \log|S_2|\).
:::

[COURS] **Exemple 1.3 (échiquier, suite).** Une rangée ou une colonne : \(\log 8 = 3\) bits ; \(6 = \log 64 = \log 8 + \log 8\). **Exemple 1.4 (dé).** \(m\) lancers indépendants : \(m \log 6\) bits. Cela se généralise à \(m\) systèmes : \(h(|S_1\times\dots\times S_m|) = \sum h(|S_i|)\).

[[sim:thadd]]

[COURS] **Le traitement corrélatif d'informations indépendantes est une erreur régulièrement commise**, comme le montrent ces exemples ridicules donnés en récréation :

[[img:docs/theo/corr1.png]]

[[img:docs/theo/corr2.png]]

[[img:docs/theo/corr3.png]]

[EXPLICATION] Deux séries qui montent ou descendent ensemble pendant dix ans « se ressemblent » sans aucun lien : avec assez de séries, on en trouve toujours deux qui collent. La corrélation de deux grandeurs **indépendantes** est un hasard, pas une information.

:::box
**Résumé du cours (§ 1 et 2)**

- Une situation d'incertitude = un **schéma de choix** \(S\).
- Incertitude = (plus petit) nombre de questions ⇒ \(\log|S|\) ; avec des questions binaires, l'unité est le **bit**.
- L'arbre des questions définit des **codes** de longueur ≈ \(\log|S|\).
- Les incertitudes de choix **indépendants s'additionnent** ; il ne faut pas chercher à corréler des choix indépendants.
:::

:::box
**À retenir**

- Choix indépendants : \(h(S_1\times S_2) = h(S_1)+h(S_2)\) (échiquier : 6 = 3 + 3).
- Le log est choisi **pour** cette additivité.
- Corréler des grandeurs indépendantes = erreur classique.
:::

## 3. Choix avec probabilité connue : l'entropie

:::box
**Où on va** · *transition ajoutée*

Si certaines possibilités sont plus probables, poser des questions qui coupent en deux **moitiés de même taille** devient maladroit. On coupe plutôt en deux **moitiés de même probabilité**. Le nombre moyen de questions qui en résulte mène à l'entropie de Shannon.
:::

[COURS] Exemples : un texte en français (certaines lettres plus fréquentes), un programmeur (« si », « alors », « sinon » plus probables). On assigne des probabilités \(p_i\) aux possibilités \(e_i\) :

\[ 0 \le p_i \le 1, \qquad \sum_{i=1}^m p_i = 1. \]

[COURS] **Définition 1.2.** \((S,P)\) est un **système de choix probabiliste**. La probabilité d'un événement \(E\subseteq S\) est \(p(E) = \sum_{e_i\in E} p_i\).

[COURS] Si \(e_1\) est bien plus vraisemblable que les autres, on demande d'abord « est-ce \(e_1\) ? » : on a de bonnes chances de trouver en une question.

[COURS] **Exemple 1.5.** \(S = \{e_1,\dots,e_8\}\), \(P = \{0{,}3;\ 0{,}2;\ 0{,}1;\ 0{,}05;\ 0{,}05;\ 0{,}1;\ 0{,}15;\ 0{,}05\}\). L'arbre « moitiés de même taille » donne une longueur moyenne de **3** ; l'arbre alternatif, **2,75**.

[[img:docs/theo/fig1415.png]]

*Fig. 1.4 et 1.5 (cours) · Arbre équilibré (longueur moyenne 3) et arbre alternatif (2,75).*

[COURS] **L'idée-clé : diviser l'ensemble non pas en sous-ensembles de même cardinal, mais de même probabilité.** Si on coupe en \(p(C_1) = 0{,}01\) et \(p(C_2) = 0{,}99\), la réponse sera « \(C_2\) » 99 fois sur 100 et n'écartera que 1 % des possibilités. Avec 0,5 / 0,5, chaque question écarte la moitié.

[COURS] On écarte d'abord les événements les plus probables (peu de questions, peu d'information) ; on finit par les moins probables, qui représentent beaucoup d'information. **Un événement peu probable apporte beaucoup d'information ; un événement certain n'en apporte aucune** (\(\log 1 = 0\)).

:::box
**Définition (cours) · Information propre**

\[ I(e_i) = -\log p(e_i) \]

\(I = 0\) si \(p = 1\). Une probabilité \(1/2^k\) vaut \(k\) bits : c'est \(k\) questions.
:::

[COURS] La moyenne de l'information propre sur tous les choix est l'**entropie** (déjà vue en physique statistique) ; elle correspond au **nombre moyen de questions** :

:::box
**Définition 1.3 (cours) · Entropie de Shannon**

\[ H(P) = -\sum_{i=1}^m p_i \log p_i \]

Convention \(0\log 0 = 0\) (car \(x\log x \to 0\)). La base correspond au nombre de réponses par question ; en base 2, l'unité est le bit.
:::

[COURS] **Exemple 1.6.** Pour l'exemple 1.5, \(H(P) \approx 2{,}7\) bits, **inférieur** à la longueur moyenne 2,75 du meilleur arbre. Intérêt : l'entropie donne la valeur **théorique** de l'information du système ; le dialogue (l'arbre) donne un résultat qui dépend de l'habileté de l'intervieweur.

[AJOUT] **Correction du calcul écrit dans le poly.** La ligne de calcul du poly mélange les termes (« −0,2·log(0,1) », « −0,1·log(0,05) »). Le calcul exact regroupe les probabilités égales :
\[ H = -0{,}3\log 0{,}3 - 0{,}2\log 0{,}2 - 0{,}15\log 0{,}15 - 2\times 0{,}1\log 0{,}1 - 3\times 0{,}05\log 0{,}05 \approx 0{,}521+0{,}464+0{,}411+0{,}664+0{,}648 = 2{,}709 \text{ bits.} \]
Et l'arbre à 2,75 du cours est **optimal** : l'algorithme de Huffman (le meilleur code préfixe possible) donne exactement les mêmes longueurs 2, 2, 4, 4, 4, 3, 3, 4. On ne peut pas descendre sous 2,75 mot par mot ; seul le codage par blocs (chapitre 5) rapproche de 2,709.

[[sim:thtree]]

[COURS] **Propriété 1.1.** Pour la loi uniforme sur \(m\) choix, \(H(1/m,\dots,1/m) = \log m = h(m)\) : l'entropie couvre le cas sans probabilités. C'est le **principe de raison insuffisante de Laplace** : sans autre information, on pose des probabilités égales.

[COURS] **Lemme 1.1 (inégalité de Gibbs).** Pour deux lois \(p\) et \(q\) sur \(m\) possibilités :
\[ \sum_i p_i\log q_i \le \sum_i p_i \log p_i, \quad \text{égalité ssi } p_i = q_i. \]
Preuve : \(\ln x \le x-1\) (concavité, tangente en 1), donc \(\sum p_i \ln\frac{q_i}{p_i} \le \sum q_i - \sum p_i = 0\).

:::box
**Théorème 1.2 (cours)**

\[ \max_P H(P) = \log m, \]

atteint **uniquement** pour la loi équiprobable. (Gibbs avec \(q_i = 1/m\).)
:::

[COURS] Autres propriétés : l'entropie ne dépend que de la loi, pas de la nature des possibilités ; ajouter une possibilité de probabilité nulle ne change rien, \(H(p_1,\dots,p_n) = H(p_1,\dots,p_n,0)\).

:::box
**À retenir**

- Avec des probabilités : couper en **moitiés de même probabilité**, pas de même taille.
- Information propre \(I = -\log p\) : rare = beaucoup d'information, certain = zéro.
- Entropie \(H = -\sum p\log p\) = information propre **moyenne** ≈ nombre moyen de questions du meilleur dialogue, et \(H \le\) longueur moyenne de tout arbre.
- \(0 \le H \le \log m\), maximum **seulement** pour la loi uniforme.
:::

## 4. Scoop et richesse d'une information

:::box
**Où on va** · *transition ajoutée*

On relit l'exemple 1.5 dans un tableau, et on en tire une lecture : le « scoop » est le mot le plus long.
:::

[COURS] Tableau de l'exemple (arbre alternatif) :

| Possibilité | p | Nb de questions = longueur | Code | Information propre \(-\log_2 p\) | Participation \(-p\log_2 p\) |
|---|---|---|---|---|---|
| E1 | 0,3 | 2 | 01 | 1,7 | 0,52 |
| E2 | 0,2 | 2 | 10 | 2,3 | 0,46 |
| E3 | 0,1 | 4 | 0000 | 3,3 | 0,33 |
| E4 | 0,05 | 4 | 1110 | 4,3 | 0,22 |
| E5 | 0,05 | 4 | 1111 | 4,3 | 0,22 |
| E6 | 0,1 | 3 | 110 | 3,3 | 0,33 |
| E7 | 0,15 | 3 | 001 | 2,7 | 0,41 |
| E8 | 0,05 | 4 | 0001 | 4,3 | 0,22 |

[AJOUT] Le poly écrit « \(-\ln p\) » en tête de colonne, mais les valeurs sont en \(\log_2\) (\(-\log_2 0{,}3 = 1{,}74\), alors que \(-\ln 0{,}3 = 1{,}20\)). J'ai corrigé l'en-tête.

[COURS] Longueur moyenne 2,75 ; entropie 2,71 ; longueur sans connaître les probabilités 3 (8 = 2³). Donc ici :
\[ \text{entropie} < \text{longueur moyenne des mots} < \log_2(\text{cardinal}). \]

[AJOUT] **Portée exacte.** La première inégalité est générale au sens large : \(H \le\) longueur moyenne pour **tout** code déchiffrable (égalité possible, voir chapitre 2 : loi ½, ¼, ⅛, ⅛). La seconde n'est pas un théorème : un mauvais code peut être plus long que \(\log_2 m\). Elle dit seulement qu'ici, tenir compte des probabilités a fait gagner.

[COURS] Le **scoop** est une information qui nécessite beaucoup de questions : le **mot le plus long**, l'information propre maximale. Les possibilités très probables ont des codes courts ; elles sont « pauvres » : inutile de coder richement, ou de crypter, une information connue de tous.

:::box
**À retenir**

- Scoop = événement rare = mot de code le plus long = information propre maximale.
- Fréquent = mot court = information pauvre.
:::

## 5. Information et théorème central limite

[COURS] L'idée dominante est que toute variable aléatoire suit une loi gaussienne, conséquence du théorème central limite, en oubliant que ce résultat suppose un grand nombre d'épreuves **indépendantes** et que la convergence est **en loi**. Une gaussienne se résume à sa moyenne et son écart type : connaître les possibles se limiterait à deux questions. « Le monde serait codé sur 2 bits. Difficile d'y croire ! » Cette dérive est comparable à la dérive linéariste (potentiels quadratiques, forces linéaires, effets d'ordre 2 négligés).

[AJOUT] Lis « 2 bits » comme une image : deux **paramètres**, pas deux bits au sens de Shannon (une moyenne réelle exacte demanderait une infinité de bits). Le message du cours est juste : supposer la loi gaussienne efface les queues de distribution, c'est-à-dire les événements rares, ceux qui portent le plus d'information.

## 6. Minorités, dissidence et désordre

:::box
**Où on va** · *transition ajoutée*

Le cours applique l'entropie binaire à un vote : une petite minorité crée une part du « désordre » bien plus grande que son poids. Puis il étudie qui « participe » le plus à l'entropie.
:::

[COURS] Exemple de Cédric Villani : un dictateur fait voter 1 000 personnes pour repérer ses opposants. 1 000 voix pour lui : aucun opposant. 999 : 1 000 individus possibles. 2 contre : ≈ un million de couples possibles. 3 contre : ≈ un milliard de trios. « Nous venons d'atteindre l'infini avec trois individus. »

[COURS] Le désordre maximal est atteint quand la moitié est « pour », la moitié « contre » (probabilité ½ chacun). Ramenée à un individu, l'entropie maximale vaut \(-(\tfrac12\log\tfrac12 + \tfrac12\log\tfrac12) = 0{,}7\). Avec 3 « contre » sur 1 000 :
\[ -\Big(\tfrac{3}{1000}\log\tfrac{3}{1000} + \tfrac{997}{1000}\log\tfrac{997}{1000}\Big) = 0{,}02. \]
Soit \(0{,}02/0{,}7 \approx 3\) % du désordre maximal, alors que ces trois individus ne pèsent que 0,3 % : **dix fois plus de désordre** (et d'information) que leur poids en bulletins.

[AJOUT] Ces valeurs sont en **log népérien** (\(\ln 2 = 0{,}69\), unité « nat »). En bits on trouve 1 et 0,029 : le **rapport** (≈ 3 %) est le même, c'est lui qui compte.

[COURS] Le désordre (courbe ronde) est toujours au-dessus du taux de dissidence (le triangle) : 25 % de « contre » provoquent environ 80 % du désordre maximal. C'est en ce sens que le concept de majorité sous-estime mathématiquement la capacité des minorités à désorganiser une société ; « le vrai pouvoir du peuple, celui qui consiste à faire évoluer la société, ne peut venir que des minorités ».

[[sim:thdiss]]

[COURS] **Participation à l'entropie.** Le cours étudie \(e(p) = p\log_2 p\), écrit \(\frac{de}{dp} = 1 + \log_2 p\), et conclut que la participation est maximale pour \(p = 1/2\) : l'entropie serait « pilotée par les informations ambiguës ».

[AJOUT] **Correction (importante).** La dérivée de \(p\log_2 p\) est \(\log_2 p + \frac{1}{\ln 2}\), pas \(1+\log_2 p\). La participation \(-p\log_2 p\) est donc maximale en \(p = 1/e \approx 0{,}37\) (valeur 0,53 bit), pas en ½. Le schéma ci-dessus (vue « Participation ») le montre. Ce qui est vrai, et qui est sans doute l'idée du cours : pour une alternative **oui/non**, l'entropie \(H_2(p) = -p\log p-(1-p)\log(1-p)\) est maximale en \(p = 1/2\). Les conclusions qui suivent (un ordre exécuté « une fois sur deux » maximise le désordre, des élections à 50/50 maximisent l'entropie) reposent sur \(H_2\), et restent justes.

[COURS] Conséquences tirées par le cours :
- la dialogique est indispensable pendant l'instruction, mais **s'arrête quand on donne ses instructions** : un ordre qui a une chance sur deux d'être exécuté maximise l'entropie et le codage à mettre en place (reporting, contrôle) ;
- le schéma de choix doit être **complet** avant de coder et décider : oublier une possibilité très probable change toute la loi (le problème de l'implicite en management) ; on y revient avec les probabilités conditionnelles ;
- les élections serrées (≈ 50 %) maximisent l'entropie, conformément au deuxième principe ;
- dans une société bipolarisée à ≈ 0,5, les minorités ne jouent aucun rôle ; avec une loi uniforme, il n'y a plus ni minorité ni majorité.

:::corrige Facultatif · la note du cours sur « 25 % donnent 80 % »
\(H_2(0{,}25) = 0{,}811\) bit, soit 81 % du maximum (1 bit) : le chiffre du cours est juste. Le « triangle » est \(2\min(q, 1-q)\) : la part de dissidents rapportée à la moitié.
:::

:::box
**Résumé du cours (§ 3 à 6)**

- Pour un choix probabiliste, on divise en sous-ensembles de **probabilité** presque égale ; cela mène à l'entropie comme mesure de l'incertitude.
- L'incertitude maximale correspond à la loi uniforme (Laplace) ; l'entropie couvre aussi les choix sans probabilités.
- L'information théorique d'un système est son entropie ; l'information mesurée par un dialogue lui est toujours supérieure ou égale, l'écart dépend de l'habileté du dialogue.
- L'entropie ne dépend que de la loi, pas de la nature des possibilités.
- Conséquences sur les minorités, la dissidence, le management, la démocratie.
:::

[AJOUT] Le résumé du poly dit « l'entropie en tant que **logarithme** du nombre moyen de questions » : c'est l'entropie elle-même qui approche le nombre moyen de questions (2,71 contre 2,75 ici), pas son logarithme.

:::box
**À retenir**

- Entropie binaire \(H_2(q)\) : maximale (1 bit) en \(q = 1/2\) ; une minorité de 0,3 % crée ≈ 3 % du désordre maximal, 25 % en créent ≈ 81 %.
- Le désordre croît beaucoup plus vite que la dissidence : c'est la non-linéarité du log.
- La participation individuelle \(-p\log p\) est maximale en \(p = 1/e\), pas en ½ (erreur du poly).
:::

## Vérification des connaissances

:::qcm Chapitre 1 · incertitude et entropie
1. On cherche un nombre entre 1 et 1 000 par questions oui/non bien choisies. Le nombre de questions nécessaire au pire est…
a) 10
b) 500
c) 1 000
d) 3
= a · \(2^9 = 512 < 1000 \le 1024 = 2^{10}\) : 10 questions par dichotomie, et \(\log_2 1000 \approx 9{,}97\).
2. Doubler le nombre de possibilités équiprobables…
a) double l'incertitude
b) ajoute 1 bit
c) ajoute 2 bits
d) ne change rien
= b · \(\log_2(2m) = \log_2 m + 1\).
3. Pourquoi l'incertitude d'un échiquier (6 bits) vaut-elle celle d'une rangée plus celle d'une colonne ?
a) parce que 64 = 8 + 8
b) parce que choisir la case = choisir indépendamment rangée et colonne, et le log transforme le produit 8 × 8 en somme
c) par convention
d) parce que les cases sont noires et blanches
= b · Additivité : \(\log(8\cdot 8) = \log 8 + \log 8\).
4. Avec des probabilités connues, la bonne question coupe l'ensemble…
a) en deux parties de même nombre d'éléments
b) en deux parties de même probabilité
c) en isolant toujours l'élément le moins probable
d) au hasard
= b · Une question dont la réponse est presque sûre n'apprend presque rien.
5. Un événement de probabilité 1/8 apporte…
a) 1/8 bit
b) 3 bits
c) 8 bits
d) 0,375 bit
= b · \(-\log_2(1/8) = 3\). (0,375 bit est sa participation \(-p\log p\) à l'entropie.)
6. Pour l'exemple 1.5, l'entropie vaut 2,71 bits et le meilleur arbre 2,75. Que dit l'écart ?
a) que l'arbre est mal construit
b) qu'aucun code mot à mot ne peut faire mieux que 2,75 ici, et qu'on ne descend sous 2,75 qu'en codant par blocs
c) que l'entropie est fausse
d) rien
= b · Huffman donne exactement 2,75 : l'arbre du cours est optimal mot à mot.
7. L'entropie de 4 possibilités est maximale quand…
a) une possibilité a probabilité 1
b) les 4 sont équiprobables, et vaut alors 2 bits
c) deux ont probabilité ½
d) toujours 4 bits
= b · Théorème 1.2 : \(\max H = \log_2 4 = 2\), atteint seulement pour la loi uniforme.
8. Que vaut \(H(0{,}5;\ 0{,}5;\ 0)\) comparé à \(H(0{,}5;\ 0{,}5)\) ?
a) plus grand
b) égal
c) plus petit
d) non défini
= b · \(0\log 0 = 0\) : une possibilité jamais choisie n'ajoute aucune incertitude.
9. 3 opposants sur 1 000 votants créent environ quelle part du désordre maximal ?
a) 0,3 %
b) 3 %
c) 30 %
d) 50 %
= b · \(H_2(0{,}003) \approx 0{,}029\) bit contre 1 bit au maximum : dix fois leur poids.
10. Où la participation \(-p\log_2 p\) d'un événement à l'entropie est-elle maximale ?
a) en p = 1/2
b) en p = 1/e ≈ 0,37
c) en p = 1
d) en p → 0
= b · Dérivée \(-\log_2 p - 1/\ln 2 = 0\) ⇒ \(p = 1/e\). Le poly dit ½ : c'est \(H_2\) (l'alternative entière) qui est maximale en ½.
11. Deux courbes (dépenses scientifiques US, suicides par pendaison) évoluent ensemble sur dix ans. Conclusion correcte ?
a) l'une cause l'autre
b) elles partagent sûrement une cause
c) rien : avec assez de séries, des coïncidences de ce genre apparaissent forcément
d) il faut réduire les dépenses
= c · C'est l'erreur du « traitement corrélatif d'informations indépendantes ».
12. Changer la base du logarithme (bits → nats)…
a) change les conclusions
b) multiplie toutes les entropies par une même constante : c'est un changement d'unité
c) n'est permis qu'en base 2
d) rend l'entropie négative
= b · \(\log_k x = \log_k 2 \cdot \log_2 x\) ; les rapports (3 % du désordre) ne changent pas.
:::
