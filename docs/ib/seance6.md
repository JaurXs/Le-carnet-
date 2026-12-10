# Séance de synthèse 6 : les deux cas d'étude, question par question

*Instabilités et bifurcations · N. Damil · fiche éclair · le meilleur modèle de l'examen dont tu disposes*

:::box
**Où on va**

[COURS] Objectif de la séance : mettre en œuvre le cours sur deux problèmes, qui seront repris en TP sur Abaqus.

- **Cas 1, la poutre comprimée** : charges critiques par un problème aux valeurs propres pour quatre conditions aux limites, longueur efficace, application numérique, puis analyse non linéaire (bifurcation surcritique).
- **Cas 2, la plaque rectangulaire appuyée** : équations de von Kármán, charge critique, effet du rapport d'aspect, nature de la bifurcation.

[AJOUT] Ces questions ressemblent fortement à ce que l'examen peut demander. Pour chaque question, tu as ici ce qu'on attend et le résultat. Les fiches ch. 3 et ch. 4 expliquent le pourquoi.
:::

## Cas 1 : la poutre comprimée

**Q1. Équation et valeur propre.** Avec \(N = -F\), l'équilibre linéarisé est \(EIv^{(4)} + Fv'' = 0\). La solution nulle existe toujours ; le flambage apparaît quand une solution **non nulle** satisfait à la fois l'équation et les conditions aux limites, ce qui n'arrive que pour certaines valeurs de \(F\) : c'est un problème aux valeurs propres. L'équation caractéristique \(r^4 + k^2r^2 = 0\) a pour racines 0 (double) et \(\pm ik\), d'où
\[ v(x) = A\sin(kx) + B\cos(kx) + Cx + D,\qquad k = \sqrt{F/EI} \]

**Q2. Conditions aux limites.**

- Appui simple : \(v = 0\) et \(M = -EIv'' = 0\), donc \(v'' = 0\).
- Encastrement : \(v = 0\) et \(v' = 0\).
- Extrémité libre : \(v'' = 0\) et, avec une force axiale, effort transversal nul : \(EIv''' + Fv' = 0\).
- Les conditions sur \(v\) ou \(v'\) sont **cinématiques** (essentielles). Celles sur le moment ou l'effort sont **statiques** (naturelles).

**Q3. Appui – appui.** \(v''(0) = 0 \Rightarrow B = 0\), \(v(0) = 0 \Rightarrow D = 0\), \(v''(l) = -Ak^2\sin(kl) = 0\) avec \(A \neq 0\) \(\Rightarrow kl = n\pi\), puis \(v(l) = 0 \Rightarrow C = 0\).
\[ F_n = \frac{n^2\pi^2 EI}{l^2},\qquad F_c = \frac{\pi^2 EI}{l^2},\qquad v_1 = \sin\frac{\pi x}{l} \]

**Q4. Encastré – encastré.** Système \(B + D = 0\), \(kA + C = 0\), \(A\sin kl + B\cos kl + Cl + D = 0\), \(kA\cos kl - kB\sin kl + C = 0\). Déterminant nul :
\[ 2k\sin\frac{kl}{2}\Big(2\sin\frac{kl}{2} - kl\cos\frac{kl}{2}\Big) = 0 \iff \sin\frac{kl}{2} = 0 \ \text{ ou }\ \tan\frac{kl}{2} = \frac{kl}{2} \]
La plus petite racine est \(kl/2 = \pi\) (l'autre donne \(kl/2 \approx 4{,}49\)). Pour \(kl = 2\pi\) : \(A = C = 0\), \(D = -B\).
\[ F_c = \frac{4\pi^2EI}{l^2},\qquad v = 1 - \cos\frac{2\pi x}{l} \]

**Q5. Encastré en 0 – force donnée en \(l\)** (bout libre). En \(l\) : \(M = 0 \Rightarrow v''(l) = 0\) et \(T = 0 \Rightarrow (v''' + k^2v')(l) = 0\). On trouve \(A = C = 0\), \(D = -B\), \(\cos kl = 0\), donc \(kl = \pi/2\).
\[ F_c = \frac14\,\frac{\pi^2EI}{l^2},\qquad v = 1 - \cos\frac{\pi x}{2l} \]

**Q6. Encastré – appuyé.** \(v(0) = v'(0) = 0\), \(v(l) = v''(l) = 0\). Le déterminant vaut \(\sin kl - kl\cos kl\), d'où \(\tan(kl) = kl\) et \(kl \approx 4{,}4934\).
\[ F_c = (4{,}4934)^2\frac{EI}{l^2} \approx 2{,}046\,\frac{\pi^2EI}{l^2} \]

**Q7. Longueur efficace.** \(F_c = \pi^2EI/L_{eff}^2\) avec \(L_{eff} = Kl\) : la longueur d'une poutre appui-appui fictive de même charge critique. Plus \(K\) est petit, plus les liaisons bloquent la rotation et plus \(F_c\) est grand.

| Liaisons | \(F_c / (\pi^2EI/l^2)\) | \(K\) | Classement |
|---|---|---|---|
| encastrement – force donnée | 0,25 | 2 | 1, moins stable |
| appui – appui | 1 | 1 | 2 |
| encastrement – appui | ≈ 2,046 | ≈ 0,699 | 3 |
| encastrement – encastrement | 4 | 0,5 | 4, plus stable |

**Q8. Application numérique.** \(E = 210\) GPa, \(l = 3\) m, \(I = 8\times10^{-6}\) m⁴, donc \(EI = 1{,}68\times10^6\) N·m². Aire \(A = 4\times10^{-3}\) m², limite élastique 355 MPa.

| Liaisons | \(F_c\) (MN) | \(F_c/A\) (MPa) |
|---|---|---|
| encastrement – force donnée | 0,461 | 115,1 |
| appui – appui | 1,842 | 460,6 |
| encastrement – appui | 3,769 | 942,2 |
| encastrement – encastrement | 7,369 | 1842,3 |

[COURS] Interprétation : seul le cas encastré – force donnée reste sous 355 MPa. Dans les trois autres, la contrainte d'Euler dépasse la limite élastique : la poutre plastifierait avant de flamber élastiquement, il faut un modèle de flambage inélastique et tenir compte des imperfections.

[AJOUT] Retiens le réflexe : **toujours comparer \(F_c/A\) à la limite élastique**. Euler suppose une poutre élancée, droite, élastique, parfaitement chargée.

**Q9 à Q12. Analyse non linéaire** (énergie \(P(\theta,F) = \int_0^l[\frac{EI}{2}\theta'^2 + F(\cos\theta - 1)]\,dX\), extrémités libres en rotation).

- **Équilibre** : \(\delta P = \int(EI\theta'\delta\theta' - F\sin\theta\,\delta\theta)\,dX = 0\), donc \(\theta'' + \frac{F}{EI}\sin\theta = 0\), \(\theta'(0) = \theta'(l) = 0\). Linéarisé : \(F_c = \pi^2EI/l^2\), mode \(\theta_1 = \cos(\pi x/l)\).
- **Développement** : \(P_1 = P_3 = 0\), \(P_2 = \frac12\int(EI\theta'^2 - F\theta^2)\), \(P_4 = \frac{F}{24}\int\theta^4\). \(P_3 = 0\) traduit la symétrie \(\theta \to -\theta\).
- **Coefficient post-critique** : \(\int_0^l\cos^4\frac{\pi x}{l}dx = \frac{3l}{8}\), \(\frac{dP_2}{dF}(\theta_1) = -\frac l4\), d'où \(\lambda_1 = 0\) et
\[ \lambda_2 = -2\,\frac{\frac{3}{8}\frac{F_c}{24}l}{-\frac l4} = \frac{F_c}{8} > 0,\qquad \frac{F - F_c}{F_c} = \frac{a^2}{8} \]
- **Interprétation** : bifurcation **surcritique** (stable), mais pour \(a = 0{,}10\) rad, \((F - F_c)/F_c = 1/800\). La « réserve » non linéaire est très faible : après flambage, l'amplitude augmente à force quasiment constante.

## Cas 2 : la plaque rectangulaire appuyée

Plaque mince, homogène, isotrope, initialement plane, appuyée sur ses quatre bords, compression uniforme selon \(x\) : \(N^0_{xx} = -\lambda\), \(N^0_{yy} = N^0_{xy} = 0\). Données : \(E = 210\) GPa, \(\nu = 0{,}3\), \(h = 4\) mm, \(L = 1{,}2\) m, \(b = 0{,}6\) m.

**Q1. Von Kármán.** Crochet \([f,g] = f_{,11}g_{,22} + f_{,22}g_{,11} - 2f_{,12}g_{,12}\). Sans charge transversale : \(D\Delta^2w - [F,w] = 0\) et \(\frac{1}{Eh}\Delta^2F + \frac12[w,w] = 0\). \(F\) est la fonction d'Airy (\(N_{xx} = F_{,yy}\), \(N_{yy} = F_{,xx}\), \(N_{xy} = -F_{,xy}\)), et l'équilibre dans le plan est alors satisfait identiquement. \(w = 0\) est solution : la première équation est vérifiée, la seconde se réduit à \(\Delta^2F = 0\). C'est la solution fondamentale, stable tant que la charge reste sous la première charge critique.

**Q2. État fondamental.** \(F_0 = -\lambda y^2/2\) donne \(N^0_{xx} = -\lambda\) et vérifie \(\Delta^2F_0 = 0\). Avec \(F = F_0 + f\) et \([F_0,w] = -\lambda w_{,xx}\) :
\[ D\Delta^2w + \lambda w_{,xx} - [f,w] = 0,\qquad \frac{1}{Eh}\Delta^2f + \frac12[w,w] = 0 \]
L'état fondamental est un problème d'**élasticité plane** : \(w = 0\), les termes non linéaires disparaissent.

**Q3. Énergie autour de l'état plan.** \(P_2 = E_{fl}(w) - \frac\lambda2\int w_{,x}^2 - \frac{1}{2Eh}\int(\Delta f)^2\) et \(P_3 = -\frac12\int[f,w]w\). Avec \(w = \varepsilon w_1\), \(f = \varepsilon f_1\) : \(P = \varepsilon^2P_2 + \varepsilon^3P_3\), et quand \(\varepsilon \to 0\) seul \(\delta P_2 = 0\) compte. On obtient \(D\Delta^2w_1 + \lambda w_{1,xx} = 0\) et \(\Delta^2f_1 = 0\). Avec \(f_1 = \partial f_1/\partial n = 0\) au bord, \(\int(\Delta f_1)^2 = 0\), donc \(f_1 = 0\) : **le mode est purement transversal**, \(U_1 = (w_1, 0)\).

**Q4. Appui simple.** \(w = 0\) et moment fléchissant nul : \(M_x = -D(w_{,xx} + \nu w_{,yy}) = 0\) sur \(x = 0, L\) ; \(M_y = -D(w_{,yy} + \nu w_{,xx}) = 0\) sur \(y = 0, b\). Sur un bord droit, \(w = 0\) annule la dérivée seconde tangentielle, d'où la forme de Navier \(w = 0\), \(\Delta w = 0\).

**Q5. Modes.** \(D\Delta^2w_1 + \lambda w_{1,xx} = 0\) ; on choisit \(w_{mn} = W\sin\frac{m\pi x}{L}\sin\frac{n\pi y}{b}\), qui vérifie Navier. \(m\), \(n\) : nombres de demi-ondes selon \(L\) et \(b\).

**Q6. Charges.**
\[ \lambda_{mn} = D\,\frac{[(\frac{m\pi}{L})^2 + (\frac{n\pi}{b})^2]^2}{(\frac{m\pi}{L})^2} = \frac{\pi^2D}{b^2}\,k_{mn},\qquad k_{mn} = \Big(\frac m\alpha + \frac{n^2\alpha}{m}\Big)^2,\quad \alpha = \frac Lb \]
\(k_{mn}\) croît avec \(n\), donc \(n = 1\) et \(k_m = (\frac m\alpha + \frac\alpha m)^2\).

**Q7. Nombre de demi-ondes.** Si \(m\) était réel, \(g(m) = \frac m\alpha + \frac\alpha m\) serait minimal pour \(m = \alpha\), avec \(k_{min} = 4\). Comme \(m\) est entier, on calcule \(k_m\) pour les entiers voisins de \(\alpha\) et on garde le plus petit. \(\alpha = 1\) : \(m = 1\), \(k = 4\). \(\alpha = 1{,}5\) : \(k_1 = 4{,}694\), \(k_2 = 4{,}340\), mode (2,1). \(\alpha = 2\) : \(m = 2\), \(k = 4\).

**Q8. Application.** Plaque longue, \(k \to 4\) : \(\lambda_c = 4\pi^2D/b^2\) et \(\sigma_c = \frac{\pi^2E}{3(1-\nu^2)}(h/b)^2\). \(D = \frac{210\times10^9\times0{,}004^3}{12(1-0{,}3^2)} = 1230{,}77\) N·m ; avec \(\alpha = 2\) : \(m_c = 2\), \(k_c = 4\), \(\lambda_c \approx 134{,}97\) kN/m, \(\sigma_c = 134\,970/0{,}004 \approx 33{,}74\) MPa \(\ll\) 355 MPa. Le flambage élastique apparaît bien avant la plastification. \(\sigma_c \propto (h/b)^2\) : épaisseur divisée par deux, contrainte critique divisée par quatre.

**Q9. Symétrie.** Les équations sont invariantes par \(w \to -w\), \(F \to F\) : les deux configurations sont au même niveau de charge, \(\lambda(a) = \lambda(-a)\), donc \(\lambda_1 = 0\) et \(\lambda = \lambda_c + a^2\lambda_2 + O(a^4)\). Normalisation : \(w_1 = h\sin\frac{m_c\pi x}{L}\sin\frac{\pi y}{b}\), \(\max|w_1| = h\), \(a\) est sans dimension.

**Q10. Second ordre.** Avec \(w = aw_1 + a^2w_2\), \(f = a^2F_2\) : à l'ordre \(a^2\), \(w_2\) vérifie le même problème que \(w_1\) ; en le choisissant orthogonal à \(w_1\), \(w_2 = 0\). La perturbation est **purement membranaire**, \(U_2 = (0, F_2)\), avec
\[ \Delta^2F_2 = -\frac{Eh}{2}[w_1,w_1],\qquad [w_1,w_1] = -h^2p^2q^2(\cos2px + \cos2qy),\quad p = \frac{m_c\pi}{L},\ q = \frac\pi b \]
Conditions membranaires homogènes : \(F_2 = \partial F_2/\partial n = 0\) au bord. Il suffit d'**établir** ce problème, pas de le résoudre.

**Q11. Coefficient post-critique.**
\[ \lambda_2 = \frac{2}{Eh}\,\frac{\int_\Omega(\Delta F_2)^2\,d\Omega}{\int_\Omega w_{1,x}^2\,d\Omega} > 0 \]
La bifurcation est **symétrique, supercritique et localement stable** : \(\lambda = \lambda_c + \lambda_2a^2\) augmente avec l'amplitude. Si \(L/b\) change, il faut recalculer \(w_1\), \(\lambda_c\), \(F_2\) et \(\lambda_2\).

:::box
**Pièges**

- Q4 du cas 1 : la factorisation fait apparaître deux familles de racines. La plus petite non nulle vient de \(\sin(kl/2) = 0\), pas de la tangente.
- Q5 du cas 1 : au bout libre, la condition d'effort tranchant est \(v''' + k^2v' = 0\), pas \(v''' = 0\).
- Q8 du cas 1 : un \(F_c\) n'est pas un résultat tant qu'on ne l'a pas comparé à la limite élastique.
- Q7 du cas 2 : on compare les entiers **voisins** de \(\alpha\), on ne prend pas \(m = \alpha\) arrondi au hasard.
:::

:::qcm Vérification — séance de synthèse 6
1. Pourquoi la recherche de \(F_c\) est-elle un problème aux valeurs propres ?
a) Parce que \(EI\) est inconnu
b) Parce que la solution nulle existe toujours et qu'une solution non nulle n'existe que pour des valeurs discrètes de \(F\)
c) Parce qu'on cherche une matrice diagonale
d) Parce que la poutre vibre
= b · Comme \([K]\{q\} = 0\) : solution non triviale seulement si le déterminant s'annule.
2. Une condition aux limites « statique » porte sur…
a) le déplacement \(v\)
b) la rotation \(v'\)
c) le moment ou l'effort transversal
d) la longueur
= c · Les conditions sur \(v\), \(v'\) sont cinématiques ; celles sur \(M\), \(T\) sont statiques (naturelles).
3. Classe ces liaisons de la moins stable à la plus stable.
a) encastré-encastré, encastré-appui, appui-appui, encastré-libre
b) encastré-libre, appui-appui, encastré-appui, encastré-encastré
c) appui-appui, encastré-libre, encastré-encastré, encastré-appui
d) toutes ont la même charge critique
= b · \(K = 2\), 1, 0,699, 0,5.
4. Pour \(l = 3\) m, appui-appui, \(F_c/A \approx 460\) MPa > 355 MPa. Que conclure ?
a) La poutre flambe élastiquement à 460 MPa
b) Elle plastifie avant d'atteindre la charge d'Euler : il faut un modèle inélastique
c) Le calcul est faux
d) Il faut augmenter \(E\)
= b · La contrainte d'Euler dépasse la limite élastique.
5. Pour l'elastica, \((F - F_c)/F_c\) à \(a = 0{,}1\) rad vaut…
a) 1/8
b) 1/80
c) 1/800
d) 0
= c · \(a^2/8 = 0{,}01/8\).
6. Dans le cas 2, pourquoi \(f_1 = 0\) ?
a) Parce que \(\lambda = 0\)
b) Parce que \(\Delta^2f_1 = 0\) avec \(f_1 = \partial f_1/\partial n = 0\) au bord impose \(\int(\Delta f_1)^2 = 0\)
c) Parce que la plaque est carrée
d) Par hypothèse
= b · Problème de Laplace homogène : solution nulle par unicité.
7. Plaque appuyée, \(\alpha = 2\). Le coefficient critique vaut…
a) 4, mode (2,1)
b) 4, mode (1,1)
c) 6,25, mode (1,1)
d) 4,34, mode (2,1)
= a · \(m = \alpha = 2\) donne \(k = 4\).
8. Après flambage, la plaque appuyée…
a) claque brutalement
b) porte une charge croissante avec l'amplitude : bifurcation symétrique supercritique stable
c) ne peut plus porter aucune charge
d) a une bifurcation asymétrique
= b · \(\lambda_2 > 0\).
:::
