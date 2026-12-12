# Chapitre 2 en profondeur : élasticité non linéaire et stabilité de l'équilibre

*Instabilités et bifurcations des structures minces · document de compréhension · construit à partir du poly de N. Damil, ECC 2A-S7 (49 diapos)*

:::box
**Où on va**

[COURS] Diapo 2 : l'objectif du chapitre est d'expliquer d'où vient la bifurcation dans les équations. La réponse tient en une ligne :
\[ \text{non-linéarité} \longrightarrow \text{perte d'unicité} \longrightarrow \text{bifurcation} \longrightarrow \text{flambage}. \]

[AJOUT] Le chapitre est une suite de questions, chacune née de la réponse à la précédente :

1. Pourquoi un modèle linéaire ne voit-il jamais le flambage ? Parce qu'il n'a qu'une solution. Il faut donc un modèle non linéaire (§ 1).
2. Comment décrire un solide qui se déplace et tourne beaucoup ? Il faut de nouvelles mesures de déformation et de contrainte, écrites sur la forme initiale du solide (§ 2).
3. L'équation d'équilibre dit si un état est en équilibre, pas s'il est stable. Comment parler de stabilité ? En passant à une écriture énergétique : c'est le rôle du théorème des puissances virtuelles (§ 3).
4. Ce passage à l'énergie marche-t-il toujours ? Non, seulement si le matériau stocke son énergie : il doit être hyperélastique (§ 4).
5. Que gagne-t-on ? L'équilibre devient un point où l'énergie potentielle est stationnaire. En élasticité linéaire, cette énergie a un seul minimum, ce qui confirme qu'il n'y a pas de flambage (§ 5).
6. À quoi ressemble une bifurcation ? On l'étudie sur deux modèles à une seule inconnue, dont une barre rigide, avec puis sans défaut (§ 6).
7. Comment faire la même chose pour une vraie structure ? Avec le cadre général de Koiter : la stabilité se lit sur le signe de l'énergie au second ordre, la bifurcation apparaît quand la rigidité s'annule dans une direction, et les ordres 3 et 4 donnent la forme de la branche (§ 7).

Légende : [COURS] ce qui est dans le poly (avec le numéro de diapo ou d'équation pour le retrouver), [EXPLICATION] un point du poly développé (étape sautée, sens d'une formule), [AJOUT] un apport (images, calculs de vérification, corrections du poly, interprétations). Les numéros d'équations entre parenthèses, comme (17), sont ceux du poly.
:::

## 1. Le constat : pas de flambage sans non-linéarité

:::box
**Où on va** · *transition ajoutée*

Avant de construire quoi que ce soit, on constate ce qui manque : le modèle linéaire habituel ne peut pas flamber. Toute la suite du chapitre sert à construire le modèle qui, lui, le peut.
:::

:::box
**Image concrète** [AJOUT]

Prends une règle en plastique entre tes deux paumes et pousse doucement : elle reste droite et raccourcit d'une quantité imperceptible. Pousse plus fort : d'un coup, elle se courbe vers la gauche ou vers la droite. Ce changement brutal de forme sous un effort de compression s'appelle le **flambage**.
:::

[COURS] Diapo 3. Le cours décrit ainsi le flambage d'Euler d'une poutre comprimée par une force \(F\) :

- pour \(F < F_c\), la poutre reste droite. \(F_c\) est la **force critique**, le seuil de flambage ;
- pour \(F > F_c\), il existe trois solutions d'équilibre : droite, courbée d'un côté, courbée de l'autre. C'est une **multiplicité des solutions** ;
- la poutre « choisit » un côté alors que le problème est symétrique : c'est une **rupture de symétrie** ;
- avant \(F_c\), l'état droit est **stable** : une petite perturbation s'amortit et la poutre revient. Après \(F_c\), il devient **instable** : la moindre perturbation l'éloigne de cet état.

Quelques définitions qui reviennent partout :

- **Branche d'équilibre** : courbe qui donne l'état d'équilibre en fonction du paramètre de chargement. La poutre droite forme la **branche fondamentale** ; la poutre courbée forme la **branche bifurquée**.
- **Point de bifurcation** : point où deux branches se croisent, c'est-à-dire où une solution unique devient multiple.

[COURS] Diapo 4. Un modèle linéaire, où la réponse est proportionnelle à la charge, n'a qu'une seule solution et donc pas de bifurcation : le flambage n'existe pas dans un modèle purement linéaire. Un modèle non linéaire peut avoir plusieurs solutions et donc des bifurcations.

[EXPLICATION] Dans un modèle linéaire discret, l'équilibre s'écrit \([K]\{u\} = \{f\}\), où \([K]\) est la matrice de rigidité. Si \([K]\) est inversible, \(\{u\} = [K]^{-1}\{f\}\) : une seule solution, proportionnelle à la charge. Pour obtenir une poutre courbée sans charge latérale, il faut des termes que ce modèle supprime. Le § 5 en donne la preuve énergétique.

:::box
**À retenir**

Le flambage est une **perte d'unicité** de l'équilibre. Elle n'est possible que si les équations sont **non linéaires**. Tout le chapitre consiste à construire ces équations non linéaires puis à les analyser.
:::

## 2. Décrire un solide qui bouge beaucoup (poly 2.1, 2.2)

:::box
**Où on va** · *transition ajoutée*

Le § 1 a montré qu'il faut des équations non linéaires. La non-linéarité géométrique vient de ce que le solide se déplace et tourne beaucoup : il faut donc d'abord savoir décrire ce mouvement (configurations, déformation, contraintes) sans se faire piéger par les rotations.
:::

### 2.1 Deux configurations

[COURS] Diapo 6. On suit chaque point matériel entre deux états :

- la **configuration de référence** \(\Omega_0\) : la forme du solide avant chargement, connue. Un point y a la position \(X\) ;
- la **configuration actuelle** \(\Omega_t\) (notée aussi \(\Omega\)) : la forme déformée, inconnue. Le même point y a la position \(x\).

Le déplacement est \(u = x - X\). Le **gradient de la transformation** est
\[ F = \nabla_X x = 1 + \nabla_X u, \qquad dx = F\,dX. \]
Il dit comment un petit segment de matière \(dX\) est transformé en \(dx\) : étiré, raccourci et tourné.

:::box
**Image concrète** [AJOUT]

Dessine un petit carré sur un ballon de baudruche dégonflé, puis gonfle-le : le carré grandit, se déforme et tourne. \(F\) est la « recette » locale qui transforme le petit carré initial en petit carré final.
:::

[EXPLICATION] Pourquoi tout écrire sur \(\Omega_0\) ? Parce que \(\Omega\) fait partie de l'inconnue : on ne sait pas sur quel domaine intégrer tant qu'on n'a pas résolu le problème. \(\Omega_0\), lui, est donné. C'est la raison de toutes les réécritures qui suivent.

### 2.2 Mesurer la déformation : le tenseur de Green-Lagrange

[AJOUT] En petites perturbations, on mesure la déformation avec \(\varepsilon = \frac12(\nabla_X u + {}^t\nabla_X u)\). Cette mesure échoue dès que le solide tourne beaucoup. Fais tourner une règle d'un angle \(\theta\) sans la déformer : \(F\) est alors la matrice de rotation \(R\), et
\[ \varepsilon = \tfrac12\left[(R - 1) + {}^t(R - 1)\right] = \begin{pmatrix} \cos\theta - 1 & 0 \\ 0 & \cos\theta - 1 \end{pmatrix} \neq 0. \]
Pour \(\theta = 30°\), on trouve \(\varepsilon_{11} \approx -0{,}13\) : la formule annonce 13 % de compression alors que la règle n'a pas été déformée du tout. Il faut une mesure qui ignore les rotations.

[COURS] Diapos 9, 10. On utilise le **tenseur de Cauchy-Green droit** \(C = {}^tF F\) et le **tenseur de Green-Lagrange**
\[ \gamma = \tfrac12 (C - 1) = \tfrac12\left(\nabla_X u + {}^t\nabla_X u + {}^t\nabla_X u \cdot \nabla_X u\right). \]

[EXPLICATION] \(C\) mesure comment les longueurs changent : \(|dx|^2 = {}^tdX\, C\, dX\). Pour une rotation pure, \({}^tR R = 1\), donc \(\gamma = 0\) : la règle qui tourne n'est pas déformée, comme il se doit. Le terme quadratique \({}^t\nabla_X u \cdot \nabla_X u\) est celui qui rend le problème non linéaire. Si \(\nabla_X u\) est petit, il devient négligeable et \(\gamma \approx \varepsilon\).

### 2.3 Mesurer les efforts : trois tenseurs des contraintes

[COURS] Diapo 6. La force exercée sur un petit morceau de surface s'écrit de deux façons :
\[ dT = \sigma \cdot (n\,dS) = T \cdot (N\,dS_0). \]

- \(\sigma\) est le **tenseur de Cauchy**. Il rapporte la force à la surface actuelle \(dS\), de normale \(n\) ;
- \(T\) est le **tenseur de Piola-Kirchhoff** (le premier). Il rapporte la même force à la surface initiale \(dS_0\), de normale \(N\).

:::box
**Image concrète** [AJOUT]

L'essai de traction en donne la version à une dimension. Si tu divises la force par la section initiale de l'éprouvette, tu obtiens la contrainte « nominale », l'équivalent de \(T\). Si tu la divises par la section actuelle, qui rétrécit pendant l'essai, tu obtiens la contrainte « vraie », l'équivalent de \(\sigma\). Même force, deux surfaces de référence.
:::

[COURS] Diapo 6, éq. (1), (2). Une petite surface se transporte selon \(dS\,n = (\det F)\,{}^tF^{-1}\,dS_0\,N\), d'où le lien
\[ T = (\det F)\,\sigma\,{}^tF^{-1}, \qquad \sigma = \frac{1}{\det F}\,T\,{}^tF. \]

[COURS] Diapo 7. L'équilibre des moments impose que \(\sigma\) soit symétrique. En revanche, \(T\) ne l'est pas.

[COURS] Diapo 9. Comme un tenseur non symétrique est peu pratique, on définit le **second tenseur de Piola-Kirchhoff** :
\[ T = F S \iff S = F^{-1} T, \qquad S \text{ est symétrique.} \]

:::box
**Attention**

[AJOUT] La diapo 9 écrit \(S = \frac{1}{\det F}\,F^{-1}\sigma\,{}^tF^{-1}\). Le facteur est inversé. En partant de (2), \(S = F^{-1}T = (\det F)\,F^{-1}\sigma\,{}^tF^{-1}\). Le facteur correct est \(\det F\), pas \(1/\det F\).
:::

[[sim:ibpk]]

:::box
**À retenir**

- \(\sigma\) (Cauchy) : force actuelle sur surface actuelle. Symétrique, définie sur \(\Omega\), qui est inconnu.
- \(T\) (Piola-Kirchhoff 1) : force actuelle sur surface initiale. Non symétrique.
- \(S = F^{-1}T\) (Piola-Kirchhoff 2) : symétrique, définie sur \(\Omega_0\). C'est le partenaire naturel de \(\gamma\).
- \(\gamma = \frac12({}^tFF - 1)\) : la déformation qui ignore les rotations.

Les formules de passage (1) et (2) sont à savoir reconnaître, pas à réciter.
:::

### 2.4 La loi fondamentale de la dynamique

[COURS] Diapo 7, éq. (3), (4). Le corps subit une force volumique \(\rho_0 g\,dV\), où \(\rho_0\) est la masse volumique initiale et \(g\) la gravité par exemple. L'équilibre des forces sur tout sous-domaine donne, en écriture locale :
\[ \rho_0\,\ddot u = \operatorname{div}_X T + \rho_0 g \ \text{ sur } \Omega_0 \quad (3), \qquad \rho\,\ddot u = \operatorname{div}_x \sigma + \rho g \ \text{ sur } \Omega \quad (4). \]

:::box
**Attention**

[AJOUT] Le poly note l'accélération \(\gamma\) dans (3) et (4). C'est la même lettre que pour la déformation de Green-Lagrange. Je l'écris \(\ddot u\) pour éviter la confusion. Dans la suite, \(\gamma\) désigne toujours la déformation.
:::

## 3. Le théorème des puissances virtuelles (poly 2.3)

### 3.1 Le manque : l'équilibre ne dit rien de la stabilité

[AJOUT] L'équation (3) dit si un état est en équilibre. Elle ne dit pas s'il est stable, alors que c'est toute la question du cours.

:::box
**Image concrète** [AJOUT]

Pose une bille au sommet d'une colline et une autre au fond d'une vallée. Les deux sont en équilibre : les forces s'annulent. Mais la première tombe au moindre souffle, la seconde revient. Pour les distinguer, il faut regarder la forme du terrain, c'est-à-dire l'énergie : un creux est stable, une bosse ne l'est pas. Une poutre comprimée au-delà de \(F_c\) est une bille au sommet d'une colline : la position droite est toujours un équilibre, mais un équilibre instable.
:::

[AJOUT] Le théorème des puissances virtuelles (PPV) est le pont qui mène de l'écriture en forces à l'écriture en énergie. Le poly le dit en une phrase (diapos 8, 11) : le PPV permet d'écrire les équations d'équilibre sous forme énergétique.

### 3.2 La construction en trois gestes

[COURS] Diapo 8. On introduit un **déplacement virtuel** \(\delta u(X)\) : un champ de déplacement imaginaire, quelconque, qui sert à « tester » l'équilibre dans toutes les directions possibles. On le note aussi « vitesse virtuelle ».

1. Multiplier l'équation (3) par \(\delta u_i\) et sommer sur \(i\).
2. Intégrer sur \(\Omega_0\).
3. Intégrer par parties le terme de contrainte, avec
\[ \frac{\partial T_{iJ}}{\partial X_J}\,\delta u_i = \frac{\partial (T_{iJ}\,\delta u_i)}{\partial X_J} - T_{iJ}\,\frac{\partial(\delta u_i)}{\partial X_J}. \]
Le premier terme est une divergence. Le théorème de la divergence le transforme en intégrale sur le bord \(\partial\Omega_0\).

On obtient :
\[ \underbrace{\int_{\Omega_0} \rho_0\,\ddot u\cdot\delta u\,d\Omega_0}_{P_{acc}(\delta u)} = \underbrace{-\int_{\Omega_0} T : \nabla_X(\delta u)\,d\Omega_0}_{P_{int}(\delta u)} + \underbrace{\int_{\partial\Omega_0} \delta u\cdot(TN)\,dS_0 + \int_{\Omega_0} \rho_0\,g\cdot\delta u\,d\Omega_0}_{P_{ext}(\delta u)}. \]
Le produit « : » est le produit doublement contracté, \(A : B = \sum_{i,j} A_{ij} B_{ij}\) (diapo 10).

:::box
**Dans le cours (diapos 8 et 11)**

**Théorème des puissances virtuelles.**
\[ \forall\,\delta u, \qquad P_{acc}(\delta u) = P_{int}(\delta u) + P_{ext}(\delta u). \]
En statique, cas de tout le cours : \(\forall\,\delta u,\ 0 = P_{int}(\delta u) + P_{ext}(\delta u)\).
:::

[EXPLICATION] Pourquoi est-ce équivalent à l'équation locale ? Dans un sens, on vient de le démontrer. Dans l'autre, si une intégrale de la forme \(\int R\cdot\delta u\) est nulle pour tous les \(\delta u\), on peut choisir \(\delta u\) concentré là où \(R \neq 0\) et de même signe : l'intégrale serait non nulle. Donc \(R = 0\) partout. Le « pour tout \(\delta u\) » est exactement ce qui rend les deux écritures équivalentes.

### 3.3 Trois écritures de la puissance intérieure

[COURS] Diapos 9, 10, 11. La même quantité \(P_{int}\) s'écrit de trois façons :
\[ P_{int}(\delta u) = -\int_{\Omega_0} S : \delta\gamma\,d\Omega_0 = -\int_{\Omega_0} T : \nabla_X(\delta u)\,d\Omega_0 = -\int_{\Omega} \sigma : \delta\varepsilon\,d\Omega, \]
avec \(\delta\gamma\) la variation de \(\gamma\) quand on ajoute \(\delta u\), et \(\delta\varepsilon = \frac12\left(\nabla_x\delta u + {}^t\nabla_x\delta u\right)\).

[EXPLICATION] D'où vient la première écriture ? On remplace \(T\) par \(FS\) :
\[ T : \nabla_X(\delta u) = FS : \nabla_X(\delta u) = S : \left({}^tF\,\nabla_X(\delta u)\right). \]
Comme \(S\) est symétrique, seule la partie symétrique de \({}^tF\,\nabla_X(\delta u)\) compte. Or, en dérivant \(2\gamma = {}^tFF - 1\) avec \(\delta F = \nabla_X(\delta u)\), on a
\[ 2\,\delta\gamma = {}^t\delta F\,F + {}^tF\,\delta F. \]
Cette partie symétrique est donc exactement \(\delta\gamma\). C'est le même mécanisme qu'en petites perturbations, où la symétrie de \(\sigma\) fait apparaître \(\delta\varepsilon\).

[AJOUT] Les trois écritures sont trois couples (contrainte, déformation) qui donnent la même puissance, chacun dans sa configuration : \((S, \delta\gamma)\) sur \(\Omega_0\), \((T, \nabla_X\delta u)\) sur \(\Omega_0\), \((\sigma, \delta\varepsilon)\) sur \(\Omega\). On dit que ces grandeurs sont **conjuguées**. La suite du cours n'utilise que la première.

:::box
**À retenir**

- Le PPV est l'équilibre écrit sous forme intégrale : \(\forall\delta u,\ 0 = P_{int}(\delta u) + P_{ext}(\delta u)\). Il est valable pour tout matériau.
- La formule utile : \(P_{int}(\delta u) = -\int_{\Omega_0} S : \delta\gamma\,d\Omega_0\), écrite sur \(\Omega_0\) parce que \(\Omega\) est inconnu.
- Son rôle dans le chapitre : être le pont vers l'énergie (§ 5), où l'on pourra parler de stabilité.
:::

:::box
**À quoi ça sert en exo**

Savoir refaire la diapo 8 : multiplier, intégrer, intégrer par parties, nommer les trois puissances. Savoir écrire \(P_{int}\) avec \(S\) et \(\delta\gamma\). Le calcul en indices de la diapo 9 est une démonstration : il faut savoir la suivre, pas l'apprendre par cœur.
:::

[AJOUT] Le PPV est aussi ce que discrétisent les éléments finis : prendre successivement \(\delta u =\) chaque fonction de forme donne un système d'équations. Le poly utilise cette idée à la diapo 43 (§ 7.2). C'est le même objet que la formulation faible du cours d'EDP : \(\delta u\) joue le rôle de la fonction test.

## 4. Les lois de comportement (poly 2.4)

[AJOUT] Le PPV a deux inconnues, \(S\) et \(u\), et ne relie pas l'une à l'autre. Il faut une loi qui dise comment le matériau répond à une déformation. C'est aussi elle qui permettra, ou non, le passage à l'énergie.

### 4.1 L'essai de traction

[COURS] Diapo 13. On tire sur une barre de section \(S\) avec une force \(F\). La contrainte vaut \(\sigma_{11} = F/S\) et l'allongement relatif \(\varepsilon = \Delta l / l\).

- Tant que \(\varepsilon < \varepsilon_y\), la réponse est élastique et proportionnelle : \(\sigma = E\varepsilon\). \(E\) est le **module d'Young**, la raideur du matériau : \(2{,}1\times10^{11}\) Pa pour l'acier, \(0{,}71\times10^{11}\) Pa pour l'aluminium, \(2\times10^{6}\) Pa pour le caoutchouc.
- \(\varepsilon_y\) et \(\sigma_y\) marquent la **limite d'élasticité**. Pour les métaux, \(\frac{1}{1000} < \varepsilon_y < \frac{10}{1000}\).
- Au-delà, la réponse est **plastique** : non linéaire et irréversible. Quand on relâche, il reste une déformation résiduelle \(\varepsilon_p\).
- La section rétrécit : \(\varepsilon_{22} = \varepsilon_{33} = -\nu\,\varepsilon_{11}\), où \(\nu\) est le **coefficient de Poisson** (\(0 < \nu < 0{,}5\), typiquement 0,3).

### 4.2 Matériau hyperélastique : un matériau « dérivé d'une énergie »

:::box
**Dans le cours (diapo 14, éq. (5))**

Un matériau est **élastique non linéaire** (on dit aussi **hyperélastique**) si sa loi de comportement s'écrit
\[ S = \frac{\partial w(\gamma)}{\partial \gamma}, \]
où \(w(\gamma)\) est une fonction connue, la **densité d'énergie de déformation** : l'énergie stockée par unité de volume initial.
:::

:::box
**Image concrète** [AJOUT]

**Le ressort.** Étiré de \(x\), il stocke l'énergie \(E = \frac12 kx^2\), et la force qu'il exerce s'obtient en dérivant : \(F = dE/dx = kx\). L'équation (5) dit la même chose pour chaque petit morceau de matière : la contrainte est la dérivée de l'énergie stockée.

**Le contre-exemple : le trombone.** Tu le plies, il reste plié. L'énergie fournie est partie en chaleur et ne revient pas. Aucune fonction \(w\) ne décrit ce comportement, parce que le résultat dépend du chemin suivi.
:::

[COURS] Diapo 14. Trois propriétés en découlent :

- (a) \(P_{int}(\delta u) = -\delta W\), avec \(W(u) = \int_{\Omega_0} w(\gamma)\,d\Omega_0\) l'énergie de déformation totale. (6)
- (b) \(T = \dfrac{\partial \hat w}{\partial(\nabla u)}\), où \(\hat w(\nabla u) = w(\gamma)\) est la même énergie exprimée en fonction de \(\nabla u\). (7)
- (c) Le travail fourni pour aller d'un état à un autre ne dépend que de l'état initial et de l'état final, pas du chemin ni de la vitesse.

[EXPLICATION] La propriété (a) est celle qui compte pour la suite. Sa preuve tient en une ligne :
\[ \delta W = \int_{\Omega_0} \frac{\partial w}{\partial\gamma} : \delta\gamma\,d\Omega_0 = \int_{\Omega_0} S : \delta\gamma\,d\Omega_0 = -P_{int}(\delta u). \]
La puissance intérieure devient la variation d'une énergie. C'est exactement ce qui manquait pour passer du PPV à l'énergie.

### 4.3 Exemple 1 : le caoutchouc

[COURS] Diapo 15. Pour les caoutchoucs et polymères, on exprime \(w\) avec les **dilatations principales** \(\lambda_1, \lambda_2, \lambda_3\) : le rapport longueur finale sur longueur initiale dans les trois directions où le matériau est seulement étiré, sans cisaillement. Pour un cube étiré selon ses arêtes,
\[ F = \begin{pmatrix} \lambda_1 & 0 & 0 \\ 0 & \lambda_2 & 0 \\ 0 & 0 & \lambda_3 \end{pmatrix}, \qquad C = \begin{pmatrix} \lambda_1^2 & 0 & 0 \\ 0 & \lambda_2^2 & 0 \\ 0 & 0 & \lambda_3^2 \end{pmatrix}, \qquad \lambda_I = \sqrt{1 + 2\gamma_I}, \]
où les \(\gamma_I\) sont les valeurs propres de \(\gamma\). Le matériau de **Mooney-Rivlin** du cours est incompressible (\(\lambda_1\lambda_2\lambda_3 = 1\), le volume ne change pas) et a pour énergie
\[ w = \frac{E}{2}\left(\lambda_1^2 + \lambda_2^2 + \lambda_3^2 - 3\right) = \frac{E}{2}\left(\operatorname{tr} C - 3\right). \]

:::box
**Attention**

[AJOUT] La lettre \(\lambda\) a trois sens dans ce chapitre : dilatation principale \(\lambda_I\) (ici), coefficient de Lamé \(\lambda\) (exemple 2) et paramètre de charge \(\lambda\) (§ 6 et 7). Le contexte tranche toujours.
:::

### 4.4 Exemple 2 : petites déformations, grandes rotations

[COURS] Diapo 16. Pour un métal, la déformation reste petite (\(\varepsilon < \varepsilon_y \approx 10^{-3}\)), mais les rotations peuvent être grandes : \(\gamma \ll 1\) alors que \(\nabla u\) n'est pas forcément petit.

[AJOUT] C'est exactement le cas des structures minces du titre du cours. Une règle d'acier qui flambe tourne nettement à chaque point, alors que ses fibres ne s'allongent presque pas. C'est pourquoi \(\gamma\) est indispensable même pour l'acier : \(\varepsilon\) verrait des déformations fictives, comme avec la règle qui tourne du § 2.2.

[COURS] Diapo 16, éq. (8). On développe \(w\) en fonction des invariants de \(\gamma\) (des combinaisons qui ne dépendent pas du repère : \(\operatorname{tr}\gamma\), \(\operatorname{tr}\gamma^2\), \(\operatorname{tr}\gamma^3\)). On garde les premiers termes. Si l'état \(\gamma = 0\) est sans contrainte, le terme linéaire disparaît et il reste :
\[ w = \frac{\lambda}{2}(\operatorname{tr}\gamma)^2 + \mu\,\operatorname{tr}(\gamma^2), \qquad S = \lambda(\operatorname{tr}\gamma)\,1 + 2\mu\gamma, \qquad T = FS. \]
\(\lambda\) et \(\mu\) sont les coefficients de Lamé. C'est la loi de Hooke, mais écrite avec \((S, \gamma)\) au lieu de \((\sigma, \varepsilon)\).

[AJOUT] Cette loi porte le nom de **Saint-Venant-Kirchhoff**, si tu la croises ailleurs.

[COURS] Diapo 17, éq. (9). On peut l'inverser en séparant partie sphérique et déviateur. Le module de compression \(K\) vérifie \(3K = 3\lambda + 2\mu\) et le module de cisaillement vaut \(\mu\). On obtient
\[ \gamma = \frac{1}{E}\left[(1+\nu)S - \nu(\operatorname{tr}S)\,1\right] = \frac{\partial w^*}{\partial S}, \qquad w^*(S) = \frac{1}{2E}\left[(1+\nu)\,S:S - \nu(\operatorname{tr}S)^2\right]. \]

:::box
**À retenir**

- Hyperélastique signifie que \(S = \partial w/\partial\gamma\) : le matériau stocke son énergie et la rend.
- Conséquence clé : \(P_{int} = -\delta W\).
- La loi à connaître pour les structures minces : \(S = \lambda(\operatorname{tr}\gamma)\,1 + 2\mu\gamma\), avec \(T = FS\).
- Le calcul d'inversion (9) est un calcul, pas un résultat à mémoriser.
:::

## 5. Le théorème de l'énergie potentielle (poly 2.5)

:::box
**Où on va** · *transition ajoutée*

On a maintenant les deux pièces : le PPV (§ 3), valable pour tout matériau, et l'hyperélasticité (§ 4), qui transforme la puissance intérieure en variation d'énergie. Il reste à faire de même avec les efforts extérieurs pour obtenir un seul paysage d'énergie, celui sur lequel on lira la stabilité.
:::

### 5.1 Le problème complet

[COURS] Diapo 18, éq. (10) à (15). Le problème d'élasticité non linéaire rassemble :

- (10) \(\operatorname{div}_X T + \rho_0 g = 0\) \(\iff\) \(P_{int}(\delta u) + P_{ext}(\delta u) = 0\ \ \forall\delta u\) (14)
- (11) \(T = \dfrac{\partial\hat w}{\partial\nabla u} = F\,\dfrac{\partial w}{\partial\gamma}\) \(\iff\) \(P_{int}(\delta u) = -\delta W\) (15)
- (12) \(u = u^d\) sur \(\partial\Omega_u\) (déplacement imposé)
- (13) \(TN = F^d\) sur \(\partial\Omega_F\) (force imposée, rapportée à la surface initiale)

Le bord se divise en deux parties : \(\partial\Omega_u\), où l'on impose le déplacement (un appui, un encastrement), et \(\partial\Omega_F\), où l'on impose la force.

[COURS] Diapos 18, 19. Il reste à écrire \(P_{ext}\) comme la variation de quelque chose. On définit :

- les champs **cinématiquement admissibles** : \(\text{C.A.} = \{u \,/\, u = u^d \text{ sur } \partial\Omega_u\}\), c'est-à-dire les déplacements qui respectent les appuis ;
- le **travail des efforts donnés** : \(P_d(u) = \int_{\Omega_0} \rho_0\,g\cdot u\,d\Omega_0 + \int_{\partial\Omega_F} F^d\cdot u\,dS\) ;
- l'**énergie potentielle** : \(P(u) = \int_{\Omega_0} w(\gamma)\,d\Omega_0 - P_d(u) = W(u) - P_d(u)\).

Si \(u\) et \(u + t\,\delta u\) sont tous deux C.A., alors \(\delta u = 0\) sur \(\partial\Omega_u\), et
\[ P_{ext}(\delta u) = P_d(\delta u) = \delta P_d(u) \quad (16). \]

[EXPLICATION] Pourquoi (16) ? Sur \(\partial\Omega_u\), \(\delta u = 0\), donc les réactions des appuis (inconnues) ne travaillent pas. Sur \(\partial\Omega_F\), \(TN = F^d\) est donné. \(P_d\) est alors linéaire en \(u\), et la variation d'une fonction linéaire est elle-même : \(\delta P_d(u) = P_d(\delta u)\).

:::box
**Dans le cours (diapo 19)**

**Théorème de l'énergie potentielle.** Les équations (10) à (13) équivalent à
\[ \delta P = 0 \quad \text{pour } u \in \text{C.A.} \]
L'équilibre est un point où l'énergie potentielle est **stationnaire** (un extremum ou un col).
:::

[EXPLICATION] C'est la chaîne complète : PPV (14) + hyperélasticité (15) + efforts donnés (16) \(\Rightarrow\) \(-\delta W + \delta P_d = 0\), soit \(\delta P = 0\).

:::box
**Le poids de chaque hypothèse** [AJOUT]

- **Matériau hyperélastique.** Sans \(w\), pas de \(W\), donc pas de \(P\). C'est le cas du trombone : la plasticité sort du cadre.
- **Efforts donnés (« charges mortes »).** La force par unité de surface initiale ne doit pas dépendre de \(u\). Une pression qui reste perpendiculaire à la paroi quand elle tourne (on parle de charge « suiveuse ») change avec \(u\) : \(P_{ext}\) n'est plus la variation d'un potentiel en général.
- **\(\delta u = 0\) sur \(\partial\Omega_u\).** Sinon, les réactions inconnues des appuis apparaissent dans \(P_{ext}\).

Si l'une de ces hypothèses tombe, il n'y a plus de paysage d'énergie, et donc plus de critère de stabilité énergétique au sens du § 7.
:::

### 5.2 Retour au constat de départ : pourquoi le linéaire ne flambe pas

[COURS] Diapo 20. En petites déformations, avec \(\sigma = \lambda(\operatorname{tr}\varepsilon)\,1 + 2\mu\varepsilon\) :
\[ P(u) = \int_{\Omega} \left[\frac{\lambda}{2}(\operatorname{tr}\varepsilon)^2 + \mu\,\varepsilon:\varepsilon\right] dv - P_d(u). \]
Le premier terme est quadratique et positif en \(u\), le second linéaire. \(P\) est donc strictement convexe. La solution est un minimum, et elle est **unique** : pas de bifurcation, donc pas de flambage, avec ce modèle.

[EXPLICATION] Une fonction strictement convexe a la forme d'un bol : un seul fond. Le paysage d'énergie ne peut pas se creuser en deux vallées. C'est la preuve énergétique de la diapo 4. Avec \(\gamma\), le terme \({}^t\nabla u\,\nabla u\) rend \(w\) de degré 4 en \(\nabla u\) : le bol peut se déformer et développer plusieurs creux.

:::box
**À retenir**

PPV + matériau hyperélastique + efforts donnés \(\Rightarrow\) \(\delta P = 0\) : l'équilibre est un point stationnaire de \(P(u) = W(u) - P_d(u)\). En élasticité linéaire, \(P\) est convexe, l'équilibre est unique et il n'y a pas de flambage.
:::

:::box
**À quoi ça sert en exo**

Dans un exercice, on commence presque toujours par écrire \(P\) : énergie de déformation moins travail des charges. Puis on écrit \(\delta P = 0\) pour obtenir l'équilibre. Si l'énoncé donne directement \(P\), c'est que cette étape est considérée comme acquise.
:::

## 6. Deux modèles simples de bifurcation (poly 2.6)

[COURS] Diapo 21. Les fondements de la théorie de l'instabilité se voient sur des modèles très simples. De plus, toute structure compliquée se comporte comme l'un de ces modèles au voisinage de l'état critique.

[AJOUT] C'est la promesse que le § 7 tiendra : près du point critique, une vraie structure se réduit à une seule inconnue, l'amplitude du mode de flambage.

### 6.1 L'équation d'amplitude

[COURS] Diapos 22 à 25. L'**équation de Landau**, venue de la mécanique des fluides, s'écrit
\[ \frac{da}{dt} = (\lambda - \lambda_c)\,a - C_3\,a^3 \quad (17) \qquad \text{ou} \qquad \frac{da}{dt} = (\lambda - \lambda_c)\,a - C_2\,a^2 \quad (18). \]

- \(a(t)\) est l'**amplitude** de la perturbation. On suppose que sa forme spatiale ne change pas, seule sa taille varie.
- \(\lambda\) est le **paramètre de contrôle**. Dans ce cours, c'est un paramètre de chargement ; \(\lambda_c\) est sa valeur critique.

[COURS] Équilibres (\(da/dt = 0\)) : la branche fondamentale \(a_I(\lambda) = 0\) et la branche bifurquée
\[ a_{II}^2 = \frac{\lambda - \lambda_c}{C_3} \qquad \text{ou} \qquad a_{II} = \frac{\lambda - \lambda_c}{C_2} \quad (19). \]
Elles se coupent en \((a, \lambda) = (0, \lambda_c)\) : le point de bifurcation.

[COURS] Diapo 24. La stabilité d'un équilibre est gouvernée par l'équation linéarisée autour de lui.

- Autour de \(a = 0\) : \(\dfrac{da}{dt} = (\lambda - \lambda_c)\,a\) (20). Stable si \(\lambda < \lambda_c\), instable si \(\lambda > \lambda_c\).
- Autour de la branche bifurquée, on pose \(a = a_{II} + b\) : \(\dfrac{db}{dt} = -2(\lambda - \lambda_c)\,b\) ou \(\dfrac{db}{dt} = -(\lambda - \lambda_c)\,b\) (21). Stable seulement si \(\lambda > \lambda_c\), c'est-à-dire quand la branche fondamentale est instable.

[EXPLICATION] D'où vient le \(-2\) de (21) ? On dérive le second membre de (17) par rapport à \(a\) : \((\lambda - \lambda_c) - 3C_3a^2\). Sur la branche, \(C_3 a_{II}^2 = \lambda - \lambda_c\), donc on obtient \((\lambda - \lambda_c) - 3(\lambda - \lambda_c) = -2(\lambda - \lambda_c)\). Pour (18) : \((\lambda - \lambda_c) - 2C_2 a_{II} = -(\lambda - \lambda_c)\).

[COURS] Diapo 24. Le point de bifurcation coïncide avec le point où la solution fondamentale perd sa stabilité, et la stabilité passe d'une branche à l'autre. C'est le **principe d'échange de stabilité**.

[COURS] Diapo 25. Il y a trois types de bifurcation (traits pleins : stable ; pointillés : instable) : (a) symétrique stable, (b) symétrique instable, (c) asymétrique.

[AJOUT] Les trois figures du document papier sont remplacées ici par le schéma interactif : (17) avec \(C_3 > 0\) pour (a), \(C_3 < 0\) pour (b), et (18) pour (c). Le panneau de droite montre en plus l'énergie de la barre rigide du § 6.2, qui a la même branche.

[[sim:ibbif]]

:::box
**Image concrète** [AJOUT]

(a) **Symétrique stable** : la règle flambe en douceur ; on peut continuer à charger, l'amplitude grandit progressivement. (b) **Symétrique instable** : au seuil, aucun équilibre voisin stable n'existe, la structure « saute » ailleurs ; c'est le cas dangereux. (c) **Asymétrique** : la structure a un côté préféré ; dans un sens elle se stabilise, dans l'autre elle s'effondre.
:::

[AJOUT] L'équation (17) est la forme normale de la bifurcation **fourche** (pitchfork) et (18) celle de la bifurcation **transcritique**, au sens du cours de systèmes dynamiques. Ce sont les mêmes objets.

### 6.2 Un modèle élémentaire de flambage : la barre rigide

[COURS] Diapo 26, éq. (22), (23). Une barre rigide de longueur \(L\), verticale au repos, est articulée en bas sur un ressort de rotation qui la rappelle. En haut, une force verticale de module \(\lambda\) l'écrase. \(a\) est l'angle entre la barre et la verticale.

- Le ressort exerce le moment de rappel \(f(a) = K_1 a + K_2 a^2 + K_3 a^3 + \dots\), avec \(K_1 > 0\) (22).
- \(a_0\) est un éventuel **défaut initial** : la barre réelle est légèrement inclinée même sans charge.
- \(I\) joue le rôle de l'inertie de rotation de la barre. Le mouvement est donné par
\[ I\,\frac{d^2a}{dt^2} + f(a) - \lambda L \sin(a + a_0) = 0 \quad (23). \]

[EXPLICATION] Lecture de (23) : le ressort tend à ramener la barre (\(f(a)\)). La force \(\lambda\), avec son bras de levier \(L\sin(a + a_0)\), tend à la faire tomber. Le flambage est le moment où la seconde l'emporte sur la première.

**Cas parfait (\(a_0 = 0\))**

[COURS] Diapo 27, éq. (24), (25). Avec le temps adimensionnel \(\check t = t\sqrt{L/I}\) et
\[ \lambda_c = \frac{K_1}{L}, \qquad C_2 = \frac{K_2}{L}, \qquad C_3 = \frac{K_3}{L} + \frac{\lambda_c}{6}, \]
l'équation devient
\[ \frac{d^2a}{d\check t^2} - (\lambda - \lambda_c)\,a + C_2 a^2 + C_3 a^3 + \text{t.o.s.} = 0 \quad (25), \]
où « t.o.s. » désigne les termes d'ordre supérieur, en \(O(a^4) + O(a^3(\lambda - \lambda_c))\). La solution fondamentale est \(a = 0\).

[AJOUT] D'où vient le \(\lambda_c/6\) dans \(C_3\) ? Du développement \(\sin a = a - a^3/6 + \dots\) En divisant (23) par \(L\) : \(\frac{K_1}{L}a - \lambda a + \frac{K_2}{L}a^2 + \left(\frac{K_3}{L} + \frac{\lambda}{6}\right)a^3\). Près du seuil, \(\lambda \approx \lambda_c\) dans le terme cubique. Même un ressort parfaitement linéaire (\(K_2 = K_3 = 0\)) donne donc \(C_3 = \lambda_c/6 > 0\) : la géométrie seule (le sinus) crée la non-linéarité.

[COURS] Diapo 28. Linéarisation autour de \(a = 0\) : \(\dfrac{d^2a}{d\check t^2} + (\lambda_c - \lambda)\,a = 0\).

- Si \(\lambda < \lambda_c\) : \(a(t) = A\cos\left(\sqrt{\lambda_c - \lambda}\;\check t + \varphi\right)\). La barre oscille autour de la verticale : stable.
- Si \(\lambda > \lambda_c\) : \(a(t) = A\,e^{\sqrt{\lambda - \lambda_c}\,\check t} + B\,e^{-\sqrt{\lambda - \lambda_c}\,\check t}\). Le premier terme explose : instable.

La barre droite perd sa stabilité à la charge critique \(\lambda_c = K_1/L\).

[COURS] Diapo 29, éq. (26). À l'équilibre, (25) ne diffère de l'équation d'amplitude que par les t.o.s., et la branche bifurquée garde la même forme :
\[ \lambda - \lambda_c = C_2\,a + C_3\,a^2 + \text{t.o.s.} \quad (26) \]
Si le ressort est asymétrique (\(K_2 \neq 0\)), la bifurcation est asymétrique. S'il est symétrique (\(K_2 = 0\)), elle est symétrique, stable ou instable selon le signe de \(C_3\). La forme des branches juste après le seuil s'appelle le **comportement post-flambage initial**.

[COURS] Diapo 30, éq. (27). Le système est conservatif, son énergie potentielle est
\[ P(a, \lambda) = L\left[-(\lambda - \lambda_c)\frac{a^2}{2} + C_2\frac{a^3}{3} + C_3\frac{a^4}{4}\right] + \text{t.o.s.} \]

[EXPLICATION] On vérifie que \(\partial P/\partial a = 0\) redonne bien l'équilibre (26) : \(L\left[-(\lambda - \lambda_c)a + C_2 a^2 + C_3 a^3\right] = 0\).

[COURS] Diapo 31. L'équilibre stable correspond à un minimum local de \(P\). À la charge critique, le terme quadratique s'annule et le développement commence par \(a^3\) ou \(a^4\). Quand \(\lambda\) s'écarte de \(\lambda_c\), l'extremum se divise en plusieurs : c'est la base de la théorie du post-flambage.

[EXPLICATION] Lecture des courbes d'énergie (panneau de droite du schéma ci-dessus, à faire passer de \(\lambda < \lambda_c\) à \(\lambda > \lambda_c\)). **Symétrique stable** : avant le seuil, un seul creux en \(a = 0\) ; après, ce creux devient une bosse et deux nouveaux creux apparaissent de part et d'autre, ce sont les deux positions flambées. **Symétrique instable** : avant le seuil, le creux en \(a = 0\) est entouré de deux crêtes, donc une perturbation assez forte le fait sortir ; après, il ne reste qu'une bosse. **Asymétrique** : le creux et la bosse échangent leurs places en passant par \(a = 0\).

**Cas avec défaut (\(a_0 \neq 0\))**

[COURS] Diapo 33, éq. (28), (29). Avec un défaut, un troisième petit paramètre apparaît. On garde les termes dominants et on néglige les t.o.s. :
\[ C_3 a^3 - (\lambda - \lambda_c)\,a - \lambda_c a_0 = 0 \quad (28) \qquad \text{ou} \qquad C_2 a^2 - (\lambda - \lambda_c)\,a - \lambda_c a_0 = 0 \quad (29). \]

[COURS] Diapos 35, 36. Le défaut « déforme » le point de bifurcation : les branches ne se coupent plus, deux branches distinctes apparaissent. Dans la plupart des cas, elles ont des extremums appelés **points limites**. Dans les cas symétrique instable et asymétrique, la branche fondamentale (celle qui part de \(a \approx 0\) à charge nulle) atteint une charge maximale \(\lambda_m < \lambda_c\).

[[sim:ibdef]]

[EXPLICATION] Symétrique stable : la barre s'incline dès le début du chargement, de plus en plus, et rejoint la branche parfaite : pas de seuil net, mais rien de dangereux. Symétrique instable : la charge passe par un maximum \(\lambda_m\) puis redescend : on ne peut plus charger.

[COURS] Diapo 36. Au-delà de \(\lambda_m\), un processus dynamique commence. La structure réelle rejoint un autre équilibre, souvent dans le domaine plastique. C'est le **claquement** (snap-through, snap buckling). Les points limites vérifient \(d\lambda/da = 0\), ce qui donne
\[ 3C_3 a^2 - (\lambda_m - \lambda_c) = 0 \quad (30) \qquad \text{ou} \qquad 2C_2 a - (\lambda_m - \lambda_c) = 0 \quad (31), \]
et les réductions de la charge critique :
\[ \lambda_c - \lambda_m = 3\left(\frac{\lambda_c a_0}{2}\right)^{2/3} |C_3|^{1/3} \quad (32) \qquad \text{ou} \qquad \lambda_c - \lambda_m = 2\left(-\lambda_c a_0 C_2\right)^{1/2} \quad (33). \]

[EXPLICATION] (30) s'obtient en dérivant (28) par rapport à \(a\) avec \(d\lambda/da = 0\). On élimine ensuite \(\lambda_m - \lambda_c\) entre (28) et (30) : on trouve \(a^3 = \lambda_c a_0/(2|C_3|)\), puis (32).

:::box
**Pourquoi ces formules sont importantes : la sensibilité aux défauts** [AJOUT]

Prenons \(\lambda_c = 1\) et \(C_3 = -1\) dans (32). Un défaut de \(a_0 = 0{,}01\) rad, soit environ 0,6°, donne \(\lambda_c - \lambda_m = 3 \times (0{,}005)^{2/3} \approx 0{,}088\) : la structure perd environ 9 % de sa charge critique pour un défaut invisible à l'œil.

L'exposant \(2/3\) (ou \(1/2\)) est la clé : la courbe \(\lambda_m(a_0)\) part avec une **pente infinie**. Les tout premiers défauts sont donc ceux qui coûtent le plus. C'est pour ça que les coques minces (cylindres, réservoirs) flambent en pratique bien en dessous de la charge théorique. Et comme les défauts réels sont aléatoires, c'est un problème classique de quantification d'incertitude.
:::

:::box
**Dans le cours (diapo 37) — RETENIR**

- **Instabilité** : apparition de nouvelles solutions d'équilibre (bifurcation), accompagnée d'une rupture de symétrie.
- Les équations du problème doivent être **non linéaires**.
- Le point de bifurcation \(\lambda_c\) peut être calculé de manière **linéaire**.
- La discussion (symétrique stable ou instable) et l'influence des défauts, c'est-à-dire le calcul de \(\lambda_m(a_0)\), demandent une analyse **non linéaire**.
:::

:::box
**À quoi ça sert en exo**

Pour un système à une inconnue : écrire \(P(a, \lambda)\) ; développer jusqu'à l'ordre 4 en \(a\) ; lire \(\lambda_c\) sur le terme en \(a^2\), la nature de la bifurcation sur \(C_2\) et \(C_3\) ; avec défaut, écrire (28) ou (29), imposer \(d\lambda/da = 0\) et en déduire \(\lambda_m\).
:::

## 7. Le cadre général de Koiter (poly 2.7)

[AJOUT] Une vraie structure n'a pas une inconnue \(a\) mais un champ \(u(X)\). Le § 7 refait exactement le raisonnement de la barre, avec des fonctionnelles à la place des polynômes. Le lien avec la barre est vérifié à la fin.

### 7.1 Les notations

[COURS] Diapos 38 à 41. On se donne l'énergie potentielle \(P(u, \lambda)\), avec \(u\) le déplacement et \(\lambda\) le paramètre de charge. L'équilibre s'écrit \(\delta P = 0\) pour tout \(\delta u \in\) C.A. On développe \(P\) comme une série de Taylor :
\[ P(u) = P_0 + P_1(u) + P_2(u) + \dots + P_n(u) + \dots \]
où \(P_n\) est une **fonctionnelle homogène de degré \(n\)** : \(P_n(tu) = t^n P_n(u)\). Une fonctionnelle est une fonction qui prend un champ en entrée et renvoie un nombre.

:::box
**Le dictionnaire en dimension finie** [AJOUT]

Si \(u = (u_1, \dots, u_n)\) est un vecteur (par exemple après discrétisation par éléments finis), tout devient concret :

- \(P_1(u) = -{}^tf\,u\) : terme linéaire, le travail des charges ;
- \(P_2(u) = \frac12\,{}^tu\,[K]\,u\) : forme quadratique, avec \([K]\) la matrice de rigidité ;
- \(P_3(u)\), \(P_4(u)\) : polynômes de degré 3 et 4 en les \(u_i\).

C'est un développement de Taylor à plusieurs variables, comme en optimisation.
:::

[COURS] Diapo 39. On développe chaque \(P_n\) autour d'un point :
\[ P_n(u + v) = P_n(u) + P_{n-1,1}(u, v) + P_{n-2,2}(u, v) + \dots + P_n(v), \]
où \(P_{n-p,p}(u, v)\) est la partie de degré \(n - p\) en \(u\) et de degré \(p\) en \(v\).

[COURS] Diapos 40, 41. Propriétés utiles :

- \(P_{1,1}(\cdot,\cdot)\) est **bilinéaire et symétrique**. On utilise aussi la fonctionnelle trilinéaire \(P_{1,1,1}(\cdot,\cdot,\cdot)\).
- La variation est \(\delta P = \lim_{t\to0} \dfrac{P(u_0 + t\,\delta u) - P(u_0)}{t} = P_1(u_0; \delta u)\), et \(\delta P_n = P_{n-1,1}(u, \delta u)\).
- **Identité d'Euler** : \(P_{n-p,p}(u, u) = \binom{n}{p} P_n(u)\). En particulier \(P_{1,1}(u, u) = 2P_2(u)\) et \(P_{2,1}(u, u) = 3P_3(u)\).

[AJOUT] En dimension finie : \(P_{1,1}(u, v) = {}^tv\,[K]\,u\), et l'identité d'Euler dit simplement \({}^tu[K]u = 2 \times \frac12\,{}^tu[K]u\).

[COURS] Diapo 41, éq. (34). L'équilibre \(\delta(P_1 + P_2 + \dots) = 0\) s'écrit donc
\[ P_1(\delta u) + P_{1,1}(u, \delta u) + P_{2,1}(u, \delta u) + P_{3,1}(u, \delta u) + \dots = 0 \quad \forall\delta u. \quad (34) \]

[EXPLICATION] C'est le PPV, développé terme à terme. Le terme \(P_{1,1}(u, \delta u)\) est sa partie linéaire en \(u\) : le **PPV linéarisé**. Les termes suivants contiennent la non-linéarité.

### 7.2 Critère d'énergie pour la stabilité (poly 2.7.1)

:::box
**Dans le cours (diapo 42)**

**Principe.** Un équilibre (par exemple \(u = 0\)) est stable s'il réalise un minimum strict de l'énergie potentielle : \(P(u) > P(0)\) pour tout \(u \neq 0\) voisin de 0. Il est instable sinon.

**Critère de l'énergie.** L'équilibre \(u = 0\) est

- **stable** si \(P_2(u) > 0\) pour tout \(u \in\) C.A. non nul ;
- **instable** s'il existe \(u \in\) C.A. tel que \(P_2(u) < 0\) ;
- en **stabilité neutre** si \(P_2(u) \geq 0\) pour tout \(u\), et s'il existe \(u_1 \neq 0\) avec \(P_2(u_1) = 0\).

Dans ce dernier cas, \(u_1\) minimise \(P_2\), donc sa variation est nulle :
\[ P_{1,1}(u_1, \delta u) = 0 \quad \forall\delta u \in \text{C.A.}, \qquad u_1 \neq 0 \quad (35). \]
Les équations d'équilibre linéarisées admettent une solution non triviale : c'est la base de la **méthode de l'équilibre adjacent**.
:::

[EXPLICATION] Pourquoi regarder \(P_2\) ? En un équilibre, \(P_1 = 0\) (la pente est nulle). La forme du terrain près du point est donc donnée par le terme suivant, \(P_2\) : la courbure. \(P_2 > 0\) dans toutes les directions, c'est un creux ; \(P_2 < 0\) dans une direction, c'est une pente descendante dans cette direction. La « méthode de l'équilibre adjacent » signifie : on cherche s'il existe un autre équilibre infiniment proche de l'équilibre de base, ce qui arrive justement quand la courbure s'annule dans une direction.

[COURS] Diapo 43, éq. (36). En dimension finie, en prenant \(\delta u = e_1\), puis \(e_2\), etc. (les vecteurs de base), l'équilibre (34) s'écrit
\[ [K]\{u\} = \{f\} + O(u^2), \qquad K_{ij} = P_{1,1}(e_i, e_j) = \frac{\partial^2 P_2}{\partial u_i\,\partial u_j}, \qquad f_j = -P_1(e_j), \qquad P_2(u) = \tfrac12\,{}^tu\,[K]\,u. \]

- Stabilité : \([K]\) est définie positive ;
- instabilité : \([K]\) a une valeur propre négative ;
- stabilité neutre : \([K]\) a une valeur propre nulle et toutes les autres \(\geq 0\).

:::box
**Image concrète** [AJOUT]

Une valeur propre de \([K]\) est la **raideur de la structure dans la direction du vecteur propre** correspondant. Charger en compression « ramollit » la structure dans certaines directions. Au seuil critique, la raideur s'annule dans une direction : la structure n'offre plus aucune résistance à cette forme de déplacement. Cette forme, c'est le **mode de flambage**.
:::

[[sim:ibk]]

### 7.3 Critère de bifurcation

[COURS] Diapo 44, éq. (37). On cherche les courbes d'équilibre \(u(\lambda)\). On suppose qu'il existe une branche fondamentale \(u_0(\lambda)\), qui dépend lentement de \(\lambda\). On se place par rapport à elle : \(\check u = u - u_0(\lambda)\), de sorte que \(\check u = 0\) est la branche fondamentale, et donc \(P_1(\delta u) = 0\). On enlève ensuite les accents. En développant (34) autour de \(\lambda_c\), avec \({}' = \partial/\partial\lambda\) :
\[ P_{1,1}(u, \delta u) + P'_{1,1}(u, \delta u)\,(\lambda - \lambda_c) + P_{2,1}(u, \delta u) + P_{3,1}(u, \delta u) + \text{t.o.s.} = 0 \quad (37) \]
où toutes les fonctionnelles sont évaluées en \(\lambda_c\), et \(\text{t.o.s.} = O\left[u^4 + (\lambda - \lambda_c)^2 u + (\lambda - \lambda_c)\,u^2\right]\).

[COURS] Diapo 45. En dimension finie, avec \(\varepsilon = \lambda - \lambda_c\) : \([K]u = -\varepsilon[K']u + O(u^2)\). Si \([K]\) est inversible, \(u = [K]^{-1}\,O(\varepsilon u + u^2)\), donc \(\Vert u\Vert \leq C(\Vert u\Vert\,\varepsilon + \Vert u\Vert^2)\). Pour \(\varepsilon\) et \(u\) petits, ceci impose \(u = 0\). Tant que \([K]\) est inversible, il n'y a pas de point de bifurcation.

[EXPLICATION] L'inégalité dit que \(\Vert u\Vert\) est plus petit qu'une fraction de lui-même quand \(\varepsilon\) et \(u\) sont petits : c'est impossible sauf si \(\Vert u\Vert = 0\). Aucune autre solution que la branche fondamentale ne peut donc s'approcher.

:::box
**Dans le cours (diapo 45)**

**Condition nécessaire de bifurcation** : \([K]\) n'est pas inversible, c'est-à-dire
\[ \exists\, u_1 \neq 0 : \quad P_{1,1}(u_1, \delta u) = 0 \quad \forall\delta u. \]
Elle se confond avec le critère de stabilité neutre (35) : point de bifurcation \(\approx\) point de perte de stabilité. Le champ \(u_1(X)\) est le **mode de flambage**.
:::

[AJOUT] C'est là que le PPV revient : \(P_{1,1}(u_1, \delta u) = 0\) pour tout \(\delta u\), c'est le PPV linéarisé autour de la branche fondamentale qui admet une solution non nulle. En pratique, \([K]\) dépend de \(\lambda\). On cherche les \(\lambda\) qui rendent \([K(\lambda)]\) singulière : c'est un **problème aux valeurs propres**. La plus petite valeur donne \(\lambda_c\), le vecteur propre associé donne \(u_1\). C'est le « calcul linéaire » de la diapo 37.

### 7.4 Calcul explicite de la branche bifurquée (poly 2.7.2)

[COURS] Diapo 46, éq. (38). Il y a les trois cas du modèle simple : asymétrique, symétrique stable, symétrique instable. Plutôt que de chercher \(u(\lambda)\), on cherche \(\lambda\) en fonction de l'amplitude \(a\) :
\[ \varepsilon = \lambda - \lambda_c = a\lambda_1 + a^2\lambda_2 + \dots, \qquad u = a\,U_1 + a^2 U_2 + a^3 U_3 + \dots \quad (38). \]
On en déduira : \(\lambda_1 \neq 0 \Rightarrow\) asymétrique ; \(\lambda_1 = 0,\ \lambda_2 > 0 \Rightarrow\) symétrique stable ; \(\lambda_1 = 0,\ \lambda_2 < 0 \Rightarrow\) symétrique instable.

[EXPLICATION] Pourquoi \(\lambda(a)\) et pas \(u(\lambda)\) ? Dans le cas symétrique, \(a \approx \pm\sqrt{(\lambda - \lambda_c)/C_3}\) : la branche a une tangente verticale dans le plan \((\lambda, a)\), et \(a\) ne se développe pas en puissances de \(\lambda - \lambda_c\). Au contraire, \(\lambda - \lambda_c = C_3 a^2\) se développe très bien en puissances de \(a\). On regarde la courbe « de côté ».

[COURS] Diapo 47, éq. (39) à (41). On reporte (38) dans (37) et on regroupe par puissance de \(a\) :

- \(a^1\) : \(P_{1,1}(U_1, \delta u) = 0\) (39)
- \(a^2\) : \(P_{1,1}(U_2, \delta u) + \lambda_1 P'_{1,1}(U_1, \delta u) + P_{2,1}(U_1, \delta u) = 0\) (40)
- \(a^3\) : \(P_{1,1}(U_3, \delta u) + \lambda_1 P'_{1,1}(U_2, \delta u) + \lambda_2 P'_{1,1}(U_1, \delta u) + P_{1,1,1}(U_1, U_2, \delta u) + P_{3,1}(U_1, \delta u) + \frac{\lambda_1^2}{2} P''_{1,1}(U_1, \delta u) + \lambda_1 P'_{2,1}(U_1, \delta u) = 0\) (41)

Si le mode \(u_1\) est unique, (39) donne \(U_1 = k\,u_1\). En définissant \(a\) comme l'amplitude de la projection de \(u\) sur le mode, \(U_1 = u_1\) : au premier ordre, \(u \approx a\,u_1\).

[EXPLICATION] C'est le sens physique de la diapo 21 : près du seuil, la structure entière se déforme selon la forme \(u_1\), et une seule inconnue \(a\) suffit. On retrouve le modèle de la barre.

[COURS] Diapo 48, éq. (42). **Calcul de \(\lambda_1\).** Comme \(P_{1,1}\) (ou \([K]\)) n'est pas inversible, (40) n'a de solution \(U_2\) que si son second membre vérifie une condition. On l'obtient en choisissant \(\delta u = u_1\) dans (40), car \(P_{1,1}(U_2, u_1) = 0\). Il reste
\[ \lambda_1 = -\frac{P_{2,1}(u_1, u_1)}{P'_{1,1}(u_1, u_1)} = -\frac{3P_3(u_1)}{2P'_2(u_1)}, \qquad P'_2 = \frac{\partial P_2}{\partial\lambda} \quad (42). \]

[EXPLICATION] Pourquoi \(P_{1,1}(U_2, u_1) = 0\) ? Par symétrie, \(P_{1,1}(U_2, u_1) = P_{1,1}(u_1, U_2)\), et (39) dit que c'est nul pour tout second argument. La deuxième égalité de (42) vient de l'identité d'Euler. Lecture : si \(P_3(u_1) \neq 0\), la bifurcation est asymétrique.

[COURS] Diapo 49, éq. (43), (44). Si \(\lambda_1 = 0\), on cherche \(\lambda_2\). \(U_2\) est solution de
\[ P_{1,1}(U_2, \delta u) + P_{2,1}(u_1, \delta u) = 0 \quad (43). \]
On prend \(\delta u = u_1\) dans (41). On utilise \(P'_{1,1}(u_1, u_1) = 2P'_2(u_1)\), \(P_{3,1}(u_1, u_1) = 4P_4(u_1)\) et, d'après (43) avec \(\delta u = U_2\),
\[ P_{1,1,1}(u_1, U_2, u_1) = 2P_{2,1}(u_1, U_2) = -2P_{1,1}(U_2, U_2) = -4P_2(U_2). \]
On trouve
\[ \lambda_2 = -2\,\frac{P_4(u_1) - P_2(U_2)}{P'_2(u_1)} \quad (44). \]

:::box
**Comment lire le signe de \(\lambda_2\)** [AJOUT]

\(P'_2(u_1) = \partial P_2/\partial\lambda\) mesure comment la charge change la raideur dans la direction du mode. En général, augmenter la compression ramollit la structure : \(P'_2(u_1) < 0\). Alors
\[ \lambda_2 > 0 \ (\text{symétrique stable}) \iff P_4(u_1) > P_2(U_2). \]
\(P_4(u_1)\) est la raideur d'ordre 4 dans la direction du mode, qui stabilise. \(P_2(U_2)\) est une correction due au couplage avec les autres directions, qui déstabilise.
:::

:::box
**Vérification sur la barre rigide** [AJOUT]

Pour la barre, \(u\) est le scalaire \(a\), \(u_1 = 1\), et (27) donne \(P_2 = -\frac{L}{2}(\lambda - \lambda_c)\,a^2\), \(P_3 = \frac{L}{3}C_2 a^3\), \(P_4 = \frac{L}{4}C_3 a^4\). Donc \(P'_2(u_1) = -\frac{L}{2}\).

- (42) : \(\lambda_1 = -\dfrac{3 \cdot \frac{L}{3}C_2}{2 \cdot \left(-\frac{L}{2}\right)} = C_2\).
- Il n'y a pas d'autre direction que le mode, donc \(U_2 = 0\), et (44) donne \(\lambda_2 = -2\,\dfrac{\frac{L}{4}C_3}{-\frac{L}{2}} = C_3\).

On retrouve exactement \(\lambda - \lambda_c = C_2 a + C_3 a^2\), l'équation (26). Le cadre de Koiter est bien la généralisation de la barre.
:::

:::box
**À retenir**

- Stabilité : signe de \(P_2\), soit en discret le signe des valeurs propres de \([K]\).
- Bifurcation : \(\exists u_1 \neq 0,\ P_{1,1}(u_1, \delta u) = 0\ \forall\delta u\). C'est le PPV linéarisé avec une solution non nulle, \([K]\) singulière, et cela coïncide avec la perte de stabilité. \(u_1\) est le mode.
- Branche bifurquée : \(\lambda - \lambda_c = a\lambda_1 + a^2\lambda_2\), avec \(\lambda_1 \propto P_3(u_1)\) (42) et, si \(\lambda_1 = 0\), \(\lambda_2\) donné par (44).
- Astuce récurrente : choisir \(\delta u = u_1\) pour faire disparaître le terme en \(P_{1,1}\).
:::

:::box
**Attention**

[AJOUT] Deux coquilles de renvoi dans le poly : à la diapo 42, « l'équation (12) » désigne en fait (35) ; à la diapo 49, « d'après (21) » désigne (43).
:::

## 8. Synthèse

**La chaîne logique du chapitre**

| Étape | Écriture | Pour passer à l'étape suivante |
|---|---|---|
| Équilibre local | \(\operatorname{div}_X T + \rho_0 g = 0\) | PPV |
| Forme intégrale | \(P_{int}(\delta u) + P_{ext}(\delta u) = 0\ \ \forall\delta u\) | \(S = \partial w/\partial\gamma\) et charges mortes |
| Énergie | \(\delta P = 0\) | développement de Taylor |
| Stabilité | signe de \(P_2\) (valeurs propres de \([K]\)) | \(P_2\) s'annule dans une direction |
| Bifurcation | \(P_{1,1}(u_1, \delta u) = 0\ \forall\delta u \Rightarrow \lambda_c\), mode \(u_1\) | ordres 3 et 4 |
| Branche bifurquée | \(\lambda - \lambda_c = a\lambda_1 + a^2\lambda_2\) | |

:::box
**La méthode type en exercice** [AJOUT]

1. Écrire l'énergie potentielle \(P(u, \lambda) = W - P_d\).
2. Trouver la branche fondamentale \(u_0(\lambda)\), souvent évidente (la poutre droite, \(a = 0\)).
3. Écrire \(P_2\) autour de cette branche, ou la matrice \([K(\lambda)]\). Chercher \(\lambda\) tel que \([K]\) soit singulière : on obtient \(\lambda_c\) et le mode \(u_1\) (calcul linéaire).
4. Calculer \(\lambda_1\) avec \(P_3(u_1)\). S'il est nul, calculer \(\lambda_2\) avec \(P_4(u_1)\) et \(U_2\).
5. Conclure : asymétrique, symétrique stable ou symétrique instable.
6. Avec défaut : écrire l'équation (28) ou (29), imposer \(d\lambda/da = 0\), en déduire \(\lambda_m\).
:::

:::box
**Ce qui n'est pas à apprendre par cœur** [AJOUT]

C'est un tri, à confronter aux annales si tu en as :

- le transport des aires (1) et les formules de passage entre \(\sigma\), \(T\) et \(S\) (2) ;
- le calcul en indices de \(\delta\gamma\) (diapo 9) ;
- l'inversion de la loi de comportement (9) ;
- les détails de (41) : il suffit de savoir qu'on y prend \(\delta u = u_1\).

En revanche, il faut savoir refaire : la construction du PPV, le passage à \(\delta P = 0\) avec ses hypothèses, le modèle de la barre de bout en bout, et le calcul de \(\lambda_1\).
:::

## Annexe. De Koiter à l'équation d'amplitude

:::box
**Où on va** · *annexe ajoutée*

Le § 6 a étudié la bifurcation directement sur l'équation d'amplitude (Landau), le § 7 avec les critères d'énergie et de bifurcation de Koiter. Cette annexe montre que ce n'est pas deux théories : le calcul de Koiter **fabrique** l'équation d'amplitude, et chaque critère de Koiter est, mot pour mot, une étape de l'analyse faite sur l'équation d'amplitude. Tout ici est un [AJOUT], construit uniquement avec les formules (34) à (44) du poly.
:::

### A.1 Le cadre et ses conditions

[AJOUT] La réduction ci-dessous est exacte (au sens des développements limités) sous ces conditions, toutes déjà présentes dans le chapitre :

- **Système conservatif** : matériau hyperélastique et charges mortes (§ 5), pour que \(P(u, \lambda)\) existe.
- **Branche fondamentale ramenée à \(u = 0\)** par le changement \(\check u = u - u_0(\lambda)\) (§ 7.3), donc \(P_1 = 0\).
- **Mode simple** : au seuil \(\lambda_c\), une seule direction \(u_1\) annule la raideur, \(P_{1,1}(u_1, \delta u) = 0\ \forall\delta u\) (35).
- **Toutes les autres directions restent raides** : si \(W\) désigne les déplacements sans composante sur le mode, \(P_2(v) > 0\) pour tout \(v \in W\) non nul. Autrement dit, \(\lambda_c\) est la **première** charge critique.
- **Transversalité** : \(P'_2(u_1) \neq 0\), la charge change vraiment la raideur du mode. On prend le cas usuel \(P'_2(u_1) < 0\) (la compression ramollit), et on note \(m = -2P'_2(u_1) > 0\).
- **Local** : \(a\) et \(\lambda - \lambda_c\) petits.

### A.2 Réduire tout le champ à une seule inconnue

[AJOUT] On écrit tout déplacement comme \(u = a\,u_1 + w\), avec \(w \in W\) (c'est la définition de \(a\) du § 7.4 : l'amplitude de la projection sur le mode).

1. **Les directions raides s'ajustent.** On écrit l'équilibre (34) seulement pour les \(\delta v \in W\). Sur \(W\), \(P_{1,1}\) est inversible (car \(P_2 > 0\) sur \(W\)) : pour chaque \(a\) et \(\lambda\), il existe un seul petit \(w(a, \lambda)\) qui équilibre ces directions (théorème des fonctions implicites). Au premier ordre, \(w = a^2 U_2 + \dots\), où \(U_2 \in W\) vérifie
\[ P_{1,1}(U_2, \delta v) + P_{2,1}(u_1, \delta v) = 0 \quad \forall\,\delta v \in W. \]
Si \(P_3(u_1) = 0\), cette équation vaut aussi pour \(\delta v = u_1\) (car \(P_{2,1}(u_1, u_1) = 3P_3(u_1) = 0\)) : c'est exactement (43).

2. **L'énergie réduite.** On pose \(\tilde P(a, \lambda) = P(a\,u_1 + w(a, \lambda), \lambda)\). On développe avec les règles du § 7.1 :
   - \(P_2(a u_1 + w) = a^2 P_2(u_1) + a\,P_{1,1}(u_1, w) + P_2(w)\). Au seuil, \(P_2(u_1) = 0\) et \(P_{1,1}(u_1, w) = 0\) ; à la charge \(\lambda\), \(P_2(u_1) \approx (\lambda - \lambda_c)\,P'_2(u_1)\). Et \(P_2(w) = a^4 P_2(U_2) + \dots\)
   - \(P_3(a u_1 + w) = a^3 P_3(u_1) + a^4 P_{2,1}(u_1, U_2) + \dots\), et l'équation de \(U_2\) avec \(\delta v = U_2\) donne \(P_{2,1}(u_1, U_2) = -P_{1,1}(U_2, U_2) = -2P_2(U_2)\).
   - \(P_4(a u_1 + w) = a^4 P_4(u_1) + \dots\)

   On regroupe :
\[ \tilde P(a, \lambda) = P_0 + (\lambda - \lambda_c)\,P'_2(u_1)\,a^2 + P_3(u_1)\,a^3 + \left[P_4(u_1) - P_2(U_2)\right] a^4 + \text{t.o.s.}, \]
avec t.o.s. \(= O\left[(\lambda - \lambda_c)^2 a^2 + (\lambda - \lambda_c)\,a^3 + a^5\right]\).

3. **Pourquoi \(\tilde P\) suffit.** \(\dfrac{d\tilde P}{da} = \delta P\big(u;\ u_1 + \partial_a w\big)\). La partie \(\partial_a w\) est dans \(W\), où l'équilibre est déjà écrit : il reste \(\delta P(u; u_1)\). Donc les équilibres de la structure entière sont exactement les points où \(d\tilde P/da = 0\). Et comme \(P\) est un creux strict dans les directions de \(W\), un équilibre est un minimum strict de \(P\) si et seulement si c'est un minimum strict de \(\tilde P\) : **la stabilité se lit aussi sur \(\tilde P\) seul**.

### A.3 Ce qu'on obtient : l'énergie de la barre, et l'équation d'amplitude

[AJOUT] Avec \(m = -2P'_2(u_1)\) et les valeurs (42), (44) du poly, \(P_3(u_1) = m\lambda_1/3\) et \(P_4(u_1) - P_2(U_2) = m\lambda_2/4\). L'énergie réduite devient
\[ \tilde P(a, \lambda) = P_0 + m\left[-(\lambda - \lambda_c)\frac{a^2}{2} + \lambda_1\frac{a^3}{3} + \lambda_2\frac{a^4}{4}\right] + \text{t.o.s.} \]
C'est **exactement l'énergie (27) de la barre rigide**, avec \(L \to m\), \(C_2 \to \lambda_1\), \(C_3 \to \lambda_2\). C'est la promesse de la diapo 21 (« toute structure se comporte comme l'un de ces modèles près du seuil »), cette fois démontrée.

**L'équation d'amplitude.** On écrit que l'amplitude descend la pente de \(\tilde P\) :
\[ \frac{da}{dt} = -\frac{1}{m}\,\frac{\partial\tilde P}{\partial a} = (\lambda - \lambda_c)\,a - \lambda_1 a^2 - \lambda_2 a^3 + \text{t.o.s.} \]
C'est l'équation de Landau (17) ou (18), avec \(C_2 = \lambda_1\) et \(C_3 = \lambda_2\).

:::box
**Ce que dit et ne dit pas ce « temps »**

- Pour une structure élastique, le vrai mouvement a de l'inertie : \(\mu\,\ddot a = -\partial\tilde P/\partial a\) (avec \(\mu > 0\) une masse ramenée sur le mode), comme la barre (25). L'équation du premier ordre ci-dessus est la version « qui descend la pente sans élan ». C'est la dynamique réelle quand la dissipation domine, comme dans les fluides d'où vient l'équation de Landau.
- Les deux versions ont **les mêmes équilibres** (\(\partial\tilde P/\partial a = 0\)) et **le même verdict de stabilité** : stable \(\iff\) creux de \(\tilde P\). Seule la manière de revenir change : retour monotone au premier ordre, oscillation autour du creux avec inertie et sans amortissement.
- Pour un système **non conservatif** (charge suiveuse, convection), il n'y a pas de \(\tilde P\) : on obtient encore une équation d'amplitude, mais à partir des équations du mouvement, pas de l'énergie (voir la fiche ch. 2, § 7).
- Si deux modes deviennent critiques à la même charge (mode **double**), une seule amplitude ne suffit pas : il faut deux amplitudes couplées.
:::

[[sim:ibland]]

### A.4 Chaque critère de Koiter est une étape de l'analyse de Landau

[AJOUT] On compare, ligne par ligne, ce que fait le § 7 sur l'énergie et ce que fait le § 6.1 sur l'équation d'amplitude. Le lien est toujours le même : **la pente de \(da/dt\) en un équilibre vaut \(-\tilde P''/m\)**. Creux d'énergie (\(\tilde P'' > 0\)) \(\iff\) perturbation qui s'amortit.

| Koiter (§ 7) | Équation d'amplitude (§ 6.1) | Pourquoi c'est la même chose |
|---|---|---|
| Stabilité de \(u = 0\) : signe de \(P_2\) ; dans la direction du mode, \(P_2(u_1) \approx (\lambda - \lambda_c)P'_2(u_1)\), positif si \(\lambda < \lambda_c\) | (20) : \(da/dt = (\lambda - \lambda_c)\,a\), stable si \(\lambda < \lambda_c\) | \(\tilde P''(0) = -m(\lambda - \lambda_c)\), donc le coefficient \((\lambda - \lambda_c)\) de (20) vaut \(-\tilde P''(0)/m\) |
| Les autres directions : \(P_2 > 0\) sur \(W\) (hypothèse) | Elles n'apparaissent pas | Elles sont raides, s'ajustent (\(w = a^2 U_2\)) et ne laissent qu'une trace : \(-P_2(U_2)\) dans \(\lambda_2\) |
| Bifurcation : \(\exists u_1 \neq 0\), \(P_{1,1}(u_1, \delta u) = 0\ \forall\delta u\), \([K]\) singulière | Le coefficient linéaire \(\lambda - \lambda_c\) s'annule | Le terme en \(a^2\) de \(\tilde P\) disparaît : \(\lambda = \lambda_c\) |
| Branche (38) : \(\lambda - \lambda_c = a\lambda_1 + a^2\lambda_2\) | Branche (19) : \(a_{II} = (\lambda - \lambda_c)/C_2\) ou \(a_{II}^2 = (\lambda - \lambda_c)/C_3\) | \(\partial\tilde P/\partial a = 0\), avec \(C_2 = \lambda_1\), \(C_3 = \lambda_2\) |
| Type : \(\lambda_1 \neq 0\) asymétrique ; \(\lambda_1 = 0\), signe de \(\lambda_2\) | Type : (18) avec \(C_2\), ou (17) avec le signe de \(C_3\) | Même nombre, même rôle |
| Stabilité de la branche bifurquée : signe de \(\tilde P''\) sur la branche | (21) : \(db/dt = -2(\lambda - \lambda_c)\,b\) ou \(-(\lambda - \lambda_c)\,b\) | Voir le calcul ci-dessous |

[AJOUT] Le dernier point, calculé. \(\tilde P''(a) = m\left[-(\lambda - \lambda_c) + 2\lambda_1 a + 3\lambda_2 a^2\right]\).

- Cas symétrique (\(\lambda_1 = 0\)), sur la branche \(\lambda - \lambda_c = \lambda_2 a^2\) : \(\tilde P'' = 2m\lambda_2 a^2 = 2m(\lambda - \lambda_c)\). Pente de \(da/dt\) : \(-\tilde P''/m = -2(\lambda - \lambda_c)\). C'est (21), facteur 2 compris.
- Cas asymétrique, sur la branche \(\lambda - \lambda_c = \lambda_1 a\) : \(\tilde P'' = m\lambda_1 a = m(\lambda - \lambda_c)\). Pente : \(-(\lambda - \lambda_c)\). C'est (21) pour (18).

Le principe d'échange de stabilité (diapo 24) est donc la traduction, sur l'équation d'amplitude, du fait qu'en \(\lambda_c\) le creux de \(\tilde P\) passe d'une branche à l'autre.

**Et les défauts ?** Pour la barre, le défaut ajoute le terme \(-\lambda_c a_0\) dans (28) et (29), c'est-à-dire un terme du premier degré en \(a\) dans l'énergie. [AJOUT, hors poly] Dans le cadre général, un petit défaut qui a une composante sur le mode fait la même chose au premier ordre : il ajoute à \(\tilde P\) un terme proportionnel à \(a\) et à la taille du défaut. D'où les mêmes formes (28), (29) et les mêmes lois \(\lambda_m(a_0)\) en puissance \(2/3\) ou \(1/2\).

:::box
**À retenir**

- Sous les conditions de A.1 (conservatif, mode simple, autres directions raides, \(P'_2(u_1) \neq 0\)), toute la structure se réduit à une énergie à une variable \(\tilde P(a, \lambda) = m\left[-(\lambda - \lambda_c)a^2/2 + \lambda_1 a^3/3 + \lambda_2 a^4/4\right]\) : celle de la barre.
- L'équation d'amplitude est \(da/dt = -\frac{1}{m}\partial\tilde P/\partial a = (\lambda - \lambda_c)a - \lambda_1 a^2 - \lambda_2 a^3\) : \(C_2 = \lambda_1\), \(C_3 = \lambda_2\).
- Critère d'énergie \(\iff\) signe du coefficient linéarisé ; critère de bifurcation \(\iff\) ce coefficient s'annule ; (42), (44) \(\iff\) \(C_2\), \(C_3\) ; stabilité des branches \(\iff\) (21). Le pont : pente de \(da/dt = -\tilde P''/m\).
:::

## Vérification des connaissances

:::qcm Vérification — chapitre 2 en profondeur
1. Pourquoi un modèle linéaire \([K]\{u\} = \{f\}\) ne peut-il pas prédire le flambage ?
a) Parce que \([K]\) est toujours symétrique
b) Parce que, si \([K]\) est inversible, la solution est unique et proportionnelle à la charge
c) Parce qu'il néglige la gravité
d) Parce qu'il est écrit sur \(\Omega\)
= b · Flambage = perte d'unicité ; un modèle linéaire n'a qu'une solution (diapo 4).
2. Une règle tourne de 30° sans se déformer. Que donnent \(\varepsilon\) et \(\gamma\) ?
a) \(\varepsilon = 0\) et \(\gamma = 0\)
b) \(\varepsilon_{11} \approx -0{,}13\) et \(\gamma = 0\)
c) \(\varepsilon = 0\) et \(\gamma_{11} \approx -0{,}13\)
d) Les deux valent \(-0{,}13\)
= b · \(\varepsilon_{11} = \cos\theta - 1\) voit une déformation fictive ; \({}^tRR = 1\) donne \(\gamma = 0\).
3. Quel tenseur des contraintes est symétrique et défini sur \(\Omega_0\) ?
a) \(\sigma\)
b) \(T\)
c) \(S = F^{-1}T\)
d) \(F\)
= c · Piège : \(T\) est sur \(\Omega_0\) mais non symétrique ; seul \(S\) réunit les deux.
4. Dans le PPV, pourquoi le « pour tout \(\delta u\) » est-il essentiel ?
a) Il rend l'écriture intégrale équivalente à l'équation locale
b) Il assure la symétrie de \(\sigma\)
c) Il supprime les conditions aux limites
d) Il rend le matériau hyperélastique
= a · Si \(\int R\cdot\delta u = 0\) pour tout \(\delta u\), alors \(R = 0\) partout.
5. Quel couple (contrainte, déformation) la suite du cours utilise-t-elle pour \(P_{int}\) ?
a) \((\sigma, \delta\varepsilon)\) sur \(\Omega\)
b) \((T, \nabla_X\delta u)\) sur \(\Omega_0\)
c) \((S, \delta\gamma)\) sur \(\Omega_0\)
d) \((F, \delta\gamma)\)
= c · \(P_{int} = -\int_{\Omega_0} S:\delta\gamma\,d\Omega_0\).
6. Que garantit l'hyperélasticité \(S = \partial w/\partial\gamma\) ?
a) \(P_{int}(\delta u) = -\delta W\)
b) L'unicité de l'équilibre
c) La symétrie de \(T\)
d) Des petites déformations
= a · La puissance intérieure devient la variation d'une énergie (propriété (a), éq. (6)).
7. Un trombone qu'on plie reste plié. Pourquoi sort-il du cadre de l'énergie potentielle ?
a) Il est trop rigide
b) Aucune fonction \(w\) ne le décrit : le résultat dépend du chemin (plasticité)
c) Il est incompressible
d) Il tourne trop
= b · Sans \(w\), pas de \(W\), donc pas de \(P\).
8. Pourquoi une pression « suiveuse » empêche-t-elle en général d'écrire \(\delta P = 0\) ?
a) Elle est trop grande
b) Elle dépend de \(u\), donc \(P_{ext}\) n'est plus la variation d'un potentiel
c) Elle est nulle sur \(\partial\Omega_u\)
d) Elle rend \(S\) non symétrique
= b · Il faut des charges mortes pour avoir (16).
9. En élasticité linéaire, \(P\) est strictement convexe. Conséquence ?
a) Plusieurs équilibres
b) Un équilibre unique : pas de flambage
c) Un équilibre toujours instable
d) Pas d'équilibre
= b · Un bol n'a qu'un fond (diapo 20).
10. Pour la barre rigide avec un ressort parfaitement linéaire (\(K_2 = K_3 = 0\)), que vaut \(C_3\) ?
a) 0
b) \(\lambda_c/6 > 0\)
c) \(-\lambda_c/6\)
d) \(K_1/L\)
= b · Le \(\sin a = a - a^3/6\) seul crée la non-linéarité : bifurcation symétrique stable.
11. Sur la branche bifurquée de (17), la linéarisation donne \(db/dt = -2(\lambda-\lambda_c)b\). D'où vient le 2 ?
a) De \((\lambda-\lambda_c) - 3C_3a_{II}^2\) avec \(C_3a_{II}^2 = \lambda - \lambda_c\)
b) D'une convention du poly
c) De l'identité d'Euler
d) Du défaut \(a_0\)
= a · \((\lambda-\lambda_c) - 3(\lambda-\lambda_c) = -2(\lambda-\lambda_c)\).
12. Avec \(\lambda_c = 1\), \(C_3 = -1\) et un défaut \(a_0 = 0{,}01\) rad, combien perd-on de charge d'après (32) ?
a) Environ 1 %
b) Environ 9 %
c) Environ 30 %
d) Rien, la bifurcation est stable
= b · \(3\times(0{,}005)^{2/3} \approx 0{,}088\).
13. Pourquoi les tout premiers défauts coûtent-ils le plus cher ?
a) Parce que \(\lambda_m(a_0)\) varie en \(a_0^{2/3}\) (ou \(a_0^{1/2}\)) : pente infinie en 0
b) Parce que \(\lambda_m\) est linéaire en \(a_0\)
c) Parce que \(C_3\) dépend de \(a_0\)
d) Parce que la bifurcation devient asymétrique
= a · Exposant inférieur à 1 : pente infinie à l'origine.
14. Critère de l'énergie : l'équilibre \(u = 0\) est en stabilité neutre si…
a) \(P_2(u) > 0\) pour tout \(u \neq 0\)
b) \(P_2(u) \geq 0\) pour tout \(u\) et \(P_2(u_1) = 0\) pour un \(u_1 \neq 0\)
c) \(P_2(u) < 0\) pour un \(u\)
d) \(P_1 = 0\)
= b · Alors \(P_{1,1}(u_1,\delta u) = 0\) pour tout \(\delta u\) (35).
15. En dimension finie, que signifie une valeur propre nulle de \([K(\lambda)]\) ?
a) La structure casse
b) La raideur s'annule dans la direction du vecteur propre : c'est le mode de flambage, et \(\lambda = \lambda_c\)
c) La charge est nulle
d) La structure est asymétrique
= b · Condition nécessaire de bifurcation (diapo 45).
16. Dans le cadre de Koiter, que permet de conclure \(\lambda_1 \neq 0\) ?
a) Bifurcation asymétrique
b) Symétrique stable
c) Symétrique instable
d) Pas de bifurcation
= a · \(\lambda_1 \propto P_3(u_1)\) (42).
17. Pourquoi cherche-t-on \(\lambda(a)\) plutôt que \(u(\lambda)\) ?
a) Par habitude
b) Dans le cas symétrique, la branche a une tangente verticale : \(a\) ne se développe pas en puissances de \(\lambda - \lambda_c\)
c) Parce que \(\lambda\) est inconnu
d) Pour éviter le défaut
= b · \(\lambda - \lambda_c = C_3a^2\) se développe bien en \(a\).
18. Pour la barre rigide, que donnent (42) et (44) ?
a) \(\lambda_1 = C_3\), \(\lambda_2 = C_2\)
b) \(\lambda_1 = C_2\), \(\lambda_2 = C_3\)
c) \(\lambda_1 = 0\), \(\lambda_2 = 0\)
d) \(\lambda_1 = K_1\), \(\lambda_2 = K_2\)
= b · On retrouve (26) : \(\lambda - \lambda_c = C_2a + C_3a^2\).
19. Dans l'annexe, comment s'obtient l'équation d'amplitude à partir de Koiter ?
a) On néglige toutes les directions sauf le mode, sans justification
b) Les directions raides s'ajustent (\(w = a^2U_2\)), il reste une énergie \(\tilde P(a)\) à une variable, et \(da/dt = -\frac{1}{m}\partial\tilde P/\partial a\)
c) On linéarise (34)
d) On pose \(\lambda_1 = \lambda_2 = 0\)
= b · Les autres directions ne disparaissent pas : elles laissent \(-P_2(U_2)\) dans \(\lambda_2\).
20. Quel est le lien entre \(C_2\), \(C_3\) de l'équation d'amplitude et le calcul de Koiter ?
a) \(C_2 = \lambda_2\), \(C_3 = \lambda_1\)
b) \(C_2 = \lambda_1\), \(C_3 = \lambda_2\)
c) Aucun
d) \(C_3 = P_4(u_1)\)
= b · Coefficients (42) et (44).
21. Pourquoi l'analyse de stabilité sur l'équation d'amplitude donne-t-elle le même verdict que le critère d'énergie ?
a) Par hasard
b) Parce que la pente de \(da/dt\) en un équilibre vaut \(-\tilde P''/m\) avec \(m > 0\)
c) Parce que \(P_2\) est toujours positif
d) Parce que le système est linéaire
= b · Creux d'énergie ⇔ perturbation amortie.
22. Laquelle de ces situations sort du cadre de la réduction de l'annexe ?
a) Une poutre sous charge morte
b) Deux modes critiques à la même charge
c) Un ressort non linéaire
d) Un défaut petit
= b · Mode double : il faut deux amplitudes couplées.
:::
