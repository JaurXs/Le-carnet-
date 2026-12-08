# Uncertainty Quantification

Cours de révision — construit à partir des documents du cours, à lire dans l'ordre

:::box
**Comment lire les pastilles**
[COURS] ce que dit le cours · [EXPLICATION] un point du cours que je développe · [AJOUT] ce que j'ajoute (exemple, astuce, remarque). Un paragraphe sans pastille prolonge celle du paragraphe précédent.
:::

## 1 Deux sortes d'incertitude

*Module 1.1 — Types of Uncertainty*

### Pourquoi ce cours

[COURS] On prend sans cesse des décisions sans connaître l'issue, presque toujours « au feeling ». L'**UQ** (*Uncertainty Quantification*, quantification des incertitudes) consiste à mettre des chiffres sur cette incertitude pour décider en connaissance de cause. En ingénierie, c'est vital : l'incertitude pèse sur la **performance** d'un système, son **coût** et sa **sécurité**. Les mêmes outils servent en assurance, en économie, en météo ou en finance.

Mais avant de chiffrer quoi que ce soit, il faut savoir **d'où vient** l'incertitude. Le dictionnaire ne nous aide pas : il dit ce que « incertain » veut dire, pas pourquoi on l'est ni comment s'en occuper. Or il n'y a que deux raisons possibles d'être incertain : soit le phénomène est **hasardeux**, soit c'est **nous qui ne savons pas**. Ce sont les deux types d'incertitude du cours.

### Premier type : l'incertitude aléatoire (le hasard)

[COURS] L'incertitude **aléatoire** (*aleatory*) vient du hasard présent dans le phénomène lui-même. Le mot vient du latin *alea*, le jeu de dés. Quand on lance un dé, le résultat change d'un lancer à l'autre, et aucune connaissance supplémentaire ne nous permettra de prédire le prochain.

Conséquence directe : on ne peut **ni la réduire ni l'éliminer**. D'où son autre nom, incertitude **irréductible**. En revanche, on peut la **décrire statistiquement** : on ne sait pas ce que donnera le prochain lancer, mais on sait que chaque face sort une fois sur six. D'où son troisième nom, incertitude **statistique**.

Cette description statistique est **non biaisée** : si on répète honnêtement les observations, les statistiques convergent vers la bonne valeur. Si la vraie moyenne vaut 5, la moyenne de nombreuses observations tend vers 5, sans tirer systématiquement au-dessus ni au-dessous.

Exemples du cours : pile ou face, un dé, la désintégration d'un atome radioactif (la mécanique quantique interdit de prédire quand un atome donné se désintègre), un bruit de mesure aléatoire. En ingénierie : les **propriétés des matériaux** (deux pièces fabriquées à l'identique ne sont jamais exactement pareilles, et on ne peut pas toutes les tester), les **charges futures** sur une structure (séisme, rafales de vent sur un pont, houle sur une plateforme en mer), la **demande** sur un réseau (électricité, transport, eau), qui dépend du comportement simultané de tous les usagers.

[COURS] Une subtilité que le cours prend soin de signaler : en théorie, pile ou face est parfaitement prévisible. Avec la vitesse exacte du lancer, la géométrie de la pièce, l'air, la surface d'arrivée, les lois de Newton donneraient le résultat. Mais ces informations sont inaccessibles, et un humain ne refait jamais exactement le même geste.

[EXPLICATION] Donc « aléatoire » ne veut pas forcément dire « fondamentalement imprévisible » comme l'atome radioactif. Cela peut aussi vouloir dire « **trop complexe pour être prédit en pratique** ». Retiens cette idée : c'est elle qui rendra le classement discutable dans la partie 2.

### Deuxième type : l'incertitude épistémique (l'ignorance)

[COURS] L'incertitude **épistémique** (*epistemic*) vient d'un **manque de connaissance ou de données**. Le mot vient de *episteme*, la connaissance. Ici, la grandeur incertaine n'a rien de hasardeux : elle a une **vraie valeur**, fixe. C'est nous qui ne la connaissons pas.

[AJOUT] Petite correction : le cours dit que *episteme* est latin ; c'est en réalité un mot grec. Aucune incidence sur le fond.

[COURS] Puisque le problème vient de notre ignorance, on peut **apprendre** : mesurer, collecter des données, améliorer un modèle. L'incertitude épistémique est donc **réductible**, et même éliminable en principe avec une connaissance parfaite. On l'appelle aussi incertitude **systématique**.

« En principe » seulement. En pratique, la réduire peut coûter trop cher, être impossible avec la technologie actuelle (aucun instrument assez précis n'existe), ou simplement ne pas intéresser l'organisation qui devrait payer pour.

Autre différence avec l'aléatoire : l'incertitude épistémique peut être **biaisée**, c'est-à-dire se tromper toujours dans le même sens. Un expert, même excellent, a ses préjugés. Un instrument mal réglé surestime ou sous-estime systématiquement. Un modèle simplifié peut donner des prédictions décalées. Enfin, elle est **plus difficile à quantifier** : les outils mathématiques sont moins évidents.

Exemples du cours : ne pas savoir si un dé est pipé ; les hypothèses simplificatrices d'un modèle ; l'**imprécision** d'un instrument (sa résolution limitée) ; des données manquantes, retenues ou cachées. En ingénierie : manquer de données d'essais sur un matériau ; un modèle de trajectoire de balle qui oublie la résistance de l'air ; une image médicale trop peu résolue ; un capteur en panne qui laisse des trous dans les mesures. Dans chaque cas, on voit ce qu'il faudrait faire pour réduire l'incertitude.


[[sim:uqbruit]]

### Quand les deux se mélangent

[COURS] Les deux types coexistent presque toujours, et les démêler n'est pas trivial. Trois cas à bien comprendre :

- **La pièce peut-être truquée.** Chaque lancer reste aléatoire. Mais la probabilité de tomber sur pile est une vraie valeur fixe, qu'on ignore : elle est épistémique. On peut la connaître en lançant un très grand nombre de fois et en comptant.

- **Imprécision contre bruit.** L'imprécision d'un instrument est épistémique : un meilleur instrument la réduit. Le bruit est double : son *niveau* peut souvent être réduit (part épistémique), mais ses *fluctuations* sont du hasard (part aléatoire).

- **Le cas général.** Une grandeur vraiment aléatoire, qu'on décrit par des probabilités, mais dont on ne connaît pas bien ces probabilités. C'est fréquent et difficile à traiter.

[EXPLICATION] Une façon simple de le voir : **le hasard porte sur la valeur** qui sort, **l'ignorance porte sur la loi** qui décrit ces valeurs. La partie 3 en fera un schéma.

:::box
**Ce qu'il faut retenir**

- **Aléatoire** = hasard dans le phénomène. Irréductible, se décrit par des statistiques, non biaisée.

- **Épistémique** = manque de connaissance. La grandeur a une vraie valeur. Réductible en principe (pas toujours en pratique), peut être biaisée, plus dure à quantifier.

- Une même situation contient souvent les deux : valeur aléatoire, loi mal connue.
:::

:::box
**À quoi ça sert en exo**

[AJOUT] On te donne une source d'incertitude et on te demande sa nature. Pose-toi une seule question : **si j'avais des données infinies, un instrument parfait et un modèle parfait, cette incertitude disparaîtrait-elle ?** Oui → épistémique. Non → aléatoire. Puis justifie avec le mot clé : « vraie valeur inconnue » ou « varie d'une réalisation à l'autre ».
:::

:::metier
- **Aléatoire ou épistémique, dans un bâtiment.** La météo de l'an prochain est aléatoire : aucune mesure ne la fixera. La conductivité réelle de l'isolant posé dans *ce* mur est épistémique : une mesure in situ la réduit. C'est la première question à poser sur chaque entrée d'une simulation thermique.
- **Ce qui se négocie avec un client.** Une incertitude épistémique se réduit en payant (essai, capteur, audit). Savoir la séparer de l'aléatoire, c'est savoir dire au client ce qu'une campagne de mesure lui achètera, et ce qu'elle ne changera jamais.
:::


[[sim:uqpiece]]


[[sim:uqtri]]

## 2 Le classement dépend de la question posée

*Module 1.2 — Deciphering Aleatory & Epistemic Uncertainty (texte + vidéo 1)*

### Le problème

[COURS] La partie 1 donne l'impression qu'il suffit de ranger chaque incertitude dans la bonne case. En réalité, les deux types sont **très difficiles à distinguer**, alors que comprendre la nature d'une incertitude est au cœur de l'UQ. Il n'existe pas de frontière nette, parce que le classement dépend de deux choses : le **contexte** dans lequel on regarde l'incertitude, et les **choix du modélisateur**.

Le cours annonce trois faits déroutants :

1. une même variable peut être **aléatoire ou épistémique** selon les circonstances ;

2. une même variable peut être **les deux à la fois** ;

3. l'incertitude d'une variable peut **se transformer** d'aléatoire en épistémique quand les circonstances changent.

Le cours reconnaît lui-même que c'est confus. Un exemple, qu'il reprend ensuite dans toute la leçon, rend les trois faits concrets.

### L'exemple du cours : la barrière thermique d'une aube de turbine

[EXPLICATION] Dans un moteur d'avion à réaction, la **turbine** est une roue garnie de petites pales, les **aubes**, que les gaz brûlants de la combustion font tourner. Pour que les aubes résistent à cette chaleur, on les recouvre d'une fine couche protectrice, souvent en céramique : la **barrière thermique**, en anglais *thermal barrier coating*, abrégée **TBC**. On note t son épaisseur.

[COURS] On s'intéresse à l'incertitude sur l'**épaisseur du TBC**. Elle fixe la résistance de l'aube à la chaleur, donc elle pèse fortement sur la défaillance du moteur : si le TBC est trop mince, l'aube surchauffe et casse. On va regarder cette même épaisseur dans trois situations successives.

[COURS] **Situation 1 — on conçoit l'aube.** On doit décider de l'épaisseur à prévoir. Ce qui guide la décision, c'est la **probabilité de défaillance** prédite : on veut une épaisseur telle que cette probabilité soit suffisamment faible. À ce stade, on ne manipule que des **aubes futures, hypothétiques**. La question est : « quelle épaisseur faut-il pour qu'un nombre suffisamment faible des aubes qui seront fabriquées casse ? » On ne peut pas connaître l'épaisseur exacte d'une aube qui n'existe pas encore. On décrit donc l'incertitude par la probabilité qu'une aube future, tirée au hasard, ait telle ou telle épaisseur. Cette incertitude est **aléatoire** par nature.

[EXPLICATION] Pourquoi l'épaisseur varie-t-elle d'une aube à l'autre ? Parce que même avec un procédé de dépôt identique, de petites variations sont inévitables. C'est exactement le cas des « propriétés des matériaux » de la partie 1.

[COURS] **Situation 2 — on prend une aube précise.** Je sors une aube de la chaîne de fabrication et je demande : quelle est l'épaisseur de son TBC ? L'incertitude porte toujours sur la même chose, l'épaisseur du TBC. Mais sa **nature a changé** : cette épaisseur, je peux maintenant la **mesurer**. L'incertitude est devenue **épistémique**. L'épaisseur de cette aube a bien été « tirée au hasard » lors de la fabrication, mais à présent elle a une **vraie valeur**, observable, que je ne connais simplement pas.

[COURS] **Situation 3 — on mesure l'aube.** Je mesure l'épaisseur, et ma mesure comporte une erreur. Cette erreur est-elle aléatoire ou épistémique ? Ce n'est pas évident : cela dépend de la nature de l'erreur et de la possibilité de mieux mesurer.

- Si on peut réduire l'erreur, avec un instrument plus précis ou une autre technique de mesure → l'erreur est **épistémique**.

- Si on n'a aucun moyen de la réduire et qu'elle vient d'un hasard dans l'observation → c'est un **bruit aléatoire**. On a alors une **combinaison** d'incertitude épistémique (l'épaisseur inconnue) et aléatoire (le bruit).

[EXPLICATION] C'est le cas « imprécision contre bruit » de la partie 1, appliqué à un vrai problème.


[[sim:uqtbc]]

### Ce que montre l'exemple

[COURS] Une seule variable, l'épaisseur du TBC, a été **aléatoire**, puis **épistémique**, puis **les deux à la fois**, selon les circonstances. Et l'incertitude aléatoire de la conception s'est **transformée** en incertitude épistémique dès que l'aube a été fabriquée. Les trois faits annoncés sont là. Conclusion du cours : distinguer les deux types demande une **interprétation et un jugement** de la part du modélisateur.

[COURS] Le texte du cours donne la même idée avec un autre exemple, dû à Faber : la **résistance d'un matériau**. À la conception, chaque pièce future est un tirage selon les tolérances du fournisseur → aléatoire. Pour une pièce précise sortie de la chaîne, la résistance est fixée et peut être testée → épistémique.

[COURS] Malgré ces difficultés, le cours veut pouvoir classer une incertitude **sans ambiguïté**. Pour y arriver, il faut **fixer formellement le contexte**, c'est-à-dire choisir un cadre de modélisation précis. C'est l'objet de la partie 3. Tout ce passage s'appuie sur l'article de Der Kiureghian et Ditlevsen, *Aleatory or epistemic? Does it matter?* (2009), dont le cours recommande la lecture.

:::box
**Ce qu'il faut retenir**

- Aléatoire ou épistémique n'est **pas une propriété de la grandeur** : cela dépend du contexte et des choix du modélisateur.

- Exemple du TBC : aube **à concevoir** → aléatoire ; aube **précise, mesurable** → épistémique ; erreur de mesure → épistémique si un meilleur instrument existe, aléatoire si c'est un bruit irréductible (et alors les deux types coexistent).

- L'incertitude se **transforme** avec le temps : aléatoire à la conception, épistémique après fabrication.

[AJOUT] Repère : **population ou futur** (réalisation pas encore tirée) → plutôt aléatoire ; **objet précis qui existe déjà** → plutôt épistémique.
:::

:::metier
- **Le même bâtiment, deux classements.** En conception, l'occupation future (nombre de personnes, consignes) est aléatoire : on simule une population d'usages possibles. Après livraison, pour un bâtiment précis instrumenté, l'occupation passée devient épistémique : on peut la reconstituer avec les compteurs. C'est exactement l'aube « à concevoir » contre l'aube « précise » du cours.
- **En nucléaire et en énergie**, cette distinction structure les études de sûreté : les codes de calcul séparent souvent les deux types pour ne pas confondre la variabilité d'un parc avec l'ignorance sur un composant.
:::

## 3 Où l'incertitude entre dans un calcul

*Module 1.2 — General Setting, Sources of Uncertainty, Does it Matter? (texte + vidéos 2 à 4)*

[COURS] Le cours insiste : ce cadre sert de base à **tout le reste du cours**, et il faut l'avoir bien compris avant d'avancer.

### Le cadre : trois composants

[COURS] Toute modélisation se ramène à trois composants : un **modèle M**, qui reçoit des **entrées x**, contient ses propres **paramètres θ**_{M}, et produit des **grandeurs dérivées y**.

$$ y = M(x, θ_{M})

**Le modèle M** est une représentation mathématique du système étudié, traitée comme une **boîte noire** : on ne s'intéresse pas à son fonctionnement interne. Il peut s'agir d'une simple formule algébrique, d'un modèle numérique qui résout des équations différentielles évoluant dans le temps, d'un modèle d'apprentissage automatique entraîné sur des données, ou encore, en entreprise, d'une projection de coûts ou de revenus. Seules exigences : il prend les variables de base en entrée, et il a en général ses propres paramètres θ_{M}.

[EXPLICATION] **Boîte noire** : on ne regarde que ce qui entre et ce qui sort, pas ce qui se passe à l'intérieur. C'est ce qui rend le cadre universel : la même démarche d'UQ s'applique quel que soit le type de modèle.

[COURS] **Les variables de base x** (*basic variables*) forment un vecteur d'entrées, de n'importe quel type. Hypothèse clé : elles sont **directement observables** (on peut les mesurer ou les tester) et **ne sont dérivées d'aucune autre grandeur ni d'aucun autre modèle**. Exemples : propriétés des matériaux, charges, géométrie. Le cours précise que dans certains cadres on relâche cette hypothèse (les variables de base d'un modèle peuvent alors être la sortie d'un autre modèle), mais pas dans ce cours.

[COURS] **Les grandeurs dérivées y**, aussi appelées **QoI** (*quantities of interest*, quantités d'intérêt), sont ce qu'on étudie et ce qui sert à décider. Exemples du cours : la **flèche** d'une poutre (de combien elle s'enfonce sous la charge), la profondeur d'une **piqûre de corrosion** (petit trou que la corrosion creuse dans un métal), la **contrainte** dans un matériau (l'effort interne par unité de surface, qu'on compare à sa résistance). Attention : la QoI n'est **pas forcément une sortie directe** du modèle ; elle peut être calculée à partir de cette sortie.

[AJOUT] Exemple : un modèle calcule la température en chaque point d'une aube ; la QoI peut être la température maximale, ou la probabilité qu'elle dépasse une limite. Ce sont des grandeurs calculées à partir de la sortie.

[AJOUT] **Un exemple simple pour bien séparer x et θ**_{M} : la force du vent sur un panneau publicitaire.

$$ F = ½ · ρ · C_{d} · A · v^{2}

- **Variables de base x** : la vitesse du vent v, la densité de l'air ρ, la surface du panneau A. Tout cela se mesure directement.

- **Paramètre θ**_{M} : C_{d}, le **coefficient de traînée**, un nombre qui résume à quel point la forme du panneau freine l'air. Aucun instrument ne le lit directement : on le déduit d'essais en soufflerie.

- **QoI y** : la force F, qui sert à dimensionner les fixations du panneau.

[COURS] **Dans l'exemple du cours** : x est l'épaisseur t du TBC ; M est un **modèle thermomécanique** (un modèle qui calcule à la fois les températures et les contraintes mécaniques), qui prédit la température et la contrainte dans l'aube pendant le fonctionnement du moteur ; y regroupe cette température et cette contrainte.


[[sim:uqpanneau]]

### Problème n°1 : les entrées sont incertaines

[COURS] Pour introduire de l'incertitude dans x, il faut un **modèle de l'incertitude de x**. On utilise généralement (mais pas toujours) les **probabilités** : ce modèle prend alors la forme d'une **PDF** f_{X}(x, θ_{f}), ou de façon équivalente d'une **CDF**, et il a ses propres paramètres θ_{f}. x, écrit désormais en majuscule **X**, devient une **variable aléatoire**.

[EXPLICATION] **PDF** (*probability density function*, densité de probabilité) : une courbe dont l'aire entre deux valeurs a et b donne la probabilité que X tombe entre a et b. **CDF** (*cumulative distribution* *function*, fonction de répartition) : F_{X}(x) = probabilité que X soit inférieur ou égal à x. Exemple : une loi normale, dont les paramètres θ_{f} sont la moyenne et l'écart-type. Le cours définit tout cela proprement au module suivant.

[COURS] On arrive alors à la tâche **la plus courante de l'UQ** : la **propagation d'incertitude** (*uncertainty propagation*). Connaissant l'incertitude sur X, décrite par sa PDF, quelle est l'incertitude sur la sortie ? La sortie devient elle aussi une variable aléatoire, **Y**. Il existe d'autres façons que les probabilités de modéliser l'incertitude des entrées (vues plus tard), mais dans tous les cas il faut **un modèle mathématique** de cette incertitude.

[COURS] Dans l'exemple du TBC, ce modèle est la PDF de l'épaisseur, notée f_{T}(t, θ_{T}), avec ses paramètres θ_{T}.

[EXPLICATION] On se retrouve donc avec **deux modèles à la suite** : un premier qui décrit l'incertitude des entrées, un second qui calcule la sortie. Tout le reste de la partie découle de ce schéma :

[[img:docs/uq/fig02.png]]

[EXPLICATION] Chaque modèle peut être imparfait de deux façons : par sa **forme** (la formule ou la loi choisie est fausse) ou par ses **paramètres** (les bons chiffres sont mal connus). Ajoute la variabilité des entrées, et tu obtiens les trois sources d'incertitude du cours : (1) les variables de base, (2) la forme des modèles, (3) les paramètres. On les prend une par une.

### Source 1 — les variables de base

[COURS] Elles peuvent être aléatoires, épistémiques, ou les deux. Pour trancher, il faut connaître les **circonstances** dans lesquelles on les considère.

- **Aléatoires** quand on les traite **dans l'abstrait** : on ne vise aucune réalisation précise de x, donc chaque observation possible est un événement aléatoire. Exemples : une future pièce fabriquée ; la charge ou la demande future sur un système.

- **Épistémiques** quand elles viennent de **réalisations précises**, ou quand elles sont obtenues à partir d'un autre modèle ou d'une expérience **qu'on peut améliorer**. Exemple : une pièce précise prise sur la chaîne, dont on veut connaître l'épaisseur.

[COURS] Dans l'exemple : pour une aube hypothétique tirée au hasard de la chaîne, l'incertitude sur l'épaisseur est aléatoire ; pour une aube précise dont on peut mesurer l'épaisseur, elle est épistémique. **Dans les deux cas**, il faut un modèle f_{T} de l'incertitude sur l'épaisseur.

[EXPLICATION] Pourquoi une loi même dans le cas épistémique ? Tant qu'on n'a pas mesuré, on ne connaît pas la vraie valeur : la loi décrit ce qu'on sait d'elle, c'est-à-dire comment les épaisseurs se répartissent en sortie de fabrication.

### Source 2 — la forme des modèles

[COURS] Les modèles sont, par définition, des **idéalisations mathématiques**, et ces idéalisations ne sont jamais parfaites. Le cours cite la phrase célèbre : « tous les modèles sont faux, mais certains sont utiles ». L'écart qui en résulte s'appelle l'**incertitude de forme** (*model-form* *uncertainty*), et elle peut toucher **chacun** des deux modèles du cadre.

[AJOUT] La phrase est du statisticien George Box.

[COURS] **(2a) Dans le modèle de probabilité des entrées.** La PDF n'est en général qu'une **approximation** de la vraie loi de X, parce qu'on l'ajuste sur des données existantes, en nombre limité. On peut utiliser des modèles **paramétriques** ou **non paramétriques**. Cette incertitude est considérée comme **épistémique** : en principe, plus de données permettent un meilleur ajustement et une meilleure identification du type de loi qui convient.

[EXPLICATION] **Paramétrique** : on choisit une famille de lois connue (normale, par exemple) et on n'ajuste que ses quelques paramètres. **Non paramétrique** : on ne choisit pas de forme à l'avance et on laisse les données dessiner la loi (par exemple avec un histogramme lissé). Dans le premier cas, le risque principal est d'avoir choisi la mauvaise famille.

[COURS] Dans l'exemple : si l'on prélève au hasard 100 aubes sur la chaîne et qu'on mesure leur épaisseur de TBC, on peut estimer la loi de cette épaisseur. Avec 1 000 aubes, l'estimation est meilleure.

:::box
**Idée clé**

[EXPLICATION] La variabilité aléatoire de X n'est **jamais réduite** par le choix du modèle de probabilité. Mais elle peut être **plus ou moins bien représentée** selon ce choix.
:::

[EXPLICATION] La variabilité de X est une propriété du monde réel : les aubes varient d'une pièce à l'autre, quoi qu'on fasse. La loi f_{X} n'en est qu'un **portrait**. L'incertitude (2a), c'est précisément **l'écart entre ce portrait et la réalité**. Et c'est ce portrait qu'on propage ensuite dans M : un portrait faux donne une incertitude sur Y fausse, trop optimiste ou trop pessimiste.

**Les erreurs possibles sur le modèle de probabilité des entrées**

[AJOUT] Le cours se contente de citer les deux options (paramétrique ou non paramétrique) sans les comparer ; ce qui suit est mon analyse, construite à partir de ce qu'il dit sur (2a).

[EXPLICATION] **Attention au vocabulaire.** Le cours appelle « incertitude de forme » les erreurs des **deux** modèles : (2a) la forme de la loi des entrées, et (2b) la forme du modèle système M, rangée dans ε. Ce sont deux choses sans rapport. Ici, on ne parle que de la **première case** de la chaîne : le modèle M n'intervient pas.

[AJOUT] Dans la loi des entrées f_{X}(x, θ_{f}), il y a **deux erreurs possibles** :

- **L'erreur de famille** (case 2a) : on a choisi le mauvais type de loi, par exemple une loi normale alors que la vraie loi est asymétrique. Avec plus de données, elle **ne diminue pas** : la loi normale reste fausse, elle est seulement mieux ajustée.

- **L'erreur d'estimation** (case 3, paramètres θ_{f}) : la famille est peut-être bonne, mais ses chiffres sont estimés sur trop peu de données. Avec plus de données, elle **diminue**.

Les deux choix se répartissent ces deux erreurs différemment :

- **Paramétrique** : risque d'erreur de famille, mais erreur d'estimation faible. Il n'y a que quelques nombres à estimer (moyenne et écart-type), et 100 mesures suffisent.

- **Non paramétrique** : plus d'erreur de famille, puisqu'on n'impose aucune forme. Mais l'erreur d'estimation est forte quand il y a peu de données, parce qu'il faut estimer toute la courbe (chaque barre de l'histogramme) et non deux nombres. Un autre lot de 100 aubes donnerait un histogramme différent. Le non paramétrique a aussi ses propres choix de modélisation, comme la largeur des barres, qui changent le résultat.

Avec beaucoup de données, le non paramétrique devient meilleur, car il converge vers la vraie loi ; avec peu de données, c'est souvent l'inverse.

[AJOUT] **Le piège qui compte le plus en ingénierie : les queues de distribution.** Les **queues** sont les valeurs extrêmes et rares, aux bords de la loi. Pour le TBC, ce qui fait casser l'aube, ce sont les épaisseurs anormalement faibles. Supposons que l'épaisseur critique soit plus faible que la plus mince des 100 aubes mesurées : l'histogramme n'a aucune donnée dans cette zone et dira que la probabilité de défaillance est **nulle**, ce qui est faux. Un modèle paramétrique prolonge la courbe au-delà des données et donne une probabilité faible mais non nulle, juste seulement si la famille choisie est la bonne.

[AJOUT] Une précision : en non paramétrique, la frontière entre (2a) et (3) devient floue, puisqu'il n'y a plus de petits paramètres θ_{f} bien identifiés ; c'est toute la courbe qui est estimée. Le cours ne fait d'ailleurs pas cette distinction : il range dans (2a) à la fois la forme supposée et l'ajustement imparfait.

[AJOUT] **En une phrase :** le choix paramétrique / non paramétrique décide comment se répartit l'erreur de **représentation** des entrées, entre erreur de famille et erreur d'estimation. Il ne touche ni à la variabilité réelle de X, ni au modèle M. Ce qui réduit vraiment l'incertitude (2a), c'est ce que dit le cours : **collecter plus de données**.

[COURS] **(2b) Dans le modèle du système.** Trois défauts typiques :

- **des simplifications importantes** : une partie de la physique ou des mécanismes en jeu n'est pas modélisée, soit volontairement, soit parce qu'elle est mal comprise ;

- **des facteurs ignorés** : par exemple, d'autres variables de base jouent un rôle mais le modèle ne les prend pas en compte (là encore, volontairement ou par méconnaissance) ;

- **la sous-résolution** : les méthodes numériques utilisées pour résoudre le modèle introduisent des erreurs d'approximation.

Pour en tenir compte mathématiquement, on regroupe toutes ces erreurs dans une seule variable **ε** et on réécrit la grandeur dérivée comme le résultat du modèle approché, noté M̂ (« M chapeau »), plus ce terme d'erreur :

$$ y = M̂(x, θ_{M}) + ε

En général, on peut réduire ε en améliorant le modèle : l'incertitude sur ε est donc **au moins en partie épistémique**. Mais pas forcément entièrement : certaines composantes ne peuvent pas être réduites, soit parce qu'on ne peut pas observer certaines parties du système, soit parce que le phénomène modélisé est intrinsèquement **stochastique** (c'est-à-dire gouverné par le hasard).

[EXPLICATION] **Sous-résolution, concrètement** : pour résoudre un modèle sur ordinateur, on découpe l'espace et le temps en petits morceaux (un **maillage**, des pas de temps). C'est la **discrétisation**. Si les morceaux sont trop gros, le calcul est approximatif. Affiner le maillage réduit cette erreur : c'est la part la plus clairement épistémique de ε.

[COURS] Dans l'exemple, il y a de l'incertitude de forme dans les deux modèles. Pour (2a), la PDF de l'épaisseur est estimée à partir d'un nombre limité de mesures. Pour (2b), le modèle thermomécanique peut négliger ou approcher certains facteurs : par exemple, il ne représente pas tout l'**écoulement de l'air autour de l'aube**, qui serait nécessaire pour décrire complètement l'évacuation de la chaleur. Cette erreur va dans ε. Les deux incertitudes sont **épistémiques** : on peut mesurer plus d'aubes pour mieux estimer la loi, et améliorer la modélisation de l'écoulement.


[[sim:uqparam]]

### Source 3 — les paramètres

[COURS] Les deux modèles ont généralement des paramètres à déterminer. On les estime en **ajustant le modèle à des données observées** :

- **θ**_{f} (modèle des entrées) se détermine à partir d'**observations de X**, ce qui est possible puisque les variables de base sont directement observables.

- **θ**_{M} (modèle du système) se détermine à partir de **paires (x, y)**, ou de variables étroitement liées : pour une valeur donnée de x, on dispose d'une observation correspondante de y. Cela demande en général une **expérience ou une mesure** sur le système étudié ou sur une **partie** de ce système. Le texte du cours ajoute : jamais des y calculés par le modèle lui-même, sinon on calibrerait le modèle sur lui-même.

[EXPLICATION] **Calibrer** = ajuster les paramètres pour que le modèle colle aux observations.

[COURS] Trois façons d'estimer les paramètres :

1. **Le jugement d'un expert** du domaine, qui dit quelles valeurs prendre. Simple, mais subjectif et potentiellement biaisé.

2. **L'optimisation** : on cherche les paramètres qui minimisent une mesure de l'erreur du modèle par rapport aux observations (une **fonction objectif**). Robuste et très utilisée, mais elle donne une **seule valeur** par paramètre, sans dire à quel point on en est sûr.

3. **L'inférence bayésienne** : la méthode préférée du cours, parce qu'elle permet d'évaluer **directement l'incertitude sur les paramètres** à partir d'un jeu de données (elle traite les paramètres comme des variables aléatoires). Détaillée plus tard.

L'incertitude sur les paramètres est généralement **épistémique** : plus on collecte de données, plus on devient confiant dans les estimations. En pratique, cela crée un **compromis** : il faut mettre en balance le coût de la collecte de données et le niveau d'incertitude qu'on accepte sur les paramètres.

[AJOUT] Fonction objectif la plus courante : les **moindres carrés**, c'est-à-dire la somme des carrés des écarts entre les y observés et les y prédits par le modèle.

[COURS] Dans l'exemple, il faut estimer à la fois θ_{T} (loi de l'épaisseur) et θ_{M} (modèle thermomécanique).

- Si l'épaisseur suit une loi normale, θ_{T} = moyenne et écart-type, estimés simplement à partir de nombreuses mesures d'épaisseur prises au hasard.

- θ_{M} est plus difficile. Par exemple, un paramètre du modèle est la **conductivité thermique** du TBC. On peut l'estimer par des expériences répétées qui mesurent la chaleur transmise à travers le TBC dans des conditions connues.

[EXPLICATION] La **conductivité thermique** mesure la facilité avec laquelle un matériau laisse passer la chaleur ; pour une barrière thermique, on la veut faible. L'expérience décrite est exactement une collecte de **paires (x, y)** sur une **partie du système** : les conditions imposées jouent le rôle de x, la chaleur mesurée celui de y, et on teste le TBC seul plutôt que le moteur entier.


[[sim:uqcalib]]

### Les trois sources se chevauchent-elles ? Non, elles s'emboîtent

[AJOUT] Quand X est aléatoire, on a l'impression que les trois sources se recouvrent : la variabilité de X (1), la loi qui la décrit (2a) et les paramètres de cette loi (3). Ce n'est pas un chevauchement, au sens où la même incertitude serait comptée deux fois. C'est un **emboîtement** : chaque source décrit l'incertitude de la précédente. Le cours ne le dit pas explicitement ; c'est ma lecture du cadre.

[[img:docs/uq/fig03.png]]

- **Niveau 1 — la valeur de X varie** (source 1) : chaque aube a une épaisseur différente. C'est l'aléatoire.

- **Niveau 2 — la loi qui décrit cette variation** : est-ce la bonne famille de loi ? C'est (2a).

- **Niveau 3 — les chiffres de cette loi** : moyenne, écart-type, estimés sur des données. C'est (3), les paramètres θ_{f}.

[EXPLICATION] On ne compte donc pas trois fois la même chose : une incertitude, puis une incertitude sur la façon de la décrire, puis une incertitude sur les chiffres de cette description. C'est l'« incertitude mixte » de la partie 1 (une variable aléatoire dont on connaît mal les probabilités), et la même structure que le bayésien hiérarchique de la partie 4.

[AJOUT] **Pourquoi les séparer quand même ?** Parce que chaque niveau a une nature et un remède différents :

- **Niveau 1** : aléatoire, aucun remède. Même avec des données infinies, les aubes continuent de varier.

- **Niveau 2** : épistémique. On le réduit en **choisissant une meilleure famille**, et plus de données permettent de distinguer les familles entre elles.

- **Niveau 3** : épistémique. On le réduit en **précisant les chiffres**, car plus de données donnent une estimation plus serrée.

[COURS] **Et quand X est épistémique ?** L'emboîtement existe aussi : pour une aube précise pas encore mesurée, le cours dit qu'il faut quand même une loi f_{T}, qui a elle aussi une famille et des paramètres.

[AJOUT] La vraie différence est ailleurs : **dans le cas épistémique, une mesure fait tout disparaître d'un coup**. On mesure l'aube, on connaît son épaisseur, et la loi, sa famille et ses paramètres n'ont plus d'objet. Dans le cas aléatoire, les données réduisent les niveaux 2 et 3, mais jamais le niveau 1.

### Récapitulatif sur l'exemple du cours

[EXPLICATION] Voici la chaîne générale, remplie avec le TBC. Pour connaître l'incertitude sur la température et la contrainte dans l'aube, il faut propager tout ce qui est en orange :

[[img:docs/uq/fig04.png]]

[COURS] Le cours conclut que le processus de modélisation est désormais formalisé, et qu'on voit toutes les façons dont les incertitudes aléatoires et épistémiques y entrent.

### Alors, aléatoire ou épistémique : est-ce que ça compte ?

[COURS] On a passé toute la leçon à apprendre à distinguer les deux types. Question légitime : **est-ce vraiment important** ? Certains vont plus loin et soutiennent que l'incertitude aléatoire **n'existe pas** : toute incertitude viendrait d'un manque de connaissance, donc serait épistémique.

Le cours admet que c'est **en partie vrai**. Sauf pour les systèmes quantiques, on pourrait peut-être, en principe, tout découvrir d'un système physique. Mais c'est **faux pour le comportement humain ou animal**. L'argument ne vaut donc que pour les systèmes physiques ou d'ingénierie, gouvernés par les lois de la nature.

Et même si on l'accepte, distinguer les deux types reste **utile**, pour quatre raisons :

1. **Savoir ce qu'on peut réellement réduire.** Si on ne peut pas réduire une incertitude en pratique, il est utile de la modéliser comme aléatoire. C'est là qu'intervient le **choix du modélisateur** : on est libre de décider ce qu'on traite comme aléatoire et ce qu'on espère réduire.

2. **Orienter la collecte de données.** Les moyens pour collecter des données sont souvent limités : on veut les concentrer sur ce qui réduit l'incertitude des grandeurs qui servent à décider.

3. **Voir les limites des modèles** : où on peut les améliorer, et où on ne peut pas. Si une partie du modèle est trop complexe pour être modélisée en détail, il peut être très utile de la traiter comme aléatoire, c'est-à-dire variant au hasard.

4. **Choisir la bonne stratégie de calcul.** Comme on le verra à la leçon suivante, il peut être utile de traiter séparément les incertitudes aléatoires et épistémiques, avec des outils mathématiques différents. Les distinguer permet de choisir le bon outil pour chaque source.

[EXPLICATION] En ingénierie, « aléatoire » veut donc souvent dire : « on choisit de ne pas chercher à réduire cette incertitude, et on la décrit par des probabilités ». C'est cohérent avec l'exemple de pile ou face de la partie 1 : prévisible en théorie, traité comme aléatoire en pratique.

:::box
**Ce qu'il faut retenir**

- Cadre : y = M(x, θ_{M}). M = boîte noire ; x = variables de base, directement observables et non dérivées ; θ_{M} = paramètres internes à estimer ; y = QoI, sortie directe ou calculée à partir de la sortie.

- Entrées incertaines → modèle de probabilité f_{X}(x, θ_{f}) → **deux modèles en série**. Tâche principale : la **propagation** (incertitude sur X → incertitude sur Y).

- (1) Variables de base : aléatoires dans l'abstrait (futur, population), épistémiques pour une réalisation précise ou si elles viennent d'une expérience améliorable.

- (2) Forme : (2a) loi approchée, épistémique ; (2b) modèle approché, y = M̂ + ε, au moins en partie épistémique (part irréductible si non observable ou stochastique).

[EXPLICATION] Le choix du modèle de probabilité ne réduit jamais la variabilité aléatoire de X, mais la représente plus ou moins bien. Deux erreurs possibles sur la loi des entrées : erreur de **famille** (2a, ne baisse pas avec les données) et erreur d'**estimation** (3, baisse avec les données). Paramétrique : risque de famille, estimation précise ; non paramétrique : pas de risque de famille, mais estimation instable avec peu de données et aveugle dans les queues.

- (3) Paramètres : θ_{f} à partir d'observations de X, θ_{M} à partir de paires (x, y) ; expert / optimisation / bayésien (préféré) ; épistémique ; compromis coût / incertitude.

[AJOUT] Les trois sources ne se chevauchent pas, elles **s'emboîtent** : la variabilité de X (1) est décrite par une loi (2a) dont les chiffres sont estimés (3). Niveau 1 : aucun remède ; niveau 2 : meilleure famille ; niveau 3 : chiffres plus précis. Si X est épistémique, une mesure fait tout disparaître ; s'il est aléatoire, les données ne réduisent que 2 et 3.

- La distinction est en partie un choix, mais elle sert à décider quoi réduire, où mesurer, quoi améliorer dans le modèle, et avec quels outils calculer.
:::

:::box
**À quoi ça sert en exo**

[AJOUT] Face à un système, refais le tour de la chaîne dans l'ordre, comme pour le TBC : quelles sont les entrées et dans quelle situation est-on (conception ou objet précis) (1) ? Quelle loi leur donne-t-on, sur combien de données (2a), et d'où viennent ses paramètres (3) ? Que néglige le modèle du système (2b) ? D'où viennent ses paramètres, quelle expérience permettrait de les estimer (3) ? Pour chaque case, donne la nature de l'incertitude et justifie-la par le contexte.
:::

:::metier
- **Le cadre y = M(x, θ) est ton quotidien.** M : un code de simulation thermique dynamique (ou un modèle Abaqus). x : météo, propriétés des matériaux, occupation. θ_{M} : coefficients d'échange, infiltrations, à calibrer. y (QoI) : besoin de chauffage annuel, température maximale d'été, confort.
- **Les trois sources dans un audit énergétique.** (1) La variabilité de la météo et des usages ; (2a) la loi qu'on donne à la conductivité d'un isolant vieilli ; (2b) le modèle simplifié (zones regroupées, ponts thermiques négligés) qui donne le terme ε ; (3) les paramètres calibrés sur quelques mois de factures. Un rapport d'ingénieur UQ dit lequel domine.
:::

## 4 Quels outils mathématiques pour chaque type ?

*Module 1.3 — Mathematical Tools for Aleatory and Epistemic Uncertainty (texte + 4 vidéos)*

[COURS] La partie 3 s'est terminée sur une promesse : distinguer aléatoire et épistémique sert à **choisir les bons outils mathématiques**. Le module 1.3 tient cette promesse. L'outil central de l'UQ est la **théorie des probabilités** (détaillée au module suivant). Mais avant la théorie, il faut répondre à une question qui a l'air simple : **que veut dire « cet événement a telle probabilité » ?** La réponse n'est pas évidente, et elle a varié au cours de l'histoire.

### Point de départ : l'interprétation classique

[EXPLICATION] L'interprétation classique repose sur une idée très simple : **compter**.

**L'idée de départ**

[EXPLICATION] Prends un dé. Il a 6 faces, et rien ne distingue une face d'une autre : même forme, même poids, même taille. Tu n'as donc aucune raison de penser qu'une face sortira plus souvent qu'une autre. Chaque face a la même chance : 1 sur 6.

Pour la probabilité d'un événement, il suffit alors de compter :

**P(événement) = nombre d'issues qui réalisent l'événement / nombre total d'issues**

[COURS] « Obtenir un nombre pair » est réalisé par 3 issues (2, 4, 6) sur 6, donc la probabilité vaut 3/6 = 0,5. C'est l'exemple du cours.

**Le principe d'indifférence : pourquoi on a le droit de compter**

[COURS] Ce calcul ne marche que parce qu'on a supposé toutes les faces également probables. C'est ce que dit le **principe d'indifférence** : si rien ne permet de préférer une issue à une autre, on les traite comme également possibles. Le dé est « indifférent » à la face qui sort, alors on donne le même poids à chacune.

:::box
**SYMÉTRIE ET PRINCIPE D'INDIFFÉRENCE**

$$ La symétrie nous dit que tout est identique.

$$ Comme tout est identique, le principe d'indifférence a du sens.

:::

:::box
**Version précise de la même idée**

**La symétrie nous dit que nous sommes dans une situation où rien, parmi les facteurs qui influencent l'issue, ne favorise une issue plutôt qu'une autre. Le principe d'indifférence nous dit alors que, puisque rien ne privilégie une issue, on doit attribuer la même chance à toutes.**
:::

[EXPLICATION] La symétrie donne la **raison** (un fait sur l'objet), le principe d'indifférence en tire la **conséquence** (une règle de raisonnement). Trois précisions :

- **« Identique » veut dire identique pour ce qui influence le résultat.** Les faces portent des chiffres différents, mais ces chiffres ne jouent aucun rôle dans la façon dont le dé retombe : ce qui compte, c'est que la forme, le poids et la répartition de la matière soient les mêmes.

- **Identique entre les issues, pas d'un lancer à l'autre.** La force, l'angle, la hauteur changent à chaque lancer, et c'est justement ce qui rend le résultat aléatoire. Ce qui est identique, c'est la place de chaque **issue** : rien dans l'objet ni dans le dispositif ne favorise une face plutôt qu'une autre.

- **« Attribuer » la même chance, pas « avoir » la même chance.** Le principe d'indifférence ne dit pas que les issues *ont* la même chance (ça, c'est un fait sur le monde, le rôle de la symétrie). Il dit qu'on doit leur *attribuer* la même chance, faute de raison de faire autrement. Avec symétrie, les deux coïncident ; par simple ignorance, on attribue sans savoir si les issues l'ont vraiment : c'est l'écart que pointe Fisher.

- **Le sens ne va que dans un sens.** Symétrie ⇒ l'indifférence est justifiée : on *sait* que les issues se valent. Mais on peut appliquer le principe **sans** symétrie, par simple ignorance (un dé inconnu) : on *suppose* alors qu'elles se valent. C'est ce que critique Fisher plus loin.

**Le piège : il faut compter les bonnes issues**

[AJOUT] Le cours dit qu'on « ramène toutes les issues à des issues également probables ». Cette phrase est importante. Voici un exemple pour la comprendre (c'est un ajout de ma part).

On lance deux dés et on fait la somme. Les sommes possibles vont de 2 à 12, soit 11 valeurs. Est-ce que P(somme = 7) = 1/11 ? **Non**, car ces 11 sommes ne sont pas également probables :

- une somme de 2 ne s'obtient que d'une façon (1 + 1) ;

- une somme de 7 s'obtient de six façons (1+6, 2+5, 3+4, 4+3, 5+2, 6+1).

Les issues vraiment équivalentes sont les **couples** (dé 1, dé 2) : il y en a 6 × 6 = 36. On compte donc :

$$ P(somme = 7) = 6/36 = 1/6

L'interprétation classique impose ainsi de trouver un découpage du problème en issues qui ont toutes la même chance. Sans un tel découpage, on ne peut rien compter.

**Pourquoi c'est limité : il faut de la symétrie**

[EXPLICATION] On ne trouve ce découpage que si le problème a une **symétrie** naturelle, comme les faces identiques d'un dé, les deux côtés d'une pièce ou les cartes d'un jeu bien mélangé. Dès qu'elle disparaît, la méthode ne dit plus rien :

- **Un dé pipé.** Les faces ne sont plus équivalentes. Compter 1 face sur 6 donne 1/6, ce qui est faux, et le comptage ne peut pas te donner la bonne valeur.

- **« Va-t-il pleuvoir demain ? »** Il y a deux issues, pluie ou pas pluie. Si on compte, on obtient 1/2, ce qui est absurde : à Casablanca en juillet, ce n'est pas une chance sur deux. Les deux issues ne se valent pas, et aucune symétrie ne permet d'en construire qui se valent.

- **Une pièce fabriquée, comme l'épaisseur du TBC.** L'épaisseur peut prendre une infinité de valeurs, sans qu'aucune symétrie dise lesquelles sont plus fréquentes. Il n'y a rien à compter.

**Ce que ça amène dans la suite du cours**

[EXPLICATION] Comme la méthode classique échoue dès qu'il n'y a pas de symétrie, il a fallu définir la probabilité autrement. Deux réponses sont apparues, et c'est la suite de la partie 4 :

- **les fréquentistes** : « si on ne peut pas compter, on **observe** ». On lance le dé pipé des milliers de fois, et la proportion de « 1 » donne la probabilité ;

- **les bayésiens** : « on part de ce qu'on **croit**, et on corrige avec les données ».

Le principe d'indifférence ne disparaît pas pour autant : chez les bayésiens, il sert souvent de croyance de départ (le prior). C'est justement ce que critique Fisher, plus loin dans la partie 4. Dire « je ne sais rien, donc chaque issue a la même chance » n'est pas la même chose que « je **sais** que chaque issue a la même chance ».

[COURS] Repères du cours : cette interprétation vient des travaux de Jacob Bernoulli et Pierre-Simon Laplace ; très critiquée, elle a été remplacée par les interprétations fréquentiste et bayésienne, dont le désaccord n'est toujours pas tranché.

:::box
**Ce qu'il faut retenir**

L'interprétation classique calcule une probabilité en comptant des issues également probables, ce qui suppose une symétrie, et c'est précisément pour les cas sans symétrie qu'on a inventé les interprétations fréquentiste et bayésienne.
:::


[[sim:uqclassique]]

### Première réponse : la probabilité fréquentiste

[COURS] Pour les fréquentistes, la probabilité d'un événement est **la limite de sa fréquence relative** quand on répète l'expérience un très grand nombre de fois (en théorie, une infinité de fois).

$$ P(A) = lim_{n→∞} n_{a} / n

où n_{a} est le nombre de fois où l'événement A s'est produit et n le nombre total d'expériences. Trois conséquences :

- la probabilité n'est définie **objectivement** qu'à travers une expérience bien définie, répétée un très grand nombre de fois ;

- la subjectivité, les croyances et les opinions **ne jouent aucun rôle** ;

- les probabilités sont **déterministes** : chacune a une vraie valeur, qu'on ne peut découvrir qu'en répétant des expériences objectives.

[AJOUT] Voici ce que signifie cette limite, sur deux séries simulées de 1 000 lancers d'un dé équilibré : la fréquence des « 1 » oscille au début, puis se rapproche de 1/6.

*n*_{a} */ n*

[[img:docs/uq/fig05.png]]

[[sim:freq]]

[COURS] Les critiques, d'après le cours :

- une **infinité d'expériences est impossible** ;

- avec un nombre fini d'expériences, les probabilités obtenues sont **incohérentes** (elles changent d'une série à l'autre) ;

- comme la subjectivité est interdite, on ne peut pas représenter un **manque de connaissance** : l'approche n'est **pas adaptée à l'incertitude épistémique** ;

- elle ne sait pas naturellement exprimer l'**incertitude sur une probabilité estimée** : sans ce très grand nombre d'expériences, impossible de dire à quel point une estimation est fiable.

[AJOUT] Sur la courbe, après 100 lancers, les deux séries ne donnent pas la même fréquence, et aucune ne vaut exactement 1/6 : c'est ce que le cours appelle « incohérentes ».

**Ce qu'il faut retenir sur l'arrêt des essais**

[AJOUT] Oui, c'est exactement ça. On ne connaît jamais la vraie valeur, qui est une limite, et on s'arrête quand l'estimation se stabilise assez pour l'usage qu'on en fait. Juste une nuance : pour un événement rare, l'estimation peut rester bien stable à zéro, simplement parce qu'on n'a pas encore fait assez d'essais pour le voir. La stabilité ne suffit donc pas toujours, et il faut aussi que le nombre d'essais soit grand par rapport à la rareté de l'événement.

**Événements rares : jusqu'où faut-il aller ? (hors cours)**

[AJOUT] *Ce passage ne fait pas partie du cours initial : c'est un ajout.* Pour un événement rare, il faut en pratique observer l'événement plusieurs fois, disons une dizaine, avant de faire confiance à l'estimation. Si sa probabilité est d'environ 1 sur 10 000, il faut donc à peu près 100 000 essais. Mais tant que tu restes à zéro, tu ne sais pas si l'événement est impossible ou simplement très rare. Tu ne sais donc pas non plus jusqu'où aller, puisqu'il faudrait connaître la probabilité pour savoir combien d'essais faire.

C'est pour ça qu'en ingénierie, on ne se contente pas de compter. Soit on ajuste une loi de probabilité pour prolonger les données au-delà de ce qu'on a observé, soit on passe au bayésien, soit on donne seulement une borne, avec la règle de trois.


[[sim:uqrare]]

### Deuxième réponse : la probabilité bayésienne

[COURS] Pour les bayésiens (du nom de Thomas **Bayes**), une probabilité exprime **notre croyance actuelle** dans les chances qu'un événement se produise, **compte tenu de l'état actuel de nos connaissances**. Les probabilités peuvent donc être **subjectives** : elles reflètent une croyance ou une opinion.

La démarche se fait en deux temps :

1. on commence par fixer nos croyances existantes, appelées croyances **a priori** (*prior*). Le principe d'indifférence fournit un prior possible ;

2. on intègre ensuite les **données**, qui viennent confirmer ou infirmer ces croyances.

Conséquence majeure : les probabilités ne sont **plus forcément déterministes**. La probabilité d'un événement est elle-même incertaine, et on peut décrire cette incertitude avec… des probabilités. C'est exactement ce qui manquait à l'approche fréquentiste.

### L'exemple du cours : ce dé est-il équilibré ?

[COURS] On lance un dé 100 fois et on obtient **20 fois le « 1 »**.

- **Le fréquentiste** calcule P(1) = 20/100 = 1/5. Mais alors, le dé est-il équilibré ? Le cours laisse la question sans réponse.

- **Le bayésien** part d'un prior : P(équilibré) = 0,5 et P(pipé) = 0,5. Après les 100 lancers, il met à jour : **P(équilibré) = 0,579** et **P(pipé) = 0,421**. Il obtient une réponse nuancée, qui dit à quel point il croit chaque hypothèse.

[EXPLICATION] Pourquoi le fréquentiste reste bloqué : 1/5 n'est qu'une estimation tirée de 100 essais, et (critique vue plus haut) son interprétation n'exprime pas naturellement à quel point cette estimation est fiable. Il ne sait donc pas si l'écart entre 1/5 et 1/6 compte.

[AJOUT] Nuance : en pratique, la statistique fréquentiste a des outils pour ce genre de question (tests d'hypothèse, intervalles de confiance). Le cours simplifie volontairement pour faire ressortir le contraste entre les deux visions.

[AJOUT] D'où viennent ces chiffres ? Le cours ne précise pas ce que veut dire « pipé ». J'ai refait le calcul : on retrouve exactement 0,579 si « pipé » signifie **P(1) = 1/4**. Un dé équilibré donnerait en moyenne 16,7 « 1 » sur 100 lancers, ce dé pipé en donnerait 25. Le résultat observé (20) est un peu plus proche de 16,7 : l'hypothèse « équilibré » explique un peu mieux les données, donc sa probabilité monte (de 0,5 à 0,579). La règle de mise à jour, détaillée au module 5, est :

$$ P(éq. | données) = P(données | éq.)·P(éq.) / [P(données |

$$ éq.)·P(éq.) + P(données | pipé)·P(pipé)]

[AJOUT] Remarque : le fréquentiste trouve 1/5, une valeur qui ne correspond à **aucune** des deux hypothèses. Le bayésien, lui, ne cherche pas une valeur unique : il pèse des hypothèses.


[[sim:uqde]]

### La critique du bayésien : le choix du prior

[COURS] Il existe des versions « objectivistes » et « subjectivistes » du bayésianisme, mais il est le plus souvent vu comme **subjectiviste**. Conséquence : deux personnes rationnelles, avec **les mêmes informations**, peuvent arriver à des probabilités différentes. Pourquoi ? Parce qu'elles sont parties de croyances différentes, c'est-à-dire de **priors différents**.

Le résultat bayésien dépend donc du prior, et y est **très sensible**. Les objectivistes et les fréquentistes estiment que cela ne devrait pas arriver. D'où une question importante, et encore largement ouverte : **comment choisir le prior ?**

[AJOUT] Avec le dé : quelqu'un qui part de P(pipé) = 0,9 (il connaît le vendeur…) n'arrivera pas à 0,421 après les mêmes 100 lancers. Avec beaucoup de données, l'influence du prior finit en général par s'effacer ; avec peu de données, elle domine.

:::box
**Ce qu'il faut retenir**

- **Classique** (Bernoulli, Laplace) : issues favorables / issues possibles, fondée sur le principe d'indifférence ; ne marche que s'il y a symétrie.

- **Fréquentiste** : P(A) = lim n_{a}/n ; objective, déterministe, sans croyance. Limites : infinité d'essais impossible, résultats incohérents en nombre fini, ne représente pas l'ignorance, ne quantifie pas l'incertitude sur une probabilité.

- **Bayésienne** (Bayes) : croyance actuelle selon l'état des connaissances ; prior + données → probabilité mise à jour ; la probabilité est elle-même incertaine. Limite : subjective, très sensible au prior, choix du prior non résolu.
:::


[[sim:uqprior]]

### Traiter l'incertitude aléatoire : pas de débat

[COURS] L'incertitude aléatoire concerne des phénomènes intrinsèquement aléatoires, comme le lancer d'un dé. C'est **exactement ce pour quoi la théorie des probabilités a été créée**. On la traite donc partout avec les probabilités, quelle que soit l'interprétation : on attribue une loi de probabilité aux issues possibles d'une « expérience aléatoire » (et toute issue aléatoire est, par nature, le résultat d'une telle expérience).

Quand on dispose de données, des méthodes statistiques, fréquentistes ou bayésiennes, permettent d'estimer ces lois ou leurs propriétés, comme leurs **moments** (module 2). En fréquentiste, la probabilité est la fréquence observée sur de nombreuses expériences, et les moments s'estiment par les méthodes statistiques usuelles. En bayésien, on part d'un prior pour déduire les probabilités des données (module 5).

[EXPLICATION] **Moments** : des nombres qui résument une loi. Le moment d'ordre 1 est la moyenne ; celui d'ordre 2 mène à la variance, qui mesure la dispersion autour de la moyenne.

[COURS] Alors, l'interprétation compte-t-elle pour l'aléatoire ? **Fondamentalement, non.** Les principes de la théorie des probabilités traitent naturellement l'aléatoire, et les deux familles de méthodes statistiques savent estimer les probabilités associées. La différence se situe seulement dans la **pratique** de l'UQ. On note d'ailleurs que l'aléatoire, fait d'issues aléatoires d'expériences répétées, colle naturellement à l'interprétation **fréquentiste**.

### Traiter l'incertitude épistémique : le vrai débat

**Le problème**

[COURS] L'épistémique est bien plus difficile. Elle porte sur des grandeurs **déterministes mais inconnues** : la vraie valeur existe, on ne la connaît pas. Cette incertitude est-elle probabiliste par nature ? **Non** : la théorie des probabilités traite de phénomènes **aléatoires**, et une grandeur fixe n'a rien d'aléatoire.

D'où deux camps. Pour certains (Ferson et Ginzburg), les probabilités ne sont pas forcément adaptées pour représenter l'ignorance. Pour d'autres, elles le sont si on les lit à la manière **bayésienne**, grâce à leur subjectivité et à leur capacité à mettre à jour les croyances avec les données. Il n'y a **aucun consensus scientifique**, et le débat reste vif. On peut utiliser des méthodes probabilistes ou non probabilistes ; si on choisit les probabilités, il faut faire attention à leur interprétation.

**Comment une valeur fixe peut-elle recevoir une probabilité ?**

[EXPLICATION] C'est le cœur du débat. La clé, c'est qu'en bayésien, la probabilité ne décrit pas l'objet, elle décrit **ce que toi, tu sais** de l'objet.

Fais l'expérience suivante : je lance une pièce, elle tombe, et je pose ma main dessus. Le résultat est maintenant **fixe**, il n'y a plus aucun hasard dans la pièce. Pourtant, si je te demande « pile ou face ? », tu réponds « une chance sur deux ». Ce 50 % ne parle pas de la pièce, qui est déjà soit pile soit face, il parle de ton ignorance. Et si je soulève un peu ma main et que tu vois un bout de pile, ta probabilité passe à presque 100 %, alors que la pièce n'a pas bougé : seule ta connaissance a changé.

L'épaisseur d'une aube précise, c'est exactement la pièce sous la main : la valeur est fixe, mais tu ne la connais pas. La loi de probabilité ne dit pas « l'épaisseur varie au hasard », elle dit « voici où je crois qu'elle se trouve, et avec quelle confiance ». Chaque mesure, c'est comme soulever un peu la main : la loi se resserre autour de la vraie valeur.

Les deux camps se séparent sur ce point. Le premier refuse d'appeler ça une probabilité, car pour lui, probabilité veut dire hasard. Le bayésien l'accepte, car pour lui, probabilité veut dire degré de croyance. Les probabilités imprécises disent : d'accord pour le degré de croyance, mais comme mon ignorance est grande, je n'arrive même pas à fixer une seule loi, alors j'en garde plusieurs.

**Trois approches, de la plus prudente à la plus affirmative**

[EXPLICATION] Le cours présente les grandes approches, sans les formaliser. Elles se rangent sur un axe, selon la quantité d'information qu'elles supposent. On les suit dans cet ordre :

[[img:docs/uq/fig06.png]]

### Approche 1 — Les ensembles et les intervalles

[COURS] C'est l'approche non probabiliste la plus utilisée. Au lieu d'attribuer une loi de probabilité aux variables, aux paramètres et aux sorties, on définit des **ensembles de valeurs plausibles**, sans donner aucune mesure (aucune probabilité) aux éléments de l'ensemble. Une valeur est soit **possible** (dans l'ensemble), soit **impossible** (hors de l'ensemble), et on ne juge jamais si une valeur est plus vraisemblable qu'une autre. Quand on collecte des données, certaines valeurs deviennent impossibles : **les ensembles rétrécissent**, jusqu'à ce qu'on finisse par trouver la vraie valeur.

Avantage : un fondement mathématique rigoureux. Inconvénient : c'est **rigide** pour intégrer ce qu'on sait déjà. Par exemple, si certaines données indiquent qu'une valeur est plus probable que les autres, l'approche n'a aucun moyen naturel d'en tenir compte.

[AJOUT] Exemple : dire « la conductivité thermique du TBC est quelque part entre a et b », sans rien dire de plus. Attention à ne pas confondre avec une loi **uniforme** sur [a, b], qui affirme que toutes les valeurs sont également probables : c'est déjà une information en plus, exactement celle que critique Fisher.


[[sim:uqintervalle]]

### Approche 2 — Les probabilités imprécises

[COURS] Ce sont des généralisations de la théorie des probabilités. Elles cherchent un **compromis** entre l'approche des ensembles, qui n'apporte rigidement aucune information, et l'approche bayésienne, qui en apporte peut-être trop, ou de la mauvaise. L'idée commune est de travailler avec des **ensembles de lois de probabilité** au lieu d'une seule loi, en exploitant la complémentarité entre probabilités et ensembles. Elles généralisent la notion de probabilité de plusieurs façons, par exemple en assouplissant l'exigence qu'une probabilité soit un nombre précis de [0, 1], ou en donnant des probabilités à l'appartenance à un ensemble.

Les théories citées par le cours (non détaillées) : les probabilités imprécises de **Walley** ; les **ensembles flous** et probabilités floues (Zadeh) ; les **probabilités par intervalles** et **p-boxes** ; la théorie de **Dempster-Shafer** (ou théorie de l'évidence) ; la **théorie des possibilités** (Dubois et Prade).

[EXPLICATION] Concrètement, au lieu de dire « P(A) = 0,3 », on dit « P(A) est entre 0,2 et 0,4 ». Une **p-box** (« boîte de probabilité ») applique cette idée à une fonction de répartition entière : au lieu d'une seule courbe F_{X}, on donne une courbe basse et une courbe haute, et la vraie se trouve entre les deux. Plus on a de données, plus la boîte se resserre.

**Comment ça marche concrètement**

[EXPLICATION] On ne teste pas une valeur précise, on pose une question. Pour une grandeur continue comme une épaisseur, la probabilité qu'elle vaille exactement 300 micromètres est nulle, quelle que soit la loi. On pose plutôt une question utile, par exemple « l'épaisseur est-elle inférieure au seuil critique ? », ou « est-elle entre 290 et 310 ? ». Chaque loi de la famille donne sa probabilité pour cette question, c'est-à-dire le degré avec lequel on croit que la réponse est oui.

Au lieu de choisir une seule loi, comme le bayésien, on garde **toute une famille de lois possibles**, parce qu'on ne sait pas laquelle est la bonne. Pour l'épaisseur d'une aube, au lieu de dire « c'est une loi normale de moyenne 300 micromètres », on dit « c'est une loi normale dont la moyenne se situe quelque part entre 290 et 310 micromètres ». Chaque loi donne sa propre probabilité, et on garde seulement **la plus petite et la plus grande**. Si une loi dit 1 % et qu'une autre dit 4 %, le degré de croyance n'est pas un nombre, c'est la fourchette « entre 1 % et 4 % ».

Prendre le minimum et le maximum, c'est seulement une façon de **résumer** le résultat : on garde toute la famille. Ce sont les **nouvelles connaissances** qui éliminent des lois. Une mesure montre par exemple qu'une moyenne de 290 n'est plus crédible, et toutes les lois qui la supposent sortent de la famille. La famille rétrécit, donc la fourchette se resserre, et à la limite il ne reste qu'une loi : on retombe alors sur le bayésien.

En résumé : on pose toujours la même question, la famille de lois se réduit avec les connaissances, et la réponse passe d'une large fourchette à une valeur unique.

[AJOUT] Attention à ne pas confondre avec le **non paramétrique**. En non paramétrique, on refuse de choisir une famille de lois, on laisse les données dessiner la loi, par exemple avec un histogramme, et on obtient au final **une seule** loi. En probabilités imprécises, on garde **un ensemble de lois** jusqu'au bout, parce qu'on manque de connaissances pour trancher, parfois même sans aucune donnée.


[[sim:uqpbox]]

### Approche 3 — Les probabilités bayésiennes

[COURS] Une variable épistémique est traitée comme une **variable aléatoire**, mais ce hasard n'est pas un vrai hasard : c'est une **façon de modéliser l'ignorance**. On sait qu'une vraie valeur existe, et on attribue des probabilités aux différentes valeurs qu'elle pourrait avoir.

1. on commence par attribuer des probabilités à nos croyances sur la vraie valeur (attention : c'est **sensible au biais**, il faut choisir les priors avec prudence) ;

2. à mesure qu'on collecte des données, on met à jour ces probabilités pour refléter le nouvel état de connaissance ;

3. plus la connaissance progresse, plus l'incertitude diminue : on gagne en confiance sur les valeurs confirmées par les données, qui prennent une probabilité plus forte, et l'on converge vers la vraie valeur.

Avantages : on intègre directement ce qu'on sait déjà (le prior), et on le met à jour facilement avec chaque nouvelle donnée.

[COURS] **Les critiques.** Philosophiquement, rien ne justifie de modéliser l'ignorance comme du hasard. Et attribuer une loi de probabilité à une variable épistémique peut revenir à **prétendre savoir quelque chose qu'on ne peut pas justifier**. L'exemple type est le principe d'indifférence : quand on ne sait rien, poser que toutes les issues sont également probables, c'est imposer une croyance arbitraire. Ronald Fisher l'a résumé ainsi :

:::box
**Citation (traduite)**

*« Ne pas connaître les chances d'événements mutuellement exclusifs et savoir que ces chances* *sont égales sont deux états de connaissance tout à fait différents. » — Ronald Fisher*
:::

[EXPLICATION] **Mutuellement exclusifs** : qui ne peuvent pas se produire en même temps (faire « 1 » et « 2 » sur un même lancer). Sens de la citation : face à un dé inconnu, « je ne sais rien » et « je sais qu'il est équilibré » mènent toutes deux, avec le principe d'indifférence, à 1/6 pour chaque face. Le même chiffre cache deux situations complètement différentes : c'est ce que la probabilité unique ne sait pas distinguer.

[COURS] Traiter l'incertitude comme du hasard est d'ailleurs l'hypothèse de base de **toute** approche probabiliste de l'épistémique, bayésienne ou non ; certains probabilistes ont proposé des justifications. Contre l'excès d'influence du prior, on a introduit le **bayésien hiérarchique** : on traite le prior lui-même de façon probabiliste, avec un « pré-prior » (la croyance a priori sur la croyance a priori). On manipule alors des probabilités de probabilités (**méta-probabilités**). On peut empiler autant de niveaux qu'on veut, mais cela devient vite très abstrait, et c'est hors du cadre du cours.

**Le vocabulaire de Bayes sur un exemple**

[EXPLICATION] On cherche l'épaisseur θ du revêtement d'**une aube précise** : elle est fixe mais inconnue, c'est de l'épistémique. Les aubes de la chaîne tournent autour de 300 μm, à 10 μm près. On mesure l'aube et on lit **290 μm**, avec un appareil précis à environ 5 μm.

:::box
**LES CINQ TERMES DE LA FORMULE DE BAYES**

$$ p(θ | données) = p(données | θ) × p(θ) / p(données)

**θ — la valeur cachée** θ est la grandeur inconnue qu'on cherche, la vraie épaisseur. On considère toutes ses valeurs possibles comme des candidats : 280, 290, 300, etc. Ce n'est pas l'endroit où se trouvent les données : les **données**, ce sont ce qu'on a observé, comme la lecture de 290 μm. Elles sont connues, il n'y a rien à chercher de leur côté.

**p(θ) — le prior** Notre degré de croyance **pour chaque candidat** avant la mesure. Ce n'est pas exactement une précision : c'est une courbe qui dit « je crois plutôt à 300, un peu à 290, très peu à 320 ». La **précision** se lit dans sa largeur : une courbe étroite veut dire qu'on est sûr, une courbe large qu'on l'est peu.

**p(données | θ) — la vraisemblance** La probabilité d'observer la mesure qu'on a réellement obtenue **si θ était la vraie valeur**. On la calcule **candidat par candidat** : si la vraie épaisseur était 300, lire 290 serait rare ; si elle était 290, ce serait normal.

**p(données) — l'évidence** La probabilité d'observer la mesure **tous candidats confondus**. On la calcule avec la loi des probabilités totales : pour chaque candidat, on fait « vraisemblance × prior », puis on additionne, p(données) = Σ p(données | θ) p(θ), ou une intégrale pour une grandeur continue. Elle ne dépend pas de θ : c'est le même nombre pour tous les candidats. Son seul rôle est de **normaliser**, c'est-à-dire de diviser pour que le total des croyances du posterior fasse 1. Elle ne change donc ni la forme du posterior, ni le candidat le plus crédible. On l'appelle aussi la **vraisemblance marginale**.

**p(θ | données) — le posterior** Notre degré de croyance pour chaque candidat **après** avoir pris la mesure en compte. Il se resserre autour des valeurs qui étaient à la fois crédibles avant et compatibles avec la mesure. Ici, il est centré sur 292 μm, avec un écart-type de 4,5 μm.

**En une phrase : on a des candidats pour la valeur cachée, le prior dit lesquels on croyait, la vraisemblance dit lesquels expliquent la mesure, et le posterior combine les deux.**
:::

[[sim:bayes]]

[AJOUT] Comme p(données) est le même nombre pour tous les candidats, on écrit souvent simplement **posterior ∝ vraisemblance × prior** (∝ se lit « proportionnel à »). Dans l'exemple du dé, p(données) = P(vingt 1 | équilibré) × 0,5 + P(vingt 1 | pipé) × 0,5. Pour une grandeur continue à plusieurs dimensions, cette intégrale est souvent impossible à calculer : c'est une des raisons des méthodes MCMC (partie 8), qui donnent le posterior sans jamais la calculer.

### Probabilités imprécises ou bayésien : laquelle est la meilleure ?

[AJOUT] Pas forcément l'une plutôt que l'autre, c'est un compromis. Les probabilités imprécises sont plus **honnêtes** : elles n'affirment pas plus que ce qu'on sait et évitent la critique de Fisher. Mais elles sont plus **lourdes** à calculer, puisqu'il faut traiter toute une famille de lois, et le résultat est une fourchette, parfois si large qu'elle n'aide pas à décider.

Le bayésien est plus simple : il donne un seul nombre et se met à jour facilement avec les données, mais il dépend d'un prior parfois arbitraire. C'est pour sa simplicité que le cours le choisit, en reconnaissant que les critiques restent valables.

### Le choix du cours : l'approche bayésienne

[COURS] Dans ce cours, on utilisera en général l'approche bayésienne, **pas parce qu'elle est parfaite**, mais parce que :

- c'est une approche **rationnelle** ;

- elle est **rigoureuse et théoriquement bien développée** ;

- elle permet de traiter **toutes les incertitudes**, aléatoires et épistémiques, avec **les mêmes outils mathématiques**.

Le cours le fait en reconnaissant pleinement que les critiques restent valables. Il encourage à explorer les autres théories, en signalant avec humour que les pages Wikipédia sur ces sujets ont « une forte incertitude épistémique » : utiles pour débuter, à ne pas prendre comme référence.

:::box
**Ce qu'il faut retenir**

- **Aléatoire** → théorie des probabilités, sans débat ; fréquentiste ou bayésien, peu importe sur le fond (l'aléatoire colle naturellement au fréquentiste).

- **Épistémique** → pas de consensus. Une grandeur fixe et inconnue n'est pas aléatoire ; l'épistémique, qui est un degré de croyance, colle à l'interprétation **bayésienne**.

- Trois familles : **bayésien** (ignorance modélisée comme du hasard ; critique : prior injustifié, cf. Fisher ; parade : bayésien hiérarchique), **ensembles / intervalles** (possible ou non, rigoureux mais rigide), **probabilités imprécises** (ensembles de lois, compromis).

- Le cours choisit le **bayésien** : rationnel, rigoureux, et un seul jeu d'outils pour tout.
:::

:::box
**À quoi ça sert en exo**

[AJOUT] Deux questions reviennent : (1) « Quelle interprétation pour cette incertitude ? » → classe-la d'abord (parties 1 à 3) : aléatoire → probabilités, interprétation indifférente ; épistémique → bayésien, ensembles ou probabilités imprécises, à justifier. (2) « Avantage / limite de telle approche ? » → fréquentiste : objectif mais n'exprime pas l'ignorance ; bayésien : met à jour les croyances mais dépend du prior ; ensembles : n'invente rien mais n'utilise pas l'information partielle. Appuie-toi sur l'exemple du dé.
:::

:::metier
- **Le bayésien, outil standard de la calibration.** Calibrer un modèle de bâtiment sur des mesures, c'est exactement l'exemple de l'épaisseur du TBC : un prior sur chaque paramètre (fourchette d'un fabricant, norme), une vraisemblance fondée sur les mesures, un posterior qui sert ensuite à prédire. C'est le cœur des méthodes de calibration bayésienne utilisées en physique du bâtiment.
- **Fréquentiste quand on a beaucoup de répétitions** : la fréquence de dépassement d'un seuil de confort sur des milliers d'heures simulées est une probabilité fréquentiste.
:::

## 5 Le langage des probabilités

*Module 2.1 — Elements of Set Theory & Probability*

### Pourquoi ce détour par les ensembles

[COURS] Jusqu'ici, on a parlé de probabilités sans jamais dire précisément ce qu'est une probabilité au sens mathématique. Ce module pose les briques : un peu de **théorie des ensembles**, puis les **axiomes des probabilités**, et enfin deux résultats très utilisés en UQ, la **loi des probabilités totales** et la **règle de Bayes**.

[EXPLICATION] L'idée de fond est simple : un événement, c'est un **ensemble** de résultats possibles. Combiner des événements (« A ou B », « A et B », « pas A »), c'est donc faire des opérations sur des ensembles. Voilà pourquoi on commence par là.

### Expérience, issue, univers

[COURS] Une **expérience** est n'importe quelle action bien définie qui produit un résultat observable : pas forcément en laboratoire. Lancer un dé, mesurer la vitesse du vent dans un ouragan, compter les patients qui arrivent aux urgences. Chaque résultat possible est une **issue** (*outcome*, notée O). L'ensemble de toutes les issues est l'**univers** (*sample space*, noté Ω, ses éléments notés ω).

Le cours distingue trois sortes d'univers :

- **discret et fini** : un nombre fini d'issues. Pile ou face, Ω = {P, F} ; un dé, Ω = {1, 2, 3, 4, 5, 6} ;

- **discret et infini** : une infinité d'issues qu'on peut **numéroter** (dénombrable). On lance une pièce jusqu'à obtenir pile : P, FP, FFP, FFFP… La liste ne s'arrête jamais, mais on peut compter ses éléments un par un ;

- **continu** : une infinité d'issues qu'on ne peut **pas** numéroter, comme tous les réels de [0, 1]. C'est le cas le plus fréquent dans le cours : une épaisseur, une vitesse, une température.

### Événements et opérations

[COURS] Un **événement** (*event*, noté E) est un ensemble d'issues, c'est-à-dire une partie de Ω. Avec un dé, « obtenir un nombre pair » est l'événement {2, 4, 6}. On les représente par des **diagrammes de Venn** : un rectangle pour Ω, des cercles pour les événements.

- **Union** E_{1} ∪ E_{2} : E_{1} **ou** E_{2} se produit (au moins l'un des deux) ;

- **Intersection** E_{1} ∩ E_{2} : E_{1} **et** E_{2} se produisent tous les deux ;

- **Ensemble vide** ∅ : l'événement qui ne contient aucune issue ;

- **Mutuellement exclusifs** : E_{1} ∩ E_{2} = ∅, ils ne peuvent pas se produire ensemble (pile et face sur un même lancer) ;

- **Complément** E_{1}* : toutes les issues qui ne sont pas dans E_{1}. On a E_{1} ∪ E_{1}* = Ω et E_{1} ∩ E_{1}* = ∅.

[[img:docs/uq/fig07.png]]

[AJOUT] En France, on note plutôt le complément Ē (« E barre ») ou E^{c}. C'est la même chose que le E* du cours. **Les règles de calcul (à connaître, sans plus)**

[COURS] L'union et l'intersection sont **commutatives** (l'ordre ne compte pas) et **associatives** (le regroupement ne compte pas). Elles sont aussi **distributives** l'une par rapport à l'autre :

$$ E_{1} ∪ (E_{2} ∩ E_{3}) = (E_{1} ∪ E_{2}) ∩ (E_{1} ∪ E_{3})

$$ E_{1} ∩ (E_{2} ∪ E_{3}) = (E_{1} ∩ E_{2}) ∪ (E_{1} ∩ E_{3})

[AJOUT] Moyen mnémotechnique : c'est comme a × (b + c) = a×b + a×c, sauf qu'avec les ensembles, ça marche **dans les deux sens**. Pour vérifier, colorie chaque membre sur un diagramme de Venn : on doit obtenir la même zone.

### L'espace probabilisé : le cadre complet

[COURS] Pour faire des probabilités, il faut trois ingrédients, réunis dans le **triplet** (Ω, F, P), appelé **espace probabilisé** :

1. **Ω**, l'univers, déjà vu ;

2. **F**, l'**espace des événements** (ou **tribu**, σ-algèbre) : la liste des événements auxquels on a le droit de donner une probabilité. Elle doit contenir ∅ (et donc Ω), contenir le complément de chacun de ses événements, et contenir l'union de ses événements ;

3. **P**, la **mesure de probabilité** : une fonction qui associe à chaque événement de F un nombre entre 0 et 1, P : F → [0, 1].

[EXPLICATION] Pourquoi ces exigences sur F ? Pour que le calcul ne « sorte » jamais de la liste : si on peut parler de A et de B, on doit pouvoir parler de « pas A » et de « A ou B ». Pour un dé, F est simplement l'ensemble de toutes les parties de Ω, et on n'a pas à s'en soucier. Ce point ne devient délicat qu'avec les univers continus.

### Les trois axiomes

[COURS] P doit respecter trois règles, les **axiomes de Kolmogorov** :

1. **Positivité** : P(E) ≥ 0 pour tout événement E ;

2. **Masse unité** : P(Ω) = 1, il se passe forcément quelque chose ;

3. **Additivité** (σ-additivité) : pour des événements **mutuellement exclusifs**, la probabilité de l'union est la somme des probabilités.

[COURS] Si les événements ne sont pas exclusifs, on retire l'intersection pour ne pas la compter deux fois :

$$ P(E_{1} ∪ E_{2}) = P(E_{1}) + P(E_{2}) − P(E_{1} ∩ E_{2})

[AJOUT] Exemple au dé : « pair » = {2, 4, 6} et « au moins 4 » = {4, 5, 6}. Leur intersection est {4, 6}. Donc P(pair ou au moins 4) = 3/6 + 3/6 − 2/6 = 4/6. Vérification en comptant : {2, 4, 5, 6}, soit bien 4 issues.

**Ce qui en découle**

[COURS] De ces trois axiomes, on déduit quatre propriétés :

- si E_{1} ⊆ E_{2}, alors P(E_{1}) ≤ P(E_{2}) : un événement plus large est au moins aussi probable ;

- 0 ≤ P(E) ≤ 1 ;

- P(∅) = 0 ;

- P(E) = 1 − P(E*).

[AJOUT] La dernière se démontre en une ligne : E et E* sont exclusifs et leur union vaut Ω, donc P(E) + P(E*) = P(Ω) = 1. C'est la plus utile en exo : il est souvent plus simple de calculer « au moins un » par « 1 − aucun ».

### La probabilité conditionnelle

[COURS] Souvent, on sait déjà qu'un événement E_{2} s'est produit, et on veut la probabilité de E_{1} **sachant** cette information :

$$ P(E_{1} | E_{2}) = P(E_{1} ∩ E_{2}) / P(E_{2})

[EXPLICATION] Sur le diagramme de Venn (dernier panneau), savoir que E_{2} s'est produit revient à **réduire l'univers à E**_{2}. On regarde alors quelle part de E_{2} est occupée par E_{1}.

[AJOUT] Exemple : P(6 | pair) = (1/6) / (1/2) = 1/3. Si on sait que le résultat est pair, il ne reste que 2, 4 et 6, dont un seul est un 6.

[COURS] En réarrangeant, on obtient la **règle du produit** : P(E_{1} ∩ E_{2}) = P(E_{1} | E_{2}) P(E_{2}).

**Indépendance : à ne pas confondre avec l'exclusion**

[COURS] E_{1} et E_{2} sont **indépendants** si P(E_{1} | E_{2}) = P(E_{1}) : savoir que E_{2} s'est produit ne change rien aux chances de E_{1}. On a alors P(E_{1} ∩ E_{2}) = P(E_{1}) P(E_{2}). Le cours insiste : indépendant ne veut **pas** dire mutuellement exclusif. Pour des événements exclusifs, P(E_{1} | E_{2}) = 0.

[EXPLICATION] C'est même presque l'inverse. Si pile et face sont exclusifs, savoir qu'on a obtenu pile **t'apprend tout** : face n'a pas eu lieu. Les deux événements sont donc fortement dépendants. Des événements indépendants, au contraire, peuvent très bien se produire ensemble : un 6 sur le premier dé et un 6 sur le second, avec une probabilité de 1/6 × 1/6 = 1/36.


[[sim:uqvenn]]

### Loi des probabilités totales et règle de Bayes

[COURS] **Loi des probabilités totales.** On découpe Ω en morceaux E_{1}, …, E_{n} mutuellement exclusifs qui le recouvrent entièrement. Un événement A se répartit alors sur ces morceaux, et on additionne :

$$ P(A) = Σ P(A | E_{i}) P(E_{i})

[COURS] **Règle de Bayes.** Comme P(A | E_{i}) P(E_{i}) = P(E_{i} | A) P(A), on peut « retourner » le conditionnement :

$$ P(E_{i} | A) = P(A | E_{i}) P(E_{i}) / Σ_{j} P(A | E_{j}) P(E_{j})

Le dénominateur est justement la loi des probabilités totales. Chaque terme a un nom, qui rejoint la lecture bayésienne de la partie 4 :

- **P(E**_{i}**)**, le **prior** : la croyance en E_{i} **avant** d'observer A ;

- **P(A | E**_{i}**)**, la **vraisemblance** (*likelihood*) : la probabilité d'observer A si E_{i} est vrai ;

- **P(E**_{i} **| A)**, le **posterior** : la croyance mise à jour **après** avoir observé A. **Un exemple chiffré**

[AJOUT] Une usine reçoit ses aubes de deux fournisseurs : 60 % du fournisseur 1, dont 1 % sont défectueuses, et 40 % du fournisseur 2, dont 3 % sont défectueuses.

- Probabilités totales : P(défaut) = 0,01 × 0,6 + 0,03 × 0,4 = 0,006 + 0,012 = 0,018, soit 1,8 %.

- Bayes : on tombe sur une aube défectueuse. Probabilité qu'elle vienne du fournisseur 2 ? P(F2 | défaut) = 0,012 / 0,018 ≈ 0,67. Le prior était 0,4, l'observation du défaut l'a fait monter à 0,67.

[AJOUT] Et c'est exactement le calcul du dé de la partie 4 : les deux morceaux sont « équilibré » et « pipé », le prior vaut 0,5 chacun, A est « vingt 1 sur 100 lancers », et la règle de Bayes donne 0,579.

:::box
**Ce qu'il faut retenir**

- Un **événement** est un ensemble d'issues, partie de l'univers **Ω**. Ou = union ∪, et = intersection ∩, contraire = complément E*.

- Trois univers : discret fini, discret infini (dénombrable), continu (le cas courant en UQ).

- **Espace probabilisé** (Ω, F, P) : l'univers, la liste des événements autorisés, et la mesure de probabilité.

- **Trois axiomes** : P ≥ 0, P(Ω) = 1, additivité pour des événements exclusifs. Sinon, P(A ∪ B) = P(A) + P(B) − P(A ∩ B).

- **Conditionnelle** : P(A | B) = P(A ∩ B) / P(B). **Indépendance** : P(A ∩ B) = P(A) P(B), à ne pas confondre avec l'exclusion.

- **Bayes** : posterior = vraisemblance × prior / probabilité totale.
:::

:::box
**À quoi ça sert en exo**

[AJOUT] Le cours annonce des exercices d'**illustration par diagrammes de Venn** : colorie chaque membre d'une égalité et vérifie que les zones coïncident. Pour un calcul, suis le réflexe : (1) écris les événements comme des ensembles ; (2) exclusifs ou non ? ; (3) « au moins un » → passe par le complément ; (4) « sachant que » → conditionnelle ; (5) on observe un effet et on cherche la cause → Bayes, avec la loi des probabilités totales au dénominateur.
:::

:::metier
- **Probabilités conditionnelles et décision.** « Probabilité de surchauffe sachant une vague de chaleur » ou « probabilité de défaut sachant qu'un capteur alerte » : c'est P(A | B), et la formule des probabilités totales sert à combiner des scénarios météo pondérés.
- **Bayes pour le diagnostic** : remonter d'un symptôme mesuré (surconsommation) à sa cause probable (fuite, consigne, isolation) est un calcul de posterior.
:::

## 6 Les variables aléatoires

*Module 2.2 — Random Variables*

### Passer des événements aux nombres

[COURS] Avec le module précédent, on sait parler d'événements. Mais en ingénierie, on veut **calculer** : une moyenne, une dispersion, une probabilité de dépasser un seuil. Pour cela, on associe un nombre réel à chaque issue. C'est le rôle de la **variable aléatoire**.

Une variable aléatoire X est une **fonction** qui associe un réel à chaque issue ω de l'univers Ω, de façon qu'on puisse toujours calculer P(X ≤ x). Convention : la **majuscule** X désigne la variable aléatoire, la **minuscule** x une valeur numérique précise. On écrit X plutôt que X(ω), la dépendance à ω étant sous-entendue.

[AJOUT] Le nom est trompeur : une variable aléatoire n'est ni une variable, ni aléatoire en elle-même. C'est une règle fixe qui transforme une issue en nombre. Le hasard vient de l'issue, pas de la règle.

**Discrète ou continue**

[COURS] On regroupe les univers discrets finis et infinis, ce qui donne deux types :

- **discrète** : des valeurs isolées, chacune avec sa probabilité. Exemple : on teste deux cylindres de béton, chacun casse (C) ou résiste (R). X = nombre de cylindres cassés : X(RR) = 0, X(RC) = X(CR) = 1, X(CC) = 2 ;

- **continue** : des valeurs dans un intervalle, et les probabilités portent sur des plages de valeurs. Exemple : Y = résistance d'un cylindre, qui prend ses valeurs dans ]0, ∞[.

### Décrire une loi : PMF, CDF et PDF

**Cas discret**

[COURS] On donne la probabilité de chaque valeur avec la **fonction de masse** (*PMF*) : f_{X}(x_{i}) = P(X = x_{i}). Elle est positive et la somme de toutes les valeurs vaut 1. On en déduit la **fonction de répartition** (*CDF*) :

$$ F_{X}(x) = P(X ≤ x) = Σ_{x}_{i}_{≤ x} P(X = x_{i})

Exemple du cours : chaque cylindre casse avec une probabilité 0,2, indépendamment. Alors P(RR) = 0,8 × 0,8 = 0,64, P(RC) = P(CR) = 0,16 et P(CC) = 0,04. D'où P(X ≤ 1) = 0,64 + 0,16 + 0,16 = 0,96. La CDF est un **escalier** : 0 avant 0, puis 0,64, puis 0,96, puis 1 à partir de 2.

**Cas continu**

[COURS] La CDF garde la même définition F_{X}(x) = P(X ≤ x), mais devient une fonction continue. Elle est croissante, vaut 0 en −∞ et 1 en +∞, et P(a < X ≤ b) = F_{X}(b) − F_{X}(a). La **densité de probabilité** (*PDF*) est sa dérivée :

$$ f_{X}(x) = dF_{X}/dx   ⟺   F_{X}(x) = ∫_{−∞}^{x} f_{X}(ξ) dξ

La densité est positive, son intégrale totale vaut 1, et P(a < X ≤ b) = ∫_{a}^{b} f_{X}(ξ) dξ : une probabilité est une **aire sous la densité**.

[[img:docs/uq/fig08.png]]

**Quatre remarques importantes**

[COURS] F_{X} et f_{X} sont toujours positives.

2. F_{X} reste entre 0 et 1, mais **la densité peut dépasser 1** : ce n'est pas une probabilité.

3. Pour une variable continue, **P(X = x) = 0** pour toute valeur x. La densité n'a donc pas le même sens que la fonction de masse.

4. P(X > x) = 1 − F_{X}(x), car {X > x} et {X ≤ x} sont complémentaires.

[AJOUT] Pour les remarques 2 et 3, pense à une barre de métal. Sa masse totale est finie, mais un **point** de la barre a une masse nulle : seul un morceau de longueur non nulle a une masse. La masse **linéique** (en kg/m) peut pourtant être très grande en un point. La densité de probabilité, c'est pareil : c'est une probabilité **par unité de x**, pas une probabilité. Si X est une épaisseur en millimètres concentrée sur 0,1 mm, la densité monte jusqu'à environ 10 par millimètre.


[[sim:uqcdf]]

### Résumer une loi : les moments

[COURS] Une loi complète, c'est beaucoup d'information. Les **moments** la résument par quelques nombres. Ils ne la définissent pas entièrement en général, mais ils en décrivent les traits principaux. Tout repose sur l'**espérance** :

$$ E[X] = ∫ x f_{X}(x) dx

L'espérance est **linéaire** : E[c] = c, E[a + bX] = a + b E[X], et E[g_{1}(X) + g_{2}(X)] = E[g_{1}(X)] + E[g_{2}(X)]. En discret, on remplace l'intégrale par une somme. **Moments par rapport à l'origine : E[Xn]**

[COURS] **Moyenne** μ_{X} = E[X], le moment d'ordre 1. C'est le **centre de gravité** de la densité.

- **Moyenne quadratique** E[X²], le moment d'ordre 2, équivalent au **moment d'inertie** de la densité par rapport à l'origine. **Moments centrés : E[(X − μX)n]**

[COURS] On mesure cette fois les écarts à la moyenne. Le moment centré d'ordre 1 vaut toujours 0.

- **Variance** Var(X) = σ_{X}² = E[(X − μ_{X})²] : la dispersion autour de la moyenne, ou moment d'inertie par rapport à la moyenne. Formule pratique : **Var(X) = E[X²] − E[X]²**.

- **Écart-type** σ_{X} = √Var(X) : la même dispersion, mais dans l'**unité de X**.

- **Coefficient de variation** (COV) ν_{X} = σ_{X} / μ_{X} : la dispersion **sans unité**, en proportion de la moyenne.

- **Asymétrie** (*skewness*) γ_{1} = E[(X − μ)³] / σ³ : mesure la symétrie. Positive : la queue longue est à droite ; négative : à gauche ; nulle : loi symétrique.

- **Kurtosis** = E[(X − μ)⁴] / σ⁴ : mesure le poids des **queues**, donc la fréquence des valeurs extrêmes. Elle vaut 3 pour une loi normale, d'où l'**excès de kurtosis** γ_{2} = kurtosis − 3, qui mesure l'écart à la gaussienne.

[[img:docs/uq/fig09.png]]

[EXPLICATION] Piège du vocabulaire : avec une asymétrie positive, la courbe **semble pencher à gauche**, car son pic est à gauche, mais c'est la **queue** qui donne le sens. Le cours propose un moyen mnémotechnique : *negative skew skis left*, l'asymétrie négative « skie » vers la gauche.

[AJOUT] Correction : le cours écrit « γ_{2} < 3 : platykurtique » et « γ_{2} > 3 : leptokurtique ». Avec l'excès de kurtosis, le seuil est **0**, pas 3 : γ_{2} < 0 signifie des queues plus légères que la normale (platykurtique), γ_{2} > 0 des queues plus lourdes (leptokurtique). Le seuil 3 vaut pour la kurtosis elle-même.

[AJOUT] Pourquoi le COV est utile : pour la résistance d'un béton de moyenne 30 MPa (mégapascals, unité de contrainte) et d'écart-type 4,5 MPa, ν = 0,15. On peut comparer ce 15 % à la dispersion d'une charge, d'une épaisseur ou d'un module d'élasticité, même si leurs unités diffèrent. Et la kurtosis intéresse l'ingénieur pour une raison simple : la défaillance vient des **valeurs extrêmes**, donc des queues. Une loi leptokurtique produit plus de cas dangereux qu'une normale de même moyenne et de même écart-type.

:::box
**Ce qu'il faut retenir**

- Une **variable aléatoire** associe un réel à chaque issue. Majuscule X : la variable ; minuscule x : une valeur.

- Discret : **PMF** f(x_{i}) = P(X = x_{i}), CDF en escalier. Continu : **CDF** F(x) = P(X ≤ x) continue, **PDF** f = F′, probabilité = aire sous f.

- La densité n'est pas une probabilité : elle peut dépasser 1, et P(X = x) = 0 en continu.

- Moments : moyenne (centre de gravité), variance = E[X²] − E[X]² (inertie), écart-type (unité de X), COV (sans unité), asymétrie (sens de la queue), kurtosis (poids des queues, 3 pour la normale).
:::

:::box
**À quoi ça sert en exo**

[AJOUT] Réflexes : (1) une probabilité sur un intervalle → F(b) − F(a) ou l'aire sous f ; (2) « plus que » → 1 − F ; (3) une variance → passe par E[X²] − E[X]², plus rapide ; (4) pour une loi discrète, liste les issues, leurs probabilités, puis regroupe par valeur de X, comme pour les cylindres.
:::

:::metier
- **Moments et queues.** Le dimensionnement d'un système de climatisation se joue sur la queue de la distribution des températures, pas sur la moyenne : c'est la raison pour laquelle le cours insiste sur l'asymétrie et le kurtosis.
- **Le COV pour comparer.** Un COV de 5 % sur une conductivité et de 30 % sur un débit d'infiltration disent tout de suite où concentrer l'effort de mesure.
:::

## 7 Les lois de probabilité importantes

*Module 2 — Important Probability Distributions*

### Pourquoi connaître quelques lois par cœur

[COURS] La partie précédente a donné les outils pour décrire n'importe quelle loi : densité, fonction de répartition, moments. En pratique, quelques **lois standard** reviennent sans cesse en UQ. La liste n'est pas exhaustive, mais le cours explique pour chacune **pourquoi** elle compte.

[AJOUT] Choisir une de ces lois pour une entrée, c'est faire le choix de **famille** de la source (2a) de la partie 3. Savoir à quoi chaque loi correspond physiquement aide à faire ce choix sans se tromper de famille.

[[img:docs/uq/fig10.png]]

[[sim:lois]]

[[img:docs/uq/fig11.png]]

### La loi normale (gaussienne)

[COURS] Notée N(μ, σ), avec μ la moyenne et σ l'écart-type. Sa densité est :

$$ f_{X}(x) = 1 / (σ√(2π)) · exp[−(x − μ)² / (2σ²)]

Sa fonction de répartition n'a **pas de formule fermée** : on la calcule numériquement, avec des tables ou des calculatrices. La **loi normale standard** N(0, 1) a une moyenne nulle et un écart-type 1 ; on note φ sa densité et Φ sa fonction de répartition.

**Ses propriétés**

[COURS] **Elle est entièrement définie par sa moyenne et son écart-type.** C'est une propriété propre à la normale. Tous les autres moments s'en déduisent : les moments centrés impairs sont nuls, d'où une asymétrie nulle, et sa kurtosis vaut 3.

- **On peut toujours la standardiser** : P(X ≤ x) = Φ((x − μ) / σ). Une seule table suffit donc pour toutes les lois normales.

- **Le théorème central limite** (TCL) : la somme de n variables indépendantes tend vers une loi normale quand n devient grand, **quelles que soient leurs lois**, avec pour moyenne la somme des moyennes et pour variance la somme des variances. C'est ce qui fait son importance pratique.

- **Elle est stable par opération linéaire** : aX + b, une somme de normales, une dérivée, une intégrale, une transformée de Fourier, un gradient ou un laplacien d'une entrée gaussienne restent gaussiens. Pour une somme Y = ΣX_{i} de normales indépendantes, μ_{Y} = Σμ_{i} et σ_{Y}² = Σσ_{i}² ; pour Y = cX, μ_{Y} = cμ_{X} et σ_{Y}² = c²σ_{X}².

[[img:docs/uq/fig12.png]]

[[sim:tcl]]

[EXPLICATION] La figure montre le TCL à l'œuvre : une seule loi uniforme est plate, mais la somme de 2 est déjà en triangle, de 3 presque en cloche, et de 10 indiscernable d'une normale. C'est pour ça que les erreurs de mesure, qui cumulent beaucoup de petites causes indépendantes, sont souvent gaussiennes.

[AJOUT] Repère utile : une variable normale tombe à moins de 1σ de sa moyenne dans environ 68 % des cas, à moins de 2σ dans 95 %, et à moins de 3σ dans 99,7 %. Et un lien avec Taylor (partie 9) : si le modèle est linéaire et les entrées gaussiennes, la sortie est exactement gaussienne, et Taylor à l'ordre 1 donne sa loi complète, pas seulement ses moments.

### La loi lognormale

[COURS] X suit une loi lognormale si Y = ln X suit une loi normale, autrement dit si X = e^{Y}. Les paramètres μ_{Y} et σ_{Y} sont ceux de la normale Y, et **pas** la moyenne et l'écart-type de X. On passe de l'un à l'autre par :

$$ μ_{X} = exp(μ_{Y} + σ_{Y}²/2)     σ_{X}² = μ_{X}² [exp(σ_{Y}²) − 1]

$$ σ_{Y}² = ln[1 + (σ_{X} / μ_{X})²]     μ_{Y} = ln μ_{X} − σ_{Y}²/2

Elle prend des valeurs **strictement positives** et a une **asymétrie positive**. Version multiplicative du TCL : le **produit** de nombreuses variables indépendantes tend vers une lognormale, car son logarithme est une somme. Le produit et le quotient de deux lognormales indépendantes sont lognormaux, car leurs logarithmes s'additionnent ou se soustraient.

[AJOUT] C'est la loi naturelle des grandeurs **positives** issues d'effets multiplicatifs : résistances de matériaux, charges, durées de vie. Une normale pourrait donner une résistance négative, ce qui n'a aucun sens physique. Au passage, la formule σ_{Y}² = ln(1 + COV²) montre que σ_{Y} ≈ COV_{X} quand le COV est petit. Correction : dans le cours, la densité lognormale est notée F_{X} par erreur, il faut lire f_{X}.


[[sim:uqlogn]]

### La loi uniforme

[COURS] Toutes les valeurs entre a et b sont également probables : f_{X}(x) = 1/(b − a) sur [a, b], et 0 ailleurs. Sa fonction de répartition monte en ligne droite de 0 à 1 entre a et b. Sa moyenne vaut (a + b)/2 et sa variance (b − a)²/12.

[AJOUT] C'est la traduction mathématique du **principe d'indifférence** de la partie 4 sur un intervalle : aucune valeur n'est favorisée. D'où la critique de Fisher, vue dans l'encadré de Bayes : savoir que θ est entre 290 et 310 μm, c'est un **intervalle** ; dire que θ suit une loi uniforme sur

[290, 310], c'est affirmer en plus que toutes les valeurs sont également probables.

### La loi Beta

[COURS] Elle vit sur [0, 1] et dépend de deux paramètres de forme α et β :

$$ f_{X}(x) = x^{α−1} (1 − x)^{β−1} / B(α, β)

B(α, β) est la fonction Beta, qui sert seulement à ce que l'aire totale vaille 1. Sa moyenne est α/(α + β). Comme elle est **bornée** et peut prendre des formes très variées (en cloche, en U, penchée d'un côté ou de l'autre, plate pour α = β = 1), elle sert surtout à modéliser **une probabilité p inconnue**. En inférence bayésienne, c'est le **prior conjugué** de la loi binomiale : un prior Beta combiné à des données binomiales donne un posterior encore Beta.

[AJOUT] Exemple qui relie tout : pour la probabilité p qu'une aube soit défaillante, on part d'un prior Beta(1, 1), c'est-à-dire uniforme. Après k défaillances sur n aubes, le posterior est Beta(1 + k, 1 + n − k), de moyenne (k + 1)/(n + 2). Avec 0 défaillance sur 100 aubes, on retrouve exactement la **règle de succession de Laplace** de la partie 4 : 1/102. Correction : le cours annonce « les moments de la loi Gamma » dans la section Beta ; ce sont bien ceux de la loi Beta.

**Comprendre la Beta sur un exemple : le taux de défaut d'une machine**

[AJOUT] Une nouvelle machine fabrique des aubes, et certaines sortent défectueuses. Quel est le pourcentage d'aubes défectueuses ? Tu ne le sais pas. Ce pourcentage existe, la machine a son vrai taux p, mais il est caché. Dans les exercices classiques, p était donné ; dans la réalité, p est inconnu, et c'est lui qu'on cherche.

Il y a **deux lois différentes**. **Niveau 1 : la loi de chaque aube.** Chaque aube est défectueuse ou non, avec la probabilité p : c'est une loi de Bernoulli, ou une binomiale quand on compte sur n aubes, et p est son paramètre inconnu. **Niveau 2 : la loi Beta, qui porte sur p lui-même.** Ce n'est pas la loi des aubes, c'est la loi de **ta croyance sur p**. C'est l'emboîtement de la partie 3 : le défaut d'une aube est aléatoire, le taux p qui le gouverne est incertain épistémiquement.

Les paramètres α et β de la Beta ne sont **jamais inconnus** : au départ, tu les **choisis** (α = 1, β = 1, toutes les proportions de 0 à 1 ont le même poids) ; après k défectueuses sur n aubes, tu les **calcules exactement** : α = 1 + k et β = 1 + n − k. Avec 3 défectueuses sur 10, on obtient Beta(4, 8), une courbe large autour de 30 % ; avec 30 sur 100, Beta(31, 71), une courbe étroite autour de 30 %.

Cette règle de comptage vient de Bayes. La binomiale fournit la **vraisemblance** p^{k}(1 − p)^{n−k} ; multipliée par la densité du prior p^{α−1}(1 − p)^{β−1}, elle donne p^{α+k−1}(1 − p)^{β+n−k−1} : les exposants s'additionnent et on reste dans la famille Beta. C'est ce qu'on appelle un **prior conjugué**.

À chaque étape, la densité Beta est entièrement connue et s'utilise comme toute densité : une probabilité est une **aire sous la courbe**. Après 3 défectueuses sur 10, la probabilité que le vrai taux dépasse 50 % vaut environ 11 % ; après 30 sur 100, environ 0,003 %. Après 0 défectueuse sur 100, on est sûr à environ 95 % que le taux est sous 3 %. On ne donne donc pas p exactement, mais une valeur (le pic ou la moyenne) **avec une fourchette**, par exemple « entre 26 % et 34 % avec 90 % de confiance ».

La différence avec un histogramme : l'histogramme décrit une grandeur qui **varie** (les épaisseurs de 100 aubes), chaque mesure étant une valeur de cette grandeur. La Beta décrit **un seul nombre fixe** mais inconnu, à partir de données « oui/non », et elle est calculée par Bayes. Et puisque p est une probabilité, la Beta donne une **probabilité sur une probabilité** : c'est le cas le plus simple de l'idée de méta-probabilité ; le bayésien hiérarchique ajoute un étage en rendant α et β eux-mêmes incertains.

**La règle de succession de Laplace**

[AJOUT] Elle répond à la question : « l'événement s'est produit k fois sur n essais ; quelle est la probabilité qu'il se produise au prochain ? » La réponse est la **moyenne** du posterior Beta(1 + k, 1 + n − k) :

$$ P(succès au prochain essai) = (k + 1) / (n + 2)

C'est comme si, avant de commencer, on avait déjà vu un succès et un échec fictifs. Exemples : 3 défectueuses sur 10 donnent 4/12 ≈ 33 % ; 0 sur 100 donnent 1/102 ≈ 1 %, là où le simple comptage dirait 0 %, « impossible ». Elle s'applique quand on cherche la probabilité d'un événement oui/non, avec des essais répétés, indépendants et dans les mêmes conditions, et **sans information au départ** (prior uniforme). Elle est utile avec peu de données ou quand on n'a jamais vu l'événement ; avec beaucoup de données, elle rejoint k/n. Si on a déjà une information sur le taux, on part d'une autre Beta, et la formule change.


[[sim:uqbeta]]

### La loi Gamma

[COURS] Elle vit sur ]0, ∞[ et dépend de deux paramètres α et β :

$$ f_{X}(x) = β^{α} x^{α−1} e^{−βx} / Γ(α)

Γ est la **fonction Gamma**, qui prolonge la factorielle aux nombres réels : Γ(n) = (n − 1)! pour un entier n. Moyenne α/β, variance α/β², asymétrie 2/√α. Elle apparaît souvent en inférence bayésienne comme **prior conjugué**, ce qu'on verra au module 5. Elle généralise plusieurs lois : exponentielle, Erlang et khi-deux en sont des cas particuliers.

### La loi exponentielle

[COURS] Pour une variable T de taux λ : f_{T}(t) = λ e^{−λt} pour t ≥ 0, et F_{T}(t) = 1 − e^{−λt}. Moyenne 1/λ, variance 1/λ², asymétrie 2, excès de kurtosis 6. Elle décrit le **temps entre deux événements** d'un processus de Poisson, et sert en files d'attente, en analyse de risque et en fiabilité. C'est la loi Gamma avec α = 1, et la somme de n exponentielles indépendantes de taux λ suit une loi Gamma (Erlang) avec α = n et β = λ.

[AJOUT] Sa propriété clé est l'**absence de mémoire** : si un composant a déjà fonctionné 1 000 heures, la probabilité qu'il tienne encore 100 heures est la même que pour un composant neuf. C'est le même « oubli » que pour les chaînes de Markov. Cela convient aux pannes accidentelles, mais pas à l'usure, où le risque augmente avec l'âge.

### Deux lois discrètes : binomiale et Poisson

[COURS] **Binomiale.** X compte le nombre de succès sur n répétitions indépendantes d'une expérience à deux issues (des **essais de Bernoulli**), chacune réussie avec une probabilité p :

$$ P(X = k) = n! / (k!(n − k)!) · p^{k} (1 − p)^{n−k}

Moyenne np, variance npq, avec q = 1 − p.

[AJOUT] Tu en as déjà rencontré deux : les cylindres de béton de la partie 6, avec n = 2 et p = 0,2, qui donnent bien 0,64, 0,32 et 0,04 ; et les vingt « 1 » sur 100 lancers de dé, qui forment la vraisemblance de l'exemple bayésien de la partie 4, avec n = 100. Correction : dans la fonction de répartition du cours, il faut lire i!(n − i)! au dénominateur, et non k!(n − i)!.

[COURS] **Poisson.** X compte le nombre d'événements dans un intervalle de temps fixe, quand ces événements arrivent avec des temps d'attente exponentiels de taux λ :

$$ P(X = k) = λ^{k} e^{−λ} / k!

Moyenne et variance valent toutes deux λ. Les deux lois sont liées : la probabilité de n'observer **aucun** événement pendant t est égale à la probabilité que le premier temps d'attente dépasse t, soit e^{−λt}. On l'utilise en files d'attente, en risque et en fiabilité, par exemple pour compter les séismes ou les surcharges sur une période.

[AJOUT] Le cours écrit e^{−ht} dans cette dernière relation : il faut lire e^{−λt}.

:::box
**Ce qu'il faut retenir**

- **Normale** : définie par μ et σ, standardisable via Φ, stable par opérations linéaires, et justifiée par le **TCL** (somme de nombreuses causes indépendantes).

- **Lognormale** : X = e^{Y} avec Y normale ; positive, asymétrique, née des **produits**. Ne pas confondre (μ_{Y}, σ_{Y}) et (μ_{X}, σ_{X}).

- **Uniforme** sur [a, b] : moyenne (a + b)/2, variance (b − a)²/12 ; c'est l'indifférence mise en loi.

- **Beta** : sur [0, 1], très flexible, prior conjugué d'une probabilité (binomiale). **Gamma** : positive, prior conjugué, généralise l'exponentielle.

- **Exponentielle** : temps d'attente, sans mémoire, moyenne 1/λ. **Binomiale** : succès sur n essais, np et npq. **Poisson** : nombre d'événements, moyenne = variance = λ.
:::

:::box
**À quoi ça sert en exo**

[AJOUT] Réflexes : (1) pour une normale, standardise toujours, z = (x − μ)/σ, puis lis Φ(z) ; (2) pour une lognormale, passe au logarithme et ramène-toi à une normale, en convertissant d'abord (μ_{X}, σ_{X}) en (μ_{Y}, σ_{Y}) ; (3) une somme de normales indépendantes : additionne les moyennes et les **variances**, jamais les écarts-types ; (4) pour choisir une loi, demande-toi si la grandeur est bornée, positive, un comptage ou un temps d'attente.
:::

:::metier
- **Choisir la loi d'une entrée.** Grandeur positive et multiplicative (perméabilité, conductivité, débit) : souvent lognormale. Proportion bornée (taux d'occupation, fraction vitrée) : Beta. Durée avant panne d'un équipement : exponentielle ou Gamma. Nombre d'événements (pannes par an) : Poisson.
- **Le TCL justifie les erreurs gaussiennes** : une consommation annuelle est la somme de milliers de contributions horaires, d'où une loi souvent proche de la normale.
:::


[[sim:uqpoisson]]

## 8 Vecteurs et processus aléatoires

*Module 2.3 — Random Vectors & Random Processes*

### Plusieurs variables à la fois : le vecteur aléatoire

[COURS] Un système réel dépend rarement d'une seule variable incertaine. Certaines sont **dépendantes**, comme la résistance, le module d'élasticité et le coefficient de Poisson d'un matériau. D'autres sont **indépendantes**, comme la résistance du matériau et la charge appliquée. On les rassemble dans un **vecteur aléatoire** X = [X_{1}, …, X_{n}]^{T} : ce sont des variables **conjointement distribuées**.

[AJOUT] C'est exactement le vecteur x des variables de base de la partie 3 : l'entrée du modèle M est un vecteur aléatoire.

**Loi conjointe, loi marginale, loi conditionnelle**

[COURS] Pour deux variables X et Y, on définit :

- la **CDF conjointe** F_{XY}(x, y) = P(X ≤ x, Y ≤ y), et la **PDF conjointe** f_{XY} = ∂²F_{XY} / ∂x∂y, dont l'intégrale totale vaut 1. La CDF conjointe ne tend vers 1 que si x **et** y deviennent grands ;

- la **densité marginale** de X, sa loi propre quelle que soit la valeur de Y : on **intègre** la densité conjointe sur y, f_{X}(x) = ∫ f_{XY}(x, y) dy ;

- la **densité conditionnelle** de X sachant Y = y : f_{X|Y}(x|y) = f_{XY}(x, y) / f_{Y}(y). C'est une **tranche** de la densité conjointe en Y = y, renormalisée pour que son intégrale vaille 1.

[EXPLICATION] Image utile : la densité conjointe est une **colline** au-dessus du plan (x, y). La marginale de X, c'est l'ombre de la colline projetée sur l'axe x. La conditionnelle, c'est le profil de la colline coupée par un plan vertical en Y = y.

[COURS] X et Y sont **indépendantes** si la loi conjointe est le produit des marginales : F_{XY} = F_{X} F_{Y}, ou f_{XY} = f_{X} f_{Y}. Autrement dit, f_{X|Y} = f_{X} : connaître Y ne change rien à X. Tout se généralise à n variables.

[AJOUT] En général, on ne peut pas reconstruire la loi conjointe à partir des marginales : deux couples peuvent avoir exactement les mêmes marginales et des dépendances très différentes. C'est tout le problème que vont traiter Nataf et Rosenblatt.

### Covariance et corrélation

[COURS] Les moments conjoints E[X^{n}Y^{m}] et leurs versions centrées redonnent les moments de chaque variable quand n ou m vaut 0. Le moment qui décrit l'**interaction** est la **covariance** :

$$ Cov(X, Y) = E[(X − μ_{X})(Y − μ_{Y})]     ρ_{XY} = Cov(X, Y) / (σ_{X} σ_{Y})

Le **coefficient de corrélation** ρ est la covariance normalisée, toujours entre −1 et 1. Il mesure la dépendance **linéaire** : ρ = 1 si Y = aX + b avec a > 0, ρ = −1 si la pente est négative. Si X et Y sont indépendantes, ρ = 0. Mais l'inverse est **faux** : ρ = 0 veut seulement dire « pas de lien linéaire ».

[[img:docs/uq/fig13.png]]

[AJOUT] Le dernier nuage montre le piège : si X suit une loi normale centrée et Y = X², Y dépend totalement de X, puisque connaître X donne Y exactement. Pourtant ρ = 0, car le lien est en U et non en ligne droite : les deux moitiés se compensent.

[COURS] La borne −1 ≤ ρ ≤ 1 se démontre en écrivant que E[(α(X − μ_{X}) + (Y − μ_{Y}))²] ≥ 0 pour tout α. C'est un trinôme en α toujours positif, donc son discriminant est négatif, ce qui donne Cov² ≤ σ_{X}² σ_{Y}².


[[sim:uqcorr]]

### Ramener tout à la gaussienne : les transformations isoprobabilistes

[COURS] Les vecteurs **gaussiens** sont très pratiques : ils sont entièrement définis par leur vecteur moyenne μ et leur **matrice de covariance** Σ, dont les termes valent σ_{ij} = ρ_{ij} σ_{i} σ_{j}, et ils restent gaussiens par opération linéaire. On peut toujours écrire X = AZ + μ, avec Z un vecteur de gaussiennes standard indépendantes et Σ = AA^{T}, obtenu par décomposition de Cholesky ou en valeurs propres.

[EXPLICATION] En pratique, c'est la recette pour **simuler** des variables corrélées : on tire des gaussiennes indépendantes, faciles à générer, puis on les mélange avec la matrice A pour créer la corrélation voulue.

[COURS] D'où l'idée des **transformations isoprobabilistes** : envoyer un vecteur de loi quelconque vers un vecteur gaussien standard, en **conservant les probabilités**. La brique de base, pour une variable, est :

$$ Z = Φ^{−1}[F_{X}(X)]

[EXPLICATION] Φ est la CDF de la loi normale standard. On calcule d'abord la probabilité u = F_{X}(x) d'être sous x, puis on cherche le z qui a la même probabilité dans la loi normale. Si x est au niveau des 20 % les plus bas de sa loi, z l'est aussi dans la sienne.

[[img:docs/uq/fig14.png]]

**Nataf : quand on ne connaît que les marginales et les corrélations**

[COURS] On applique cette brique **composante par composante**. Comme on ne connaît pas toute la loi conjointe, Nataf fait une hypothèse : la dépendance entre les composantes est **gaussienne** (une « copule gaussienne », c'est-à-dire une structure de dépendance de type gaussien collée sur des marginales quelconques).

Conséquence : la **distorsion de corrélation**. La corrélation ρ entre les gaussiennes et la corrélation ξ entre les variables d'origine ne sont pas égales, et en général |ξ| ≤ |ρ|. Pour certaines lois et certaines corrélations voulues, surtout négatives, aucun ρ ne donne le bon ξ : on dit que le cas est **incompatible** avec Nataf. Dans l'exemple lognormal du cours, on ne peut pas descendre sous ξ ≈ −0,35.

[AJOUT] Deux corrections : le cours écrit « quand ρ = 0, ξ = 1 » dans le commentaire de sa figure, il faut lire ξ = 0, comme dans sa propre liste de propriétés. Et pour ρ = −1, il écrit 0 ≤ ξ ≤ 1 ; logiquement, c'est −1 ≤ ξ ≤ 0 : la corrélation reste négative mais peut perdre de sa force. **Rosenblatt : quand on connaît toute la loi conjointe**

[COURS] Si la loi conjointe complète est connue, ce qui est rare, on transforme **en cascade** : la première variable par sa marginale, puis chaque suivante par sa loi **conditionnelle** sachant les précédentes : V_{i} = Φ^{−1}[F(X_{i} | X_{i−1}, …, X_{1})]. C'est exact, mais cela demande beaucoup d'information.


[[sim:uqiso]]

### Une infinité de variables : processus et champs aléatoires

[COURS] Un **processus aléatoire** X(t) se lit de deux façons équivalentes :

1. **une famille de variables aléatoires** indexée par t : X(t_{1}), X(t_{2}), … sont chacune une variable aléatoire ;

2. **un ensemble de fonctions** aléatoires : chaque **réalisation** X_{i}(t) est une courbe entière.

[[img:docs/uq/fig15.png]]

[EXPLICATION] Sur la figure, lire **verticalement** en t_{1}, c'est la définition 1 : les valeurs des courbes forment les tirages de la variable X(t_{1}). Lire **horizontalement** une courbe, c'est la définition 2 : une réalisation complète.

[COURS] Processus et **champ aléatoire** sont mathématiquement identiques : on parle de processus quand l'indice est le temps, de champ quand c'est l'espace. On dit aussi processus stochastique ou fonction aléatoire. Un processus est **discret** si t prend des valeurs dénombrables, **continu** si t parcourt un intervalle.

[AJOUT] Exemples : la vitesse du vent sur le panneau de la partie 3, qui varie dans le temps, est un processus. L'épaisseur du TBC qui varie le long d'une même aube est un champ.

**Lois et moments d'un processus**

[COURS] La loi complète d'un processus est la donnée de toutes ses densités : la densité en un instant f_{X}(x, t), puis à deux instants, à trois, et ainsi de suite. On le résume surtout par :

- la **fonction moyenne** μ_{X}(t) = E[X(t)], qui dépend en général de t ;

- la **fonction d'autocorrélation** R_{XX}(t_{i}, t_{j}) = E[X(t_{i}) X(t_{j})], qui dit comment deux instants sont liés. Elle est symétrique et semi-définie positive, et R_{XX}(t, t) = E[X²(t)] ;

- la **fonction de covariance** C_{XX}(t_{i}, t_{j}) = R_{XX}(t_{i}, t_{j}) − μ_{X}(t_{i}) μ_{X}(t_{j}), qui donne la variance σ_{X}²(t) en t_{i} = t_{j}, et sa version normalisée, le coefficient de corrélation ρ_{XX}(t_{i}, t_{j}).

### Processus stationnaires

[COURS] Un processus est **stationnaire au sens strict** si toute sa loi est inchangée par un décalage du temps. Il est **stationnaire au sens faible** si c'est vrai seulement pour les densités à un et à deux instants. Dans ce cas, la moyenne est **constante** et l'autocorrélation ne dépend que de l'**écart** τ = t_{j} − t_{i} : R_{XX}(τ).

[EXPLICATION] Autrement dit, le processus « se ressemble » à toute époque : le lien entre deux instants ne dépend que de leur distance, pas du moment où on les regarde. Le bruit d'un moteur en régime établi est à peu près stationnaire ; son démarrage ne l'est pas.

[COURS] Propriétés de R_{XX}(τ) : elle est paire, R(τ) = R(−τ) ; elle est maximale en 0, |R(τ)| ≤ R(0) = E[X²] ; et elle tend vers 0 quand τ → ∞, sauf pour un processus périodique. Le cours donne plusieurs formes classiques : constante, bruit blanc (aδ(τ), où δ est la distribution de Dirac, un pic infiniment fin en 0 : aucune mémoire entre deux instants), bruit blanc filtré, exponentielle e^{−a|τ|} (mémoire qui s'efface progressivement), exponentielle-cosinus.

**Ergodicité : un seul enregistrement suffit-il ?**

[COURS] En pratique, on estime μ et R à partir de données. Deux façons de faire : la **moyenne d'ensemble**, sur beaucoup de réalisations au même instant (lecture verticale de la figure), et la **moyenne temporelle**, le long d'une seule réalisation assez longue (lecture horizontale). Un processus stationnaire est **ergodique** si les deux donnent le même résultat quand la durée T tend vers l'infini.

[EXPLICATION] C'est une hypothèse très précieuse : avec un seul long enregistrement du vent sur un site, on peut estimer les propriétés du processus, sans avoir besoin de mille sites identiques. Le cours donne aussi des conditions nécessaires et suffisantes pour l'ergodicité en moyenne et en corrélation, qu'il n'est pas utile de retenir en détail.

**Densité spectrale de puissance**

[COURS] Pour un processus stationnaire, la **densité spectrale de puissance** S_{XX}(ω) est la **transformée de Fourier** de l'autocorrélation, c'est-à-dire sa décomposition en fréquences. On repasse de l'une à l'autre par les **relations de Wiener-Khintchine** :

$$ S_{XX}(ω) = (1/2π) ∫ R_{XX}(τ) e^{−iωτ} dτ   ⟺   R_{XX}(τ) = ∫ S_{XX}(ω) e^{iωτ} dω

S_{XX} est réelle, paire et positive, et son intégrale vaut E[X²]. Elle dit donc **comment la variance se répartit entre les fréquences** : un processus lent concentre sa puissance en basses fréquences, un processus agité en hautes fréquences. Le bruit blanc a un spectre **plat**, puisque toutes les fréquences y sont présentes avec la même puissance.

**Processus gaussiens**

[COURS] Un processus est **gaussien** si toutes ses familles de variables sont conjointement gaussiennes. Il est alors entièrement défini par sa moyenne et son autocorrélation. Conséquence : pour lui, stationnarité faible et stationnarité stricte se confondent. Il reste gaussien par opération linéaire : aX(t) + b, ses dérivées et ses intégrales pondérées sont gaussiennes.


[[sim:uqprocess]]

### Les chaînes de Markov

[COURS] Une **chaîne de Markov** est un processus à temps discret, X_{0}, X_{1}, …, qui prend ses valeurs dans un ensemble dénombrable d'**états**. Sa propriété clé est l'**absence de mémoire** : la probabilité d'aller dans l'état j au pas suivant ne dépend que de l'état actuel i, pas du chemin parcouru avant. On note P_{ij} cette **probabilité de transition** et on la range dans une **matrice de transition** P, dont chaque ligne somme à 1.

[[img:docs/uq/fig16.png]]

[COURS] **Équations de Chapman-Kolmogorov.** Pour aller de i à j en n + m pas, on additionne tous les chemins passant par un état intermédiaire k. En matrices : P^{(n+m)} = P^{(n)} P^{(m)}, donc la matrice à n pas est simplement **P**^{n}. Deux états qui peuvent s'atteindre mutuellement **communiquent**, et une chaîne où tous les états communiquent est **irréductible**. Pour une chaîne irréductible et ergodique, les **probabilités limites** π_{j} = lim P_{ij}^{n} existent, ne dépendent pas du point de départ, et vérifient π_{j} = Σ π_{i} P_{ij} avec Σ π_{j} = 1. π_{j} est la proportion du temps passée dans l'état j à long terme.

Une chaîne est **réversible** si π_{i} P_{ij} = π_{j} P_{ji} : le flux de i vers j égale le flux de j vers i. Le cours annonce que cette propriété servira pour les méthodes **MCMC** (Markov chain Monte Carlo), qui permettent de faire du bayésien en pratique.

**L'exemple de la météo**

[COURS] S'il pleut aujourd'hui, il pleut demain avec la probabilité α = 0,7 ; s'il fait sec, avec β = 0,4. En élevant la matrice à la puissance n, la probabilité de pluie dans 2 jours sachant qu'il pleut aujourd'hui vaut 0,61, dans 4 jours 0,5749, et dans 10 jours 0,5714, quel que soit le temps d'aujourd'hui. On retrouve la probabilité limite π_{pluie} = β / (1 + β − α) = 4/7 ≈ 0,571.

[AJOUT] Les deux lignes de P^{10} deviennent identiques : la chaîne a **oublié** son point de départ. C'est l'absence de mémoire vue à long terme, et c'est cette propriété que les méthodes MCMC exploitent.

[[sim:markov]]

:::box
**Ce qu'il faut retenir**

- Plusieurs variables → **vecteur aléatoire**. Loi **conjointe** (la colline), **marginale** (on intègre les autres variables), **conditionnelle** (une tranche renormalisée). Indépendance = produit des marginales.

- **Corrélation** ρ entre −1 et 1, mesure de dépendance **linéaire** : indépendance ⇒ ρ = 0, mais ρ = 0 ⇏ indépendance.

- **Transformations isoprobabilistes** : Z = Φ^{−1}[F_{X}(X)]. Nataf : marginales + dépendance gaussienne, avec distorsion de corrélation. Rosenblatt : loi conjointe complète, en cascade.

- **Processus / champ** : famille de variables ou ensemble de fonctions. Résumé par la moyenne et l'autocorrélation.

- **Stationnaire** : moyenne constante, R ne dépend que de τ. **Ergodique** : moyenne temporelle = moyenne d'ensemble. **DSP** : Fourier de R, répartition de la variance par fréquence.

- **Markov** : sans mémoire, matrice de transition, P^{(n)} = P^{n}, probabilités limites π = πP.
:::

:::box
**À quoi ça sert en exo**

[AJOUT] Réflexes : (1) une marginale → intègre la conjointe sur l'autre variable ; (2) tester l'indépendance → vérifie f_{XY} = f_{X} f_{Y} ; (3) ρ = 0 ne suffit jamais à conclure à l'indépendance ; (4) Markov : vérifie que chaque ligne somme à 1, calcule P^{n} pour n pas, et résous π = πP avec Σπ = 1 pour le long terme ; (5) stationnarité : moyenne constante et R fonction de τ seulement.
:::

:::metier
- **Entrées corrélées.** Température extérieure et rayonnement solaire sont corrélés ; propager sans cette corrélation fausse la variance de la sortie. Nataf est l'outil classique quand on ne connaît que les marginales et les corrélations.
- **La météo est un processus aléatoire** (stationnaire par saison, avec autocorrélation horaire). Les générateurs de météo synthétique utilisés en simulation reposent souvent sur des chaînes de Markov, comme l'exemple pluie / sec.
:::

## 9 Propager l'incertitude

*Module 3 — Uncertainty Propagation · Module 3.2 — Taylor Series Expansions*

### Le problème de la propagation

[COURS] On connaît l'incertitude sur les **entrées** d'un système, et on veut savoir ce qu'elle devient en **sortie**. C'est la **propagation d'incertitude** : on fait « passer » l'incertitude à travers les équations du système.

Mathématiquement, on a un vecteur aléatoire X de densité conjointe f_{X}, et un opérateur Y = G(X). Le but complet est de trouver la loi de Y, f_{Y} ou F_{Y}. C'est souvent **impossible exactement**, surtout si G est complexe (beaucoup de degrés de liberté, non linéaire, non régulier) ou si X et Y sont de grande dimension. On cherche alors une **approximation** de la loi de Y, de certaines de ses marginales, ou seulement de ses **moments**.

[AJOUT] C'est exactement la flèche « M » de la chaîne de la partie 3 : on connaît f_{X}, on veut la loi de la QoI Y. Ce que les modules 2 ont construit (lois, moments, vecteurs) sert ici à faire passer l'incertitude de l'entrée à la sortie.

**Quatre familles de méthodes**

[COURS] Le module les présente de la plus simple à la plus puissante :

[[img:docs/uq/fig17.png]]

1. **Fonctions de variables aléatoires** : on calcule exactement la loi de Y par le **théorème de changement de variables**. Très bien pour des fonctions simples, mais compliqué dès que la fonction n'est pas inversible de façon unique et continue.

2. **Développement / perturbation** : on remplace le système par son **développement de Taylor** pour estimer les moments de Y. C'est exact si le système est linéaire en X, et précis s'il est faiblement non linéaire.

3. **Monte Carlo** : on tire beaucoup de valeurs de X au hasard, on calcule Y pour chacune, et on estime les propriétés de Y par des statistiques. C'est la méthode la plus utilisée et la plus **robuste** : elle supporte les systèmes très non linéaires ou discontinus, et sa convergence ne dépend pas de la dimension. Mais elle est **lente**, d'où les techniques de **réduction de variance**.

4. **Modèles de substitution** (*surrogate models*, métamodèles, émulateurs) : on construit une fonction g̃(X) peu coûteuse qui imite G, pour rendre Monte Carlo abordable. Les deux plus utilisés sont le **chaos polynomial** et la **régression par processus gaussien**.

[AJOUT] Pourquoi Monte Carlo est lent : sa précision s'améliore comme 1/√N, où N est le nombre de simulations. C'est la même loi que pour le fréquentiste de la partie 4 : diviser l'erreur par 10 demande 100 fois plus de calculs. Si un seul calcul du modèle prend une heure, on comprend l'intérêt d'un modèle de substitution qui répond en une milliseconde.

[AJOUT] Le détail de la méthode 1 (module 3.1) ne fait pas partie des documents reçus pour l'instant.


[[sim:uqmc]]

### La méthode de Taylor : propager les moments

[COURS] Si le système est presque linéaire, ou si les incertitudes sont petites, on peut remplacer f par son **développement de Taylor** autour de la moyenne μ_{X}. On obtient alors la moyenne et la variance de Y directement à partir de celles de X, par des formules simples. D'où le nom de **propagation des moments**.

**Une seule variable**

[COURS] Pour Y = f(X), le développement à l'ordre 1, qui ne garde que le terme linéaire, est :

$$ Y ≈ f(μ_{X}) + f ′(μ_{X}) (X − μ_{X})

L'ordre 2 ajoute le terme ½ f ″(μ_{X}) (X − μ_{X})². En prenant l'espérance de l'ordre 1, comme E[X − μ_{X}] = 0 :

$$ μ_{Y} ≈ f(μ_{X})      Var(Y) ≈ [f ′(μ_{X})]² Var(X)

La moyenne de Y ne demande que la moyenne de X, et la variance de Y que la variance de X.

[[img:docs/uq/fig18.png]]

[[sim:taylor]]

[EXPLICATION] La figure montre l'idée : près de μ_{X}, on remplace la courbe par sa tangente. Une droite transforme une cloche en cloche, en l'étirant d'un facteur égal à la **pente**. Si la sortie est très sensible à l'entrée (pente forte), une petite incertitude en entrée devient une grande incertitude en sortie. La dérivée joue le rôle de **sensibilité**.

[AJOUT] Correction : le cours écrit que le développement d'ordre 2 « s'arrête à n = 1 » ; il faut lire n = 2.

**Plusieurs variables**

[COURS] Pour Y = f(X_{1}, …, X_{d}), on développe autour du vecteur moyenne μ_{X} avec les dérivées partielles :

$$ μ_{Y} ≈ f(μ_{X})      Var(Y) ≈ Σ_{i} Σ_{j} (∂f/∂X_{i})(∂f/∂X_{j}) Cov(X_{i}, X_{j})

Les dérivées sont prises en μ_{X}. La moyenne de Y demande le vecteur moyenne de X ; la variance demande la **matrice de covariance complète**, donc aussi les corrélations entre entrées.

[EXPLICATION] Si les entrées sont indépendantes, les covariances croisées s'annulent et il reste Var(Y) ≈ Σ (∂f/∂X_{i})² Var(X_{i}) : chaque entrée apporte sa part de variance, pondérée par sa sensibilité au carré. On voit tout de suite quelle entrée « pèse » le plus dans l'incertitude de la sortie.

**L'exemple du cours : la contrainte dans une poutre**

[COURS] La contrainte de flexion vaut F = M y / I, où M est le moment fléchissant appliqué, y la distance à la fibre neutre (l'axe de la poutre qui ne s'allonge ni ne se raccourcit), et I le moment quadratique de la section, qui mesure sa raideur en flexion. M et I sont aléatoires et indépendants. À l'ordre 1 :

$$ μ_{F} ≈ μ_{M} y / μ_{I}      σ_{F}² ≈ (y / μ_{I})² σ_{M}² + (μ_{M} y / μ_{I}²)² σ_{I}²

La covariance a disparu car M et I sont indépendants.

[AJOUT] Avec des chiffres : μ_{M} = 10 kN·m avec σ_{M} = 2 kN·m (COV de 20 %), μ_{I} = 8 × 10^{−5} m⁴ avec un COV de 5 %, et y = 0,15 m. Taylor donne μ_{F} ≈ 18,75 MPa et σ_{F} ≈ 3,87 MPa. Une simulation de Monte Carlo avec un million de tirages donne 18,79 et 3,87 MPa : l'approximation est excellente, parce que le système est presque linéaire sur la plage de variation des entrées.

[AJOUT] Au passage, une règle utile : pour un produit ou un quotient, les COV s'ajoutent « en quadrature ». Ici, COV_{F}² ≈ 0,20² + 0,05² ≈ 0,206². L'incertitude sur le moment écrase celle sur l'inertie : c'est sur M qu'il faut agir pour réduire l'incertitude de F.

**Les limites**

[AJOUT] La méthode ne voit que la pente en un seul point. Si le système est fortement non linéaire, elle peut se tromper complètement. Exemple : X suit une loi normale de moyenne 0 et d'écart-type 1, et Y = X². En 0, la pente est nulle, donc l'ordre 1 prédit μ_{Y} = 0 et Var(Y) = 0 : aucune incertitude. En réalité, μ_{Y} = 1 et Var(Y) = 2. L'ordre 2 corrige la moyenne grâce au terme de courbure, μ_{Y} ≈ f(μ_{X}) + ½ f ″(μ_{X}) Var(X) = 1. Elle ne donne aussi que des **moments**, pas la loi de Y, donc rien de fiable sur les queues, qui comptent pour une probabilité de défaillance.

:::box
**Ce qu'il faut retenir**

- **Propager** l'incertitude : trouver la loi (ou les moments) de Y = G(X) connaissant la loi de X. Exactement, c'est rarement possible.

- Quatre familles : changement de variables (exact, simple), **Taylor** (moments, quasi linéaire), **Monte Carlo** (robuste, lent), **modèles de substitution** (chaos polynomial, processus gaussien).

- Taylor ordre 1 : μ_{Y} ≈ f(μ_{X}), Var(Y) ≈ Σ Σ ∂_{i}f ∂_{j}f Cov(X_{i}, X_{j}). Une variable : Var(Y) ≈ f ′² Var(X).

- Exact si le système est linéaire, bon s'il l'est presque ; faux s'il est fortement non linéaire. Ne donne que des moments.
:::

:::box
**À quoi ça sert en exo**

[AJOUT] Méthode type : (1) écris f et repère ses entrées aléatoires ; (2) calcule les dérivées partielles et **évalue-les en μ**_{X} ; (3) moyenne : f(μ_{X}) ; (4) variance : somme des sensibilités au carré × variances, plus les termes de covariance si les entrées sont corrélées ; (5) compare les contributions pour dire quelle entrée domine. Le cours annonce en exercice le calcul à l'ordre 2.
:::

:::metier
- **Taylor pour un premier ordre de grandeur, Monte Carlo pour la vérité.** Sur un modèle thermique quasi linéaire, la propagation des moments donne vite la variance du besoin de chauffage et, avec les dérivées, la **sensibilité** à chaque entrée. Quand le modèle devient non linéaire (surchauffe, régulation), on passe à Monte Carlo, puis aux modèles de substitution (chaos polynomial, processus gaussien) quand chaque simulation coûte cher.
- **C'est le cœur du métier visé** : ingénieur modélisation et UQ, en énergie ou nucléaire, revient à enchaîner ces étapes sur des codes lourds et à transformer les résultats en décision.
:::

## ✓ Questions flash

*Réponds de tête, puis vérifie les réponses plus bas*

[AJOUT] Questions inventées pour s'entraîner sur les modules 1.1 à 3.2.

1. On dimensionne le TBC d'aubes qui seront fabriquées l'an prochain. Nature de l'incertitude sur l'épaisseur ?

2. On prend une aube précise sur la chaîne. Nature de l'incertitude sur son épaisseur ?

3. On mesure cette épaisseur avec un instrument dont on sait qu'il existe une version plus précise. L'erreur de mesure est-elle aléatoire ou épistémique ?

4. On estime la loi de l'épaisseur à partir de 100 aubes. Quelles sources d'incertitude, et comment les réduire ?

5. Le modèle thermomécanique ne représente pas l'écoulement de l'air autour de l'aube. Quelle source, où apparaît-elle, quelle nature ?

6. Comment estimer la conductivité thermique du TBC, paramètre du modèle ?

7. Pourquoi ne peut-on pas calibrer θ_{M} avec des y calculés par le modèle ?

8. Qu'apporte l'inférence bayésienne par rapport à l'optimisation ?

9. La QoI est-elle toujours une sortie directe du modèle ?

10. « Toute incertitude est épistémique. » Quelles sont les limites de cet argument selon le cours ?

11. Si une incertitude est réductible en théorie mais pas en pratique, comment le cours conseille-t-il de la traiter ?

12. Le bruit d'un capteur est-il aléatoire ou épistémique ?

13. On soupçonne une pièce d'être truquée. La probabilité de pile est-elle aléatoire ?

14. Selon l'interprétation classique, quelle est la probabilité d'obtenir un nombre pair au dé, et quelle est la limite de cette interprétation ?

15. Donne la définition fréquentiste d'une probabilité et deux de ses critiques.

16. 20 « 1 » en 100 lancers : que répondent le fréquentiste et le bayésien (prior 0,5 / 0,5) ?

17. Pourquoi deux bayésiens rationnels peuvent-ils conclure différemment avec les mêmes données ?

18. L'interprétation (fréquentiste ou bayésienne) change-t-elle le traitement de l'aléatoire ?

19. Pourquoi l'épistémique n'est-il pas « probabiliste par nature » ?

20. Que reproche la citation de Fisher au principe d'indifférence ?

21. Quelle est la différence entre un intervalle [a, b] et une loi uniforme sur [a, b] ?

22. Situe les trois approches de l'épistémique les unes par rapport aux autres.

23. Choisir un modèle non paramétrique pour les entrées réduit-il la variabilité aléatoire de X ?

24. Quelles sont les deux erreurs possibles sur la loi des entrées, et laquelle baisse avec les données ?

25. Pourquoi un histogramme bâti sur 100 aubes peut-il sous-estimer le risque de défaillance ?

26. Variabilité de X, famille de la loi, paramètres de la loi : ces trois incertitudes se chevauchent-elles ?

27. Quelle est la vraie différence entre une entrée épistémique et une entrée aléatoire face aux données ?

28. Pourquoi le cours choisit-il l'approche bayésienne ?

29. Donne un exemple d'univers discret infini et d'univers continu.

30. Au dé, que vaut P(pair ou au moins 4) ?

31. Que contient le triplet (Ω, F, P) ?

32. Deux événements exclusifs (de probabilités non nulles) sont-ils indépendants ?

33. Au dé, que vaut P(6 | pair) ?

34. Nomme les trois termes de la règle de Bayes.

35. Pourquoi une densité de probabilité peut-elle valoir plus que 1 ?

36. Deux cylindres, chacun casse avec la probabilité 0,2. Que vaut P(X ≤ 1), X = nombre de cassés ?

37. Écris la formule pratique de la variance et donne le sens du COV.

38. Une loi a une asymétrie positive. Où est sa queue longue, et son pic ?

39. Que mesure la kurtosis, et que vaut-elle pour une loi normale ?

40. Comment obtient-on la densité marginale de X à partir de f_XY ?

41. ρ_XY = 0 : X et Y sont-elles indépendantes ?

42. Que fait la transformation Z = Φ⁻¹[F_X(X)] ?

43. Différence entre Nataf et Rosenblatt ?

44. Qu'est-ce qu'un processus stationnaire au sens faible ?

45. À quoi sert l'hypothèse d'ergodicité ?

46. Que représente la densité spectrale de puissance ?

47. Météo : α = 0,7, β = 0,4. Quelle proportion de jours de pluie à long terme ?

48. Qu'est-ce que la propagation d'incertitude ?

49. Quel est l'avantage et l'inconvénient de Monte Carlo ?

50. À quoi sert un modèle de substitution ?

51. Taylor ordre 1, une variable : moyenne et variance de Y = f(X) ?

52. Pour la variance de Y à plusieurs entrées, que faut-il connaître sur X ?

53. X normale centrée réduite, Y = X². Que prédit Taylor à l'ordre 1, et quelle est la vérité ?

54. Pourquoi la loi normale est-elle si importante en pratique ?

55. X ~ N(μ, σ). Comment calculer P(X ≤ x) ?

56. Y1 et Y2 normales indépendantes, d'écarts-types 3 et 4. Écart-type de Y1 + Y2 ?

57. Quand préférer une lognormale à une normale ?

58. Moyenne et variance d'une uniforme sur [a, b] ?

59. À quoi sert surtout la loi Beta ?

60. Que signifie « l'exponentielle est sans mémoire » ?

61. Moyenne et variance d'une binomiale (n, p) et d'une Poisson (λ) ?

### Réponses

1. Aléatoire : on raisonne sur des aubes futures, chacune sera un tirage au hasard.

2. Épistémique : l'épaisseur a une vraie valeur, qu'on peut mesurer.

3. Épistémique, car on pourrait la réduire avec un meilleur instrument. Si l'erreur était un bruit impossible à réduire, elle serait aléatoire, et on aurait alors les deux types à la fois.

4. Forme de la loi (2a) et paramètres de la loi (3), toutes deux épistémiques : mesurer 1 000 aubes au lieu de 100 les réduit.

5. Forme du modèle du système (2b) ; elle est rangée dans ε ; épistémique, car on peut améliorer la modélisation de l'écoulement.

6. Par des expériences répétées qui mesurent la chaleur transmise à travers le TBC dans des conditions connues : ce sont des paires (x, y) obtenues sur une partie du système.

7. On calibrerait le modèle sur lui-même ; il faut des sorties réellement observées.

8. L'optimisation donne une seule valeur par paramètre ; le bayésien donne directement l'incertitude sur les paramètres.

9. Non : elle peut être calculée à partir de la sortie (par exemple la température maximale à partir du champ de températures).

10. Il ne vaut que pour les systèmes physiques : il est faux pour les systèmes quantiques et pour le comportement humain ou animal.

11. Comme aléatoire : c'est un choix du modélisateur, qui décide ce qu'il espère réduire.

12. Les deux : son niveau peut souvent être réduit (épistémique), ses fluctuations sont du hasard (aléatoire).

13. Non, épistémique : c'est une vraie valeur fixe, qu'on peut estimer en lançant beaucoup. Chaque lancer, lui, reste aléatoire.

14. 3/6 = 0,5 (issues favorables / issues possibles). Elle ne marche que s'il y a symétrie entre les issues, grâce au principe d'indifférence.

15. P(A) = lim n_a / n quand n → ∞. Critiques : une infinité d'essais est impossible ; en nombre fini les résultats changent d'une série à l'autre ; elle ne peut pas représenter un manque de connaissance (épistémique).

16. Fréquentiste : P(1) = 1/5, sans pouvoir dire si le dé est équilibré. Bayésien : P(équilibré) = 0,579, P(pipé) = 0,421 après mise à jour.

17. Parce qu'ils partent de priors différents ; le résultat est très sensible au prior, et le choix du prior reste une question ouverte.

18. Fondamentalement non : on utilise les probabilités dans les deux cas ; seule la pratique de l'UQ diffère.

19. Il porte sur une grandeur déterministe mais inconnue, alors que les probabilités traitent des phénomènes aléatoires.

20. « Je ne sais rien » et « je sais que les chances sont égales » donnent les mêmes probabilités alors que ce sont deux états de connaissance différents : on prétend savoir ce qu'on ne sait pas.

21. L'intervalle dit seulement quelles valeurs sont possibles ; la loi uniforme affirme en plus qu'elles sont toutes également probables.

22. Ensembles / intervalles (aucune vraisemblance, rigide) — probabilités imprécises (ensembles de lois, compromis) — bayésien (une loi précise, peut-être trop d'information).

23. Non : la variabilité est une propriété du monde réel. Le choix du modèle change seulement la qualité de sa représentation (l'incertitude 2a).

24. L'erreur de famille (2a), qui ne baisse pas si la famille est mauvaise, et l'erreur d'estimation (3), qui baisse avec les données.

25. Il ne dit rien au-delà des valeurs observées : si l'épaisseur critique est plus faible que la plus mince aube mesurée, il donne une probabilité nulle.

26. Non, elles s'emboîtent : chacune est une incertitude sur la précédente. Niveau 1 (aléatoire) : aucun remède ; niveau 2 : choisir une meilleure famille ; niveau 3 : préciser les chiffres.

27. Épistémique : une mesure fait tout disparaître d'un coup (valeur, loi, famille, paramètres). Aléatoire : les données réduisent les niveaux 2 et 3, jamais le niveau 1.

28. Pas parce qu'elle est parfaite : elle est rationnelle, rigoureuse, et traite aléatoire et épistémique avec les mêmes outils.

29. Discret infini : lancer une pièce jusqu'à obtenir pile (P, FP, FFP…). Continu : l'épaisseur d'une aube, n'importe quel réel d'un intervalle.

30. 3/6 + 3/6 − 2/6 = 4/6 : on retire l'intersection {4, 6} pour ne pas la compter deux fois.

31. L'univers, l'espace des événements (tribu) auxquels on donne une probabilité, et la mesure de probabilité P : F → [0, 1].

32. Non : si l'un se produit, l'autre est impossible, donc P(E1 | E2) = 0 ≠ P(E1). Ils sont fortement dépendants.

33. (1/6) / (1/2) = 1/3.

34. P(Ei) : prior ; P(A | Ei) : vraisemblance ; P(Ei | A) : posterior. Le dénominateur est donné par la loi des probabilités totales.

35. Parce que ce n'est pas une probabilité mais une probabilité par unité de x ; seule son aire sur un intervalle est une probabilité.

36. 0,64 + 0,16 + 0,16 = 0,96, soit 1 − P(CC) = 1 − 0,04.

37. Var(X) = E[X²] − E[X]². COV = σ / μ, une dispersion sans unité qui permet de comparer des grandeurs différentes.

38. Queue longue à droite, pic à gauche de la moyenne.

39. Le poids des queues, donc la fréquence des valeurs extrêmes ; 3 pour la normale (excès = 0).

40. En intégrant f_XY(x, y) sur toutes les valeurs de y.

41. Pas forcément : ρ ne mesure que le lien linéaire (exemple Y = X² avec X normale centrée).

42. Elle envoie x vers le z de la loi normale standard qui a la même probabilité d'être dépassé par en dessous : elle conserve les probabilités.

43. Nataf : marginales et corrélations seulement, dépendance supposée gaussienne, distorsion de corrélation. Rosenblatt : loi conjointe complète, transformation en cascade par les conditionnelles.

44. Moyenne constante et autocorrélation qui ne dépend que de l'écart τ entre deux instants.

45. À estimer les propriétés du processus avec une seule réalisation longue, par moyenne temporelle, au lieu de nombreuses réalisations.

46. La transformée de Fourier de l'autocorrélation : la répartition de la variance (ou de E[X²]) entre les fréquences.

47. π = β / (1 + β − α) = 0,4 / 0,7 = 4/7 ≈ 0,571.

48. Déterminer la loi (ou au moins les moments) de la sortie Y = G(X) à partir de la loi des entrées X.

49. Robuste (non-linéarités, discontinuités, convergence indépendante de la dimension) mais lent : erreur en 1/√N.

50. À remplacer un modèle coûteux par une approximation rapide, pour pouvoir faire beaucoup de simulations de Monte Carlo.

51. μ_Y ≈ f(μ_X) et Var(Y) ≈ f ′(μ_X)² Var(X).

52. La matrice de covariance complète, y compris les corrélations entre entrées.

53. Ordre 1 : μ_Y = 0, Var(Y) = 0, car la pente est nulle en 0. Vérité : μ_Y = 1, Var(Y) = 2.

54. Par le théorème central limite : une somme de nombreuses variables indépendantes tend vers une normale, quelles que soient leurs lois.

55. En standardisant : P(X ≤ x) = Φ((x − μ)/σ), lu dans une table de la loi normale standard.

56. On additionne les variances : 9 + 16 = 25, donc écart-type 5 (et pas 7).

57. Pour une grandeur strictement positive, asymétrique, issue d'effets multiplicatifs (résistance, charge, durée de vie).

58. (a + b)/2 et (b − a)²/12.

59. À modéliser une probabilité inconnue p, sur [0, 1] ; c'est le prior conjugué de la binomiale.

60. Le temps restant avant l'événement ne dépend pas du temps déjà écoulé.

61. Binomiale : np et np(1 − p). Poisson : λ et λ.

### Mots anglais du cours

*aleatory* → aléatoire  ·  *epistemic* → épistémique  ·  *basic variables* → variables de base  ·  *derived quantities /* *QoI* → grandeurs dérivées / quantités d'intérêt  ·  *black box* → boîte noire  ·  *uncertainty propagation* → propagation d'incertitude  ·  *model-form uncertainty* → incertitude de forme du modèle  ·  *parameter* *uncertainty* → incertitude sur les paramètres  ·  *parametric / non-parametric* → paramétrique / non paramétrique  ·  *under-resolved* → sous-résolu  ·  *stochastic* → stochastique (régi par le hasard)  ·  *objective* *function* → fonction objectif  ·  *Bayesian inference* → inférence bayésienne  ·  *PDF / CDF* → densité de probabilité / fonction de répartition  ·  *bias* → biais  ·  *thermal barrier coating (TBC)* → barrière thermique  · *turbine blade* → aube de turbine  ·  *assembly line* → chaîne de fabrication  ·  *thermal conductivity* → conductivité thermique  ·  *deflection* → flèche  ·  *corrosion pit* → piqûre de corrosion  ·  *classical interpretation* → interprétation classique  ·  *principle of indifference* → principe d'indifférence  ·  *relative frequency /* *long-run frequency* → fréquence relative / fréquence à long terme  ·  *prior (belief)* → croyance a priori, prior  · *fair / weighted die* → dé équilibré / pipé  ·  *subjectivist / objectivist* → subjectiviste / objectiviste  ·  *mutually* *exclusive* → mutuellement exclusifs  ·  *hierarchical Bayesian / pre-prior* → bayésien hiérarchique / pré-prior  · *set theory & intervals* → théorie des ensembles et intervalles  ·  *imprecise probabilities* → probabilités imprécises  ·  *p-box* → boîte de probabilité  ·  *fuzzy sets* → ensembles flous  ·  *evidence theory* → théorie de l'évidence  ·  *possibility theory* → théorie des possibilités  ·  *moments* → moments (moyenne, variance…)  · *experiment / outcome* → expérience / issue  ·  *sample space* → univers  ·  *event* → événement  ·  *union /* *intersection* → union / intersection  ·  *empty set / null set* → ensemble vide  ·  *complement* → complément, contraire  ·  *countable / denumerable* → dénombrable  ·  *event space / σ-field* → tribu, σ-algèbre  ·  *probability* *measure* → mesure de probabilité  ·  *probability space / triple* → espace probabilisé  ·  *non-negativity / unit* *measure* → positivité / masse unité  ·  *conditional probability* → probabilité conditionnelle  ·  *independent* *events* → événements indépendants  ·  *law of total probability* → loi des probabilités totales  ·  *Bayes' rule* → règle de Bayes  ·  *likelihood* → vraisemblance  ·  *posterior* → loi a posteriori  ·  *random variable* → variable aléatoire  ·  *PMF* → fonction de masse  ·  *expectation / expected value* → espérance  ·  *mean square* → moyenne quadratique  ·  *standard deviation* → écart-type  ·  *coefficient of variation (COV)* → coefficient de variation  ·  *skewness* → asymétrie  ·  *kurtosis / excess kurtosis* → kurtosis / excès de kurtosis  ·  *random* *vector* → vecteur aléatoire  ·  *jointly distributed* → conjointement distribuées  ·  *joint / marginal / conditional* → conjointe / marginale / conditionnelle  ·  *covariance matrix* → matrice de covariance  ·  *correlation* *coefficient* → coefficient de corrélation  ·  *isoprobabilistic transformation* → transformation isoprobabiliste  · *correlation distortion* → distorsion de corrélation  ·  *random process / random field* → processus / champ aléatoire  ·  *sample function / realization* → réalisation  ·  *autocorrelation function* → fonction d'autocorrélation  ·  *time lag* → décalage τ  ·  *strongly / weakly stationary* → stationnaire au sens strict / faible ·  *ensemble / temporal averaging* → moyenne d'ensemble / temporelle  ·  *ergodic* → ergodique  ·  *power* *spectral density* → densité spectrale de puissance  ·  *white noise* → bruit blanc  ·  *Markov chain* → chaîne de Markov  ·  *transition probability* → probabilité de transition  ·  *limiting probability* → probabilité limite  ·  *time* *reversible* → réversible  ·  *uncertainty propagation* → propagation d'incertitude  ·  *change of variables* *theorem* → théorème de changement de variables  ·  *perturbation methods* → méthodes de perturbation  · *variance reduction* → réduction de variance  ·  *surrogate model / metamodel / emulator* → modèle de substitution, métamodèle  ·  *polynomial chaos expansion* → chaos polynomial  ·  *Gaussian process regression* → régression par processus gaussien  ·  *Taylor series expansion* → développement de Taylor  ·  *moment* *propagation* → propagation des moments  ·  *bending stress / moment* → contrainte / moment de flexion  · *neutral axis* → fibre neutre  ·  *moment of inertia* → moment quadratique  ·  *normal / Gaussian distribution* → loi normale / gaussienne  ·  *standard normal* → loi normale standard (centrée réduite)  ·  *Central Limit* *Theorem* → théorème central limite  ·  *lognormal* → lognormale  ·  *uniform* → uniforme  ·  *shape parameters* → paramètres de forme  ·  *conjugate prior* → prior conjugué  ·  *Gamma function* → fonction Gamma  ·  *rate* → taux  ·  *inter-arrival time* → temps entre deux arrivées  ·  *Bernoulli trials* → essais de Bernoulli  ·  *binomial* → binomiale  ·  *queueing theory* → théorie des files d'attente  ·  *reliability analysis* → analyse de fiabilité

## Vérification des connaissances

*QCM de fin de cours ajouté par Claude, tiré uniquement de ce cours. Les questions flash ci-dessus couvrent surtout les parties 1 à 3 ; ce QCM couvre tout le cours, en insistant sur les parties 4 à 9. Une ou plusieurs bonnes réponses par question. En dessous de 13 / 18, relis les sections des questions ratées : le bouton « Voir la réponse dans le cours » t'y emmène.*

:::qcm Vérification — Uncertainty Quantification
## Deux sortes d'incertitude
1. Quelles affirmations sur l'incertitude épistémique sont justes ?
a) Elle vient d'un manque de connaissance : la grandeur a une vraie valeur
b) Elle est réductible en principe
c) Elle peut être biaisée
d) Elle est irréductible et se décrit par des statistiques
= a,b,c · Irréductible et décrite par des statistiques : c'est l'aléatoire.
2. On dimensionne une aube qui sera fabriquée l'an prochain, puis on mesure une aube précise sortie de la chaîne. L'incertitude sur l'épaisseur est…
a) aléatoire dans les deux cas
b) aléatoire à la conception, épistémique pour l'aube précise
c) épistémique dans les deux cas
d) épistémique à la conception, aléatoire ensuite
= b · Ce n'est pas une propriété de la grandeur : population ou futur → plutôt aléatoire ; objet précis qui existe déjà → plutôt épistémique.
3. Dans le cadre \(y = M(x, θ_M)\), quelles affirmations sont justes ?
a) \(x\) sont les variables de base, directement observables
b) \(θ_M\) sont des paramètres internes au modèle, à estimer
c) \(y\) est la QoI, sortie directe ou calculée à partir de la sortie
d) La tâche principale est la propagation de l'incertitude de X vers Y
= a,b,c,d · Avec le modèle de probabilité des entrées, on a deux modèles en série.
4. Sur la loi des entrées, quelle erreur baisse avec les données ?
a) L'erreur de famille (2a)
b) L'erreur d'estimation des paramètres (3)
c) La variabilité aléatoire de X (1)
d) Aucune
= b · Les données ne réduisent pas la variabilité aléatoire ; une mauvaise famille reste mauvaise quelle que soit la quantité de données.
## Probabilités
5. Quelles affirmations sur les interprétations des probabilités sont justes ?
a) La classique ne marche que s'il y a symétrie
b) La fréquentiste définit P(A) comme la limite de \(n_a/n\) et ne représente pas l'ignorance
c) La bayésienne met à jour un prior avec les données, et elle est sensible au choix du prior
d) Le cours choisit l'approche fréquentiste pour l'épistémique
= a,b,c · Le cours choisit le bayésien : rationnel, rigoureux, un seul jeu d'outils pour tout.
6. La règle de Bayes s'écrit…
a) posterior = vraisemblance × prior / probabilité totale
b) posterior = prior / vraisemblance
c) posterior = vraisemblance + prior
d) P(A | B) = P(A) P(B)
= a · La probabilité totale au dénominateur normalise.
7. Indépendance et exclusion…
a) sont la même chose
b) diffèrent : indépendance = P(A ∩ B) = P(A) P(B) ; exclusion = A et B ne peuvent pas se produire ensemble
c) coïncident pour les événements de probabilité non nulle
d) s'appliquent seulement aux univers continus
= b · Deux événements exclusifs de probabilité non nulle sont même dépendants : savoir que l'un arrive exclut l'autre.
## Variables et lois
8. Pour une variable continue, quelles affirmations sont justes ?
a) La PDF est la dérivée de la CDF
b) Une probabilité est une aire sous la PDF
c) La densité peut dépasser 1
d) P(X = x) est égale à la densité en x
= a,b,c · En continu, P(X = x) = 0 : la densité n'est pas une probabilité.
9. La kurtosis d'une loi normale vaut…
a) 0
b) 1
c) 3
d) elle n'est pas définie
= c · La kurtosis mesure le poids des queues ; elle vaut 3 pour la normale.
10. Quelle loi est née des produits de nombreuses causes, positive et asymétrique ?
a) La normale
b) La lognormale
c) L'uniforme
d) La binomiale
= b · \(X = e^Y\) avec Y normale. La normale naît des sommes (TCL). Attention à ne pas confondre \((μ_Y, σ_Y)\) et \((μ_X, σ_X)\).
11. Quelles affirmations sur les lois usuelles sont justes ?
a) Uniforme sur [a, b] : moyenne (a + b)/2, variance (b − a)²/12
b) Poisson : moyenne = variance = λ
c) Exponentielle : sans mémoire, moyenne 1/λ
d) Beta : définie sur toute la droite réelle
= a,b,c · La Beta vit sur [0, 1] : c'est le prior conjugué d'une probabilité.
12. Une variable connue seulement par un intervalle [a, b] et une loi uniforme sur [a, b]…
a) sont équivalentes
b) diffèrent : l'intervalle dit seulement possible ou non, l'uniforme ajoute que toutes les valeurs sont également probables
c) diffèrent seulement par la variance
d) sont toutes deux fréquentistes
= b · L'uniforme, c'est l'indifférence mise en loi : une information de plus que l'intervalle.
## Vecteurs, processus, propagation
13. Corrélation et indépendance :
a) indépendance ⇒ ρ = 0
b) ρ = 0 ⇒ indépendance
c) ρ mesure une dépendance linéaire
d) ρ est compris entre −1 et 1
= a,c,d · ρ = 0 n'implique pas l'indépendance : une dépendance non linéaire peut donner ρ = 0.
14. La transformation isoprobabiliste \(Z = Φ^{-1}[F_X(X)]\) sert à…
a) ramener une variable à une normale standard
b) calculer la DSP
c) estimer un prior
d) rendre un processus stationnaire
= a · Nataf (marginales + dépendance gaussienne) et Rosenblatt (loi conjointe complète, en cascade) l'étendent aux vecteurs.
15. Un processus stationnaire et ergodique…
a) a une moyenne constante et une autocorrélation qui ne dépend que de τ
b) a une moyenne temporelle égale à la moyenne d'ensemble
c) a une DSP qui est la transformée de Fourier de l'autocorrélation
d) est forcément gaussien
= a,b,c · Rien n'impose qu'il soit gaussien.
16. Pour une chaîne de Markov de matrice P…
a) la matrice de transition à n pas est \(P^n\)
b) les probabilités limites vérifient π = πP
c) l'état suivant dépend de tout l'historique
d) les lignes de P somment à 1
= a,b,d · Une chaîne de Markov est sans mémoire : l'état suivant ne dépend que de l'état présent.
17. La méthode de Taylor à l'ordre 1 pour \(Y = f(X)\) (une variable) donne…
a) \(μ_Y ≈ f(μ_X)\) et \(\mathrm{Var}(Y) ≈ f'(μ_X)^2\,\mathrm{Var}(X)\)
b) la loi complète de Y
c) un résultat exact si le système est linéaire
d) un bon résultat même si f est fortement non linéaire
= a,c · Taylor ne donne que des moments, et il se trompe si le système est fortement non linéaire.
18. Quelle méthode de propagation est robuste mais lente ?
a) Le changement de variables
b) Taylor
c) Monte Carlo
d) Les modèles de substitution (chaos polynomial, processus gaussien)
= c · Le changement de variables est exact mais limité aux cas simples ; Taylor donne des moments pour les systèmes quasi linéaires.
:::
