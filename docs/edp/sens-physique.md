# Lire une équation : ce que chaque terme raconte

*EDP · 2A · le sens physique derrière \(-\operatorname{div}(k\nabla u)\), \(\Delta u\), \(b\cdot\nabla u\), \(cu\), \(\partial_t u\) et les conditions au bord*

Ce document ne refait pas le cours : il apprend à **lire** une équation. Devant \(-\operatorname{div}(k\nabla u) + b\cdot\nabla u + cu = f\), on doit pouvoir dire en une phrase ce que fait chaque morceau, d'où il vient physiquement, et ce que cela change dans la formulation variationnelle. Les sections 2 à 4 répondent à la question de fond : pourquoi on affaiblit l'équation, pourquoi l'espace est \(H^1\), et comment on démontre l'existence. Les sections 5 à 14 lisent chaque terme et chaque condition au bord. À la fin, une grille de lecture et trois équations « venues d'ailleurs » (finance, populations, structures) à décortiquer avec elle. Les schémas interactifs se manipulent directement dans le Carnet.

:::box
**D'où vient ce document**

Les équations, les théorèmes et les exercices cités viennent de ton cours (ch. 2 à 4), du sujet blanc et des exercices d'entraînement. **Toute l'interprétation physique est un ajout de Claude** : ton poly ne la donne pas. Les exemples hors programme (Black–Scholes, Fisher–KPP, poutres) sont signalés comme tels.
:::

:::box
**Le cadre du cours** · *ajout de Claude, à garder sous les yeux*

Toute phrase du type « pour démontrer l'existence, il faut… » ne vaut que **dans un cadre**. Celui de ton cours est précis :

- **Les équations :** EDP **linéaires**, **elliptiques**, **coercives** : Poisson, diffusion \(-\operatorname{div}(k\nabla u)\), advection-réaction \(b\cdot\nabla u + cu\), bilaplacien. L'équation de la chaleur n'y apparaît que côté numérique (schémas, CFL).
- **La notion de solution :** la solution **faible**, cherchée dans un espace de Hilbert (\(H^1\), \(H^2\), avec ou sans conditions au bord).
- **La méthode :** formulation variationnelle, puis **Lax–Milgram** pour l'existence et l'unicité, puis **Galerkin** et éléments finis pour le calcul. Elle est « passe-partout » au sens précis où elle marche pour **tout** problème linéaire coercif, quelles que soient la forme du domaine et la régularité des coefficients (pourvu qu'ils soient bornés).

**Ce qui est hors du cadre**, et qui a ses propres méthodes :

- linéaire **non coercif** (Helmholtz, \(-\Delta u - \kappa^2 u = f\) avec \(\kappa^2\) grand) : alternative de Fredholm ;
- linéaire **d'évolution** (chaleur, ondes) : Galerkin en temps, semi-groupes ;
- **non linéaire** : minimisation (méthode directe : compacité faible et semi-continuité), Galerkin + compacité (Leray pour Navier–Stokes), opérateurs monotones, points fixes (Banach, Schauder), solutions de viscosité ou entropiques, flots de gradient dans l'espace de Wasserstein (transport optimal), et, pour les seules équations **intégrables** comme KdV, la diffusion inverse.

**La question à se poser** devant une affirmation : *pour quelle classe d'EDP, et pour quelle notion de solution ?* Dans ce document, sauf mention contraire, la réponse est : linéaire, elliptique, coercive, solution faible dans un Hilbert.
:::

[[sim:spcadre]]

:::box
**Elliptique ? Coercive ? Ce qui se voit à l'œil nu** · *ajout de Claude*

**L'ellipticité se lit sur la partie d'ordre le plus élevé, et seulement sur elle.** À l'ordre 2, on écrit la partie principale \(-\sum a_{ij}\,\partial_{ij}u\). L'équation est elliptique si la matrice \(A = (a_{ij})\) est définie positive, **uniformément** elliptique si \(A\xi\cdot\xi \ge k_0|\xi|^2\) avec \(k_0 > 0\) partout (pour un \(k\) scalaire : \(k(x) \ge k_0 > 0\), le coefficient ne s'approche pas de 0). En 2D, pour \(p\,u_{xx} + 2q\,u_{xy} + r\,u_{yy}\) (lettres choisies pour ne pas confondre avec \(b\) et \(c\)), c'est \(q^2 - pr < 0\). Les termes \(b\cdot\nabla u\) et \(cu\) ne changent **jamais** le type. Exemples : \(-\Delta u\) elliptique, \(u_{xx} - u_{yy}\) hyperbolique, \(\partial_t u - \Delta u\) parabolique, \(\Delta^2 u\) elliptique d'ordre 4.

**La coercivité ne se lit pas sur l'équation seule** : elle dépend aussi des termes d'ordre inférieur, des conditions au bord (donc de l'espace \(V\)) et du domaine. Elliptique n'implique pas coercive : \(-\Delta u - \kappa^2 u\) avec Dirichlet est elliptique mais pas coercive dès que \(\kappa^2 \ge \lambda_1\) ; \(-\Delta u\) en Neumann pur est elliptique mais pas coercive sur \(H^1\) (les constantes ne coûtent rien).

**Le test rapide** (conditions **suffisantes**, dans le cadre du cours) :

1. **Partie principale** : \(k \ge k_0 > 0\).
2. **Quelque chose tue les constantes** : une partie du bord en Dirichlet (Poincaré), ou \(c \ge c_0 > 0\), ou Robin avec \(\alpha > 0\) sur tout le bord.
3. **Les termes d'ordre inférieur ne gâchent rien** : \(c \ge 0\), \(\alpha \ge 0\). Pour le transport, avec \(v \in H^1_0\), \(\int (b\cdot\nabla v)v = -\tfrac12\int (\operatorname{div} b)\,v^2\) : il suffit que \(c - \tfrac12\operatorname{div} b \ge 0\). Sans Dirichlet, il s'ajoute \(\tfrac12\int_{\partial\Omega} (b\cdot n)\,v^2\) : il faut \(b\cdot n \ge 0\) là où le bord est libre (le courant sort).

Si le test échoue, il faut **comparer les tailles**. Exemple : \(-k\Delta u + cu\) avec Dirichlet, \(k\) et \(c\) constants, est coercive **si et seulement si** \(c > -k\lambda_1\).

**Le lien entre les deux (inégalité de Gårding).** Un opérateur uniformément elliptique est toujours coercif **à un terme \(L^2\) près** : \(a(v,v) + \mu\|v\|_{L^2}^2 \ge \alpha\|v\|_{H^1}^2\). Les termes d'ordre inférieur et le bord ne peuvent abîmer la coercivité qu'à ce niveau. Quand ils l'abîment (Helmholtz), on ne passe plus par Lax–Milgram mais par l'alternative de Fredholm.
:::

[[sim:spcoer]]

## 1. L'idée mère : une EDP est un bilan

:::box
**Où on va** · *transition ajoutée par Claude*
Avant de lire les termes un par un, il faut l'idée qui les relie tous : une EDP est un **bilan** sur un petit volume. Tout le reste du document (flux, divergence, conditions au bord, énergie) est une façon de remplir ce bilan.
:::

Presque toutes les équations du cours disent la même chose : **dans n'importe quel petit volume, ce qui s'accumule = ce qui entre − ce qui sort + ce qui est produit.** On l'appelle une *loi de conservation*. La quantité \(u\) peut être une température, une concentration, une densité de population, une pression.

Écrivons-le sur un volume \(V\) quelconque, avec \(q\) le *flux* (la quantité qui traverse une surface par unité d'aire et de temps, vecteur pointant dans le sens où elle s'écoule) et \(f\) la production par unité de volume :

\[ \frac{d}{dt}\int_V u \;=\; -\int_{\partial V} q\cdot n \;+\; \int_V f. \]

Le terme \(\int_{\partial V} q\cdot n\) compte ce qui **sort** par la frontière (d'où le signe moins). Par la formule de Green–Ostrogradski, \(\int_{\partial V} q\cdot n = \int_V \operatorname{div} q\). Comme le bilan vaut pour **tout** \(V\), on peut « retirer l'intégrale » et obtenir l'équation ponctuelle

\[ \partial_t u + \operatorname{div} q = f. \]

:::box
**L'idée à retenir · la physique est déjà « faible »**

La loi physique, c'est le **bilan intégral** sur tout volume. L'équation ponctuelle n'en est qu'une conséquence, valable seulement si tout est assez lisse pour retirer l'intégrale. Quand les données sont irrégulières (une source ponctuelle, deux matériaux collés), le bilan reste vrai mais l'équation ponctuelle perd son sens.

C'est pour ça que la formulation variationnelle, qui est elle aussi une égalité d'intégrales, est **plus proche** de la physique que l'équation classique, et pas l'inverse. C'est l'une des six raisons de l'affaiblissement, toutes détaillées à la section 2.
:::

[[sim:spbilan]]

La loi de flux \(q\), qui dit comment la quantité s'écoule, viendra à la section 5. D'abord, trois sections sur la question de fond : pourquoi on affaiblit, pourquoi \(H^1\), et comment on prouve l'existence.

## 2. Pourquoi affaiblir l'équation : toutes les raisons

:::box
**Où on va** · *transition ajoutée par Claude*
La section 1 a montré que la loi physique est un bilan **intégral**. Ici, on en tire la conséquence : pourquoi le cours remplace l'équation ponctuelle par une formulation faible, et pourquoi on ne perd rien en le faisant. Les sections 3 et 4 détailleront les deux raisons mathématiques (l'espace, puis la preuve d'existence).
:::

On remplace « \(-\Delta u = f\) en tout point » par « \(\int \nabla u\cdot\nabla v = \int f v\) pour toute fonction test \(v\) ». Pourquoi se compliquer la vie ? Il y a six raisons, de natures différentes : deux viennent des données, une des mathématiques, une de la physique, deux du calcul. Elles sont énoncées **dans le cadre du cours** (encadré du début) ; chacune dit aussi ce qui reste vrai en dehors.

:::box
**Une idée à corriger d'abord**

On entend parfois : « la formulation classique fabrique une solution trop régulière pour être réaliste ». C'est l'inverse. La formulation classique **exige** une solution \(C^2\) (deux dérivées partout, continues), et **rien ne garantit qu'il en existe une**. Le problème n'est pas une solution trop belle, c'est une solution qui n'existe pas. L'affaiblissement élargit l'espace où l'on cherche, pour être sûr d'y trouver quelqu'un.
:::

**Raison 1 · Les données sont irrégulières, donc la solution classique n'existe pas.** Une charge ponctuelle (un Dirac), une source qui saute (deux zones chauffées différemment), un coefficient \(k\) discontinu (deux matériaux collés), un domaine à coins : dans tous ces cas, aucune fonction \(C^2\) ne vérifie l'équation. La régularité de \(u\) est plafonnée par celle des données : pour un opérateur elliptique d'ordre 2 à coefficients et domaine réguliers, \(u\) a deux dérivées de plus que \(f\), pas davantage (régularité elliptique : \(f \in H^k \Rightarrow u \in H^{k+2}\)). Exemple : la corde tirée par un doigt prend une forme de tente (section 12). Elle existe, mais pas au sens classique. *Hors du cadre :* cette raison vaut pour toutes les EDP, c'est la plus générale.

[[sim:spr1]]

**Raison 2 · Pour démontrer l'existence, il faut un espace complet pour la norme d'énergie.** C'est la raison mathématique principale, développée aux sections 3 et 4. Dans le cadre du cours, l'existence vient de **Lax–Milgram** (ou de **Riesz** quand \(a\) est symétrique). Ce sont des théorèmes sur les espaces de **Hilbert** : ils exigent que l'espace soit complet pour la norme qui mesure l'énergie, \(\big(\int|\nabla v|^2\big)^{1/2}\). On n'a pas à construire soi-même de suite d'approximations : la complétude travaille **à l'intérieur** de leur preuve (pour Riesz, la projection sur un sous-espace fermé ; dans le cas symétrique, la suite minimisante de la section 4). Or l'espace \(C^2\) n'est **pas complet** pour cette norme : une suite de fonctions lisses peut converger en énergie vers une fonction à coin (schéma ci-dessous). \(H^1\) est exactement cet espace complété. Sans lui, Lax–Milgram n'a pas de prise.

[[sim:spr2]]

:::box
**Ce que la raison 2 ne dit pas** · *ajout de Claude, suite à tes remarques*

- **La complétude est une garantie, pas une obligation absolue.** Elle sert quand on ne sait d'une suite qu'une chose : qu'elle est de Cauchy. Si l'on peut montrer autrement qu'une suite converge, ou si l'on a une formule explicite (fonction de Green), on s'en passe. La théorie classique de Schauder obtient même des solutions \(C^2\) quand \(f\) est höldérienne, mais en travaillant dans \(C^{2,\alpha}\), qui est complet **pour sa propre norme**.
- **Hors du cadre du cours**, l'existence passe par d'autres outils (encadré du début). En non linéaire, la complétude seule ne suffit plus en général : il faut de la **compacité** (méthode directe, Galerkin + compacité) ou de la **monotonie**. Et les équations **intégrables** (KdV) se résolvent exactement par diffusion inverse, sans suite d'approximations.

**Raison 3 · La physique est déjà « faible ».** La loi physique est un **bilan intégral** sur tout volume (section 1), ou un **principe variationnel** : minimum de l'énergie potentielle, principe des travaux virtuels en mécanique. L'équation ponctuelle n'en est qu'une conséquence, quand tout est assez lisse. La formulation variationnelle est donc **plus proche** de la physique que l'équation classique. Le principe variationnel n'existe que si \(a\) est **symétrique** ; le bilan intégral, lui, vaut toujours. D'ailleurs « \(\int \nabla u \cdot \nabla v = \int f v\) pour tout \(v\) » se lit en mécanique : *le travail des efforts intérieurs égale le travail des charges, pour tout déplacement virtuel \(v\)*.

[[sim:spr3]]

**Raison 4 · On partage les dérivées.** L'équation d'ordre \(2m\) impose \(2m\) dérivées à \(u\). La forme faible n'en impose que \(m\) à \(u\) et \(m\) à \(v\) (une chacun pour Poisson, deux chacun pour le bilaplacien). Moins d'exigence sur \(u\), donc un espace plus grand, donc plus de chances d'y trouver une solution.

[[sim:spr4]]

**Raison 5 · Les conditions naturelles et les interfaces viennent gratuitement.** Les conditions de Neumann et de Robin entrent dans la formulation sans qu'on les impose dans l'espace. Les conditions de transmission entre deux matériaux (continuité du flux) sont contenues automatiquement dans \(\int k\nabla u\cdot\nabla v\) (section 12). En formulation classique, il faudrait les écrire une par une.

[[sim:spr5]]

**Raison 6 · Le calcul numérique en a besoin.** Les éléments finis utilisent des fonctions affines par morceaux, qui ont des coins : elles n'ont pas de dérivée seconde. Elles n'ont aucun sens dans l'équation classique, mais elles sont parfaitement admissibles dans la forme faible, qui ne demande qu'une dérivée. La méthode de Galerkin, c'est **la même** formulation variationnelle, posée sur un sous-espace de dimension finie.

[[sim:spr6]]

:::box
**L'idée à retenir · on ne perd rien**

Affaiblir **élargit** la notion de solution, sans rien jeter. Si une solution classique existe, elle vérifie aussi la formulation faible (sens EDP ⇒ FV), et par unicité c'est **la même** que celle donnée par Lax–Milgram. Et si les données sont régulières, la régularité elliptique permet de **remonter** : pour Poisson sur un domaine régulier (ou convexe), \(f \in L^2\) donne \(u \in H^2\) ; si de plus \(f\) est höldérienne et le domaine régulier, \(u\) est \(C^2\), donc classique (Schauder). On passe par le faible pour démontrer, puis on remonte quand c'est possible.
:::

[[sim:sptrou]]

## 3. Pourquoi \(H^1\) : l'espace est dicté par l'énergie

:::box
**Où on va** · *transition ajoutée par Claude*
La section 2 a montré que l'existence repose sur un espace **complet** (directement pour la méthode d'énergie, et à l'intérieur de Riesz en linéaire). Reste à savoir lequel. Ici, on montre que l'énergie de l'équation choisit l'espace à notre place, et pourquoi \(L^2\), \(C^2\) ou \(H^2\) échouent là où \(H^1\) réussit.
:::

C'est la question qui débloque tout : *qu'est-ce qui fait que c'est \(H^1\), et pas \(L^2\), \(C^1\) ou \(H^2\) ?* Réponse courte : **\(H^1\) est l'ensemble des fonctions d'énergie finie, et c'est le seul espace où l'énergie est à la fois contrôlée et complète.**

**L'énergie fixe l'espace.** Dans la formulation faible, la quantité \(a(v,v) = \int k|\nabla v|^2\) est l'énergie (de déformation, de dissipation). Le bon espace, ce sont toutes les fonctions pour lesquelles cette énergie est **finie** : \(\nabla v \in L^2\), plus \(v \in L^2\) pour que la taille de \(v\) ait un sens. C'est la définition de \(H^1\). Pour une équation d'ordre \(2m\), l'énergie contient \(m\) dérivées, d'où \(H^m\) : \(H^2\) pour le bilaplacien, dont l'énergie est \(\int|\Delta v|^2\).

**Les deux hypothèses de Lax–Milgram disent la même chose.** Continuité : \(a(v,v) \le M\|v\|^2\). Coercivité : \(a(v,v) \ge \alpha\|v\|^2\). Ensemble, elles disent :

\[ \alpha\,\|v\|^2 \;\le\; \text{énergie de } v \;\le\; M\,\|v\|^2 : \]

**la norme de l'espace doit mesurer exactement l'énergie**, à des constantes près. C'est le critère qui élimine tous les autres candidats.

| Espace candidat | Ce qui ne va pas | Ce que ça donne |
|---|---|---|
| \(L^2\) | Trop faible : ne voit pas les dérivées. \(\sin(n\pi x)/n \to 0\) dans \(L^2\), mais son énergie reste \(\pi^2/2\). | \(a\) n'est **pas continue** pour la norme \(L^2\). |
| \(C^1\) ou \(C^2\) | Pas complet pour l'énergie : des suites lisses de Cauchy convergent vers une tente. | Le passage à la limite échoue : **pas d'existence**. |
| \(H^2\) | Trop fort : la réponse à une charge ponctuelle (la tente) n'y est pas. Et \(a(v,v) = \int|v'|^2\) ne contrôle pas \(\|v''\|\). | \(a\) n'est **pas coercive** pour la norme \(H^2\). |
| \(H^1\) | Norme équivalente à l'énergie (avec Poincaré pour \(H^1_0\)), espace complet. | Les deux hypothèses tiennent : **Lax–Milgram s'applique**. |

**Pourquoi les sauts sont exclus.** Une fonction qui saute a une énergie infinie : si on lisse le saut sur une largeur \(\varepsilon\), la pente vaut environ \(1/\varepsilon\) sur une longueur \(\varepsilon\), donc l'énergie vaut environ \(1/\varepsilon \to \infty\). C'est pour cela qu'en dimension 1, les fonctions de \(H^1\) sont continues. Physiquement, un saut de température entre deux points collés demanderait un flux infini. En revanche, un **coin** a une énergie finie : il est permis. Les coins sont dans \(H^1\), les sauts non.

**Les conditions essentielles.** Ajouter « \(v = 0\) au bord » ne change pas la logique : on garde les fonctions d'énergie finie qui respectent la contrainte. Il faut seulement que le sous-espace obtenu reste **fermé**, donc complet. C'est le rôle de la continuité de la trace : \(H^1_0 = \ker\gamma\) est fermé parce que \(\gamma\) est continue. Et c'est la contrainte au bord qui rend l'énergie coercive (Poincaré), en interdisant le mode « constante » qui ne coûte rien (section 13).

[[sim:spnormes]]

:::box
**Pourquoi la norme d'énergie** · *ajout de Claude*

Dans le cadre du cours (\(a\) symétrique et coercive), la **norme d'énergie** est \(\|v\|_a = \sqrt{a(v,v)}\) ; pour \(-\Delta\) avec Dirichlet, \(\|v\|_a = \big(\int|\nabla v|^2\big)^{1/2}\). On la préfère pour cinq raisons :

1. **Elle ne change rien à l'espace.** Continuité et coercivité donnent \(\alpha\|v\|_{H^1}^2 \le a(v,v) \le M\|v\|_{H^1}^2\) : elle est **équivalente** à la norme \(H^1\), donc mêmes suites convergentes, même complétude. Seules les constantes changent.
2. **Le problème y est parfaitement conditionné.** \(a\) devient le produit scalaire : constantes de continuité et de coercivité égales à 1, et Riesz s'applique directement. Stabilité : \(\|u\|_a^2 = a(u,u) = b(u) \le \|b\|_*\|u\|_a\), donc \(\|u\|_a \le \|b\|_*\).
3. **Minimiser l'énergie, c'est s'approcher de \(u\) dans cette norme** : \(J(v) - J(u) = \tfrac12\|v - u\|_a^2\) (section 4).
4. **Galerkin y est la meilleure approximation.** \(u_h\) est la projection orthogonale de \(u\) sur \(V_h\) pour \(a\) : \(\|u - u_h\|_a = \min_{v_h \in V_h}\|u - v_h\|_a\), sans constante. En norme \(H^1\), on n'a que Céa : \(\|u - u_h\|_{H^1} \le \sqrt{M/\alpha}\,\min_{v_h}\|u - v_h\|_{H^1}\) dans le cas symétrique (\(M/\alpha\) en général).
5. **C'est la vraie énergie** : énergie de déformation, ou dissipation.

**Ses limites.** Si \(a\) n'est **pas symétrique** (transport), \(\sqrt{a(v,v)}\) ne vient plus d'un produit scalaire adapté au problème : les points 2 à 4 tombent, et on travaille en norme \(H^1\) avec Céa. Et ce n'est pas la seule norme utile : en P1, l'erreur est en \(h\) en norme d'énergie mais en \(h^2\) en norme \(L^2\) (lemme d'Aubin–Nitsche, par dualité), ce que la norme d'énergie ne voit pas. Le schéma ci-dessous le mesure.
:::

[[sim:spenorm]]

## 4. Comment on démontre l'existence : Lax–Milgram vu de l'intérieur

:::box
**Où on va** · *transition ajoutée par Claude*
On a l'espace (\(H^1\), section 3). On ouvre maintenant la boîte noire Lax–Milgram : en suivant la preuve étape par étape, on voit où servent la coercivité, la continuité et la complétude. C'est ce qui permet de savoir quelle hypothèse vérifier, et pourquoi, dans un exo.
:::

Lax–Milgram est souvent utilisé comme une boîte noire. Dans le cas **symétrique** (le cas de Poisson, de la diffusion, de l'élasticité), sa preuve tient en six étapes, et chacune utilise une hypothèse précise. C'est en la suivant qu'on voit pourquoi chaque hypothèse est là.

On pose l'**énergie** \(J(v) = \tfrac12 a(v,v) - b(v)\) : l'énergie interne moins le travail des charges.

1. **\(J\) est minorée.** Par coercivité et continuité de \(b\) : \(J(v) \ge \tfrac{\alpha}{2}\|v\|^2 - \|b\|\,\|v\| \ge -\dfrac{\|b\|^2}{2\alpha}\). Donc \(m = \inf J\) est un nombre fini. *(Sans coercivité, \(J\) pourrait descendre jusqu'à \(-\infty\) : pas de minimum.)*
2. **On prend une suite minimisante** \((v_n)\) : \(J(v_n) \to m\). Elle existe par définition de l'infimum.
3. **Elle est de Cauchy.** On utilise l'identité du parallélogramme, qui se vérifie en développant :
\[ \tfrac14\,a(v - w,\, v - w) = J(v) + J(w) - 2J\Big(\frac{v+w}{2}\Big) \le J(v) + J(w) - 2m. \]
Avec \(v = v_n\), \(w = v_p\), le membre de droite tend vers \(m + m - 2m = 0\). Par coercivité, \(\alpha\|v_n - v_p\|^2 \le a(v_n - v_p, v_n - v_p) \to 0\).
4. **Elle converge.** Une suite de Cauchy converge **parce que l'espace est complet** : \(v_n \to u\). C'est l'étape qui échoue dans \(C^2\) (section 2) et qui justifie \(H^1\).
5. **La limite est le minimum.** \(J\) est continue (continuité de \(a\) et \(b\)), donc \(J(u) = \lim J(v_n) = m\).
6. **Le minimum vérifie la formulation variationnelle.** Pour tout \(v\), la fonction \(t \mapsto J(u + tv)\) est minimale en \(t = 0\), donc sa dérivée y est nulle : \(a(u, v) - b(v) = 0\). C'est la FV. **Unicité** : si \(u_1\) et \(u_2\) conviennent, \(a(u_1 - u_2, u_1 - u_2) = 0\), et la coercivité donne \(u_1 = u_2\).

:::box
**L'idée à retenir · une hypothèse par étape**

| Hypothèse | Où elle sert | Sans elle |
|---|---|---|
| Coercivité de \(a\) | \(J\) minorée (étape 1), suite de Cauchy (étape 3), unicité | \(J\) peut descendre à \(-\infty\), ou plusieurs minima |
| Continuité de \(a\) et \(b\) | \(J\) continue (étape 5) | La limite pourrait ne pas être un minimum |
| Complétude (Hilbert) | La suite de Cauchy converge (étape 4) | Le minimum est approché mais jamais atteint |
| Symétrie de \(a\) | Pour que \(J\) existe et que la dérivée donne \(a(u,v)\) | Voir l'encadré suivant |

Et une identité à garder : \(J(v) - J(u) = \tfrac12\,a(v - u, v - u)\). **Faire descendre l'énergie, c'est se rapprocher de \(u\) pour la norme d'énergie.** La méthode de Galerkin fait exactement cela sur un sous-espace de dimension finie : \(u_n\) est le minimum de \(J\) sur \(H_n\).
:::

:::box
**Et quand \(a\) n'est pas symétrique ?**

Avec un terme d'advection, \(a\) n'est plus symétrique et il n'y a plus d'énergie \(J\) à minimiser. Lax–Milgram reste vrai, avec les mêmes hypothèses, mais la preuve change d'outil. Par le théorème de Riesz, on écrit \(b(v) = (\beta, v)\) et \(a(u, v) = (Au, v)\), avec \(A\) un opérateur linéaire continu. Il faut résoudre \(Au = \beta\).

- **Coercivité ⇒ \(A\) injectif et d'image fermée** : \(\alpha\|u\|^2 \le (Au, u) \le \|Au\|\,\|u\|\), donc \(\alpha\|u\| \le \|Au\|\). Une suite d'images de Cauchy vient d'une suite de Cauchy, qui converge par complétude.
- **Coercivité ⇒ image pleine** : si \(w\) est orthogonal à toute l'image, \((Aw, w) = 0\), donc \(\alpha\|w\|^2 \le 0\) et \(w = 0\).

Mêmes ingrédients, mêmes rôles : la coercivité empêche les directions « gratuites », la complétude fournit les limites.
:::

[[sim:spminimise]]


## 5. Le gradient et la loi de flux : \(q = -k\nabla u\)

:::box
**Où on va** · *transition ajoutée par Claude*
Fin des questions de fond. On commence la lecture terme par terme. Le bilan de la section 1 contenait un flux \(q\) qu'on n'avait pas encore dit comment calculer : c'est la loi de flux, et elle fait apparaître le premier ingrédient, le gradient.
:::

**Le gradient \(\nabla u\)** est un vecteur qui pointe dans la direction où \(u\) augmente le plus vite, et dont la longueur est la pente dans cette direction. Sur une carte de température, il pointe vers le chaud.

**La loi de flux.** Dans les phénomènes diffusifs, la quantité s'écoule *du haut vers le bas*, d'autant plus vite que la pente est forte :

\[ q = -k\,\nabla u. \]

- Le **signe moins** dit que le flux descend la pente : la chaleur va du chaud vers le froid.
- Le coefficient **\(k > 0\)** mesure la facilité de passage : conductivité thermique, coefficient de diffusion, perméabilité.
- La même loi porte quatre noms : **Fourier** (chaleur), **Fick** (concentration), **Darcy** (eau dans un sol), **Ohm** (courant électrique, avec \(u\) le potentiel).

Si le matériau conduit mieux dans une direction que dans une autre (le bois, le long des fibres ; une roche feuilletée), \(k\) devient une **matrice** \(K\) : le flux n'est plus forcément parallèle au gradient. C'est l'opérateur \(-\operatorname{div}(K\nabla u)\) de ton cours, avec la condition d'*ellipticité* \(K\xi\cdot\xi \ge k_0|\xi|^2\), qui dit physiquement : « dans toutes les directions, le flux va vers le froid ».

:::box
**En exo · ce que cela change**

En injectant \(q = -k\nabla u\) dans le bilan stationnaire, on obtient \(-\operatorname{div}(k\nabla u) = f\). Le bloc \(w = k\nabla u\) est **le flux lui-même** (au signe près) : c'est pour cela qu'on ne le développe jamais. Physiquement, c'est le flux qui est continu à travers une interface entre deux matériaux, pas \(\nabla u\) (voir section 12). L'IPP avec \(w\) en bloc respecte exactement cette réalité.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton document*
- La loi de flux \(q = -k\nabla u\) : le flux descend la pente, du chaud vers le froid ; \(k > 0\) mesure la facilité de passage.
- Même loi, quatre noms : Fourier, Fick, Darcy, Ohm.
- Matériau anisotrope : \(k\) devient une matrice \(K\), le flux n'est plus parallèle au gradient ; l'ellipticité dit que le flux va toujours vers le froid.
- Le bloc \(k\nabla u\) est le flux lui-même (au signe près) : on ne le développe jamais.
:::

[[sim:spgrad]]

## 6. La divergence : ce qui sort d'un petit volume

:::box
**Où on va** · *transition ajoutée par Claude*
Le flux \(q\) est connu (section 5). Dans le bilan, il apparaît sous la forme \(\operatorname{div} q\). Cette section dit ce que mesure la divergence, ce qui donne la lecture mot à mot de \(-\operatorname{div}(k\nabla u) = f\).
:::

\(\operatorname{div} q(x)\) est le **débit sortant par unité de volume** autour de \(x\) : on prend une petite boule autour de \(x\), on compte ce qui en sort par seconde, on divise par son volume.

- \(\operatorname{div} q > 0\) : il sort plus qu'il n'entre, le point est une **source**.
- \(\operatorname{div} q < 0\) : c'est un **puits**.
- \(\operatorname{div} q = 0\) : tout ce qui entre ressort, rien ne s'accumule.

Lu ainsi, \(-\operatorname{div}(k\nabla u) = f\) se traduit mot à mot : **ce qui sort de chaque petit volume par diffusion est exactement ce qui y est produit**. C'est un équilibre (régime permanent).

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton document*
- \(\operatorname{div} q\) = débit sortant par unité de volume.
- \(> 0\) : source ; \(< 0\) : puits ; \(= 0\) : rien ne s'accumule.
- \(-\operatorname{div}(k\nabla u) = f\) : ce qui sort de chaque petit volume par diffusion est exactement ce qui y est produit (régime permanent).
:::

[[sim:spdiv]]

## 7. Le laplacien : la différence avec la moyenne des voisins

:::box
**Où on va** · *transition ajoutée par Claude*
En combinant gradient (section 5) et divergence (section 6) avec \(k\) constant, on obtient le laplacien. Il a une lecture très concrète, qui explique d'un coup le principe du maximum et l'effet de lissage de la chaleur (section 10).
:::

Quand \(k\) est constant, \(-\operatorname{div}(k\nabla u) = -k\,\Delta u\). Le laplacien a une lecture remarquablement concrète :

\[ \Delta u(x) \;\approx\; \frac{2d}{h^2}\Big(\underbrace{\text{moyenne de } u \text{ sur la sphère de rayon } h \text{ autour de } x}_{\text{les voisins}} \;-\; u(x)\Big). \]

En 1D, c'est exactement le schéma de différences finies du chapitre 4 :

\[ u''(x) \approx \frac{u(x-h) - 2u(x) + u(x+h)}{h^2} = \frac{2}{h^2}\Big(\frac{u(x-h)+u(x+h)}{2} - u(x)\Big). \]

- \(\Delta u > 0\) : \(u\) est **plus bas que ses voisins**, le point est au fond d'un creux.
- \(\Delta u < 0\) : \(u\) est plus haut que ses voisins, c'est une bosse.
- \(\Delta u = 0\) (fonction *harmonique*) : chaque point vaut exactement **la moyenne de ses voisins**.

:::box
**L'idée à retenir · le principe du maximum, vu d'ici**

Si chaque point est la moyenne de ses voisins, aucun point intérieur ne peut être strictement plus haut que tous ses voisins : **le maximum est forcément au bord**. C'est le principe du maximum (exo 2.2, Q2 ; et sa version discrète au ch. 3 et 4).

Avec une source \(f \ge 0\) : \(-\Delta u = f \ge 0\) dit que \(u\) est partout « au-dessus de la moyenne de ses voisins », comme une tente qu'on soulève par en dessous. Si on la fixe à 0 au bord, elle reste au-dessus de 0 : \(u \ge 0\). C'est exactement l'énoncé démontré par \(v = u^-\) dans ton cours.
:::

**Dans l'équation de la chaleur**, \(\partial_t u = \nu\,\Delta u\) se lit : **un point plus froid que ses voisins se réchauffe, un point plus chaud se refroidit**, à une vitesse proportionnelle à l'écart. Les creux se remplissent, les bosses s'aplatissent. C'est la raison profonde pour laquelle la chaleur *lisse* tout (section 10).

[[sim:splap]]

## 8. Le terme d'ordre zéro \(cu\) : réaction, perte, rappel

:::box
**Où on va** · *transition ajoutée par Claude*
La diffusion (sections 5 à 7) échange entre voisins. Le terme suivant de l'équation générale agit **sans voisins**, sur place. Quand \(c \ge c_0 > 0\), c'est lui qui, dans les exos, donne la coercivité sans Poincaré.
:::

Le terme \(cu\) (sans dérivée) est une **production ou une perte proportionnelle à \(u\) lui-même**, sur place, sans échange avec les voisins.

- **\(c > 0\) : perte.** Une plaque mince qui perd de la chaleur par ses faces vers l'air ambiant à 0 ; une substance qui se désintègre ; une poutre posée sur un sol élastique qui la rappelle vers 0 (le sol agit comme des ressorts).
- **\(c < 0\) : production auto-entretenue.** Plus il y a de \(u\), plus il en apparaît (réaction en chaîne, croissance d'une population). Physiquement instable si \(c\) est trop négatif.

:::box
**En exo · pourquoi \(c > 0\) facilite la coercivité**

Mathématiquement, \(c \ge c_0 > 0\) ajoute \(c_0\|v\|_{L^2}^2\) à \(a(v,v)\) : la coercivité vient sans Poincaré (Q6 de l'exercice ciblé, Neumann pur avec \(+u\)).

Physiquement : la perte \(cu\) **ancre la solution**. Même si aucun bord n'impose de valeur, l'équilibre est unique, car tout excédent de \(u\) est détruit sur place. C'est pourquoi \(-u'' + u = f\) avec Neumann pur a une solution unique, alors que \(-u'' = f\) avec Neumann pur n'en a pas (section 11).
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton document*
- \(cu\) : production ou perte proportionnelle à \(u\), sur place, sans échange avec les voisins.
- \(c > 0\) : perte (plaque qui refroidit par ses faces, désintégration, sol élastique) ; \(c < 0\) : production auto-entretenue, instable si trop négatif.
- \(c \ge c_0 > 0\) ajoute \(c_0\|v\|_{L^2}^2\) à \(a(v,v)\) : coercivité sans Poincaré, solution unique même en Neumann pur.
:::

[[sim:spreac]]

## 9. L'advection \(b\cdot\nabla u\) : être emporté par un courant

:::box
**Où on va** · *transition ajoutée par Claude*
Après la diffusion (ordre 2) et la réaction (ordre 0), le terme d'ordre 1 : le transport par un courant. Avec une diffusion symétrique (\(k\) scalaire ou \(K\) symétrique), c'est lui qui brise la symétrie de \(a\), d'où l'encadré « et quand \(a\) n'est pas symétrique ? » de la section 4.
:::

Le terme \(b\cdot\nabla u\) décrit une quantité **transportée par un écoulement** de vitesse \(b(x)\) : de la fumée dans le vent, un polluant dans une rivière, de la chaleur dans un fluide qui circule.

Pourquoi cette forme ? Si \(u\) est simplement emporté sans se diffuser, un observateur qui suit le courant voit \(u\) constant. Pour un observateur fixe, la valeur change parce qu'arrive en \(x\) ce qui était en amont : \(\partial_t u + b\cdot\nabla u = 0\). Le terme \(b\cdot\nabla u\) est la **dérivée de \(u\) dans la direction du courant**.

**\(\operatorname{div} b = 0\) : écoulement incompressible.** Le courant n'accumule ni ne vide aucune région (de l'eau, pas un gaz qu'on comprime). Conséquence mathématique, pour \(v \in H^1_0\) :

\[ \int_\Omega (b\cdot\nabla v)\,v = \tfrac12\int_\Omega b\cdot\nabla(v^2) = -\tfrac12\int_\Omega (\operatorname{div} b)\,v^2 = 0. \]

:::box
**L'idée à retenir · le transport déplace, il ne crée ni ne détruit**

\(\int (b\cdot\nabla v)v = 0\) est la traduction exacte de : un courant incompressible **déplace** \(u\) sans en créer ni en détruire. Il n'apporte donc aucune contribution à l'« énergie » \(a(v,v)\), ni positive ni négative, et la coercivité repose entièrement sur la diffusion. C'est l'argument de l'exo 2.2.

En revanche, le transport **brise la symétrie** : aller dans le sens du courant n'est pas pareil qu'aller contre. D'où une forme \(a\) non symétrique, une matrice \(A\) non symétrique, et l'importance de l'ordre \(A_{ij} = a(e_j, e_i)\).
:::

**Qui gagne, la diffusion ou le transport ?** On compare \(|b|\,L\) (transport sur une longueur \(L\)) à \(k\) (diffusion) : c'est le **nombre de Péclet** \(\mathrm{Pe} = |b|L/k\) *(ajout, hors programme)*. Si \(\mathrm{Pe} \ll 1\), la diffusion domine et la solution est lisse. Si \(\mathrm{Pe} \gg 1\), le transport domine : la solution présente des **couches limites**, des zones très minces où elle varie brutalement, que les éléments finis P1 standards rendent mal (oscillations parasites).

[[sim:spadv]]

**L'exemple \(-u'' + 2u' + u = f\).** Le terme \(2u'\) est un courant constant vers la droite. Sans condition de bord qui l'encadre (Neumann pur), le courant peut « emporter » de l'énergie par les bords : c'est pourquoi \(2\int v'v = v(1)^2 - v(0)^2\) n'a plus de signe et que la coercivité directe échoue. Le poids \(e^{-2x}\) compense exactement ce déséquilibre et rend la forme symétrique.

## 10. Le temps \(\partial_t u\) : stocker, et lisser

:::box
**Où on va** · *transition ajoutée par Claude*
Les sections 5 à 9 lisaient des équations stationnaires (l'état d'équilibre). On ajoute maintenant le temps : ce qui relie les chapitres 2–3 (l'équilibre) au chapitre 4 (l'évolution), et qui explique physiquement la CFL.
:::

Dans \(\partial_t u - \nu\Delta u = f\), le terme \(\partial_t u\) est le **stockage** : ce qui ne sort pas et n'est pas détruit s'accumule et fait varier \(u\). Quand plus rien ne varie (régime permanent), \(\partial_t u = 0\) et on retombe sur l'équation elliptique \(-\nu\Delta u = f\) : les chapitres 2–3 étudient **l'état final** des phénomènes que le chapitre 4 fait évoluer.

**La chaleur lisse instantanément.** Même partant d'une température initiale très irrégulière (un saut), la solution de l'équation de la chaleur est infiniment régulière dès \(t > 0\) : les bosses s'aplatissent (section 7). C'est l'inverse de l'elliptique, où une donnée irrégulière laisse une trace permanente. Le phénomène est **irréversible** : on ne peut pas remonter le temps (l'équation de la chaleur « à l'envers » est mal posée).

[[sim:spsmooth]]

:::box
**L'idée à retenir · la CFL, vue physiquement**

En un temps \(\Delta t\), la chaleur diffuse sur une distance de l'ordre de \(\sqrt{2\nu\Delta t}\). La condition de stabilité du schéma explicite \(2\nu\Delta t \le \Delta x^2\) se réécrit

\[ \sqrt{2\nu\,\Delta t} \;\le\; \Delta x : \]

**en un pas de temps, la chaleur ne doit pas aller plus loin qu'une maille.** Sinon le schéma explicite, qui ne regarde que les voisins immédiats, ne peut pas suivre la physique, et il explose. Le schéma implicite, lui, couple toutes les mailles à chaque pas, d'où sa stabilité sans condition.
:::

[[sim:spcfl]]

**Ondes contre diffusion** *(culture)*. Avec \(\partial_{tt} u\) au lieu de \(\partial_t u\), on obtient l'équation des ondes \(\partial_{tt} u = c^2\Delta u\) : le laplacien n'est plus une force de lissage mais une **force de rappel** (une corde tirée vers la moyenne de ses voisins), avec de l'inertie. Résultat : la perturbation se propage à vitesse finie sans s'amortir, au lieu de s'étaler.

## 11. Les conditions au bord : comment le domaine parle à l'extérieur

:::box
**Où on va** · *transition ajoutée par Claude*
Tous les termes de l'intérieur sont lus. Reste ce qui se passe au **bord** : c'est là que se décident l'espace (conditions essentielles), le second membre (conditions naturelles), et parfois l'existence ou l'unicité (Neumann pur).
:::

Avec la convention \(q = -k\nabla u\), le flux qui **sort** par le bord vaut \(q\cdot n = -k\,\partial_n u\).

| Condition | Écriture | Sens physique | Nature |
|---|---|---|---|
| Dirichlet | \(u = g\) | On **impose la valeur** : paroi maintenue à température fixe, poutre encastrée (déplacement nul) | Essentielle (dans l'espace) |
| Neumann | \(k\,\partial_n u = g\) | On **impose le flux** : \(g\) = flux qui *entre*. \(g = 0\) : paroi isolée | Naturelle (dans la FV) |
| Robin | \(k\,\partial_n u + \alpha u = \alpha u_{\text{ext}}\) | **Échange** avec l'extérieur (loi de Newton) : flux sortant \(= \alpha(u - u_{\text{ext}})\) | Naturelle |

**Pourquoi \(\alpha > 0\).** Le flux sortant est \(\alpha(u - u_{\text{ext}})\) : si la paroi est plus chaude que l'extérieur, elle perd de la chaleur. Avec \(\alpha < 0\), une paroi plus chaude **absorberait** encore plus de chaleur, chaque échauffement en entraînerait un autre : un emballement sans équilibre. Ce n'est pas un hasard si, mathématiquement, \(\alpha < 0\) détruit la coercivité (\(a(1,1) = \alpha|\partial\Omega| < 0\), question A5) : **la coercivité est la version mathématique de « le système revient à l'équilibre »**. Une nuance : cet argument suppose que **tout** le bord est de Robin, de sorte que \(v = 1\) est admissible. Si une partie du bord est fixée (Dirichlet), elle évacue une partie de la chaleur et peut compenser un \(\alpha\) légèrement négatif. Le schéma ci-dessous le montre sur une barre fixée à un bout : la coercivité tient tant que \(\alpha > -1\).

[[sim:sprobin]]

**Les deux limites de Robin.** \(\alpha \to 0\) : aucun échange, paroi isolée, on retrouve Neumann homogène. \(\alpha \to +\infty\) : contact parfait, la paroi prend la température extérieure, on retrouve Dirichlet (question B5, la pénalisation).

:::box
**L'idée à retenir · essentielle ou naturelle, physiquement**

- Une condition **essentielle** impose l'**état** (une température, un déplacement) : elle restreint les configurations admissibles, donc elle va **dans l'espace**.
- Une condition **naturelle** impose une **action** (un flux, une force) : elle apparaît comme un **travail** ou un échange dans le bilan d'énergie, donc elle va **dans la formulation**, dans \(b(v)\) ou \(a(u,v)\).

En mécanique (Abaqus) : un encastrement est essentiel, une pression appliquée est naturelle.
:::

**Neumann pur : pourquoi il manque quelque chose.** Avec \(-\Delta u = f\) dans \(\Omega\) et \(\partial_n u = g\) au bord, on n'impose que des flux. Deux conséquences, toutes deux physiques (exo 2.5) :

1. **Non-unicité.** Si \(u\) convient, \(u + C\) aussi : en ne fixant aucune température, on ne peut connaître la température qu'à une constante près. On lève l'indétermination en choisissant la moyenne (espace \(V\) à moyenne nulle).
2. **Condition de compatibilité** \(\int_\Omega f + \int_{\partial\Omega} g = 0\). C'est le bilan global : **tout ce qui est produit à l'intérieur doit sortir par le bord**. Sinon la quantité totale augmenterait sans cesse, et il n'existe pas d'équilibre stationnaire.

Le terme \(+cu\) de la section 8 supprime ces deux problèmes : la perte sur place absorbe l'excédent et fixe le niveau.

[[sim:spneumann]]

## 12. Interfaces et irrégularités : quand les données font des coins

:::box
**Où on va** · *transition ajoutée par Claude*
La section 2 disait que les données irrégulières empêchent la solution classique d'exister. Ici, deux exemples concrets : une charge ponctuelle et une interface entre deux matériaux. On y voit aussi la raison 5 de l'affaiblissement en action.
:::

**La corde tirée par un doigt.** Une corde tendue (tension \(T\)) fixée à ses deux bouts, soumise à une charge \(f\) : sa flèche vérifie \(-T\,u'' = f\), \(u(0) = u(1) = 0\). Si on tire en un seul point avec le doigt, \(f\) est un Dirac et la corde prend une **forme de tente**, avec un coin sous le doigt. C'est l'exemple de la régularité elliptique : \(u \in H^1\) mais \(u \notin H^2\). La solution « classique » n'existe pas, la corde existe pourtant.

**Deux matériaux collés.** Pour \(-(k u')' = f\) avec \(k = k_1\) à gauche de \(x_0\) et \(k = k_2\) à droite, la physique impose à l'interface :

- \(u\) continue (pas de saut de température au contact) ;
- **le flux \(k u'\) continu** (ce qui sort de gauche entre à droite).

Donc \(k_1 u'(x_0^-) = k_2 u'(x_0^+)\) : si \(k_1 \ne k_2\), **la pente \(u'\) saute**, et \(u\) a un coin. Ces conditions de transmission n'ont pas à être écrites dans la formulation variationnelle : elles y sont **automatiquement contenues**, parce que \(\int k u' v'\) ne demande qu'une dérivée et que le bloc \(k u'\) est traité d'un seul tenant. C'est un des grands avantages pratiques de la forme faible.

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton document*
- Une charge ponctuelle donne une solution en tente : \(u \in H^1\) mais \(u \notin H^2\). La solution classique n'existe pas, la corde existe.
- Deux matériaux collés : \(u\) continue et flux \(k u'\) continu, donc la pente saute si \(k_1 \ne k_2\) (coin en \(x_0\)).
- Ces conditions de transmission sont automatiquement contenues dans la forme faible \(\int k u' v'\).
:::

[[sim:spinterf]]

## 13. L'énergie : ce que \(a(u,u)\) mesure vraiment

:::box
**Où on va** · *transition ajoutée par Claude*
Chaque terme a été lu dans l'équation. On les relit maintenant dans l'**énergie** \(J\) de la section 4 : ce que coûte \(a(v,v)\), ce que rapporte \(b(v)\), et pourquoi un mode rigide détruit la coercivité.
:::

Dans le cas symétrique, la solution de la FV minimise l'**énergie** (c'est le cœur de la preuve d'existence de la section 4)

\[ J(v) = \tfrac12\,a(v,v) - b(v). \]

- \(\tfrac12 a(v,v) = \tfrac12\int k|\nabla v|^2 + \dots\) est l'**énergie interne** : énergie de déformation d'une membrane, ou taux de dissipation en thermique. Elle coûte d'autant plus que \(v\) varie vite.
- \(b(v) = \int f v + \dots\) est le **travail des actions extérieures** (charges, flux imposés).

La nature choisit l'équilibre qui réalise le meilleur compromis : se déformer assez pour profiter du travail des charges, pas trop pour ne pas payer trop d'énergie interne.

:::box
**L'idée à retenir · coercivité, Poincaré et modes rigides**

**Coercivité** = toute configuration non nulle coûte de l'énergie, proportionnellement à sa taille. Physiquement : la structure **résiste** à tout mouvement.

**Pourquoi Poincaré a besoin du bord fixé.** Une fonction constante a \(\nabla v = 0\) : elle ne coûte aucune énergie de déformation. C'est un **mouvement de corps rigide** (en thermique : élever toute la température d'un cran). Fixer \(u = 0\) sur le bord interdit ce mouvement, et c'est exactement ce que dit Poincaré : sur \(H^1_0\), plus de mode gratuit.

**Le contre-exemple \(v = 1\)** de la question de cours, c'est ce mode rigide. En élasticité, une pièce qui n'est pas assez bridée peut translater ou tourner sans se déformer : sa matrice de rigidité est **singulière**. Abaqus le signale par des messages de « numerical singularity » ou de pivots nuls : c'est la non-coercivité, en direct sur ton écran.
:::

[[sim:spenergie]]

## 14. Le bilaplacien : la flexion des poutres et des plaques

:::box
**Où on va** · *transition ajoutée par Claude*
Jusqu'ici, tout était d'ordre 2 en espace. Le bilaplacien du sujet blanc est d'ordre 4 : la même logique s'applique (énergie, essentiel / naturel), avec un sens physique pour chaque dérivée.
:::

\(\Delta^2 u = f\) (en 1D, \(EI\,u'''' = f\)) est l'équation d'une **plaque** ou d'une **poutre** en flexion *(complément de mécanique, hors poly)*. Chaque dérivée a un sens :

| Quantité | Sens pour une poutre |
|---|---|
| \(u\) | la flèche (déplacement vertical) |
| \(u'\) | la rotation de la section |
| \(EI\,u''\) | le moment fléchissant (proportionnel à la courbure) |
| \(EI\,u'''\) | l'effort tranchant |
| \(EI\,u''''\) | la charge répartie |

- **Pourquoi deux conditions par bord** : l'équation est d'ordre 4.
- **Encastrement** : flèche et rotation nulles, \(u = u' = 0\) (en 2D, \(u = \partial_n u = 0\)) : conditions **essentielles**, d'où l'espace \(H^2_0\) du sujet blanc.
- **Appui simple** : \(u = 0\) (essentielle) et moment nul \(u'' = 0\) (naturelle). **Bord libre** : moment et effort tranchant nuls (deux conditions naturelles). On retrouve la règle de la section 11 : *déplacements et rotations* = essentiels, *efforts* = naturels.
- **L'énergie** \(\int|\Delta u|^2\) (en 1D \(\int (u'')^2\)) est l'énergie de flexion : elle pénalise la **courbure**, pas la pente.
- **Une charge ponctuelle** fait sauter l'effort tranchant \(u'''\) sous la charge ; \(u''\) a un coin, mais la poutre elle-même reste \(C^2\), visuellement lisse. Le gain de régularité est de **quatre** dérivées à l'ordre 4.

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton document*
- \(u\) flèche, \(u'\) rotation, \(EI\,u''\) moment, \(EI\,u'''\) effort tranchant, \(EI\,u''''\) charge.
- Ordre 4 : deux conditions par bord. Déplacements et rotations = essentiels (encastrement : \(H^2_0\)) ; efforts = naturels.
- L'énergie de flexion \(\int (u'')^2\) pénalise la courbure, pas la pente.
- Une charge ponctuelle fait sauter \(u'''\) ; la poutre reste \(C^2\).
:::

[[sim:spbeam]]

## 15. La grille de lecture

:::box
**Où on va** · *transition ajoutée par Claude*
Toutes les pièces sont en place. On les range dans une grille unique, à remplir devant n'importe quelle équation inconnue, avant de calculer.
:::

Devant une équation inconnue, on la découpe terme par terme et on remplit ce tableau.

| Terme | Ordre | Mécanisme | Effet sur \(a(v,v)\) | Ce qu'il faut vérifier |
|---|---|---|---|---|
| \(\partial_t u\) | 1 en temps | stockage, inertie thermique | — (évolution) | schéma en temps, stabilité |
| \(-\operatorname{div}(k\nabla u)\) | 2 | diffusion | \(+\int k|\nabla v|^2\) : le moteur de la coercivité | \(k \ge k_0 > 0\) ; jamais développer |
| \(b\cdot\nabla u\) | 1 | transport | \(0\) si \(\operatorname{div} b = 0\) et \(v \in H^1_0\), sinon terme parasite | \(\operatorname{div} b\), signe de \(b\cdot n\) au bord, symétrie perdue |
| \(c\,u\) | 0 | réaction, perte, rappel | \(+\int c v^2\) | signe de \(c\) ; si \(c \ge c_0 > 0\), pas besoin de Poincaré |
| \(f\) | — | source | dans \(b(v)\) | régularité : elle borne celle de \(u\) |
| bord | — | valeur / flux / échange | Robin : \(+\alpha\int_{\partial\Omega} v^2\) | essentielle ou naturelle ; signe de \(\alpha\) |

Et trois questions à se poser en fin de lecture : **l'équilibre est-il unique ?** (un mode rigide traîne-t-il ?) **Existe-t-il ?** (le bilan global est-il compatible ?) **Quelle régularité attendre ?** (données lisses ou non, coins, interfaces).

[[sim:spgrille]]

## 16. Trois équations venues d'ailleurs

:::box
**Où on va** · *transition ajoutée par Claude*
Pour vérifier que la grille marche hors du cours, on l'applique à trois équations venues de la finance, de l'écologie et du génie civil.
:::

*Exemples hors programme, choisis pour montrer que la même grille lit des domaines très différents.*

**Black–Scholes (finance).** Le prix \(V(t, S)\) d'une option sur un actif de prix \(S\) vérifie

\[ \partial_t V + \tfrac12\sigma^2 S^2\,\partial_{SS} V + r S\,\partial_S V - r V = 0, \qquad V(T, S) = \text{gain à l'échéance}. \]

Lecture : \(\tfrac12\sigma^2 S^2\partial_{SS}V\) est une **diffusion** (la volatilité \(\sigma\) étale les prix possibles) ; \(rS\,\partial_S V\) est un **transport** (la dérive au taux \(r\)) ; \(-rV\) est une **perte** (l'actualisation : un euro demain vaut moins qu'aujourd'hui). La condition est donnée à la date **finale** \(T\) : c'est une équation de la chaleur **à rebours**, qu'on résout de \(T\) vers aujourd'hui (avec \(\tau = T - t\), elle redevient une chaleur ordinaire). Avec le changement de variable \(x = \ln S\), elle se ramène à l'équation de la chaleur à coefficients constants. Le gain d'une option d'achat, \(\max(S - K, 0)\), a un **coin** en \(S = K\) : la diffusion le lisse dès qu'on recule dans le temps (section 10).

**Fisher–KPP (populations).** Une population de densité \(u\) qui se disperse et se reproduit :

\[ \partial_t u = D\,\Delta u + r\,u\Big(1 - \frac{u}{K}\Big). \]

Lecture : \(D\Delta u\) est la **dispersion** des individus ; \(ru(1 - u/K)\) est une **réaction non linéaire** : croissance (\(c < 0\) au sens de la section 8) quand la population est faible, freinage quand elle approche la capacité du milieu \(K\). Résultat célèbre : une invasion progresse comme un front qui avance à vitesse constante \(2\sqrt{rD}\). C'est un modèle de base pour la dynamique des populations sous contrainte d'habitat.

[[sim:spfisher]]

**L'équation de la poutre sur sol élastique (génie civil).** Une fondation filante posée sur le sol :

\[ EI\,u'''' + k_s\,u = q. \]

Lecture : flexion de la poutre (section 14) + **rappel** du sol (terme \(c\,u\) avec \(c = k_s > 0\), le sol se comporte comme des ressorts, modèle de Winkler). Comme à la section 8, ce terme ancre la solution : même une poutre **libre aux deux bouts**, sans aucun appui imposé, a un équilibre unique, porté par le sol.

:::box
**À retenir · et en exo**

**À retenir.** On affaiblit parce que la solution classique peut ne pas exister (données irrégulières), parce qu'il faut un espace complet pour démontrer l'existence, et parce que la physique est elle-même un bilan intégral. L'espace est \(H^1\) parce que c'est l'espace des fonctions d'énergie finie : sa norme mesure l'énergie (continuité + coercivité) et il est complet. L'existence se prouve en faisant descendre l'énergie : coercivité pour la minorer et rendre la suite de Cauchy, complétude pour la faire converger. Une EDP est un **bilan** (stockage = entrées − sorties + production) combiné à une **loi de flux** (\(q = -k\nabla u\)). Chaque terme a un rôle : diffusion (ordre 2, moteur de la coercivité), transport (ordre 1, brise la symétrie, neutre en énergie si incompressible), réaction (ordre 0, ancre la solution si \(c > 0\)), stockage (\(\partial_t u\), lisse). Le laplacien compare un point à la moyenne de ses voisins, d'où le principe du maximum. Au bord : valeur imposée (essentielle), flux ou échange imposé (naturelle). La coercivité est la version mathématique du retour à l'équilibre ; un mode rigide (une constante) la détruit, et c'est ce que le bord fixé ou un terme \(cu\) empêche. La forme faible est un bilan intégral : elle est plus fidèle à la physique que l'équation ponctuelle.

**En exo.** Avant de calculer, lis l'équation avec la grille de la section 15. Elle te dit à l'avance : quel espace (essentiel → dans \(V\)), si Poincaré sera nécessaire (pas de \(c > 0\) et un bord de Dirichlet → oui), si une condition de compatibilité ou une moyenne nulle va apparaître (Neumann pur sans \(c\)), si la forme est symétrique (pas d'advection), et quel signe doit avoir un coefficient pour que tout marche (\(k > 0\), \(c \ge 0\), \(\alpha > 0\) : les signes de la physique).
:::

*Fin — Lire une équation.*

## Vérification des connaissances

*QCM ajouté par Claude, tiré uniquement de ce document. Une ou plusieurs bonnes réponses par question.*

:::qcm Vérification — lire une équation
1. D'où vient physiquement une équation comme \(\partial_t u + \operatorname{div} q = f\) ?
a) D'un bilan sur un petit volume : ce qui s'accumule = ce qui entre − ce qui sort + ce qui est produit
b) D'une hypothèse de régularité sur \(u\)
c) De la formule de Green appliquée au bilan, valable pour tout volume
d) Du théorème de Lax–Milgram
= a,c · L'équation ponctuelle découle du bilan intégral, quand tout est assez lisse pour retirer l'intégrale.
2. Dans \(q = -k\nabla u\), le signe moins signifie que…
a) le flux est toujours nul au bord
b) la quantité s'écoule vers où \(u\) diminue, du chaud vers le froid
c) \(k\) est négatif
d) le gradient pointe vers le froid
= b · Le gradient pointe vers le chaud, le flux va dans l'autre sens.
3. Pour une fonction harmonique (\(\Delta u = 0\)), quelles affirmations sont justes ?
a) Chaque point vaut la moyenne de ses voisins
b) Son maximum sur un domaine borné est atteint au bord
c) Elle est forcément constante
d) Le schéma \((u_{j-1} - 2u_j + u_{j+1})/h^2 = 0\) traduit la même propriété au niveau discret
= a,b,d · Moyenne des voisins ⇒ pas d'extremum intérieur strict : c'est le principe du maximum.
4. Pourquoi \(-u''+u=f\) avec Neumann pur a-t-il une solution unique, contrairement à \(-u''=f\) ?
a) Parce que le terme \(+u\) est une perte sur place qui absorbe tout excédent et fixe le niveau
b) Parce que le terme \(+u\) apporte \(\|v\|_{L^2}^2\) dans \(a(v,v)\) : coercivité sans Poincaré
c) Parce que Neumann devient une condition essentielle
d) Parce que \(f\) est plus régulière
= a,b · Les deux lectures, physique et mathématique, disent la même chose.
5. Un écoulement incompressible (\(\operatorname{div} b = 0\)) et \(v \in H^1_0\) donnent \(\int (b\cdot\nabla v) v = 0\). Cela signifie…
a) que le transport déplace \(u\) sans en créer ni en détruire
b) que le terme d'advection n'aide ni ne gêne la coercivité
c) que la forme \(a\) devient symétrique
d) que le terme d'advection peut être supprimé de l'équation
= a,b · La symétrie reste brisée : le sens du courant compte, d'où l'ordre \(A_{ij}=a(e_j,e_i)\).
6. La condition CFL \(2\nu\Delta t \le \Delta x^2\) du schéma explicite se lit physiquement comme…
a) « en un pas de temps, la chaleur ne doit pas diffuser plus loin qu'une maille »
b) « le pas de temps doit être plus grand que le pas d'espace »
c) une condition qui disparaît pour le schéma implicite, qui couple toutes les mailles
d) une condition de régularité sur \(u_0\)
= a,c · La distance de diffusion \(\sqrt{2\nu\Delta t}\) doit rester inférieure à \(\Delta x\).
7. Dans la condition de Robin \(k\,\partial_n u + \alpha u = \alpha u_{\text{ext}}\), pourquoi faut-il \(\alpha > 0\) ?
a) Pour qu'une paroi plus chaude que l'extérieur perde de la chaleur, et non qu'elle en gagne
b) Parce qu'avec \(\alpha < 0\), \(a(1,1) = \alpha|\partial\Omega| < 0\) et la coercivité est perdue
c) Parce que \(\alpha > 0\) transforme Robin en Dirichlet
d) Pour que la condition soit essentielle
= a,b · Coercivité et retour à l'équilibre sont la même idée. Robin tend vers Dirichlet seulement quand \(\alpha\to+\infty\).
8. Avec Neumann pur pour \(-\Delta u = f\), \(\partial_n u = g\), la condition \(\int_\Omega f + \int_{\partial\Omega} g = 0\) traduit…
a) que tout ce qui est produit à l'intérieur doit sortir par le bord, sinon il n'y a pas d'équilibre
b) une propriété de la trace
c) que la solution est à moyenne nulle
d) que \(f\) est nulle
= a · C'est le bilan global. La moyenne nulle sert à autre chose : lever la non-unicité.
9. Deux matériaux de conductivités \(k_1 \neq k_2\) sont collés en \(x_0\). Quelles affirmations sont justes ?
a) \(u\) est continue en \(x_0\)
b) le flux \(k u'\) est continu en \(x_0\), donc la pente \(u'\) saute
c) ces conditions doivent être ajoutées à la main dans la formulation variationnelle
d) la solution n'est en général pas dans \(H^2\)
= a,b,d · La forme faible contient les conditions de transmission automatiquement.
10. Pour une poutre \(EI\,u''''=q\), quelles affirmations sont justes ?
a) Encastrement : \(u = u' = 0\), conditions essentielles
b) Moment nul (\(u''=0\)) et effort tranchant nul sont des conditions naturelles
c) Une charge ponctuelle donne un coin dans la flèche \(u\)
d) L'énergie \(\int (u'')^2\) pénalise la courbure
= a,b,d · Une charge ponctuelle fait sauter \(u'''\) ; \(u''\) a un coin, mais \(u\) reste \(C^2\).
11. Pourquoi affaiblit-on l'équation ? (plusieurs réponses)
a) Parce que la formulation classique produit des solutions trop régulières pour être réalistes
b) Parce qu'avec des données irrégulières (Dirac, coefficient discontinu), aucune solution \(C^2\) n'existe
c) Parce qu'il faut un espace complet pour la norme d'énergie afin de démontrer l'existence
d) Parce que la loi physique est un bilan intégral, déjà « faible »
= b,c,d · La formulation classique exige une solution \(C^2\) : le problème est qu'elle peut ne pas exister, pas qu'elle serait trop belle.
12. Pourquoi l'espace naturel de \(-\Delta u = f\) est-il \(H^1\) ?
a) Parce que c'est l'espace des fonctions d'énergie finie, et que sa norme est équivalente à l'énergie (continuité et coercivité)
b) Parce que \(L^2\) ne contrôle pas l'énergie : \(a\) n'y est pas continue
c) Parce que \(H^2\) est plus grand que \(H^1\)
d) Parce que \(C^2\) muni de l'énergie n'est pas complet
= a,b,d · \(H^2\) est plus petit que \(H^1\) (plus exigeant) et \(a\) n'y est pas coercive.
13. Dans la preuve de Lax–Milgram par minimisation, à quoi sert la complétude ?
a) À minorer l'énergie \(J\)
b) À faire converger la suite minimisante, qui est de Cauchy
c) À garantir l'unicité
d) À rendre \(a\) symétrique
= b · La coercivité minore \(J\), rend la suite de Cauchy et donne l'unicité ; la complétude fournit la limite.
14. Que dit l'identité \(J(v) - J(u) = \tfrac12 a(v-u, v-u)\) ?
a) Que \(u\) est le minimum de \(J\) si \(a\) est coercive
b) Que faire descendre l'énergie, c'est se rapprocher de \(u\) en norme d'énergie
c) Que la solution de Galerkin \(u_n\) est le minimum de \(J\) sur \(H_n\), donc la meilleure approximation en énergie
d) Que \(J\) est linéaire
= a,b,c · C'est aussi pourquoi, dans le cas symétrique, Galerkin donne la projection de \(u\) pour le produit scalaire d'énergie.
:::
