# Physique statistique : problèmes profonds

*Physique statistique · entraînement profond · à faire après le cours complet et les questions de cours*

:::box
**Où on va**

[A] Le cours complet te donne les outils, les « Questions de cours » te donnent les définitions. Ce doc fait le troisième travail : **des problèmes qui ne se résolvent pas en récitant**. Chacun suit le moule de l'épreuve (marche aléatoire, diffusion, canonique à quelques niveaux, grand canonique), puis pousse sur le point où l'on se trompe quand on a appris la formule sans la comprendre : un régime mal discuté, une limite mal lue, une hypothèse oubliée.

Mode d'emploi : cherche chaque problème **au moins 15 minutes sans ouvrir le corrigé**, sans calculatrice comme à l'examen (les nombres sont choisis pour ça). Les questions « Interprète » valent autant que les calculs : c'est là que l'épreuve sépare les copies.
:::

## 1. Marche aléatoire : discuter un régime, pour de vrai

:::box
**Où on va**
L'épreuve demande toujours, après la moyenne et la variance, de « discuter ». On apprend ici à transformer cette discussion en un calcul : comparer une dérive qui croît comme \(n\) et un étalement qui croît comme \(\sqrt n\), puis reconnaître les cas où le TCL ment.
:::

### Problème 1. Le marcheur qui dérive

Un marcheur fait des pas indépendants de longueur 1, toutes les \(\tau\) secondes : \(+1\) avec la probabilité \(p\), \(-1\) avec la probabilité \(1-p\).
1. Écris la fonction caractéristique d'un pas, et déduis-en le pas moyen \(m\) et la variance \(\sigma^2\).
2. On prend \(p = 0{,}55\). Moyenne et écart-type de la position après \(n = 100\) pas ? Après \(n = 10\,000\) pas ?
3. Probabilité, dans chaque cas, que le marcheur soit encore **à gauche** de son point de départ. (Repères : une gaussienne laisse 16 % au-delà de \(1\sigma\) d'un côté, 2,3 % au-delà de \(2\sigma\), 0,13 % au-delà de \(3\sigma\).)
4. Trouve le nombre de pas \(n^*\) qui sépare les deux régimes, puis le temps \(t^*\) correspondant en fonction de \(v\) et \(\chi\). Interprète.
5. Un camarade écrit : « après 100 pas, la position moyenne est +10, donc le marcheur est à droite ». Qu'est-ce qui est faux ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\varphi(\nu) = p\,e^{i\nu} + (1-p)\,e^{-i\nu}\). \(\langle X\rangle = -i\varphi'(0) = p - (1-p) = 2p-1 = m\). \(\langle X^2\rangle = -\varphi''(0) = 1\), donc \(\sigma^2 = 1 - m^2 = 4p(1-p)\).
2. \(m = 0{,}1\), \(\sigma^2 = 0{,}99 \approx 1\). Après \(n\) pas (indépendance : \(\varphi_{S_n} = \varphi^n\), les moyennes et les variances s'ajoutent) : moyenne \(nm\), écart-type \(\sigma\sqrt n\). \(n = 100\) : moyenne 10, écart-type \(\approx 10\). \(n = 10\,000\) : moyenne 1000, écart-type \(\approx 100\).
3. Par le TCL, être à gauche, c'est être à plus de \(nm/(\sigma\sqrt n) = m\sqrt n/\sigma\) écarts-types sous la moyenne. \(n = 100\) : \(\approx 1\sigma\), donc **≈ 16 %**. \(n = 10\,000\) : \(\approx 10\sigma\), probabilité \(\sim 10^{-23}\), nulle en pratique.
4. Les deux échelles sont égales quand \(nm = \sigma\sqrt n\), soit \(\boxed{n^* = \sigma^2/m^2}\) (ici ≈ 100). En temps continu (\(t = n\tau\), \(v = m/\tau\), \(\chi^2 = \sigma^2/\tau\)) : \(vt = \chi\sqrt t\) donne \(\boxed{t^* = \chi^2/v^2}\).
**Interprétation :** pour \(t \ll t^*\), l'étalement domine, on ne peut pas dire de quel côté est le marcheur, le mouvement « ressemble » à une diffusion pure. Pour \(t \gg t^*\), la dérive domine, et la position relative \(X/t\) se concentre sur \(v\) (loi des grands nombres). Un biais minuscule finit toujours par gagner, parce que \(n\) bat \(\sqrt n\) ; mais il faut attendre \(\sigma^2/m^2\) pas, donc \(10^4\) pas pour un biais de 1 %.
5. La moyenne n'est pas la position d'un marcheur : c'est le centre de la loi. Avec un écart-type de 10, un marcheur sur six est encore à gauche. Il faut toujours comparer la moyenne à l'écart-type avant de conclure.
:::

[[sim:psderive]]

### Problème 2. La mesure qui n'apprend rien

On mesure une fréquence de résonance. Chaque mesure vaut \(x_0 + \varepsilon_i\), avec des erreurs indépendantes de densité de Cauchy \(P_a(\varepsilon) = \dfrac{a}{\pi(\varepsilon^2 + a^2)}\), de fonction caractéristique \(e^{-a|\nu|}\).
1. Quelle est la loi de la moyenne \(\bar\varepsilon_n = \frac1n\sum \varepsilon_i\) ? Que gagne-t-on à faire 1000 mesures au lieu d'une ?
2. Pourquoi le TCL ne s'applique-t-il pas ? Donne les deux critères (densité, fonction caractéristique) et leur conclusion.
3. Un camarade dit : « la loi est symétrique, donc la moyenne vaut \(x_0\) en moyenne, et elle converge ». Qu'est-ce qui est faux, exactement ?
4. Que faudrait-il faire pour estimer \(x_0\) ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\varphi_{\bar\varepsilon_n}(\nu) = \big[\varphi(\nu/n)\big]^n = \big(e^{-a|\nu|/n}\big)^n = e^{-a|\nu|}\) : **exactement la loi d'une seule mesure**. Faire 1000 mesures et moyenner ne réduit pas l'erreur du tout. (Rapport : pour une loi à variance finie, l'erreur baisse comme \(1/\sqrt n\).)
2. Densité : \(P \sim a/(\pi x^2)\), donc \(1 + \alpha = 2\), \(\alpha = 1\) : ni variance, ni même moyenne (moment d'ordre \(k\) seulement si \(k < \alpha\)). Fonction caractéristique : \(1 - a|\nu| + \dots\), point anguleux en 0, exposant de \(|\nu|\) égal à 1. Les deux lectures donnent \(\alpha = 1\), loi stable, pas de TCL.
3. \(\int x\,P(x)\,\mathrm dx\) ne converge pas absolument : la « moyenne nulle par symétrie » n'existe pas. Et la loi des grands nombres exige une moyenne : ici elle ne s'applique pas. Les rares très grandes erreurs ont un poids qui ne diminue jamais : la moyenne de \(n\) erreurs est dominée par la plus grande, qui grandit comme \(n\).
4. [A] Utiliser un estimateur qui ignore les valeurs extrêmes : la **médiane** des mesures. Pour Cauchy, elle converge vers \(x_0\), avec un écart-type \(\approx \pi a/(2\sqrt n)\) pour \(n\) grand (résultat général : variance de la médiane \(\approx 1/(4nf(0)^2)\), et \(f(0) = 1/(\pi a)\)). Le profil d'une raie de résonance amortie est justement une lorentzienne, c'est-à-dire une loi de Cauchy.
:::

[[sim:levy]]

### Problème 3. Le cas frontière \(\alpha = 2\)

On prend des pas indépendants de densité \(P(x) = \dfrac{1}{|x|^3}\) pour \(|x| \ge 1\), et \(P(x) = 0\) sinon.
1. Vérifie que \(P\) est normalisée. La moyenne existe-t-elle ? La variance ?
2. Quel est l'indice de queue \(\alpha\) ? Que dit la règle « moment d'ordre \(k\) ⇔ \(k < \alpha\) » ?
3. [A] On admet le résultat suivant : \(1 - \varphi(\nu) \approx \nu^2\ln(1/|\nu|)\) pour \(\nu \to 0\). La fonction \(\varphi\) est-elle deux fois dérivable en 0 ? Calcule la loi limite de \(S_n/\sqrt{n\ln n}\).
4. Conclus : qu'est-ce qui est vrai à la frontière, et qu'est-ce qu'il faut corriger dans la phrase « \(\alpha \ge 2\) : variance finie, TCL en \(\sqrt n\) » ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\int_{|x|\ge1} |x|^{-3}\,\mathrm dx = 2\int_1^\infty x^{-3}\,\mathrm dx = 2\cdot\frac12 = 1\). Moyenne : \(\int |x|\,P = 2\int_1^\infty x^{-2} = 2\), finie, et la moyenne vaut 0 par symétrie (cette fois l'intégrale converge absolument, l'argument est légitime). Variance : \(\int x^2P = 2\int_1^\infty \mathrm dx/x = \infty\) : **variance infinie**, mais seulement de façon logarithmique.
2. \(1 + \alpha = 3\), \(\alpha = 2\). La règle dit : moment d'ordre 2 seulement si \(2 < 2\), faux. La variance n'existe pas : le TCL **classique** (avec \(\sigma\) fini et normalisation \(\sqrt n\)) ne s'applique pas.
3. \(1 - \varphi \approx \nu^2\ln(1/|\nu|)\) : le rapport \((1 - \varphi)/\nu^2\) tend vers l'infini, donc \(\varphi''(0)\) n'existe pas (c'est la variance infinie, vue côté \(\varphi\)). Mais il n'y a pas de point anguleux : on est juste à la frontière. Avec \(a_n = \sqrt{n\ln n}\) :
\[ \ln\varphi_{S_n/a_n}(\nu) = n\ln\varphi(\nu/a_n) \approx -n\,\frac{\nu^2}{a_n^2}\ln\frac{a_n}{|\nu|} = -\frac{\nu^2}{\ln n}\Big(\tfrac12\ln n + \tfrac12\ln\ln n - \ln|\nu|\Big) \to -\frac{\nu^2}{2}. \]
La limite est \(e^{-\nu^2/2}\) : **une gaussienne**, de variance 1, mais avec la normalisation \(\sqrt{n\ln n}\) au lieu de \(\sqrt n\).
4. À la frontière \(\alpha = 2\), la variance est infinie mais la loi limite reste gaussienne, avec une correction logarithmique de la largeur. La phrase correcte est : « \(\alpha > 2\) : variance finie, TCL en \(\sqrt n\) ; \(\alpha = 2\) : variance infinie (divergence logarithmique), limite encore gaussienne en \(\sqrt{n\ln n}\) ; \(1 < \alpha < 2\) : loi stable non gaussienne ». (Dans le tableau de l'annexe A du cours, la ligne « \(\alpha \ge 2\) » est donc à lire « \(\alpha > 2\) », avec ce cas frontière à part.)
:::

:::box
**À retenir**
- Discuter un régime = comparer deux lois d'échelle : dérive \(vt\) contre étalement \(\chi\sqrt t\), croisement à \(t^* = \chi^2/v^2\).
- La moyenne de la loi n'est pas la position d'un tirage : toujours la comparer à l'écart-type.
- Cauchy : la moyenne de \(n\) mesures a la même loi qu'une seule. Sans moyenne, pas de loi des grands nombres ; la médiane, elle, marche.
- Frontière \(\alpha = 2\) : variance infinie mais limite gaussienne en \(\sqrt{n\ln n}\). Le TCL classique demande \(\alpha > 2\).
- **Comment l'interpréter :** une queue lourde veut dire que les événements rares pèsent autant que tous les autres réunis ; la moyenne arithmétique les subit, la médiane les ignore.
:::

## 2. Diffusion et fonction de Green : ce que la superposition révèle

:::box
**Où on va**
La fonction de Green est tombée en question de cours (« à quoi sert-elle ? »). Ici on s'en sert pour de vrai : additionner deux sources, et intégrer une source continue dans le temps. Deux résultats tombent qu'on ne devine pas : l'instant exact où la diffusion efface l'information, et le rôle de la dimension de l'espace.
:::

### Problème 4. Deux gouttes d'encre

À \(t = 0\), on dépose \(N/2\) particules en \(x = -d\) et \(N/2\) en \(x = +d\) (problème à une dimension, diffusion isotrope sans dérive, \(\partial_t P = \frac{\chi^2}{2}\partial_x^2 P\)).
1. Écris la concentration \(\rho(x, t)\) avec la fonction de Green.
2. Pour quelle valeur de \(t\) le profil passe-t-il de deux bosses à une seule ? (Indice : étudie le signe de \(\partial_x^2\rho\) en \(x = 0\).)
3. Calcule la variance de la position d'une particule tirée au hasard dans le nuage entier, à l'instant \(t\). Retrouve-la avec la formule du mélange (§ 1.6).
4. Interprète : que perd-on à \(t = d^2/\chi^2\) ? Pourquoi ne peut-on pas « remonter le temps » ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Avec \(G(x,t) = \dfrac{1}{\sqrt{2\pi\chi^2 t}}e^{-x^2/2\chi^2t}\), par superposition (l'équation est linéaire) :
\[ \rho(x,t) = \frac N2\big[G(x+d,t) + G(x-d,t)\big]. \]
2. Posons \(s^2 = \chi^2 t\). Pour une gaussienne, \(\partial_x^2 G(x - c) = G\cdot\big[(x-c)^2 - s^2\big]/s^4\). En \(x = 0\), les deux termes donnent le même facteur \((d^2 - s^2)/s^4\). Donc \(\partial_x^2\rho(0) > 0\) (creux, deux bosses) tant que \(s < d\), et \(< 0\) (une seule bosse) dès que \(s > d\) : **transition à \(t = d^2/\chi^2\)**.
3. Mélange à 50/50 de deux lois de moyennes \(\pm d\) et de variance \(s^2\) : \(\mathrm{Var} = \langle\mathrm{Var}\rangle + \mathrm{Var}(\text{moyennes}) = s^2 + d^2 = \chi^2t + d^2\). La variance du nuage grandit exactement comme pour une source unique : la diffusion ajoute \(\chi^2t\), quel que soit le profil de départ.
4. Avant \(d^2/\chi^2\), on peut lire sur le profil qu'il y avait deux sources ; après, le profil a une seule bosse et la différence avec une source unique s'estompe de plus en plus vite. Le laplacien efface les détails fins d'abord (un détail de taille \(\ell\) disparaît en \(\sim\ell^2/\chi^2\)). Remonter le temps demanderait de les reconstruire à partir de différences devenues infimes : l'équation \(\partial_tP = -\frac{\chi^2}{2}\Delta P\) amplifie au contraire les petits détails sans limite. C'est l'irréversibilité, vue comme une perte d'information.
:::

[[sim:psbosses]]

### Problème 5. Une source continue, en 1D et en 3D

Une source injecte \(Q\) particules par seconde à l'origine, à partir de \(t = 0\), dans un milieu infini où elles diffusent (isotrope, sans dérive, \(\chi^2 = 2D\)).
1. Écris la concentration à l'instant \(t\) comme une intégrale de la fonction de Green (§ 3.5).
2. En **3D**, montre qu'on atteint un régime permanent et calcule \(\rho(r)\). On donne \(\int_0^\infty (2\pi\chi^2 u)^{-3/2}e^{-r^2/2\chi^2u}\,\mathrm du = \dfrac{1}{2\pi\chi^2 r}\).
3. En **1D**, que vaut la concentration à l'origine pour \(t\) grand ? Y a-t-il un régime permanent ?
4. Interprète physiquement la différence.

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Chaque paquet \(Q\,\mathrm dt'\) émis à \(t'\) a diffusé pendant \(t - t'\) :
\[ \rho(\mathbf r, t) = \int_0^t Q\,G(\mathbf r, t - t')\,\mathrm dt' = Q\int_0^t G(\mathbf r, u)\,\mathrm du. \]
2. En 3D, \(G(\mathbf r, u) = (2\pi\chi^2u)^{-3/2}e^{-r^2/2\chi^2u}\) décroît comme \(u^{-3/2}\) : l'intégrale converge quand \(t \to \infty\). Régime permanent : \(\boxed{\rho(r) = \dfrac{Q}{2\pi\chi^2 r} = \dfrac{Q}{4\pi D r}}\). Vérification : le flux \(-D\,\mathrm d\rho/\mathrm dr\) à travers une sphère de rayon \(r\) vaut \(4\pi r^2 \cdot DQ/(4\pi Dr^2) = Q\) : tout ce qui est injecté sort, à toute distance.
3. En 1D, \(G(0, u) = (2\pi\chi^2u)^{-1/2}\) décroît seulement comme \(u^{-1/2}\), dont l'intégrale diverge : \(\rho(0, t) = Q\sqrt{2t/(\pi\chi^2)}\), qui croît comme \(\sqrt t\). **Pas de régime permanent.**
4. En 3D, l'espace disponible à distance \(r\) croît comme \(r^2\) : les particules s'échappent assez vite pour compenser l'injection. En 1D, elles ne peuvent fuir que par deux côtés, le nuage s'élargit seulement en \(\sqrt t\) alors que la quantité injectée croît en \(t\), donc la concentration monte sans fin. Le même phénomène dit qu'un marcheur aléatoire revient presque sûrement à son point de départ en 1D, et pas en 3D (résultat de Pólya, [A]).
:::

[[sim:green]]

:::box
**À retenir**
- Équation linéaire ⇒ toute solution est une somme de fonctions de Green : sources multiples (somme), source continue (intégrale en temps).
- Deux sources à \(\pm d\) ne se distinguent plus dès \(t = d^2/\chi^2\) : la diffusion efface d'abord les petits détails, en \(\ell^2/\chi^2\).
- La variance d'un nuage gagne \(\chi^2t\) par direction, quel que soit le profil de départ.
- Source continue : régime permanent \(Q/(4\pi Dr)\) en 3D, concentration qui croît en \(\sqrt t\) en 1D. La dimension change la physique.
- **Comment l'interpréter :** la fonction de Green est la brique ; la superposition est le mortier. Savoir quoi additionner (sources, images, instants) résout presque tout problème linéaire.
:::

## 3. Canonique à quelques niveaux : l'exercice type, poussé à fond

:::box
**Où on va**
C'est le troisième bloc de l'épreuve. Le calcul de \(Z\), \(F\), \(E\), \(S\) se fait en dix minutes ; les points se gagnent sur les limites et l'interprétation. On reprend l'exercice type, puis on le casse : niveau dégénéré, spectre non borné, et mesure à l'envers (déduire \(\varepsilon\) d'une mesure).
:::

### Problème 6. Deux niveaux, toutes les questions

\(N\) particules indépendantes et discernables, chacune à deux niveaux : 0 et \(\varepsilon > 0\), au contact d'un thermostat à \(T\). On note \(x = \beta\varepsilon\).
1. Calcule \(z\), \(Z\), \(F\), \(\langle E\rangle\), \(S\), \(C\).
2. Limites \(T \to 0\) et \(T \to \infty\) de \(\langle E\rangle\) et \(S\). Interprète chacune.
3. On admet que \(C\) passe par un maximum \(\approx 0{,}44\,Nk_B\) pour \(k_BT \approx 0{,}42\,\varepsilon\). Pourquoi un maximum ? Pourquoi \(C \to 0\) des deux côtés ?
4. Calcule \(\mathrm{Var}(E)\) directement, puis vérifie \(\mathrm{Var}(E) = k_BT^2C\). Que vaut la fluctuation relative pour \(N = 10^{20}\) et \(x = 1\) ? (\(e \approx 2{,}7\))
5. Un cristal paramagnétique montre un pic de capacité calorifique à 2 K. Que vaut \(\varepsilon\) en kelvins ?
6. Peut-on, en chauffant, mettre plus de la moitié des particules dans le niveau haut ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(z = 1 + e^{-x}\), \(Z = z^N\) (indépendantes et discernables), \(F = -Nk_BT\ln(1 + e^{-x})\).
\(\langle E\rangle = -\partial_\beta\ln Z = N\varepsilon\,\dfrac{e^{-x}}{1 + e^{-x}} = \dfrac{N\varepsilon}{e^{x} + 1}\).
\(S = (\langle E\rangle - F)/T = Nk_B\Big[\ln(1 + e^{-x}) + \dfrac{x}{e^x + 1}\Big]\).
\(C = \mathrm d\langle E\rangle/\mathrm dT = Nk_B\,\dfrac{x^2e^x}{(e^x + 1)^2}\).
2. \(T \to 0\) (\(x \to \infty\)) : \(\langle E\rangle \approx N\varepsilon e^{-x} \to 0\), \(S \to 0\) : tout est dans le fondamental, un seul micro-état. \(T \to \infty\) (\(x \to 0\)) : \(\langle E\rangle \to N\varepsilon/2\), \(S \to Nk_B\ln 2\) : les deux niveaux sont équiprobables, \(2^N\) micro-états. L'entropie sature : le spectre est **borné**, il n'y a pas plus de \(2^N\) états à occuper.
3. \(C\) mesure combien l'énergie change quand \(T\) change. À basse \(T\) (\(k_BT \ll \varepsilon\)), presque aucune particule n'a assez d'énergie pour monter : \(\langle E\rangle\) est gelée, \(C \sim x^2e^{-x} \to 0\). À haute \(T\), les niveaux sont déjà équiprobables, chauffer ne change plus rien : \(C \sim x^2/4 \to 0\). Entre les deux, à \(k_BT \sim \varepsilon\), tout bouge : c'est le pic (anomalie de Schottky).
4. Pour une particule, \(E\) vaut \(\varepsilon\) avec la probabilité \(q = 1/(e^x + 1)\) : \(\mathrm{Var} = \varepsilon^2q(1 - q) = \varepsilon^2\,e^x/(e^x + 1)^2\). Pour \(N\) indépendantes : \(\mathrm{Var}(E) = N\varepsilon^2e^x/(e^x+1)^2\). Et \(k_BT^2C = k_BT^2\cdot Nk_B x^2e^x/(e^x+1)^2 = N(k_BTx)^2e^x/(e^x+1)^2 = N\varepsilon^2e^x/(e^x+1)^2\). ✓
Fluctuation relative à \(x = 1\) : \(\sqrt{\mathrm{Var}}/\langle E\rangle = \sqrt{e^{x}}/\sqrt N = \sqrt{2{,}7}\cdot10^{-10} \approx 1{,}6\cdot10^{-10}\). Invisible : c'est pourquoi le canonique et le microcanonique donnent les mêmes résultats.
5. \(k_BT_{\max} \approx 0{,}42\,\varepsilon\), donc \(\varepsilon/k_B \approx 2/0{,}42 \approx 4{,}8\) K. Une mesure thermique donne accès à un écart de niveaux microscopique.
6. Non : \(q = 1/(e^x + 1) < 1/2\) pour tout \(x > 0\), et tend vers \(1/2\) seulement quand \(T \to \infty\). Une inversion de population n'est pas un état d'équilibre avec un thermostat ordinaire. [A] Elle existe hors équilibre (laser) ; pour un système isolé à spectre borné, on peut la décrire par une température formellement négative (\(\beta < 0\)), ce qui sort du cadre du cours.
:::

[[sim:psschottky]]

### Problème 7. Quand l'entropie bat l'énergie

Même système, mais le niveau excité \(\varepsilon\) est **dégénéré** : il contient \(g = 3\) états distincts de même énergie.
1. Écris \(z\) et la probabilité \(q\) d'être dans le niveau haut.
2. Limites \(T \to \infty\) de \(q\) et de \(S/N\).
3. À partir de quelle température le niveau haut est-il **plus peuplé** que le fondamental ? (\(\ln 3 \approx 1{,}1\))
4. Interprète avec \(F = E - TS\).
5. Un camarade écrit, pour \(T \to \infty\) : « équiprobabilité, donc chaque niveau a 1/2 ». Corrige.

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Le facteur de Boltzmann s'applique **à chaque état** : \(z = 1 + 3e^{-x}\), \(q = 3e^{-x}/(1 + 3e^{-x})\).
2. \(q \to 3/4\), \(S/N \to k_B\ln 4\) : il y a 4 états par particule, équiprobables.
3. \(q > 1/2 \iff 3e^{-x} > 1 \iff x < \ln 3 \iff k_BT > \varepsilon/\ln 3 \approx 0{,}91\,\varepsilon\).
4. Peupler le niveau haut coûte l'énergie \(\varepsilon\) mais rapporte l'entropie \(k_B\ln 3\) (3 façons d'y être). Le thermostat fait minimiser \(F = E - TS\) : le terme \(TS\) gagne dès que \(k_BT\ln 3 > \varepsilon\). C'est exactement la condition trouvée. À haute température, ce sont les **nombres d'états** qui décident, pas les énergies.
5. L'équiprobabilité porte sur les **états**, pas sur les niveaux. 4 états équiprobables : 1/4 en bas, 3/4 en haut.
:::

[[sim:psdegen]]

### Problème 8. L'oscillateur : un spectre qui ne s'arrête pas

Une particule a les niveaux \(E_n = n\hbar\omega\), \(n = 0, 1, 2, \dots\) (on oublie l'énergie de point zéro).
1. Calcule \(z\) et \(\langle E\rangle\).
2. Limites \(T \to 0\) et \(T \to \infty\). Compare avec le problème 6 : que devient l'équiprobabilité ? que devient \(S\) ?
3. Pourquoi \(C\) n'a-t-il pas de pic ici ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Série géométrique : \(z = \sum_n e^{-n\beta\hbar\omega} = \dfrac{1}{1 - e^{-\beta\hbar\omega}}\). \(\langle E\rangle = -\partial_\beta\ln z = \dfrac{\hbar\omega}{e^{\beta\hbar\omega} - 1}\).
2. \(T \to 0\) : \(\langle E\rangle \approx \hbar\omega\,e^{-\beta\hbar\omega} \to 0\), gelé dans le fondamental, comme avant. \(T \to \infty\) : \(\langle E\rangle \to k_BT\) (équipartition, deux termes quadratiques \(\times\,k_BT/2\)). **Pas d'équiprobabilité possible** : une infinité d'états ne peut pas avoir des probabilités égales et non nulles. L'énergie croît sans limite et \(S \approx k_B\big[1 + \ln(k_BT/\hbar\omega)\big] \to \infty\) : il y a toujours de nouveaux états à occuper.
3. \(C \to k_B\) à haute \(T\) au lieu de retomber à 0 : chauffer fait toujours monter l'énergie, puisqu'il y a toujours des niveaux plus hauts. Le pic du problème 6 venait de la **saturation** d'un spectre borné.
:::

:::box
**À retenir**
- Facteur de Boltzmann par **état** ; un niveau dégénéré compte \(g\) fois.
- Spectre borné : \(E\) sature, \(S \to k_B\ln(\text{nombre d'états})\), \(C\) a un pic (Schottky) à \(k_BT \sim \varepsilon\). Spectre non borné : \(E \to k_BT\), \(S\) croît sans limite, pas de pic.
- \(\mathrm{Var}(E) = k_BT^2C\) : la capacité calorifique **est** une mesure des fluctuations ; relative, elle est en \(1/\sqrt N\).
- À haute \(T\), les nombres d'états décident : un niveau dégénéré peut devenir plus peuplé que le fondamental (\(k_BT > \varepsilon/\ln g\)).
- **Comment l'interpréter :** \(F = E - TS\) est un arbitrage entre coût en énergie et gain en nombre d'états, et \(T\) fixe le taux de change.
:::

## 4. Le facteur de Boltzmann à l'échelle d'une planète

:::box
**Où on va**
Le cas fondateur du canonique (§ 5.1) est l'atmosphère isotherme. On s'en sert pour une question qui piège : la prédiction est juste, et pourtant l'atmosphère réelle ne la suit pas en dessous de 100 km. Il faut savoir dire **quand** l'équilibre s'applique.
:::

### Problème 9. Pourquoi l'atmosphère n'est pas triée

On suppose l'atmosphère isotherme à \(T = 250\) K, à l'équilibre.
1. Hauteur d'échelle \(H = k_BT/mg\) pour N₂ (28 u) et O₂ (32 u). On donne \(k_B \cdot 250/(1\,\mathrm u \cdot g) \approx 212\) km.
2. Que prédit l'équilibre pour le rapport O₂/N₂ à 10 km d'altitude, par rapport au sol ? (\(1/6{,}6 - 1/7{,}6 \approx 0{,}02\) km⁻¹ ; \(e^{-0{,}2} \approx 0{,}82\))
3. Les mesures montrent une composition constante jusqu'à environ 100 km. Pourquoi la prédiction est-elle fausse ici ?
4. Au-dessus de 100 km, on observe bien une séparation par masse. Que s'est-il passé ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(H_{N_2} = 212/28 \approx 7{,}6\) km, \(H_{O_2} = 212/32 \approx 6{,}6\) km.
2. Chaque gaz suit son propre facteur de Boltzmann \(n_i(z) = n_i(0)e^{-z/H_i}\). Le rapport vaut \(e^{-z(1/H_{O_2} - 1/H_{N_2})} \approx e^{-10\times0{,}02} \approx 0{,}82\) : il manquerait 18 % d'oxygène relatif à 10 km.
3. La loi de Boltzmann décrit l'**équilibre**. Pour l'atteindre, chaque espèce doit se redistribuer par diffusion moléculaire, en un temps \(\sim H^2/D\). Dans la basse atmosphère, \(D\) est très petit (beaucoup de collisions) et ce temps \(H^2/D\) (avec \(D \approx 2\cdot10^{-5}\) m²/s au sol) dépasse \(10^4\) ans ; or le mélange turbulent (vent, convection) brasse tout en quelques jours. Le brassage gagne : composition uniforme. [A] Il faut toujours comparer le temps de mise à l'équilibre au temps des autres processus.
4. Plus haut, la densité baisse, \(D \propto 1/n\) augmente, et la diffusion devient plus rapide que le brassage (vers 100 km, la « turbopause ») : chaque gaz suit alors sa propre hauteur d'échelle, les légers dominent en haut.
:::

[[sim:psbaro]]

:::box
**À retenir**
- Chaque espèce a sa hauteur d'échelle \(k_BT/mg\) ; à l'équilibre, les gaz se trient par masse.
- La statistique d'équilibre ne s'applique que si le système a **le temps** d'y arriver : comparer temps de relaxation et temps des perturbations.
- **Comment l'interpréter :** une prédiction d'équilibre fausse ne réfute pas Boltzmann, elle dit que l'hypothèse d'équilibre ne tient pas à cette échelle.
:::

## 5. Champ moyen : ce que l'approximation dit, et ce qu'elle cache

:::box
**Où on va**
Le § 7.2 conduit à \(m = \tanh(am)\). On en tire tout : l'aimantation près de \(T_c\), la susceptibilité au-dessus, et surtout la limite de l'approximation, que l'épreuve aime faire interpréter.
:::

### Problème 10. Autour de \(T_c\)

On écrit l'équation de champ moyen \(m = \tanh\big(\frac{T_c}{T}m + \beta\mu_0h\big)\), avec \(h\) un champ extérieur (l'énergie d'un spin \(s = \pm1\) dans le champ est \(-\mu_0hs\)) et \(T_c\) la température critique (\(a = T_c/T\)).
1. À \(h = 0\), montre graphiquement qu'il existe une solution \(m \neq 0\) seulement si \(T < T_c\).
2. Avec \(\tanh u \approx u - u^3/3\), montre que \(m \approx \sqrt{3(1 - T/T_c)}\) juste sous \(T_c\). Que vaut \(m\) à \(T = 0{,}99\,T_c\) ?
3. Au-dessus de \(T_c\), avec un petit champ, montre que \(m \approx \dfrac{\mu_0h}{k_B(T - T_c)}\) (loi de Curie-Weiss). Compare à la loi de Curie des spins indépendants. Que se passe-t-il en \(T_c\) ?
4. Pour une chaîne **1D** de spins, le champ moyen prédit une \(T_c\) non nulle, alors que la solution exacte n'a aucun ordre à \(T > 0\). Explique ce que l'approximation a négligé.

:::corrige Corrigé (à ouvrir après avoir cherché)
1. On cherche l'intersection de \(y = m\) et \(y = \tanh(am)\). La tangente à l'origine de \(\tanh(am)\) a la pente \(a\). Si \(a < 1\), la courbe reste sous la droite pour \(m > 0\) (tanh est concave) : seule solution \(m = 0\). Si \(a > 1\), elle part au-dessus et revient en dessous (elle sature à 1) : deux solutions \(\pm m_0\) en plus de 0. Frontière \(a = 1\), soit \(T = T_c\).
2. \(m \approx am - a^3m^3/3\), d'où \(m^2 = 3(a - 1)/a^3\). Près de \(T_c\), \(a - 1 = T_c/T - 1 \approx 1 - T/T_c\) et \(a^3 \approx 1\) : \(m \approx \sqrt{3(1 - T/T_c)}\). À \(0{,}99\,T_c\) : \(\sqrt{0{,}03} \approx 0{,}17\) (la résolution exacte de l'équation donne 0,173). L'aimantation naît continûment, en racine carrée : exposant 1/2.
3. Au premier ordre (\(m\) et \(h\) petits) : \(m \approx \frac{T_c}{T}m + \frac{\mu_0h}{k_BT}\), donc \(m\big(1 - \frac{T_c}{T}\big) = \frac{\mu_0h}{k_BT}\) et \(m = \dfrac{\mu_0h}{k_B(T - T_c)}\). Spins indépendants (\(T_c = 0\)) : \(m = \mu_0h/k_BT\), loi de Curie. Les interactions déplacent la divergence de \(T = 0\) à \(T = T_c\) : en \(T_c\), un champ infinitésimal produit une aimantation finie, le système est infiniment sensible. C'est la signature de la transition.
4. Le champ moyen remplace les voisins par leur moyenne : il néglige les **fluctuations** (les voisins qui se retournent ensemble). En 1D, un seul défaut (une paroi entre un domaine ↑ et un domaine ↓) coûte une énergie finie \(\sim 2J\) mais peut se placer en \(N\) endroits, donc apporte une entropie \(k_B\ln N\) : dès que \(T > 0\), \(F = E - TS\) favorise les parois et l'ordre est détruit. En dimension plus grande, une paroi coûte une énergie proportionnelle à sa surface et l'ordre peut survivre. Le champ moyen surestime toujours l'ordre, et d'autant plus que la dimension est petite.
:::

[[sim:champmoyen]]

:::box
**À retenir**
- \(m = \tanh(am)\) : solution non nulle ssi \(a > 1\) (pente de tanh en 0 plus grande que 1).
- Près de \(T_c\) : \(m \approx \sqrt{3(1 - T/T_c)}\). Au-dessus : \(\chi \propto 1/(T - T_c)\) (Curie-Weiss), divergence en \(T_c\).
- Le champ moyen néglige les fluctuations ⇒ surestime \(T_c\), et prédit à tort un ordre en 1D.
- **Comment l'interpréter :** la transition est une compétition \(E\) contre \(TS\) ; l'approximation gagne sur l'énergie mais sous-compte l'entropie des défauts.
:::

## 6. Grand canonique : la même formule sous trois déguisements

:::box
**Où on va**
Le rattrapage a demandé « quand utilise-t-on le grand canonique ». La meilleure réponse est un exemple où il est indispensable : l'adsorption sur une surface. Il ramène Fermi-Dirac sans aucun fermion, et montre ce que mesure \(n\lambda^3\).
:::

### Problème 11. Adsorption : Fermi-Dirac sans électrons

Une surface porte \(M\) sites indépendants. Chaque site peut être vide (énergie 0) ou occupé par **une seule** molécule (énergie \(-\varepsilon_0\), \(\varepsilon_0 > 0\)). La surface échange des molécules avec un gaz parfait de potentiel chimique \(\mu\), à température \(T\).
1. Pourquoi le grand canonique, et pas le canonique ?
2. Calcule \(\Xi\) pour un site, puis le taux d'occupation \(\theta\). Avec quelle formule du cours coïncide-t-il ?
3. Pour le gaz parfait classique, \(e^{\beta\mu} = n\lambda^3 = P\lambda^3/k_BT\). Montre que \(\theta = \dfrac{P}{P + P^*}\) et donne \(P^*\).
4. Calcule \(\mathrm{Var}(N)\) pour un site, et vérifie \((\Delta N)^2 = \frac1\beta\,\partial\langle N\rangle/\partial\mu\).
5. Interprète : pourquoi les fluctuations sont-elles « de type fermion » ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Le nombre de molécules adsorbées n'est pas fixé : il s'échange avec le gaz, qui joue le rôle de réservoir de particules (il fixe \(\mu\)) et de thermostat (il fixe \(T\)).
2. \(\Xi_1 = 1 + e^{\beta(\mu + \varepsilon_0)}\) (vide, ou une molécule d'énergie \(-\varepsilon_0\) et de nombre 1). \(\theta = \langle n\rangle = \dfrac{e^{\beta(\mu+\varepsilon_0)}}{1 + e^{\beta(\mu+\varepsilon_0)}} = \dfrac{1}{e^{\beta(-\varepsilon_0 - \mu)} + 1}\) : **exactement l'occupation de Fermi-Dirac** d'un mode d'énergie \(-\varepsilon_0\). La raison est la même : au plus une particule par site, comme au plus un fermion par état.
3. \(e^{\beta(\mu + \varepsilon_0)} = \dfrac{P\lambda^3}{k_BT}e^{\beta\varepsilon_0} = \dfrac{P}{P^*}\) avec \(\boxed{P^* = \dfrac{k_BT}{\lambda^3}e^{-\varepsilon_0/k_BT}}\). D'où \(\theta = \dfrac{P/P^*}{1 + P/P^*} = \dfrac{P}{P + P^*}\) (isotherme de Langmuir). Basse pression : \(\theta \approx P/P^*\), linéaire ; haute pression : saturation à 1. \(P^*\) augmente vite avec \(T\) : chauffer désorbe.
4. \(n \in \{0, 1\}\), donc \(n^2 = n\) et \(\mathrm{Var} = \theta - \theta^2 = \theta(1 - \theta)\). Et \(\frac1\beta\,\partial\theta/\partial\mu = \theta(1 - \theta)\) (dérivée de la fonction de Fermi). ✓
5. \(\theta(1 - \theta) < \theta\) : moins de fluctuations qu'un placement indépendant (Poisson, variance = moyenne), parce qu'un site plein refuse une deuxième molécule. L'exclusion, quelle que soit son origine (Pauli ou encombrement), réduit les fluctuations.
:::

[[sim:fdbe]]

### Problème 12. Quand faut-il la statistique quantique ?

Le critère du cours : la limite classique vaut si \(n\lambda^3 \ll 1\), avec \(\lambda = h/\sqrt{2\pi mk_BT}\).
On donne : hélium gazeux à 0 °C et 1 bar : \(\lambda \approx 0{,}053\) nm, \(n \approx 2{,}7\cdot10^{25}\) m⁻³. Électrons de conduction du cuivre à 300 K : \(\lambda \approx 4{,}3\) nm, \(n \approx 8{,}5\cdot10^{28}\) m⁻³. Hélium liquide à 4,2 K : \(\lambda \approx 0{,}43\) nm, \(n \approx 1{,}9\cdot10^{28}\) m⁻³.
1. Calcule \(n\lambda^3\) dans les trois cas et conclus.
2. Interprète \(n\lambda^3\) avec la distance entre particules \(d = n^{-1/3}\).
3. Conséquence pour les électrons du cuivre : pourquoi leur contribution à la capacité calorifique est-elle bien plus petite que \(\frac32k_B\) par électron ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Hélium gaz : \(2{,}7\cdot10^{25}\times(5{,}3\cdot10^{-11})^3 \approx 2{,}7\cdot10^{25}\times1{,}5\cdot10^{-31} \approx 4\cdot10^{-6}\) : classique, Maxwell-Boltzmann parfait. Électrons du cuivre : \(8{,}5\cdot10^{28}\times(4{,}3\cdot10^{-9})^3 \approx 8{,}5\cdot10^{28}\times8\cdot10^{-26} \approx 7\cdot10^{3}\) : **très dégénéré**, Fermi-Dirac obligatoire. Hélium liquide : \(1{,}9\cdot10^{28}\times8\cdot10^{-29} \approx 1{,}5\) : effets quantiques forts (l'hélium 4 devient superfluide à 2,17 K, [A]).
2. \(n\lambda^3 = (\lambda/d)^3\) : on compare la taille des paquets d'onde à la distance entre particules. Si les paquets ne se recouvrent pas, les particules sont discernables en pratique et la statistique classique marche. S'ils se recouvrent, l'indiscernabilité compte.
3. Avec \(n\lambda^3 \gg 1\), presque tous les états sous l'énergie de Fermi sont pleins (\(\overline n \approx 1\)). Pour gagner \(\sim k_BT\), un électron doit trouver une place libre au-dessus : seuls ceux à moins de \(\sim k_BT\) du bord peuvent le faire, une fraction \(\sim k_BT/E_F\) (\(\sim 1/300\) à température ambiante pour le cuivre). La capacité calorifique électronique est donc réduite d'un facteur \(\sim k_BT/E_F\) : c'est l'exclusion de Pauli qui gèle les électrons.
:::

[[sim:pslambda]]

:::box
**À retenir**
- Grand canonique dès que le nombre de particules s'échange : adsorption, électrons dans un métal, photons, modes.
- Au plus une particule par site/état ⇒ occupation de Fermi-Dirac et fluctuations \(\overline n(1 - \overline n)\), quelle que soit l'origine de l'exclusion.
- \(n\lambda^3 = (\lambda/d)^3\) décide : \(\ll 1\) classique, \(\gtrsim 1\) quantique. Les électrons d'un métal sont toujours dégénérés.
- **Comment l'interpréter :** la statistique quantique se manifeste quand les paquets d'onde se recouvrent ; l'exclusion fige tout ce qui est loin du bord de Fermi.
:::

## 7. Questions de cours qui punissent la récitation

*Chaque question demande une phrase de plus que la définition. Réponds par écrit avant d'ouvrir.*

### Q1. « La température, c'est ce que mesure un thermomètre. » Qu'est-ce qui manque ?

:::corrige Réponse
Il manque la définition et la raison. Définition : \(\dfrac{1}{T} = \dfrac{\partial S}{\partial E}\Big|_{V,N}\). Raison : deux systèmes en contact thermique échangent de l'énergie jusqu'à maximiser l'entropie totale, ce qui impose \(\partial S_1/\partial E_1 = \partial S_2/\partial E_2\) : l'égalité des températures **est** la condition d'équilibre. Le thermomètre marche *parce que* il se met à la même température que le système. Conséquence : l'énergie va spontanément du chaud vers le froid, car c'est ce qui fait croître \(S_1 + S_2\).
:::

### Q2. Pourquoi canonique et microcanonique donnent-ils les mêmes résultats ? Quand ce n'est plus vrai ?

:::corrige Réponse
En canonique, l'énergie fluctue, mais \(\Delta E/\langle E\rangle \sim 1/\sqrt N\) (\(10^{-10}\) pour \(N = 10^{20}\)) : l'énergie est pratiquement fixée, comme en microcanonique. Ce n'est plus vrai pour un **petit système** (quelques particules, une nanoparticule) où les fluctuations sont du même ordre que la moyenne, et **près d'une transition de phase**, où \(C\) (donc \(\mathrm{Var}(E) = k_BT^2C\)) devient très grand.
:::

### Q3. Énonce et interprète le théorème de fluctuation-dissipation sur un exemple.

:::corrige Réponse
\(\mathrm{Var}(E) = k_BT^2C\) : la réponse moyenne du système à une perturbation (ici, \(C\) = réponse de \(E\) à un changement de \(T\)) est fixée par ses fluctuations spontanées à l'équilibre. Exemple : pour le système à deux niveaux, \(C\) est maximal à \(k_BT \approx 0{,}42\,\varepsilon\), c'est là que l'énergie fluctue le plus. Conséquence : \(C \ge 0\) toujours, puisqu'une variance est positive (stabilité thermique). Même structure pour \(N\) : \((\Delta N)^2 = k_BT\,\partial\langle N\rangle/\partial\mu\).
:::

### Q4. « L'entropie mesure le désordre. » Améliore cette phrase.

:::corrige Réponse
\(S = k_B\ln\Omega\) : l'entropie compte le nombre de micro-états compatibles avec ce qu'on sait du macro-état. « Désordre » est une image : un état est entropique s'il est réalisable de beaucoup de façons. Exemple qui montre la différence : dans le problème 7, le niveau excité finit plus peuplé que le fondamental, non par « désordre » mais parce qu'il a 3 états. Conséquence : l'entropie dépend de ce qu'on fixe (\(E\), \(V\), \(N\)) et de la façon de compter les états (indiscernabilité, facteur \(1/N!\)).
:::

### Q5. À quoi sert la fonction de Green ? Donne un cas où elle résout un problème qu'on ne saurait pas traiter autrement.

:::corrige Réponse
C'est la solution pour une source ponctuelle et instantanée. Comme l'équation de diffusion est linéaire, toute condition initiale ou toute source est une superposition de sources ponctuelles, donc la solution est une superposition (intégrale) de fonctions de Green. Exemple : la source continue du problème 5, où l'intégrale en temps montre directement qu'il existe un régime permanent en 3D et pas en 1D.
:::

### Q6. Qu'est-ce que le grand potentiel et que vaut-il pour un fluide homogène ?

:::corrige Réponse
\(J = -k_BT\ln\Xi = E - TS - \mu N\) : c'est le potentiel minimal à l'équilibre quand \(T\) et \(\mu\) sont fixés par un réservoir, comme \(F\) l'est à \(T\) fixé. On en tire \(\langle N\rangle = -\partial J/\partial\mu\) et \(S = -\partial J/\partial T\). Pour un fluide homogène, \(J\) est extensif et ne dépend que de \(V\) comme variable extensive, donc \(J = -PV\) : \(P = (k_BT/V)\ln\Xi\).
:::

:::box
**À retenir**
- Toute question de cours : définition, sens physique, **conséquence ou exemple**. La troisième partie est celle qui rapporte.
- \(T\) = condition d'équilibre ; \(S\) = nombre d'états ; fluctuation-dissipation = réponse liée aux fluctuations ; Green = brique de la superposition ; \(J = -PV\).
:::

## 8. Derniers retranchements

:::qcm Physique statistique : questions profondes
1. Un marcheur a un pas moyen \(m = 0{,}02\) et une variance \(\sigma^2 = 1\). Au bout de combien de pas la dérive devient-elle égale à l'écart-type ?
a) 50
b) 2 500
c) 1 000
d) 100
= b · \(nm = \sigma\sqrt n\) ⇔ \(n = \sigma^2/m^2 = 1/0{,}0004 = 2\,500\).
2. Pour des erreurs de Cauchy, la moyenne de 100 mesures a une largeur…
a) 10 fois plus petite qu'une mesure
b) 100 fois plus petite
c) identique à celle d'une mesure
d) 10 fois plus grande
= c · \(\varphi(\nu/n)^n = e^{-a|\nu|}\) : même loi exactement.
3. Une densité décroît comme \(|x|^{-5/2}\). Alors…
a) la variance est finie
b) la moyenne existe, la variance est infinie, loi limite stable d'indice 3/2
c) la moyenne n'existe pas
d) le TCL classique s'applique
= b · \(1 + \alpha = 5/2\), \(\alpha = 3/2\) : moments d'ordre \(k < 3/2\), donc moyenne oui, variance non.
4. Une densité décroît exactement comme \(|x|^{-3}\). La somme de \(n\) pas, centrée…
a) suit une loi de Cauchy
b) est gaussienne, normalisée par \(\sqrt n\)
c) est gaussienne, normalisée par \(\sqrt{n\ln n}\)
d) n'a pas de loi limite
= c · Variance infinie (divergence logarithmique) mais limite encore gaussienne : cas frontière \(\alpha = 2\).
5. \(\varphi(\nu) = e^{-a|\nu|}e^{-b\nu^2}\). Le comportement des grandes sommes est fixé par…
a) le terme \(b\nu^2\)
b) le terme \(a|\nu|\)
c) les deux à égalité
d) aucun
= b · Près de 0, \(|\nu| \gg \nu^2\) : le plus petit exposant gagne, loi de Cauchy à grande échelle.
6. Deux sources à \(\pm d\) diffusent avec \(\chi^2\). Le creux central disparaît à…
a) \(t = d^2/(2\chi^2)\)
b) \(t = d^2/\chi^2\)
c) \(t = 2d^2/\chi^2\)
d) \(t = d/\chi\)
= b · Quand l'écart-type \(\chi\sqrt t\) atteint \(d\).
7. Un nuage part avec une variance \(V_0\) (profil quelconque). À l'instant \(t\), sa variance vaut…
a) \(V_0\)
b) \(V_0 + \chi^2t\)
c) \(V_0\,\chi^2t\)
d) \(\chi^2t\) seulement
= b · Convolution par la fonction de Green : les variances s'ajoutent.
8. Une source continue diffuse dans l'espace 3D. Loin de la source, en régime permanent, la concentration…
a) décroît en \(1/r^2\)
b) décroît en \(1/r\)
c) est uniforme
d) n'existe pas
= b · \(\rho = Q/(4\pi Dr)\) : le flux \(4\pi r^2D\rho'\) doit valoir \(Q\) à toute distance.
9. Système à deux niveaux \(0, \varepsilon\). À \(T \to \infty\), \(S/N\) tend vers…
a) \(+\infty\)
b) \(k_B\ln 2\)
c) 0
d) \(k_B\)
= b · 2 états équiprobables par particule ; spectre borné.
10. Le niveau excité est dégénéré \(g = 4\). Le niveau haut devient plus peuplé que le bas dès…
a) \(k_BT = \varepsilon\)
b) \(k_BT = \varepsilon/\ln 4\)
c) jamais
d) \(k_BT = 4\varepsilon\)
= b · \(4e^{-\beta\varepsilon} > 1\) ⇔ \(k_BT > \varepsilon/\ln 4 \approx 0{,}72\,\varepsilon\).
11. Pour un oscillateur harmonique à haute température…
a) les niveaux deviennent équiprobables
b) \(E \to k_BT\) et \(S\) croît sans limite
c) \(C\) passe par un pic puis retombe
d) \(E\) sature
= b · Spectre non borné : pas d'équiprobabilité, pas de saturation.
12. \(\mathrm{Var}(E) = k_BT^2C\) implique…
a) \(C\) peut être négatif
b) \(C \ge 0\) à l'équilibre canonique
c) les fluctuations sont nulles à haute \(T\)
d) \(C\) ne dépend pas de \(N\)
= b · Une variance est positive.
13. Pour \(N\) particules indépendantes, \(\Delta E/\langle E\rangle\) varie comme…
a) \(N\)
b) \(1/N\)
c) \(1/\sqrt N\)
d) indépendant de \(N\)
= c · Variance \(\propto N\), moyenne \(\propto N\).
14. Un pic de Schottky est mesuré à 4,2 K. L'écart de niveaux \(\varepsilon/k_B\) vaut environ…
a) 1,8 K
b) 4,2 K
c) 10 K
d) 42 K
= c · \(k_BT_{\max} \approx 0{,}42\,\varepsilon\) ⇒ \(\varepsilon/k_B \approx 4{,}2/0{,}42 = 10\) K.
15. À l'équilibre, le rapport O₂/N₂ diminue avec l'altitude parce que…
a) O₂ est plus réactif
b) O₂ est plus lourd, sa hauteur d'échelle \(k_BT/mg\) est plus petite
c) N₂ est un gaz rare
d) la température baisse
= b · Et ce tri n'apparaît qu'au-dessus de ~100 km, où la diffusion bat le brassage.
16. Juste sous \(T_c\), le champ moyen prédit…
a) \(m \propto (T_c - T)\)
b) \(m \propto \sqrt{T_c - T}\)
c) un saut de \(m\)
d) \(m = 1\)
= b · \(m \approx \sqrt{3(1 - T/T_c)}\).
17. Au-dessus de \(T_c\), la susceptibilité de champ moyen varie comme…
a) \(1/T\)
b) \(1/(T - T_c)\)
c) \(T - T_c\)
d) \(e^{-T_c/T}\)
= b · Curie-Weiss ; la divergence en \(T_c\) signale la transition.
18. Le champ moyen prédit un ordre dans une chaîne 1D parce qu'il…
a) surestime les interactions
b) néglige les fluctuations (parois entre domaines, entropie \(k_B\ln N\))
c) oublie le champ extérieur
d) utilise le canonique
= b · Une paroi coûte une énergie finie mais rapporte \(k_B\ln N\) : l'ordre 1D meurt à tout \(T > 0\).
19. Un site d'adsorption accepte au plus une molécule. Son occupation moyenne suit…
a) Bose-Einstein
b) Maxwell-Boltzmann exactement
c) la forme de Fermi-Dirac
d) une loi de Poisson
= c · Exclusion ⇒ \(1/(e^{\beta(E - \mu)} + 1)\), et fluctuations \(\theta(1 - \theta)\).
20. Pour les électrons de conduction d'un métal à 300 K, \(n\lambda^3\) est…
a) \(\sim 10^{-6}\), classique
b) \(\sim 1\)
c) \(\sim 10^{3}\)–\(10^{4}\), fortement dégénéré
d) nul
= c · Cuivre : \(\approx 7\cdot10^3\). D'où une capacité calorifique électronique réduite d'un facteur \(\sim k_BT/E_F\).
:::
