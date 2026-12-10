# Chapitre 4 en profondeur : le flambage des plaques

*Instabilités et bifurcations · compréhension profonde · avec la séance de synthèse 6, cas d'étude 2*

:::box
**Où on va**

Une plaque, c'est une poutre devenue surface. Le chapitre suit le même chemin que celui des poutres, avec une différence de fond qui change tout après le flambage : **une plaque ne peut pas se bomber sans étirer sa surface**.

Le fil : réduire un solide 3D à une surface (§ 1-2) → les efforts et l'équilibre (§ 3-4) → les équations de von Kármán (§ 5) → les conditions aux limites (§ 6) → l'énergie (§ 7) → la charge critique (§ 8) → la plaque rectangulaire (§ 9-10) → le post-flambage (§ 11).

Légende : [COURS] tes diapos et la séance 6, [EXPLICATION] développement d'un point du cours, [AJOUT] apport de ma part.
:::

## 1. Pourquoi les plaques

[AJOUT] Les plaques minces sont partout dès qu'on veut de la légèreté : la peau d'un fuselage, le pont d'un navire, l'âme d'une poutre en I (la partie verticale entre les deux semelles), les panneaux de façade, les caissons de ponts. La photo de la diapo 2 montre un panneau raidi qui a flambé. Comme pour les poutres, ces éléments cèdent souvent par flambage bien avant que le métal n'atteigne sa limite élastique : on le verra sur les chiffres de la séance 6.

## 2. Réduire un solide 3D à une surface

[COURS] Diapo 2. La théorie des plaques ramène un problème 3D à un problème 2D. La plaque occupe \(\Omega_0 = \omega\times\,]-\frac h2, \frac h2[\), où \(\omega\) est la **surface moyenne** et \(h\) l'épaisseur. Quatre hypothèses, et le poids de chacune :

- **H1, plaque mince** (\(h\) petit devant les autres dimensions). [AJOUT] C'est elle qui autorise à décrire toute l'épaisseur par ce qui se passe sur la surface moyenne. Sans elle, il faut un calcul 3D.
- **H2, efforts faibles ou nuls sur les faces** \(x_3 = \pm h/2\). [COURS] Avec H1, elle mène aux **contraintes planes** : \(S_{i3} = 0\) (1). Les contraintes ne vivent que dans le plan de la plaque.
- **H3, petites déformations, élasticité isotrope.** Elle donne une loi de Hooke simple (2).
- **H4, rotations faibles autour de \(Ox_3\), modérées autour de \(Ox_1\) et \(Ox_2\).** [AJOUT] C'est elle qui décide quels termes non linéaires on garde. La plaque peut s'incliner assez pour que \(w_{,\alpha}^2\) compte, mais pas au point qu'il faille la géométrie exacte (comme l'elastica pour la poutre).

## 3. Comment bouge la matière dans l'épaisseur

[COURS] Diapo 4. Hypothèse de **Love-Kirchhoff** (3) :
\[ u_3 = w(x_1,x_2),\qquad u_\alpha = u_\alpha(x_1,x_2) - x_3\,\frac{\partial w}{\partial x_\alpha} \]
\(w\) est la **flèche** (le déplacement perpendiculaire), \(u_\alpha\) les déplacements dans le plan de la surface moyenne. Les indices grecs valent 1 ou 2.

[AJOUT] **Image.** Trace des traits perpendiculaires sur la tranche d'un carnet épais, puis courbe-le sans faire glisser les pages : les traits restent droits et perpendiculaires à la surface courbée. Un point à la hauteur \(x_3\) se décale alors de \(-x_3 w_{,\alpha}\) dans le plan, car le trait a tourné de la pente \(w_{,\alpha}\).

[COURS] Diapo 5. Les déformations se séparent en deux parties (4)-(7) :
\[ \gamma^{3D}_{\alpha\beta} = \gamma_{\alpha\beta} + x_3K_{\alpha\beta},\qquad \gamma_{\alpha\beta} = \varepsilon_{\alpha\beta} + \frac12w_{,\alpha}w_{,\beta},\qquad K_{\alpha\beta} = -w_{,\alpha\beta} \]

- \(\gamma_{\alpha\beta}\) : l'**allongement de la surface moyenne** (effet membrane) ;
- \(K_{\alpha\beta}\) : la **courbure** (effet flexion), qui varie linéairement dans l'épaisseur.

[EXPLICATION] Le terme \(\frac12w_{,\alpha}w_{,\beta}\) est le cœur non linéaire. Un morceau de plaque qui s'incline de la pente \(w_{,\alpha}\) voit sa projection raccourcir : pour que la surface garde sa longueur, il faut que les déplacements dans le plan compensent. C'est exactement le \(v'^2/2\) de la poutre.

[AJOUT] **La différence capitale avec la poutre.** Une feuille de papier s'enroule en cylindre sans se déchirer (une seule courbure), mais elle ne peut pas épouser une sphère sans se froisser ou s'étirer : essaie d'aplatir une peau d'orange, elle se fend. Une surface ne peut prendre une forme **doublement courbée** qu'en changeant ses longueurs. Or un mode de flambage de plaque, \(\sin\frac{m\pi x}{L}\sin\frac{n\pi y}{b}\), est doublement courbé. Donc une plaque qui flambe **étire** sa surface moyenne ; une poutre, non. Tout le § 11 découle de cette remarque.

## 4. Efforts et équilibre

[COURS] Diapo 6. On intègre les contraintes dans l'épaisseur :
\[ N_{\alpha\beta} = \int_{-h/2}^{h/2}S_{\alpha\beta}\,dx_3\quad(8),\qquad M_{\alpha\beta} = \int_{-h/2}^{h/2}x_3S_{\alpha\beta}\,dx_3\quad(9) \]
\(N_{\alpha\beta}\) sont les **efforts de membrane** (forces par unité de longueur de bord, en N/m), \(M_{\alpha\beta}\) les **moments** (N·m/m). La puissance intérieure devient
\[ P_{int}(\delta u) = -\int_\omega(N_{\alpha\beta}\,\delta\gamma_{\alpha\beta} + M_{\alpha\beta}\,\delta K_{\alpha\beta})\,d\omega \]

[COURS] Diapo 7. Le PPV donne deux équilibres :
\[ M_{\alpha\beta,\alpha\beta} + (N_{\alpha\beta}w_{,\alpha})_{,\beta} + f_3 = 0\quad(10),\qquad N_{\alpha\beta,\beta} + f_\alpha = 0\quad(11) \]

[EXPLICATION] (11) est l'équilibre dans le plan, comme pour une membrane. (10) est l'équilibre transversal : la flexion (\(M_{\alpha\beta,\alpha\beta}\)) plus la composante transversale des efforts de membrane sur une plaque inclinée (\(N_{\alpha\beta}w_{,\alpha}\)). C'est ce second terme qui fait flamber, exactement comme \(-Nv''\) chez la poutre.

[COURS] Diapo 8. Comportement (12)-(13) :
\[ N_{\alpha\beta} = C\big((1-\nu)\gamma_{\alpha\beta} + \nu\gamma_{\lambda\lambda}\delta_{\alpha\beta}\big),\quad M_{\alpha\beta} = D\big((1-\nu)K_{\alpha\beta} + \nu K_{\lambda\lambda}\delta_{\alpha\beta}\big),\quad C = \frac{Eh}{1-\nu^2},\ D = \frac{Eh^3}{12(1-\nu^2)} \]
d'où \(M_{\alpha\beta,\alpha\beta} = -D\Delta^2w\).

[AJOUT] \(D\) croît comme \(h^3\) : une tôle deux fois plus épaisse est **huit fois** plus raide en flexion, mais seulement deux fois plus lourde. C'est tout l'intérêt (et le piège) des structures minces : en réduisant l'épaisseur, on gagne du poids et on perd très vite en résistance au flambage.

## 5. La fonction d'Airy et les équations de von Kármán

Le problème a trois inconnues de déplacement (\(u_1, u_2, w\)). On cherche à le réduire.

[COURS] Diapo 9. Sans force dans le plan (\(f_\alpha = 0\)), on écrit les efforts de membrane à partir d'une seule fonction \(F(x_1,x_2)\), la **fonction de contraintes** ou **fonction d'Airy** :
\[ N_{11} = F_{,22},\qquad N_{22} = F_{,11},\qquad N_{12} = -F_{,12} \]
L'équilibre dans le plan (11) est alors satisfait **automatiquement**. Avec la loi de comportement et la compatibilité, on obtient les **équations de von Kármán** :
\[ D\Delta^2w - [F,w] + f_3 = 0,\qquad \frac{1}{Eh}\Delta^2F + \frac12[w,w] = 0 \]
avec le **crochet** \([F,G] = F_{,11}G_{,22} + F_{,22}G_{,11} - 2F_{,12}G_{,12}\). On passe de trois inconnues à deux : \(w\) et \(F\).

[EXPLICATION] La première équation est l'équilibre transversal : \((N_{\alpha\beta}w_{,\alpha})_{,\beta} = [F,w]\) quand l'équilibre dans le plan est vérifié. La seconde est la **compatibilité** : les déformations de membrane obtenues à partir de \(F\) doivent provenir d'un vrai champ de déplacement.

[AJOUT] **Ce que dit la compatibilité.** \(\frac12[w,w] = w_{,11}w_{,22} - w_{,12}^2\) est, pour de petites pentes, la **courbure de Gauss** de la surface déformée : le produit des deux courbures principales. Elle est nulle pour un cylindre, positive pour une sphère. L'équation dit donc : *dès que la plaque prend une forme doublement courbée, des efforts de membrane apparaissent*. C'est la peau d'orange du § 3, mise en équation.

[AJOUT] Le signe devant \(f_3\) dépend de l'orientation choisie. Il est sans effet ici : dans tous les problèmes de flambage du cours, \(f_3 = 0\).

## 6. Les conditions aux limites

[COURS] Diapos 10-11 (\(\nu\) désigne la normale extérieure au bord) :

- **encastrement** : \(u_\alpha = 0\), \(w = 0\), \(\partial w/\partial\nu = 0\) ;
- **appui simple** : \(N_{\alpha\beta}\nu_\beta = 0\), \(w = 0\), \(M_{\alpha\beta}\nu_\alpha\nu_\beta = 0\) ;
- sur un **bord droit** appuyé, par exemple \(y = 0\) : \(w = 0\) et \(w_{,yy} = 0\).

[COURS] Séance 6, réponse 4. Sur un bord droit appuyé, \(w = 0\) tout le long du bord, donc sa dérivée seconde **le long** du bord est nulle. Le moment nul impose alors aussi la dérivée seconde **normale** nulle. D'où les **conditions de Navier** : \(w = 0\) et \(\Delta w = 0\). Elles permettent d'utiliser directement des fonctions sinusoïdales.

[COURS] Diapo 11, remarque : il existe beaucoup d'autres conditions, car elles portent sur quatre quantités (\(u_1, u_2, w, \partial w/\partial\nu\)), chacune fixée soit en déplacement, soit en effort (\(F_1, F_2, F_3, M_\tau\)).

## 7. L'énergie potentielle

[COURS] Diapos 12 à 17. On part d'une **fonctionnelle mixte** \(L(S,u) = \int(S:\gamma^{3D} - w^*(S)) - P_d(u)\), qui fait intervenir contraintes et déplacements à la fois. Comme \(S\) varie linéairement dans l'épaisseur, on l'intègre en \(h\), puis on élimine \(M\), puis les déplacements dans le plan grâce à \(F\). Pour une plaque appuyée ou encastrée, chargée dans son plan :
\[ P(w,F) = E_{fl}(w) - \frac12\int_\omega[F,w]\,w\,d\omega - \frac{1}{2Eh}\int_\omega(\Delta F)^2\,d\omega\qquad(14) \]
et \(\delta P = 0\) redonne von Kármán (15).

[AJOUT] Deux remarques :

- Le dernier terme est **négatif** : \(P\) n'est pas un minimum en \(F\) mais un **col**. C'est normal pour une fonctionnelle mixte : l'équilibre est un point stationnaire. La stabilité ne se lit donc que sur les variations en \(w\).
- Le poly écrit \(E_{fl} = \frac D2\int((\Delta w)^2 - 4(1-\nu)[w,w])\). Avec la définition du crochet, la forme habituelle est \(-(1-\nu)[w,w]\), cohérente avec la diapo 16. Sans effet en pratique : pour un rectangle avec \(w = 0\) au bord, \(\int[w,w]\,d\omega = 0\) (diapo 20).

## 8. La charge critique

[COURS] Diapo 18. **État fondamental** : la plaque reste plane (\(w = 0\)). Alors \(\Delta^2F = 0\) avec les efforts imposés au bord : c'est un problème d'**élasticité plane**. Exemple : une compression uniforme \(\lambda\) (en N/m) selon \(x_1\), \(F^0 = -\lambda x_2^2/2\), \(N^0 = \mathrm{diag}(-\lambda, 0)\).

[COURS] Diapo 19. On perturbe : \(f = F - F^0\). Alors \(P = P_2 + P_3\) (16) :
\[ P_2 = E_{fl}(w) - \frac\lambda2\int_\omega(w_{,1})^2\,d\omega - \frac{1}{2Eh}\int_\omega(\Delta f)^2\,d\omega,\qquad P_3 = -\frac12\int_\omega[f,w]\,w\,d\omega \]

[EXPLICATION] Le jeu est le même que pour la poutre. \(E_{fl}(w)\) est l'énergie de flexion, positive : elle s'oppose au flambage. \(-\frac\lambda2\int(w_{,1})^2\) est l'énergie que la compression libère quand la plaque ondule dans la direction \(x_1\) : ses bords se rapprochent, la force travaille. Le flambage survient quand le second l'emporte sur le premier pour une certaine forme \(w\).

[COURS] Diapo 20 et séance 6, réponse 3. \(\delta P_2 = 0\) :

- en \(f\) : \(\Delta^2f_1 = 0\) avec \(f_1 = \partial f_1/\partial\nu = 0\). En multipliant par \(f_1\) et en intégrant deux fois par parties, \(\int(\Delta f_1)^2 = 0\), donc \(f_1 = 0\). **Le mode est purement transversal** : \(U_1 = (w_1, 0)\) ;
- en \(w\) : le problème aux valeurs propres
\[ D\Delta^2w_1 + \lambda\frac{\partial^2w_1}{\partial x_1^2} = 0,\qquad w_1 = 0,\ \text{et } \Delta w_1 = 0 \text{ (appui) ou } \partial w_1/\partial\nu = 0 \text{ (encastrement)}\qquad(17) \]

[EXPLICATION] Que le mode soit purement transversal se comprend : au tout début du flambage, l'amplitude est infinitésimale, et l'étirement de la surface est du second ordre en amplitude. Il apparaîtra au § 11.

## 9. La plaque rectangulaire appuyée

[COURS] Séance 6, réponses 5-6. Plaque \(L\times b\), compression \(\lambda\) selon \(x\) (la direction de \(L\)), appuyée sur ses quatre bords. On choisit
\[ w_{mn} = W\sin\frac{m\pi x}{L}\sin\frac{n\pi y}{b} \]
qui vérifie \(w = 0\) et \(\Delta w = 0\) sur les quatre bords. \(m\) est le nombre de demi-ondes selon \(L\), \(n\) selon \(b\).

[[img:docs/ib/plaque-modes.png]]

[EXPLICATION] On remplace dans (17) : \(w_{mn,xx} = -(\frac{m\pi}{L})^2w_{mn}\) et \(\Delta^2w_{mn} = [(\frac{m\pi}{L})^2 + (\frac{n\pi}{b})^2]^2w_{mn}\). L'équation devient un simple nombre fois \(w_{mn}\), qui doit être nul :
\[ \lambda_{mn} = D\,\frac{[(\frac{m\pi}{L})^2 + (\frac{n\pi}{b})^2]^2}{(\frac{m\pi}{L})^2} = \frac{\pi^2D}{b^2}\,k_{mn},\qquad k_{mn} = \Big(\frac m\alpha + \frac{n^2\alpha}{m}\Big)^2,\qquad \alpha = \frac Lb \]
\(k_{mn}\) est le **coefficient de flambage**. Toute la physique est dans ce nombre sans dimension.

## 10. Quel mode, et pourquoi

[COURS] Séance 6, réponses 6-7.

- **\(n = 1\).** \(k_{mn}\) croît avec \(n\). [AJOUT] Onduler dans la largeur coûte de la flexion sans rien rapporter, car la compression n'agit que selon \(x\) : seules les ondulations selon \(x\) « libèrent » du travail.
- **\(m\) proche de \(\alpha\).** \(k_m = (\frac m\alpha + \frac\alpha m)^2\) est minimal pour \(m = \alpha\), où il vaut 4. Comme \(m\) est entier, on calcule \(k_m\) pour les entiers voisins de \(\alpha\) et on garde le plus petit.
- Résultats : \(\alpha = 1\) : \(m = 1\), \(k = 4\). \(\alpha = 1{,}5\) : \(k_1 = 4{,}694\), \(k_2 = 4{,}340\), donc le mode (2,1). \(\alpha = 2\) : \(m = 2\), \(k = 4\).

[[img:docs/ib/plaque-k.png]]

[AJOUT] **Image.** \(m = \alpha\) veut dire que chaque demi-onde mesure \(L/m = b\) : la plaque flambe en une **suite de bosses à peu près carrées**, alternativement vers le haut et vers le bas. Une plaque longue ne fait pas une grande bosse : elle se découpe en cases carrées de côté \(b\). D'où les festons de la figure (les « guirlandes ») : chaque courbe correspond à un nombre de bosses, et la plaque choisit toujours la plus basse.

[AJOUT] **Conséquence.** Pour une plaque longue, \(k \approx 4\) quelle que soit \(L\) : la longueur ne compte plus, seule la **largeur** \(b\) compte. C'est l'inverse de la poutre, où la longueur décide de tout. Le paramètre pertinent est le rapport largeur sur épaisseur \(b/h\), qui joue le rôle de l'élancement.

[COURS] Séance 6, réponse 8. Plaque longue : \(\lambda_c = 4\pi^2D/b^2\) et
\[ \sigma_c = \frac{\lambda_c}{h} = \frac{\pi^2E}{3(1-\nu^2)}\Big(\frac hb\Big)^2 \]
Avec \(E = 210\) GPa, \(\nu = 0{,}3\), \(h = 4\) mm, \(L = 1{,}2\) m, \(b = 0{,}6\) m : \(D = 1230{,}77\) N·m, \(\alpha = 2\), \(\lambda_c \approx 134{,}97\) kN/m, \(\sigma_c \approx 33{,}74\) MPa. C'est dix fois moins que la limite élastique de 355 MPa : le flambage élastique arrive bien avant la plastification. Et \(\sigma_c \propto (h/b)^2\) : épaisseur divisée par deux, contrainte critique divisée par quatre.

## 11. Après le flambage : la plaque continue de porter

[COURS] Séance 6, réponse 9. Les équations de von Kármán restent invariantes par \(w \to -w\), \(F \to F\) : les deux configurations correspondent au même niveau de charge. La bifurcation est **symétrique** : \(\lambda_1 = 0\) et \(\lambda = \lambda_c + a^2\lambda_2 + O(a^4)\). On normalise \(w_1 = h\sin\frac{m_c\pi x}{L}\sin\frac{\pi y}{b}\), de sorte que \(a\) est sans dimension.

[COURS] Réponse 10. Au second ordre, avec \(w = aw_1 + a^2w_2\) et \(f = a^2F_2\) : \(w_2\) vérifie le même problème que \(w_1\) ; en le choisissant orthogonal à \(w_1\), \(w_2 = 0\). La perturbation de second ordre est **purement membranaire**, \(U_2 = (0, F_2)\), avec
\[ \Delta^2F_2 = -\frac{Eh}{2}[w_1,w_1],\qquad [w_1,w_1] = -h^2p^2q^2(\cos2px + \cos2qy),\quad p = \frac{m_c\pi}{L},\ q = \frac\pi b \]
et \(F_2 = \partial F_2/\partial n = 0\) au bord.

[EXPLICATION] On retrouve la peau d'orange : \([w_1, w_1]\), la courbure de Gauss du mode, crée par la compatibilité des efforts de membrane \(F_2\). En se bombant, la plaque étire sa surface.

[COURS] Réponse 11.
\[ \lambda_2 = \frac{2}{Eh}\,\frac{\int_\Omega(\Delta F_2)^2\,d\Omega}{\int_\Omega w_{1,x}^2\,d\Omega} > 0 \]
Numérateur et dénominateur sont positifs : la bifurcation est **symétrique, supercritique et localement stable**. La charge augmente avec l'amplitude. Si \(L/b\) change, il faut recalculer \(w_1\), \(\lambda_c\), \(F_2\) et \(\lambda_2\).

[[img:docs/ib/postflambage.png]]

[AJOUT] **Pourquoi c'est important.** La membrane tendue par le bombement porte de la charge en plus : on parle de **résistance post-critique**. C'est pour ça qu'en aéronautique on autorise la peau d'un fuselage à flamber entre ses raidisseurs sans que l'avion soit en danger, alors qu'on ne laisse jamais flamber un poteau. Comparaison des trois cas du cours et au-delà (figure, allure qualitative) : la poutre a une réserve infime (\(\lambda_2 = F_c/8\)), la plaque une réserve réelle, et les **coques** courbes (cylindres, sphères) ont au contraire une bifurcation instable, très sensible aux défauts : c'est le cas dangereux du chapitre 2.

:::box
**À quoi ça sert en exo**

- Établir le problème aux valeurs propres : état fondamental (\(F^0 = -\lambda y^2/2\)), \(\delta P_2 = 0\), justification de \(f_1 = 0\), équation (17) et conditions de Navier.
- Calculer \(k_{mn}\), justifier \(n = 1\), choisir \(m\) parmi les entiers voisins de \(\alpha\), puis \(\lambda_c\) et \(\sigma_c\), et comparer à la limite élastique.
- Post-flambage : symétrie → \(\lambda_1 = 0\) ; second ordre membranaire → \(F_2\) ; signe de \(\lambda_2\) → nature.
:::

:::qcm Vérification — chapitre 4 en profondeur
1. Pourquoi une plaque qui flambe étire-t-elle sa surface moyenne, alors qu'une poutre non ?
a) Parce que la plaque est plus épaisse
b) Parce qu'un mode de plaque est doublement courbé, et qu'une surface ne peut prendre une forme doublement courbée sans changer ses longueurs
c) Parce que \(\nu \neq 0\)
d) Parce que la plaque est encastrée
= b · La peau d'orange : courbure de Gauss non nulle, donc efforts de membrane.
2. Que permet la fonction d'Airy ?
a) De supprimer la flexion
b) De satisfaire automatiquement l'équilibre dans le plan et de passer à deux inconnues, \(w\) et \(F\)
c) De calculer \(D\)
d) D'imposer les conditions aux limites
= b · \(N_{11} = F_{,22}\), \(N_{22} = F_{,11}\), \(N_{12} = -F_{,12}\).
3. Que signifie l'équation de compatibilité \(\frac{1}{Eh}\Delta^2F + \frac12[w,w] = 0\) ?
a) Que la plaque est en équilibre transversal
b) Qu'une forme doublement courbée de la plaque crée des efforts de membrane
c) Que \(F\) est nulle
d) Que la plaque est incompressible
= b · \(\frac12[w,w]\) est la courbure de Gauss pour de petites pentes.
4. Si on double l'épaisseur d'une tôle, sa rigidité de flexion \(D\)…
a) double
b) est multipliée par 4
c) est multipliée par 8
d) ne change pas
= c · \(D\) est proportionnel à \(h^3\).
5. Pourquoi \(n = 1\) pour la plaque comprimée selon \(x\) ?
a) Par convention
b) Onduler dans la largeur coûte de la flexion sans libérer de travail, car la compression agit selon \(x\)
c) Parce que \(b < L\)
d) Parce que \(\nu = 0{,}3\)
= b · \(k_{mn}\) croît avec \(n\).
6. Pour une plaque longue appuyée, la charge critique dépend surtout…
a) de la longueur \(L\)
b) de la largeur \(b\) et de l'épaisseur \(h\) : \(\sigma_c \propto (h/b)^2\)
c) de la limite élastique
d) du nombre de demi-ondes
= b · \(k \to 4\) quelle que soit \(L\).
7. Que vaut la perturbation au second ordre dans le post-flambage de la plaque ?
a) Purement transversale, \(w_2 \neq 0\)
b) Purement membranaire, \(U_2 = (0, F_2)\)
c) Nulle
d) Asymétrique
= b · \(w_2 = 0\) par orthogonalité, \(F_2\) créé par \([w_1, w_1]\).
8. Pourquoi peut-on laisser flamber la peau d'un fuselage mais pas un poteau ?
a) Parce que l'aluminium est plus résistant
b) Parce que la plaque a une résistance post-critique réelle (membrane tendue), la poutre presque aucune
c) Parce que la peau est encastrée
d) Parce qu'un fuselage n'est jamais comprimé
= b · \(\lambda_2\) nettement positif pour la plaque, infime pour la poutre.
:::
