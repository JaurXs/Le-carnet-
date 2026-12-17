# Chapitre 4 : flambage des plaques

*Instabilités et bifurcations des structures minces · N. Damil · fiche*

:::box
**Où on va**

*Première lecture : lis seulement les encadrés « Première lecture » de chaque partie, puis les Pièges. Les « Détails » repliés sont à retrouver dans tes docs le jour de l'examen, pas à apprendre.*

[AJOUT] Le chapitre refait pour une plaque ce que le chapitre 3 fait pour une poutre. Il se déroule en quatre temps : un modèle de plaque non linéaire (les **équations de von Kármán**), ses conditions aux limites, son énergie potentielle, puis le calcul de la charge de flambage d'une plaque comprimée dans son plan. La séance de synthèse 6 (cas d'étude 2) applique tout cela à une plaque rectangulaire appuyée.
:::

## 1. Le modèle de plaque (4.1)

:::box
**Première lecture**

L'**idée** : une plaque mince se décrit par sa surface moyenne. Tout se ramène à la **flèche** \(w(x_1,x_2)\) (le déplacement hors plan) et aux déplacements dans le plan.

**Ce qui te sert** : trois notations, pour lire la suite.
- \(N_{\alpha\beta}\) : efforts de **membrane**, en N/m, qui compriment ou tendent la plaque dans son plan ;
- \(M_{\alpha\beta}\) : **moments** de flexion ;
- le terme \(\tfrac12 w_{,\alpha}w_{,\beta}\) dans l'allongement : la non-linéarité qui rend le flambage possible, le même rôle que \(v'^2/2\) pour la poutre.

**Quand** : presque jamais à refaire à l'examen. Les hypothèses H1 à H4 et les formules (4) à (9) sont dans le cours, diapos 2 à 6.
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapos 2 à 5. Une **plaque mince** est un solide plat d'épaisseur \(h\) petite devant ses autres dimensions : \(\Omega_0 = \omega \times\, ]-\frac h2, \frac h2[\), où \(\omega\) est la surface moyenne. Hypothèses :

- **H1** : plaque mince ;
- **H2** : efforts faibles ou nuls sur les faces \(x_3 = \pm h/2\) ;
- **H3** : petites déformations, élasticité isotrope ;
- **H4** : rotations faibles autour de \(Ox_3\), **modérées** autour de \(Ox_1\) et \(Ox_2\).

Conséquences :

- **contraintes planes** : \(S_{i3} = 0\) (1) ;
- **Love-Kirchhoff** (3) : \(u_3 = w(x_1,x_2)\) et \(u_\alpha = u_\alpha(x_1,x_2) - x_3\,w_{,\alpha}\). Un segment perpendiculaire à la surface moyenne le reste. Les indices grecs \(\alpha, \beta\) valent 1 ou 2, et \(w_{,\alpha} = \partial w/\partial x_\alpha\) ;
- **déformations** (4)-(7) :
\[ \gamma^{3D}_{\alpha\beta} = \gamma_{\alpha\beta} + x_3 K_{\alpha\beta},\quad \gamma_{\alpha\beta} = \varepsilon_{\alpha\beta} + \tfrac12 w_{,\alpha}w_{,\beta},\quad K_{\alpha\beta} = -w_{,\alpha\beta},\quad \varepsilon_{\alpha\beta} = \tfrac12(u_{\alpha,\beta} + u_{\beta,\alpha}) \]

\(\gamma_{\alpha\beta}\) est l'allongement de la surface moyenne, avec le terme non linéaire \(\frac12 w_{,\alpha}w_{,\beta}\) (même rôle que \(v'^2/2\) pour la poutre). \(K_{\alpha\beta}\) est la courbure.

[COURS] Diapo 6. Les **efforts** sont intégrés dans l'épaisseur :
\[ N_{\alpha\beta} = \int_{-h/2}^{h/2} S_{\alpha\beta}\,dx_3\ \ \text{(8, efforts de membrane)},\qquad M_{\alpha\beta} = \int_{-h/2}^{h/2} x_3 S_{\alpha\beta}\,dx_3\ \ \text{(9, moments)} \]
\[ P_{int}(\delta u) = -\int_\omega \big(N_{\alpha\beta}\,\delta\gamma_{\alpha\beta} + M_{\alpha\beta}\,\delta K_{\alpha\beta}\big)\,d\omega \]
:::

## 2. Équilibre et comportement

:::box
**Première lecture**

L'**idée** : l'équilibre hors plan d'une plaque, c'est « la flexion résiste, la compression pousse à fléchir » :
\[ -D\Delta^2 w + (N_{\alpha\beta}\,w_{,\alpha})_{,\beta} = 0 \]

**Ce qui te sert** :
- \(D\) est la **rigidité de flexion**, elle grandit comme \(h^3\). Sa valeur est en diapo 8, formule (13) : à recopier, pas à apprendre ;
- le terme \((N_{\alpha\beta} w_{,\alpha})_{,\beta}\) est celui qui fait flamber. C'est l'analogue du \(-Nv''\) de la poutre.

**Quand** : chaque fois qu'on te demande d'où vient l'équation de flambage d'une plaque.
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapos 7-8. Le PPV donne les équilibres transversal (10) et dans le plan (11) :
\[ M_{\alpha\beta,\alpha\beta} + (N_{\alpha\beta}\,w_{,\alpha})_{,\beta} + f_3 = 0 \qquad (10),\qquad\qquad N_{\alpha\beta,\beta} + f_\alpha = 0 \qquad (11) \]
\[ N_{\alpha\beta} = \frac{Eh}{1-\nu^2}\big((1-\nu)\gamma_{\alpha\beta} + \nu\gamma_{\lambda\lambda}\delta_{\alpha\beta}\big)\ (12),\qquad M_{\alpha\beta} = \frac{Eh^3}{12(1-\nu^2)}\big((1-\nu)K_{\alpha\beta} + \nu K_{\lambda\lambda}\delta_{\alpha\beta}\big)\ (13) \]
\(C = \frac{Eh}{1-\nu^2}\) est la rigidité de membrane, \(D = \frac{Eh^3}{12(1-\nu^2)}\) la **rigidité de flexion**. On en tire \(M_{\alpha\beta,\alpha\beta} = -D\Delta^2 w\), d'où
\[ -D\Delta^2 w + (N_{\alpha\beta}\,w_{,\alpha})_{,\beta} + f_3 = 0 \]
Les équations (4) à (13) forment le **modèle de von Kármán**. Sans les termes non linéaires, c'est le modèle de **Kirchhoff** (plaque linéaire).

[EXPLICATION] \((N_{\alpha\beta} w_{,\alpha})_{,\beta}\) est le terme qui fait flamber. C'est l'analogue de \(-Nv''\) chez la poutre : un effort de membrane appliqué sur une plaque déjà inclinée de \(w_{,\alpha}\) a une composante perpendiculaire.
:::

## 3. La fonction d'Airy et les équations de von Kármán

:::box
**Première lecture**

L'**idée** : on remplace les trois efforts \(N_{11}, N_{22}, N_{12}\) par une seule fonction \(F\) (fonction d'Airy). On obtient deux équations couplées en \(w\) et \(F\) : l'équilibre et la compatibilité. Ce sont les **équations de von Kármán**.

**Ce qui te sert** : savoir que \(F\) décrit la **membrane**, et que le crochet \([\cdot,\cdot]\) couple flexion et membrane.

**Quand** : pas pour calculer la charge critique. Elles servent **après** le flambage (partie 8), pour trouver la membrane \(F_2\) qui rend la plaque stable.
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapo 9. Sans force dans le plan (\(f_\alpha = 0\)), l'équilibre (11) est satisfait automatiquement si on écrit les efforts avec une **fonction de contraintes** \(F(x_1,x_2)\), dite fonction d'Airy :
\[ N_{11} = F_{,22},\qquad N_{22} = F_{,11},\qquad N_{12} = -F_{,12} \]
On obtient deux équations non linéaires en \(w\) et \(F\), les **équations de von Kármán** :
\[ D\Delta^2 w - [F,w] + f_3 = 0,\qquad \frac{1}{Eh}\Delta^2 F + \frac12[w,w] = 0,\qquad [F,G] = F_{,11}G_{,22} + F_{,22}G_{,11} - 2F_{,12}G_{,12} \]
La première est l'équilibre, la seconde la **compatibilité** (les déformations de membrane doivent venir d'un vrai déplacement). \([\cdot,\cdot]\) s'appelle le **crochet**.

[AJOUT] Le signe devant \(f_3\) dépend de la convention d'orientation. Il ne joue aucun rôle ici : dans tous les problèmes de flambage du cours, \(f_3 = 0\).
:::

## 4. Conditions aux limites (4.2)

:::box
**Première lecture**

L'**idée** : les conditions au bord décident quels modes sont permis.

**Ce qui te sert** (le tableau est dans le cours, diapos 10-11) :
- **appui simple** sur un bord droit : \(w = 0\) et \(\Delta w = 0\) (conditions de Navier) ;
- **encastrement** : \(w = 0\) et \(\partial w/\partial\nu = 0\).

**Quand** : au moment de choisir la forme du mode. Avec quatre bords appuyés, les sinus \(\sin\frac{m\pi x}{L}\sin\frac{n\pi y}{b}\) vérifient tout, ce qui rend le calcul faisable à la main (partie 7).
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapos 10-11 (\(\nu\) est la normale extérieure au bord) :

| Bord | Conditions |
|---|---|
| encastrement | \(u_\alpha = 0\), \(w = 0\), \(\partial w/\partial\nu = 0\) |
| appui simple | \(N_{\alpha\beta}\nu_\beta = 0\), \(w = 0\), \(M_{\alpha\beta}\nu_\alpha\nu_\beta = 0\) |
| appui simple sur un bord droit \(y = 0\) | \(w = 0\) et \(w_{,yy} = 0\) |

[COURS] Séance 6, réponse 4.3 : sur un bord droit appuyé, \(w = 0\) le long du bord, donc sa dérivée seconde **tangentielle** est nulle aussi. Le moment nul impose alors la dérivée seconde **normale** nulle. D'où les **conditions de Navier** sur les quatre bords : \(w = 0\) et \(\Delta w = 0\).
:::

## 5. L'énergie potentielle (4.3)

:::box
**Première lecture**

L'**idée** : comme au chapitre 2, l'équilibre est le point où l'énergie potentielle \(P(w,F)\) est stationnaire, \(\delta P = 0\).

**Ce qui te sert** : ce n'est pas une formule à manipuler, c'est le point de départ de la méthode de la partie 6. L'expression (14) est dans le cours, diapos 12 à 17.

**Quand** : si une question demande « écrire l'énergie » ou « retrouver les équations par \(\delta P = 0\) ».
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapos 12 à 17. À partir d'une fonctionnelle mixte, en éliminant \(M\) puis les déplacements dans le plan, on obtient pour une plaque appuyée ou encastrée chargée dans son plan :
\[ P(w,F) = E_{fl}(w) - \frac12\int_\omega [F,w]\,w\,d\omega - \frac{1}{2Eh}\int_\omega (\Delta F)^2\,d\omega \qquad (14) \]
où \(E_{fl}(w)\) est l'énergie de flexion. \(\delta P = 0\) redonne les équations de von Kármán (15).

[AJOUT] Le poly écrit \(E_{fl} = \frac D2\int((\Delta w)^2 - 4(1-\nu)[w,w])\,d\omega\). Avec la définition du crochet, la forme habituelle est \(-(1-\nu)[w,w]\), comme le donne aussi la diapo 16. C'est sans importance pour le flambage : pour un rectangle avec \(w = 0\) au bord, \(\int[w,w]\,d\omega = 0\) (diapo 20).

[COURS] Conditions sur \(F\) (diapo 15) : si le bord est libre d'efforts dans le plan (\(N_{\alpha\beta}\nu_\beta = 0\)), alors \(F = \partial F/\partial\nu = 0\). Pour une compression uniforme \(\lambda\) selon \(x_1\), on pose \(F = -\lambda x_2^2/2 + f\), avec \(f = \partial f/\partial\nu = 0\) au bord.
:::

## 6. Flambage d'une plaque comprimée (4.4)

:::box
**Première lecture**

L'**idée** : c'est la **méthode** du chapitre 2, appliquée à la plaque, en trois temps.
1. **État fondamental** : la plaque reste plane, \(w = 0\), simplement comprimée par \(\lambda\) (en N/m).
2. On garde l'énergie à l'ordre 2, \(P_2\). Le terme \(-\frac\lambda2\int (w_{,1})^2\) est l'énergie que la compression libère quand la plaque se courbe.
3. \(\delta P_2 = 0\) donne l'**équation de flambage** (17), un problème aux valeurs propres en \(\lambda\) :
\[ D\Delta^2 w + \lambda\,\frac{\partial^2 w}{\partial x_1^2} = 0 \]

**Quand** : c'est l'équation que tu résous dans tout exercice de charge critique de plaque. Les étapes du calcul sont dans le cours, diapos 18 à 20.
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapo 18. **État fondamental** : la plaque reste plane (\(w = 0\)), donc \(\Delta^2 F = 0\) avec les efforts du bord. C'est un problème d'**élasticité plane**. Exemple : \(F^0 = -\lambda x_2^2/2\), \(N^0 = \begin{pmatrix}-\lambda & 0\\ 0 & 0\end{pmatrix}\), compression uniforme \(\lambda\) (en N/m) selon \(x_1\).

[COURS] Diapo 19. On pose \(f = F - F^0\). L'énergie devient \(P = P_2 + P_3\) (16) :
\[ P_2 = E_{fl}(w) - \frac\lambda2\int_\omega (w_{,1})^2\,d\omega - \frac{1}{2Eh}\int_\omega(\Delta f)^2\,d\omega,\qquad P_3 = -\frac12\int_\omega [f,w]\,w\,d\omega \]
Le terme \(-\frac\lambda2\int (w_{,1})^2\) est l'énergie que la compression libère quand la plaque se courbe : c'est lui qui fait chuter \(P_2\).

[COURS] Diapo 20. **Charge de flambage** : \(\delta P_2 = 0\). La variation en \(f\) donne \(\Delta^2 f_1 = 0\) avec \(f_1 = \partial f_1/\partial\nu = 0\), donc \(f_1 = 0\). La variation en \(w\) donne le problème aux valeurs propres :
\[ D\Delta^2 w_1 + \lambda\,\frac{\partial^2 w_1}{\partial x_1^2} = 0,\qquad w_1 = 0 \text{ sur } \partial\omega,\quad \text{et } \frac{\partial w_1}{\partial\nu} = 0 \text{ (encastrement) ou } \Delta w_1 = 0 \text{ (appui simple)} \qquad (17) \]
:::

## 6 bis. Poutre et plaque : pourquoi passer par l'énergie ?

:::box
**Où on va**

*Transition ajoutée.* Pour la poutre, on trouve l'équation de flambage en écrivant l'équilibre à la main. Pour la plaque, le cours passe par \(P_2\). Cette partie explique pourquoi, et montre que \(P_2\) joue le même rôle dans les deux cas.
:::

[AJOUT] **La poutre.** On écrit l'équilibre sur la poutre déjà fléchie. L'équilibre axial donne tout de suite un effort normal constant, \(N = -P\). Avec la loi \(M = EI\,v''\), l'équilibre des moments donne
\[ EI\,v'''' + P\,v'' = 0 \]
Les conditions aux limites donnent alors les modes et la charge critique. C'est rapide, parce que la flexion ne modifie pas l'effort normal.

[AJOUT] **La plaque.** L'équation équivalente existe : c'est l'équilibre (10) de la partie 2, où l'on met les efforts de membrane de l'état plan, \(N^0_{\alpha\beta}\) :
\[ D\Delta^2 w = N^0_{\alpha\beta}\,w_{,\alpha\beta}, \quad\text{soit, pour } N^0_{11} = -\lambda : \quad D\Delta^2 w + \lambda\,w_{,11} = 0 \quad (17) \]
Mais pour l'écrire, il faut d'abord savoir que les efforts de membrane **restent** égaux à \(N^0\) quand la plaque fléchit. Dans une plaque, flexion et membrane sont couplées (les deux équations de von Kármán, en \(w\) et \(F\)). Il faut donc montrer que la perturbation de membrane \(f_1\) est nulle au premier ordre. La voie énergie le fait toute seule : la variation de \(P_2\) en \(f\) donne \(f_1 = 0\) (partie 6, diapo 20).

[AJOUT] **Le même outil pour les deux.** \(P_2\) n'est pas seulement l'énergie de compression. C'est l'énergie de flexion **moins** l'énergie que la compression libère quand la structure fléchit :
\[ \text{poutre : } P_2 = \tfrac12\int_0^l \big(EI\,v''^2 - P\,v'^2\big)\,dx,\qquad \text{plaque : } P_2 = E_{fl}(w) - \tfrac{\lambda}{2}\int_\omega (w_{,1})^2\,d\omega \]
(pour la plaque, avec \(f = 0\)). Dans les deux cas, \(P_2\) sert à deux choses à la fois :

- **son signe** : si \(P_2 > 0\) pour toute déformée admissible, la forme droite ou plane est stable ;
- **sa stationnarité** : \(\delta P_2 = 0\) donne l'équation de flambage. Pour la poutre, on retrouve exactement \(EI\,v'''' + P\,v'' = 0\). Cette équation a une solution non nulle (le mode) à la plus petite charge où \(P_2\) cesse d'être positive : c'est la charge critique.

Les deux voies, équilibre écrit à la main et \(\delta P_2 = 0\), donnent donc la même équation. Pour la poutre, l'équilibre est plus court ; pour la plaque, l'énergie est plus courte.

[[sim:ibp2]]

:::box
**À retenir**

- Poutre comme plaque : le signe de \(P_2\) dit si la forme droite ou plane est stable, et \(\delta P_2 = 0\) donne l'équation de flambage. Les conditions aux limites fixent ensuite le mode et la charge seuil.
- Poutre : l'équilibre écrit à la main donne vite \(EI\,v'''' + P\,v'' = 0\), car l'effort normal reste \(-P\).
- Plaque : l'équation (17) est aussi un équilibre, mais il faut prouver que la membrane ne change pas au premier ordre (\(f_1 = 0\)). L'énergie le règle sans calcul en plus : c'est pour ça que le cours passe par \(P_2\).
- Sans le terme non linéaire \(\tfrac12 w_{,\alpha}w_{,\beta}\), aucun flambage n'est possible.
:::

:::corrige Facultatif : théorie linéaire, Cauchy et Piola-Kirchhoff
[AJOUT] **En théorie linéaire** (petits déplacements, petites rotations), on confond la pièce déformée et la pièce non déformée. À cet ordre, Cauchy, PK1 et PK2 sont égaux, donc la question « quelle contrainte ? » ne se pose plus. Surtout, on garde seulement \(\varepsilon_{\alpha\beta}\) et on perd le terme \(\tfrac12 w_{,\alpha}w_{,\beta}\). Les équations deviennent linéaires : sous une charge dans le plan, \(w = 0\) est la seule solution. **Aucun flambage ne peut apparaître.**

[AJOUT] **Ce que font PK1 et PK2.** Ils réécrivent l'équilibre **exactement** sur la configuration de référence \(\Omega_0\), connue d'avance : \(\mathrm{Div}(F\cdot S) + f_0 = 0\) sur \(\Omega_0\), avec \(F\) le gradient de la transformation et \(S = D:\gamma\) (loi simple, avec Green-Lagrange \(\gamma\)). Cette réécriture **ne rend pas** les équations linéaires : la non-linéarité reste dans \(F\) et dans \(\gamma\). Elle facilite le calcul parce qu'on intègre sur un domaine fixe.

[AJOUT] **Pas besoin de grands déplacements.** Pour le flambage, il suffit de garder le terme quadratique des rotations (rotations modérées, hypothèse H4). Linéarisé autour de l'état précontraint \(N^0\), il donne exactement le terme \(N^0_{\alpha\beta}\,w_{,\alpha\beta}\), celui qui fait flamber.
:::

## 7. La plaque rectangulaire appuyée (séance 6, cas d'étude 2)

:::box
**Première lecture**

L'**idée** : c'est la partie qui sert en exercice. On met le mode en sinus dans (17), et on lit la charge critique.

**La démarche** :
1. Mode \(w = W\sin\frac{m\pi x}{L}\sin\frac{n\pi y}{b}\), avec \(m\) demi-ondes dans la longueur et \(n\) dans la largeur.
2. On obtient \(\lambda_{mn} = \frac{\pi^2 D}{b^2}k_{mn}\). La formule de \(k\) est juste en dessous : à recopier, pas à apprendre.
3. On prend \(n = 1\), et pour \(m\) l'entier voisin de \(\alpha = L/b\) qui donne le plus petit \(k\).
4. Pour une plaque longue, \(k \to 4\). La contrainte est \(\sigma_c = \lambda_c/h\).

**À comprendre** : \(\sigma_c\) varie comme \((h/b)^2\). Une plaque deux fois plus mince flambe sous une contrainte quatre fois plus faible.
:::

[COURS] Plaque \(L \times b\), comprimée par \(\lambda\) selon \(x\) (la longueur \(L\)), appuyée sur ses quatre bords. Les modes
\[ w_{mn} = W\sin\frac{m\pi x}{L}\,\sin\frac{n\pi y}{b} \]
vérifient \(w = 0\) et \(\Delta w = 0\) sur les quatre bords. \(m\) est le nombre de demi-ondes selon \(L\), \(n\) selon \(b\). En reportant dans (17) :
\[ \lambda_{mn} = D\frac{\big[(\frac{m\pi}{L})^2 + (\frac{n\pi}{b})^2\big]^2}{(\frac{m\pi}{L})^2} = \frac{\pi^2 D}{b^2}\,k_{mn},\qquad k_{mn} = \Big(\frac m\alpha + \frac{n^2\alpha}{m}\Big)^2,\qquad \alpha = \frac Lb \]

- \(k\) augmente avec \(n\), donc **\(n = 1\)** : une seule demi-onde dans la largeur.
- \(k_m = (\frac m\alpha + \frac\alpha m)^2\) est minimal pour \(m = \alpha\), où il vaut \(k = 4\). Comme \(m\) est entier, on compare les entiers voisins de \(\alpha\).
- \(\alpha = 1\) : \(m = 1\), \(k = 4\). \(\alpha = 1{,}5\) : \(k_1 = 4{,}694\) et \(k_2 = 4{,}340\), donc le mode (2,1). \(\alpha = 2\) : \(m = 2\), \(k = 4\).

[[img:docs/ib/plaque-k.png]]

[[img:docs/ib/plaque-modes.png]]

**Contrainte critique d'une plaque longue** (\(k \to 4\)) :
\[ \lambda_c = \frac{4\pi^2 D}{b^2},\qquad \sigma_c = \frac{\lambda_c}{h} = \frac{\pi^2 E}{3(1-\nu^2)}\Big(\frac hb\Big)^2 \]
**Application** (\(E = 210\) GPa, \(\nu = 0{,}3\), \(h = 4\) mm, \(L = 1{,}2\) m, \(b = 0{,}6\) m, donc \(\alpha = 2\)) : \(D = 1230{,}77\) N·m, \(\lambda_c \approx 134{,}97\) kN/m, \(\sigma_c \approx 33{,}74\) MPa. C'est très inférieur à la limite élastique de 355 MPa : la plaque flambe bien avant de plastifier. Comme \(\sigma_c \propto (h/b)^2\), diviser l'épaisseur par deux divise la contrainte critique par quatre.

## 8. Après le flambage (séance 6, questions 9 à 11)

:::box
**Première lecture**

L'**idée** : une fois flambée, la plaque **ne s'effondre pas**. En se bombant, elle étire sa surface moyenne, et cette membrane tendue porte de la charge en plus.

**Ce qui te sert** : la conclusion. La bifurcation est **symétrique**, avec \(\lambda_1 = 0\) et \(\lambda_2 > 0\) : elle est **supercritique et stable**. La formule de \(\lambda_2\) est juste en dessous ; ce qui compte, c'est son signe.

**Quand** : à chaque question du type « que se passe-t-il après le flambage ? » ou « comparer avec la poutre ».
:::

[COURS] Les équations sont inchangées par \(w \to -w\) : la bifurcation est **symétrique**, \(\lambda_1 = 0\) et \(\lambda = \lambda_c + a^2\lambda_2\). Le mode \(U_1 = (w_1, 0)\) est purement transversal. Au second ordre, \(w_2 = 0\) et la perturbation est **purement membranaire**, \(U_2 = (0, F_2)\), avec
\[ \Delta^2 F_2 = -\frac{Eh}{2}[w_1, w_1],\qquad \lambda_2 = \frac{2}{Eh}\,\frac{\int_\Omega(\Delta F_2)^2\,d\Omega}{\int_\Omega w_{1,x}^2\,d\Omega} > 0 \]
**La bifurcation est symétrique, supercritique et localement stable** : la charge continue d'augmenter avec l'amplitude. Si l'on change \(L/b\), il faut tout recalculer : le mode, \(\lambda_c\), \(F_2\) et \(\lambda_2\).

[AJOUT] C'est la grande différence avec la poutre : en se bombant, la plaque **étire** sa surface moyenne (\(F_2\)), et cette membrane tendue porte de la charge supplémentaire. Une plaque qui a flambé continue donc à résister ; une poutre, très peu.

:::box
**Pièges**

- \(\lambda\) est un effort **par unité de longueur** (N/m). La contrainte est \(\sigma = \lambda/h\).
- \(n = 1\) toujours, mais \(m\) dépend de \(\alpha\) : ne pas prendre \(m = 1\) par réflexe.
- Les conditions de Navier (\(w = 0\), \(\Delta w = 0\)) ne valent que pour l'**appui simple**. Encastrement : \(w = 0\), \(\partial w/\partial\nu = 0\).
- Ne pas confondre les conditions sur \(w\) (appui, encastrement) et celles sur \(F\) ou \(f\) (bord libre d'efforts dans le plan).
:::

:::qcm Vérification — chapitre 4
1. Que dit l'hypothèse de Love-Kirchhoff ?
a) L'épaisseur varie avec la charge
b) Un segment perpendiculaire à la surface moyenne reste droit et perpendiculaire après déformation
c) Les contraintes sont nulles dans le plan
d) La plaque est inextensible
= b · D'où \(u_\alpha = u_\alpha(x_1,x_2) - x_3 w_{,\alpha}\).
2. Quel terme des équations de plaque est responsable du flambage ?
a) \(D\Delta^2 w\)
b) \((N_{\alpha\beta}w_{,\alpha})_{,\beta}\), c'est-à-dire \([F,w]\)
c) \(f_3\)
d) \(\frac{1}{Eh}\Delta^2 F\)
= b · L'effort de membrane agissant sur une plaque inclinée, comme \(-Nv''\) chez la poutre.
3. Avec la fonction d'Airy, \(N_{11}\) vaut…
a) \(F_{,11}\)
b) \(F_{,22}\)
c) \(-F_{,12}\)
d) \(\Delta F\)
= b · \(N_{11} = F_{,22}\), \(N_{22} = F_{,11}\), \(N_{12} = -F_{,12}\).
4. Conditions de Navier sur un bord simplement appuyé ?
a) \(w = 0\), \(\partial w/\partial\nu = 0\)
b) \(w = 0\), \(\Delta w = 0\)
c) \(\Delta w = 0\), \(\Delta^2 w = 0\)
d) \(F = 0\), \(w = 0\)
= b · \(w = 0\) le long du bord annule la dérivée seconde tangentielle ; le moment nul annule la normale.
5. Plaque appuyée avec \(\alpha = L/b = 1{,}5\). Quel mode flambe ?
a) (1,1)
b) (2,1)
c) (1,2)
d) (2,2)
= b · \(k_1 \approx 4{,}694\), \(k_2 \approx 4{,}340\) : on prend le plus petit, donc \(m = 2\), \(n = 1\).
6. Si on divise l'épaisseur \(h\) par deux, la contrainte critique \(\sigma_c\)…
a) est divisée par deux
b) est divisée par quatre
c) est divisée par huit
d) ne change pas
= b · \(\sigma_c \propto (h/b)^2\).
7. Pourquoi une plaque garde-t-elle de la résistance après flambage, contrairement à une poutre ?
a) Parce que \(D\) augmente
b) Parce qu'en se bombant elle étire sa surface moyenne : la membrane tendue porte de la charge (\(\lambda_2 > 0\) notable)
c) Parce que la bifurcation est asymétrique
d) Parce que \(\lambda_c\) est plus grand
= b · Le second ordre est purement membranaire (\(F_2\)), et il est stabilisant.
:::
