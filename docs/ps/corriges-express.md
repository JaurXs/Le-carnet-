# Corrigés express : TD1 (fin), TD3, TD4, TD5 et deux exercices d'examen
*Écrit pour une révision la veille : méthode en quelques lignes, résultat, interprétation séparée*
Physique statistique · École Centrale Casablanca · corrigés rédigés par Claude à partir des énoncés de TD et des sujets d'examen (à confronter à ta correction de TD)

:::box
[A] **À retenir : ordre de priorité, vu les sujets d'examen**

1. **TD3 III.1** et l'**exercice 2025 à \(2n+1\) états** : c'est le même exercice, et c'est le cœur de l'épreuve.
2. **TD1** : la marche aléatoire tombe systématiquement.
3. **TD4 IV.2** : c'est la démonstration de la question de cours « fluctuation-dissipation ».
4. Le reste si tu as le temps.

Le TD2 est corrigé dans un document séparé, et l'exercice de marche aléatoire des sujets 2017 / rattrapage est corrigé dans le corrigé de rattrapage que tu as.
:::

# TD n°1 : mélange et marche aléatoire

## Exercice 1.1 : marche aléatoire et fonction caractéristique

[P] Pas \(r_i\) valant \(+1\) avec probabilité \(p\), \(0\) avec probabilité \(s\), \(-1\) avec probabilité \(q\), \(p+s+q=1\). Position \(R_n=\sum_{i=1}^n r_i\), pas indépendants.

**1. Position moyenne.** Linéarité de l'espérance : \(\langle R_n\rangle=n\langle r\rangle\) avec \(\langle r\rangle=p-q\).

\[ \langle R_n\rangle=n\,(p-q) \]

**2. Variance.** Les pas étant indépendants, **les variances s'ajoutent** (termes croisés nuls). Avec \(\langle r^2\rangle=p+q\) :

\[ \mathrm{Var}(R_n)=n\big[(p+q)-(p-q)^2\big] \]

**3. Loi d'un pas avec des Dirac.** Chaque valeur possible donne un Dirac pondéré par sa probabilité :

\[ P(r)=p\,\delta(r-1)+s\,\delta(r)+q\,\delta(r+1) \]

:::box
**Pièges : pourquoi l'énoncé tient au Dirac**

Il permet d'écrire une loi discrète comme une densité, et donc de lui appliquer intégrales, convolution et transformée de Fourier, exactement comme à une loi continue. C'est le pont entre les deux mondes.
:::

**4. Fonction caractéristique.** Par filtrage du Dirac, \(\int\delta(r-a)f(r)\,\mathrm{d}r=f(a)\) :

\[ \varphi(\nu)=\langle e^{i\nu r}\rangle=p\,e^{i\nu}+s+q\,e^{-i\nu} \]

**Retrouver 1 et 2.** \(\varphi'(0)=i(p-q)\), donc \(\langle r\rangle=-i\varphi'(0)=p-q\). \(\varphi''(0)=-(p+q)\), donc \(\langle r^2\rangle=-\varphi''(0)=p+q\). Pour la marche entière, \(\varphi_{R_n}=\varphi^n\).

:::box
[A] **Méthode d'exo : le schéma pour toute marche aléatoire**

1. Écrire la loi d'*un* pas, au besoin avec des Dirac.
2. Sa fonction caractéristique \(\varphi\).
3. \(\varphi_{R_N}=\varphi^N\) (indépendance).
4. Moyenne et variance par \(-i\varphi'(0)\) et \(-\varphi''(0)\), ou directement par additivité.
:::

## Exercice 2 : mélange

**1.** Loi des probabilités totales, en conditionnant sur le type d'atome du site :

\[ p=c_1p_1+c_2p_2,\qquad c_1+c_2=1 \]

**2.** Pour \(M\) types : \(p=\sum_{k=1}^{M}c_k\,p_k\), avec \(\sum_k c_k=1\).

:::box
**Interprétation**

La probabilité observée sur un site au hasard est la **moyenne pondérée** des probabilités de chaque espèce, les poids étant les concentrations. C'est une *marginalisation* : on somme sur la variable cachée (le type d'atome) qu'on n'observe pas. Même structure que \(\langle A\rangle=\sum_\sigma P(\sigma)A(\sigma)\) en physique statistique.
:::

## Exercice 3 : somme de deux gaussiennes

\(X\) et \(Y\) indépendantes, de même loi \(\mathcal N(m,\sigma^2)\).

**1.** Par les fonctions caractéristiques (bien plus court que la convolution), \(\varphi_X(\nu)=e^{i\nu m}e^{-\sigma^2\nu^2/2}\), et l'indépendance donne le produit :

\[ \varphi_{X+Y}(\nu)=e^{i\nu(2m)}e^{-(2\sigma^2)\nu^2/2}\quad\Longrightarrow\quad X+Y\sim\mathcal N\big(2m,\;2\sigma^2\big) \]

par **unicité** de la fonction caractéristique.

**2.** Changement d'échelle, \(\varphi_{aX}(\nu)=\varphi_X(a\nu)\) avec \(a=1/2\) :

\[ \varphi_{(X+Y)/2}(\nu)=e^{i\nu m}e^{-(\sigma^2/2)\nu^2/2}\quad\Longrightarrow\quad \frac{X+Y}{2}\sim\mathcal N\!\left(m,\;\frac{\sigma^2}{2}\right),\ \text{écart-type } \frac{\sigma}{\sqrt2} \]

:::box
**Interprétation**

- **La gaussienne est stable par addition** : une somme de gaussiennes indépendantes est gaussienne *pour tout \(N\)*, sans avoir besoin du TCL. Le TCL dit que la gaussienne est l'attracteur ; ici elle est déjà un point fixe.
- **Moyenner réduit le bruit en \(1/\sqrt N\)** : la moyenne de \(N\) mesures a un écart-type \(\sigma/\sqrt N\). C'est le fondement de toute mesure répétée, et c'est exactement ce qui échoue pour la loi de Cauchy (exercice 4).
:::

## Exercice 4 : marches aléatoires continues (rappel)

**Cas 1 : \(P(r)=\tfrac12 e^{-|r|}\)** (loi de Laplace). Décroissance exponentielle, tous les moments existent : \(\langle r\rangle=0\), \(\langle r^2\rangle=2\). Variance **finie**, le **TCL s'applique** : \(R_n\to\mathcal N(0,2n)\), étalement en \(\sqrt n\). Vérification : \(\varphi(\nu)=1/(1+\nu^2)\), et \((1+\nu^2)^{-n}\simeq e^{-n\nu^2}\) pour \(\nu\) petit, gaussienne de variance \(2n\).

**Cas 2 : \(P(r)=\frac{1}{\pi(1+r^2)}\)** (Cauchy), \(\varphi(\nu)=e^{-|\nu|}\). Décroissance en \(r^{-2}\) : \(\int rP\) diverge déjà. **Ni moyenne ni variance**, le **TCL ne s'applique pas**. \(\varphi_{R_n}=e^{-n|\nu|}\) : \(R_n\) suit une Cauchy de paramètre \(n\), \(R_n/n\sim\) Cauchy(1). Loi **stable d'indice \(\alpha=1\)**, étalement en \(n\) : vol de Lévy, super-diffusion.

# TD n°3 : champ magnétique et oscillateur harmonique

## Exercice III.1 : champ magnétique (deux niveaux)

[P] \(N\) particules indépendantes et discernables, thermostat à \(T\). Sous le champ \(h\), chaque particule a deux énergies : \(E_0+\alpha h\) et \(E_0-\alpha h\).

**1. Fonction de partition.** Une particule : \(z=e^{-\beta(E_0+\alpha h)}+e^{-\beta(E_0-\alpha h)}=2e^{-\beta E_0}\cosh(\beta\alpha h)\). Discernables, donc pas de \(1/N!\) :

\[ Z=z^N=\big[2e^{-\beta E_0}\cosh(\beta\alpha h)\big]^N,\qquad \ln Z=N\big[-\beta E_0+\ln\big(2\cosh(\beta\alpha h)\big)\big] \]

**2. Énergie moyenne.** \(E=-\partial\ln Z/\partial\beta\), avec \(\partial_\beta\ln\cosh(\beta\alpha h)=\alpha h\tanh(\beta\alpha h)\) :

\[ E=N\big[E_0-\alpha h\tanh(\beta\alpha h)\big] \]

**3. Évolution avec \(h\).** \(h\tanh(\beta\alpha h)\ge0\) : l'énergie **décroît** quand \(|h|\) augmente, et c'est une fonction **paire** de \(h\). Elle va de \(NE_0\) (en \(h=0\)) à \(N(E_0-\alpha|h|)\) à champ fort, quand toutes les particules sont dans l'état favorisé.

**4. Développement limité.** \(\tanh x\simeq x\) avec \(x=\beta\alpha h\) :

\[ E\simeq N\left[E_0-\frac{\alpha^2h^2}{k_BT}\right] \]

:::box
**Interprétation**

**Pas d'effet au premier ordre** : la réponse est quadratique, parce que renverser le champ ne change rien. La sensibilité \(|\partial^2E/\partial h^2|=2N\alpha^2/k_BT\) est **inversement proportionnelle à \(T\)** : plus le système est froid, plus il est sensible au champ, car l'agitation thermique concurrence l'ordre que le champ impose. C'est la **loi de Curie**.
:::

**5. Champ inversé, champ nul.** \(h\to-h\) : \(Z\), \(E\), \(F\), \(S\) sont **inchangés** (inverser le champ échange les rôles des deux états). \(h=0\) : \(z=2e^{-\beta E_0}\), \(E=NE_0\), les deux états sont équiprobables.

**6. Entropie.** \(F=-k_BT\ln Z\) puis \(S=(E-F)/T\) :

\[ F=NE_0-Nk_BT\ln\big(2\cosh(\beta\alpha h)\big),\qquad S=Nk_B\Big[\ln\big(2\cosh(\beta\alpha h)\big)-\beta\alpha h\tanh(\beta\alpha h)\Big] \]

**7. Développement de l'entropie.** \(\ln(2\cosh x)\simeq\ln2+x^2/2\) et \(x\tanh x\simeq x^2\) :

\[ S\simeq Nk_B\ln2-\frac{Nk_B}{2}\left(\frac{\alpha h}{k_BT}\right)^2 \]

:::box
**Interprétation**

À \(h=0\), \(S=Nk_B\ln2\) : deux états équiprobables par particule, \(2^N\) micro-états équiprobables. **Le champ fait décroître l'entropie**, quadratiquement : il rend un état plus probable que l'autre, concentre la loi, donc *ordonne* le système, d'autant mieux que \(T\) est basse (effet en \((h/T)^2\)).

C'est le principe de la **désaimantation adiabatique** : on aimante à \(T\) fixée (l'entropie des spins chute, la chaleur part dans le thermostat), puis on isole et on coupe le champ ; l'entropie des spins doit remonter, en prenant de l'énergie au réseau, qui se refroidit.
:::

## Exercice III.2 : oscillateur harmonique

[P] \(N\) oscillateurs indépendants et discernables, niveaux \(E_n=nE_0\).

:::box
**Pièges : \(n\ge1\) ou \(n\ge0\) ?**

L'énoncé dit « \(n\) entier naturel **strictement positif** », donc \(n\ge1\), alors que la convention usuelle est \(n\ge0\). Les deux calculs ne diffèrent que d'un décalage de \(E_0\) par oscillateur (\(z\) multiplié par \(e^{-\beta E_0}\)) ; l'entropie est **identique**. Je suis l'énoncé ; si tu pars de \(n\ge0\), dis-le.
:::

**1.** Série géométrique de raison \(e^{-\beta E_0}<1\), démarrant à \(n=1\) :

\[ z=\sum_{n\ge1}e^{-\beta nE_0}=\frac{1}{e^{\beta E_0}-1},\qquad Z=z^N=\big(e^{\beta E_0}-1\big)^{-N} \]

**2.** \(F=-k_BT\ln Z\), \(U=-\partial\ln Z/\partial\beta\), \(S=(U-F)/T\) :

\[ F=Nk_BT\ln\big(e^{\beta E_0}-1\big),\qquad U=\frac{NE_0}{1-e^{-\beta E_0}} \]

\[ S=Nk_B\left[\frac{\beta E_0}{1-e^{-\beta E_0}}-\ln\big(e^{\beta E_0}-1\big)\right] \]

**3. Les deux limites.** \(T\to0\) (\(\beta E_0\gg1\)) : \(U\to NE_0\) (tous dans le niveau \(n=1\)) et \(S\to0\), troisième principe. \(T\to\infty\) (\(\beta E_0\ll1\)) : \(e^{\beta E_0}-1\simeq\beta E_0\), donc \(U\to Nk_BT\) (équipartition : deux degrés quadratiques) et

\[ S\simeq Nk_B\left[1+\ln\frac{k_BT}{E_0}\right]\longrightarrow+\infty \]

:::box
**Interprétation : la question piège**

L'entropie **ne sature pas**, contrairement au système à deux niveaux (\(S\to Nk_B\ln2\)). La raison est *structurelle* : le spectre de l'oscillateur est **non borné**. Le nombre de niveaux thermiquement accessibles, \(\sim k_BT/E_0\), augmente indéfiniment ; on n'« épuise » jamais les configurations. Un système à \(g\) niveaux sature à \(Nk_B\ln g\) parce qu'une fois les \(g\) états équipeuplés, il n'y a plus rien à occuper.

Ne dis donc jamais « l'entropie sature parce qu'au-delà d'une certaine température le nombre de configurations accessibles n'augmente plus » sans préciser **spectre borné**. Vrai pour le TD2 et III.1, **faux** ici.
:::

## Exercice III.3 : continuum d'états

[P] Chaque atome a une densité uniforme \(\mathrm{d}\varepsilon/A\) d'occuper un état dans \([\varepsilon,\varepsilon+\mathrm{d}\varepsilon]\), \(\varepsilon\in[0,A]\).

:::box
**D'où vient le \(1/A\)**

Le passage du discret au continu remplace \(\sum_\sigma\) par \(\int\rho(\varepsilon)\,\mathrm{d}\varepsilon\), où \(\rho(\varepsilon)\,\mathrm{d}\varepsilon\) est le *nombre d'états* dans la tranche. Ici la densité d'états est **uniforme** sur \([0,A]\), normalisée à un état au total : \(\rho=1/A\). Le poids de Boltzmann \(e^{-\beta\varepsilon}\) se multiplie à ce comptage, il ne le remplace pas. D'où \(z\) : *combien d'états*, fois *quel poids chacun*.
:::

**1.**

\[ z=\frac1A\int_0^A e^{-\beta\varepsilon}\,\mathrm{d}\varepsilon=\frac{1-e^{-\beta A}}{\beta A},\qquad Z=z^N=\left(\frac{1-e^{-\beta A}}{\beta A}\right)^{N} \]

**2.**

\[ F=-Nk_BT\ln\left(\frac{1-e^{-\beta A}}{\beta A}\right) \]

**3. Justification de \(u(T)\).** La probabilité qu'une particule ait son énergie dans \([\varepsilon,\varepsilon+\mathrm{d}\varepsilon]\) est le poids de Boltzmann fois le nombre d'états de la tranche, normalisé : \(P(\varepsilon)\,\mathrm{d}\varepsilon=e^{-\beta\varepsilon}\,\mathrm{d}\varepsilon/(Az)\). L'énergie moyenne est la somme des énergies pondérées par leur probabilité :

\[ u(T)=\int_0^A\varepsilon P(\varepsilon)\,\mathrm{d}\varepsilon=\frac{1}{Az}\int_0^A\varepsilon\,e^{-\beta\varepsilon}\,\mathrm{d}\varepsilon \]

C'est la formule discrète \(\langle E\rangle=\sum_iE_iP_i\) (« la somme des valeurs multipliée par leur proportion ») ; seul change le comptage, une densité au lieu d'un entier.

**4.** Avec \(\int_0^A\varepsilon e^{-\beta\varepsilon}\,\mathrm{d}\varepsilon=[1-(1+\beta A)e^{-\beta A}]/\beta^2\) et \(Az=(1-e^{-\beta A})/\beta\) :

\[ u(T)=\frac{1-(1+\beta A)e^{-\beta A}}{\beta(1-e^{-\beta A})}=k_BT-\frac{A}{e^{A/k_BT}-1},\qquad U=N\,u(T) \]

**5. Limites.** \(T\to0\) : le second terme s'évanouit, \(u\simeq k_BT\to0\). \(T\to\infty\) : \(\frac{A}{e^{\beta A}-1}\simeq\frac1\beta-\frac A2+\frac{\beta A^2}{12}\), donc \(u\simeq\frac A2-\frac{\beta A^2}{12}\to\frac A2\).

:::box
**Interprétation**

**\(T\to0\)** : seuls les états du bas de la bande sont peuplés, \(u\to0\). Que ce soit en \(k_BT\) (et non exponentiellement petit) vient de l'*absence de gap* : juste au-dessus de \(\varepsilon=0\) il y a toujours des états qu'une agitation même faible suffit à peupler.

**\(T\to\infty\)** : le poids de Boltzmann devient plat sur toute la bande, tous les états deviennent équiprobables, et l'énergie moyenne tend vers la **moyenne arithmétique de la bande**, \(A/2\) : un tirage uniforme sur \([0,A]\).
:::

# Examen 2025 : champ magnétique à \(2n+1\) états

[EXAMEN] \(N\) particules sans interaction, \(2n+1\) états d'énergie \(E_i^h=E_0-h\,m_i\), \(i\) de \(-n\) à \(n\), avec des aimantations symétriques (\(m_{-i}=-m_i\)).

:::box
[A] **À retenir**

C'est **le TD3 III.1 avec \(2n+1\) états au lieu de 2**. Le calcul est identique ; seul le \(\cosh\) (somme à deux termes) devient une somme à \(2n+1\) termes qu'on laisse telle quelle.
:::

**1. Loi de Gibbs.** Avec \(z=\sum_{j=-n}^{n}e^{-\beta(E_0-hm_j)}\) :

\[ P_i=\frac{e^{-\beta(E_0-hm_i)}}{z}=\frac{e^{\beta hm_i}}{\sum_j e^{\beta hm_j}},\qquad \langle m\rangle=\frac{\sum_i m_i\,e^{\beta hm_i}}{\sum_j e^{\beta hm_j}} \]

Le \(e^{-\beta E_0}\) se simplifie : seule compte la partie de l'énergie qui dépend de l'état.

**2.** \(Z_{\beta,h}=z^N\), donc \(\ln Z=N\ln z\) et \(\partial_h\ln Z=N\,\partial_hz/z=N\beta\sum_im_iP_i=N\beta\langle m\rangle\) :

\[ \langle m\rangle=\frac{1}{N\beta}\,\frac{\partial\ln Z_{\beta,h}}{\partial h} \]

**3. Variance.** En dérivant directement \(\langle m\rangle\) : \(\partial_h\langle m\rangle=\beta[\langle m^2\rangle-\langle m\rangle^2]=\beta\,\mathrm{Var}(m)\). Comme \(\partial_h^2\ln Z=N\beta\,\partial_h\langle m\rangle\) :

\[ \mathrm{Var}(m)=\langle m^2\rangle-\langle m\rangle^2=\frac{1}{N\beta^2}\,\frac{\partial^2\ln Z_{\beta,h}}{\partial h^2} \]

:::box
**Interprétation**

Cette égalité *est* le théorème de fluctuation-dissipation : à gauche les **fluctuations spontanées** de l'aimantation, à droite, via \(\partial\langle m\rangle/\partial h\), la **susceptibilité magnétique**, la réponse à un champ appliqué. Un système qui fluctue beaucoup est un système qui répond beaucoup.
:::

**4. Écart-type et rapport.** L'aimantation totale \(M=\sum_{k=1}^Nm_k\) est une somme de \(N\) variables indépendantes : \(\langle M\rangle=N\langle m\rangle\), \(\mathrm{Var}(M)=N\,\mathrm{Var}(m)\). Donc

\[ \sigma_M=\sqrt{N\,\mathrm{Var}(m)},\qquad \frac{\langle M\rangle}{\sigma_M}=\sqrt N\,\frac{\langle m\rangle}{\sqrt{\mathrm{Var}(m)}}\ \propto\ \sqrt N \]

:::box
[A] **Pièges : quelle aimantation ?**

La formule de l'énoncé donne la variance de l'aimantation d'**une** particule. Pour elle seule, \(\langle m\rangle/\sigma_m\) est d'ordre 1. Le \(\sqrt N\) concerne l'aimantation **totale**, ou la moyenne \(M/N\) (dont l'écart-type est \(\sqrt{\mathrm{Var}(m)/N}\), ce qui donne le même rapport). La question 5 suggère que c'est ce \(\sqrt N\) qui est attendu : écris quelle convention tu prends.
:::

**5. Interprétation.**

:::box
**Interprétation**

Le rapport signal sur bruit croît comme \(\sqrt N\) : pour \(N\sim10^{23}\), \(\sim10^{11}\). Les fluctuations de l'aimantation sont **totalement négligeables**, la réponse au champ est **déterministe et reproductible** : à chaque \(h\) correspond une aimantation bien définie. On peut donc *opérer* le système par un champ, pour écrire, lire et conserver une information : c'est le fondement de l'enregistrement magnétique. La limite est la miniaturisation : quand \(N\) devient petit, le bruit rejoint le signal.
:::

**6. Énergie libre, énergie, entropie.**

\[ F=NE_0-Nk_BT\ln\Big(\sum_{i=-n}^{n}e^{\beta hm_i}\Big),\qquad E=\frac{\partial(\beta F)}{\partial\beta}=N\big(E_0-h\langle m\rangle\big) \]

\[ S=\frac{E-F}{T}=Nk_B\left[\ln\Big(\sum_{i=-n}^{n}e^{\beta hm_i}\Big)-\beta h\langle m\rangle\right] \]

**7. Champ nul.** Chaque exponentielle vaut 1, la somme vaut \(2n+1\), et \(\langle m\rangle=0\) par symétrie :

\[ S_{\beta,h=0}=Nk_B\ln(2n+1) \]

:::box
**Interprétation**

**Quel type de système ?** \(N\) particules indépendantes à \(2n+1\) états **équiprobables** : le résultat micro-canonique \(S=k_B\ln\Omega\) avec \(\Omega=(2n+1)^N\). À champ nul, Gibbs donne le même poids à tous les états, l'entropie est maximale.

**Pourquoi \(S\neq0\) alors que toutes les particules sont à \(E_0\) ?** Parce que plusieurs états *distincts* partagent cette énergie : à \(h=0\) les \(2n+1\) états d'aimantation sont **dégénérés**. L'énergie ne les distingue plus, mais ce sont bien \(2n+1\) états différents, et l'information sur l'aimantation de chaque particule est perdue. L'entropie compte des *états*, pas des *niveaux*.

**Nom du phénomène** : la **dégénérescence**, et l'**entropie résiduelle** (ou de configuration) qui en résulte, qui subsiste même à température nulle. C'est la seule exception au « \(S\to0\) quand \(T\to0\) » : le troisième principe donne \(S\to k_B\ln g_0\).
:::

**8. Champ moyen.**

:::box
**Interprétation**

Remplacer chaque \(m_k\) par \(\langle m\rangle\) redonne le même résultat parce que les particules sont **sans interaction** : chacune ne voit que le champ \(h\), jamais ses voisines. Il n'y a aucune corrélation à détruire, la moyenne ne perd aucune information. Le champ moyen néglige les fluctuations des voisins ; sans couplage aux voisins, il n'y a rien à négliger, et l'approximation devient **exacte**.
:::

# TD n°4 : largeur de raie, énergie, magnétisme

## Exercice IV.1 : largeur de raie

:::box
**Pièges : deux coquilles dans l'énoncé**

L'intégrale de la question 1 doit être \(\iint P_\beta(v_x,v_y,v_z)\,\mathrm{d}v_x\,\mathrm{d}v_y\) (on intègre sur les *deux autres* composantes), et l'exponentielle porte évidemment \(-\tfrac\beta2 m(v_x^2+v_y^2+v_z^2)\).
:::

**1.** La densité se **factorise** en trois facteurs identiques, \(e^{-\beta mv^2/2}=e^{-\beta mv_x^2/2}\,e^{-\beta mv_y^2/2}\,e^{-\beta mv_z^2/2}\), et \(Z_\beta=(2\pi/\beta m)^{3/2}\). Intégrer sur \(v_x\) et \(v_y\) consomme deux des trois facteurs :

\[ P_\beta(v_z)=\sqrt{\frac{m}{2\pi k_BT}}\;\exp\left(-\frac{mv_z^2}{2k_BT}\right) \]

Gaussienne centrée de variance \(\langle v_z^2\rangle=k_BT/m\) : on retrouve l'équipartition \(\tfrac12m\langle v_z^2\rangle=\tfrac12k_BT\).

**2.** De \(\lambda=\lambda_0+\lambda_0v_z/c\) : \(v_z=c(\lambda-\lambda_0)/\lambda_0\) et \(|\mathrm{d}v_z/\mathrm{d}\lambda|=c/\lambda_0\). La conservation de la probabilité impose \(P(\lambda)=P_\beta(v_z)\,|\mathrm{d}v_z/\mathrm{d}\lambda|\) :

\[ P(\lambda)=\frac{c}{\lambda_0}\sqrt{\frac{m}{2\pi k_BT}}\;\exp\left(-\frac{mc^2(\lambda-\lambda_0)^2}{2k_BT\lambda_0^2}\right),\qquad \sigma_\lambda=\frac{\lambda_0}{c}\sqrt{\frac{k_BT}{m}} \]

Gaussienne centrée sur \(\lambda_0\).

:::box
**Pièges**

Le facteur \(|\mathrm{d}v_z/\mathrm{d}\lambda|\) est indispensable : c'est une *densité* qu'on transporte. Sans le jacobien, la densité obtenue n'est plus normalisée.
:::

:::box
**Interprétation**

**La raie n'est pas infiniment fine** : chaque atome a une vitesse \(v_z\) différente, donc un décalage Doppler différent ; la gaussienne des vitesses devient une raie gaussienne. C'est l'**élargissement Doppler**, avec \(\sigma_\lambda\propto\sqrt{T/m}\) :
- la largeur croît comme \(\sqrt T\) : **mesurer la largeur d'une raie, c'est mesurer la température**, ainsi qu'on prend à distance la température des étoiles et des plasmas ;
- elle décroît comme \(1/\sqrt m\) : atomes légers, raies larges ;
- pour affiner une raie il faut refroidir, d'où le refroidissement d'atomes en spectroscopie de haute résolution et dans les horloges atomiques.
:::

## Exercice IV.2 : fluctuations d'énergie en canonique

:::box
[EXAMEN] **À retenir**

Cet exercice *est* la démonstration de la question de cours « que dit le théorème de fluctuation-dissipation ? », tombée en 2025. À savoir refaire de tête.
:::

**1.** \(\partial_\beta Z=-\sum_XH(X)e^{-\beta H(X)}\), donc

\[ E=\langle H\rangle=-\frac{\partial\ln Z}{\partial\beta} \]

**2.** On dérive encore, avec \(\langle H\rangle=-Z'/Z\) (\('=\partial_\beta\)) :

\[ \frac{\partial E}{\partial\beta}=-\left[\frac{Z''}{Z}-\left(\frac{Z'}{Z}\right)^2\right]=-\big[\langle H^2\rangle-\langle H\rangle^2\big] \]

**3.** Comme \(\beta=1/k_BT\), \(\mathrm{d}T/\mathrm{d}\beta=-k_BT^2\), et avec \(C_v=\partial E/\partial T\) : \(\partial E/\partial\beta=-k_BT^2C_v\). D'où

\[ \langle H^2\rangle-\langle H\rangle^2=k_BC_vT^2 \]

**4.** \(\sigma_E=\sqrt{k_BC_v}\,T\).

**5.** Gaz parfait : \(C_v=\tfrac32Nk_B\), \(\sigma_E=k_BT\sqrt{\tfrac32N}\). Avec \(N=6\cdot10^{23}\), \(T=300\) K, \(k_B=1{,}38\cdot10^{-23}\) J/K :

\[ E\simeq 3{,}7\cdot10^{3}\ \text{J},\qquad \sigma_E\simeq4{,}1\cdot10^{-21}\times9{,}5\cdot10^{11}\simeq3{,}9\cdot10^{-9}\ \text{J},\qquad \frac{\sigma_E}{E}=\sqrt{\frac{2}{3N}}\simeq10^{-12} \]

**6.**

:::box
**Interprétation**

Quelques milliardièmes de joule de fluctuation autour de quelques milliers de joules : **douze ordres de grandeur d'écart**, inobservable. Conséquences :
- **canonique et micro-canonique sont équivalents** à la limite thermodynamique ; on choisit le plus commode ;
- **la thermodynamique classique, déterministe, est retrouvée** comme limite de la physique statistique ;
- la décroissance en \(1/\sqrt N\) montre que ces fluctuations *redeviennent* importantes pour les petits systèmes (nanoparticules, molécule unique, biophysique).
:::

## Exercice IV.3 : champ moyen

[P] \(N\) spins \(s_i=\pm1\) sur réseau cubique (6 voisins), \(H[X]=J\sum_{(i,j)}s_is_j\), \(J>0\). Loi donnée par l'énoncé : \(P(s_i)=e^{6\beta Jms_i}/(e^{6\beta Jm}+e^{-6\beta Jm})\).

**1.**

\[ \langle s_i\rangle=P(+1)-P(-1)=\tanh(6\beta Jm) \]

**2. Auto-cohérence** : le \(m\) injecté doit être celui qu'on obtient, \(m=\langle s_i\rangle\) :

\[ m=\tanh(6\beta Jm) \]

**3. Discussion graphique** : intersections de la droite \(y=m\) et de la sigmoïde \(y=\tanh(6\beta Jm)\) (pente \(6\beta J\) à l'origine, saturant à \(\pm1\)).
- \(m=0\) est **toujours** solution.
- \(6\beta J<1\) : la sigmoïde reste sous la droite, \(m=0\) est la **seule** solution : phase désordonnée.
- \(6\beta J>1\) : la sigmoïde part plus raide puis sature, elle recoupe la droite en \(\pm m_0\neq0\) : aimantation spontanée.

\[ T_c=\frac{6J}{k_B}\qquad\text{(plus généralement } zJ/k_B\text{, } z\text{ voisins)} \]

:::box
**Interprétation**

Sous \(T_c\), le système choisit spontanément \(+m_0\) ou \(-m_0\) alors que l'hamiltonien ne privilégie aucune direction : **brisure spontanée de symétrie**, et brisure d'ergodicité. La solution \(m=0\) subsiste mais devient instable (elle maximise l'énergie libre). Prix du champ moyen : les corrélations entre voisins sont effacées, l'ordre est surestimé (\(T_c\) trop haute, transition prédite même en 1D) ; il est d'autant meilleur que le nombre de voisins est grand.
:::

:::box
[A] **Pièges : incohérence de l'énoncé, à signaler en une phrase**

L'exercice est intitulé « anti-ferromagnétisme » et pose \(H=+J\sum s_is_j\) avec \(J>0\), qui favorise bien les spins antiparallèles. Mais le poids fourni, \(e^{+6\beta Jms_i}\), correspond au signe *ferromagnétique*. Avec le signe annoncé, on aurait \(m=-\tanh(6\beta Jm)\), dont \(m=0\) est la seule solution. Ce n'est pas faux physiquement : un antiferromagnétique n'a **jamais d'aimantation uniforme** ; il faut deux sous-réseaux \(m_A=-m_B\), et on retrouve une transition (température de Néel). **Suis le poids de l'énoncé**, c'est le résultat attendu.
:::

## Exercice IV.4 : minimisation de l'énergie libre

**1.** \(\Omega(\lambda)\) : états tels que \(\lambda(X)=\lambda\). La probabilité de cette valeur est la somme des poids de Gibbs sur ce sous-ensemble :

\[ P_\beta(\lambda)=\sum_{X\in\Omega(\lambda)}\frac{e^{-\beta H(X)}}{Z_\beta}=\frac{Z_\beta(\lambda)}{Z_\beta}=\frac{e^{-\beta F_\beta(\lambda)}}{e^{-\beta F_\beta}}=\exp\big[\beta\big(F_\beta-F_\beta(\lambda)\big)\big] \]

en posant \(F_\beta(\lambda)=-k_BT\ln Z_\beta(\lambda)\) et \(F_\beta=-k_BT\ln Z_\beta\).

**2.** \(F_\beta\) ne dépend pas de \(\lambda\). \(P_\beta(\lambda)\) est donc une fonction strictement décroissante de \(F_\beta(\lambda)\) : **la valeur d'équilibre maximise \(P_\beta\), donc minimise \(F_\beta(\lambda)\)**.

:::box
**Interprétation**

**La valeur la plus probable est aussi la seule observée.** \(F\propto N\) : un écart \(\delta f\) par particule donne un facteur \(e^{-\beta N\delta f}\), nul pour \(N\sim10^{23}\). La distribution de \(\lambda\) est un pic extrêmement fin, d'où \(\langle\lambda\rangle\simeq\lambda_{\text{eq}}\). C'est le fondement de la théorie des transitions de phase : on écrit \(F(\lambda)\) pour un paramètre d'ordre et on suit le minimum quand \(T\) varie.
:::

**3. Grand canonique.** Même raisonnement avec le poids \(e^{-\beta(H(X)-\mu N)}\), en sommant aussi sur \(N\) :

\[ \Xi(\lambda)=\sum_N\sum_{X\in\Omega(N,\lambda)}e^{-\beta(H(X)-\mu N)},\qquad P(\lambda)=\frac{\Xi(\lambda)}{\Xi}=\exp\big[\beta\big(J-J(\lambda)\big)\big] \]

L'équilibre minimise le **grand potentiel** \(J(\lambda)=-k_BT\ln\Xi(\lambda)\). Structure universelle : dans chaque ensemble, l'équilibre extrémise le potentiel associé (\(S\) maximale isolé, \(F\) minimale à \(T,V,N\), \(J\) minimal à \(T,\mu,V\)).

# TD n°5 : fermions, bosons, grand canonique

## I. Questions de cours

**1.** \(N^F_X\in\{0,1\}\) (Pauli) ; \(N^B_X\in\mathbb N\).

**2.** On part du poids grand canonique ; l'absence d'interaction rend l'énergie additive, donc \(\Xi=\prod_n\xi_n\) ; puis \(\langle N_n\rangle=\frac1\beta\partial_\mu\ln\xi_n\). Hypothèses : particules **indépendantes**, **indiscernables**, équilibre avec un réservoir qui impose \(T\) et \(\mu\).

**3. Allure de Fermi-Dirac.** Décroissante entre 0 et 1, valant \(1/2\) en \(\varepsilon_X=\mu\). À \(T\to0\) : marche d'escalier. Quand \(T\) augmente, la marche s'adoucit sur une largeur \(\sim k_BT\) : quelques états sous \(\mu\) se vident, quelques états au-dessus se peuplent.

**4.** Deux fermions identiques ne peuvent occuper le même état. Spin demi-entier : électrons, protons, neutrons, hélium 3. Pas les bosons (photons, phonons, hélium 4).

**5.** En canonique, \(\sum_nN_n=N\) **couple les nombres d'occupation**, \(Z\) ne se factorise pas. En grand canonique, \(N\) fluctue, la contrainte disparaît, \(\Xi=\prod_n\xi_n\) : chaque état se traite indépendamment.

## II. Statistiques de Bose-Einstein et de Fermi-Dirac

**1.**

\[ E(m)=\sum_nN_n\varepsilon_n,\qquad N(m)=\sum_nN_n \]

**2.1** L'exponentielle d'une somme devient un produit, et chaque \(N_n\) étant libre, la somme d'un produit devient le produit des sommes :

\[ \Xi=\sum_m e^{-\beta\sum_nN_n(\varepsilon_n-\mu)}=\sum_{N_0}\sum_{N_1}\cdots\prod_ne^{-\beta N_n(\varepsilon_n-\mu)}=\prod_n\xi_n \]

**2.2** En divisant terme à terme :

\[ P(m)=\prod_n\frac{e^{-\beta N_n(\varepsilon_n-\mu)}}{\xi_n} \]

**2.3** \(P(m)\) est un **produit de facteurs dont chacun ne dépend que d'un seul \(N_n\)**, chacun déjà normalisé. C'est la définition de l'indépendance : la loi jointe est le produit des marginales. Donc \(P(N_n)=e^{-\beta N_n(\varepsilon_n-\mu)}/\xi_n\). C'est *l'absence d'interaction* qui permet tout : énergie additive, poids multiplicatif, occupations indépendantes.

**3. Contrainte sur \(\mu\).** Bosons : \(\xi_n\) est une série géométrique de raison \(e^{-\beta(\varepsilon_n-\mu)}\), convergente seulement si \(\mu<\varepsilon_n\) pour tout \(n\), soit **\(\mu<\varepsilon_0\)**. Fermions : somme à deux termes, **aucune contrainte**.

**4.** \(\partial_\mu\xi_n=\sum_{N_n}\beta N_ne^{-\beta N_n(\varepsilon_n-\mu)}\), donc \(\frac1\beta\partial_\mu\ln\xi_n=\sum_{N_n}N_nP(N_n)=\langle N_n\rangle\).

**5. Bosons.** Avec \(x=e^{-\beta(\varepsilon_n-\mu)}\), \(\xi_n=1/(1-x)\) et \(\partial_\mu x=\beta x\) :

\[ \xi^B_n=\frac{1}{1-e^{-\beta(\varepsilon_n-\mu)}},\qquad \langle N_n\rangle^B=\frac{1}{e^{\beta(\varepsilon_n-\mu)}-1} \]

Si \(\beta(\varepsilon_n-\mu)\gg1\) : \(\langle N_n\rangle^B\simeq e^{-\beta(\varepsilon_n-\mu)}\), le facteur de Boltzmann. Allure : divergente quand \(\varepsilon_n\to\mu^+\), décroissante ensuite, non bornée.

:::box
**Interprétation : le condensat de Bose-Einstein**

À \(N\) fixé, quand \(T\) diminue, les états excités accueillent de moins en moins de particules ; pour maintenir \(\sum\langle N_n\rangle=N\), \(\mu\) remonte vers \(\varepsilon_0\). Quand \(\mu\to\varepsilon_0^-\), \(\langle N_0\rangle\) **diverge** : une *fraction macroscopique* des particules s'accumule dans le seul état fondamental. Transition de phase purement quantique, sans interaction ; observée en 1995 sur des gaz d'atomes ultra-froids, même mécanisme que la superfluidité de l'hélium 4.
:::

**6. Fermions.** \(N_n\in\{0,1\}\), deux termes :

\[ \xi^F_n=1+e^{-\beta(\varepsilon_n-\mu)},\qquad \langle N_n\rangle^F=\frac{1}{e^{\beta(\varepsilon_n-\mu)}+1} \]

Si \(\beta(\varepsilon_n-\mu)\gg1\) : \(\langle N_n\rangle^F\simeq e^{-\beta(\varepsilon_n-\mu)}\), **le même** facteur de Boltzmann que pour les bosons : la limite classique (partie III).

:::box
**Interprétation**

À \(T=0\) : marche d'escalier, tous les états sous \(\mu=E_F\) occupés (un par état), tous ceux au-dessus vides : la *mer de Fermi*. Quand \(T\) augmente, seuls les électrons dans une bande \(\sim k_BT\) autour de \(E_F\) peuvent être excités ; les autres n'ont nulle part où aller, les états voisins étant pleins. D'où la très faible contribution électronique à la capacité calorifique d'un métal : seule une fraction \(k_BT/E_F\) des électrons participe.
:::

## III. Limite classique et fluctuations

**1.** Le \(\pm1\) du dénominateur doit devenir négligeable : \(e^{\beta(\varepsilon_X-\mu)}\gg1\iff\langle n_X\rangle\ll1\) pour tous les états.

**2.** Le niveau le plus bas est le plus contraignant ; en le prenant comme origine :

\[ e^{-\beta\mu}\gg1\iff-\beta\mu\gg1\iff T\ll\frac{|\mu|}{k_B}=T_{\text{lim}}\qquad(\mu<0) \]

:::box
**Pièges**

L'inégalité surprend (\(T\ll\) une température limite pour la limite *classique*) parce que \(\mu\) dépend lui-même de \(T\) et de la densité. La formulation physique non ambiguë : **gaz dilué et chaud**, \(n\lambda^3\ll1\) avec \(\lambda=h/\sqrt{2\pi mk_BT}\).
:::

**3.** \(\langle n_X\rangle^F\simeq\langle n_X\rangle^B\simeq e^{-\beta(\varepsilon_X-\mu)}\ll1\) : les deux statistiques **coïncident** ; c'est **Maxwell-Boltzmann**.

:::box
**Interprétation**

Ces valeurs sont très petites devant 1 : les états sont presque tous **vides**. Or c'est sur l'occupation multiple d'un même état que fermions et bosons diffèrent. Si deux particules ne visent presque jamais le même état, Pauli ne mord plus et l'agglutinement des bosons n'a plus d'occasion de se manifester : **la nature quantique devient invisible**. On retrouve le facteur de Boltzmann classique et la thermodynamique du gaz parfait.
:::

**4. Les trois statistiques**, en fonction de \(x=\beta(\epsilon_X-\mu)\) :

\[ \langle n\rangle^B=\frac{1}{e^{x}-1}\ >\ \langle n\rangle^{MB}=e^{-x}\ >\ \langle n\rangle^F=\frac{1}{e^{x}+1} \]

Trois courbes décroissantes qui **se rejoignent** pour \(x\gg1\). Quand \(x\to0\), Bose diverge, Maxwell-Boltzmann tend vers 1, Fermi-Dirac vaut \(1/2\) (et tend vers 1 pour \(x<0\)). Les bosons sont toujours au-dessus du classique, les fermions toujours en dessous.

**5.** De \(J=-k_BT\ln\Xi=-pV\) : \(pV/k_BT=\sum_X\ln\xi_X\). En limite classique, \(\ln(1\pm u)\simeq\pm u\) donne \(\ln\xi_X\simeq e^{-\beta(\varepsilon_X-\mu)}=\langle n_X\rangle\) pour les deux statistiques, donc

\[ \frac{pV}{k_BT}=\sum_X\langle n_X\rangle=N\quad\Longrightarrow\quad pV=Nk_BT \]

L'équation des gaz parfaits est la signature de la limite classique. Hors de cette limite, les fermions exercent une pression *supérieure* (pression de dégénérescence) et les bosons une pression *inférieure*.

**6.** Avec \((\Delta N)^2=\frac1\beta\partial_\mu N\), \(N=\sum_X\langle n_X\rangle\) et \(u=e^{\beta(\varepsilon_X-\mu)}\) (\(\partial_\mu u=-\beta u\)) :

- **6.1 Fermions** : \(\partial_\mu\langle n\rangle=\beta u/(u+1)^2=\beta\langle n\rangle(1-\langle n\rangle)\), donc

\[ (\Delta N)^2=\sum_X\langle n_X\rangle(1-\langle n_X\rangle)=N-\sum_X\big(\langle n_X\rangle^F\big)^2 \]

- **6.2 Bosons** : \(\partial_\mu\langle n\rangle=\beta u/(u-1)^2=\beta\langle n\rangle(1+\langle n\rangle)\), donc

\[ (\Delta N)^2=\sum_X\langle n_X\rangle(1+\langle n_X\rangle)=N+\sum_X\big(\langle n_X\rangle^B\big)^2 \]

- **6.3 Maxwell-Boltzmann** : \(\langle n_X\rangle^2\ll\langle n_X\rangle\), d'où \((\Delta N)^2=N\).

**6.4**

:::box
**Interprétation**

\((\Delta N)^2=N\) est le **bruit de Poisson** : des particules indépendantes réparties au hasard. Les cas quantiques s'en écartent en sens opposés, par la seule corrélation statistique, sans aucune interaction :
- **Fermions**, \((\Delta N)^2<N\) : un état rempli est « verrouillé », l'occupation est plus régulière que le hasard, les fluctuations sont **réduites** (antibunching). À \(T=0\), où les \(\langle n\rangle\) valent 0 ou 1, elles s'annulent complètement.
- **Bosons**, \((\Delta N)^2>N\) : la présence de particules dans un état en favorise l'occupation, les fluctuations sont **amplifiées** (bunching), même mécanisme que l'émission stimulée du laser.
- **Classique** : états presque vides, corrélations invisibles, Poisson.

**Facteur de Fano** \(F=(\Delta N)^2/N\) : \(<1\) fermions, \(=1\) classique, \(>1\) bosons. Mesurable : il identifie la statistique d'un faisceau de particules.
:::

# Examen 2017 session 2 : système à deux niveaux hors équilibre

[EXAMEN] \(N\) particules indépendantes et discernables, états \(E_0<E_1\), populations \(n_0(t)\), \(n_1(t)\), \(n_0+n_1=N\). Cinétique : \(\mathrm{d}n_1/\mathrm{d}t=a\,n_0-b\,n_1\).

:::box
[A] **À retenir**

Seul exercice du programme hors équilibre. L'idée : **l'équilibre thermodynamique est le point fixe de la cinétique**, ce qui relie les constantes \(a\), \(b\) au facteur de Boltzmann.
:::

**1.** À l'équilibre, les populations sont **stationnaires** : \(\mathrm{d}n_1/\mathrm{d}t=0\) et \(\mathrm{d}n_0/\mathrm{d}t=-\mathrm{d}n_1/\mathrm{d}t=0\) (car \(n_0+n_1=N\) constant). Donc \(an_0=bn_1\) :

\[ \frac{n_1}{n_0}=\frac ab \]

**2.** À l'équilibre thermodynamique, les populations suivent aussi Gibbs : \(n_1/n_0=e^{-\beta(E_1-E_0)}\). En identifiant :

\[ \frac ab=\exp\left(-\frac{E_1-E_0}{k_BT}\right) \]

:::box
**Interprétation**

Relation de **bilan détaillé** : la thermodynamique contraint la cinétique. Les taux de montée \(a\) et de descente \(b\) ne sont pas indépendants, leur rapport est fixé par la température et l'écart d'énergie. Un modèle cinétique doit redonner Boltzmann à l'équilibre ; c'est l'argument d'Einstein pour introduire l'émission stimulée.
:::

**3. État initial.** Jusqu'à \(t=0\), équilibre avec \(E'_0=E_0-h\,\delta E\) et \(E'_1=E_1-h\,\delta E/2\). L'écart devient

\[ \Delta'=E'_1-E'_0=(E_1-E_0)+\frac{h\,\delta E}{2}>\Delta=E_1-E_0 \]

Le champ a **élargi** l'écart. Populations initiales de Boltzmann avec \(\Delta'\) :

\[ n_1(0)=\frac{N}{1+e^{\beta\Delta'}},\qquad n_0(0)=N-n_1(0) \]

**Évolution après \(t=0\).** Le champ est coupé ; avec \(n_0=N-n_1\), \(\mathrm{d}n_1/\mathrm{d}t=aN-(a+b)n_1\), équation linéaire du premier ordre :

\[ n_1(t)=n_1^{\text{eq}}+\big[n_1(0)-n_1^{\text{eq}}\big]e^{-t/\tau},\qquad n_1^{\text{eq}}=\frac{aN}{a+b},\qquad \tau=\frac{1}{a+b},\qquad n_0(t)=N-n_1(t) \]

Vérification : \(n_1^{\text{eq}}/n_0^{\text{eq}}=a/b=e^{-\beta\Delta}\), l'équilibre de Boltzmann sans champ.

:::box
**Interprétation**

Comme \(\Delta'>\Delta\), le niveau excité était *moins* peuplé sous champ qu'il ne doit l'être sans : \(n_1(0)<n_1^{\text{eq}}\). Après la coupure, \(n_1\) **croît** et \(n_0\) décroît, **exponentiellement**, vers le nouvel équilibre, avec un **temps unique** \(\tau=1/(a+b)\) : c'est la *somme* des taux qui pilote le retour, car montée et descente travaillent toutes deux à ramener le système à l'équilibre. C'est le versant « dissipation » du théorème de fluctuation-dissipation.
:::

:::box
[A] **À retenir : trois vérifications gratuites sur chaque résultat**

1. **Les limites** \(T\to0\) et \(T\to\infty\) sont-elles sensées ? (\(S\to0\) si le fondamental est non dégénéré ; équipartition ou saturation à haute \(T\).)
2. **La cohérence** \(S=(E-F)/T\) : c'est la définition de \(F\).
3. **Homogénéité et variables libres** : une fonction de \(x\) ne peut pas égaler une intégrale *sur* \(x\) ; l'argument d'une exponentielle ou d'un logarithme est sans dimension (\(\beta E\), \(\beta\mu\), \(\beta\alpha h\)).
:::

*QCM de vérification ajouté par Claude, tiré uniquement de ce document. Une ou plusieurs bonnes réponses par question.*

:::qcm Vérification — corrigés express
## TD1
1. Pour un pas valant \(+1\), \(0\), \(-1\) avec probabilités \(p\), \(s\), \(q\)…
a) \(\langle R_n\rangle=n(p-q)\)
b) \(\mathrm{Var}(R_n)=n[(p+q)-(p-q)^2]\)
c) \(\varphi(\nu)=pe^{i\nu}+s+qe^{-i\nu}\)
d) \(\mathrm{Var}(R_n)=n(p+q)\)
= a,b,c · Il faut retrancher le carré de la moyenne.
2. \(X\) et \(Y\) indépendantes de loi \(\mathcal N(m,\sigma^2)\). Alors \((X+Y)/2\)…
a) suit \(\mathcal N(m,\sigma^2/2)\)
b) suit \(\mathcal N(2m,2\sigma^2)\)
c) a un écart-type \(\sigma/\sqrt2\)
d) n'est gaussienne qu'à la limite \(N\to\infty\)
= a,c · La gaussienne est stable par addition pour tout \(N\).
## TD3 et examen 2025
3. Pour des particules discernables à deux niveaux \(E_0\pm\alpha h\)…
a) \(z=2e^{-\beta E_0}\cosh(\beta\alpha h)\)
b) \(Z=z^N/N!\)
c) \(E=N[E_0-\alpha h\tanh(\beta\alpha h)]\)
d) \(E\) est une fonction paire de \(h\)
= a,c,d · Discernables : pas de \(1/N!\).
4. À faible champ, l'entropie du TD3 III.1…
a) vaut environ \(Nk_B\ln2-\frac{Nk_B}{2}(\alpha h/k_BT)^2\)
b) diminue linéairement en \(h\)
c) diminue parce que le champ ordonne le système
d) est inchangée si on inverse le champ
= a,c,d · Décroissance quadratique : pas d'effet au premier ordre.
5. L'entropie de l'oscillateur harmonique quand \(T\to\infty\)…
a) sature à \(Nk_B\ln2\)
b) diverge logarithmiquement
c) ne sature pas, car le spectre est non borné
d) tend vers zéro
= b,c · Le nombre de niveaux accessibles croît comme \(k_BT/E_0\).
6. Continuum uniforme sur \([0,A]\) : quand \(T\to\infty\), l'énergie moyenne par particule tend vers…
a) \(0\)
b) \(A/2\)
c) \(k_BT\)
d) \(A\)
= b · Tous les états de la bande deviennent équiprobables.
7. Exo 2025 : \(\mathrm{Var}(m)\) s'obtient par…
a) \(\frac{1}{N\beta^2}\,\partial^2_h\ln Z\)
b) \(\frac1\beta\,\partial_h\langle m\rangle\)
c) \(\frac{1}{N\beta}\,\partial_h\ln Z\)
d) \(\langle m^2\rangle-\langle m\rangle^2\)
= a,b,d · La réponse c donne \(\langle m\rangle\), pas la variance.
8. Exo 2025 : remplacer les \(m_k\) par \(\langle m\rangle\) donne le même résultat parce que…
a) les particules sont sans interaction
b) le champ moyen est toujours exact
c) il n'y a aucune corrélation à détruire
d) \(N\) est grand
= a,c · Le champ moyen est une approximation en général, exacte ici.
## TD4
9. La largeur Doppler d'une raie…
a) croît comme \(\sqrt T\)
b) décroît comme \(1/\sqrt m\)
c) se calcule sans jacobien
d) permet de mesurer la température à distance
= a,b,d · Le jacobien \(|\mathrm{d}v_z/\mathrm{d}\lambda|\) est indispensable.
10. Dans la démonstration de \(\langle H^2\rangle-\langle H\rangle^2=k_BC_vT^2\), on utilise…
a) \(E=-\partial_\beta\ln Z\)
b) \(\mathrm{d}T/\mathrm{d}\beta=-k_BT^2\)
c) \(Z=z^N\)
d) \(\partial_\beta E=-\mathrm{Var}(H)\)
= a,b,d · La démonstration ne suppose pas de particules indépendantes.
11. Champ moyen \(m=\tanh(6\beta Jm)\) :
a) une aimantation spontanée apparaît pour \(6\beta J>1\)
b) \(T_c=6J/k_B\)
c) \(m=0\) n'est solution que pour \(T>T_c\)
d) le champ moyen surestime l'ordre
= a,b,d · \(m=0\) est toujours solution, mais instable sous \(T_c\).
12. La valeur d'équilibre d'une variable interne \(\lambda\)…
a) minimise \(F_\beta(\lambda)\)
b) maximise \(P_\beta(\lambda)=\exp[\beta(F_\beta-F_\beta(\lambda))]\)
c) est la seule observée en pratique, car \(F\propto N\)
d) maximise \(F_\beta(\lambda)\)
= a,b,c · En grand canonique, c'est le grand potentiel qui est minimisé.
## TD5 et examen 2017
13. Pour des fermions…
a) \(\xi_n=1+e^{-\beta(\varepsilon_n-\mu)}\)
b) \(\mu<\varepsilon_0\) obligatoirement
c) \((\Delta N)^2=N-\sum\langle n_X\rangle^2\)
d) \(\langle N_n\rangle\) vaut \(1/2\) en \(\varepsilon_n=\mu\)
= a,c,d · La contrainte sur \(\mu\) concerne les bosons.
14. Dans la limite classique, \(pV=Nk_BT\) parce que…
a) \(\ln\xi_X\simeq\langle n_X\rangle\) pour les deux statistiques
b) \(J=-pV\)
c) les particules interagissent
d) \(\sum_X\langle n_X\rangle=N\)
= a,b,d · Aucune interaction n'est nécessaire.
15. Système à deux niveaux avec \(\mathrm{d}n_1/\mathrm{d}t=an_0-bn_1\) :
a) à l'équilibre, \(a/b=e^{-(E_1-E_0)/k_BT}\)
b) le temps de relaxation est \(1/(a+b)\)
c) le temps de relaxation est \(1/(a-b)\)
d) après coupure du champ, \(n_1\) croît vers \(aN/(a+b)\)
= a,b,d · Les deux taux s'ajoutent pour ramener le système à l'équilibre.
:::
