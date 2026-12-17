# Chapitre 2 : élasticité non linéaire et bifurcation de l'équilibre

*Instabilités et bifurcations des structures minces · N. Damil · fiche (le document « profond » du chapitre est le PDF de 20 pages)*

:::box
**Où on va**

*Première lecture : lis seulement les encadrés « Première lecture » de chaque partie, puis les « À retenir ». Les « Détails » repliés sont à retrouver dans tes docs le jour de l'examen, pas à apprendre.*

[COURS] Diapo 2 : expliquer d'où vient la bifurcation dans les équations. La chaîne du chapitre :
\[ \text{non-linéarité} \to \text{perte d'unicité} \to \text{bifurcation} \to \text{flambage} \]
[AJOUT] Le chemin suivi : décrire les grandes déformations (§ 1) → écrire l'équilibre sous forme intégrale, le PPV (§ 2) → passer à l'énergie (§ 3-4) → étudier des modèles simples (§ 5) → cadre général de Koiter (§ 6).
:::

## 1. Décrire les grandes transformations

:::box
**Première lecture**

L'**idée** : quand une pièce tourne beaucoup, on ne peut plus confondre la forme avant et après. On mesure la déformation avec **Green-Lagrange** \(\gamma\), qui contient un terme **quadratique** \({}^t\nabla u\,\nabla u\).

**Ce qui te sert** : ce terme quadratique est **la** source du flambage. Sans lui, pas de bifurcation. Les trois contraintes (Cauchy, PK1, PK2) sont trois façons de compter la même force. Les définitions exactes sont dans le cours, diapos 6 à 10.

**Quand** : pour justifier qu'un modèle « linéaire » ne peut pas flamber.
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapos 6 à 10. On suit chaque point entre la **configuration initiale** \(\Omega_0\) (connue, position \(X\)) et la **configuration actuelle** \(\Omega\) (déformée, inconnue, position \(x\)). Le déplacement est \(u = x - X\). Le **gradient de la transformation** \(F = 1 + \nabla_X u\) dit comment un petit segment est étiré et tourné : \(dx = F\,dX\).

- **Déformation de Green-Lagrange** : \(\gamma = \frac12({}^tF F - 1) = \frac12(\nabla u + {}^t\nabla u + {}^t\nabla u\,\nabla u)\). Contrairement à \(\varepsilon\), elle vaut zéro pour une rotation pure. Le terme quadratique \({}^t\nabla u\,\nabla u\) est la source de la non-linéarité.
- **Contraintes** : \(\sigma\) (Cauchy) rapporte la force à la surface actuelle. \(T\) (Piola-Kirchhoff 1, non symétrique) la rapporte à la surface initiale. \(S = F^{-1}T\) (Piola-Kirchhoff 2) est symétrique et va avec \(\gamma\).

[AJOUT] **Erreur dans le poly, diapo 9** : on y lit \(S = \frac{1}{\det F}F^{-1}\sigma\,{}^tF^{-1}\). Le bon facteur est \(\det F\) : \(S = (\det F)\,F^{-1}\sigma\,{}^tF^{-1}\).

[AJOUT] **Même lettre pour deux objets** : le poly note \(\gamma\) l'accélération dans l'équation (3), et aussi la déformation. Ne confonds pas.

:::box
**Trois contraintes, trois usages**

[EXPLICATION]
- **Cauchy (\(\sigma\))** : la contrainte **réelle** dans le monde déformé (pour savoir si ça casse).
- **PK1 (\(T\) dans le cours, souvent noté \(P\))** : la force réelle ramenée sur le **dessin d'origine** (pour que le logiciel puisse calculer l'équilibre sur le maillage fixe).
- **PK2 (\(S\))** : une contrainte **fictive sans rotation** (pour que le logiciel applique la loi du matériau sans se faire piéger si la pièce tourne).

[AJOUT] Les liens exacts : \(T = (\det F)\,\sigma\,{}^tF^{-1}\) et \(S = F^{-1}T = (\det F)\,F^{-1}\sigma\,{}^tF^{-1}\). Si la pièce tourne en bloc d'une rotation \(Q\) en plus (\(F \to QF\)), \(\sigma\) devient \(Q\sigma\,{}^tQ\) et \(T\) devient \(QT\), mais \(S\) et \(\gamma\) ne changent pas : c'est pour ça que la loi du matériau s'écrit entre \(S\) et \(\gamma\).
:::

[[sim:ibpk]]
:::

## 2. Le théorème des puissances virtuelles (PPV)

:::box
**Première lecture**

L'**idée** : le PPV est l'équilibre écrit « en moyenne », pour tous les déplacements virtuels \(\delta u\).

**Ce qui te sert** : une seule chose. L'équilibre dit **si** un état est en équilibre, pas **s'il est stable**. Pour la stabilité, il faut l'énergie (parties 3 et 4).
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapos 8 à 11. On multiplie l'équation d'équilibre par un déplacement virtuel \(\delta u\) (un champ imaginaire quelconque, qui sert de test), on intègre sur \(\Omega_0\) et on intègre par parties :

\[ \forall\,\delta u,\quad P_{acc} = P_{int} + P_{ext},\qquad \text{en statique : } 0 = P_{int}(\delta u) + P_{ext}(\delta u) \]
\[ P_{int}(\delta u) = -\int_{\Omega_0} S : \delta\gamma \, d\Omega_0 = -\int_{\Omega_0} T : \nabla_X \delta u \, d\Omega_0 = -\int_{\Omega} \sigma : \delta\varepsilon \, d\Omega \]

[EXPLICATION] La loi fondamentale dit **si** un état est en équilibre, pas s'il est **stable**. Le PPV est le pont vers l'énergie, sur laquelle on lit la stabilité. Image : une bille au sommet d'une colline et une bille au fond d'une vallée sont toutes deux en équilibre. Seule la forme du terrain (l'énergie) dit laquelle tombe.
:::

## 3. Matériau hyperélastique

:::box
**Première lecture**

L'**idée** : un matériau hyperélastique se comporte comme un ressort. Il a une énergie \(w(\gamma)\), et la contrainte en dérive.

**Ce qui te sert** : c'est la condition pour pouvoir parler d'**énergie** de la structure. Pas de formule à retenir.
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapo 14. Un matériau est **hyperélastique** (élastique non linéaire) si \(S = \partial w / \partial \gamma\), où \(w(\gamma)\) est la densité d'énergie de déformation. Conséquence : \(P_{int} = -\delta W\), avec \(W = \int_{\Omega_0} w \, d\Omega_0\).

[EXPLICATION] C'est le ressort : force \(= dE/dx\). Contre-exemple : un trombone plié reste plié, son énergie est dissipée, aucune fonction \(w\) n'existe (plasticité).

[COURS] Diapo 16. Pour l'acier en **petites déformations mais grandes rotations** (le cas des structures minces) : \(w = \frac{\lambda}{2}(\mathrm{tr}\,\gamma)^2 + \mu\,\mathrm{tr}(\gamma^2)\), donc \(S = \lambda(\mathrm{tr}\,\gamma)\,1 + 2\mu\gamma\) et \(T = FS\). Ici \(\lambda\), \(\mu\) sont les coefficients de Lamé, pas la charge.
:::

## 4. L'énergie potentielle

:::box
**Première lecture**

L'**idée** : avec un matériau hyperélastique et des charges qui ne bougent pas avec la structure, l'équilibre est \(\delta P = 0\) pour une énergie potentielle \(P(u)\).

**Ce qui te sert** : en élasticité **linéaire**, \(P\) a un seul minimum, donc une seule solution : jamais de flambage. Le flambage vient de la non-linéarité de la partie 1.
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapos 18-19. Si en plus les efforts sont **donnés** (ils ne dépendent pas du déplacement : charges mortes), on définit
\[ P(u) = \int_{\Omega_0} w(\gamma)\, d\Omega_0 - P_d(u),\qquad P_d(u) = \int_{\Omega_0} \rho_0 g\cdot u \, d\Omega_0 + \int_{\partial\Omega_F} F_d \cdot u \, dS \]
et l'équilibre devient \(\delta P = 0\) pour \(u\) cinématiquement admissible (C.A. : qui respecte les déplacements imposés).

[COURS] Diapo 20. En élasticité **linéaire**, \(P\) est quadratique et strictement convexe : un seul minimum, donc une seule solution. **Pas de bifurcation, pas de flambage dans un modèle linéaire.**
:::

## 5. Le modèle de la barre rigide

:::box
**Première lecture**

L'**idée** : le modèle le plus simple possible, une barre rigide sur un ressort. On peut tout calculer à la main, et c'est déjà l'équation d'amplitude du ch. 1.

**Ce qui te sert** :
- l'énergie \(P(a)\) développée en \(a^2, a^3, a^4\) : \(\lambda_c\) vient du terme en \(a^2\), \(C_2\) et \(C_3\) des termes en \(a^3\) et \(a^4\) ;
- la **nature** de la bifurcation : \(C_2 \neq 0\) asymétrique ; \(C_2 = 0\) symétrique, stable si \(C_3 > 0\), instable si \(C_3 < 0\) ;
- avec un **défaut** \(a_0\), la charge maximale \(\lambda_m < \lambda_c\) dans les cas instables. Les formules de \(\lambda_m\) sont ci-dessous : à retrouver, pas à apprendre.

**Quand** : c'est le modèle-type de l'examen pour lire une nature de bifurcation et l'effet d'un défaut.
:::


[COURS] Diapos 26 à 36. Une barre rigide de longueur \(L\), articulée en bas sur un ressort de rotation \(f(a) = K_1 a + K_2 a^2 + K_3 a^3\), écrasée par une force \(\lambda\). \(a\) est l'angle avec la verticale, \(a_0\) un défaut initial.
\[ I\ddot a + f(a) - \lambda L \sin(a + a_0) = 0 \]

**Cas parfait (\(a_0 = 0\))**, avec \(\lambda_c = \frac{K_1}{L}\), \(C_2 = \frac{K_2}{L}\), \(C_3 = \frac{K_3}{L} + \frac{\lambda_c}{6}\) :
\[ P(a,\lambda) = L\Big[-(\lambda - \lambda_c)\frac{a^2}{2} + C_2\frac{a^3}{3} + C_3\frac{a^4}{4}\Big],\qquad \text{branche : } \lambda - \lambda_c = C_2 a + C_3 a^2 \]

- \(\lambda < \lambda_c\) : petites oscillations autour de \(a = 0\), **stable**. \(\lambda > \lambda_c\) : croissance exponentielle, **instable**.
- \(C_2 \neq 0\) → bifurcation **asymétrique**. \(C_2 = 0\) → **symétrique**, stable si \(C_3 > 0\), instable si \(C_3 < 0\).

[EXPLICATION] Le \(\lambda_c/6\) vient de \(\sin a \approx a - a^3/6\). Même avec un ressort linéaire, la géométrie seule crée un terme cubique.

:::box
**Comment on calcule l'amplitude du mode**

[AJOUT] \(a\) est l'amplitude du mode (ici l'angle de la barre). On la trouve en écrivant l'**équilibre** : \(\frac{\partial P}{\partial a} = 0\).
\[ \frac{\partial P}{\partial a} = L\big[-(\lambda - \lambda_c)\,a + C_2 a^2 + C_3 a^3\big] = 0 \]
1. On factorise par \(a\) : soit \(a = 0\) (barre droite), soit \(\lambda - \lambda_c = C_2 a + C_3 a^2\) (la branche déformée).
2. On résout cette branche pour \(a\) :
- **symétrique** (\(C_2 = 0\)) : \(a^2 = (\lambda - \lambda_c)/C_3\), donc \(a = \pm\sqrt{(\lambda - \lambda_c)/C_3}\). Elle n'existe que si \(\lambda - \lambda_c\) et \(C_3\) ont le même signe : après \(\lambda_c\) si \(C_3 > 0\), avant si \(C_3 < 0\).
- **asymétrique** (\(C_2 \neq 0\)) : près de \(\lambda_c\), \(a\) est petit, donc \(C_3 a^2 \ll C_2 a\) et \(a \approx (\lambda - \lambda_c)/C_2\). (Sinon on résout l'équation du second degré et on garde la racine qui vaut 0 en \(\lambda_c\).)
3. **Avec défaut** (\(a_0 \neq 0\)), on ne peut plus factoriser par \(a\) : \(a\) est racine de \(C_3 a^3 - (\lambda - \lambda_c)a - \lambda_c a_0 = 0\) (voir § 6).

Pourquoi il faut les termes \(C_2, C_3\) : avec la seule partie quadratique, l'équilibre s'écrit \((\lambda_c - \lambda)\,a = 0\). Au seuil, **tout** \(a\) convient : l'amplitude est indéterminée. C'est exactement le \(A\) libre du flambage d'Euler (ch. 3), qu'on peut donc normaliser à 1. Ce sont \(P_3, P_4\) (ici \(C_2, C_3\)) qui fixent la valeur de \(a\) : en \(\sqrt{\lambda - \lambda_c}\) pour le symétrique (elle monte vite au début), en \(\lambda - \lambda_c\) pour l'asymétrique.

Exemple au ch. 3 (poutre, elastica) : symétrique avec \(C_3 = \lambda_2 = F_c/8\), donc \(a = \pm\sqrt{8(F - F_c)/F_c}\).
:::

[[img:docs/ib/energie.png]]

:::box
**Avant \(\lambda_c\) : quels états déformés existent déjà ? (cas parfait)**

| Type de bifurcation | États déformés qui existent sous \(\lambda_c\) | Leur stabilité | Conséquence mécanique avant \(\lambda_c\) |
|---|---|---|---|
| **Symétrique stable** (\(C_2 = 0\), \(C_3 > 0\), surcritique) | Aucun : seulement \(a = 0\) | — | Aucun risque de saut prématuré. |
| **Symétrique instable** (\(C_2 = 0\), \(C_3 < 0\), sous-critique) | Deux, \(a > 0\) et \(a < 0\) : \(a^2 = (\lambda - \lambda_c)/C_3\) | Instables (les deux) | Ce sont les deux crêtes autour du creux \(a = 0\) : une perturbation assez grande, d'un côté ou de l'autre, fait claquer la structure. |
| **Asymétrique** (\(C_2 \neq 0\), transcritique) | Un seul, d'un seul côté : \(a = (\lambda - \lambda_c)/C_2\), du signe opposé à \(C_2\) | Instable | Risque d'effondrement seulement si on pousse la structure de ce côté-là. |

[AJOUT] Les « crêtes » sont exactement le seuil de perturbation : plus \(\lambda\) approche \(\lambda_c\), plus elles se rapprochent de \(a = 0\) (\(|a| = \sqrt{(\lambda_c - \lambda)/|C_3|}\) ou \(|\lambda_c - \lambda|/|C_2|\)), donc plus la perturbation suffisante est petite. Dans le cas asymétrique, après \(\lambda_c\), la branche passe de l'autre côté et devient stable : c'est l'échange de stabilité. On dit **asymétrique** (le cours) ou transcritique ; « antisymétrique » serait un autre sens.
:::

[[sim:ibbif]]

**Cas avec défaut (\(a_0 \neq 0\))** :
\[ C_3 a^3 - (\lambda - \lambda_c)a - \lambda_c a_0 = 0 \qquad\text{ou}\qquad C_2 a^2 - (\lambda - \lambda_c)a - \lambda_c a_0 = 0 \]
Les branches ne se coupent plus. Dans les cas symétrique instable et asymétrique, la charge passe par un maximum \(\lambda_m < \lambda_c\) (**point limite**, \(d\lambda/da = 0\)). Au-delà, la structure **claque** (*snap-through*) vers un autre équilibre :
\[ \lambda_c - \lambda_m = 3\Big(\lambda_c \frac{a_0}{2}\Big)^{2/3}|C_3|^{1/3} \qquad\text{ou}\qquad \lambda_c - \lambda_m = 2\,(-\lambda_c a_0 C_2)^{1/2} \]

[[img:docs/ib/defaut.png]]

[AJOUT] Exemple : \(\lambda_c = 1\), \(C_3 = -1\), \(a_0 = 0{,}01\) rad (0,6°) donne \(\lambda_c - \lambda_m \approx 0{,}088\) : 9 % de charge perdue pour un défaut invisible. L'exposant 2/3 fait que les tout premiers défauts coûtent le plus.

:::box
**À retenir (diapo 37)**

- Instabilité : apparition de nouvelles solutions (bifurcation), avec rupture de symétrie. Les équations doivent être non linéaires.
- \(\lambda_c\) se calcule de façon **linéaire**.
- La nature de la bifurcation et l'effet des défauts (\(\lambda_m\)) demandent une analyse **non linéaire**.
:::

## 6. Le cadre général de Koiter

:::box
**Première lecture**

L'**idée** : la barre de la partie 5, généralisée à n'importe quelle structure. On développe \(P = P_2 + P_3 + P_4 + \dots\) autour de l'état de base.

**Ce qui te sert**, dans l'ordre :
1. \(P_2\) (ou la matrice \([K]\)) : stable tant que \(P_2 > 0\) partout. La charge où \(P_2\) s'annule dans une direction donne \(\lambda_c\), et cette direction est le **mode** \(u_1\).
2. \(P_3(u_1)\) : non nul → asymétrique (\(\lambda_1 \neq 0\)).
3. Sinon \(P_4\) → \(\lambda_2\) : son signe donne symétrique stable ou instable.

Les formules de \(\lambda_1\) et \(\lambda_2\) sont ci-dessous : à recopier. Ce qui compte, c'est l'ordre des étapes (encadré « Méthode pour un exo »).
:::


[COURS] Diapos 38 à 41. On développe \(P = P_0 + P_1 + P_2 + P_3 + P_4 + \dots\), où \(P_n\) est **homogène de degré \(n\)** : \(P_n(tu) = t^n P_n(u)\). \(P_{1,1}(u,v)\) est la forme bilinéaire symétrique associée à \(P_2\). Identité d'Euler : \(P_{1,1}(u,u) = 2P_2(u)\), \(P_{2,1}(u,u) = 3P_3(u)\), \(P_{3,1}(u,u) = 4P_4(u)\).

[AJOUT] En dimension finie : \(P_2(u) = \frac12\,{}^tu[K]u\) et \(P_{1,1}(u,v) = {}^tv[K]u\), avec \([K]\) la matrice de rigidité. C'est un développement de Taylor.

**Critère d'énergie** (diapos 42-43). Autour de l'équilibre \(u = 0\) :

- **stable** si \(P_2(u) > 0\) pour tout \(u \neq 0\) : \([K]\) définie positive ;
- **instable** s'il existe \(u\) avec \(P_2(u) < 0\) : \([K]\) a une valeur propre négative ;
- **stabilité neutre** si \(P_2 \ge 0\) et \(P_2(u_1) = 0\) pour un \(u_1 \neq 0\) : \([K]\) a une valeur propre nulle. Alors \(P_{1,1}(u_1, \delta u) = 0\) pour tout \(\delta u\) (méthode de l'**équilibre adjacent**).

**Critère de bifurcation** (diapos 44-45). Tant que \([K]\) est inversible, aucune branche ne peut partir de la branche fondamentale. Il faut donc
\[ \exists\, u_1 \neq 0 :\quad P_{1,1}(u_1, \delta u) = 0 \quad \forall\, \delta u \]
C'est la même condition que la stabilité neutre : *point de bifurcation = point de perte de stabilité*. \(u_1\) est le **mode de flambage**.

**Branche bifurquée** (diapos 46 à 49). On cherche \(\lambda - \lambda_c = a\lambda_1 + a^2\lambda_2 + \dots\) et \(u = a u_1 + a^2 U_2 + \dots\) :
\[ \lambda_1 = -\frac{3P_3(u_1)}{2P'_2(u_1)},\qquad \text{si } \lambda_1 = 0 :\ \lambda_2 = -2\,\frac{P_4(u_1) - P_2(U_2)}{P'_2(u_1)},\qquad P'_2 = \frac{\partial P_2}{\partial \lambda} \]
avec \(U_2\) solution de \(P_{1,1}(U_2, \delta u) + P_{2,1}(u_1, \delta u) = 0\).

- \(\lambda_1 \neq 0\) → **asymétrique** ;
- \(\lambda_1 = 0\), \(\lambda_2 > 0\) → **symétrique stable** ;
- \(\lambda_1 = 0\), \(\lambda_2 < 0\) → **symétrique instable**.

[AJOUT] Vérification sur la barre : \(P'_2(1) = -L/2\), \(P_3(1) = LC_2/3\), \(P_4(1) = LC_3/4\), \(U_2 = 0\). Les formules donnent \(\lambda_1 = C_2\) et \(\lambda_2 = C_3\) : on retrouve la branche du § 5.

:::box
**Méthode pour un exo**

1. Écrire \(P(u,\lambda)\). 2. Identifier la solution fondamentale. 3. Écrire \(P_2\) ou \([K(\lambda)]\), chercher le \(\lambda\) qui la rend singulière : \(\lambda_c\) et \(u_1\). 4. Calculer \(P_3(u_1)\) : s'il est non nul, \(\lambda_1\) et c'est fini. Sinon \(\lambda_2\) avec \(P_4\). 5. Conclure sur la nature.
:::

## 7. Équation d'amplitude ou énergie : qui sert à quoi ?

:::box
**Où on va** · *transition ajoutée par Claude*

Le ch. 1 donnait l'équation d'amplitude toute faite ; le ch. 2 a construit \(P_2, P_3, P_4\). Cette partie dit comment les deux se rejoignent, et ce qui reste vrai quand il n'y a plus d'énergie.
:::

[AJOUT] **En élasticité, l'équation d'amplitude est le résultat du ch. 2.** On garde seulement la composante de \(u\) sur le mode, \(u \approx a\,u_1\) : l'énergie devient une fonction d'une seule variable \(P(a)\), et l'équation d'amplitude du ch. 1 s'écrit \(\frac{da}{dt} = -\frac{dP}{da}\). \(P_2\) donne \(\lambda_c\) et le mode (ce que mesure \(a\)) ; \(P_3\) et \(P_4\) donnent \(C_2\) et \(C_3\). La vérification sur la barre ci-dessus le montre : les formules de Koiter redonnent \(\lambda_1 = C_2\) et \(\lambda_2 = C_3\). Le ch. 2 est l'**usine**, l'équation d'amplitude est le **produit fini** qu'on sait lire (ch. 1).

[AJOUT] **Sans énergie, l'équation d'amplitude reste ; la construction du ch. 2 tombe.** Le critère « minimum d'énergie = stable » exige un système **conservatif**. Avec une charge suiveuse, du frottement ou un fluide, il n'y a plus d'énergie potentielle. On ne *pose* pas pour autant l'équation au hasard : on suit le même schéma en deux temps, avec les équations du mouvement à la place de l'énergie.

1. **Linéaire** : linéariser autour de l'état de base, chercher des perturbations en \(e^{st}\). \(\lambda_c\) est la charge où la partie réelle d'une valeur propre \(s\) passe par 0 ; cette valeur propre donne le mode. (Équivalent de « \([K]\) devient singulière ».)
2. **Non linéaire** : projeter les équations complètes sur ce mode pour obtenir \(C_2, C_3\). (Équivalent de \(P_3, P_4\) ; méthodes : variété centrale, échelles multiples, hors programme.)

[AJOUT] **La forme est imposée, pas choisie.** Elle ne dépend que de la façon de franchir le seuil et des symétries :

- valeur propre **réelle** qui passe par 0 → nouvelle position : \(\frac{da}{dt} = \mu a + C_2 a^2 + C_3 a^3\), avec \(C_2 = 0\) si le système est symétrique (\(a \leftrightarrow -a\)) ;
- paire **complexe** qui passe par 0 → **oscillation** (bifurcation de Hopf) : amplitude complexe, \(\frac{dA}{dt} = \mu A + c\,\lvert A\rvert^2 A\). Exemple : le flottement d'une colonne sous charge suiveuse.

Dans tous les cas \(\mu \approx \lambda - \lambda_c\) et l'équation ne vaut que **près du seuil** : un seul mode y devient instable, les autres sont amortis et le suivent. Loin du seuil, ou si deux modes deviennent critiques ensemble (certaines coques), il faut plusieurs amplitudes couplées.

[AJOUT] **Le même point d'arrivée dans d'autres domaines.** Convection de Rayleigh-Bénard : une couche de fluide chauffée par le bas reste immobile tant que le nombre de Rayleigh \(Ra\) est sous \(Ra_c \approx 1708\) (parois rigides), puis des rouleaux apparaissent avec \(\frac{da}{dt} = \mu a - g a^3\), \(\mu \propto Ra - Ra_c\) : une fourche symétrique, comme le flambage. La conduction seule ne bifurque jamais (équation de la chaleur linéaire) : il faut la non-linéarité du couplage chaleur-mouvement. Historiquement, Landau (1944, écoulements) et Koiter (1945, flambage) sont arrivés à ce type d'équation chacun de son côté.

[[sim:ibamp]]

:::box
**À retenir**

- En élasticité (conservatif), l'équation d'amplitude est le **résultat** du ch. 2 : \(P_2 \to \lambda_c\) et le mode, \(P_3, P_4 \to C_2, C_3\).
- Le ch. 2 sert à **obtenir** l'équation ; le ch. 1 à **l'interpréter** (\(\lambda_c\), type de bifurcation, branches, stabilité).
- Hors conservatif, l'énergie tombe mais pas la démarche : valeurs propres de la dynamique linéarisée (\(\lambda_c\), mode), puis réduction non linéaire (coefficients).
- La forme est fixée par le franchissement (réel → position, complexe → oscillation) et les symétries ; elle ne vaut que près du seuil.
:::

## 8. Le fil du chapitre : pourquoi chaque outil ?

:::box
**Où on va** · *transition ajoutée*

Le chapitre empile beaucoup d'outils. Cette partie dit, pour chacun, à quelle question il répond. C'est ce qu'il faut avoir en tête le jour de l'examen ; les formules sont dans tes docs.
:::

[AJOUT]

| Outil | La question à laquelle il répond | Pourquoi on en a besoin |
|---|---|---|
| Green-Lagrange \(\gamma\) (partie 1) | comment mesurer la déformation quand ça tourne ? | son terme quadratique est la seule source de plusieurs solutions ; en linéaire, \(P\) est convexe et la solution unique |
| PPV (partie 2) | l'état est-il en équilibre ? | il dit si, pas si c'est stable |
| énergie \(P\) (parties 3-4) | l'équilibre est-il stable ? | équilibre = \(\delta P = 0\) ; stabilité = forme de \(P\) autour (la bille) |
| \(P_2\) | quand et sous quelle forme ça flambe ? | son signe donne la stabilité ; la charge où il s'annule donne \(\lambda_c\), la direction donne le mode \(u_1\) |
| \(P_3\), puis \(P_4\) | que se passe-t-il après ? | \(P_3(u_1) \neq 0\) : asymétrique. Sinon le signe de \(\lambda_2\) dit stable ou instable |
| barre rigide (partie 5) | à quoi ça ressemble concrètement ? | tout se calcule à la main, et elle vérifie Koiter : \(\lambda_1 = C_2\), \(\lambda_2 = C_3\) |
| défaut \(a_0\) | combien perd-on en vrai ? | dans les cas instables, la charge plafonne à \(\lambda_m < \lambda_c\) |

**Pourquoi s'arrêter à \(P_4\).** Près du seuil, l'amplitude \(a\) est petite : chaque ordre est plus petit que le précédent. \(P_2\) suffit pour \(\lambda_c\), \(P_3\) ou \(P_4\) suffisent pour la nature. On ne va plus loin que si l'ordre d'avant est nul.

**Pourquoi PK1 et PK2.** Ils permettent d'écrire l'équilibre **exactement** sur la forme de départ \(\Omega_0\), qu'on connaît. Ils ne rendent pas le problème linéaire. Le détail est dans la fiche 4, partie 6 bis (Facultatif).

[[sim:ibk]]

:::box
**À retenir**

- La chaîne du chapitre : terme quadratique de \(\gamma\) → plusieurs solutions possibles → énergie pour savoir laquelle est stable → \(P_2\) pour \(\lambda_c\) et le mode → \(P_3, P_4\) pour la nature.
- Équilibre (PPV) = existence ; énergie = stabilité.
- Pour un exercice : l'ordre des étapes compte plus que les formules, qui sont dans tes docs.
:::

:::qcm Vérification — chapitre 2
1. Pourquoi utilise-t-on \(\gamma\) plutôt que \(\varepsilon = \frac12(\nabla u + {}^t\nabla u)\) ?
a) Parce que \(\gamma\) est linéaire en \(u\)
b) Parce que \(\varepsilon\) annonce une déformation pour une rotation pure, alors que \(\gamma\) vaut zéro
c) Parce que \(\gamma\) est plus facile à calculer
d) Parce que \(\varepsilon\) n'est pas symétrique
= b · \({}^tRR = 1\) pour une rotation, donc \(\gamma = 0\) ; \(\varepsilon\) donnerait \(\cos\theta - 1 \neq 0\).
2. Le PPV seul permet-il de juger la stabilité ?
a) Oui, il contient toute l'information
b) Non : il donne l'équilibre ; la stabilité se lit sur l'énergie, à laquelle il mène si le matériau est hyperélastique et les charges données
c) Oui, si le matériau est linéaire
d) Non, il faut toujours un calcul dynamique
= b · Le PPV est le pont vers \(\delta P = 0\), puis vers le signe de \(P_2\).
3. Pourquoi un modèle d'élasticité linéaire ne prédit-il jamais de flambage ?
a) Parce que \(E\) est trop grand
b) Parce que \(P\) est strictement convexe, donc un seul équilibre
c) Parce qu'il néglige les forces
d) Parce qu'il est dynamique
= b · Un bol n'a qu'un fond : solution unique, pas de bifurcation.
4. Pour la barre parfaite, \(C_2 = 0\) et \(C_3 < 0\). La bifurcation est…
a) asymétrique
b) symétrique stable
c) symétrique instable
d) inexistante
= c · Branche \(\lambda - \lambda_c = C_3 a^2 < 0\) : elle part vers les charges plus faibles, elle est instable.
5. Un défaut \(a_0\) réduit la charge maximale de \(\lambda_c - \lambda_m \propto a_0^{2/3}\). Conséquence pratique ?
a) Les petits défauts sont sans effet
b) Les tout premiers défauts coûtent le plus : la structure est très sensible aux imperfections
c) La charge augmente avec le défaut
d) Seuls les gros défauts comptent
= b · La pente de \(a_0^{2/3}\) est infinie en 0.
6. En dimension finie, l'équilibre est en stabilité neutre quand…
a) \([K]\) est définie positive
b) \([K]\) a une valeur propre négative
c) \([K]\) a une valeur propre nulle et les autres positives ou nulles
d) \([K]\) est diagonale
= c · Raideur nulle dans une direction : celle du mode.
7. Le calcul donne \(\lambda_1 = 0\) et \(\lambda_2 > 0\). La bifurcation est…
a) asymétrique
b) symétrique stable
c) symétrique instable
d) un point limite
= b · \(\lambda - \lambda_c \approx \lambda_2 a^2 > 0\) : la charge continue d'augmenter après le seuil.
:::
