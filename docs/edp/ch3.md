# Complément — Chapitre 3 : la méthode des éléments finis

*EDP · 2A · comment on calcule vraiment la solution*

Ce chapitre répond exactement à la question laissée en suspens au module 6 : « maintenant qu'on sait que \(u\) existe, comment l'obtient-on ? » Réponse : on ne l'obtient pas exactement — on en calcule une approximation \(u_n\), et on démontre qu'elle est proche de \(u\). C'est aussi le chapitre où l'on découvre à quoi servait tout le chapitre 1 : chaque pièce y est réutilisée, et on peut enfin voir laquelle sert où.

## 1. Galerkin : rétrécir l'espace, rien d'autre

L'idée tient en une ligne. On ne change pas le problème, on change seulement l'espace :

\[ \underbrace{\text{trouver } u \in H,\ a(u,v) = b(v)\ \forall v \in H}_{\text{problème exact}} \;\longrightarrow\; \underbrace{\text{trouver } u_n \in H_n,\ a(u_n,v_n) = b(v_n)\ \forall v_n \in H_n}_{\text{problème approché}} \]

où \(H_n \subset H\) est de dimension finie. Même forme \(a\), même forme \(b\) : on rétrécit juste le terrain de jeu.

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Pourquoi le problème approché est bien posé — gratuitement.** \(H_n\) est de dimension finie, donc complet, donc c'est un espace de Hilbert. \(a\) y est encore continue et coercive (les inégalités valables sur \(H\) le sont a fortiori sur \(H_n \subset H\), avec les mêmes constantes). Donc Lax–Milgram s'applique tel quel : \(u_n\) existe et est unique. On ne redémontre rien — c'est le même théorème, appliqué à un espace plus petit. Ce recyclage est typique : la théorie abstraite du chapitre 2 a été écrite pour un Hilbert quelconque, précisément pour pouvoir resservir ici.
:::

## 2. Pourquoi cela devient un système linéaire

C'est ici que la dimension finie paye. Prends une base \((e_1, \dots, e_n)\) de \(H_n\) et décompose \(u_n = \sum_j U_j e_j\). Deux remarques suffisent :

(i) tester contre tout \(v_n \in H_n\) équivaut à tester contre les seuls \(e_i\) (par linéarité, si ça marche sur une base ça marche partout) — on passe donc d'une infinité de conditions à \(n\) conditions ;

(ii) en injectant la décomposition, \(a\big(\sum_j U_j e_j, e_i\big) = \sum_j U_j\,a(e_j, e_i)\).

En posant \(A_{ij} = a(e_j, e_i)\) et \(B_i = b(e_i)\), le problème devient

\[ A\,U = B, \]

un système linéaire \(n \times n\) que l'ordinateur résout. \(A\) s'appelle la **matrice de rigidité** (le nom vient de la mécanique des structures).

:::box
**Résultat — la matrice hérite des propriétés de a**

Si \(a\) est symétrique, \(A\) l'est. Si \(a\) est coercive, \(A\) est définie positive.
:::

:::box
**L'idée de la preuve (ce qui la fait marcher)**

Ce n'est pas une curiosité : c'est la raison pour laquelle on tenait tant à la symétrie et à la coercivité. Une matrice symétrique définie positive se résout par des algorithmes rapides et stables (Cholesky, gradient conjugué) ; une matrice quelconque, non. La qualité de la théorie se transforme directement en vitesse de calcul.

Attention à l'ordre des indices : \(A_{ij} = a(e_j, e_i)\), et non \(a(e_i, e_j)\). Sans importance si \(a\) est symétrique, mais crucial dès qu'il y a un terme d'advection (complément ch. 2) — sinon tu résous le problème transposé.
:::

[[sim:ematrice]]

## 3. Le lemme de Céa : la bonne façon de découper le problème

:::box
**Résultat — ce qu'on cherche exactement à prouver**

Deux objectifs, emboîtés, à ne pas confondre :

- **La convergence** : \(\|u - u_n\| \to 0\). Question de fond — la méthode atteint-elle vraiment la solution, ou s'arrête-t-elle à côté ? Sans elle, raffiner le maillage ne servirait à rien.
- **La vitesse** : \(\|u - u_n\| \le C/n\). Question pratique — à quelle allure. Elle dit combien de nœuds il faut pour une précision donnée : diviser le pas par deux divise l'erreur \(H^1\) par deux.

La seconde implique la première, mais coûte plus cher : elle exige \(u \in H^2\), donc la régularité elliptique, donc des hypothèses sur \(f\) et sur \(\Omega\) (voir §6).
:::

**Attention à qui existe déjà.** « Atteindre la solution » suppose que \(u\) existe — et c'est le cas : Lax–Milgram l'a fournie au chapitre 2. Le chapitre 3 ne construit donc pas \(u\) ; il mesure la distance à un objet déjà connu. C'est exactement la différence avec le module 9 : ici \(u_n\) est le but et \(u\) la référence ; là-bas \(u_n\) n'était qu'un échafaudage et \(u\) le résultat. Même méthode de Galerkin, deux usages opposés — et c'est pourquoi aucune convergence faible n'intervient ici : on ne cherche pas à faire exister \(u\), donc on n'a besoin d'aucune extraction.

C'est le résultat central, et son intérêt est autant conceptuel que technique.

:::box
**Résultat — lemme de Céa**

\[ \|u - u_n\| \le \frac{M}{\alpha}\,\inf_{v_n\in H_n}\|u - v_n\|, \]

où \(M\) est la constante de continuité de \(a\) et \(\alpha\) sa constante de coercivité.
:::

**Lecture** : l'erreur commise par la méthode est, à la constante \(M/\alpha\) près, aussi bonne que la meilleure approximation possible dans \(H_n\). La méthode de Galerkin ne trouve pas forcément le meilleur élément de \(H_n\), mais elle n'en est jamais loin.

**Pourquoi on majore.** Ce qu'on veut établir est déjà une majoration (\(\|u - u_n\|\) petit) : on ne cherche jamais la valeur exacte de l'erreur, seulement un seuil qui tend vers zéro. Il faut donc majorer le membre de droite — minorer l'infimum ne dirait rien sur \(\|u - u_n\|\), qui est en dessous.

Et c'est précisément ce qui rend l'affaire faisable : majorer un infimum est facile, il suffit d'exhiber un candidat, puisque l'infimum est plus petit que tout élément de l'ensemble. On n'a donc pas besoin de connaître le meilleur \(v_n\) (ce serait la projection de \(u\) sur \(H_n\), incalculable en pratique) : un bon candidat suffit, et la meilleure approximation étant encore meilleure, la majoration passe.

[[sim:ecea]]

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**La séparation que ce lemme opère.** L'analyse numérique se coupe en deux morceaux indépendants :

- un **morceau EDP** : les constantes \(M\) et \(\alpha\), qui viennent de la continuité et de la coercivité — c'est-à-dire du chapitre 2, Poincaré compris ;
- un **morceau approximation** : la quantité \(\inf_{v_n}\|u - v_n\|\), qui ne dépend plus du tout de l'EDP. C'est une pure question de géométrie : « à quel point mon espace \(H_n\) sait-il approcher une fonction ? »

Cette séparation est ce qui rend le sujet praticable : on peut travailler les deux morceaux séparément, et le second ne concerne que l'interpolation.
:::

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Le ressort de la preuve — et un retour de la projection.** En soustrayant les deux formulations (licite car \(H_n \subset H\), donc un \(v_n\) est aussi un \(v\)), on obtient l'**orthogonalité de Galerkin** :

\[ a(u - u_n, w_n) = 0 \qquad \forall w_n \in H_n. \]

L'erreur est « orthogonale » à tout l'espace d'approximation. Si \(a\) est symétrique, c'est une orthogonalité au sens propre pour le produit scalaire d'énergie \(\langle\cdot,\cdot\rangle_a\) (module 6) : \(u_n\) est exactement la projection orthogonale de \(u\) sur \(H_n\) pour ce produit scalaire. Le lemme de Céa devient alors la propriété la plus banale de la projection : le projeté est le point le plus proche. Toute la discussion « résoudre = projeter » du module 6 trouve ici son usage concret.
:::

## 4. Les éléments finis P1 : le choix concret de \(H_n\)

Reste à choisir \(H_n\). Deux exigences contradictoires : il doit bien approcher (donc être gros), et donner un système facile à résoudre (donc une matrice creuse). Les éléments finis sont le compromis.

On découpe \(]0,1[\) par un maillage \(0 = x_0 < x_1 < \dots < x_{n+1} = 1\), et on prend pour base les **fonctions chapeau** \(\varphi_i\) : affines par morceaux, valant 1 en \(x_i\) et 0 en tous les autres nœuds. Alors

\[ H_n = \{v \text{ continue, affine sur chaque maille, } v(0) = v(1) = 0\} \subset H^1_0(]0,1[). \]

[[sim:echapeau]]

Chaque chapeau ne « vit » que sur deux mailles. Deux chapeaux non voisins ne se rencontrent donc jamais — c'est toute l'astuce, et la figure la rend visible d'un coup d'œil.

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Pourquoi des chapeaux, et pas n'importe quelle base ?** Parce que leur support est petit : \(\varphi_i\) est nulle en dehors de \(]x_{i-1}, x_{i+1}[\). Donc si \(|i - j| > 1\), les supports de \(\varphi_i\) et \(\varphi_j\) sont disjoints et \(A_{ij} = \int\varphi'_i\varphi'_j = 0\). La matrice de rigidité est tridiagonale — on la résout en \(O(n)\) opérations au lieu de \(O(n^3)\).

C'est tout le principe des éléments finis : des fonctions de base à petit support donnent une matrice creuse. Avec une base hilbertienne globale (des sinus, par exemple), on approcherait tout aussi bien, mais la matrice serait pleine et le calcul impraticable en dimension 2 ou 3.
:::

[[sim:ecreuse]]

## 5. L'interpolation : où le chapitre 1 se fait payer

Reste à majorer \(\inf_{v_n}\|u - v_n\|\) — et, comme on vient de le voir, il suffit d'exhiber un candidat \(v_n\) et de mesurer l'écart :

\[ \inf_{v_n\in H_n}\|u - v_n\| \le \|u - v_n^{\text{choisi}}\|. \]

Le candidat naturel est l'**interpolé** : la fonction affine par morceaux qui coïncide avec \(v\) aux nœuds,

\[ I_n(v) = \sum_{i=1}^{n} v(x_i)\,\varphi_i. \]

[[sim:einterp]]

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Cette définition n'a de sens que grâce au module 5.** Regarde ce qu'elle utilise : les valeurs ponctuelles \(v(x_i)\). Pour une classe de \(L^2\), cela n'aurait aucun sens — on peut modifier une classe en un point sans la changer. Si l'on peut écrire \(v(x_i)\), c'est uniquement parce qu'en dimension 1 \(H^1 \subset C^0\) : chaque classe possède son représentant continu, qui lui a de vraies valeurs en chaque point.

Autrement dit : le « miracle de \(H^1\) », qu'on avait construit pour donner un sens à la condition au bord, est exactement ce qui rend la méthode numérique définissable. C'est le paiement le plus direct de tout le chapitre 1.
:::

## 6. Vitesse de convergence : la régularité se paie en performance

:::box
**Résultat — estimation d'interpolation et erreur finale**

Si \(v \in H^2\), alors \(\|I_n(v) - v\|_{H^1} \le \frac Cn\|v''\|_{L^2}\) (et \(\frac{C}{n^2}\) en norme \(L^2\)). En combinant avec Céa, pour le laplacien de Dirichlet :

\[ \|u - u_n\|_{H^1} \le \frac Cn\,\|f\|_{L^2}. \]
:::

Concrètement : diviser le pas du maillage par deux divise l'erreur par deux (en norme \(H^1\)). C'est ce qu'on appelle une méthode d'ordre 1.

[[sim:efem]]

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Le maillon caché, et c'est le plus instructif.** L'estimation d'interpolation exige \(v \in H^2\) — elle fait intervenir \(\|v''\|_{L^2}\). Mais la solution \(u\) n'est a priori que dans \(H^1_0\) ! Comment sait-on qu'elle est dans \(H^2\) ? Par la **régularité elliptique** (complément ch. 2) : \(f \in L^2 = H^0 \Rightarrow u \in H^2\). Donc la chaîne complète est :

\[ f \in L^2 \xrightarrow{\text{régularité elliptique}} u \in H^2 \xrightarrow{\text{interpolation}} \inf_{v_n}\|u - v_n\| \le \tfrac Cn \xrightarrow{\text{Céa}} \|u - u_n\| \le \tfrac Cn\|f\|_{L^2}. \]

**Conséquence pratique majeure** : si \(\Omega\) a un coin rentrant, \(u \notin H^2\) (remarque du ch. 2), et la vitesse de convergence se dégrade réellement — ce n'est pas une subtilité théorique, cela se voit sur la machine. La régularité de la solution n'est pas un luxe de mathématicien : elle détermine la performance du calcul.
:::

:::box
**L'idée de la preuve (ce qui la fait marcher)**

**Nuance importante : convergence et vitesse sont deux questions distinctes.** Le résultat abstrait de convergence ne demande aucune régularité supplémentaire : dès qu'on dispose d'opérateurs \(I_n\) vérifiant \(\|v - I_n(v)\| \to 0\) pour tout \(v \in H\), Céa donne \(\|u - u_n\| \to 0\). Et c'est bien le cas ici : pour tout \(v \in H^1_0\), \(\|I_n(v) - v\|_{H^1} \to 0\), sans hypothèse \(H^2\).

Donc la méthode converge toujours. Ce que l'hypothèse \(u \in H^2\) ajoute, c'est uniquement une vitesse : le \(\frac1n\). Sur un domaine à coin rentrant, on ne perd pas la convergence — on perd la garantie qu'elle soit en \(\frac1n\), et en pratique elle ralentit.
:::

**Le gain en norme \(L^2\) (Aubin–Nitsche).** On obtient un ordre de mieux (\(1/n^2\)) en norme \(L^2\). La technique est le truc de dualité : on introduit un problème auxiliaire dont la donnée est l'erreur elle-même \(u - u_n\), on lui applique la régularité elliptique, et on récupère un facteur \(1/n\) supplémentaire. C'est encore et toujours le geste « tester avec un \(v\) bien choisi » — ici, le \(v\) est la solution d'un problème fabriqué exprès.

## 7. Deux compléments qu'on rencontre en TD

**Le principe du maximum discret.** On a montré au chapitre 2 que \(f \ge 0 \Rightarrow u \ge 0\). Question naturelle : la solution approchée hérite-t-elle de cette propriété ? Ce n'est pas automatique — une méthode numérique peut très bien produire des températures négatives là où la physique l'interdit, et ce serait un défaut grave.

La réponse est oui pour les P1 en 1D, et le mécanisme se transpose au niveau matriciel : on montre que \(AV \ge 0 \Rightarrow V \ge 0\) (en regardant l'indice où \(V\) est minimal), puis que \(A^{-1}\) est à coefficients positifs. Il en découle \(f \ge 0 \Rightarrow u_n \ge 0\), et même une borne uniforme \(\|u_n\|_\infty \le \frac18\|f\|_{L^\infty}\).

Ce qu'il faut en retenir : les bonnes propriétés qualitatives du problème continu ne sont pas automatiquement préservées par la discrétisation — il faut les redémontrer au niveau discret. C'est un critère de qualité d'une méthode numérique, au même titre que la vitesse de convergence.

[[sim:emaxdiscret]]

**Le second membre n'est pas toujours calculable.** Les coefficients \(B_i = \int_0^1 f\varphi_i\) supposent qu'on sache intégrer \(f\). Pour un \(f\) quelconque, c'est difficile voire impossible exactement. En pratique on utilise des formules de quadrature (intégration numérique approchée). Autrement dit, la méthode introduit une seconde source d'erreur, distincte de celle de Galerkin — et une analyse complète doit en tenir compte.

[[sim:equadrature]]

**Maillage non uniforme.** Les estimations restent valables sans supposer les \(x_i\) équidistants : il suffit de remplacer \(\frac1n\) par le pas \(h = \inf_i(x_{i+1} - x_i)\). C'est ce qui autorise, en pratique, à raffiner localement le maillage là où la solution varie vite (près d'un coin rentrant, par exemple) sans payer le coût d'un maillage fin partout.

[AJOUT] Attention à une coquille probable : dans l'estimation, c'est le **plus grand** pas qui pilote l'erreur, \(h = \max_i(x_{i+1} - x_i)\) — une seule maille grossière suffit à dégrader le résultat. Le schéma ci-dessous le montre.

[[sim:emaillage]]

## 8. Où chaque pièce du chapitre 1 se retrouve

**Le tableau de correspondance.**

| Pièce du chapitre 1–2 | Son rôle dans le calcul numérique |
|---|---|
| Formulation faible | C'est elle qu'on discrétise. Une formulation classique ne se discrétiserait pas : elle exige \(C^2\), que les fonctions chapeau n'ont pas. |
| \(H^1_0\), et \(\mathcal{D}\) dense dedans | Garantit que les fonctions affines par morceaux (peu régulières !) sont des candidates légitimes. |
| Coercivité (donc Poincaré) | Fournit \(\alpha\), qui apparaît au dénominateur de Céa et rend \(A\) définie positive. |
| Continuité de \(a\) | Fournit \(M\), au numérateur de Céa. |
| Symétrie de \(a\) | Rend \(A\) symétrique (algorithmes rapides) et fait de \(u_n\) la projection de \(u\). |
| Représentant continu (\(H^1 \subset C^0\)) | Donne un sens aux valeurs \(v(x_i)\), donc à l'interpolation. |
| Régularité elliptique | Assure \(u \in H^2\), sans quoi aucune vitesse de convergence n'est garantie. |

:::box
**À retenir · et en exo**

**À retenir du chapitre 3.** Galerkin = même problème, espace rétréci ; Lax–Milgram se réapplique tel quel sur \(H_n\), avec les mêmes constantes. Base ⇒ système \(AU = B\), avec \(A_{ij} = a(e_j, e_i)\) (attention à l'ordre) ; \(A\) hérite de la symétrie et de la positivité de \(a\). Céa : l'erreur est majorée par \(\frac M\alpha\) × la meilleure approximation possible — ce qui sépare le problème EDP (constantes) du problème d'approximation (géométrie). Dans le cas symétrique, \(u_n\) est la projection de \(u\) sur \(H_n\) pour le produit scalaire d'énergie. Les fonctions chapeau sont choisies pour leur petit support, qui rend \(A\) tridiagonale. L'interpolation \(I_n(v) = \sum v(x_i)\varphi_i\) n'a de sens que par le représentant continu du module 5. Vitesse \(1/n\) en \(H^1\), \(1/n^2\) en \(L^2\), à condition que \(u \in H^2\) — donc via la régularité elliptique, qui tombe en défaut sur un coin rentrant.

**En exo.** Pour montrer que \(A\) est définie positive : écrire \(U^\top AU = a(u_n, u_n)\) avec \(u_n = \sum U_i e_i\), puis appliquer la coercivité. Pour calculer les coefficients de \(A\) : les \(\varphi'_i\) sont constantes par morceaux (\(\pm(n+1)\)), donc les intégrales sont élémentaires ; seuls \(|i - j| \le 1\) donnent du non-nul. Pour prouver Céa : soustraire les deux formulations pour obtenir l'orthogonalité de Galerkin, puis encadrer \(\alpha\|u - u_n\|^2 \le a(u - u_n, u - u_n) = a(u - u_n, u - v_n) \le M\|u - u_n\|\|u - v_n\|\). Pour une estimation d'erreur : majorer l'inf en choisissant \(v_n = I_n(u)\) — un infimum se majore en exhibant un candidat. Pour le principe du maximum discret : partir de l'indice \(j\) où \(V\) atteint son minimum. Et retiens la distinction convergence (toujours vraie) / vitesse (exige \(u \in H^2\)) : une question qui ne suppose pas \(f\) régulière ne peut pas demander d'ordre.
:::

*Fin du complément — chapitre 3.*

## Vérification des connaissances

*QCM de fin de chapitre ajouté par Claude, tiré uniquement de ce chapitre. Une ou plusieurs bonnes réponses par question. En dessous de 7 / 10, relis les sections des questions ratées : le bouton « Voir la réponse dans le cours » t'y emmène.*

:::qcm Vérification — chapitre 3 : éléments finis
1. La méthode de Galerkin consiste à…
a) changer la forme bilinéaire \(a\) pour la rendre symétrique
b) garder le même problème, mais chercher \(u_n\) dans un sous-espace \(H_n \subset H\) de dimension finie
c) remplacer l'EDP par un schéma de différences finies
d) approcher \(f\) par une fonction plus régulière
= b · Même forme \(a\), même forme \(b\) : on rétrécit seulement l'espace.
2. Pourquoi le problème approché admet-il une solution unique, sans rien redémontrer ?
a) Parce que \(H_n\) est de dimension finie, donc un Hilbert, et que \(a\) y reste continue et coercive avec les mêmes constantes : Lax–Milgram s'applique
b) Parce que la matrice \(A\) est toujours diagonale
c) Parce que \(u\) est dans \(H^2\)
d) Parce que le maillage est uniforme
= a · C'est le même théorème appliqué à un espace plus petit.
3. Avec une base \((e_1,\dots,e_n)\), le coefficient de la matrice de rigidité est…
a) \(A_{ij} = a(e_i, e_j)\), l'ordre n'importe jamais
b) \(A_{ij} = a(e_j, e_i)\) ; l'ordre compte dès que \(a\) n'est pas symétrique (advection)
c) \(A_{ij} = b(e_i)\)
d) \(A_{ij} = \int e_i e_j\)
= b · Avec l'ordre inversé, on résout le problème transposé.
4. Si \(a\) est symétrique et coercive, la matrice \(A\) est…
a) symétrique définie positive, ce qui permet Cholesky ou le gradient conjugué
b) quelconque
c) nilpotente
d) symétrique, mais pas forcément inversible
= a · La matrice hérite des propriétés de \(a\) : la qualité de la théorie devient vitesse de calcul.
5. Le lemme de Céa dit que…
a) \(\|u-u_n\| = 0\) pour \(n\) assez grand
b) \(\|u-u_n\| \le \frac{M}{\alpha}\inf_{v_n\in H_n}\|u-v_n\|\)
c) \(u_n\) est toujours la meilleure approximation de \(u\) dans \(H_n\), quelle que soit \(a\)
d) l'erreur est minorée par la meilleure approximation
= b · Galerkin est, à la constante \(M/\alpha\) près, aussi bon que la meilleure approximation possible. C'est la projection exacte seulement si \(a\) est symétrique.
6. Quelles affirmations sur la séparation opérée par Céa sont justes ?
a) \(M\) et \(\alpha\) viennent de la continuité et de la coercivité, donc de l'EDP (Poincaré compris)
b) \(\inf_{v_n}\|u-v_n\|\) est une pure question d'approximation, indépendante de l'EDP
c) Pour majorer l'infimum, il suffit d'exhiber un bon candidat \(v_n\)
d) Il faut calculer la projection exacte de \(u\) sur \(H_n\)
= a,b,c · L'infimum est plus petit que tout candidat ; la projection exacte est incalculable et inutile ici.
7. Pourquoi les fonctions chapeau donnent-elles une matrice tridiagonale ?
a) Parce qu'elles sont orthonormées
b) Parce que deux chapeaux non voisins ont des supports disjoints, donc \(A_{ij}=0\) si \(|i-j|>1\)
c) Parce que \(f\) est dans \(L^2\)
d) Parce que le maillage est uniforme
= b · Petit support ⇒ matrice creuse, résolue en \(O(n)\). Une base globale (des sinus) donnerait une matrice pleine.
8. L'interpolé \(I_n(v)=\sum v(x_i)\varphi_i\) n'a de sens que parce que…
a) en dimension 1, \(H^1 \subset C^0\) : chaque classe a un représentant continu, donc de vraies valeurs \(v(x_i)\)
b) toute fonction de \(L^2\) a des valeurs ponctuelles
c) \(v\) est nulle au bord
d) la matrice est symétrique
= a · Pour une classe de \(L^2\), une valeur en un point n'a pas de sens ; c'est le « miracle de \(H^1\) » du module 5.
9. Pour le laplacien de Dirichlet avec \(f\in L^2\), on obtient \(\|u-u_n\|_{H^1} \le \frac Cn\|f\|_{L^2}\). Quelles affirmations sont justes ?
a) Cette vitesse repose sur la régularité elliptique, qui donne \(u\in H^2\)
b) Diviser le pas par deux divise l'erreur \(H^1\) par deux : méthode d'ordre 1
c) Avec un coin rentrant, la méthode ne converge plus du tout
d) En norme \(L^2\), on gagne un ordre (\(1/n^2\)) par le truc de dualité d'Aubin–Nitsche
= a,b,d · Avec un coin rentrant, \(u\notin H^2\) : on garde la convergence, on perd seulement la garantie de vitesse en \(1/n\).
10. Quelles affirmations sur les compléments de TD sont justes ?
a) Le principe du maximum discret (\(f\ge0 \Rightarrow u_n\ge0\)) est vrai pour P1 en 1D, mais il a fallu le redémontrer au niveau discret
b) Les coefficients \(B_i=\int f\varphi_i\) peuvent exiger une quadrature, seconde source d'erreur
c) Sur un maillage non uniforme, c'est le plus grand pas qui pilote l'erreur
d) Une bonne propriété du problème continu est toujours conservée par la discrétisation
= a,b,c · Les propriétés qualitatives ne sont pas automatiquement préservées : c'est un critère de qualité d'une méthode.
:::
