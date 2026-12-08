# Annexe — Distributions, et complément chapitre 2

*EDP · 2A · ce qu'il faut des distributions pour les exos, puis les problèmes aux limites elliptiques*

## Annexe — Distributions : ce qu'il faut pour les exos de ce cours

Le chapitre des distributions est la fondation cachée de tout ce cours : la dérivée faible qui définit \(H^k\), l'espace \(\mathcal{D}(\Omega)\) des fonctions test, le dual \(\mathcal{D}'\) où vit \(H^{-1}\) — tout en vient. Voici, condensé, ce qui sert réellement en exo.

:::box
**Définition — distribution**

Une distribution \(T\) sur \(\Omega\) est une forme linéaire (continue) sur \(\mathcal{D}(\Omega)\) : à chaque fonction test \(\varphi\), elle associe un nombre \(\langle T, \varphi\rangle\). On ne retient de \(T\) que l'ensemble de ses réponses aux sondes — comme un thermomètre qui ne lit jamais une température ponctuelle, seulement une moyenne locale pesée par sa sensibilité \(\varphi\). Toute fonction \(f \in L^1_{loc}(\Omega)\) (localement intégrable) en définit une par \(\langle T_f, \varphi\rangle = \int_\Omega f\varphi\), et \(f = g\) p.p. ssi \(T_f = T_g\) : on identifie \(f\) et \(T_f\), et on écrit \(L^1_{loc} \subset \mathcal{D}'(\Omega)\). Piège : seules les fonctions de \(L^1_{loc}\) sont des distributions — pas « toute fonction ».
:::

[[sim:ethermo]]

:::box
**Définition — dérivée d'une distribution**

Pour \(T \in \mathcal{D}'(\Omega)\), on définit

\[ \langle \partial^\alpha T, \varphi\rangle = (-1)^{|\alpha|}\langle T, \partial^\alpha\varphi\rangle. \]

C'est l'IPP retournée en définition : le terme de bord disparaît car \(\varphi\) est à support compact, et toute la régularité repose sur \(\varphi\) (qui est \(C^\infty\)), jamais sur \(T\). Conséquence spectaculaire : toute distribution est indéfiniment dérivable — même \(\delta\), même un créneau. C'est exactement la dérivée faible du module 2 : \(\partial^\alpha T_f\) défini ci-dessus.
:::

:::box
**Résultat — formule des sauts**

Pour \(f\) de classe \(C^\infty\) par morceaux, avec points de discontinuité \((c_i)\),

\[ f' = f'_{reg} + \sum_i \big(f(c_i^+) - f(c_i^-)\big)\,\delta_{c_i}. \]

La dérivée usuelle ignore les sauts ; la dérivée distribution les voit et y place un Dirac pondéré par la hauteur du saut. Heaviside : \(H' = \delta\). Le cas \(|x|\) (coin, pas saut) : \(|x|' = \operatorname{sgn}(x)\) (fonction), \(|x|'' = 2\delta\) (Dirac) — c'est le calcul exact du module 2.
:::

[[sim:esauts]]

:::box
**L'idée de la preuve (ce qui la fait marcher)**

\(f \in H^k\) signifie exactement que \(\partial^\alpha T_f\) reste une fonction \(L^2\) pour tout \(|\alpha| \le k\) — aucun Dirac ne doit apparaître. Un saut de la dérivée \((k-1)\)-ième fait tomber un \(\delta\) et éjecte \(f\) de \(H^k\). C'est la version « distributions » de la règle « un coin coûte une dérivée, un saut en coûte une de plus ».
:::

:::box
**Définition — convergence dans \(\mathcal{D}'\)**

\(T_n \to T\) dans \(\mathcal{D}'(\Omega)\) signifie \(\langle T_n, \varphi\rangle \to \langle T, \varphi\rangle\) pour chaque sonde \(\varphi\) — une convergence sonde par sonde, très faible (la convergence \(L^p_{loc}\) l'implique, jamais l'inverse). Elle est continue pour la dérivation : \(T_n \to T \Rightarrow \partial^\alpha T_n \to \partial^\alpha T\). C'est elle qui permet de dériver une limite ou une série terme à terme sans précaution, et qui répare la discontinuité brutale de la dérivation classique.
:::

[[sim:ediracn]]

:::box
**À retenir · et en exo**

**À retenir.** \(L^1_{loc} \subset \mathcal{D}'\) (pas toute fonction). Dérivée : \(\langle\partial^\alpha T, \varphi\rangle = (-1)^{|\alpha|}\langle T, \partial^\alpha\varphi\rangle\) — un signe par dérivée, à ne jamais oublier. Un saut ⇒ un Dirac dans la dérivée ⇒ hors de \(L^2\) ⇒ hors de \(H^k\). Convergence \(\mathcal{D}'\) = sonde par sonde, plus faible que \(L^2\), mais suffisante pour construire des solutions par passage à la limite. Interdit : multiplier deux distributions (\(\delta^2\) n'a pas de sens) — on ne peut multiplier \(T\) que par une fonction \(C^\infty\). C'est pour ça que les EDP non linéaires ont besoin des injections de Sobolev (module 8) : elles rachètent l'intégrabilité qui manque pour donner un sens au produit. \(\mathcal{D}(\Omega)\) est dense dans \(L^p(\Omega)\), \(1 \le p < \infty\) (mais pas \(L^\infty\)) — c'est le même mécanisme, et la même réserve sur un borné, que \(\mathcal{D}\) dense dans \(H^k_0\) (module 3).

**En exo.** Pour montrer \(T \in \mathcal{D}'\) est en fait dans \(L^1_{loc}\) (voire \(L^2\)) : majorer \(|\langle T, \varphi\rangle|\) par \(C\|\varphi\|\) (Riesz). Pour calculer une dérivée avec sauts : dérivée classique loin des sauts + un \(\delta\) pondéré à chaque saut. Pour une convergence \(T_n \to T\) dans \(\mathcal{D}'\) : tester contre une \(\varphi\) générique et calculer la limite de \(\langle T_n, \varphi\rangle\).
:::

*Fin du cours — chapitre 1 et son annexe.*

## Complément — Chapitre 2 : problèmes aux limites elliptiques

Le chapitre 1 a construit la boîte à outils ; le chapitre 2 la fait tourner sur un vrai problème. On y gagne un protocole fixe — toujours le même, quel que soit l'énoncé — et quelques résultats nouveaux. Ce complément se concentre sur ce que le cours ci-dessus ne contient pas encore, et surtout sur comment réfléchir devant un exercice.

:::box
**À retenir · et en exo**

**Le protocole, valable pour tout le chapitre 2.**

1. Trouver le bon espace \(V\) (et où vit \(f\)).
2. Écrire la formulation variationnelle : \(a(u,v) = b(v)\) pour tout \(v \in V\).
3. Montrer l'équivalence avec le problème de départ (posé dans \(\mathcal{D}'\)).
4. Vérifier les hypothèses de Lax–Milgram : \(V\) Hilbert, \(b\) continue, \(a\) bilinéaire continue et coercive.
5. Conclure : existence, unicité, et estimation d'énergie.

Tous les exercices 2.1 à 2.6 sont ce protocole, avec une difficulté déplacée à chaque fois d'une étape à l'autre.
:::

### 1. Comment on trouve le bon espace (et pas seulement comment on le vérifie)

Le cours ci-dessus posait \(H^1_0\) comme le bon espace. Le chapitre 2 montre le raisonnement formel qui permet de le découvrir, et c'est une méthode réutilisable.

L'astuce : multiplier l'équation par \(u\) elle-même (pas par \(v\)), sans souci de rigueur, et regarder ce qu'il faut pour que les intégrales aient un sens. Sur \(-\Delta u = f\) :

\[ \int_\Omega(-\Delta u)\,u = \int_\Omega f u \;\xrightarrow{\text{Green}}\; \int_\Omega|\nabla u|^2 = \int_\Omega f u. \]

Lecture du résultat : le membre de gauche exige \(\nabla u \in L^2\), donc \(u \in H^1\) ; la condition \(u = 0\) au bord impose \(H^1_0\). Et le membre de droite n'exige rien de plus de \(f\) que de savoir s'apparier avec un élément de \(H^1_0\) — c'est-à-dire d'être dans son dual \(H^{-1}\). On obtient d'un coup : \(V = H^1_0(\Omega)\) et \(f \in H^{-1}(\Omega)\).

:::box
**L'idée de la preuve (ce qui la fait marcher)**

Le geste à retenir : tester avec l'inconnue elle-même révèle l'espace naturel. On l'appelle l'estimation a priori ou d'énergie, et il resservira en permanence — c'est le même geste qui donnera la stabilité (§4) et la condition de compatibilité de l'exercice 2.5. En exo, si on te demande « dans quel espace chercher la solution ? », fais ce calcul formel : il répond tout seul.
:::

**Pourquoi pas les fonctions régulières ?** On pourrait poser le problème dans \(X = \{u \in C^1(\Omega) \cap C(\overline\Omega),\ u = 0 \text{ sur } \partial\Omega\}\) : \(a\) y est continue et coercive. La seule hypothèse qui manque est la complétude — et le complété de \(X\) pour ce produit scalaire est exactement \(H^1_0\). Autrement dit, \(H^1_0\) n'est pas un choix esthétique : c'est ce qu'on obtient en bouchant les trous de l'espace naïf. C'est la confirmation, par un autre chemin, du module 2.

[[sim:ecomplete]]

### 2. Lax–Milgram symétrique et la fonctionnelle d'énergie

Le cours mentionnait « résoudre = minimiser une énergie » sans jamais écrire cette énergie. La voici.

:::box
**Résultat — Lax–Milgram, version symétrique**

Si \(a\) est en plus symétrique, l'unique solution de \(a(u,v) = b(v)\) est aussi l'unique solution du problème de minimisation

\[ J(u) = \inf_{v\in H} J(v), \qquad \text{où} \quad J(v) = \tfrac12 a(v,v) - b(v). \]

\(J\) est la fonctionnelle d'énergie.
:::

:::box
**L'idée de la preuve (ce qui la fait marcher)**

La preuve tient en trois lignes et éclaire tout. Posons \(h = v - u\) ; en développant,

\[ J(v) = J(u+h) = J(u) + \underbrace{\big(a(u,h) - b(h)\big)}_{=\,0 \text{ car } u \text{ est solution}} + \tfrac12 a(h,h) = J(u) + \tfrac12 a(h,h) \ge J(u), \]

la dernière inégalité venant de la coercivité (\(a(h,h) \ge 0\)). Donc \(u\) est bien le minimum, et il est strict dès que \(h \ne 0\). C'est la version calculatoire exacte de l'image « le point le plus bas du bol » : l'énergie de n'importe quel autre point est celle du minimum plus un terme positif, qui mesure l'écart.
:::

[[sim:ebol]]

### 3. Prouver l'équivalence « équation dans \(\mathcal{D}'\) » ↔ « formulation variationnelle »

C'est une question de TD systématique (« montrer que la formulation variationnelle est équivalente au problème »). Voici les deux sens rédigés au complet, sur le laplacien de Dirichlet.

**Le cadre.** \(u \in H^1_0(\Omega)\), \(L \in H^{-1}(\Omega)\), et l'on note \(f\) la distribution associée à \(L\). Les deux énoncés à confronter :

\[ \text{(FV)} \quad \int_\Omega\nabla u\cdot\nabla v = L(v) \;\; \forall v \in H^1_0 \qquad\Longleftrightarrow\qquad \text{(EDP)} \quad -\Delta u = f \text{ dans } \mathcal{D}'(\Omega). \]

#### Sens 1 : FV ⇒ EDP

**Étape 0 — restreindre.** Comme \(\mathcal{D}(\Omega) \subset H^1_0(\Omega)\), l'hypothèse s'applique en particulier aux \(\varphi \in \mathcal{D}(\Omega)\) :

\[ \int_\Omega\nabla u\cdot\nabla\varphi = L(\varphi). \qquad (\star) \]

**Étape 1 — les objets sont des distributions.** À droite : \(L \in H^{-1} = (H^1_0)'\), et comme \(\mathcal{D} \subset H^1_0\), sa restriction à \(\mathcal{D}\) est linéaire et continue au sens de \(\mathcal{D}\) — c'est une distribution, notée \(f\) (module 7). À gauche : \(u \in H^1_0\) donne \(\partial_i u \in L^2\) pour tout \(i\), donc chaque \(\partial_i u\) est une distribution par le pivot \(L^2 \subset L^1_{loc} \subset \mathcal{D}'\).

C'est tout ce qu'il faut : la dérivation au sens des distributions étant toujours licite, elle produira \(\Delta u\) d'elle-même à l'étape suivante — inutile de vérifier séparément que \(\Delta u\) est une distribution.

**Étape 2 — identifier.** Soit \(\varphi \in \mathcal{D}(\Omega)\). La formule de dérivation appliquée à la distribution \(\partial_i u\) donne \(\langle\partial^2_i u, \varphi\rangle = -\langle\partial_i u, \partial_i\varphi\rangle\) ; et comme \(\partial_i u\) est une fonction \(L^2\), ce crochet est une intégrale. En sommant sur \(i\) :

\[ \langle\Delta u, \varphi\rangle = -\sum_i\int_\Omega(\partial_i u)(\partial_i\varphi) = -\int_\Omega\nabla u\cdot\nabla\varphi, \quad\text{soit}\quad \langle-\Delta u, \varphi\rangle = \int_\Omega\nabla u\cdot\nabla\varphi. \qquad (\star\star) \]

Remarque : cette ligne définit \(\Delta u\) comme distribution, elle n'affirme pas que ce soit une fonction. Avec \(u \in H^1\) seulement, \(\Delta u\) est la règle \(\varphi \mapsto -\int\nabla u\cdot\nabla\varphi\), rien de plus — il faudrait \(u \in H^2\) pour qu'une fonction la représente.

**Étape 3 — conclure.** En combinant \((\star\star)\) et \((\star)\) : \(\langle-\Delta u, \varphi\rangle = L(\varphi) = \langle f, \varphi\rangle\) pour toute \(\varphi \in \mathcal{D}\). Deux distributions qui rendent le même nombre contre chaque fonction test sont égales : \(-\Delta u = f\) dans \(\mathcal{D}'(\Omega)\). ■

#### Sens 2 : EDP ⇒ FV

**Étape 0 — l'hypothèse est déjà l'égalité sur \(\mathcal{D}\).** « \(-\Delta u = f\) dans \(\mathcal{D}'(\Omega)\) » signifie, par définition d'une égalité entre distributions, que \(\langle-\Delta u, \varphi\rangle = \langle f, \varphi\rangle\) pour toute \(\varphi \in \mathcal{D}\). Avec le calcul \((\star\star)\) ci-dessus (identique dans les deux sens), cela s'écrit

\[ a(u, \varphi) = b(\varphi) \qquad \text{pour tout } \varphi \in \mathcal{D}(\Omega), \]

où \(a(u,v) = \int_\Omega\nabla u\cdot\nabla v\) et \(b(v) = \langle f, v\rangle\). Rien à démontrer ici : c'est le contenu littéral de l'hypothèse.

**Étape 1 — ce qu'il reste à faire.** On veut la même égalité pour tout \(v \in H^1_0\), pas seulement sur \(\mathcal{D}\). C'est la même égalité, sur un ensemble plus gros — et c'est là qu'est tout le travail.

**Étape 2 — densité et continuité.** À \(u\) fixé, considérons les deux applications définies sur \(H^1_0\) :

\[ \Phi : v \mapsto a(u,v), \qquad \Psi : v \mapsto b(v). \]

Elles sont continues : \(|a(u,v)| \le \|\nabla u\|_{L^2}\|\nabla v\|_{L^2} \le \|u\|_{H^1}\|v\|_{H^1}\) (Cauchy–Schwarz) et \(|b(v)| \le \|f\|_{H^{-1}}\|v\|_{H^1}\) (définition de \(H^{-1}\)). Elles coïncident sur \(\mathcal{D}\) (étape 0). Et \(\mathcal{D}(\Omega)\) est dense dans \(H^1_0(\Omega)\) — par définition même de \(H^1_0\) (module 3).

Deux applications continues qui coïncident sur une partie dense coïncident partout. Donc \(\Phi = \Psi\) sur \(H^1_0\) : \(a(u,v) = b(v)\) pour tout \(v \in H^1_0\). ■

[[sim:edensite]]

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Pourquoi ce n'est pas circulaire.** On pourrait croire qu'on suppose ce qu'on démontre, puisque \(a\) et \(b\) sont « ceux de la formulation variationnelle ». Non : définir \(a(u,v) := \int\nabla u\cdot\nabla v\) et \(b(v) := \langle f, v\rangle\), c'est poser des notations, cela n'affirme rien sur \(u\). Le seul énoncé est l'égalité \(a(u,v) = b(v)\) — et l'on va du petit vers le grand : acquise sur \(\mathcal{D}\) (gratuitement, par l'hypothèse), étendue à \(H^1_0\) (par densité). La conclusion est strictement plus forte que le point de départ.

**Pourquoi les deux sens n'ont pas la même difficulté.** Dans le sens 1 on restreint (\(H^1_0 \to \mathcal{D}\)) : gratuit, puisque \(\mathcal{D} \subset H^1_0\). Dans le sens 2 on étend (\(\mathcal{D} \to H^1_0\)) : cela demande un vrai argument. Tout le travail est là.
:::

:::box
**À retenir · et en exo**

**En exo.** Le sens 2 est le seul qui demande un argument, et il faut écrire les deux ingrédients : la densité de \(\mathcal{D}\) dans \(H^1_0\), et la continuité de \(a(u,\cdot)\) et de \(b\) (par Cauchy–Schwarz et la définition de \(H^{-1}\)). C'est le seul endroit du chapitre où la densité sert vraiment — et c'est aussi pourquoi on travaille dans \(H^1_0\) et non \(H^1\) : l'extension par densité s'arrête à \(H^1_0\), qui est l'adhérence de \(\mathcal{D}\). Dans \(H^1\), l'argument échouerait. Côté sens 1, le piège à éviter est de vouloir écrire \(\int\nabla u\cdot\nabla\varphi = \int g\varphi\) via le pivot : cela supposerait \(\Delta u \in L^2\), donc \(u \in H^2\), qu'on n'a pas. Le pivot s'applique à \(\nabla u\), pas à \(\Delta u\).
:::

### 4. L'estimation d'énergie : la stabilité, et comment on l'obtient

Lax–Milgram promet que la solution « dépend continûment de la donnée ». Concrètement, cela s'écrit

\[ \|u\|_{H^1} \le C\,\|f\|_{H^{-1}}, \]

et le calcul est un réflexe à trois temps : prendre \(v = u\) dans la formulation, minorer à gauche par la coercivité, majorer à droite par la continuité :

\[ \alpha\|u\|^2 \le a(u,u) = b(u) \le \|b\|\,\|u\| \quad\Longrightarrow\quad \|u\| \le \tfrac1\alpha\|b\|. \]

(On simplifie par \(\|u\|\), licite si \(u \ne 0\) ; sinon l'inégalité est triviale.)

**Interprétation.** L'énergie de la solution est contrôlée par celle de la donnée. Si tu chauffes peu, la température reste petite ; si tu perturbes légèrement \(f\), \(u\) bouge légèrement. C'est le troisième pilier du « problème bien posé » — existence, unicité, stabilité — et le seul qui ait un contenu physique directement observable. En exo, dès qu'on demande « montrer que \(\|u\| \le C\|f\|\) », c'est ce calcul : teste avec \(v = u\).

[[sim:estabilite]]

### 5. Deux propriétés qualitatives nouvelles

:::box
**Résultat — principe du maximum**

Si \(f \ge 0\), alors \(u \ge 0\) presque partout dans \(\Omega\).
:::

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Le sens physique** : c'est la chaleur stationnaire — si on chauffe partout (\(f \ge 0\)) et que les bords sont à 0, la température intérieure ne peut pas devenir négative. Une propriété si naturelle qu'on l'oublierait ; le fait qu'elle se démontre est un bon signe pour le modèle.

**La technique, et comment on y pense** : on veut montrer que la partie négative de \(u\) est nulle. Donc on la teste contre elle-même : on prend \(v = u^- = \max(-u, 0)\) dans la formulation variationnelle (c'est licite : un lemme admis assure que \(u^- \in H^1_0\)). On obtient une égalité dont le membre de gauche est ≥ 0 (positivité de \(f\) et de \(u^-\)) et le membre de droite ≤ 0. Les deux ne peuvent être vrais que si tout est nul, d'où \(u^- = 0\), c'est-à-dire \(u \ge 0\). Le geste réutilisable : pour montrer qu'un objet est nul, teste avec cet objet lui-même et coince-le entre deux inégalités contraires.
:::

**Le calcul du membre de droite, en détail.** C'est le point qui se saute trop vite. Le lemme donne le gradient de la partie positive : \(\nabla v^+ = \mathbf{1}_{v>0}\nabla v\). Pour la partie négative, on l'applique à \(-u\), puisque par définition \(u^- = \max(-u, 0) = (-u)^+\) :

\[ \nabla u^- = \nabla\big((-u)^+\big) = \mathbf{1}_{-u>0}\,\nabla(-u) = -\mathbf{1}_{u<0}\,\nabla u. \]

(La condition \(-u > 0\) s'écrit \(u < 0\).) On calcule alors le terme de la formulation :

\[ \int_\Omega\nabla u\cdot\nabla u^- = \int_\Omega\nabla u\cdot\big(-\mathbf{1}_{u<0}\nabla u\big) = -\int_\Omega\mathbf{1}_{u<0}|\nabla u|^2. \]

Comment y reconnaître \(-\int|\nabla u^-|^2\) : il suffit d'élever la formule du gradient au carré,

\[ |\nabla u^-|^2 = |-\mathbf{1}_{u<0}\nabla u|^2 = \mathbf{1}_{u<0}|\nabla u|^2, \]

le signe disparaissant au carré et l'indicatrice étant idempotente (\(1^2 = 1\)). Les deux expressions coïncident donc, et

\[ \int_\Omega\nabla u\cdot\nabla u^- = -\int_\Omega|\nabla u^-|^2 \le 0. \]

L'intuition : \(u^-\) vaut \(-u\) là où \(u\) est négative, et 0 ailleurs. Sa pente est donc l'opposée de celle de \(u\) sur la zone \(\{u < 0\}\), et nulle partout ailleurs — l'indicatrice éteint le gradient hors de la zone, le signe moins retourne la pente à l'intérieur.

[[sim:emaximum]]

:::box
**Résultat — régularité elliptique**

Si \(\Omega\) est de classe \(C^{m+2}\) et \(f \in H^m(\Omega)\), alors \(u \in H^{m+2}(\Omega)\), avec \(\|u\|_{H^{m+2}} \le C_m\|f\|_{H^m}\). En particulier, si \(m > d/2\), alors \(u \in C^2\) : la solution faible est une solution forte.
:::

En une phrase : le théorème convertit du contrôle sur la donnée \(f\) en contrôle sur les dérivées de \(u\) — au taux de deux dérivées, l'ordre de l'équation.

[[sim:eregul]]

:::box
**À retenir · et en exo**

**Quand y penser — trois signaux.**

1. Une étape ultérieure réclame plus que \(H^1\) : typiquement une estimation d'interpolation qui fait apparaître \(\|u''\|_{L^2}\) (théorème 3.11 des éléments finis, Aubin–Nitsche).
2. L'énoncé demande une solution forte ou classique, ou « montrer que \(u \in C^2\) ».
3. La donnée est plus régulière que nécessaire : si on te donne \(f \in L^2\) là où \(f \in H^{-1}\) suffirait, c'est presque toujours qu'on prépare le terrain.

**Et la classe de \(\Omega\) ?** On ne la démontre jamais : c'est une hypothèse d'énoncé (« soit \(\Omega\) un ouvert régulier borné »), qu'on se contente de citer. Ce qu'on attend de toi, c'est de la reconnaître : une boule ou un domaine à bord lisse est \(C^\infty\) ; un polygone n'est pas \(C^1\) (les coins), et c'est ce point-là qui sert, puisqu'il bloque le théorème. L'erreur à éviter : invoquer la régularité elliptique sans vérifier que l'énoncé fournit bien l'hypothèse sur \(\Omega\). S'il dit seulement « ouvert borné », sans « régulier », tu n'y as pas droit.
:::

**Que veut dire « \(\Omega\) de classe \(C^{m+2}\) » ?** C'est une hypothèse sur le bord, pas sur \(\Omega\) lui-même : \(\partial\Omega\) doit être localement le graphe d'une fonction \((m+2)\) fois continûment dérivable. Un disque l'est pour tout ordre (son bord est \(C^\infty\)) ; un carré ne l'est même pas à l'ordre 1, car en un coin aucune fonction dérivable ne décrit le bord.

Pourquoi l'exposant suit-il \(m\) ? Parce que l'hypothèse est couplée à la conclusion : la condition « \(u = 0\) sur \(\partial\Omega\) » contraint \(u\) le long du bord, donc si le bord est anguleux, cette contrainte est elle-même irrégulière et \(u\) en hérite. Un bord ne peut pas transmettre plus de lissité qu'il n'en possède — plus on veut de régularité sur \(u\), plus il en faut sur \(\partial\Omega\). (C'est la même exigence qu'au module 5 pour la trace, mais à un niveau plus fort : là, « lipschitzien » suffisait et les polygones passaient ; ici, non.)

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**D'où sort la condition \(m > d/2\) ?** Elle ne vient pas de l'équation, mais de l'injection de Sobolev (module 8), et s'obtient en deux temps.

Temps 1 — la régularité elliptique donne \(u \in H^{m+2}\).

Temps 2 — on convertit en régularité classique par le théorème \(H^s \subset C^k\), valable dès que \(s - k > \frac d2\). Ici \(s = m+2\) et \(k = 2\), donc \(s - k = m\), et la condition devient exactement \(m > \frac d2\).

Le seuil \(\frac d2\) est donc le taux de change du module 8 : chaque \(\frac d2\) dérivées \(L^2\) excédentaires achète un cran de dérivabilité classique. La seconde condition de l'énoncé, \(2s > d\), est automatiquement satisfaite : elle s'écrit \(s > \frac d2\), or \(s - k > \frac d2\) avec \(k \ge 0\) donne déjà \(s > k + \frac d2 \ge \frac d2\). Seule \(m > \frac d2\) mord réellement.

En pratique : \(d = 1 \Rightarrow m \ge 1\) (\(f \in H^1\) suffit) ; \(d = 2\) ou \(3 \Rightarrow m \ge 2\). Plus la dimension est grande, plus il faut de régularité sur \(f\) — cohérent avec le module 8, où une fonction a « plus de place » pour être irrégulière en grande dimension.
:::

:::box
**L'idée de la preuve (ce qui la fait marcher)**

C'est la promesse tenue du module 2 : on avait dit « on n'a rien cassé, si la donnée est lisse on retrouve la solution classique » — voici l'énoncé exact. On gagne deux crans de régularité, ce qui est logique : l'équation contrôle \(\Delta u\), c'est-à-dire des dérivées secondes.

Et ce n'est pas une propriété des espaces, mais de l'équation. Un \(u \in H^1\) quelconque n'a aucune raison d'être dans \(H^2\) — \(|x|\) (module 2) en est le contre-exemple. Ce qui change tout, c'est que \(u\) satisfait \(-\Delta u = f\). Contraste avec les injections de Sobolev, qui valent pour toute fonction sans qu'aucune équation n'existe : là on traduit une information sur \(u\), ici on la transfère de \(f\) vers \(u\) en remontant l'équation.

Le point remarquable, en dimension ≥ 2 : le laplacien ne contient qu'une combinaison de certaines dérivées secondes (\(\sum_i\partial^2_i u\)), et pourtant contrôler cette combinaison contrôle toutes les dérivées secondes, y compris les croisées. Ce n'est pas du tout évident, et c'est le vrai contenu du théorème.

Attention (et cela rejoint le module 5) : la régularité de \(\Omega\) est indispensable. Sur un domaine polygonal avec un coin rentrant, la solution peut être singulière au coin — exactement le genre de géométrie que l'hypothèse « bord régulier » exclut.
:::

[[sim:ecoinrentrant]]

### 6. Comment lire un énoncé : les signaux et les réflexes

C'est ici que tout se combine. Chaque hypothèse d'un énoncé est un signal qui te dit quelle pièce du chapitre 1 va servir — et surtout laquelle ne servira pas.

**Le tableau de lecture.**

| Ce que dit l'énoncé | Ce que ça t'oblige à faire |
|---|---|
| « \(\Omega\) non nécessairement borné » | Interdiction d'utiliser Poincaré. Cherche alors un terme \(+\lambda u\) dans l'équation : c'est lui qui donnera la coercivité (Ex. 2.1). |
| « div c = 0 » | Le terme d'advection va disparaître dans \(a(u,u)\). Hypothèse offerte pour la coercivité (Ex. 2.2). |
| Un terme d'advection \(c\cdot\nabla u\) | \(a\) n'est pas symétrique : utilise Lax–Milgram général, pas la version symétrique, et ne parle pas de minimisation. |
| « \(u = g\) au bord », \(g \in H^{1/2}\) | \(g\) est une trace : prends un relèvement \(G\) avec \(\gamma(G) = g\), pose \(w = u - G\), et résous en \(w\) dans \(H^1_0\) (Ex. 2.3). |
| « \(\nabla u\cdot n = g\) au bord » | Neumann : le terme de bord ne tombe pas, il passe à droite et devient une partie de \(b(v)\). Espace : \(H^1\), pas \(H^1_0\) (Ex. 2.4). |
| Neumann pur (\(-\Delta u = f\), pas de terme \(+u\)) | Pas d'unicité : les constantes sont dans le noyau. Quotiente par elles (\(V = \{\int_\Omega u = 0\}\)) et attends-toi à une condition de compatibilité (Ex. 2.5). |
| « \(\Omega\) connexe » | Confirme que le noyau est exactement les constantes (sinon : une constante par composante). |
| \(\Delta(\Delta u)\), ordre 4 | Espace \(H^2_0\), deux IPP, \(a(u,v) = \int\Delta u\,\Delta v\) ; la norme \(\Vert \Delta\cdot\Vert _{L^2}\) y est équivalente à \(\Vert \cdot\Vert _{H^2}\) (Ex. 2.6). |
| \(f \in L^2\) plutôt que \(f \in H^{-1}\) | Donnée plus régulière que nécessaire : \(b(v) = \int fv\) au lieu d'un crochet de dualité. Plus confortable, et ouvre la porte à la régularité elliptique. |

[[sim:esignaux]]

### 7. Les deux mécanismes qu'il faut avoir vus une fois

**Le terme d'advection s'évapore (Ex. 2.2).** C'est le plus joli, et il explique pourquoi l'énoncé offre l'hypothèse div c = 0. Dans \(a(u,u)\), le terme d'advection vaut

\[ \int_\Omega(c\cdot\nabla u)\,u = \tfrac12\int_\Omega c\cdot\nabla(u^2) = -\tfrac12\int_\Omega(\operatorname{div}c)\,u^2 = 0. \]

(On a reconnu \(u\nabla u = \frac12\nabla(u^2)\), puis intégré par parties ; le terme de bord tombe car \(u \in H^1_0\).) Donc \(a(u,u) = \int|\nabla u|^2\) : la coercivité est celle de Poisson, l'advection est invisible. En revanche, \(a(u,v) \ne a(v,u)\) : la symétrie, elle, est bel et bien perdue — d'où Lax–Milgram général. Moralité : un terme peut casser la symétrie sans gêner la coercivité. Ce sont deux propriétés indépendantes.

[[sim:eadvection]]

**La condition de compatibilité du Neumann pur (Ex. 2.5).** Pourquoi \(-\Delta u = f\) avec \(\nabla u\cdot n = g\) n'a-t-il pas toujours de solution ? Prends \(v = 1\) dans la formulation variationnelle (licite : \(1 \in H^1(\Omega)\) sur un borné). À gauche, \(\int\nabla u\cdot\nabla 1 = 0\). À droite, il reste \(\int_\Omega f + \int_{\partial\Omega} g\). Donc nécessairement

\[ \int_\Omega f + \int_{\partial\Omega} g = 0. \]

Sens physique : en régime stationnaire, tout ce qu'on injecte à l'intérieur (\(f\)) doit ressortir par le bord (\(g\)) — sinon la chaleur s'accumule et il n'y a pas d'équilibre. Le problème mathématique n'a de solution que si le bilan est nul. Et l'indétermination (les constantes) et la condition de compatibilité sont les deux faces d'une même pièce : l'opérateur a un noyau de dimension 1, donc son image est de codimension 1.

[[sim:ebilan]]

:::box
**À retenir · et en exo**

**À retenir du chapitre 2.** Le protocole en 5 étapes est toujours le même ; ce qui change d'un exercice à l'autre, c'est où est la difficulté. Trouve l'espace en testant avec \(u\) elle-même. L'équivalence avec \(\mathcal{D}'\) se prouve par restriction à \(\mathcal{D}\) (sens facile) puis densité + continuité (sens à rédiger). L'estimation d'énergie s'obtient en testant \(v = u\). Lis les hypothèses comme des signaux : « non borné » interdit Poincaré, « div c = 0 » fait s'évaporer l'advection, « Neumann pur » annonce les constantes et une condition de compatibilité. Et souviens-toi que symétrie et coercivité sont indépendantes : un terme d'advection tue la première sans toucher à la seconde.
:::

*Fin du complément — chapitre 2.*

## Vérification des connaissances

*QCM de fin de chapitre ajouté par Claude, tiré uniquement de cette annexe et de ce complément. Une ou plusieurs bonnes réponses par question. En dessous de 8 / 12, relis les sections des questions ratées : le bouton « Voir la réponse dans le cours » t'y emmène.*

:::qcm Vérification — distributions et chapitre 2
## Distributions
1. La dérivée d'une distribution est définie par…
a) \(\langle \partial^\alpha T, \varphi\rangle = \langle T, \partial^\alpha\varphi\rangle\)
b) \(\langle \partial^\alpha T, \varphi\rangle = (-1)^{|\alpha|}\langle T, \partial^\alpha\varphi\rangle\)
c) la limite des taux d'accroissement de \(T\)
d) \(\langle \partial^\alpha T, \varphi\rangle = -\langle \partial^\alpha T, \varphi\rangle\)
= b · C'est l'IPP retournée en définition : un signe par dérivée, et toute la régularité repose sur \(\varphi\).
2. Quelles affirmations sont justes ?
a) Toute distribution est indéfiniment dérivable, même \(\delta\) ou un créneau
b) Pour Heaviside, \(H' = \delta\)
c) \(|x|'' = 2\delta\)
d) Toute fonction, quelle qu'elle soit, définit une distribution
= a,b,c · Seules les fonctions \(L^1_{loc}\) définissent une distribution, pas toutes les fonctions.
3. Une fonction a un saut dans sa dérivée \((k-1)\)-ième. Alors…
a) elle reste dans \(H^k\)
b) un \(\delta\) apparaît dans sa dérivée \(k\)-ième, ce qui la sort de \(H^k\)
c) elle n'est pas une distribution
d) elle est dans \(C^k\)
= b · \(f\in H^k\) exige que toutes les dérivées jusqu'à l'ordre \(k\) restent des fonctions \(L^2\) : aucun Dirac ne doit apparaître.
4. La convergence \(T_n \to T\) dans \(\mathcal{D}'\)…
a) se teste sonde par sonde : \(\langle T_n,\varphi\rangle \to \langle T,\varphi\rangle\) pour chaque \(\varphi\)
b) est plus forte que la convergence \(L^2\)
c) est continue pour la dérivation
d) permet de dériver une série terme à terme
= a,c,d · Elle est très faible : la convergence \(L^p_{loc}\) l'implique, jamais l'inverse.
## Chapitre 2
5. Dans quel ordre se déroule le protocole du chapitre 2 ?
a) Lax–Milgram, puis l'espace, puis la formulation
b) Espace \(V\), formulation variationnelle, équivalence avec le problème, hypothèses de Lax–Milgram, conclusion
c) Formulation forte, puis différences finies
d) Régularité elliptique, puis formulation
= b · Les exercices 2.1 à 2.6 suivent tous ce protocole, la difficulté se déplaçant d'une étape à l'autre.
6. Pour trouver le bon espace sur \(-\Delta u = f\), on multiplie formellement l'équation par \(u\). On en déduit…
a) \(V = H^1_0\) et \(f\in H^{-1}\)
b) \(V = H^2\) et \(f\in L^2\)
c) \(V = C^2\) et \(f\) continue
d) \(V = L^2\) et \(f\in L^2\)
= a · \(\int|\nabla u|^2\) exige \(u\in H^1\), la condition au bord impose \(H^1_0\), et \(f\) doit seulement s'apparier avec \(H^1_0\) : son dual \(H^{-1}\).
7. Pourquoi ne pas poser le problème dans les fonctions \(C^1\) nulles au bord ?
a) \(a\) n'y est pas coercive
b) Cet espace n'est pas complet ; son complété est exactement \(H^1_0\)
c) \(a\) n'y est pas continue
d) Le problème n'y a pas de sens
= b · Seule la complétude manque : \(H^1_0\) est ce qu'on obtient en bouchant les trous.
8. Si \(a\) est en plus symétrique, la solution \(u\)…
a) minimise \(J(v)=\frac12 a(v,v)-b(v)\)
b) maximise \(J\)
c) vérifie \(J(v)=J(u)+\frac12 a(v-u,v-u)\) pour tout \(v\)
d) n'est plus unique
= a,c · Le terme du premier ordre s'annule car \(u\) est solution ; le reste est positif par coercivité : c'est « le point le plus bas du bol ».
9. Dans l'équivalence FV ⇔ EDP dans \(\mathcal{D}'\), quel sens demande un vrai argument, et lequel ?
a) FV ⇒ EDP, par la formule de Green
b) EDP ⇒ FV, par la densité de \(\mathcal{D}\) dans \(H^1_0\) et la continuité de \(a(u,\cdot)\) et de \(b\)
c) Les deux sont gratuits
d) EDP ⇒ FV, par la régularité elliptique
= b · Le sens 1 restreint \(H^1_0\to\mathcal{D}\), gratuitement ; le sens 2 étend \(\mathcal{D}\to H^1_0\), ce qui demande densité et continuité.
10. L'estimation d'énergie \(\|u\|\le \frac1\alpha\|b\|\) s'obtient en…
a) prenant \(v=u\), en minorant par la coercivité et en majorant par la continuité de \(b\)
b) appliquant la régularité elliptique
c) prenant \(v=1\)
d) utilisant le principe du maximum
= a · C'est la stabilité, le troisième pilier du problème bien posé : si tu chauffes peu, la température reste petite.
11. Pour démontrer le principe du maximum (\(f\ge0\Rightarrow u\ge0\)), on teste la formulation avec…
a) \(v=u^+\)
b) \(v=u^-=\max(-u,0)\), ce qui donne un membre \(\ge 0\) et l'autre \(\le 0\)
c) \(v=f\)
d) \(v=1\)
= b · On teste la partie négative contre elle-même ; \(\int\nabla u\cdot\nabla u^-=-\int|\nabla u^-|^2\le 0\) force \(u^-=0\).
12. Régularité elliptique : si \(\Omega\) est de classe \(C^{m+2}\) et \(f\in H^m\), alors \(u\in H^{m+2}\). Quelles affirmations sont justes ?
a) Un polygone n'est pas \(C^1\) à cause de ses coins, ce qui bloque le théorème
b) Pour avoir \(u\in C^2\), il faut en plus \(m>d/2\), condition qui vient de l'injection de Sobolev
c) La classe de \(\Omega\) se démontre en exo
d) En dimension 1, \(f\in H^1\) suffit pour avoir \(u\in C^2\)
= a,b,d · La classe de \(\Omega\) est une hypothèse d'énoncé : on la cite, on ne la démontre pas.
:::
