# Chapitre 3 : flambage des poutres

*Instabilités et bifurcations des structures minces · N. Damil · fiche · le chapitre le plus probable à l'examen*

:::box
**Où on va**

*Première lecture : lis seulement les encadrés « Première lecture » de chaque partie, puis les « À retenir ». Les « Détails » repliés sont à retrouver dans tes docs le jour de l'examen, pas à apprendre.*

[COURS] Diapo 2 : *calculer la charge critique \(F_c\)* et *l'interpréter comme une bifurcation*. Question clé (diapo 3) : à quelle charge la structure devient-elle instable ?

[AJOUT] Le chapitre fait trois choses. (1) Il écrit l'équation de la poutre et trouve \(F_c\) par un problème aux valeurs propres : c'est le calcul linéaire. (2) Il montre qu'un modèle à rotations modérées ne dit rien de l'après-flambage. (3) Il prend la courbure exacte et applique Koiter pour obtenir la branche bifurquée : c'est le calcul non linéaire.
:::

## 1. Les équations de la poutre

:::box
**Première lecture**

L'**idée** : on écrit l'équilibre d'un petit bout de poutre **déjà courbée**. L'effort normal \(N\), appliqué sur une poutre inclinée de \(v'\), crée un moment en plus : c'est le terme \(-Nv'\).

**Ce qui te sert** : l'équation \((EIv'')'' - Nv'' = 0\), avec \(N = -F\) en compression. Elle est dans le cours, diapos 4-5.

**Quand** : le point de départ de tout exercice de charge critique de poutre.
:::


[COURS] Diapos 4-5. Dans une poutre, les efforts intérieurs d'une section sont résumés par :

- \(N\) : l'**effort normal**, la force le long de la poutre. **Positif en traction, négatif en compression** ;
- \(T\) : l'**effort tranchant**, la force perpendiculaire à la poutre ;
- \(M\) : le **moment fléchissant**, ce qui fait tourner la section et courbe la poutre.

\(v(x)\) est la **flèche**, le déplacement perpendiculaire à l'axe. \(f\) est une charge répartie (le poids par exemple).

[COURS] En petites déformations, sans charge répartie, en écrivant l'équilibre d'un petit morceau de poutre **dans sa position déformée** :
\[ N' = 0,\qquad T' = 0,\qquad M' + T - Nv' = 0 \quad\Rightarrow\quad M'' - Nv'' = 0 \]
Avec la loi de comportement \(M = EIv''\) :
\[ (EIv'')'' - Nv'' = 0 \qquad (1) \]

- \(E\) : module d'Young du matériau (sa raideur) ;
- \(I\) : **moment quadratique** de la section par rapport à l'axe de flexion. Il mesure la résistance de la forme de la section à la flexion : une règle est bien plus raide à plat sur la tranche que sur la face ;
- \(EI\) : la **rigidité en flexion**.

[EXPLICATION] Le terme \(-Nv'\) est celui qui fait tout. Il vient de ce que l'effort normal, appliqué sur une poutre déjà déviée de \(v'\), crée un moment supplémentaire. Si on écrivait l'équilibre dans la position non déformée, ce terme disparaîtrait et on ne verrait jamais le flambage.

## 2. Calculer la charge critique

:::box
**Première lecture**

L'**idée** : on cherche les charges \(F\) pour lesquelles la poutre peut être courbée (\(v \neq 0\)) **et** en équilibre. C'est un problème aux valeurs propres.

**La démarche** (encadré « Méthode » plus bas) : solution générale avec \(A, B, C, D\) → quatre conditions aux limites → déterminant nul → plus petite racine \(kl\) → \(F_c = k^2 EI\).

**Ce qui te sert** : les conditions aux limites (tableau) et les quatre cas, résumés par la longueur efficace : \(F_c = \pi^2 EI/L_f^2\). Tout est dans le cours : à retrouver, pas à apprendre.
:::


[COURS] Diapo 6. On prend \(EI\) constant et une compression d'intensité \(F > 0\) : \(N' = 0\) et \(N(L) = -F\), donc \(N = -F\) partout. L'équation (1) devient
\[ v^{(4)} + \frac{F}{EI}v'' = 0,\qquad k = \sqrt{\frac{F}{EI}} \]
La recherche de \(F_c\) est un **problème aux valeurs propres** : on cherche les \(F\) pour lesquels il existe une solution \(v(x) \neq 0\). La solution générale est
\[ v(x) = A\sin(kx) + B\cos(kx) + Cx + D \]
\(A\), \(B\), \(C\), \(D\) se déterminent avec les conditions aux limites. \(v(x)\) est le **mode de flambage**, la forme prise par la poutre.

[COURS] Diapo 7. Conditions aux limites en \(x_0\) (une extrémité) :

| Liaison | Conditions sur le déplacement | Conditions sur les efforts |
|---|---|---|
| appui simple | \(v = 0\) | \(M = 0 \Rightarrow v'' = 0\), \(N = 0\) |
| articulation | \(u = 0\), \(v = 0\) | \(M = 0 \Rightarrow v'' = 0\) |
| encastrement | \(u = 0\), \(v = 0\), \(v' = 0\) | — |
| force donnée \((F_1, F_2)\) | — | \(N = F_1\), \(T = F_2\), \(M = 0\) |
| articulation mobile + force \(F\) | \(v = 0\) | \(N = -F\), \(M = 0\) |

[EXPLICATION] Un **appui** ou une **articulation** bloque le déplacement mais laisse tourner : \(v = 0\) et moment nul, donc \(v'' = 0\). Un **encastrement** bloque aussi la rotation : \(v = 0\) et \(v' = 0\). Un **bord libre** sans force transversale : \(M = 0\) et \(T = 0\). Comme \(T = Nv' - M'\) (diapo 14), cela donne \(v'' = 0\) et \(v''' + k^2 v' = 0\).

### Le cas du cours : appui – appui (diapo 8)

\(v(0) = v''(0) = 0\) et \(v(l) = v''(l) = 0\) donnent \(B = D = 0\), \(C = 0\) et \(A\sin(kl) = 0\). Pour une solution non nulle, \(A \neq 0\), donc \(\sin(kl) = 0\), soit \(kl = n\pi\). La plus petite valeur, \(kl = \pi\), donne
\[ v(x) = \sin\frac{\pi x}{l},\qquad F_c = \frac{\pi^2 EI}{l^2}\quad \text{(charge critique d'Euler)} \]

:::box
**Deux étapes que le calcul saute** [AJOUT]

**Pourquoi « \(A = 1\) » ?** C'est une **normalisation**. Au seuil, n'importe quel \(A \neq 0\) donne une solution (le signe de \(A\) dit seulement de quel côté la poutre se courbe) : le calcul fixe la forme du mode, pas sa taille. On prend \(A = 1\) pour avoir une forme propre à représenter. Même chose pour le mât plus bas : \(v = B(\cos kx - 1)\) avec \(B = -1\).

**Pourquoi la plus petite valeur de \(kl\) ?** On veut une poutre courbée, donc \(v \neq 0\), donc \(A \neq 0\). La condition \(A\sin(kl) = 0\) impose alors \(\sin(kl) = 0\), soit \(kl = n\pi\), et chaque \(n\) donne une force \(F_n = n^2\pi^2EI/l^2 = n^2F_1\). En montant la charge depuis 0, \(F_1\) est donc la **première** force pour laquelle une solution \(v(x) \neq 0\) existe (une solution non triviale, ou équilibre adjacent) : c'est le premier point de bifurcation. Avant \(F_1\), la seule solution est la poutre droite, et elle est stable. À \(F_1\), elle perd sa stabilité : \(F_1\) est la charge critique.

*Précision :* l'existence d'un \(v \neq 0\) ne suffit pas seule (sinon \(F_2, F_3, \dots\) seraient aussi des pertes de stabilité). C'est le ch. 2, § 7.3 qui fait le lien : à la **première** de ces charges, la raideur \(P_2\) s'annule dans la direction du mode alors qu'elle était positive dans toutes les directions juste avant. Les suivantes arrivent sur une poutre déjà instable : la poutre réelle a déjà pris la forme courbée du mode 1 (branche bifurquée stable), donc les modes 2, 3… n'ont pas d'effet, sauf si un appui intermédiaire empêche le mode 1.
:::

[[sim:ibmin]]

### Les trois autres cas (séance de synthèse 6, cas d'étude 1)

[COURS] Ces cas ne sont pas dans le chapitre, mais la séance de synthèse 6 les traite avec la même méthode (questions 4 à 7). Le détail est dans la fiche de la séance.

- **Encastré en 0, libre en \(l\)** (un mât). En 0 : \(v = v' = 0\). En \(l\) : \(v'' = 0\) et \(v''' + k^2 v' = 0\). La dernière condition donne \(C = 0\), puis \(A = 0\), \(D = -B\), et \(v''(l) = -Bk^2\cos(kl) = 0\). Donc \(\cos(kl) = 0\) et \(kl = \pi/2\) :
\[ F_c = \frac{\pi^2 EI}{4\,l^2},\qquad v = 1 - \cos\frac{\pi x}{2l} \]
- **Encastré – encastré.** Le déterminant s'écrit \(kl\sin(kl) + 2\cos(kl) - 2 = 0\). Sa plus petite racine non nulle est \(kl = 2\pi\) :
\[ F_c = \frac{4\pi^2 EI}{l^2} \]
- **Encastré en 0, appui en \(l\).** On obtient \(\tan(kl) = kl\), dont la plus petite racine est \(kl \approx 4{,}493\) :
\[ F_c \approx 20{,}19\,\frac{EI}{l^2} \approx 2{,}05\,\frac{\pi^2 EI}{l^2} \]

[COURS] On résume avec la **longueur efficace** \(L_f = Kl\) (notée \(L_{eff}\) dans la séance) : \(F_c = \pi^2 EI / L_f^2\), avec \(L_f = l\), \(2l\), \(l/2\) et environ \(0{,}7\,l\) dans ces quatre cas. Plus la poutre est tenue, plus \(L_f\) est court et plus \(F_c\) est grand.

[[img:docs/ib/modes.png]]

:::box
**Méthode pour un exo de charge critique**

1. Écrire \(N\) (souvent \(N = -F\)) et l'équation \(v^{(4)} + k^2 v'' = 0\).
2. Écrire la solution générale avec \(A\), \(B\), \(C\), \(D\), et ses dérivées \(v'\), \(v''\), \(v'''\).
3. Traduire les quatre conditions aux limites (deux à chaque bout) en quatre équations linéaires.
4. Système homogène : une solution non nulle exige un **déterminant nul**. C'est l'équation en \(kl\).
5. Prendre la **plus petite** racine non nulle, puis \(F_c = k^2 EI\). Le mode s'obtient en reportant dans le système.
:::

[COURS] Diapos 9-10. Interprétation : avant \(N_{cr}\), une seule solution \(v = 0\). À \(N_{cr}\), une solution non triviale apparaît. Après, plusieurs solutions coexistent (branche fondamentale et branche bifurquée). **Message clé : flambage = bifurcation d'équilibre.**

## 3. Un modèle à rotations modérées : il ne voit pas l'après-flambage

:::box
**Première lecture**

L'**idée** : on garde la non-linéarité \(v'^2/2\), on retrouve bien \(F_c\)… mais rien sur l'**après**-flambage.

**Ce qui te sert** : la raison. Comme \(N = -F\) est constant, l'allongement \(u' + v'^2/2\) est fixé, et l'énergie ne contient aucun terme qui fixe l'amplitude du mode. Ce modèle dit **quand** ça flambe, pas **comment** ça continue.
:::


[COURS] Diapos 11 à 15. On garde le terme non linéaire en écrivant (hypothèse de Love-Kirchhoff : les sections restent droites et perpendiculaires à la ligne moyenne) :
\[ \gamma_{11} = \varepsilon + x_2 K,\qquad \varepsilon = u' + \frac{v'^2}{2}\ \text{(allongement de la ligne moyenne)},\qquad K = -v''\ \text{(courbure)} \]
\[ W = \int_0^l \Big(\frac{ES}{2}\Big(u' + \frac{v'^2}{2}\Big)^2 + \frac{EI}{2}v''^2\Big)dx \qquad (3) \]
où \(S\) est l'aire de la section. Le PPV donne \(N = ES(u' + v'^2/2)\), \(M = EIv''\), et l'équilibre
\[ N' + f_1 = 0,\qquad -M'' + (Nv')' + f_2 = 0 \]
Pour une force de compression en bout, \(N = -F\) et on retrouve \(EIv^{(4)} + Fv'' = 0\) (4). Comme \(u' + v'^2/2 = -F/ES\) est **constant**, l'énergie ne contient aucun terme qui fixe l'amplitude du mode. **Ce modèle ne prédit pas de post-flambage** (diapo 15) : il donne \(F_c\), mais pas ce qui se passe après.

## 4. La courbure exacte et la branche bifurquée

:::box
**Première lecture**

L'**idée** : on décrit la poutre par l'angle exact \(\theta\), avec la vraie courbure. Le travail de la force contient \(\cos\theta\), et son développement apporte un terme en \(\theta^4\) : \(P_4\).

**Ce qui te sert** : on applique Koiter (ch. 2, partie 6). \(P_2\) redonne \(F_c\), \(P_3 = 0\) (symétrie), \(P_4\) donne \(\lambda_2 = F_c/8 > 0\) : bifurcation **symétrique stable**, mais à peine (l'amplitude monte à force presque constante).

**Quand** : toute question « après le flambage », « nature de la bifurcation » ou « amplitude du mode ».
:::


[COURS] Diapos 16-17. On suppose la poutre **inextensible** (\(\varepsilon = 0\)). On repère la forme par l'angle \(\theta(X)\) de la poutre avec l'axe, où \(X\) est l'abscisse le long de la poutre. La courbure exacte est \(K = d\theta/dX\). L'énergie potentielle, avec un appui simple, s'écrit
\[ P(\theta, F) = \int_0^l \Big(EI\frac{\theta'^2}{2} + F(\cos\theta - 1)\Big)dX \qquad (5) \]
Elle n'est plus quadratique : les rotations finies introduisent une non-linéarité géométrique.

[EXPLICATION] Le terme \(F(\cos\theta - 1)\) est le travail de la force : la projection de la poutre sur l'axe vaut \(\int\cos\theta\,dX\), donc l'extrémité avance de \(\int(1 - \cos\theta)\,dX\).

[COURS] Équilibre \(\delta P = 0\) :
\[ \theta'' + \frac{F}{EI}\sin\theta = 0,\qquad \theta'(0) = \theta'(l) = 0 \]
[AJOUT] C'est l'équation du pendule : la poutre flambée a la même forme mathématique qu'un pendule qui oscille. C'est l'**elastica** d'Euler.

[COURS] Diapos 17 à 20. Avec \(\cos\theta = 1 - \theta^2/2 + \theta^4/24 + \dots\) :
\[ P_2 = \frac12\int_0^l (EI\theta'^2 - F\theta^2)\,dX,\qquad P_3 = 0\ \text{(symétrie } P(-\theta) = P(\theta)),\qquad P_4 = \frac{F}{24}\int_0^l \theta^4\,dX \]

1. **Charge critique.** \(\delta P_2 = 0\) donne \(EI\theta_1'' + F_c\theta_1 = 0\), \(\theta_1'(0) = \theta_1'(l) = 0\). D'où \(F_c = \pi^2 EI / l^2\) (déjà vu) et le mode \(\theta_1 = \cos(\pi X / l)\).
2. **Symétrie.** \(P_3 = 0\), donc \(\lambda_1 = 0\) et \(\theta_2 = 0\) : la bifurcation est symétrique.
3. **Calcul de \(\lambda_2\).** \(P_4(\theta_1) = \frac{F_c}{24}\int_0^l \cos^4\frac{\pi X}{l}\,dX = \frac{F_c}{24}\cdot\frac{3l}{8}\) et \(\frac{dP_2}{dF}(\theta_1) = -\frac12\int_0^l\theta_1^2\,dX = -\frac{l}{4}\). Donc
\[ \lambda_2 = -2\,\frac{P_4(\theta_1)}{P'_2(\theta_1)} = \frac{F_c}{8} > 0 \quad\Rightarrow\quad \text{bifurcation symétrique stable} \]
4. **Branche bifurquée :** \(\dfrac{F - F_c}{F_c} \approx \dfrac{a^2}{8}\), où \(a\) est l'amplitude angulaire du mode.

:::box
**Calculer l'amplitude du mode**

[AJOUT] Même méthode qu'au ch. 2 (§ 5), avec \(\theta \approx a\,\theta_1 = a\cos\frac{\pi X}{l}\) : \(a\) est l'angle de la poutre aux appuis (\(X = 0\)).
1. **Équilibre sur la branche** (bifurcation symétrique, \(\lambda_1 = 0\)) : \(F - F_c = \lambda_2\,a^2\), avec \(\lambda_2 = F_c/8\). C'est le \(\lambda - \lambda_c = C_3 a^2\) du ch. 2 avec \(C_3 = \lambda_2\).
2. **On isole \(a\) :**
\[ a = \pm\sqrt{\frac{F - F_c}{\lambda_2}} = \pm\sqrt{\frac{8\,(F - F_c)}{F_c}} \]
Le signe \(\pm\) = le côté où la poutre part. \(a\) n'existe que pour \(F > F_c\) (\(\lambda_2 > 0\)).
3. **On revient à la flèche** \(v\) : \(v' = \sin\theta \approx \theta\), donc \(v(X) = \int_0^X a\cos\frac{\pi s}{l}\,ds = \frac{a\,l}{\pi}\sin\frac{\pi X}{l}\). La flèche au milieu vaut
\[ v_{\max} = \frac{a\,l}{\pi} = \frac{l}{\pi}\sqrt{\frac{8\,(F - F_c)}{F_c}} \]

**Le lien avec \(A\) (§ 2) :** la flèche a la forme \(A\sin\frac{\pi X}{l}\) du calcul linéaire, et c'est maintenant le terme \(P_4\) qui fixe \(A = a\,l/\pi\). Le calcul linéaire laissait \(A\) libre (d'où la normalisation \(A = 1\)) ; le non linéaire donne sa valeur.

**Ordre de grandeur :** \(F = 1{,}01\,F_c\) donne \(a = \sqrt{0{,}08} \approx 0{,}28\) rad (16°) et \(v_{\max} \approx 0{,}09\,l\). 1 % de force en plus, une flèche de 9 % de la longueur : c'est le « l'amplitude augmente à force quasiment constante » du cours. La formule vaut près du seuil ; la poutre du schéma interactif du § 2 est tracée avec l'elastica exacte et donne bien 16° à \(F = 1{,}01\,F_1\).
:::

[[img:docs/ib/elastica.png]]

[COURS] Diapo 20 : la bifurcation est sur-critique (la charge augmente après le seuil), mais la « réserve » non linéaire est très faible. Pour \(a = 0{,}1\) rad, \(F - F_c = F_c/800\). **Après flambage, l'amplitude augmente à force quasiment constante.**

[AJOUT] Conséquence d'ingénieur : même si la branche est « stable », un poteau qui a flambé n'apporte plus de résistance supplémentaire. On dimensionne donc avec \(F_c\) comme charge limite.

## 5. Pourquoi trois modèles de poutre ?

:::box
**Où on va** · *transition ajoutée*

Le chapitre calcule la même poutre trois fois. Ce n'est pas de la répétition : chaque modèle répond à une question que le précédent laisse ouverte.
:::

[AJOUT]

| Modèle | Ce qu'il donne | Ce qu'il ne donne pas |
|---|---|---|
| équilibre sur la poutre courbée, \(EIv'''' + Fv'' = 0\) (parties 1-2) | \(F_c\) et la forme du mode | la taille du mode : \(A\) reste libre |
| rotations modérées, terme \(v'^2/2\) (partie 3) | le même \(F_c\), cette fois par le PPV | toujours pas l'amplitude : aucun terme d'ordre 4 |
| courbure exacte, angle \(\theta\) (partie 4) | \(F_c\), la **nature** (symétrique stable) et l'**amplitude** \(a = \pm\sqrt{8(F - F_c)/F_c}\) | rien de plus utile ici ; la formule vaut près du seuil |

**Pourquoi il faut un terme d'ordre 4.** Avec la seule partie quadratique \(P_2\), l'équilibre au seuil accepte **toute** amplitude (ch. 2, partie 5, « Comment on calcule l'amplitude »). C'est le \(A\) libre de la partie 2. Seul un terme \(P_4\) fixe \(a\). Pour la poutre appuyée, les rotations modérées n'en donnent pas, parce que \(N = -F\) reste constant. La courbure exacte en donne un, par \(\cos\theta \approx 1 - \theta^2/2 + \theta^4/24\).

**Le contraste avec la plaque (fiche 4, partie 8).** Pour la plaque, le modèle à rotations modérées (von Kármán) suffit à fixer l'amplitude : en se bombant, la plaque étire sa surface moyenne, et cette membrane tendue donne \(\lambda_2 > 0\) nettement. La poutre, elle, n'a pas cette membrane : sa réserve après flambage est minuscule (\(\lambda_2 = F_c/8\)).

**À l'examen.** Charge critique → méthode de la partie 2. Nature, amplitude, « que se passe-t-il après » → partie 4.

[[sim:ibmod]]

:::box
**À retenir**

- Le calcul linéaire donne \(F_c\) et la forme du mode, jamais sa taille.
- La taille du mode et la nature demandent un terme d'ordre 4 dans l'énergie. Pour la poutre, il vient de la courbure exacte.
- Après \(F_c\), la poutre continue à porter, mais à force presque constante : on dimensionne avec \(F_c\).
:::

:::qcm Vérification — chapitre 3
1. Dans le cours, une compression d'intensité \(F > 0\) correspond à…
a) \(N = F\)
b) \(N = -F\)
c) \(T = -F\)
d) \(M = -F\)
= b · Convention de la RDM : \(N\) positif en traction.
2. D'où vient le terme \(-Nv''\) dans \((EIv'')'' - Nv'' = 0\) ?
a) Du poids de la poutre
b) De l'équilibre écrit dans la position déformée : l'effort normal sur une poutre déviée crée un moment
c) De la loi de comportement
d) De la dilatation thermique
= b · Sans lui, pas de flambage.
3. Poutre appui – appui. Quelles conditions aux limites en \(x = 0\) ?
a) \(v = 0\), \(v' = 0\)
b) \(v = 0\), \(v'' = 0\)
c) \(v'' = 0\), \(v''' = 0\)
d) \(v' = 0\), \(v'' = 0\)
= b · Un appui bloque le déplacement et laisse tourner : moment nul.
4. Pourquoi prend-on la **plus petite** racine \(kl\) ?
a) Par convention
b) Parce que la poutre flambe dès que la première valeur critique est atteinte en montant la charge
c) Parce que les autres sont complexes
d) Pour simplifier le calcul
= b · Les racines suivantes correspondent à des modes plus « ondulés », jamais atteints en pratique.
5. Une poutre encastrée en bas, libre en haut. Sa charge critique comparée à appui – appui de même longueur ?
a) 4 fois plus grande
b) identique
c) 4 fois plus petite
d) 2 fois plus petite
= c · \(L_f = 2l\), donc \(F_c = \pi^2EI/(4l^2)\).
6. Que dit le modèle à rotations modérées (§ 3) sur l'après-flambage ?
a) La bifurcation est symétrique stable
b) Rien : l'énergie ne fixe pas l'amplitude, il ne prédit pas de post-flambage
c) La bifurcation est instable
d) La charge chute après le seuil
= b · \(u' + v'^2/2\) est constant : aucun terme d'ordre supérieur.
7. Avec la courbure exacte, \(\lambda_2 = F_c/8 > 0\). Que se passe-t-il après le flambage ?
a) La poutre claque
b) La force chute brutalement
c) L'amplitude augmente alors que la force reste presque constante
d) La poutre redevient droite
= c · Symétrique stable, mais \(F - F_c = F_c a^2/8\) : réserve très faible.
8. Pourquoi \(P_3 = 0\) pour l'elastica ?
a) Parce que \(F = F_c\)
b) Par symétrie : \(P(-\theta) = P(\theta)\), donc aucun terme impair
c) Parce que la poutre est inextensible
d) Par hasard
= b · Les deux côtés sont équivalents, d'où une bifurcation symétrique.
:::
