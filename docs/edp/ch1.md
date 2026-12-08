# Espaces de Sobolev — le cours, du début

*EDP · 2A · Chapitre 1 — un seul fil, chaque notion naît d'un manque*

:::box
**À retenir · et en exo**

**Comment lire ce cours.** Il est fait pour être avalé module par module, pas d'un coup : un module par séance suffit. Chaque module suit toujours le même mouvement — on bute sur un manque, on construit ce qu'il faut pour le combler, et l'objet construit reçoit alors un nom. Les définitions et résultats sont encadrés ; les preuves sont réduites à « ce qui les fait marcher » et à « ce que ça donne en exo ». Ne cherche pas à tout mémoriser : suis le fil, et le fil te fera retrouver les objets tout seul.
:::

**Le fil directeur du chapitre entier.** On veut résoudre des EDP comme \(-\Delta u = f\), y compris quand la solution n'est pas lisse. On va construire, pièce par pièce, une machine à prouver l'existence d'une solution. Chaque module ajoute une pièce. À la fin, on pourra affirmer : « l'équation a une solution, unique, qui dépend continûment de la donnée » — et on saura pourquoi chaque pièce était nécessaire.

## 1. Le problème, et le mur

On veut résoudre l'équation de Poisson

\[ -\Delta u = f \quad \text{sur un domaine } \Omega \subset \mathbb{R}^d, \]

avec \(u = 0\) au bord. Concrètement : \(f\) est une source connue (une charge électrique, de la chaleur déposée, une force appliquée) et \(u\) est la réponse cherchée (le potentiel, la température d'équilibre, le déplacement). Le symbole \(\Delta u = \sum_i \partial^2_{x_i} u\) (le laplacien) mesure de combien \(u\) en un point s'écarte de la moyenne de ses voisins ; l'équation dit que cet écart est piloté partout par \(f\).

[[sim:epoisson]]

**Le manque.** La méthode classique demande une fonction \(u\) deux fois dérivable qui vérifie l'égalité en chaque point. Or les solutions physiques ne sont presque jamais deux fois dérivables.

Une charge ponctuelle crée un potentiel qui fait un pic ; deux matériaux collés créent un coin dans la solution ; une force concentrée plie une poutre avec une cassure de pente. En ces points, la dérivée seconde n'existe pas. « Vérifier l'équation en chaque point » n'a alors littéralement aucun sens pour la solution qui nous intéresse. Ce n'est pas un cas pathologique de coin de table : c'est la solution physique que la définition classique refuse.

Deux options : renoncer, ou changer ce que le mot « solution » veut dire. On change. Tout le chapitre est la mise en œuvre patiente de ce choix.

## 2. Affaiblir l'équation — et l'espace qui en découle

### On teste au lieu d'exiger

Plutôt que d'imposer l'égalité point par point, testons-la en moyenne, contre des fonctions-sondes \(v\) bien lisses qui s'annulent au bord. On multiplie l'équation par \(v\) et on intègre :

\[ \int_\Omega (-\Delta u)\, v = \int_\Omega f\, v. \]

Puis on utilise l'intégration par parties (IPP) pour faire glisser une dérivée de \(u\) vers \(v\). Le terme de bord disparaît car \(v = 0\) au bord, et il reste

\[ \int_\Omega \nabla u \cdot \nabla v = \int_\Omega f\, v \qquad \text{pour toute sonde } v. \]

Regarde ce qui a changé : à gauche, il ne reste plus qu'une dérivée de \(u\), au lieu de deux. L'équation est devenue moins exigeante — et une fonction à coin, qui possède bien une dérivée première, peut maintenant la satisfaire. C'est la **formulation faible** (ou variationnelle) de l'équation.

[[sim:esonde]]

**Le manque.** N'est-ce pas de la triche — résoudre une équation plus facile que celle qu'on voulait ?

Non, et c'est le point rassurant. Si \(u\) se trouve être lisse, l'IPP est une égalité exacte : la version faible et l'équation de départ disent alors exactement la même chose. On n'a rien changé pour les bonnes solutions ; on a seulement élargi la porte pour laisser aussi entrer celles à coin. La formulation faible est un sur-ensemble honnête de la formulation classique.

### Toujours le même geste — et ce qui fixe l'ordre de l'espace

Ce geste — multiplier par une sonde \(v\), intégrer, intégrer par parties — est le même pour toute EDP linéaire. Ce qui change d'une équation à l'autre, c'est seulement combien de dérivées l'IPP doit déplacer. Et le point crucial, celui qui piège tout le monde une fois, est que **l'IPP répartit les dérivées à parts égales** : la moitié reste sur \(u\), l'autre moitié passe sur \(v\).

Pour Poisson, \(-\Delta u = f\) a deux dérivées, toutes sur \(u\). Après une IPP, il en reste une sur \(u\) (\(\nabla u\)) et une passe sur \(v\) (\(\nabla v\)). Donc \(u\) ne doit supporter qu'une dérivée, pas deux. La règle générale suit immédiatement :

\[ \text{équation d'ordre } 2m \;\longrightarrow\; \text{formulation faible dans } H^m \]

— on met \(m\) dérivées sur \(u\) et \(m\) sur \(v\). Ne confonds pas les deux nombres : l'ordre de l'équation (\(2m\)) et l'ordre de l'espace, le \(k = m\) de \(H^k\) (ce qui reste sur \(u\)). Le \(k\) est la moitié de l'ordre de l'équation, jamais l'ordre lui-même. C'est logique : tout le rôle de l'affaiblissement était de faire descendre le nombre de dérivées exigées de \(u\).

Deux cas pour ancrer. Poisson : ordre 2, donc \(m = 1\), formulation faible dans \(H^1\) (une IPP). La poutre ou la plaque, \(u'''' = f\) (ordre 4) : \(m = 2\), deux IPP, on obtient \(\int u''v'' = \int f v\), dans \(H^2\). Et l'ancrage physique tombe juste : \(u'''' = f\) décrit une poutre qui fléchit, dont l'énergie de flexion est \(\int |u''|^2\) (la courbure au carré) ; atterrir dans \(H^2\) — où l'on contrôle \(u\), sa pente \(u'\) et sa courbure \(u''\) — est exactement l'espace où cette énergie est finie.

[[sim:eipp]]

Pour Poisson, donc, \(m = 1\) : \(u\) doit avoir une dérivée de carré intégrable. Reste à préciser dans quel espace de fonctions on travaille.

### Dans quel espace chercher u ? Pourquoi L²

Deux questions s'enchaînent : quelle famille d'espaces, puis lequel dans la famille.

**Pourquoi les \(L^p\).** La formulation faible ne manipule que des intégrales : \(\int uv\), \(\int \nabla u\cdot\nabla v\), \(\int f v\). Pour que ces quantités aient un sens, il faut des fonctions intégrables au bon exposant — c'est exactement la famille des espaces \(L^p = \{ g : \int |g|^p < \infty \}\). C'est l'apparition des intégrales qui pointe d'emblée vers les \(L^p\), et rien d'autre.

**Pourquoi \(L^2\) parmi eux.** On exige donc \(u\) et sa dérivée dans un \(L^p\) ; reste à choisir \(p\). Et là, un seul exposant se distingue : \(p = 2\) est le seul pour lequel la norme provient d'un produit scalaire,

\[ \langle f, g\rangle = \int_\Omega f g, \qquad \|f\|_{L^2} = \sqrt{\langle f, f\rangle}. \]

Un produit scalaire n'est pas un ornement : il apporte une orthogonalité (\(f \perp g\) quand \(\langle f, g\rangle = 0\)) et, avec elle, une projection — tout point admet une « ombre » unique sur un sous-espace, le point le plus proche. Aucun autre \(L^p\) n'a cela.

[[sim:eproj]]

:::box
[A] **Concrètement, à quoi sert cette projection dans le cours ?**

Dire « on prend \(L^2\) parce que la projection y est unique » ne convainc pas tant qu'on ne voit pas *où* on s'en sert. Voici les trois endroits, du plus direct au plus caché.

**1. La projection, c'est littéralement la résolution de Poisson.** Note \(\langle u, v\rangle = \int\nabla u\cdot\nabla v\) (un produit scalaire sur \(H^1_0\), grâce à Poincaré, module 4) et \(L(v) = \int f v\). Si \(u\) est la solution, un calcul d'une ligne donne, pour tout \(v\) :
\[ E(v) = \tfrac12\langle v, v\rangle - L(v) = \tfrac12\|v - u\|^2 - \tfrac12\|u\|^2 . \]
L'énergie d'un candidat \(v\), c'est donc (à une constante près) **sa distance à la solution**. Minimiser l'énergie sur un ensemble de candidats, c'est chercher dans cet ensemble le point le plus proche de \(u\) : une projection. Sur tout \(H^1_0\), le plus proche de \(u\), c'est \(u\) lui-même ; sur un sous-espace plus petit, c'est son ombre.

**2. L'unicité de la projection, c'est l'unicité de la solution.** S'il y avait deux points « les plus proches » (le segment rouge du schéma en \(p = \infty\)), il y aurait deux minimiseurs de l'énergie, donc deux champs de température d'équilibre pour un même chauffage \(f\). Physiquement absurde, mathématiquement : problème mal posé. L'unicité n'est pas un luxe, c'est « une seule réponse à la question posée ».

**3. L'angle droit fabrique la solution (le moteur de Lax–Milgram).** L'équation faible demande un \(u\) tel que \(\langle u, v\rangle = L(v)\) pour tout \(v\) : on cherche un vecteur qui « représente » la forme \(L\). Pour le trouver, on regarde les \(v\) que \(L\) envoie sur 0 (un hyperplan \(K\)), on projette un point quelconque sur \(K\), et l'écart entre le point et son ombre est un vecteur **perpendiculaire** à \(K\) : c'est la direction de \(u\), qu'il suffit de mettre à la bonne longueur. C'est le théorème de Riesz, et Lax–Milgram n'en est qu'une version élargie. Sans angle droit, pas de vecteur perpendiculaire au noyau, et la construction n'a rien sur quoi s'appuyer.

**Et plus tard :** au chapitre 3, la solution numérique \(u_n\) (éléments finis) est exactement la projection de \(u\) sur l'espace des fonctions affines par morceaux, pour ce même produit scalaire. C'est ce qui garantit que l'ordinateur rend la *meilleure* approximation possible dans cet espace (lemme de Céa).

**Une précision honnête, que le schéma montre.** En \(p = 1{,}5\) ou \(p = 4\), le point le plus proche est lui aussi unique. Ce qui n'existe qu'en \(L^2\), c'est l'**angle droit** : le segment de P à son ombre est perpendiculaire au sous-espace. C'est lui qui sert aux points 1 et 3 (l'identité de l'énergie et la construction de Riesz reposent sur le produit scalaire). L'unicité en découle ; le vrai cadeau de \(L^2\), c'est l'orthogonalité.
:::

[[sim:eprojkid]]

**Pourquoi cette géométrie est vitale.** Parce que c'est elle qui fait exister les solutions. Pour l'équation-modèle du cours, \(-\Delta u = f\), l'image est même très concrète : résoudre revient à minimiser une énergie \(E(u) = \frac12\int|\nabla u|^2 - \int f u\), et minimiser dans un espace géométrique, c'est trouver le point le plus proche — une projection, qui n'existe que grâce à l'orthogonalité (dans \(L^1\), \(L^\infty\), \(L^3\), le « plus proche » peut manquer ou ne pas être unique, et tout l'argument s'effondre). Une nuance importante, qu'on précisera au module 6 : cette image « projection/minimisation » ne vaut que pour les équations symétriques comme Poisson. Le socle qui sert dans tous les cas n'est pas la projection elle-même, mais l'ingrédient qui la porte — le produit scalaire (orthogonalité + complétude = Hilbert) : c'est lui qui garantit l'existence, par projection quand l'équation est symétrique, par le théorème de Lax–Milgram en général. Retiens donc : on choisit \(L^2\) pour sa structure géométrique, et c'est elle qui fait exister la solution ; la projection en est la lecture la plus intuitive, exacte pour l'équation-modèle du chapitre.

[[sim:eenergie]]

On vient de définir, par pure nécessité, l'espace des fonctions dont la fonction et les dérivées vivent dans \(L^2\). C'est l'espace de Sobolev \(H^k\).

:::box
**Définition — les espaces \(H^k(\Omega)\)**

Pour un entier \(k \ge 0\),

\[ H^k(\Omega) = \left\{ u \in L^2(\Omega) : \partial^\alpha u \in L^2(\Omega) \text{ pour tout } |\alpha| \le k \right\}, \]

les dérivées étant prises au sens faible (défini juste après). Muni du produit scalaire \(\langle u, v\rangle_{H^k} = \sum_{|\alpha|\le k}\int_\Omega \partial^\alpha u\, \partial^\alpha v\), c'est un espace préhilbertien. Le cas de loin le plus utile est \(H^1\) : les fonctions dont la fonction et le gradient sont \(L^2\).
:::

\(H^k\) n'est pas tombé du ciel : c'est le plus petit espace qui (i) laisse entrer les fonctions à coin, (ii) donne un sens à l'intégrale de la formulation faible, et (iii) porte une géométrie hilbertienne.

### « Dérivée » de quoi, au juste ? La dérivée faible

Une fonction à coin n'a pas de dérivée classique au coin. On la définit alors par la seule chose qui survit au coin : la formule d'intégration par parties elle-même.

:::box
**Définition — dérivée faible**

On dit que \(g \in L^2(\Omega)\) est la dérivée faible de \(u\) (selon \(x_i\)) si

\[ \int_\Omega g\,\varphi = -\int_\Omega u\, \partial_{x_i}\varphi \qquad \text{pour toute fonction test } \varphi \in \mathcal{D}(\Omega). \]

C'est l'IPP « retournée en définition » : on décrète que \(g\) joue le rôle de \(\partial_{x_i} u\) parce qu'elle vérifie l'identité que vérifierait une vraie dérivée. (Formellement, c'est la dérivée au sens des distributions, quand elle est une fonction \(L^2\).)
:::

[[sim:efaible]]

:::box
**Définition — fonction à coin**

Une fonction \(u\) présente un coin en un point \(x_0\) si elle est continue en \(x_0\) (pas de saut : les deux morceaux se recollent en valeur), mais que sa pente y change brusquement — les dérivées à gauche et à droite de \(x_0\) existent mais diffèrent. C'est le pli d'une feuille de papier pliée : la feuille reste d'un seul tenant, mais sa direction bascule net au pli. Il ne faut pas confondre avec un saut, où c'est la fonction elle-même qui est discontinue (elle « téléporte » d'une valeur à une autre, comme la fonction de Heaviside).
:::

L'exemple à garder gravé, celui qui résume tout le mécanisme, est la fonction à coin de référence \(u(x) = |x|\) : le graphe est continu — une seule courbe sans trou — mais la pente bascule instantanément de \(-1\) à \(+1\) en \(x = 0\) : c'est le coin, visible comme la pointe du « V ».

\[ u(x) = |x| \text{ sur } ]-1,1[ : \quad u' = \operatorname{sgn}(x) \in L^2 \Rightarrow u \in H^1, \quad \text{mais} \quad u'' = 2\delta \notin L^2 \Rightarrow u \notin H^2. \]

La dérivée de \(|x|\) est la fonction sgn (un saut de pente, mais une vraie fonction de \(L^2\)) : donc \(|x|\) est dans \(H^1\). En revanche sgn saute, et dériver un saut fait apparaître un \(\delta\) de Dirac (une masse ponctuelle, pas une fonction) : donc \(|x|\) n'est pas dans \(H^2\). Retiens la règle : **un coin coûte exactement une dérivée, un saut en coûte une de plus.**

[[sim:ecoin]]

### Une propriété vitale : H^k est complet

Notre plan sera de construire la solution comme limite d'une suite de fonctions de plus en plus proches de la vraie solution. Pour que ce plan tienne, il faut que les limites restent dans l'espace : que \(H^k\) soit complet (toute suite de Cauchy y converge). Un espace de Hilbert, c'est précisément un préhilbertien complet — et \(H^k\) en est un.

C'est ici que se referme la raison de choisir \(L^2\) : la géométrie seule ne suffit pas. L'argument de projection (module 6) fabrique une suite qui devrait converger vers la solution ; encore faut-il que sa limite existe dans l'espace. La géométrie fournit la projection, la complétude fournit la limite — et le mariage des deux porte un nom : c'est la définition même d'un espace de Hilbert. \(L^2\) est le seul \(L^p\) à être un Hilbert ; voilà pourquoi tout Sobolev est bâti sur lui. \(H^k\) n'est rien d'autre que \(L^2\) plus le contrôle des dérivées, en conservant la structure hilbertienne à chaque étage — justement pour ne jamais perdre la projection en route.

:::box
**Résultat — \(H^k(\Omega)\) est un espace de Hilbert**

Muni de son produit scalaire, \(H^k(\Omega)\) est complet.
:::

:::box
**L'idée de la preuve (ce qui la fait marcher)**

Le squelette, réutilisable pour tout espace de ce type. Une suite de Cauchy dans \(H^k\) est de Cauchy dans \(L^2\) pour la fonction et pour chaque dérivée (car \(\|\cdot\|_{L^2} \le \|\cdot\|_{H^k}\)). Comme \(L^2\) est complet, on récupère des limites \(u\) et \(g_\alpha\). Reste le seul point délicat : vérifier que \(g_\alpha\) est bien \(\partial^\alpha u\). On le fait dans un espace plus faible (les distributions) où dériver et passer à la limite commutent ; l'unicité de la limite y donne \(g_\alpha = \partial^\alpha u\). En un mot : les limites existent grâce à la complétude de \(L^2\) ; elles se recollent grâce à la souplesse des distributions.
:::

:::box
**À retenir · et en exo**

**À retenir.** La formulation faible = trois gestes : multiplier par \(v\), intégrer, IPP — toujours les mêmes, pour toute EDP linéaire. L'IPP répartit les dérivées à parts égales : équation d'ordre \(2m\) → espace \(H^m\) (\(m\) dérivées sur \(u\), \(m\) sur \(v\)). Le \(k = m\) de l'espace est la moitié de l'ordre de l'équation, pas l'ordre lui-même. Pour Poisson (\(2m = 2\)) : \(H^1\). Le choix de \(L^2\) n'est pas arbitraire : les intégrales imposent la famille \(L^p\), et \(L^2\) en est le seul membre à porter un produit scalaire (donc une projection) et à être complet — le seul \(L^p\) qui soit un Hilbert, ce qui rend l'existence démontrable. La dérivée faible est l'IPP retournée en définition. Exemple-étalon : \(|x| \in H^1 \setminus H^2\).

**En exo.** Dès qu'un énoncé dit « formulation variationnelle » ou « solution faible », c'est ce premier geste ; repère d'abord l'ordre \(2m\) de l'équation, il te donne \(H^m\) et le nombre d'IPP à faire. Pour montrer \(u \in H^1\), on calcule la dérivée faible et on vérifie qu'elle est dans \(L^2\) ; un saut de \(u\) (et non un simple coin) fait surgir un \(\delta\) et disqualifie. Pour la complétude, on ne réécrit pas la preuve : on récite le squelette « limites dans \(L^2\), recollées chez les distributions ».
:::

## 3. Dire « nul au bord » : l'espace \(H^k_0\)

### Pourquoi une condition au bord ? Parce que l'équation seule ne choisit personne

Avant de dire comment imposer \(u = 0\) au bord, il faut voir pourquoi on n'a pas le choix. La raison est brutale : sans condition au bord, l'équation possède une infinité de solutions. Elle ne détermine rien à elle seule.

Le cas le plus simple le montre en une ligne. Sur \(]0,1[\), cherchons les \(u\) vérifiant \(-u'' = 0\) : ce sont toutes les droites \(u(x) = ax + b\), pour \(a, b\) quelconques. L'équation dit « pas de courbure », mais ne dit pas quelle droite : deux degrés de liberté restent indéterminés. C'est général — une équation d'ordre 2 contraint la forme de \(u\) à l'intérieur, mais laisse libres ses valeurs de référence. La condition au bord est exactement l'information manquante qui épingle une solution : imposer \(u(0) = u(1) = 0\) ne laisse survivre que \(u \equiv 0\). Le problème devient bien posé.

[[sim:ebord]]

Ce n'est pas un artifice de calcul, c'est la physique. Une membrane (film de savon, tambour) est forcément accrochée à un contour : \(u = 0\) au bord signifie « fixée à zéro sur le cadre ». Sans dire où elle est accrochée, « quelle forme prend-elle ? » n'a pas de réponse — elle pourrait flotter à n'importe quelle hauteur. Pour la chaleur, la solution intérieure dépend de ce qu'on impose aux murs (radiateurs, fenêtres). Le bord est l'interface entre le domaine et le reste du monde : l'équation gère l'intérieur, la condition au bord encode comment l'extérieur agit sur le système. Un domaine sans condition au bord est un système coupé du monde, qui n'a pas de réponse unique.

Une nuance, pour être honnête. On n'est pas obligé de choisir Dirichlet (\(u = 0\) au bord) : on peut imposer Neumann (le flux \(\partial_n u\) au bord), ou des conditions mixtes. Ce dont on ne peut jamais se passer, c'est d'une information au bord. Dirichlet est simplement la plus simple et la plus fréquente ; on la prend comme fil conducteur.

C'est aussi pourquoi ce module n'est pas un détail technique : la condition de Dirichlet est ce qui fera marcher toute la suite. Elle nous place dans l'espace \(H^k_0\) (ci-dessous), le seul où l'inégalité de Poincaré (module 4) est vraie, donc le seul où la forme \(\int\nabla u\cdot\nabla v\) est coercive, donc le seul où Lax–Milgram (module 6) donne l'existence. Retire la condition au bord et cette chaîne s'effondre dès la première marche : la constante non nulle qu'on ne peut plus exclure est exactement le degré de liberté \(b\) de l'exemple \(-u'' = 0\) — l'indétermination revient, sous forme mathématique.

### Comment l'imposer à un objet sans valeur au bord

**Le manque.** La formulation faible a besoin de la condition \(u = 0\) au bord (c'est la condition de Dirichlet). Mais une fonction de \(L^2\) n'a pas de valeur au bord : le bord est de mesure nulle, on peut changer \(u\) dessus sans changer sa classe dans \(L^2\). Comment imposer « \(u = 0\) au bord » à un objet qui n'a pas de valeur au bord ?

Cette phrase, « pas de valeur au bord », mérite qu'on s'y arrête, car elle est déroutante. La raison profonde est que **un élément de \(L^2\) n'est pas une fonction, mais une classe d'équivalence de fonctions**. On y décrète que deux fonctions égales presque partout (partout sauf sur un ensemble de mesure nulle — un point, une courbe, une surface) sont le même élément. C'est le prix de la géométrie hilbertienne : \(L^2\) ne connaît les fonctions que par leurs intégrales, et une intégrale ne voit pas ce qui se passe sur un ensemble négligeable (changer \(f\) en un seul point ne change aucune intégrale).

Une opération n'a alors de sens sur \(L^2\) que si elle donne le même résultat pour tous les représentants d'une classe — on dit qu'elle « passe au quotient ». L'intégrale passe le test. Mais « lire la valeur au bord » échoue : le bord \(\partial\Omega\) est de mesure nulle (une surface de dimension \(d-1\) dans un volume de dimension \(d\)), donc on peut changer un représentant uniquement sur le bord sans quitter sa classe. Deux représentants du même \(u \in L^2\) peuvent ainsi afficher des valeurs au bord différentes : la valeur au bord dépend du représentant, pas de l'élément. Elle n'est donc pas définie sur \(L^2\). (Image en 1D : la fonction nulle et « nulle partout sauf \(u(0) = 1000\) » sont le même élément de \(L^2(]0,1[)\) ; laquelle vaut 0 au bord ? la question n'a pas de réponse.)

[[sim:eclasse]]

C'est précisément ce que \(H^1\) réparera plus loin : imposer \(u' \in L^2\) force chaque classe à contenir un unique représentant continu, canonique, dont on pourra lire la valeur au bord sans ambiguïté (c'est l'opérateur de trace, module 5). \(L^2\) n'a pas de représentant privilégié ; \(H^1\) en a un. En attendant, on contourne le problème autrement.

L'astuce est de contourner le problème par approximation. Les fonctions \(C^\infty\) à support compact — notées \(\mathcal{D}(\Omega)\) — sont, par construction, nulles près du bord (leur support est un compact strictement intérieur à \(\Omega\)). Ce sont des fonctions « manifestement nulles au bord ».

Encore faut-il qu'elles habitent \(H^k\), pour qu'on puisse les y fermer — et c'est le support compact qui l'assure. Une \(\varphi \in \mathcal{D}(\Omega)\) est continue à support compact, donc bornée, disons \(|\varphi| \le M\) sur son support \(K\) ; alors \(\int_\Omega |\varphi|^2 = \int_K |\varphi|^2 \le M^2 |K| < \infty\), donc \(\varphi \in L^2\). Et comme \(\varphi\) est \(C^\infty\), chacune de ses dérivées \(\partial^\alpha\varphi\) est encore \(C^\infty\) à support compact, donc dans \(L^2\) par le même argument. Bref, \(\mathcal{D}(\Omega) \subset H^k(\Omega)\) pour tout \(k\) : le support compact, en rendant tout borné et intégrable, fait entrer les fonctions test dans tous les espaces de Sobolev.

On définit alors l'espace des fonctions « nulles au bord » comme celles qu'on peut approcher par de telles fonctions.

:::box
**Définition — les espaces \(H^k_0(\Omega)\)**

\(H^k_0(\Omega)\) est l'adhérence (la fermeture) de \(\mathcal{D}(\Omega)\) dans \(H^k(\Omega)\) : une fonction \(u\) est dans \(H^k_0\) s'il existe une suite \(\varphi_n \in \mathcal{D}(\Omega)\) avec \(\varphi_n \to u\) pour la norme de \(H^k\). Moralement : \(H^k_0\) = « les fonctions de \(H^k\) qui s'annulent au bord » (et dont les dérivées jusqu'à l'ordre \(k-1\) s'annulent aussi).
:::

[[sim:eadherence]]

On a défini « nul au bord » sans jamais parler de valeur au bord : uniquement par la possibilité d'être limite de fonctions qui, elles, sont clairement nulles au bord. C'est une manière très fréquente en analyse de définir une propriété par clôture.

### Ce qu'on voit selon l'espace — et ce que \(H^k_0\) est vraiment

Un point qui déroute, et qu'il vaut la peine de fixer : selon l'espace où l'on se place, on ne « voit » pas les mêmes objets.

**Le prisme de lecture.** Les fonctions concrètes existent toujours ; l'espace décide seulement quand deux fonctions comptent comme la même. Sous \(\mathcal{D}(\Omega)\), aucune identification : on voit des fonctions individuelles, nues. Sous \(L^2\) et sous \(H^k\), on regarde avec les mêmes lunettes — l'égalité presque partout — donc on voit des classes d'équivalence, pas des fonctions. \(H^k\) n'annule pas le quotient de \(L^2\) : il ajoute seulement une exigence (la classe doit avoir ses dérivées dans \(L^2\)) et une façon de mesurer (la norme \(H^k\)). Passer de \(\mathcal{D}\) à \(H^k\), c'est donc passer de fonctions nues à des classes.

**Ce passage ne perd rien.** Deux fonctions test distinctes ne tombent jamais dans la même classe. En effet, si \(\varphi = \psi\) presque partout, alors \(h = \varphi - \psi\) est continue et nulle presque partout ; or une fonction continue non nulle en un point l'est sur toute une petite boule autour (par continuité), et une boule a un volume strictement positif, donc non négligeable. « Continue » et « non nulle seulement sur du négligeable » sont incompatibles : \(h = 0\) partout, soit \(\varphi = \psi\). Le plongement \(\mathcal{D} \hookrightarrow H^k\) est donc injectif — une copie fidèle. Chaque classe issue d'une fonction test contient un unique représentant continu (la fonction test elle-même) ; une classe de \(H^k\) prise au hasard, elle, n'en a pas forcément.

**Ce que \(H^k_0\) est vraiment.** Attention à ne pas surinterpréter le « moralement, nul au bord » de la définition. \(H^k_0\) est, littéralement, l'adhérence de \(\mathcal{D}\) dans \(H^k\) — une construction par le bas : on part de fonctions manifestement nulles au bord, on ajoute toutes leurs limites au sens \(H^k\). Ce n'est pas une intersection, et ce n'est pas « on garde dans \(H^k\) les fonctions qui s'annulent au bord » : cette dernière description est impossible à ce stade, puisque la valeur au bord n'est pas encore définie. L'égalité

\[ H^1_0(\Omega) = \left\{ u \in H^1(\Omega) : \text{trace de } u \text{ nulle au bord} \right\} \]

est un théorème, pas la définition : on le démontrera au module 5, une fois l'opérateur de trace construit, en exploitant sa continuité (la trace passe à la limite, donc une limite de fonctions à trace nulle a une trace nulle). On l'admet pour l'instant. Autrement dit : la définition disponible tout de suite est l'adhérence ; la lecture « nul au bord » est la récompense qu'on décroche plus tard, et il faut la prouver, pas la lire dans la construction.

**Le manque.** Est-ce que \(H^k_0\) est vraiment plus petit que \(H^k\), ou est-ce le même espace déguisé ?

Cela dépend crucialement du domaine, et c'est instructif.

- Sur \(\mathbb{R}^d\) tout entier (pas de bord) : \(\mathcal{D}(\mathbb{R}^d)\) est dense dans \(H^k(\mathbb{R}^d)\), donc \(H^k_0(\mathbb{R}^d) = H^k(\mathbb{R}^d)\). Sans frontière, « nul au bord » ne contraint rien.
- Sur un domaine borné : \(\mathcal{D}(\Omega)\) n'est pas dense dans \(H^k(\Omega)\), donc \(H^k_0(\Omega) \subsetneq H^k(\Omega)\), strictement. Témoin le plus simple : la fonction constante \(u \equiv 1\) est dans \(H^1(\Omega)\) (elle et son gradient nul sont \(L^2\)), mais elle vaut 1 au bord, pas 0 : elle n'est pas dans \(H^1_0(\Omega)\).

La présence d'un bord crée donc une vraie distinction : \(H^1_0\) (Dirichlet) est un sous-espace strict de \(H^1\).

:::box
**À retenir · et en exo**

**À retenir.** Pourquoi une condition au bord : sans elle, l'équation a une infinité de solutions (ex. \(-u'' = 0\) donne toutes les droites \(ax + b\)) — elle fixe la forme intérieure, pas l'ancrage ; le bord encode l'action du monde extérieur. Une condition est indispensable ; Dirichlet (\(u = 0\)) est la plus simple, Neumann (flux imposé) une alternative. \(\mathcal{D}(\Omega) \subset H^k\) (support compact ⇒ borné ⇒ intégrable, dérivées comprises). Sous \(\mathcal{D}\) on voit des fonctions individuelles ; sous \(L^2\) et \(H^k\), des classes (même quotient « presque partout »), et le plongement \(\mathcal{D} \hookrightarrow H^k\) est fidèle (injectif). \(H^k_0\) = fermeture des fonctions test dans \(H^k\) = « nul au bord », défini par approximation et non par valeur ponctuelle. Nuance clé : « \(H^k_0\) = fonctions à trace nulle » est un théorème (module 5), pas la définition, et surtout pas une intersection. Sur \(\mathbb{R}^d\) : \(H^k_0 = H^k\). Sur un borné : \(H^k_0 \subsetneq H^k\) (la constante 1 est le contre-exemple réflexe).

**En exo.** Pour placer une condition de Dirichlet, on travaille dans \(H^1_0\). Ne jamais prolonger par densité une identité vraie sur \(\mathcal{D}(\Omega)\) à \(H^1(\Omega)\) tout entier sur un borné : elle ne vaut que sur \(H^1_0\). Si tu vois « \(u\) nulle au bord » + « \(\Omega\) borné », tu es dans \(H^1_0\), et l'inégalité de Poincaré (module suivant) devient disponible.
:::

## 4. Contrôler la fonction par sa dérivée : l'inégalité de Poincaré

**Où en est-on ?** On a mis l'équation sous forme faible ; on veut maintenant prouver qu'une solution existe. L'outil sera Lax–Milgram (module 6), mais il ne s'enclenche que si une certaine quantité — l'énergie — se comporte bien. Ce module fabrique exactement cette bonne conduite.

**Le manque.** La formulation faible ne travaille qu'avec une seule quantité, l'énergie du gradient \(\int_\Omega |\nabla u|^2\) (celle qui apparaît à gauche de \(\int\nabla u\cdot\nabla v = \int f v\)). On aimerait qu'elle contrôle toute la fonction : que « énergie petite » entraîne « fonction petite ». Or c'est faux en général. Le contre-exemple est brutal : une fonction constante \(u \equiv 5\) a un gradient nul partout, donc une énergie nulle — et pourtant elle vaut 5 partout, elle n'est pas petite. Énergie zéro, fonction non nulle : le lien est cassé.

La racine du problème : le gradient ne voit pas les constantes. Deux fonctions qui diffèrent d'une constante ont le même gradient ; le gradient perd donc l'information du « niveau » global de \(u\), et ne peut pas, à lui seul, contrôler sa taille. Tant qu'on autorise ce « niveau » libre, contrôler l'énergie ne dit rien sur \(u\) — comme un volant débranché des roues.

La parade est de retirer les constantes du jeu, et c'est précisément ce que fait l'annulation au bord : la seule constante qui vaut 0 au bord est la constante nulle. En se plaçant dans \(H^1_0\) (nul au bord) sur un domaine borné, le contre-exemple \(u \equiv 5\) est éliminé d'office — il ne vaut pas 0 au bord. L'image physique : partant de zéro au bord, pour être grande au milieu \(u\) est obligée d'avoir de la pente ; on ne peut pas monter haut sur une distance finie sans dériver. Donc, cette fois, un gradient petit force une fonction petite. C'est exactement ce que dit Poincaré.

:::box
**Résultat — inégalité de Poincaré**

Si \(\Omega\) est borné et \(u \in H^1_0(\Omega)\), il existe une constante \(C_\Omega\) (ne dépendant que de \(\Omega\)) telle que

\[ \|u\|_{L^2} \le C_\Omega\, \|\nabla u\|_{L^2}. \]
:::

[[sim:epoincare]]

Et pourquoi le domaine doit-il être borné ? Parce que « partant de zéro au bord » ne contraint la fonction que si le bord n'est pas infiniment loin. Sur un domaine non borné, on a toute la place pour monter très doucement : prends une fonction qui grimpe de 0 à 1 sur une rampe fixe, reste à 1 sur un plateau de longueur \(L\), puis redescend. Le gradient ne vit que sur les deux rampes (de largeur fixe), donc \(\int|\nabla u|^2\) reste borné, indépendant de \(L\). Mais \(\int|u|^2 \approx L\) (le plateau), qui explose quand \(L \to \infty\). Le rapport \(\|u\|_{L^2}/\|\nabla u\|_{L^2}\) devient alors arbitrairement grand : aucune constante \(C_\Omega\) finie ne peut convenir. C'est la distance finie du bord au cœur qui empêche de « monter doucement et rester haut longtemps » — et de fait, la constante \(C_\Omega\) est de l'ordre du diamètre de \(\Omega\), donc infinie dès que \(\Omega\) est non borné. Les deux hypothèses jouent ainsi des rôles distincts : « nul au bord » tue les constantes, « borné » empêche le plateau qui s'étale.

[[sim:eplateau]]

:::box
**L'idée de la preuve (ce qui la fait marcher)**

Sur une fonction test \(\varphi\) nulle au bord, on écrit \(\varphi(x) = \int_{\text{bord}}^{x} \partial_{x_1}\varphi\) (on part du bord, où \(\varphi = 0\), et on « remonte » par le théorème fondamental de l'analyse). Cauchy–Schwarz sur cette intégrale, puis intégration sur le domaine, donne \(C_\Omega\) de l'ordre de la taille de \(\Omega\). On étend ensuite à tout \(H^1_0\) par densité. Les deux hypothèses servent : sans « borné », l'intégrale depuis le bord peut être infiniment longue (un plateau infini casse tout) ; sans « nul au bord », la constante \(u \equiv 1\) est un contre-exemple immédiat (\(\nabla u = 0\) mais \(u \ne 0\)).
:::

### La vraie récompense : une meilleure géométrie sur \(H^1_0\)

Poincaré a une conséquence qu'on va exploiter sans relâche : sur \(H^1_0(\Omega)\) borné, la quantité

\[ \langle u, v\rangle_* = \int_\Omega \nabla u\cdot\nabla v \]

est un produit scalaire à part entière, et la norme \(\left(\int|\nabla u|^2\right)^{1/2}\) qu'il induit est équivalente à la norme usuelle de \(H^1\). Autrement dit, sur \(H^1_0\), « mesurer l'énergie du gradient » suffit à mesurer toute la fonction.

C'est le maillon qui rebranche le volant sur les roues. En clair : Poincaré donne \(\int|\nabla u|^2 \ge \alpha\|u\|^2_{H^1}\) pour un \(\alpha > 0\) (on écrit \(\|u\|^2_{H^1} = \|u\|^2_{L^2} + \|\nabla u\|^2_{L^2} \le (C_\Omega^2 + 1)\|\nabla u\|^2_{L^2}\) et on retourne l'inégalité) : l'énergie du gradient majore la taille totale de \(u\). Cette propriété porte un nom, la **coercivité**, et c'est exactement l'hypothèse dont Lax–Milgram a besoin pour garantir l'existence (module 6). Sans Poincaré, une fonction pourrait avoir une énergie ridicule et une grande taille (le cas constante) : la coercivité serait fausse, \(\alpha\) n'existerait pas, et la preuve d'existence s'effondrerait. « Un gradient petit donne une fonction petite » n'est donc pas une remarque décorative : c'est le pont entre « je contrôle l'énergie » (ce que la formulation faible me donne) et « je contrôle la solution » (ce que je veux).

:::box
**À retenir · et en exo**

**À retenir.** Le problème : l'énergie du gradient \(\int|\nabla u|^2\) ne contrôle pas la fonction — une constante non nulle a une énergie nulle (le gradient ne voit pas le « niveau »). La parade : sur \(H^1_0\) (nul au bord), les constantes non nulles sont exclues, et Poincaré rétablit le lien : sur un borné, pour \(u\) nulle au bord, \(\|u\|_{L^2} \le C_\Omega\|\nabla u\|_{L^2}\) (« gradient petit ⇒ fonction petite »). Les deux hypothèses jouent des rôles distincts et indispensables : « nul au bord » tue les constantes ; « borné » empêche le plateau qui s'étale (sur un domaine infini, \(\int|u|^2\) explose à gradient fixe, et \(C_\Omega \sim\) diamètre de \(\Omega\) devient infinie). Conséquence : sur \(H^1_0\), l'énergie du gradient est une norme équivalente, et la forme \(\int\nabla u\cdot\nabla v\) est coercive — l'ingrédient exact de Lax–Milgram (module 6).

**En exo.** Réflexe quasi automatique : énoncé avec « \(u \in H^1_0\) » + « \(\Omega\) borné » + un \(\|u\|_{L^2}\) à majorer ⇒ Poincaré. Variante sans annulation au bord : Poincaré–Wirtinger (on soustrait la moyenne de \(u\) avant d'appliquer).
:::

## 5. Lire la valeur au bord : l'opérateur de trace

**Le manque.** \(H^1_0\) dit « nul au bord » par approximation, mais on aimerait un opérateur qui lise vraiment la valeur au bord d'une fonction de \(H^1\) — pour donner un sens rigoureux à la condition de Dirichlet, et pour traiter des conditions au bord non nulles (imposer \(u = g\) au bord, avec \(g \ne 0\)).

### Le miracle de \(H^1\) : pourquoi une dérivée dans \(L^2\) suffit

Rappel du piège du module 3 : dans \(L^2\), la valeur au bord n'a aucun sens (le bord est de mesure nulle, on peut trafiquer la fonction dessus). Ce qui débloque tout, c'est l'exigence en apparence anodine de \(H^1\) : demander en plus que \(\int_\Omega|\nabla u|^2 < \infty\). Cette seule contrainte discipline radicalement la fonction — c'est le « miracle ». Voyons pourquoi.

**Les comportements chaotiques coûtent trop cher en dérivée.** \(\int|\nabla u|^2 < \infty\) veut dire que la pente de \(u\) ne peut pas être trop grande, au sens de l'énergie. Or les deux façons de « mal se comporter » explosent justement en dérivée :

- **un saut** (discontinuité) : passer d'une valeur à une autre sur une largeur nulle demande une pente infinie en ce point — la dérivée y contient un \(\delta\) de Dirac, qui n'est pas dans \(L^2\). Interdit dans \(H^1\).
- **une oscillation sauvage** (osciller de plus en plus vite) : chaque oscillation rapide fait grimper la pente, donc \(\int|\nabla u|^2\) explose. Interdit aussi.

En ajoutant seulement « dérivée dans \(L^2\) », on a donc éliminé d'un coup les sauts et les oscillations folles.

[[sim:emiracle]]

**Attention : ce qui précède n'est pas encore une preuve.** L'argument « pas de saut, pas d'oscillation sauvage » est négatif : il élimine des comportements pathologiques. Or ce qu'on veut établir est positif : il existe une fonction continue dans la classe de \(u\). Éliminer les mauvais candidats n'en construit aucun — il faut exhiber le bon. C'est l'objet de la construction ci-dessous ; le « miracle » explique pourquoi ça peut marcher, la construction montre que ça marche.

:::box
**Résultat — le représentant continu, construit explicitement (dimension 1)**

Soit \(u \in H^1(]a,b[)\). Comme \(u' \in L^2 \subset L^1\) sur un intervalle borné, on définit, pour un point de référence \(x_0\) :

\[ \tilde u(x) := \tilde u(x_0) + \int_{x_0}^{x} u'(t)\,dt. \]

Alors (i) \(\tilde u\) est continue, car une primitive d'une fonction \(L^1\) l'est toujours ; (ii) \(\tilde u = u\) presque partout, car \(u'\) est la dérivée faible de \(u\) (on montre que \(u - \tilde u\) a une dérivée faible nulle, donc est constante, et on ajuste \(\tilde u(x_0)\)). Donc la classe de \(u\) contient un représentant continu.
:::

:::box
**L'idée de la preuve (ce qui la fait marcher)**

L'image : \(u'\) est une vitesse, \(u\) une position. La position, c'est la position de départ plus tout ce qu'on a parcouru — une accumulation. Et une accumulation ne peut jamais sauter : sur un intervalle de temps minuscule, même une vitesse énorme n'ajoute qu'une distance minuscule. Intégrer rend continu, quoi qu'on intègre. C'est là, très concrètement, que sert l'hypothèse \(u' \in L^2\) : elle ne fait pas qu'interdire les sauts en théorie, elle fournit la formule qui reconstruit la fonction continue.
:::

[[sim:eprimitive]]

**Existence + unicité = un représentant continu et un seul.** La construction donne l'existence (au moins un). L'unicité (au plus un) vient d'ailleurs, et vaut dans tout \(L^2\) : si deux fonctions continues sont égales p.p., leur différence est continue et nulle p.p. ; or une fonction continue non nulle en un point l'est sur toute une boule, de volume > 0 — contradiction. Les deux arguments sont indépendants et tous deux nécessaires : l'unicité seule ne donnerait jamais l'existence (une classe \(L^2\) quelconque n'a aucun représentant continu).

**Ce que ça débloque.** C'est ce représentant continu qui redonne une valeur au bord. Le problème du module 3 venait de ce qu'on pouvait modifier une fonction \(L^2\) sur le bord sans la changer ; ce n'est plus possible ici : par continuité, la valeur au bord est imposée comme la limite des valeurs juste à l'intérieur. Une classe \(L^2\) quelconque n'a pas de représentant privilégié ; une classe de \(H^1\) en a un, canonique — et lui a une vraie valeur au bord. Le mot « miracle » souligne le déséquilibre : un prix modeste (contrôler une dérivée), un gain énorme (continuité, valeur au bord, donc la trace).

**Une nuance, pour ne pas te tromper plus tard.** Le « \(H^1 \Rightarrow\) continue » est vrai en dimension 1. En dimension supérieure, \(H^1\) ne rend pas toujours la fonction continue (contre-exemples à pic logarithmique), mais elle reste assez régulière pour qu'une valeur au bord existe quand même — au sens de la trace, dans un espace un peu plus subtil (\(H^{1/2}\)), et non comme simple valeur ponctuelle. L'esprit est le même : la dérivée \(L^2\) discipline la fonction assez pour récupérer le bord ; c'est en 1D que c'est le plus net.

[[sim:elog]]

:::box
**Résultat — opérateur de trace**

Sur un domaine borné régulier \(\Omega\), il existe un unique opérateur linéaire continu, la trace \(\gamma : H^1(\Omega) \to L^2(\partial\Omega)\), qui coïncide avec la restriction au bord \(u \mapsto u|_{\partial\Omega}\) pour les fonctions continues. En réalité \(\gamma\) arrive dans un espace un peu plus fin, \(H^{1/2}(\partial\Omega)\) : on perd une demi-dérivée en passant à la trace.
:::

Deux mots sur les hypothèses « borné régulier », car elles ne jouent pas le même rôle.

**« Borné » n'est pas vital pour la trace.** La trace existe très bien sur des domaines non bornés (un demi-espace a un bord et une trace parfaitement définis). Si le cours suppose « borné », c'est par cohérence avec le reste : Poincaré (module 4) l'exige déjà, et sur un borné le bord est de mesure finie, ce qui rend l'espace d'arrivée \(L^2(\partial\Omega)\) confortable. C'est une hypothèse de cadre, pas de survie.

**« Régulier », en revanche, est indispensable** — et voici pourquoi, en une image. Pense à \(u\) comme à une température, et au domaine comme à l'intérieur d'une maison. La règle est : deux points voisins, avec de l'air qui circule librement entre eux, ont presque la même température (c'est la continuité de \(u\)). Sur un bord normal, quand tu approches un point du mur — par le haut, par le bas, peu importe — tous les chemins passent par le même bloc d'air intérieur : la température se recolle, et le mur a une valeur. La trace est bien définie.

Maintenant imagine qu'un mur très fin s'enfonce dans la maison (une fente, une fissure), coupant une zone en deux : « haut » et « bas », collés de part et d'autre du mur. Ils sont à quelques centimètres l'un de l'autre, mais l'air ne passe pas à travers : pour aller du haut au bas, il faut faire tout le tour. Rien n'empêche alors qu'il fasse 3° côté haut et 5° côté bas. Et au bout de la fente (la pointe), où les deux côtés se rejoignent, demander « quelle température au bord ? » donne deux réponses : la trace est ambiguë. Le point-clé : « voisins » ne veut pas dire « proches dans l'espace », mais « proches en passant par l'intérieur, sans mur entre les deux ».

[[sim:efente]]

Un bord régulier, c'est exactement un bord sans un tel petit mur : en chaque point, l'intérieur est localement d'un seul tenant, donc « proche dans l'espace » entraîne « proche dans le domaine », et \(u\) recolle ses valeurs au bord. La fente est ce qui casse cette garantie — d'où l'exigence de régularité.

Enfin, la « perte d'une demi-dérivée » (\(\gamma\) arrive dans \(H^{1/2}\)) est normale : la trace lit \(u\) sur une tranche de dimension \(d-1\), plus petite que le domaine ; l'information s'appauvrit un peu, mais pas brutalement.

### La caractérisation qui referme la boucle

La trace réconcilie enfin les deux visions de « nul au bord » :

\[ H^1_0(\Omega) = \left\{ u \in H^1(\Omega) : \gamma(u) = 0 \right\}. \]

« Être limite de fonctions nulles au bord » (la définition par approximation) équivaut à « avoir une trace nulle » (la lecture directe). Les deux portes mènent à la même pièce.

Un ancrage mécanique pour distinguer les ordres : une poutre **simplement appuyée** (le déplacement est nul au bord, mais la pente est libre) vit dans \(H^1_0\) ; une poutre **encastrée** (déplacement et pente nuls au bord) vit dans \(H^2_0\). C'est la différence entre imposer \(\gamma(u) = 0\) seule, et imposer aussi \(\gamma(\partial_n u) = 0\).

[[sim:epoutre]]

### Pourquoi deux outils pour le bord ?

On a maintenant deux façons de parler du bord, et on pourrait se demander si la seconde n'est pas superflue : pourquoi ne pas garder seulement \(H^1_0\) (module 3) et se passer de la trace ? Parce qu'elles ne font pas le même travail.

**\(H^1_0\) répond à une question binaire** : « nul au bord, oui ou non ? ». C'est un détecteur de zéro. Il suffit pour le problème de Dirichlet homogène (\(u = 0\) au bord) — et il est disponible tout de suite, sans machinerie, avec la seule norme \(H^1\). C'est le point d'entrée économique, et pour ce cas précis, tu as raison qu'on n'a pas besoin de plus.

**La trace \(\gamma\) produit une valeur** : « \(u\) vaut quoi au bord ? ». C'est un lecteur gradué, et il devient indispensable dès qu'on sort du cas \(u = 0\) :

- imposer une valeur non nulle \(u = g\) au bord (une plaque chauffée à 100°, un potentiel fixé sur une électrode) : il faut lire la valeur au bord pour la comparer à \(g\). \(H^1_0\) ne connaît qu'une seule valeur au bord, zéro ; il ne sait pas exprimer « vaut \(g\) ».
- les conditions de Neumann ou mixtes : le terme de bord de la formule de Green \(\int_{\partial\Omega}(\partial_n u)\,v\) ne disparaît pas, il faut donner un sens à « valeur au bord » pour le manipuler (module 6).

Et on ne peut pas déduire l'un de l'autre. Savoir où est le zéro ne donne pas la valeur ailleurs : un détecteur de zéro n'est pas un thermomètre gradué. Il faut vraiment construire \(\gamma\). Bilan : \(H^1_0\) est le raccourci pour démarrer (Dirichlet homogène) ; la trace est l'outil général qui débloque tout le reste (valeurs non nulles, Neumann, mixte) ; et la caractérisation \(H^1_0 = \{\gamma = 0\}\) est le pont qui prouve que les deux visions sont cohérentes. On garde les deux parce qu'ils répondent à deux besoins distincts.

:::box
**À retenir · et en exo**

**À retenir.** Le miracle de \(H^1\) : exiger \(\nabla u \in L^2\) interdit les sauts (pente infinie = \(\delta \notin L^2\)) et les oscillations sauvages (\(\int|\nabla u|^2\) exploserait) — mais c'est un argument négatif, il explique, il ne prouve pas. La preuve de l'existence d'un représentant continu (en 1D) est la construction \(\tilde u(x) = \tilde u(x_0) + \int_{x_0}^x u'\) : continue car primitive d'un \(L^1\), égale à \(u\) p.p. car \(u'\) est la dérivée faible. Existence (construction) + unicité (continue et nulle p.p. ⇒ nulle partout) = un représentant continu et un seul — donc une valeur au bord bien définie. \(L^2\) n'a pas de trace ; \(H^1\) oui, via \(\gamma : H^1 \to H^{1/2}(\partial\Omega)\) (perte d'une demi-dérivée). Caractérisation clé : \(H^1_0 = \{\gamma(u) = 0\}\). Hypothèses : « borné » n'est pas vital pour la trace (hérité de Poincaré, confort) ; « régulier » l'est — c'est un bord sans petit mur qui pénètre. Image : \(u\) = température ; une fente met deux points collés mais séparés par le vide (l'air doit contourner), donc \(u\) peut y valoir 3 et 5 ⇒ trace ambiguë à la pointe. « Voisins » = proches par l'intérieur, pas dans l'espace. Poutre appuyée = \(H^1_0\), encastrée = \(H^2_0\). Deux outils, deux rôles : \(H^1_0\) = détecteur binaire (« nul au bord ? »), suffit pour Dirichlet homogène ; la trace \(\gamma\) = lecteur gradué (« vaut quoi ? »), indispensable pour une valeur non nulle \(u = g\), pour Neumann et le mixte. On ne déduit pas le lecteur du détecteur.

**En exo.** Pour montrer \(u \in H^1_0\) : montrer \(\gamma(u) = 0\) (en 1D, \(H^1 \subset C^0\) donc la trace est juste la valeur aux extrémités). Pour montrer \(u \notin H^1_0\) : exhiber une valeur au bord non nulle. Une condition de Dirichlet non homogène \(u = g\) se ramène à \(H^1_0\) en retranchant un relèvement de \(g\).
:::

## 6. Boucler la boucle : la formule de Green et l'existence

On a maintenant toutes les pièces. Rassemblons-les.

### La formule de Green : l'IPP en dimension d

:::box
**Résultat — la formule mère — la seule du poly (Th. 1.20)**

Pour \(\Omega\) borné régulier et \(u, v \in H^1(\Omega)\) :

\[ \int_\Omega u\,\frac{\partial v}{\partial x_i} = -\int_\Omega v\,\frac{\partial u}{\partial x_i} + \int_{\partial\Omega} u\,v\,n_i. \]
:::

Il n'y a qu'une formule de Green, celle-ci : une dérivée passe d'un facteur à l'autre, au prix d'un signe moins et d'un terme de bord. Tout le reste en découle.

**Le raccourci pour le laplacien.** En l'appliquant à \(\partial_i u\) (à la place de \(u\)) puis en sommant sur \(i\), on obtient la version pré-calculée :

\[ \int_\Omega \nabla u\cdot\nabla v = -\int_\Omega (\Delta u)\,v + \int_{\partial\Omega} (\partial_n u)\,v, \]

où \(\partial_n u = \nabla u\cdot n\) est la dérivée normale. Ce n'est pas un second outil : c'est la formule mère déjà déroulée pour l'opérateur le plus courant — comme \((a+b)^2 = a^2 + 2ab + b^2\) n'est que la distributivité déjà déroulée.

[[sim:egreen]]

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Quand prendre l'un, quand prendre l'autre ?** La question à se poser est toujours : quel est l'opérateur, et qu'est-ce qui est dérivé dedans ?

Opérateur \(= -\Delta\) → raccourci ci-dessus, directement (exercices type Dirichlet, Neumann, relèvement).

Opérateur \(\ne -\Delta\) → on repart de la formule mère. On pose \(w\) = ce qui est dérivé, on applique composante par composante avec \(\varphi = w_i\) et \(\psi = v\), on somme :

\[ \int_\Omega (\nabla\cdot w)\,v = -\int_\Omega w\cdot\nabla v + \int_{\partial\Omega} (w\cdot n)\,v. \]

Exemple : pour \(-\nabla\cdot(A\nabla u) = f\), on pose \(w = A\nabla u\) ; le terme de bord fait apparaître le flux \(A\nabla u\cdot n\) au lieu de \(\partial_n u\). Pour l'ordre 4 (\(u'''' = f\)) : deux applications successives, donc deux termes de bord (l'un en \(u'''\), l'autre en \(u''\)). Pour un terme de transport \(b\cdot\nabla u\) : on a le choix de faire l'IPP ou non, et c'est ce choix qui décide de la forme de \(a\) — d'où la perte de symétrie.

Le mécanisme est invariant : ce qui est dérivé passe de l'autre côté avec un signe moins, et son flux normal apparaît au bord.
:::

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Une limite à connaître.** La formule mère exige \(u, v \in H^1\). Pour en tirer la version laplacien, on l'applique à \(\partial_i u\) — ce qui exige \(\partial_i u \in H^1\), c'est-à-dire \(u \in H^2\). Or dans la formulation faible on n'a que \(u \in H^1_0\) !

Le poly en est conscient : quand il fait ce calcul pour deviner le bon espace, il annonce explicitement un « raisonnement formel, sans se préoccuper de la rigueur ». C'est légitime comme heuristique, pas comme preuve.

**Conséquence pratique.** Contre une fonction test \(\varphi \in \mathcal{D}\), on n'utilise pas Green : la définition de la dérivée au sens des distributions suffit, elle ne demande aucune régularité, et il n'y a pas de terme de bord (support compact). Contre un \(v \in H^1\) en revanche, c'est bien Green qu'il faut — et c'est le seul outil qui produise le terme de bord, indispensable pour Neumann et le Dirichlet non homogène.
:::

:::box
**Résultat — la manœuvre générale : descendre dans \(\mathcal{D}\), remonter par densité**

C'est la méthode dès que Green n'est pas directement applicable — typiquement parce que la régularité manque (ordre 4 avec \(u \in H^2_0\) seulement, coefficients peu réguliers, etc.). Trois temps :

1. **Descendre** : tester contre \(\varphi \in \mathcal{D}(\Omega)\) au lieu de \(v\). Là, tout est licite — \(\varphi\) est \(C^\infty\) à support compact, donc toutes les IPP sont permises, et les termes de bord n'existent même pas (le support compact les annule d'office).
2. **Calculer** : on obtient l'identité voulue, mais seulement pour \(\varphi \in \mathcal{D}\).
3. **Remonter** : par densité de \(\mathcal{D}\) dans \(H^m_0\) (c'est la définition de \(H^m_0\)) et continuité des deux formes, l'identité s'étend à tout \(v \in H^m_0\).
:::

:::box
**L'idée de la preuve (ce qui la fait marcher)**

Exemple : le bilaplacien \(\Delta(\Delta u) = f\) dans \(H^2_0\) (Ex. 2.6). Le calcul direct — deux applications de Green produisant les termes de bord \(\partial_n(\Delta u)\,v\) et \((\Delta u)\,\partial_n v\) — est formel : avec \(u \in H^2_0\) seulement, \(\Delta(\Delta u)\) n'est qu'une distribution et ces termes de bord n'ont pas de sens. On passe donc par \(\mathcal{D}\) :

\[ \int_\Omega \Delta u\,\Delta\varphi = \langle f, \varphi\rangle \quad \forall\varphi \in \mathcal{D}(\Omega) \;\xrightarrow{\text{densité + continuité}}\; \forall v \in H^2_0(\Omega). \]

Les termes de bord gardent pourtant leur utilité : ils n'apparaissent que dans le calcul formel, mais ce sont eux qui expliquent pourquoi l'espace est \(H^2_0\) — il en faut deux pour les tuer, donc deux conditions (\(v = 0\) et \(\partial_n v = 0\)). Ils servent à comprendre, pas à démontrer.

C'est exactement la structure de la preuve d'équivalence du complément ch. 2, avec \(H^2_0\) à la place de \(H^1_0\). Schéma général : descendre là où le calcul est légitime, remonter par densité.
:::

### Le problème faible, propre

On teste \(-\Delta u = f\) contre \(v \in H^1_0\). Le terme de bord \(\int_{\partial\Omega}(\partial_n u)\,v\) disparaît car \(\gamma(v) = 0\). Il reste le problème :

\[ \text{trouver } u \in H^1_0(\Omega) \text{ tel que } \int_\Omega \nabla u\cdot\nabla v = \int_\Omega f\,v \quad \text{pour tout } v \in H^1_0(\Omega). \]

Tout est maintenant dans un cadre hilbertien propre. Il ne reste qu'à invoquer le bon théorème abstrait.

:::box
**Résultat — théorème de Lax–Milgram (version utile)**

Soit \(H\) un espace de Hilbert et \(a(u,v)\) une forme bilinéaire **continue** (\(|a(u,v)| \le M\|u\|\|v\|\)) et **coercive** (\(a(u,u) \ge \alpha\|u\|^2\) avec \(\alpha > 0\)). Alors pour toute forme linéaire continue \(L\), le problème « trouver \(u \in H\) tel que \(a(u,v) = L(v)\) pour tout \(v\) » a une unique solution, qui dépend continûment de \(L\).
:::

C'est le moment où toute la machine sert d'un coup. On prend \(H = H^1_0\) (Hilbert : module 2), \(a(u,v) = \int\nabla u\cdot\nabla v\) et \(L(v) = \int f v\). La continuité de \(a\) est facile ; la coercivité \(a(u,u) = \int|\nabla u|^2 \ge \alpha\|u\|^2_{H^1}\) est exactement l'inégalité de Poincaré (module 4). Lax–Milgram conclut : le problème de Poisson–Dirichlet a une solution faible unique et stable. On a résolu l'équation — au sens faible, mais pour de vrai.

[[sim:elaxmilgram]]

### Attention : Lax–Milgram ne calcule pas la solution

Une question naturelle : maintenant qu'on sait que \(u\) existe, comment l'obtient-on ? Réponse honnête : Lax–Milgram ne la donne pas. C'est un théorème d'existence et d'unicité, pas une méthode de calcul — il garantit qu'il y a un unique \(u\), sans fournir la moindre formule. C'est le même statut que le théorème des valeurs intermédiaires : il affirme qu'une racine existe entre \(a\) et \(b\), sans dire laquelle.

Ce n'est pas une faiblesse, c'est la situation normale : pour la plupart des EDP sur un domaine quelconque, il n'existe aucune formule explicite. D'où trois cas en pratique :

- **En exo de ce cours** : on ne calcule pas \(u\), et on ne le demande pas. Le travail s'arrête à « formulation faible + Lax–Milgram ».
- **Cas explicites** : sur des géométries très simples (intervalle, disque, carré), on peut parfois intégrer à la main — en 1D, \(-u'' = f\) avec \(u(0) = u(1) = 0\) s'intègre deux fois. C'est l'exception.
- **En pratique réelle** : on remplace \(H^1_0\) (dimension infinie) par un sous-espace \(V_h\) de dimension finie (fonctions affines par morceaux sur un maillage) et on cherche \(u_h \in V_h\) vérifiant \(a(u_h, v_h) = L(v_h)\) pour tout \(v_h \in V_h\). Cela devient un système linéaire \(AU = F\) que l'ordinateur résout : c'est la méthode des éléments finis, bâtie directement sur la formulation faible — sa raison d'être industrielle.

Quant à la lecture « projection / minimisation » du cas symétrique : c'est une caractérisation de \(u\) (elle dit ce qu'est \(u\) — le point le plus bas de l'énergie), pas un mode de calcul. Elle sert tout de même numériquement, en autorisant des algorithmes de minimisation (descente de gradient, gradient conjugué) pour résoudre le système ci-dessus.

En un mot : ce chapitre répond à « est-ce que ça existe, est-ce unique, est-ce stable ? », pas à « combien ça vaut ». C'est délibéré : on garantit qu'un problème est bien posé avant d'essayer de le résoudre.

### Minimiser ou Lax–Milgram : le rôle de la symétrie

Une question légitime : puisque résoudre Poisson revient à minimiser l'énergie \(E\) (module 2), pourquoi passer par Lax–Milgram plutôt que par la minimisation directe ? Parce que la minimisation exige une propriété que Poisson possède, mais que beaucoup d'équations n'ont pas : la **symétrie**.

La forme \(a(u,v) = \int\nabla u\cdot\nabla v\) est symétrique : \(a(u,v) = a(v,u)\) (le produit scalaire ne voit pas l'ordre). C'est exactement ce qui permet à \(a\) d'être « le carré » d'une énergie — comme une matrice symétrique \(A\) définit l'énergie \(\frac12 x^\top A x\) dont le gradient est \(Ax\). Symétrique ⇒ il existe une énergie dont la solution est le minimum ⇒ résoudre = minimiser = projeter. C'est la lecture la plus intuitive de l'existence, et elle est correcte pour Poisson.

Mais dès qu'apparaît une direction privilégiée, la symétrie tombe. Exemple : la convection-diffusion \(-\Delta u + b\cdot\nabla u = f\), où le terme de transport \(b\cdot\nabla u\) (un vent qui pousse la chaleur dans un sens) rend \(a(u,v) \ne a(v,u)\). Il n'existe alors aucune énergie à minimiser — « projeter » n'a plus de sens — et pourtant une solution existe. C'est pourquoi le cours s'appuie sur Lax–Milgram et non sur la seule minimisation : **Lax–Milgram ne demande pas la symétrie**. Il exige uniquement continuité et coercivité, et donne l'existence dans les deux mondes : le symétrique (Poisson, où il coïncide avec la minimisation/projection) et le non-symétrique (convection-diffusion, où l'image de la projection n'existe plus). La géométrie de \(L^2\) (produit scalaire, complétude) reste indispensable dans tous les cas ; ce qui change, c'est le droit de parler de « point le plus proche ».

[[sim:econvdiff]]

### Dirichlet ou Neumann : qui porte la condition au bord

Le terme de bord de Green n'a pas disparu par magie : il a été tué par le choix \(v \in H^1_0\) (\(\gamma(v) = 0\)). C'est le mécanisme des conditions au bord. En Dirichlet, on impose \(u\) au bord et on teste contre des \(v\) nuls au bord : le terme tombe. En Neumann, on ne fixe pas \(u\) au bord mais on garde le terme \(\int_{\partial\Omega}(\partial_n u)\,v\) : c'est lui qui porte la condition \(\partial_n u = g\). Rien n'est perdu : selon ce qu'on fait du terme de bord, on obtient l'une ou l'autre condition.

[[sim:edirneu]]

:::box
**À retenir · et en exo**

**À retenir.** Green = IPP en dimension \(d\), avec un terme de bord. Formulation faible de Dirichlet : le terme de bord tombe car \(v \in H^1_0\). Existence + unicité + stabilité = Lax–Milgram, dont les deux hypothèses sont fournies par le cours : continuité (facile) et coercivité = Poincaré. Le terme de bord conservé donne Neumann. Symétrie : si \(a(u,v) = a(v,u)\) (cas de Poisson), résoudre = minimiser une énergie = projeter ; sinon (transport, convection-diffusion), pas d'énergie à minimiser — mais Lax–Milgram, qui ne demande pas la symétrie, donne quand même l'existence. C'est pourquoi le cours passe par lui. Lax–Milgram ne calcule pas \(u\) : il prouve l'existence, l'unicité et la stabilité, sans aucune formule — le calcul effectif relève de cas explicites rares ou du numérique (éléments finis).

**En exo.** Choix de la formule : opérateur \(= -\Delta\) → raccourci laplacien ; sinon → poser \(w\) = ce qui est dérivé et repartir de la formule mère (1.7), le bord faisant apparaître le flux \(w\cdot n\). Si la régularité ne permet pas d'appliquer Green (ordre 4, \(u \in H^2_0\)) : descendre dans \(\mathcal{D}\), calculer, remonter par densité. Pour établir une formulation variationnelle : multiplier, Green, identifier \(a\) et \(L\), vérifier continuité et coercivité, citer Lax–Milgram — et s'arrêter là : on ne demande pas la solution explicite. Repérer quel facteur est dans \(H^1_0\) (c'est lui qui annule le terme de bord). Un terme de bord qui reste signale une condition de Neumann.
:::

## 7. Quand la source est singulière : l'espace \(H^{-1}\)

**Le manque.** Dans la formulation faible, le second membre s'écrit \(L(v) = \int_\Omega f v\). Cette écriture suppose que \(f\) est une fonction qu'on peut intégrer. Mais si la source est une charge ponctuelle — une force appliquée en un seul point — il n'existe aucune fonction qui la décrive, et l'intégrale \(\int f v\) devient vide de sens. Que devient alors le second membre ?

### Pourquoi aucune fonction ne décrit une charge ponctuelle

Prenons le cas au sérieux, car c'est lui qui force tout le reste. Physiquement, il se passe bien quelque chose : une force appuie en un point \(x_0\). La question est de savoir si ce « quelque chose » est représentable par une fonction, c'est-à-dire par une valeur en chaque point.

Essayons. Ailleurs qu'en \(x_0\), il n'y a rien : \(f(x) = 0\). En \(x_0\), toute la charge est concentrée — mais un point isolé est de mesure nulle. Pour qu'une intégrale sur un ensemble de mesure nulle donne une contribution non nulle, il faudrait \(f(x_0) = +\infty\), qui n'est pas un nombre. Et si l'on pose malgré tout une valeur finie en \(x_0\), alors \(f\) est nulle presque partout, donc \(\int_\Omega f v = 0\) pour tout \(v\) : on obtient zéro, pas la charge. Aucune fonction ne fait le travail.

Attention au sens de cette phrase : ce n'est pas le phénomène physique qui manque — c'est le langage des fonctions (« une valeur par point ») qui est trop pauvre pour lui.

[[sim:edirac]]

### Ce qui existe vraiment : la forme linéaire L

En revanche, l'effet de cette charge est parfaitement défini. Testée contre \(v\), elle produit la valeur de \(v\) au point d'application :

\[ L(v) = v(x_0). \]

Cette règle est complète et sans ambiguïté : donne un \(v\), elle rend un nombre. Remarque qu'elle n'est pas une intégrale — on n'écrit rien de la forme \(\int f v\), puisqu'il n'y a pas de \(f\).

C'est le geste des distributions (annexe) : quand la description par valeurs ponctuelles échoue, on décrit par les effets mesurés. Et cela suffit ici, car en regardant la formulation faible « trouver \(u\) tel que \(a(u,v) = L(v)\) », on constate qu'on n'a jamais eu besoin de \(f\) : on a besoin du nombre \(L(v)\) pour chaque \(v\).

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Le renversement à retenir** : ce n'est pas \(f\) la donnée du problème, c'est \(L\). Quand \(L\) se trouve provenir d'une fonction \(g \in L^2\) (c'est-à-dire \(L(v) = \int gv\)), on peut la désigner par cette fonction — c'est alors une vraie correspondance, pas un abus. Quand \(L\) ne provient d'aucune fonction, la lettre « \(f\) » qu'on voit dans les énoncés n'est qu'une commodité d'écriture par analogie : seule \(L\) existe. Tu peux la remplacer par \(L\) partout sans rien perdre.
:::

### L'exigence vient de Lax–Milgram

Que faut-il demander à \(L\) ? Deux choses, et deux seulement. Qu'elle soit linéaire (immédiat). Et qu'elle soit continue sur \(H^1_0\), c'est-à-dire

\[ |L(v)| \le C\,\|v\|_{H^1}, \]

car Lax–Milgram (module 6) l'exige : sans cela le théorème ne s'applique pas, et on n'a aucune solution. Ce n'est donc pas une propriété qu'on démontre, c'est un critère de sélection : on ne retient comme seconds membres que les \(L\) qui le vérifient.

Or « les formes linéaires continues sur \(H^1_0\) », cela porte un nom : c'est le **dual** de \(H^1_0\). L'espace n'est donc pas choisi par goût, il est imposé par ce que Lax–Milgram réclame.

:::box
**Définition — l'espace \(H^{-1}(\Omega)\)**

\(H^{-1}(\Omega)\) est le dual de \(H^1_0(\Omega)\) : l'ensemble des formes linéaires continues sur \(H^1_0\). Un \(L \in H^{-1}\) est caractérisé par \(|L(v)| \le C\|v\|_{H^1}\). C'est l'espace naturel des seconds membres : la charge ponctuelle \(L(v) = v(x_0)\) y vit (en dimension 1), elle qui n'était représentable par aucune fonction de \(L^2\).
:::

### Pourquoi ces objets sont bien des distributions

Une fois l'espace construit, on peut se demander ce qu'on vient de fabriquer — et c'est là, seulement là, que les distributions réapparaissent. Prends \(L \in H^{-1}\) : c'est une machine qui sait traiter n'importe quel \(v \in H^1_0\). Or \(\mathcal{D}(\Omega) \subset H^1_0(\Omega)\) : une fonction test est lisse et à support compact, donc elle est en particulier dans \(H^1_0\) (c'est même par l'adhérence de \(\mathcal{D}\) qu'on a défini \(H^1_0\) au module 3). Donc cette machine sait déjà traiter les fonctions test — rien à construire, rien à prolonger : on lui donne seulement un menu plus restreint.

Restreinte à \(\mathcal{D}\), l'application \(\varphi \mapsto L(\varphi)\) est linéaire et continue : c'est littéralement la définition d'une distribution. Donc

\[ H^{-1}(\Omega) \subset \mathcal{D}'(\Omega). \]

\(H^{-1}\) n'est pas un monde parallèle : c'est un sous-ensemble des distributions — celles qui sont suffisamment douces pour être bornées par la norme \(H^1\). Rappelle-toi que \(\mathcal{D}'\) est immense (annexe) : \(H^{-1}\) en découpe la part apprivoisée, celle qui reste compatible avec le cadre hilbertien. L'inclusion est stricte : \(\delta\) est une distribution en toute dimension, mais n'appartient à \(H^{-1}\) qu'en dimension 1 (voir plus bas).

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**L'ordre logique, à ne pas inverser.** On ne démontre pas que \(L\) est continue sur \(H^1_0\) : on l'impose, parce que Lax–Milgram l'exige. Puis on en déduit que \(L\) est une distribution. Il n'y a pas de cercle : l'hypothèse est « continue sur tout \(H^1_0\) », la conclusion est « se comporte bien sur le sous-ensemble \(\mathcal{D}\) » — on va du fort vers le faible.

Un point technique mérite d'être signalé, car c'est le seul vrai contenu de l'argument : « continue » ne désigne pas la même chose des deux côtés (norme \(H^1\) d'un côté, convergence des fonctions test de l'autre). Mais la convergence dans \(\mathcal{D}\) est plus forte : si \(\varphi_n \to \varphi\) au sens de \(\mathcal{D}\), alors en particulier \(\|\varphi_n - \varphi\|_{H^1} \to 0\), donc \(L(\varphi_n) \to L(\varphi)\). La restriction est bien continue au sens de \(\mathcal{D}\).
:::

**Les deux crochets — piège de notation.** On écrit souvent \(L(v)\) sous la forme d'un crochet de dualité

\[ \langle L, v\rangle_{H^{-1}, H^1_0} := L(v). \]

Ce crochet n'introduit aucun objet nouveau : c'est juste une autre écriture de \(L(v)\), choisie parce qu'elle rappelle visuellement l'intégrale et met en évidence l'appariement entre un espace et son dual.

Le piège est là : le même symbole sert pour le crochet \(\langle\cdot,\cdot\rangle_{\mathcal{D}',\mathcal{D}}\) des distributions. Voir un crochet ne signifie donc pas qu'on manipule déjà une distribution — il signale seulement un appariement entre un espace et son dual. Regarde toujours les indices pour savoir duquel on parle. Que les deux coïncident est précisément le résultat de cette sous-section, acquis a posteriori, jamais un point de départ.

### Le rôle pivot de \(L^2\), expliqué

Comment une fonction ordinaire \(g \in L^2\) devient-elle un élément de \(H^{-1}\) ? Par le même geste : on la fait agir. On lui associe la forme linéaire \(v \mapsto \int_\Omega gv\), et on vérifie qu'elle est continue sur \(H^1_0\) :

\[ \left|\int_\Omega gv\right| \le \|g\|_{L^2}\|v\|_{L^2} \le \|g\|_{L^2}\|v\|_{H^1} \]

(Cauchy–Schwarz, puis \(\|v\|_{L^2} \le \|v\|_{H^1}\) car la norme \(H^1\) contient déjà celle de \(L^2\)). C'est bien une forme continue : \(g \in H^{-1}\). D'où la chaîne emboîtée, articulée autour de \(L^2\) comme pivot :

\[ H^1_0 \subset L^2 \equiv (L^2)' \subset H^{-1}. \]

Les fonctions les plus régulières sont à gauche, les plus singulières à droite, et \(L^2\) (identifié à son propre dual) fait la charnière.

[[sim:echaine]]

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Pourquoi l'indice \(-1\) ?** Parce que \(H^{-1}\) est « une dérivée plus mauvais » que \(L^2\). En effet, si \(g \in L^2\), sa dérivée \(\partial_i g\) n'est en général pas dans \(L^2\) — mais elle est dans \(H^{-1}\) : en testant, \(\langle\partial_i g, v\rangle = -\int g\,\partial_i v\), majoré par \(\|g\|_{L^2}\|v\|_{H^1}\). On montre même que tout élément de \(H^{-1}\) s'écrit \(f_0 + \sum_i\partial_i f_i\) avec des \(f_i \in L^2\). L'exposant compte donc les dérivées : \(H^1\) en a une de mieux que \(L^2 = H^0\), \(H^{-1}\) en a une de moins.
:::

**Vérifions sur la charge ponctuelle (dimension 1).** Est-ce que \(L : v \mapsto v(0)\) est bien dans \(H^{-1}(]a,b[)\) ? Il faut majorer \(|L(v)| = |v(0)|\) par \(C\|v\|_{H^1}\). Or en dimension 1, \(H^1 \subset C^0\) (module 8, et c'est le représentant continu du module 5), avec \(\|v\|_{L^\infty} \le C\|v\|_{H^1}\). Donc \(|v(0)| \le C\|v\|_{H^1}\) : oui, \(L \in H^{-1}\). Remarque à quel point c'est un travail d'équipe — c'est l'injection de Sobolev qui autorise la charge ponctuelle à être un second membre légitime. En dimension ≥ 2 en revanche, \(H^1 \not\subset C^0\) : la charge ponctuelle est toujours une distribution, mais elle sort de \(H^{-1}\) et cesse d'être un second membre admissible.

[[sim:etente]]

Dans ce langage, l'opérateur \(-\Delta\) devient un isomorphisme \(-\Delta : H^1_0 \to H^{-1}\) : dire « le problème de Poisson est bien posé » revient exactement à dire que \(-\Delta\) transporte \(H^1_0\) sur \(H^{-1}\) de façon bijective et bicontinue.

:::box
**À retenir · et en exo**

**À retenir.** Une charge ponctuelle n'est représentable par aucune fonction : l'écriture \(\int f v\) s'effondre. Ce qui survit, c'est la forme linéaire \(L\) elle-même — et c'est elle, pas \(f\), la donnée du problème. Lax–Milgram exige que \(L\) soit linéaire continue sur \(H^1_0\) : l'espace de ces \(L\) s'appelle \(H^{-1}\), le dual. L'espace n'est pas choisi, il est imposé. Ensuite seulement on constate que ces \(L\) sont des distributions, car \(\mathcal{D} \subset H^1_0\) : \(H^{-1} \subset \mathcal{D}'\), la part « apprivoisée » de \(\mathcal{D}'\). Le crochet \(\langle L, v\rangle\) n'est qu'une écriture de \(L(v)\) : il signale une dualité, pas forcément une distribution — lis les indices. Chaîne pivot \(H^1_0 \subset L^2 \subset H^{-1}\), obtenue en faisant agir \(g \in L^2\) via \(v \mapsto \int gv\) (Cauchy–Schwarz). L'indice \(-1\) = « une dérivée de moins que \(L^2\) ». \(-\Delta : H^1_0 \to H^{-1}\) isomorphisme = « Poisson est bien posé ».

**En exo.** Pour montrer \(L \in H^{-1}\), on majore \(|L(v)|\) par \(C\|v\|_{H^1}\) (même geste que pour \(L^2\), mais avec la norme \(H^1\) au lieu de \(L^2\)). C'est la version « un cran plus permissive » du critère de Riesz. Un énoncé qui donne \(f \in L^2\) plutôt que \(f \in H^{-1}\) t'offre une donnée plus régulière que nécessaire : \(b(v) = \int f v\) s'écrit alors vraiment comme une intégrale.
:::

## 8. Récupérer de la régularité : injections de Sobolev et compacité

**Le manque.** On a produit une solution dans \(H^1\) (une seule dérivée \(L^2\)). Mais est-elle continue ? bornée ? mieux intégrable ? Et surtout : pour faire tourner la machine à existence, on a besoin de compacité — pouvoir extraire d'une suite bornée une sous-suite qui converge vraiment.

### D'abord le plus simple : l'échelle emboîtée \(H^r \subset H^s\)

Avant les vraies injections, une remarque évidente mais utile. Pour \(0 \le s \le r\),

\[ H^r(\Omega) \subset H^s(\Omega). \]

Rien de mystérieux : contrôler \(r\) dérivées, c'est en particulier en contrôler \(s\) quand \(s \le r\). Les espaces de Sobolev forment donc une échelle emboîtée, les plus réguliers dedans. (Détail du poly : ceci vaut pour \(s, r\) réels quelconques si \(\Omega = \mathbb{R}^d\), mais seulement pour \(s, r\) entiers sur un ouvert général — les indices fractionnaires y demandent une autre définition.)

### Ce qu'est vraiment une injection : un troc

:::box
**Définition — injection de Sobolev**

Une injection de Sobolev est une application linéaire continue

\[ i : H^k(\Omega) \longrightarrow X, \qquad u \longmapsto u, \]

où \(X\) est un espace moins exigeant (\(L^p\), \(C^m\)). L'application ne fait rien — elle associe à \(u\) la fonction \(u\). Tout le contenu est ailleurs : dire qu'elle est bien définie (la fonction appartient réellement à \(X\)) et continue. Et la continuité d'une application linéaire, c'est une inégalité :

\[ \|u\|_X \le C\,\|u\|_{H^k} \qquad \text{pour tout } u \in H^k(\Omega). \]
:::

C'est cette inégalité qu'on utilise, jamais l'inclusion ensembliste toute seule. Quand on écrit \(H^1 \subset L^6\), ce qui sert en exo est

\[ \|u\|_{L^6} \le C\,\|u\|_{H^1}. \]

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**L'image du troc.** Tu possèdes une information dans une monnaie particulière : « \(u \in H^k\) » veut dire que tu contrôles \(u\) et ses \(k\) premières dérivées, en norme \(L^2\). C'est fort, mais pas directement utilisable. L'injection te permet d'échanger ce contrôle sur les dérivées contre une monnaie plus maniable :

- contre de l'**intégrabilité** : \(u\) appartient à un \(L^p\) avec \(p > 2\) ;
- contre de la **continuité** : \(u\) a un représentant continu, donc de vraies valeurs ponctuelles.

Le taux de change dépend de la dimension — c'est tout le contenu du théorème ci-dessous.

Attention au mot « troc » : rien n'est perdu. C'est un changement de point de vue, pas un échange où l'on rendrait quelque chose. La fonction \(u\) ne cesse jamais d'être dans \(H^k\) : après l'injection, tu sais à la fois que \(u \in H^1\) et que \(u \in L^6\), et tu peux continuer d'utiliser \(\nabla u\) librement. Tu n'as pas troqué une propriété contre une autre, tu as gagné une lecture supplémentaire du même objet.

Ce qui est réellement à sens unique, c'est l'inégalité : on majore \(\|u\|_{L^6}\) par \(\|u\|_{H^1}\), et il n'existe aucune majoration dans l'autre sens — \(L^6 \not\subset H^1\), une fonction \(L^6\) pouvant n'avoir aucune dérivée. L'injection convertit donc une borne en une autre, dans un seul sens ; elle ne modifie pas la fonction.
:::

### Le théorème : comparer d et 2k

:::box
**Résultat — inclusions de Sobolev (\(\Omega\) ouvert régulier), \(k \ge 1\) entier**

\[ d > 2k : \quad H^k(\Omega) \subset L^{p^*}(\Omega), \qquad \tfrac{1}{p^*} = \tfrac12 - \tfrac{k}{d} ; \]

\[ d = 2k : \quad H^k(\Omega) \subset L^q(\Omega) \quad \text{pour tout } q \in [2, +\infty[ ; \]

\[ d < 2k : \quad H^k(\Omega) \subset C(\overline\Omega). \]
:::

Le seuil est donc la comparaison entre \(d\) (la dimension) et \(2k\) (le budget de dérivées). L'intuition : plus la dimension est grande, plus la masse a « de la place » pour se concentrer, donc plus il faut de dérivées pour la dompter.

[[sim:esobolev]]

**Les deux cas réflexes.** En \(d = 3\), \(k = 1\) : \(\frac{1}{p^*} = \frac12 - \frac13 = \frac16\), donc \(p^* = 6\) et \(H^1 \subset L^6\). En \(d = 1\), \(k = 1\) : \(d < 2k\), donc \(H^1 \subset C(\overline\Omega)\) — c'est le corollaire qui redonne le représentant continu du module 5, et qui légitime les valeurs ponctuelles.

**Attention au cas limite \(d = 2k\).** On obtient tous les \(L^q\) avec \(q\) fini, mais pas \(L^\infty\) : en dimension 2, une fonction \(H^1\) n'est pas nécessairement bornée (le contre-exemple classique est à pic logarithmique). Ne pas conclure « \(q\) arbitrairement grand donc borné ».

[[sim:econcentre]]

:::box
**Résultat — gagner de la régularité \(C^k\) (Th. 1.28 du poly)**

Si \(\Omega\) est régulier, \(s \in \mathbb{N}\) avec \(2s > d\), et \(k \in \mathbb{N}\) tel que \(s - k > \frac d2\), alors

\[ H^s(\Omega) \subset C^k(\overline\Omega), \]

avec inclusion continue. Autrement dit : chaque \(\frac d2\) dérivées \(L^2\) excédentaires achète un cran de dérivabilité classique. Sur \(\mathbb{R}^d\), une preuve courte par Fourier donne en plus que les dérivées jusqu'à l'ordre \(k\) tendent vers 0 à l'infini.
:::

### Les injections compactes : un cran au-dessus

*Hors programme — gardé pour la culture et pour comprendre le module 9.*

C'est la partie décisive pour l'existence, et elle exige une hypothèse de plus.

:::box
**Définition — application compacte**

\(T : E \to F\) linéaire est compacte si l'image de tout borné de \(E\) est relativement compacte dans \(F\). Concrètement, et c'est la seule forme qu'on utilise : de toute suite bornée dans \(E\), on peut extraire une sous-suite dont l'image converge fortement dans \(F\).
:::

:::box
**Résultat — inclusions de Sobolev compactes (\(\Omega\) régulier borné)**

\[ d > 2k : \quad H^k(\Omega) \subset L^q(\Omega) \text{ compacte, pour tout } q \in [1, p^*[ ; \]

\[ d = 2k : \quad H^k(\Omega) \subset L^q(\Omega) \text{ compacte, pour tout } q \in [1, +\infty[ ; \]

\[ d < 2k : \quad H^k(\Omega) \subset C(\overline\Omega) \text{ compacte.} \]
:::

:::box
**L'idée de la preuve (ce qui la fait marcher)**

Deux différences à ne pas manquer par rapport au théorème continu.

(i) **\(\Omega\) doit être borné.** Sans cela, la masse peut s'échapper à l'infini : prends une bosse fixe et translate-la de plus en plus loin. La suite est bornée dans \(H^1\), mais aucune sous-suite ne converge — chaque terme est « ailleurs » que le précédent.

(ii) **L'exposant critique est exclu** : \(q < p^*\) strictement. L'injection \(H^k \subset L^{p^*}\) est continue mais pas compacte. En \(d = 3\), \(k = 1\) : \(H^1 \subset L^6\) est continue, et compacte dans \(L^q\) seulement pour \(q < 6\). C'est une subtilité classique en exo — on gagne la compacité en renonçant à un peu d'intégrabilité.
:::

[[sim:efuite]]

:::box
**Résultat — le cas qu'on utilise tout le temps (Prop. 1.31 du poly)**

Si \(\Omega\) est régulier borné et \((u_n)\) est bornée dans \(H^1(\Omega)\), alors on peut en extraire une sous-suite qui converge dans \(L^2(\Omega)\).
:::

C'est le cas \(k = 1\), \(q = 2\) : en \(d \le 2\) c'est direct, et en \(d > 2\) on a \(p^* = \frac{2d}{d-2} > 2\), donc \(q = 2\) est bien strictement sous l'exposant critique — la compacité s'applique.

Une note de vocabulaire : ce résultat est universellement appelé **théorème de Rellich** (ou Rellich–Kondrachov) dans la littérature, mais ton poly l'énonce sans le nommer. Tu rencontreras le nom ailleurs ; sache qu'il désigne cette proposition.

### Le binôme Hölder + Sobolev : deux outils, deux facteurs

En exo, l'injection vient presque toujours accompagnée de Hölder. La raison est simple : les deux agissent sur des facteurs différents du même produit.

:::box
**Résultat — inégalité de Hölder**

\[ \left|\int_\Omega f g\right| \le \|f\|_{L^p}\,\|g\|_{L^q}, \qquad \tfrac1p + \tfrac1q = 1. \]

Cauchy–Schwarz en est le cas \(p = q = 2\) — le seul où les deux exposants coïncident. C'est précisément ce qui fait de \(L^2\) l'unique \(L^p\) auto-conjugué, donc le seul où les deux facteurs d'un produit vivent dans le même espace : c'est cette symétrie qui autorise le produit scalaire \(\langle f, g\rangle = \int fg\), et donc toute la structure hilbertienne du cours. Hölder, lui, permet la dissymétrie : un facteur peu intégrable à condition que l'autre le soit beaucoup. Il se généralise à \(n\) facteurs dès que \(\sum_i \frac{1}{p_i} = 1\).
:::

**Le schéma, invariant : Hölder sépare, Sobolev convertit.** Pour majorer \(\int_\Omega f v\) :

\[ \left|\int_\Omega fv\right| \;\underbrace{\le \|f\|_{L^p}\,\|v\|_{L^q}}_{\text{Hölder : sépare les facteurs}} \;\underbrace{\le C\,\|f\|_{L^p}\,\|v\|_{H^1}}_{\text{Sobolev : convertit la norme de } v}. \]

Le premier facteur est une donnée, on n'en fait rien de plus ; le second est une norme sur la fonction test, et c'est elle qu'il faut ramener à \(\|\cdot\|_{H^1}\) — seule norme que Lax–Milgram comprend.

[[sim:eholder]]

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Quand y penser — et quand s'en passer.**

Pas besoin de Hölder quand \(f \in L^2\) : Cauchy–Schwarz suffit, et la conversion \(\|v\|_{L^2} \le \|v\|_{H^1}\) est gratuite (\(L^2\) est un morceau de la norme \(H^1\)). Aucune injection nécessaire. C'est le cas le plus fréquent du cours.

Hölder devient nécessaire dans exactement deux situations :

- la donnée est dans un \(L^p\) exotique (\(p \ne 2\)) — par exemple \(f \in L^{6/5}\) en \(d = 3\) : Hölder donne \(\|f\|_{L^{6/5}}\|v\|_{L^6}\), puis \(H^1 \subset L^6\) convertit ;
- il y a plus de deux facteurs — Cauchy–Schwarz n'en gère que deux. Pour \(\int uvw\) en \(d = 3\) : \(\frac13 + \frac13 + \frac13 = 1\) donne \(\|u\|_{L^3}\|v\|_{L^3}\|w\|_{L^3}\), puis \(H^1 \subset L^6 \subset L^3\) (sur un borné) convertit chaque facteur.

Le signal de reconnaissance : un terme non linéaire, ou une donnée dans un \(L^p\) inhabituel.

Et pourquoi ça compte vraiment : l'annexe interdit de multiplier deux distributions (\(\delta^2\) n'a pas de sens). Une EDP non linéaire contient pourtant des produits (\(u^2\), \(u\nabla u\)). Ce qui sauve la situation, c'est que \(u \in H^1\) n'est pas une distribution quelconque : par l'injection, c'est une fonction \(L^6\), et le produit de fonctions \(L^6\) est parfaitement défini. L'injection rachète l'intégrabilité qui manquait — et c'est pourquoi la dimension est critique : en \(d\) grand, \(p^*\) diminue et certains termes non linéaires cessent d'être admissibles.
:::

:::box
**À retenir · et en exo**

**À retenir.** Une injection est une application linéaire continue \(u \mapsto u\) : son contenu utile est l'inégalité \(\|u\|_X \le C\|u\|_{H^k}\). Elle sert à troquer du contrôle sur les dérivées contre de l'intégrabilité ou de la continuité : \(u\) reste dans \(H^k\), on gagne seulement une lecture de plus (c'est l'inégalité qui est à sens unique, pas la fonction qui changerait). Échelle emboîtée : \(H^r \subset H^s\) pour \(s \le r\). Le seuil est \(d\) contre \(2k\) : \(d > 2k \Rightarrow L^{p^*}\) (calculer \(\frac{1}{p^*} = \frac12 - \frac kd\)) ; \(d = 2k \Rightarrow\) tous les \(L^q\) finis (pas \(L^\infty\)) ; \(d < 2k \Rightarrow\) continu. Réflexes : \(d = 3, k = 1 \to L^6\) ; \(d = 1 \to\) continu. Pour du \(C^k\) : il faut \(s - k > \frac d2\). Compacité : exige \(\Omega\) borné, et l'exposant critique est exclu (\(q < p^*\)). Cas maître : borné dans \(H^1\) ⇒ sous-suite convergeant fortement dans \(L^2\) (« Rellich », non nommé dans le poly).

**En exo.** Hölder sépare, Sobolev convertit — pense au binôme dès qu'il y a un terme non linéaire ou une donnée dans un \(L^p\) exotique ; avec \(f \in L^2\), Cauchy–Schwarz seul suffit. Dès qu'une norme autre que \(\|\cdot\|_{H^1}\) apparaît dans une majoration, c'est le signal qu'il faut une injection pour la convertir — on doit toujours finir sur \(\|v\|_{H^1}\), seule norme que Lax–Milgram comprend. Usages types : montrer qu'une forme \(b(v) = \int fv\) est continue quand \(f\) est peu intégrable (Hölder puis injection) ; donner un sens à \(v(x_0)\) (d'où \(\delta \in H^{-1}\) en 1D et l'interpolation du ch. 3) ; donner un sens à un terme non linéaire comme \(\int u^2 v\) (l'annexe interdit de multiplier des distributions : c'est l'injection qui rachète l'intégrabilité manquante) ; et enfin extraire une sous-suite fortement convergente pour passer à la limite (module 9). Vérifie toujours « \(\Omega\) borné » avant d'invoquer la compacité.
:::

## 9. Le moteur d'existence : la convergence faible

*Hors programme — gardé pour la culture : c'est ce qui explique d'où sort une solution, et le socle théorique de la méthode de Galerkin (complément ch. 3).*

**Le manque.** Jusqu'ici, l'existence tombait d'un théorème abstrait : Lax–Milgram affirme qu'une solution existe, sans jamais la construire ni dire d'où elle sort — et il ne couvre que le linéaire coercif. Il manque une seconde voie : fabriquer la solution, par approximations successives. Mais le dernier geste de cette voie — « la suite est bornée, donc on en extrait une limite » — est faux en dimension infinie.

:::box
**Résultat — avertissement : on change de régime**

Ce module n'est pas la suite de la route Lax–Milgram, c'est une route parallèle. Le cours contient en fait deux mécanismes d'existence :

- **Régime abstrait** (modules 1–7) : formulation faible → continuité + coercivité → Lax–Milgram. Aucune suite, aucune extraction, aucune convergence faible. Tout est direct.
- **Régime constructif** (modules 8–9) : on approche, on borne, on extrait, on passe à la limite. C'est la méthode directe — indispensable dès qu'on sort du linéaire coercif (problèmes non linéaires, minimisation d'énergie), et c'est aussi le fondement théorique de la méthode de Galerkin et des éléments finis (complément ch. 3).

Autrement dit : ce module est moins un prolongement de Lax–Milgram qu'une introduction au chapitre 3.
:::

:::box
**Résultat — le fil du module, en trois points**

(1) **Le problème.** Une suite bornée en dimension infinie n'a pas forcément de sous-suite convergente. On est bloqué au moment d'extraire une limite.

(2) **La parade.** On abaisse l'exigence : \(u_n \rightharpoonup u\) signifie \(\langle u_n, v\rangle \to \langle u, v\rangle\) pour tout \(v\). Avec cette définition plus faible, toute suite bornée a une sous-suite faiblement convergente.

(3) **Le prix.** La limite est plus fragile. Pour les termes linéaires cela suffit ; pour les produits, non — il faut alors la compacité de \(H^1 \hookrightarrow L^2\) pour remonter au fort.
:::

Tout le reste du module développe ou illustre ces trois points.

### Pourquoi on approche — et pourquoi pas n'importe comment

\(H^1_0\) est de dimension infinie : on n'y sait pas résoudre « à la main ». On fabrique donc des solutions approchées, en trois temps.

**Temps 1 — construire, là où l'on sait faire.** On remplace \(H\) par un sous-espace \(H_n\) de dimension finie, et on cherche \(u_n \in H_n\) vérifiant

\[ a(u_n, v_n) = L(v_n) \qquad \text{pour tout } v_n \in H_n. \]

Dans \(H_n\), cela devient un simple système linéaire : l'existence ne pose aucun problème. C'est la méthode de Galerkin (complément ch. 3), vue ici non comme une méthode de calcul mais comme un outil de démonstration.

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Pourquoi ne pas prendre des \(u_n\) au hasard dans \(H\) ?** On pourrait : on en extrairait même une limite faible. Mais cette limite n'aurait aucune raison d'être solution. L'extraction ne fabrique pas de solution — elle ne fait que sélectionner une limite parmi ce qu'on lui donne. Donne-lui n'importe quoi, elle rend n'importe quoi.

Ce qui fait des \(u_n\) de Galerkin de bons candidats, c'est qu'ils résolvent déjà l'équation, partiellement : \(a(u_n, v_n) = L(v_n)\) contre toutes les fonctions test de \(H_n\) — pas encore contre celles de \(H\). Et comme les \(H_n\) grossissent et que leur réunion est dense, ce « toutes celles de \(H_n\) » devient « toutes celles de \(H\) » à la limite. C'est cette propriété, et elle seule, qui survit au passage à la limite et fait de \(u\) une solution.

Division du travail : la construction fournit des candidats qui ont la bonne propriété, l'estimation a priori les empêche de partir à l'infini, la compacité faible en extrait une limite, et le passage à la limite transfère la propriété de \(u_n\) vers \(u\). Retire le premier ingrédient et les trois autres tournent à vide.
:::

**Temps 2 — borner uniformément.** On teste l'équation approchée avec \(v_n = u_n\) :

\[ \alpha\|u_n\|^2 \le a(u_n, u_n) = L(u_n) \le \|L\|\,\|u_n\| \quad\Longrightarrow\quad \|u_n\| \le \frac{\|L\|}{\alpha}. \]

Le point décisif : cette borne ne dépend pas de \(n\). Toutes les approximations vivent dans une même boule. C'est l'**estimation a priori** — et l'on voit ici pourquoi elle précède l'existence au lieu d'en découler : elle sert à la construire.

**Temps 3 — passer à la limite.** On voudrait extraire de \((u_n)\) une sous-suite convergente. C'est exactement là que tout casse.

### Le mur : Bolzano–Weierstrass ne s'applique pas

Rappel de ce théorème : en dimension finie, toute suite bornée admet une sous-suite convergente. Son hypothèse est « être en dimension finie ».

Elle n'est pas vérifiée ici. Chaque \(u_n\) est construit dans un \(H_n\) de dimension finie, mais la suite \((u_n)\) n'habite aucun de ces espaces : elle vit dans \(H\), de dimension infinie (les \(H_n\) grossissent, et leur réunion est dense dans \(H\)). Le théorème ne s'applique donc pas.

**Et on ne peut pas le contourner.** On pourrait vouloir l'appliquer à l'intérieur d'un \(H_n\) fixé, qui est bien de dimension finie. Mais ce \(H_n\) ne contient qu'un nombre fini de termes de la suite — tous les suivants vivent dans des espaces plus grands. Or extraire une sous-suite demande une infinité de termes. Cela ne donne rien.

**Pire : l'énoncé lui-même devient faux.** Prends une base hilbertienne \((e_n)\) de \(H\) : chaque \(e_n\) est de norme 1, la suite est donc bornée. Mais pour \(n \ne m\), Pythagore donne

\[ \|e_n - e_m\|^2 = \|e_n\|^2 + \|e_m\|^2 = 2. \]

Deux termes distincts restent à distance \(\sqrt2\) : ils ne se rapprochent jamais, aucune sous-suite n'est de Cauchy. C'est un fait général — la boule unité fermée d'un espace de dimension infinie n'est jamais compacte pour la norme. Intuition : il y a « trop de directions », une suite peut se promener indéfiniment d'une direction orthogonale à l'autre sans sortir de la boule ni se stabiliser.

[[sim:ebase]]

Bolzano–Weierstrass n'est donc pas un outil dont on dispose : c'est l'outil qu'on voudrait avoir, et qui n'existe pas ici.

### La parade : abaisser l'exigence

Deux issues : rendre la boule compacte (impossible, c'est un théorème), ou changer ce que « converger » veut dire. C'est la seconde qu'on prend.

:::box
**Définition — convergence faible**

\((u_n)\) converge faiblement vers \(u\), noté \(u_n \rightharpoonup u\), si

\[ \langle u_n, v\rangle \to \langle u, v\rangle \qquad \text{pour tout } v \in H. \]

On n'exige plus que \(u_n\) s'approche de \(u\) en norme, seulement qu'aucun témoin \(v\) ne parvienne à les distinguer à la limite. C'est le même changement de regard que pour les distributions : juger un objet par ses mesures, pas en lui-même.
:::

:::box
**Résultat — compacité faible — le théorème central**

De toute suite bornée d'un espace de Hilbert, on peut extraire une sous-suite faiblement convergente.
:::

Voilà la raison d'être de toute la notion. Ce théorème ne restaure pas Bolzano–Weierstrass — celui-ci reste faux en dimension infinie. Il le remplace par un énoncé analogue, à conclusion plus faible, mais qui, lui, est vrai ici. C'est exactement le rôle qu'on attendait, à l'exigence près qu'on a dû abaisser.

:::box
**L'idée de la preuve (ce qui la fait marcher)**

Vérifie sur le contre-exemple qui bloquait tout : la base \((e_n)\) ne converge pas fortement, mais elle converge faiblement vers 0. En effet, \(\langle e_n, v\rangle\) est le \(n\)-ième coefficient de Fourier de \(v\), et la série \(\sum_n|\langle e_n, v\rangle|^2 = \|v\|^2\) converge — donc son terme général tend vers 0. La suite qui empêchait d'extraire devient convergente au sens faible.
:::

### Ce que ça coûte

Le **trémolo** \(u_n(x) = \sin(2\pi nx)\) sur \(]0,1[\) montre le prix à payer. On a \(u_n \rightharpoonup 0\) : contre toute sonde \(v\) fixée, les oscillations se moyennent à zéro (Riemann–Lebesgue). Mais \(\|u_n\|_{L^2} = 1/\sqrt2\) ne tend pas vers 0 : pas de convergence forte. L'énergie ne disparaît pas, elle part dans des fréquences de plus en plus hautes, où aucun témoin fixe ne la voit — le trémolo devient inaudible sans que le son s'arrête.

[[sim:etremolo]]

:::box
**Résultat — les deux propriétés qui encadrent la faiblesse**

(i) **Réciproque partielle.** Si \(u_n \rightharpoonup u\) et \(\|u_n\| \to \|u\|\), alors \(u_n \to u\) fortement.

(ii) **Semi-continuité inférieure.** Si \(u_n \rightharpoonup u\), alors \(\|u\| \le \liminf_n \|u_n\|\).
:::

:::box
**L'idée de la preuve (ce qui la fait marcher)**

(i) se prouve en une ligne, et dit exactement ce qui manque au faible pour être fort :

\[ \|u_n - u\|^2 = \|u_n\|^2 - 2\langle u_n, u\rangle + \|u\|^2 \longrightarrow \|u\|^2 - 2\|u\|^2 + \|u\|^2 = 0. \]

Ce qui manque, c'est donc le contrôle de la norme, rien d'autre. Sur le trémolo : la convergence faible a lieu, mais \(\|u_n\| = 1/\sqrt2 \not\to 0 = \|0\|\) — précisément ce qui bloque.

(ii) dit que la norme peut chuter à la limite, jamais augmenter. C'est la traduction exacte de « de l'énergie s'échappe » : sur le trémolo, \(\|u_n\| = 1/\sqrt2\) mais la limite faible est nulle. Cette inégalité est centrale en calcul des variations : quand on minimise une énergie, elle garantit que la limite n'est pas pire que la borne inférieure visée — c'est ce qui fait aboutir la méthode directe.
:::

Deux compléments utiles : toute suite faiblement convergente est bornée (conséquence de Banach–Steinhaus), et la limite faible est unique. Enfin, en dimension finie, faible et fort coïncident — signe que cette notion est faite pour la dimension infinie.

### Le pont : compacité = faible devient fort

:::box
**Résultat — opérateur compact et convergence faible**

Si \(T\) est un opérateur compact et \(u_n \rightharpoonup u\) faiblement, alors \(T(u_n) \to T(u)\) fortement.
:::

C'est la charnière entre les modules 8 et 9. Appliqué à \(T\) = l'injection \(H^1 \hookrightarrow L^2\) (l'application \(u \mapsto u\) du module 8), compacte lorsque \(\Omega\) est borné, il donne le résultat qu'on utilise en permanence :

\[ u_n \rightharpoonup u \text{ dans } H^1 \quad\Longrightarrow\quad u_n \to u \text{ fortement dans } L^2. \]

Le passage n'est pas automatique. On ne « déduit » pas le fort du faible : il faut un opérateur compact pour l'effectuer. Sans lui, l'implication est simplement fausse.

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Pourquoi gagne-t-on quelque chose ?** À première vue c'est suspect : on part du faible et on arrive au fort. Mais regarde ce qu'on a payé — on a changé d'espace. Le faible était dans \(H^1\), le fort est dans \(L^2\), espace moins exigeant où seule la fonction compte, pas sa dérivée. On échange de l'information sur \(\nabla u\) contre de la force sur \(u\). Rien n'est gratuit.

**Le mécanisme.** \(T\) compacte veut dire : elle envoie les bornés sur des ensembles relativement compacts. Or une suite faiblement convergente est bornée (Banach–Steinhaus). Donc \((u_n)\) est bornée dans \(H^1\), donc \((T(u_n))\) vit dans un compact de \(L^2\) — et dans un compact, il n'y a plus assez de place pour éviter de converger : on extrait une sous-suite fortement convergente, dont la limite ne peut être que \(T(u)\), puis on montre que c'est la suite entière. L'opérateur compact comprime : il ramène une suite qui s'étalait dans \(H^1\) dans une partie compacte de \(L^2\).

**Pourquoi \(\Omega\) borné est vital.** Sinon l'énergie s'échappe à l'infini : prends une bosse fixe et translate-la, \(u_n(x) = \varphi(x - n)\). Bornée dans \(H^1\) (c'est toujours la même bosse), mais \(\|u_n - u_m\|_{L^2}\) reste constante dès que les bosses ne se recouvrent plus : aucune convergence forte. Sur un borné, il n'y a nulle part où fuir.
:::

### Passer à la limite : le bon produit scalaire fait tout

Reste le geste final : faire tendre \(n\) vers l'infini dans \(a(u_n, v) = L(v)\), c'est-à-dire dans \(\int_\Omega\nabla u_n\cdot\nabla v\). C'est ici qu'un choix fait au module 6 paie.

Rappelle-toi : sur \(H^1_0\) on dispose de deux produits scalaires,

\[ \langle u, v\rangle_{H^1} = \int uv + \int\nabla u\cdot\nabla v \qquad\text{et}\qquad \langle u, v\rangle_* = \int\nabla u\cdot\nabla v, \]

et l'inégalité de Poincaré (module 4) garantit que leurs normes sont équivalentes. Or deux normes équivalentes donnent les mêmes formes linéaires continues, donc exactement la même notion de convergence faible. On peut donc choisir celui qui arrange — et c'est \(\langle\cdot,\cdot\rangle_*\).

Avec ce choix, la définition même de \(u_n \rightharpoonup u\) dans \(H^1_0\) s'écrit

\[ \int_\Omega\nabla u_n\cdot\nabla v \longrightarrow \int_\Omega\nabla u\cdot\nabla v \qquad \text{pour tout } v \in H^1_0. \]

C'est littéralement le passage à la limite cherché : il n'y a rien à démontrer, c'est la définition lue avec le bon produit scalaire. Donc \(a(u_n, v) \to a(u, v)\), et comme \(a(u_n, v) = L(v)\) pour tout \(n\), on obtient \(a(u, v) = L(v)\) : \(u\) est solution.

:::box
**L'idée de la preuve (ce qui la fait marcher)**

Voilà l'usage le plus net du produit scalaire d'énergie \(\langle\cdot,\cdot\rangle_*\) (module 6). Avec \(\langle\cdot,\cdot\rangle_{H^1}\), il faudrait décomposer et traiter séparément les deux morceaux \(\int u_n v\) et \(\int\nabla u_n\cdot\nabla v\) ; avec \(\langle\cdot,\cdot\rangle_*\), la convergence faible est le résultat voulu. C'est encore Poincaré qui travaille en coulisse, en légitimant le changement de produit scalaire.

**Et la convergence forte \(L^2\), alors ?** Elle ne sert pas ici. Dans un problème linéaire, la convergence faible suffit à tout — le terme \(\int\nabla u_n\cdot\nabla v\) est linéaire en \(u_n\), et le faible est fait pour ça. La compacité de l'injection n'intervient que face à un terme non linéaire comme \(\int u_n^2 v\), où le faible échoue parce qu'il ne passe pas aux produits. Remarque où se situe alors la non-linéarité : sur \(u\) lui-même, jamais sur son gradient — et c'est précisément sur \(u\) que porte le fort \(L^2\). La répartition tombe juste.
:::

**Pourquoi pas du fort dans \(H^1\), qui serait plus confortable ?** Parce qu'on ne peut pas l'avoir : l'identité \(H^1 \to H^1\) n'est jamais compacte en dimension infinie — c'est exactement l'énoncé faux qui a ouvert ce module. La compacité de \(H^1 \hookrightarrow L^2\) ne fonctionne que parce que les deux espaces diffèrent : c'est le saut d'un cran qui la finance. Heureusement, on vient de voir qu'on n'en a pas besoin.

### La machine à existence, assemblée

Le mouvement complet, vers lequel tendait tout le chapitre :

1. on construit des solutions approchées en dimension finie, et on obtient une borne a priori uniforme (en testant avec \(v_n = u_n\)) ;
2. la borne donne, par compacité faible, une sous-suite \(u_n \rightharpoonup u\) ;
3. on passe à la limite dans les termes linéaires — immédiat avec le produit scalaire \(\langle\cdot,\cdot\rangle_*\), pour lequel la convergence faible est l'énoncé \(\int\nabla u_n\cdot\nabla v \to \int\nabla u\cdot\nabla v\) ;
4. pour les termes non linéaires, le faible ne suffit pas (il ne passe pas aux produits) : on invoque la compacité de \(H^1 \hookrightarrow L^2\) pour obtenir le fort dans \(L^2\), qui, lui, passe aux produits ;
5. la limite \(u\) vérifie la formulation : c'est une solution.

Chaque pièce a un rôle non interchangeable : \(H^1_0\) (le bon espace), Poincaré et la coercivité (la borne), la complétude (les limites existent), la compacité faible (l'extraction), la compacité de l'injection (le fort là où le non-linéaire l'exige).

[[sim:emachine]]

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Est-ce « la méthode de Galerkin » ?** En partie, et la nuance vaut d'être posée. Galerkin, c'est l'étape 1 seule : remplacer \(H\) par \(H_n\) et résoudre \(a(u_n, v_n) = L(v_n)\). Rien de plus. Le schéma complet ci-dessus, c'est Galerkin plus l'estimation a priori, l'extraction et le passage à la limite — on l'appelle souvent Faedo–Galerkin quand la construction est de ce type.

Et attention, Galerkin sert à deux fins opposées selon le chapitre. Au chapitre 3, \(u_n\) est le but : on veut le calculer, et on mesure l'erreur \(\|u - u_n\|\) (lemme de Céa). Ici, \(u_n\) n'est qu'un échafaudage : on le construit pour le jeter, seule la limite \(u\) nous intéresse.

Enfin, le même squelette (borner → extraire faiblement → passer à la limite) porte le nom de méthode directe dans un contexte voisin : celui du calcul des variations, où la suite n'est pas construite par Galerkin mais prise minimisante pour l'énergie \(J\) — et où c'est la semi-continuité inférieure (vue plus haut) qui conclut que la limite est bien un minimiseur. Deux variantes, un seul squelette.
:::

:::box
**À retenir · et en exo**

**À retenir.** Le schéma d'existence : approcher en dimension finie → borner uniformément → extraire → passer à la limite. Les \(u_n\) ne sont pas quelconques : chacun résout déjà l'équation sur son \(H_n\), et c'est cette propriété qui survit à la limite. Le schéma casse au temps 3 : Bolzano–Weierstrass ne s'applique pas (la suite vit dans \(H\), de dimension infinie) et son énoncé y est même faux (base hilbertienne : \(\|e_n - e_m\| = \sqrt2\), aucune sous-suite de Cauchy). D'où la convergence faible : \(\langle u_n, v\rangle \to \langle u, v\rangle\) pour tout \(v\) — et toute suite bornée a une sous-suite faiblement convergente, énoncé qui remplace Bolzano–Weierstrass (il ne le restaure pas) avec une conclusion plus faible. Ce module relève du régime constructif, pas de la route Lax–Milgram : c'est le socle théorique de Galerkin (ch. 3) — Galerkin étant l'étape de construction seule, pas le schéma entier. Passage à la limite : prends le produit scalaire \(\langle\cdot,\cdot\rangle_* = \int\nabla u\cdot\nabla v\) (légitime par Poincaré) et la convergence faible est le résultat voulu. Prix : faible ≠ fort (trémolo \(\sin(2\pi nx) \rightharpoonup 0\) avec \(\|u_n\| = 1/\sqrt2\)). Il manque exactement la norme : faible + \(\|u_n\| \to \|u\|\) = fort. Et la norme ne peut que chuter : \(\|u\| \le \liminf\|u_n\|\). Un opérateur compact convertit faible en fort ; avec \(H^1 \hookrightarrow L^2\) (borné) : faible-\(H^1\) ⇒ fort-\(L^2\).

**En exo.** Pour montrer \(u_n \rightharpoonup 0\) : établir \(\langle u_n, v\rangle \to 0\) sur un ensemble dense de \(v\), plus la bornitude (la densité suffit parce que la suite est bornée). Ne jamais conclure au fort à partir du faible sans argument de compacité — ni passer à la limite dans un produit avec du faible seul. Vérifier « \(\Omega\) borné » avant d'invoquer la compacité de l'injection.
:::

## La carte du chapitre, en une page

Tout le chapitre est une seule machine. Voici ses pièces et l'ordre dans lequel elles s'emboîtent :

:::box
**À retenir · et en exo**

**Le fil, d'un bout à l'autre.**

1. **Problème** : \(-\Delta u = f\), mais les solutions physiques ne sont pas \(C^2\) (module 1).
2. **Affaiblir** : multiplier par \(v\), intégrer, IPP ⇒ formulation faible, une seule dérivée (module 2).
3. **Le bon espace** : \(H^1\) / \(H^k\), fonction + dérivées dans \(L^2\), avec une géométrie ; dérivée faible ; espace complet (module 2).
4. **Le bord** : \(H^1_0\) = « nul au bord » par clôture (module 3) ; trace \(\gamma\) pour le lire vraiment, avec \(H^1_0 = \{\gamma = 0\}\) (module 5).
5. **La borne** : Poincaré donne la coercivité de l'énergie sur \(H^1_0\) (module 4).
6. **L'existence** : Green → formulation variationnelle → Lax–Milgram (continuité + coercivité) ⇒ solution unique et stable (module 6).
7. **Seconds membres singuliers** : \(H^{-1} = (H^1_0)'\) accueille \(\delta\) ; \(-\Delta : H^1_0 \to H^{-1}\) isomorphisme (module 7).
8. **Régularité** : injections de Sobolev (\(d\) vs \(2k\)) — et, hors programme, leur version compacte (module 8).
9. **L'autre route** (hors programme) : convergence faible pour extraire, compacité de l'injection pour renforcer, passage à la limite (module 9).

**Un mot sur la structure.** Les points 1 à 6 forment la route abstraite : elle s'arrête à Lax–Milgram, et ne fait intervenir aucune suite. Les points 8 et 9 forment la route constructive (méthode directe) : on approche, on borne, on extrait, on passe à la limite. La seconde n'est pas la suite de la première — c'est une alternative, nécessaire hors du cadre linéaire coercif, et c'est elle qui fonde la méthode de Galerkin du chapitre 3.

Si tu sais raconter cette histoire d'un trait — pourquoi chaque flèche mène à la suivante — tu as le chapitre, bien plus solidement que par cœur.
:::

[[sim:ecarte]]

*Fin du cours — chapitre 1. Travaille-le un module à la fois.*

## Vérification des connaissances

*QCM de fin de chapitre ajouté par Claude, tiré uniquement de ce cours (modules 1 à 9). Une ou plusieurs bonnes réponses par question. En dessous de 13 / 18, relis les modules des questions ratées : le bouton « Voir la réponse dans le cours » t'y emmène.*

:::qcm Vérification — Sobolev, formulation faible, Lax–Milgram
## Modules 1 et 2 : affaiblir l'équation
1. Les trois gestes de la formulation faible sont…
a) multiplier par \(v\), intégrer, faire une IPP
b) dériver, intégrer, prendre la trace
c) discrétiser, assembler, résoudre
d) multiplier par \(u\), dériver, passer à la limite
= a · Toujours les mêmes, pour toute EDP linéaire.
2. Une équation d'ordre \(2m\) se pose naturellement dans…
a) \(H^{2m}\)
b) \(H^m\) : l'IPP répartit les dérivées à parts égales entre \(u\) et \(v\)
c) \(L^2\)
d) \(C^{2m}\)
= b · Le \(k\) de l'espace est la moitié de l'ordre de l'équation. Pour Poisson (\(2m=2\)) : \(H^1\).
3. Pourquoi \(L^2\) plutôt qu'un autre \(L^p\) ?
a) C'est le seul \(L^p\) qui porte un produit scalaire et soit complet : le seul Hilbert
b) C'est le seul \(L^p\) qui contienne les fonctions continues
c) C'est le plus petit des \(L^p\)
d) Par pure convention
= a · Le produit scalaire donne une projection, et la complétude rend l'existence démontrable.
4. Pour montrer qu'une fonction est dans \(H^1\), on…
a) calcule sa dérivée faible et vérifie qu'elle est dans \(L^2\)
b) vérifie qu'elle est continue
c) vérifie qu'elle est dérivable partout
d) calcule sa trace
= a · Un simple coin ne gêne pas ; un saut de \(u\) fait surgir un \(\delta\) et disqualifie.
## Modules 3 à 5 : le bord
5. Pourquoi faut-il une condition au bord ?
a) Sans elle, l'équation a une infinité de solutions (\(-u''=0\) donne toutes les droites)
b) Pour que \(f\) soit dans \(L^2\)
c) Pour que la dérivée faible existe
d) Elle n'est pas nécessaire
= a · L'équation fixe la forme intérieure, le bord fixe l'ancrage : il encode l'action du monde extérieur.
6. Une identité vraie sur \(\mathcal{D}(\Omega)\) se prolonge par densité…
a) à tout \(H^1(\Omega)\)
b) seulement à \(H^1_0(\Omega)\)
c) à \(L^1_{loc}\)
d) jamais
= b · \(H^1_0\) est la fermeture de \(\mathcal{D}\) : sur un borné, l'extension s'arrête là.
7. L'inégalité de Poincaré \(\|u\|_{L^2}\le C_\Omega\|\nabla u\|_{L^2}\) exige…
a) \(u\) nulle au bord, ce qui exclut les constantes non nulles
b) \(\Omega\) borné, ce qui empêche le plateau qui s'étale
c) \(u\in H^2\)
d) \(f\ge 0\)
= a,b · Les deux hypothèses jouent des rôles distincts et indispensables.
8. Quelles affirmations sur la trace sont justes ?
a) \(L^2\) n'a pas de trace ; \(H^1\) en a une
b) En 1D, \(H^1\subset C^0\) : chaque classe a un unique représentant continu
c) \(H^1_0=\{u\in H^1 : \gamma(u)=0\}\)
d) La trace d'une fonction de \(L^2\) se lit en prenant n'importe quel représentant
= a,b,c · Une classe de \(L^2\) peut être modifiée sur le bord sans changer : sa valeur au bord n'a pas de sens.
9. Pour ramener une condition de Dirichlet non homogène \(u=g\) à \(H^1_0\), on…
a) retranche un relèvement de \(g\)
b) applique Poincaré
c) passe à Neumann
d) prend \(g=0\)
= a · On travaille alors sur \(u\) moins le relèvement, qui est nul au bord.
## Module 6 : l'existence
10. Lax–Milgram demande…
a) \(V\) Hilbert, \(b\) linéaire continue, \(a\) bilinéaire continue et coercive
b) \(a\) symétrique
c) \(f\) continue
d) \(\Omega\) de classe \(C^2\)
= a · La symétrie n'est pas requise : c'est pourquoi le cours passe par Lax–Milgram, qui couvre aussi le transport et la convection-diffusion.
11. Pour le laplacien de Dirichlet, d'où vient la coercivité ?
a) De l'inégalité de Poincaré
b) De Cauchy–Schwarz
c) De la régularité elliptique
d) Du principe du maximum
= a · La continuité est facile (Cauchy–Schwarz) ; la coercivité, c'est Poincaré.
12. Si \(a\) est symétrique, résoudre le problème revient à…
a) minimiser une énergie, c'est-à-dire projeter
b) maximiser une énergie
c) inverser une matrice pleine
d) rien de particulier
= a · Sans symétrie, il n'y a pas d'énergie à minimiser, mais Lax–Milgram donne quand même l'existence.
13. Dans la formulation faible de Dirichlet, pourquoi le terme de bord de Green disparaît-il ?
a) Parce que \(v\in H^1_0\)
b) Parce que \(f\in L^2\)
c) Parce que \(a\) est symétrique
d) Parce que \(\Omega\) est borné
= a · Le terme de bord conservé donne Neumann.
## Modules 7 à 9
14. Quelles affirmations sur \(H^{-1}\) sont justes ?
a) C'est le dual de \(H^1_0\)
b) La donnée du problème est la forme linéaire \(L\), pas forcément une fonction \(f\)
c) Pour montrer \(L\in H^{-1}\), on majore \(|L(v)|\) par \(C\|v\|_{H^1}\)
d) Une charge ponctuelle n'y a jamais sa place
= a,b,c · Une charge ponctuelle n'est représentable par aucune fonction, mais \(\delta\) est dans \(H^{-1}\) en dimension 1.
15. Injection de Sobolev de \(H^k\) en dimension \(d\) : quelles affirmations sont justes ?
a) Si \(d<2k\), on obtient la continuité
b) Si \(d>2k\), on obtient \(L^{p^*}\) avec \(\frac1{p^*}=\frac12-\frac kd\)
c) Si \(d=2k\), on obtient tous les \(L^q\) finis, mais pas \(L^\infty\)
d) L'injection change la fonction \(u\)
= a,b,c · \(u\) reste dans \(H^k\) : on gagne seulement une lecture de plus.
16. Dans une majoration, une norme autre que \(\|\cdot\|_{H^1}\) apparaît. Que faire ?
a) Utiliser une injection pour revenir à \(\|v\|_{H^1}\), seule norme que Lax–Milgram comprend
b) Rien, la majoration est finie
c) Changer d'espace
d) Appliquer le principe du maximum
= a · Hölder sépare, Sobolev convertit.
17. Pourquoi la convergence faible est-elle nécessaire dans le schéma d'existence ?
a) Bolzano–Weierstrass est faux en dimension infinie : une base hilbertienne n'a aucune sous-suite de Cauchy
b) Parce que les \(u_n\) ne sont pas bornés
c) Parce que la convergence forte est toujours vraie
d) Parce que \(H\) n'est pas complet
= a · \(\|e_n-e_m\|=\sqrt2\). Toute suite bornée a en revanche une sous-suite faiblement convergente.
18. Quelles erreurs le module 9 interdit-il ?
a) Conclure à la convergence forte à partir de la faible sans argument de compacité
b) Passer à la limite dans un produit avec de la convergence faible seule
c) Invoquer la compacité de l'injection sans vérifier que \(\Omega\) est borné
d) Tester \(\langle u_n,v\rangle\) sur un ensemble dense quand la suite est bornée
= a,b,c · Tester sur un ensemble dense est justement la bonne méthode quand la suite est bornée.
:::
