# Chapitre 3 en profondeur : le flambage des poutres

*Instabilités et bifurcations · compréhension profonde · avec la séance de synthèse 6, cas d'étude 1*

:::box
**Où on va**

[COURS] Objectif (diapo 2) : calculer la charge critique \(F_c\) et l'interpréter comme une bifurcation. Question clé (diapo 3) : à quelle charge la structure devient-elle instable ?

Le fil : pourquoi la RDM habituelle ne voit pas le flambage (§ 1) → l'équation qui le voit (§ 2) → pourquoi c'est un problème aux valeurs propres (§ 3) → les conditions aux limites (§ 4-5) → la longueur efficace (§ 6) → les limites d'Euler (§ 7) → ce que la théorie linéaire ne dit pas (§ 8) → l'elastica et la branche bifurquée (§ 9-10).

Légende : [COURS] tes diapos et la séance 6, [EXPLICATION] développement d'un point du cours, [AJOUT] apport de ma part.
:::

## 1. Le manque de départ : la RDM classique ne flambe pas

[AJOUT] En résistance des matériaux de 1A, on écrit l'équilibre d'une poutre **dans sa position non déformée**. Sous une compression \(F\), on trouve \(N = -F\), aucun moment, aucune flèche, et la contrainte \(F/S\) (avec \(S\) l'aire de la section). Ce calcul est linéaire : il donne une seule solution, la poutre droite, pour toute charge. Il est incapable de voir le flambage, pour la raison vue au chapitre 2 : un modèle linéaire n'a qu'une solution.

Il faut donc écrire l'équilibre **dans la position déformée**. C'est ce qu'on appelle parfois la théorie du « second ordre ».

## 2. L'équation de la poutre comprimée

[COURS] Diapos 4-5. Les efforts intérieurs d'une section sont :

- \(N\) : l'**effort normal**, le long de la poutre, positif en traction ;
- \(T\) : l'**effort tranchant**, perpendiculaire à la poutre ;
- \(M\) : le **moment fléchissant**, qui courbe la poutre.

Pour un petit morceau entre \(x\) et \(x + dx\), d'inclinaison \(v'\) (la pente de la flèche), en petites déformations et sans charge répartie :
\[ \frac{dN}{dx} = 0,\qquad \frac{dT}{dx} = 0,\qquad \frac{dM}{dx} + T - Nv' = 0 \quad\Rightarrow\quad M'' - Nv'' = 0 \]

[EXPLICATION] Le terme \(-Nv'\) est tout le chapitre. Le morceau est incliné de \(v'\) ; l'effort normal à ses deux bouts n'est donc plus aligné avec lui, et ce décalage crée un moment. Avec \(N\) négatif (compression), ce moment **accentue** la courbure ; avec \(N\) positif (traction), il la réduit. C'est pour ça qu'on tend une corde pour la rendre droite, et qu'une corde comprimée se plie.

[COURS] Avec la loi de comportement \(M = EIv''\) (diapo 5), on obtient \((EIv'')'' - Nv'' = 0\) (1). Pour \(EI\) constant et \(N = -F\) :
\[ EIv^{(4)} + Fv'' = 0 \]

[AJOUT] \(I\) est le **moment quadratique** de la section : pour un rectangle de largeur \(b\) et de hauteur \(h\) dans le sens de la flexion, \(I = bh^3/12\). Une règle de 3 cm × 1 mm est \((30/1)^2 = 900\) fois plus raide posée sur la tranche qu'à plat. C'est pour ça qu'une règle flambe toujours en se courbant dans le sens de sa faible épaisseur : elle choisit la direction où \(I\) est le plus petit.

[EXPLICATION] **Lecture de l'équation.** \(EIv^{(4)}\) est la rigidité de flexion, qui ramène la poutre droite. \(Fv''\) est l'action déstabilisante de la compression. Le flambage se produit quand la seconde l'emporte sur la première. Le rapport des deux s'écrit \(k^2 = F/EI\) : c'est le seul paramètre du problème.

## 3. Pourquoi c'est un problème aux valeurs propres

[COURS] Diapo 6 et séance 6, réponse 1. La solution nulle \(v = 0\) existe pour toute charge. Le flambage apparaît lorsqu'une solution **non nulle** vérifie à la fois l'équation et les conditions aux limites ; seules certaines valeurs discrètes de \(F\) le permettent. La recherche de \(F_c\) est donc un **problème aux valeurs propres**.

[EXPLICATION] L'équation caractéristique \(r^4 + k^2r^2 = 0\) a pour racines 0 (double) et \(\pm ik\). D'où la solution générale
\[ v(x) = A\sin(kx) + B\cos(kx) + Cx + D \]
Les quatre conditions aux limites donnent quatre équations **linéaires et homogènes** (second membre nul) en \(A, B, C, D\). Un tel système a toujours la solution nulle ; il en a une autre seulement si son **déterminant est nul**. Ce déterminant dépend de \(k\), donc de \(F\) : on obtient une équation en \(kl\) dont les racines sont les charges critiques.

[AJOUT] **Image : la corde de guitare.** Une corde tendue ne vibre pas à n'importe quelle fréquence, seulement à des fréquences discrètes (la note et ses harmoniques), parce que la forme doit tenir entre les deux fixations. La poutre, c'est pareil : elle ne peut rester courbée en équilibre que pour des charges discrètes, parce que la forme courbée doit respecter ses appuis. Les modes de flambage sont les « harmoniques » de la poutre.

## 4. Les conditions aux limites : traduire les liaisons

[COURS] Diapo 7 et séance 6, réponse 2.

- **Appui simple** : il bloque la translation transversale et ne transmet pas de moment. \(v = 0\) et \(M = -EIv'' = 0\), donc \(v'' = 0\).
- **Encastrement** : il bloque la translation et la rotation. \(v = 0\) et \(v' = 0\).
- **Extrémité libre** : moment nul, \(v'' = 0\). Avec une force axiale, l'effort transversal nul s'écrit \(EIv''' + Fv' = 0\).

[EXPLICATION] Pourquoi \(EIv''' + Fv' = 0\) et pas \(v''' = 0\) ? L'effort transversal au bout vaut \(T = Nv' - M'\) (diapo 14). La force \(F\), restée horizontale, est inclinée de \(v'\) par rapport à la poutre qui a tourné : elle a une composante transversale \(Nv'\). Avec \(N = -F\) et \(M = EIv''\), \(T = 0\) donne \(-Fv' - EIv''' = 0\). Oublier ce terme est l'erreur classique.

[COURS] Les conditions sur \(v\) ou \(v'\) sont **cinématiques** (essentielles) : elles disent ce que la liaison empêche de bouger. Celles sur \(M\) ou \(T\) sont **statiques** (naturelles) : elles disent quel effort la liaison ne transmet pas.

## 5. Les quatre cas de la séance 6

[COURS] Séance 6, réponses 3 à 6 :

- **Appui – appui.** \(B = D = C = 0\) et \(\sin(kl) = 0\), donc \(kl = n\pi\) et \(F_n = n^2\pi^2EI/l^2\). Premier mode : \(F_c = \pi^2EI/l^2\), \(v_1 = \sin(\pi x/l)\).
- **Encastré – encastré.** Le déterminant se factorise en \(2k\sin\frac{kl}{2}\big(2\sin\frac{kl}{2} - kl\cos\frac{kl}{2}\big)\). Plus petite racine non nulle : \(kl/2 = \pi\). \(F_c = 4\pi^2EI/l^2\), \(v = 1 - \cos(2\pi x/l)\).
- **Encastré – force donnée** (bout libre). \(\cos(kl) = 0\), \(kl = \pi/2\). \(F_c = \pi^2EI/(4l^2)\), \(v = 1 - \cos(\pi x/2l)\).
- **Encastré – appuyé.** \(\tan(kl) = kl\), \(kl \approx 4{,}4934\). \(F_c \approx 2{,}046\,\pi^2EI/l^2\).

[[img:docs/ib/modes.png]]

[EXPLICATION] **Pourquoi la plus petite racine ?** On monte la charge depuis zéro. La poutre flambe dès qu'elle rencontre la première valeur critique ; les suivantes (\(n = 2, 3\)...) ne sont jamais atteintes sur une poutre libre de choisir sa forme.

[AJOUT] **Mais on peut les forcer.** Si on ajoute un appui au milieu d'une poutre appui-appui, le mode 1 (une seule bosse) devient impossible, et la poutre doit flamber en mode 2 (deux bosses) : la charge critique est multipliée par 4. C'est le principe des **entretoises** et des **contreventements** en construction : on ne renforce pas le poteau, on l'empêche de prendre sa forme la plus facile.

## 6. La longueur efficace : un seul nombre pour toutes les liaisons

[COURS] Séance 6, réponse 7. On écrit toutes les charges sous la forme \(F_c = \pi^2EI/L_{eff}^2\) avec \(L_{eff} = Kl\) : c'est la longueur d'une poutre appui-appui fictive ayant la même charge critique. \(K = 2\) (encastré-libre), 1 (appui-appui), ≈ 0,699 (encastré-appui), 0,5 (encastré-encastré). Plus \(K\) est petit, plus les liaisons bloquent la rotation et plus \(F_c\) est grand.

[AJOUT] **Lecture géométrique.** \(L_{eff}\) est la distance entre deux **points d'inflexion** du mode, les points où la courbure change de signe et où le moment est nul. Entre deux tels points, la poutre se comporte exactement comme une poutre appui-appui.

- Encastré-encastré : le mode \(1 - \cos(2\pi x/l)\) a ses inflexions en \(l/4\) et \(3l/4\). La moitié centrale, de longueur \(l/2\), flambe comme une poutre appui-appui : \(K = 0{,}5\).
- Encastré-libre : le mode est la moitié d'une sinusoïde de longueur \(2l\) : \(K = 2\).

Ça permet de retrouver \(K\) d'un coup d'œil sur la forme du mode.

## 7. Le poids des hypothèses d'Euler

[COURS] Séance 6, réponse 8 : \(E = 210\) GPa, \(l = 3\) m, \(I = 8\times10^{-6}\) m⁴, \(A = 4\times10^{-3}\) m². Les contraintes \(F_c/A\) valent 115, 461, 942 et 1842 MPa. Seul le cas encastré-force donnée reste sous la limite élastique de 355 MPa. Dans les autres cas, la poutre plastifie avant le flambage élastique : Euler suppose une poutre **élancée, droite, élastique et parfaitement chargée**.

[AJOUT] On peut prévoir ce résultat avec l'**élancement**. On pose \(\rho = \sqrt{I/A}\) (le rayon de giration, une sorte d'« épaisseur moyenne » de la section) et l'élancement \(\bar\lambda = L_{eff}/\rho\). Alors
\[ \sigma_c = \frac{F_c}{A} = \frac{\pi^2E}{\bar\lambda^2} \]
Le flambage est élastique si \(\sigma_c < \sigma_y\), soit \(\bar\lambda > \pi\sqrt{E/\sigma_y} \approx 76\) pour l'acier S355. Ici \(\rho = \sqrt{8\times10^{-6}/4\times10^{-3}} \approx 4{,}5\) cm. Appui-appui : \(\bar\lambda = 3/0{,}045 \approx 67 < 76\), donc plastification d'abord. Encastré-libre : \(\bar\lambda \approx 134 > 76\), flambage élastique. C'est exactement le constat de la séance.

Chaque hypothèse d'Euler a son poids :

- **Élastique** : si \(\sigma_c > \sigma_y\), la formule ne s'applique plus (le module « vu » par la poutre chute en plasticité).
- **Droite et parfaitement chargée** : un défaut ou une excentricité transforme la bifurcation en flexion progressive (chapitre 2, cas avec défaut).
- **\(EI\) constant** : sinon, l'équation (1) garde \((EIv'')''\) et les solutions ne sont plus des sinus.

## 8. Ce que la théorie linéaire ne dit pas

Le calcul linéaire donne \(F_c\) et la **forme** du mode, mais pas son **amplitude** : \(v = A\sin(\pi x/l)\) avec \(A\) quelconque. Il ne dit donc pas ce que fait la poutre après le seuil : se courbe-t-elle doucement, ou s'effondre-t-elle ?

[COURS] Diapos 11 à 15. Un premier essai garde la non-linéarité des rotations modérées : \(\varepsilon = u' + v'^2/2\) (allongement de la ligne moyenne) et \(K = -v''\) (courbure). Le PPV donne \(N = ES(u' + v'^2/2)\), \(M = EIv''\), et l'on retrouve \(EIv^{(4)} + Fv'' = 0\). Mais \(u' + v'^2/2 = -F/ES\) est constant : l'énergie n'a aucun terme pour fixer l'amplitude. **Pas de post-flambage avec ce modèle.**

[EXPLICATION] La non-linéarité retenue ici porte sur l'**allongement**. Or une poutre qui flambe ne s'allonge presque pas : elle se courbe. La vraie non-linéarité est dans la **courbure** quand les rotations deviennent grandes, \(K = -v''\) n'étant qu'une approximation. Il faut donc un modèle où la courbure est exacte.

## 9. L'elastica : la courbure exacte

[COURS] Diapos 16-17. On suppose la poutre **inextensible** et on décrit sa forme par l'angle \(\theta(X)\) qu'elle fait avec l'axe, \(X\) étant l'abscisse le long de la poutre. La courbure exacte est \(K = d\theta/dX\). Comme la longueur ne change pas, la projection sur l'axe vaut \(\int_0^l\cos\theta\,dX\), et le bout avance de \(\int_0^l(1 - \cos\theta)\,dX\). L'énergie est
\[ P(\theta, F) = \int_0^l\Big(\frac{EI}{2}\theta'^2 + F(\cos\theta - 1)\Big)dX \qquad (5) \]
Elle n'est plus quadratique : les rotations finies introduisent une non-linéarité géométrique.

[COURS] Équilibre \(\delta P = 0\) : \(\theta'' + \frac{F}{EI}\sin\theta = 0\), \(\theta'(0) = \theta'(l) = 0\).

[AJOUT] C'est **l'équation du pendule** : \(\ddot\theta + \frac gl\sin\theta = 0\). La forme d'une poutre flambée est mathématiquement le mouvement d'un pendule, \(X\) jouant le rôle du temps. Euler l'a appelée l'*elastica*. Pour de petites amplitudes, le pendule oscille comme un sinus ; quand l'amplitude grandit, sa période s'allonge un peu : c'est exactement l'effet non linéaire qui va fixer la branche.

## 10. Koiter sur l'elastica : la branche bifurquée

[COURS] Diapos 17 à 20 et séance 6, réponses 9 à 12. On développe \(\cos\theta = 1 - \frac{\theta^2}{2} + \frac{\theta^4}{24} + \dots\) :
\[ P_2 = \frac12\int_0^l(EI\theta'^2 - F\theta^2)\,dX,\qquad P_3 = 0,\qquad P_4 = \frac{F}{24}\int_0^l\theta^4\,dX \]

1. **\(P_2\) donne la charge critique.** \(P_2\) compare la flexion (positive) et le travail de la compression (négatif). \(\delta P_2 = 0\) donne \(EI\theta_1'' + F_c\theta_1 = 0\), d'où \(F_c = \pi^2EI/l^2\) et \(\theta_1 = \cos(\pi X/l)\).
2. **\(P_3 = 0\) par symétrie.** \(P(-\theta) = P(\theta)\) : aucun terme impair. Donc \(\lambda_1 = 0\), la bifurcation est symétrique, et \(\theta_2 = 0\).
3. **\(P_4\) donne le signe.** \(\int_0^l\cos^4\frac{\pi X}{l}dX = \frac{3l}{8}\), donc \(P_4(\theta_1) = \frac{F_c}{24}\cdot\frac{3l}{8}\). \(\frac{dP_2}{dF}(\theta_1) = -\frac12\int\theta_1^2 = -\frac l4\). D'où \(\lambda_2 = -2P_4/P'_2 = F_c/8 > 0\).

\[ \frac{F - F_c}{F_c} \approx \frac{a^2}{8} \]

[[img:docs/ib/elastica.png]]

[COURS] La bifurcation est **surcritique** (symétrique stable), mais la réserve est très faible : pour \(a = 0{,}1\) rad, \(F - F_c = F_c/800\). Après flambage, l'amplitude augmente à force quasiment constante.

[AJOUT] Ordres de grandeur : à \(a = 0{,}5\) rad (environ 29°, une poutre déjà très courbée), la force n'a augmenté que de 3 %. Pour l'ingénieur, \(F_c\) est donc **la charge de ruine** d'un poteau, même si la théorie classe la bifurcation comme stable. Et comme la bifurcation est stable, la poutre est peu sensible aux défauts (pas de chute en \(a_0^{2/3}\) comme au chapitre 2) : la formule d'Euler reste fiable tant qu'on est élastique.

:::box
**À quoi ça sert en exo**

- Charge critique : équation, solution générale, quatre conditions, déterminant, plus petite racine (cas 1, Q1 à Q6).
- Toujours comparer \(F_c/A\) à la limite élastique (Q8).
- Post-flambage : développer l'énergie, \(P_2\) → \(F_c\) et mode, \(P_3 = 0\) par symétrie, \(P_4\) → \(\lambda_2\), conclure sur le signe (Q9 à Q12).
:::

:::qcm Vérification — chapitre 3 en profondeur
1. Pourquoi la RDM de 1A ne prédit-elle pas le flambage ?
a) Parce qu'elle néglige le poids
b) Parce qu'elle écrit l'équilibre dans la position non déformée : le problème est linéaire, avec une solution unique
c) Parce qu'elle utilise \(E\) au lieu de \(EI\)
d) Parce qu'elle suppose la poutre encastrée
= b · Il faut écrire l'équilibre dans la position déformée pour faire apparaître \(-Nv'\).
2. Une règle de 3 cm × 1 mm flambe…
a) dans le sens de sa largeur
b) dans le sens de sa faible épaisseur, où \(I\) est le plus petit
c) dans les deux sens à la fois
d) jamais
= b · \(I = bh^3/12\) est 900 fois plus petit dans ce sens.
3. Au bout libre d'une poutre comprimée, la condition d'effort transversal nul est…
a) \(v''' = 0\)
b) \(EIv''' + Fv' = 0\)
c) \(v' = 0\)
d) \(v = 0\)
= b · La force, inclinée par rapport à la poutre tournée, a une composante transversale.
4. Ajouter un appui au milieu d'une poutre appui-appui…
a) ne change rien
b) double la charge critique
c) quadruple la charge critique, en forçant le mode 2
d) la divise par deux
= c · \(F_2 = 4\pi^2EI/l^2\).
5. La longueur efficace d'une poutre encastrée-encastrée vaut \(l/2\) parce que…
a) elle est deux fois plus courte
b) son mode a deux points d'inflexion distants de \(l/2\), entre lesquels elle se comporte comme une poutre appui-appui
c) elle est deux fois plus raide
d) par convention
= b · Inflexions en \(l/4\) et \(3l/4\).
6. Avec \(\sigma_y = 355\) MPa et \(E = 210\) GPa, le flambage d'Euler est élastique si l'élancement dépasse environ…
a) 20
b) 76
c) 150
d) 355
= b · \(\pi\sqrt{E/\sigma_y} \approx 76\).
7. Pourquoi le modèle à rotations modérées ne prédit-il pas de post-flambage ?
a) Parce que \(EI\) est nul
b) Parce que sa non-linéarité porte sur l'allongement, constant ici, alors que la poutre se courbe sans s'allonger
c) Parce que la charge est trop faible
d) Parce qu'il est faux
= b · Il faut la courbure exacte : l'elastica.
8. L'équation de l'elastica \(\theta'' + \frac{F}{EI}\sin\theta = 0\) est celle…
a) de la chaleur
b) du pendule
c) des ondes
d) de Laplace
= b · \(X\) joue le rôle du temps.
9. Pourquoi \(F_c\) est-il en pratique la charge de ruine d'un poteau, alors que la bifurcation est stable ?
a) Parce que la poutre casse au seuil
b) Parce que la force n'augmente presque plus après le seuil : +1/800 à 0,1 rad
c) Parce que \(\lambda_2 < 0\)
d) Parce que la bifurcation est asymétrique
= b · Réserve post-critique très faible.
:::
