# Questions de cours & interprétations
*Préparation de l'examen de physique statistique · calibrée sur les sujets 2017 (session 2), 2025 et le rattrapage 2025/2026*
Le bloc le plus rentable de l'épreuve : 4 questions sans calcul, qui se révisent. Chaque question est suivie de sa réponse, de ce qui rapporte en plus, et du piège quand il y en a un.

:::box
[EXAMEN] **Ce que montrent les trois sujets**

L'épreuve est bâtie sur un moule stable, en trois blocs :
1. **Questions de cours** : 4 questions, uniquement des définitions et des interprétations. Aucun calcul. C'est le bloc le plus prévisible.
2. **Marche aléatoire / probabilités** : fonction caractéristique, moyenne, variance, puis discussion de régimes.
3. **Statistique canonique** : particules indépendantes et discernables à quelques niveaux : \(Z\), \(F\), \(E\), \(S\), limites en température, et surtout l'interprétation.

Questions de cours réellement tombées :
- **2025** : les trois ensembles · théorème de fluctuation-dissipation · définition de la température · définition de l'entropie.
- **Rattrapage 2025/26** : cas d'emploi du grand canonique · grand potentiel · définition de la température · utilité de la fonction de Green.

La température est tombée **deux fois sur deux**, les trois ensembles aussi sous une forme ou une autre. Commence par là.
:::

:::box
**Pièges de l'épreuve : sans calculatrice, sans document**

Les applications numériques sont faites pour tomber juste à la main (puissances de dix, \(\sqrt{9\cdot 10^{23}}\simeq 9{,}5\cdot 10^{11}\)). Si un calcul devient moche, c'est qu'il y a une simplification que tu as ratée.
:::

## Comment répondre à une question de cours

:::box
[A] **À retenir : les trois choses que le correcteur attend, dans cet ordre**

1. **La définition formelle** : une formule. C'est le point sûr.
2. **Ce qu'elle veut dire** : une phrase de sens physique, sans formule.
3. **Une conséquence ou un exemple** : ce qui montre que tu ne récites pas.

Une question de cours à 2 points se traite en 5 minutes et 10 lignes. Ne rédige pas une page : tu perdrais le temps des exercices.
:::

# Bloc A : les ensembles et le cadre

## Q1. Dans quels cas utilise-t-on les distributions micro-canonique, canonique, grand canonique ?
[EXAMEN] *Tombée en 2025 (1.1) et au rattrapage (1.1)*

Les trois ensembles se distinguent par **ce que le système échange avec l'extérieur**, et donc par les grandeurs qui sont fixées.

| Ensemble | Échanges avec l'extérieur | Grandeurs fixées |
|---|---|---|
| Micro-canonique | aucun (système isolé) | \(E\), \(N\), \(V\) |
| Canonique | énergie seule (thermostat) | \(T\), \(N\), \(V\) |
| Grand canonique | énergie et matière | \(T\), \(\mu\), \(V\) |

- **Micro-canonique** : système fermé et isolé. Tous les micro-états d'énergie \(E\) sont équiprobables (postulat fondamental), \(P(\sigma)=1/\Omega\) et \(S=k_B\ln\Omega\).
- **Canonique** : système fermé (pas d'échange de particules), indéformable, en contact avec un thermostat qui lui impose \(T\). L'énergie fluctue, seule \(\langle E\rangle\) est fixée. \(P(\sigma)=e^{-\beta E_\sigma}/Z\).
- **Grand canonique** : système ouvert, en contact avec un réservoir qui impose \(T\) et \(\mu\). \(E\) et \(N\) fluctuent, seules \(\langle E\rangle\) et \(\langle N\rangle\) sont fixées. \(P(\sigma)=e^{-\beta(E_\sigma-\mu N_\sigma)}/\Xi\).

**Ce qui rapporte en plus**
- **D'où viennent les trois** : du même principe, le maximum d'entropie sous contraintes (multiplicateurs de Lagrange). Chaque contrainte ajoute un multiplicateur : \(\beta\) pour \(\langle E\rangle\), puis \(-\beta\mu\) pour \(\langle N\rangle\).
- **Exemples** : micro-canonique, un gaz dans une enceinte calorifugée ; canonique, presque toute expérience de laboratoire (le système est dans une pièce à température fixée) ; grand canonique, les gaz quantiques, les électrons d'un métal ou d'un semi-conducteur, l'adsorption d'un gaz sur une surface, les équilibres chimiques et liquide/vapeur.
- **Ils sont équivalents à la limite thermodynamique** : les fluctuations relatives sont en \(1/\sqrt N\), donc nulles en pratique pour \(N\sim10^{23}\). On choisit l'ensemble le plus commode à calculer ; le canonique est presque toujours le plus simple.

:::box
**Pièges**

Ne dis pas « canonique = système fermé » tout court : il faut aussi *indéformable* (\(V\) fixé) et *en contact avec un thermostat* (\(T\) fixé). Ce sont ces trois conditions ensemble qui fixent \(T\), \(V\), \(N\).
:::

## Q2. Qu'est-ce qu'un micro-état ? un macro-état ?

Un **micro-état** est une description complète du système : l'état de chacun de ses constituants. En classique, c'est un point de l'espace des phases \(X=(q_1,\dots,q_{3N},p_1,\dots,p_{3N})\) ; en quantique, un état propre du système.

Un **macro-état** est la donnée des quelques grandeurs macroscopiques mesurables (\(E\), \(T\), \(P\), \(V\), \(N\), l'aimantation…). Un même macro-état est compatible avec un nombre immense \(\Omega\) de micro-états.

La physique statistique met une loi de probabilité sur les micro-états et en déduit les grandeurs macroscopiques comme des *moyennes*.

**Ce qui rapporte en plus** : l'entropie mesure exactement cet écart d'information. \(S=k_B\ln\Omega\) compte les micro-états que le macro-état ne permet pas de distinguer : c'est l'*information manquante*.

## Q3. Qu'est-ce que l'espace des phases ?

L'espace dont **chaque point est un micro-état**. Pour \(N\) particules classiques en dimension 3, il a \(6N\) dimensions : 3 coordonnées de position et 3 de quantité de mouvement par particule. L'évolution du système y est une **trajectoire** ; une loi de probabilité sur les micro-états est une densité sur cet espace.

**Ce qui rapporte en plus**
- **Théorème de Liouville** : le long de l'évolution hamiltonienne, la densité dans l'espace des phases se conserve (le « fluide » de points représentatifs est incompressible). Une distribution d'équilibre doit donc être fonction des constantes du mouvement, typiquement de l'énergie seule : c'est ce qui justifie que \(P(\sigma)\) ne dépende de \(\sigma\) que par \(E_\sigma\).
- **Récurrence de Poincaré** : un système isolé dans un volume fini repasse arbitrairement près de son état initial, mais en un temps astronomique pour \(N\sim10^{23}\) ; ce n'est donc pas une objection à l'irréversibilité observée.

## Q4. Qu'est-ce que l'hypothèse ergodique ? À quoi sert-elle ?

Sur un temps long, la trajectoire du système **visite tous les micro-états accessibles**, et y passe un temps proportionnel à leur probabilité. Autrement dit, moyenne temporelle = moyenne d'ensemble.

**À quoi elle sert** : elle autorise à remplacer une moyenne temporelle (ce que mesure un appareil, qui intègre sur une durée) par une moyenne statistique sur les micro-états, la seule chose calculable. Sans elle, le formalisme serait sans lien avec l'expérience.

:::box
**Pièges**

L'ergodicité peut être *brisée* : un aimant sous sa température de Curie reste dans l'état « aimantation \(+m\) » sans jamais explorer « \(-m\) », car la barrière à franchir croît avec \(N\). C'est ce qui rend possible un état ordonné stable.
:::

## Q5. Quel est le postulat fondamental de la physique statistique ?

Pour un système **isolé** à l'équilibre, tous les micro-états accessibles (compatibles avec \(E\), \(V\), \(N\)) sont **équiprobables** : \(P(\sigma)=1/\Omega(E,V,N)\). C'est le seul postulat ; les ensembles canonique et grand canonique s'en déduisent en traitant le système comme une petite partie d'un grand système isolé (système + thermostat).

# Bloc B : les grandeurs et leur définition

## Q6. Quelle est la définition de la température d'un système ?
[EXAMEN] *Tombée en 2025 (1.3) et au rattrapage (1.3) : deux fois sur deux*

\[ \frac{1}{T}=\left(\frac{\partial S}{\partial E}\right)_{V,N} \]

**Sens physique** : elle mesure *à quel point le nombre de micro-états accessibles augmente quand on apporte de l'énergie au système*. Un système « froid » gagne beaucoup d'entropie pour peu d'énergie reçue ; un système « chaud » en gagne peu. Comme \(T>0\), l'entropie croît avec l'énergie.

**Ce qui rapporte en plus : trois conséquences**
1. **Équilibre thermique.** Deux sous-systèmes en contact échangent de l'énergie jusqu'à maximiser \(S_1+S_2\) à \(E_1+E_2\) fixée, c'est-à-dire jusqu'à \(\partial S_1/\partial E_1=\partial S_2/\partial E_2\), soit \(T_1=T_2\). L'énergie va spontanément du chaud vers le froid : c'est une *conséquence* de la définition.
2. **Lien avec Gibbs.** Dans la maximisation d'entropie sous contrainte sur \(\langle E\rangle\), le multiplicateur de Lagrange est \(\beta=1/k_BT\) : c'est lui qui apparaît dans le facteur de Boltzmann \(e^{-\beta E}\).
3. **Interprétation cinétique.** Pour un gaz parfait monoatomique, \(\tfrac12 m\langle v^2\rangle=\tfrac32k_BT\) : la température est proportionnelle à l'agitation thermique.

:::box
**Pièges**

**La température n'est pas une énergie.** C'est une variable *intensive*, conjuguée de l'entropie (extensive). \(k_BT\) est une énergie, \(T\) non. Et elle n'a de sens que *statistiquement* : une particule unique n'a pas de température.
:::

## Q7. Quelle est la définition de l'entropie d'un système ?
[EXAMEN] *Tombée en 2025 (1.4)*

Trois écritures, de la plus particulière à la plus générale. Donne au moins les deux premières.

1. **Formule de Boltzmann** (micro-canonique, micro-états équiprobables) : \(S=k_B\ln\Omega\), où \(\Omega\) est le nombre de micro-états accessibles.
2. **Formule de Gibbs** (valable dans tous les ensembles) :

\[ S=-k_B\sum_\sigma P(\sigma)\ln P(\sigma) \]

Elle redonne la première quand tous les \(P(\sigma)\) valent \(1/\Omega\).

3. **Lien thermodynamique** : \(\mathrm{d}S=\delta Q_{\text{rév}}/T\), et en canonique \(S=-\partial F/\partial T=(E-F)/T\).

**Sens physique** : l'entropie mesure le **nombre de configurations microscopiques compatibles avec l'état macroscopique observé**, c'est-à-dire l'information qui manque quand on ne connaît que les grandeurs macroscopiques. Maximale quand la loi est la plus étalée, nulle quand un seul micro-état est occupé.

:::box
**Pièges : \(s\) ou \(S\) ?**

La formule ne dit pas d'elle-même à quelle échelle elle s'applique. C'est l'erreur qui coûte le plus cher dans les exercices canoniques.
- Avec les probabilités d'**une particule** (\(p\), \(q\) pour deux niveaux), tu obtiens l'entropie *par particule* \(s\) : il faut **multiplier par \(N\)**.
- Avec les \(P(\sigma)\) des micro-états du **système entier**, tu obtiens \(S\) directement.

Pour des particules indépendantes, les deux coïncident :

\[ S=-k_B\big[\langle N-n\rangle\ln p+\langle n\rangle\ln q\big]=-Nk_B\big(p\ln p+q\ln q\big)=N\,s \]
:::

## Q8. Qu'est-ce que la fonction de partition ? Que contient-elle ?

\[ Z=\sum_{\sigma}e^{-\beta E_\sigma}\qquad\text{(somme sur tous les micro-états)} \]

C'est d'abord la **constante de normalisation** de la loi de Gibbs, \(P(\sigma)=e^{-\beta E_\sigma}/Z\). Mais c'est surtout la **fonction génératrice de toute la thermodynamique** : une fois \(Z\) connue, tout se déduit par dérivation.

\[ F=-k_BT\ln Z,\qquad E=-\frac{\partial \ln Z}{\partial\beta}=\frac{\partial(\beta F)}{\partial\beta},\qquad S=-\frac{\partial F}{\partial T} \]

**Ce qui rapporte en plus**
- **Ce qu'elle compte** : le nombre effectif de micro-états thermiquement accessibles. À \(T\to0\), \(Z\to g_0\) (dégénérescence du fondamental) ; à \(T\to\infty\), \(Z\to\) nombre total d'états.
- **Factorisation** : \(Z=z^N\) pour des particules indépendantes *discernables*, \(Z=z^N/N!\) pour des indiscernables. Elle vient de ce que l'énergie est additive, donc l'exponentielle se factorise, donc la somme d'un produit devient le produit des sommes.
- Avec deux *types* de particules : \(Z=z_A^{N_A}z_B^{N_B}\), donc \(F=F_A+F_B\), \(E=E_A+E_B\), \(S=S_A+S_B\).

:::box
**Pièges**

Le \(1/N!\) (correction de Gibbs) n'apparaît que pour des particules **indiscernables** (les molécules d'un gaz). Dès que l'énoncé dit « discernables » (atomes sur un réseau, spins sur des sites), il n'y a **pas** de \(1/N!\). Lis cette ligne avant de commencer.
:::

## Q9. Qu'est-ce que le facteur de Boltzmann ? D'où vient sa forme ?

C'est le poids d'un micro-état d'énergie \(E_\sigma\) en canonique : \(P(\sigma)=e^{-\beta E_\sigma}/Z\), avec \(\beta=1/k_BT\).

**D'où il vient** : on applique l'équiprobabilité au grand système isolé « système + thermostat ». La probabilité que le petit système soit dans \(\sigma\) est proportionnelle au nombre de micro-états du thermostat quand celui-ci a l'énergie \(E_{\text{tot}}-E_\sigma\). En écrivant \(\ln\Omega_{\text{th}}=S_{\text{th}}/k_B\) et en développant au premier ordre, \(S_{\text{th}}(E_{\text{tot}}-E_\sigma)\simeq S_{\text{th}}(E_{\text{tot}})-E_\sigma/T\), d'où le facteur \(e^{-E_\sigma/k_BT}\).

**Ce qui rapporte en plus** : le seul paramètre qui compte est \(\beta\Delta E\), le rapport entre l'écart d'énergie et l'agitation thermique, jamais \(\Delta E\) seul ni \(T\) seule. \(\beta\Delta E\gg1\) : régime froid, niveau gelé. \(\beta\Delta E\ll1\) : régime chaud, niveaux équipeuplés.

## Q10. Qu'est-ce que l'énergie libre ? Pourquoi est-elle minimale à l'équilibre ?

\[ F=E-TS=-k_BT\ln Z,\qquad \mathrm{d}F=-S\,\mathrm{d}T-p\,\mathrm{d}V+\mu\,\mathrm{d}N \]

C'est le potentiel adapté à l'ensemble canonique (\(T\), \(V\), \(N\) fixés), d'où \(S=-\partial F/\partial T\), \(p=-\partial F/\partial V\), \(\mu=\partial F/\partial N\).

**Pourquoi elle est minimale** : \(F=E-TS\) réalise le compromis entre deux tendances opposées. Le système veut *baisser son énergie* et *augmenter son entropie*, et \(T\) arbitre. Maximiser l'entropie *totale* (système + thermostat) à \(T\) fixée revient exactement à minimiser \(F\) du seul système. À basse température le terme \(E\) l'emporte (le système se range dans son fondamental), à haute température le terme \(-TS\) l'emporte (il se désordonne) ; les transitions de phase sont le basculement de l'un à l'autre.

## Q11. À quoi correspond le grand potentiel ?
[EXAMEN] *Tombée au rattrapage (1.2)*

Le grand potentiel \(J\) est au grand canonique ce que \(F\) est au canonique :

\[ J=-k_BT\ln\Xi=F-\mu N,\qquad \mathrm{d}J=-S\,\mathrm{d}T-p\,\mathrm{d}V-N\,\mathrm{d}\mu \]

où \(\Xi\) est la grande fonction de partition. Grandeur **extensive**, fonction de \(T\), \(\mu\) (intensives) et \(V\). On en tire \(S=-\partial J/\partial T\), \(p=-\partial J/\partial V\), \(N=-\partial J/\partial\mu\).

**Sens physique** : à \(T\), \(\mu\), \(V\) fixés, l'équilibre correspond au **minimum de \(J\)**, comme \(F\) est minimale en canonique et \(S\) maximale pour un système isolé.

**Ce qui rapporte en plus** : pour un système homogène, l'extensivité impose \(J=-pV\), d'où \(pV/k_BT=\ln\Xi=\sum_X\ln\xi_X\). C'est cette relation qui redonne \(pV=Nk_BT\) dans la limite classique (TD5, partie III).

## Q12. Qu'est-ce que le potentiel chimique ?

\[ \mu=\left(\frac{\partial F}{\partial N}\right)_{T,V}=-T\left(\frac{\partial S}{\partial N}\right)_{E,V} \]

C'est le **coût en énergie libre pour ajouter une particule**, à \(T\) et \(V\) fixés : la variable conjuguée de \(N\), comme \(T\) l'est de \(S\). Il gouverne les échanges de *matière* comme \(T\) gouverne les échanges d'*énergie* : deux systèmes qui échangent des particules équilibrent leurs potentiels chimiques, et les particules vont du \(\mu\) élevé vers le \(\mu\) faible.

**Ce qui rapporte en plus** : pour un gaz classique dilué, \(\mu\) est très négatif (\(e^{-\beta\mu}\gg1\)), c'est la condition de la limite classique du TD5. Pour des fermions à \(T=0\), \(\mu=E_F\). Pour des bosons, \(\mu\) doit rester sous le niveau fondamental \(\varepsilon_0\), et c'est quand \(\mu\to\varepsilon_0^-\) qu'apparaît le condensat de Bose-Einstein.

# Bloc C : fluctuations

## Q13. Que dit le théorème de fluctuation-dissipation ?
[EXAMEN] *Tombée en 2025 (1.2)*

Il relie deux choses qui n'ont a priori rien à voir :
- les **fluctuations spontanées** d'une grandeur à l'équilibre (sa variance) ;
- la **réponse** du système à une perturbation extérieure (la susceptibilité associée).

Énoncé : *la variance d'une grandeur à l'équilibre est proportionnelle à la susceptibilité du système vis-à-vis du champ conjugué de cette grandeur.* Les deux cas du cours :

\[ \langle H^2\rangle-\langle H\rangle^2=k_B C_v T^2\qquad\text{(énergie / capacité calorifique)} \]

\[ \frac{\partial\langle m\rangle}{\partial h}=\beta\,\mathrm{Var}(m)\qquad\text{(aimantation / susceptibilité magnétique)} \]

**Ce qui rapporte en plus**
- **Démonstration en trois lignes** (TD4 IV.2, peut être redemandée) : de \(E=-\partial\ln Z/\partial\beta\) on tire \(\partial E/\partial\beta=-[\langle H^2\rangle-\langle H\rangle^2]\) ; puis \(\partial E/\partial\beta=(\partial E/\partial T)(\mathrm{d}T/\mathrm{d}\beta)=-k_BT^2C_v\), puisque \(\mathrm{d}T/\mathrm{d}\beta=-k_BT^2\).
- **Sens physique** : un système qui fluctue beaucoup spontanément est un système qui répond beaucoup quand on le sollicite, donc qui dissipe beaucoup. Agitation spontanée et réponse forcée sont deux faces du même mécanisme microscopique.
- **Exemple** : le mouvement brownien. L'agitation désordonnée de la particule (fluctuation) et le frottement visqueux qu'elle subit (dissipation) viennent des mêmes chocs moléculaires : relation d'Einstein \(D=\mu k_BT\) (ici \(\mu\) est la mobilité).
- **Conséquence** : \(C_v\ge0\) nécessairement, puisque c'est une variance divisée par \(k_BT^2\).

## Q14. Pourquoi les fluctuations sont-elles négligeables à l'échelle macroscopique ?

Les grandeurs extensives et leurs variances croissent toutes deux comme \(N\), donc l'**écart-type relatif** décroît comme \(1/\sqrt N\) : \(\sigma_E/E\sim1/\sqrt N\). Pour une mole, \(1/\sqrt N\sim10^{-12}\) : totalement inobservable.

**Conséquences** : (i) les grandeurs macroscopiques sont parfaitement déterminées alors même que le microscopique est aléatoire ; (ii) les trois ensembles sont équivalents à la limite thermodynamique ; (iii) la thermodynamique classique, déterministe, est retrouvée comme limite de la physique statistique.

**Application numérique type** (TD4 IV.2, sans calculatrice). Une mole de gaz parfait à 300 K, \(N=6\cdot10^{23}\), \(k_B=1{,}38\cdot10^{-23}\) J/K :

\[ E=\tfrac32 Nk_BT\simeq 3{,}7\cdot10^{3}\ \text{J},\qquad \sigma_E=k_BT\sqrt{\tfrac32 N}\simeq 4\cdot10^{-9}\ \text{J},\qquad \frac{\sigma_E}{E}=\sqrt{\frac{2}{3N}}\simeq 10^{-12} \]

Le rapport \(\langle M\rangle/\sigma_M\propto\sqrt N\) est le même résultat vu à l'envers : c'est parce qu'il est énorme qu'on peut piloter un système macroscopique par un champ, de façon reproductible.

## Q15. Qu'est-ce que l'anomalie de Schottky ?

C'est le **pic de la capacité calorifique** \(C(T)=\partial E/\partial T\) de tout système à nombre fini de niveaux, autour de \(k_BT\sim\Delta E\).

**Pourquoi un pic** : à basse température les particules sont gelées dans le fondamental, chauffer ne change rien, \(C\simeq0\). À haute température les niveaux sont déjà équipeuplés, chauffer ne change plus rien non plus, \(C\to0\). Entre les deux, chaque apport d'énergie fait basculer des particules vers l'état excité : c'est là que \(C\) est maximale.

**Ce qui rapporte en plus** : mesurer \(C(T)\) permet de *voir* la structure des niveaux. Un pic : un écart \(\Delta E\sim k_BT_{\max}\). Deux pics : deux populations avec deux écarts différents (le sujet « deux types de particules A et B »).

:::box
**Pièges**

L'anomalie de Schottky est la signature d'un spectre **borné**. Un oscillateur harmonique, qui a une infinité de niveaux, n'en présente pas : sa capacité calorifique croît puis sature à \(Nk_B\) (équipartition), sans jamais redescendre.
:::

# Bloc D : probabilités, marche aléatoire, diffusion

## Q16. Qu'est-ce qu'une fonction caractéristique ? À quoi sert-elle ?

\[ \varphi_X(\nu)=\langle e^{i\nu X}\rangle=\int_{-\infty}^{+\infty}p_X(x)\,e^{i\nu x}\,\mathrm{d}x \]

La transformée de Fourier de la densité. Elle **caractérise la loi** (unicité) et a trois propriétés, qui sont les trois raisons de s'en servir :
1. **Elle engendre les moments** : \(\langle X\rangle=-i\varphi'(0)\), \(\langle X^2\rangle=-\varphi''(0)\).
2. **Elle transforme les sommes en produits** : si \(X\) et \(Y\) sont indépendantes, \(\varphi_{X+Y}=\varphi_X\varphi_Y\). La convolution des densités devient une multiplication.
3. **Changement d'échelle** : \(\varphi_{aX+b}(\nu)=e^{i\nu b}\varphi_X(a\nu)\).

**Ce qui rapporte en plus** : une marche aléatoire est une *somme* de pas indépendants, donc sa fonction caractéristique est le *produit* de celles des pas ; on obtient la loi de \(R_N\) sans calculer une seule convolution. À savoir par cœur : gaussienne \(\mathcal N(m,\sigma^2)\), \(\varphi(\nu)=e^{i\nu m}e^{-\sigma^2\nu^2/2}\) ; loi de Cauchy, \(\varphi(\nu)=e^{-a|\nu|}\).

## Q17. Énoncez le théorème central limite. Quelles sont ses hypothèses ?

Si \(X_1,\dots,X_N\) sont **indépendantes**, de **même loi**, de moyenne \(m\) et de variance \(\sigma^2\) **toutes deux finies**, alors

\[ \frac{\sum_{n=1}^N X_n-Nm}{\sigma\sqrt N}\ \xrightarrow[N\to\infty]{}\ \mathcal N(0,1) \]

La somme devient gaussienne, quelle que soit la loi de départ : la gaussienne est un **point fixe attractif** de l'addition. **L'hypothèse critique est la finitude de la variance.**

**Ce qui rapporte en plus : la preuve en une ligne.** Pour une variable centrée réduite, \(\varphi(\nu)=1-\nu^2/2+o(\nu^2)\), donc

\[ \varphi_{S_N/\sqrt N}(\nu)=\Big[\varphi\Big(\tfrac{\nu}{\sqrt N}\Big)\Big]^N=\Big[1-\frac{\nu^2}{2N}+o\Big(\tfrac1N\Big)\Big]^N\longrightarrow e^{-\nu^2/2} \]

Le développement à l'ordre 2 n'est licite que si le moment d'ordre 2 existe : d'où l'hypothèse. C'est le TCL qui explique que la diffusion soit décrite par une gaussienne qui s'élargit en \(\sqrt t\).

## Q18. Que se passe-t-il quand le TCL ne s'applique pas ? Lois stables, Cauchy, vols de Lévy

Si la variance est infinie, la somme converge vers une autre **loi stable**. Les lois stables sont exactement celles qui se reproduisent par addition ; la gaussienne en est un cas particulier. Elles ont un **indice de stabilité** \(\alpha\in\,]0,2]\) :
- queue \(P(r)\sim|r|^{-(1+\alpha)}\) ;
- **le moment d'ordre \(k\) existe si et seulement si \(k<\alpha\)** ;
- \(\varphi(\nu)=e^{-a|\nu|^\alpha}\) ;
- l'étalement croît comme \(N^{1/\alpha}\) au lieu de \(\sqrt N\).

\(\alpha=2\) : gaussienne. \(\alpha=1\) : **loi de Cauchy** \(P(r)=\frac{1}{\pi(1+r^2)}\), \(\varphi(\nu)=e^{-|\nu|}\), ni moyenne ni variance.

:::box
[A] **Méthode d'exo : reconnaître le cas où l'on est (TD1 ex. 4)**

1. Regarde la **décroissance de la densité** à l'infini. Exponentielle ou plus rapide : tous les moments existent, TCL. En puissance \(|r|^{-(1+\alpha)}\) : lis \(\alpha\) directement.
2. Vérifie la convergence de \(\int rP(r)\,\mathrm{d}r\) et \(\int r^2P(r)\,\mathrm{d}r\).
3. Variance finie : TCL, limite gaussienne de variance \(N\sigma^2\).
4. Variance infinie : passe par la fonction caractéristique ; son comportement en \(\nu\to0\), \(\varphi(\nu)\simeq1-a|\nu|^\alpha\), donne l'exposant.
:::

**Vols de Lévy** : marche aléatoire dont les pas suivent une loi stable \(\alpha<2\). De longs sauts rares séparés par des paquets de petits pas, au lieu du nuage homogène du brownien. Observés dans les trajectoires de prédateurs en quête de nourriture, la diffusion anormale en milieu désordonné, les cours financiers.

:::box
**Pièges**

Pour la loi de Cauchy, la moyenne empirique \(\frac1N\sum X_n\) **ne converge pas** : elle suit encore une loi de Cauchy de même largeur, quel que soit \(N\). Accumuler des mesures n'améliore rien.
:::

## Q19. Quelle est l'utilité de la fonction de Green de la diffusion ?
[EXAMEN] *Tombée au rattrapage (1.4)*

L'équation \(\partial W/\partial t-D\Delta W=S(X,t)\) est **linéaire**. La fonction de Green \(G\) est sa **réponse impulsionnelle** : la solution pour une source ponctuelle et instantanée (un Dirac en espace et en temps). En dimension 3 :

\[ G(X,t)=\left(\frac{1}{\sqrt{2\pi\chi^2t}}\right)^{3}\exp\left(-\frac{x^2+y^2+z^2}{2\chi^2t}\right),\qquad \chi^2=2D \]

**Son utilité** : une fois \(G\) connue, on obtient la solution pour *n'importe quelle* source ou condition initiale par un produit de convolution \(W=G*S\), grâce au principe de superposition : la source se décompose en impulsions élémentaires, la réponse totale est la somme des réponses. En Fourier, la convolution devient un produit, \(\widehat W=\widehat G\,\widehat S\).

**Ce qui rapporte en plus : l'interprétation probabiliste.** \(G(X,t)\) est la **densité de probabilité de trouver en \(X\) à l'instant \(t\) une particule partie de l'origine à \(t=0\)** : ce que devient un Dirac au bout du temps \(t\). Une gaussienne dont la variance croît comme \(\chi^2t\), ce qui relie d'un coup marche aléatoire, TCL et diffusion. On en tire la largeur du nuage \(\sqrt{\langle r^2\rangle}=\sqrt{3\chi^2 t}\) en 3D, et le coefficient de diffusion mesurable \(D=\chi^2/2=\sigma^2/2\tau\).

## Q20. D'où vient l'équation de diffusion ? Pourquoi l'étalement en \(\sqrt t\) ?

Une marche aléatoire de pas de variance \(\sigma^2\) toutes les durées \(\tau\). Après \(N=t/\tau\) pas indépendants, les variances s'ajoutent :

\[ \langle R_N^2\rangle=N\sigma^2=\frac{\sigma^2}{\tau}\,t=\chi^2 t,\qquad \frac{\partial P}{\partial t}=\frac{\chi^2}{2}\,\Delta P \]

**Pourquoi \(\sqrt t\) et non \(t\)** : les pas sont indépendants et de moyenne nulle, donc ce sont les *variances* qui s'additionnent, pas les déplacements ; les termes croisés \(\langle r_nr_m\rangle\) sont nuls. La distance typique est \(\sqrt{\langle R^2\rangle}\propto\sqrt t\), et non \(\propto t\) comme pour un mouvement balistique.

**Classification des régimes**, utile pour toute question « que dire de \(R_N\) ? » : si \(\langle R_N^2\rangle\propto N^{\gamma}\), alors \(\gamma=0\) localisé, \(\gamma=1\) diffusion normale (brownien), \(1<\gamma<2\) super-diffusion, \(\gamma=2\) balistique.

# Bloc E : statistique quantique

## Q21. Principe d'exclusion de Pauli : énoncé, particules concernées
*TD5 I.4*

**Deux fermions identiques ne peuvent pas occuper le même état quantique individuel** : \(N_n\in\{0,1\}\).

Il s'applique aux **fermions**, de spin *demi-entier* : électrons, protons, neutrons, neutrinos, quarks, noyaux à nombre impair de nucléons comme l'hélium 3. Pas aux **bosons**, de spin *entier* : photons, phonons, hélium 4, noyaux à nombre pair de nucléons. Pour eux \(N_n\) est quelconque, et ils tendent même à s'accumuler dans le même état.

**Ce qui rapporte en plus** : la fonction d'onde de fermions identiques est *antisymétrique* par échange ; si deux étaient dans le même état, elle serait nulle. Conséquences : la structure en couches des atomes et la classification périodique, la stabilité de la matière, la mer de Fermi des électrons d'un métal, la pression de dégénérescence qui soutient les naines blanches.

## Q22. Pourquoi le grand canonique plutôt que le canonique en statistique quantique ?
*TD5 I.5*

C'est une raison **technique**. En canonique, \(\sum_n N_n=N\) est fixé : cette contrainte **couple les nombres d'occupation** de tous les états, on ne peut pas sommer librement sur \(N_0\), puis \(N_1\)… La somme ne se factorise pas, \(Z\) est incalculable.

En grand canonique, \(N\) fluctue (seul \(\langle N\rangle\) est fixé via \(\mu\)). La contrainte disparaît, chaque \(N_n\) est libre, et la grande fonction de partition se factorise **état par état** :

\[ \Xi=\prod_n\xi_n,\qquad \xi_n=\sum_{N_n}e^{-\beta N_n(\varepsilon_n-\mu)} \]

**Ce qui rapporte en plus** : ce n'est pas une approximation. À la limite thermodynamique les deux ensembles donnent les mêmes moyennes ; on relâche la contrainte uniquement parce que le calcul devient faisable.

## Q23. Distributions de Fermi-Dirac et de Bose-Einstein

\[ \langle N_n\rangle^F=\frac{1}{e^{\beta(\varepsilon_n-\mu)}+1}\qquad\qquad \langle N_n\rangle^B=\frac{1}{e^{\beta(\varepsilon_n-\mu)}-1} \]

Un seul signe les sépare, et il vient de la somme sur \(N_n\) : pour les fermions, deux termes, \(\xi_n=1+e^{-\beta(\varepsilon_n-\mu)}\) ; pour les bosons, une série géométrique, \(\xi_n=1/(1-e^{-\beta(\varepsilon_n-\mu)})\). Puis \(\langle N_n\rangle=\frac1\beta\partial_\mu\ln\xi_n\).

**Allure.** Fermi-Dirac : décroissante entre 0 et 1, valant \(1/2\) en \(\varepsilon_n=\mu\) ; à \(T\to0\), marche d'escalier (états sous \(\mu=E_F\) pleins, au-dessus vides), qui s'adoucit sur une largeur \(\sim k_BT\) quand \(T\) augmente. Bose-Einstein : divergente quand \(\varepsilon_n\to\mu^+\), décroissante ensuite, non bornée.

**Ce qui rapporte en plus**
- **Contrainte sur \(\mu\)** : bosons, \(\mu<\varepsilon_0\) (sinon la série diverge) ; fermions, aucune contrainte.
- **Condensat de Bose-Einstein** : à \(N\) fixé, quand \(T\) baisse, \(\mu\) remonte vers \(\varepsilon_0\) ; au contact, \(\langle N_0\rangle\) diverge et une **fraction macroscopique** des particules s'accumule dans le seul état fondamental. Observé en 1995 sur des gaz d'atomes froids ; même mécanisme que la superfluidité de l'hélium 4.

## Q24. Quelle est la limite classique de la statistique quantique ?
*TD5 III*

**La condition** : nombres d'occupation très petits devant 1 pour tous les états, \(\langle n_X\rangle\ll1\iff e^{\beta(\varepsilon_X-\mu)}\gg1\). Le niveau le plus bas est le plus contraignant ; en le prenant comme origine des énergies :

\[ e^{-\beta\mu}\gg1\iff T\ll\frac{|\mu|}{k_B}\quad(\mu<0) \]

**Le résultat** : le \(\pm1\) devient négligeable, et \(\langle n_X\rangle^F\simeq\langle n_X\rangle^B\simeq e^{-\beta(\varepsilon_X-\mu)}\). C'est la **statistique de Maxwell-Boltzmann**, le facteur de Boltzmann classique.

**Pourquoi c'est logique** : si les états sont presque tous vides, la probabilité que deux particules visent le même état est négligeable. Or c'est exactement là que fermions et bosons diffèrent. Pauli ne mord plus, la tendance des bosons à s'agglutiner non plus : la nature quantique devient invisible.

**Ce qui rapporte en plus**
- Formulation équivalente : \(n\lambda^3\ll1\), avec \(\lambda=h/\sqrt{2\pi mk_BT}\) la longueur d'onde thermique. Gaz dilué et chaud, paquets d'onde qui ne se recouvrent pas.
- On retrouve le gaz parfait : \(\ln\xi_X\simeq\langle n_X\rangle\) pour les deux statistiques, donc \(pV/k_BT=\sum_X\langle n_X\rangle=N\).

## Q25. Fluctuations du nombre de particules : fermions, bosons, classique
*TD5 III.6*

Avec \((\Delta N)^2=\frac1\beta\partial N/\partial\mu\) et \(\partial\langle n\rangle/\partial\mu=\beta\langle n\rangle(1\mp\langle n\rangle)\) :

\[ \text{fermions : } (\Delta N)^2=N-\sum_X\langle n_X\rangle^2<N\qquad \text{bosons : } (\Delta N)^2=N+\sum_X\langle n_X\rangle^2>N\qquad \text{MB : } (\Delta N)^2=N \]

**Interprétation.** Le cas classique est le bruit de Poisson : des particules indépendantes qui se placent au hasard. Les cas quantiques s'en écartent en sens opposés, à cause de la corrélation imposée par la statistique, sans aucune interaction :
- **Fermions** : Pauli interdit deux particules au même endroit ; l'occupation est plus régulière que le hasard, les fluctuations sont *réduites* (antibunching).
- **Bosons** : la présence d'une particule dans un état en favorise l'occupation par d'autres ; les fluctuations sont *amplifiées* (bunching), même mécanisme que l'émission stimulée du laser.
- **Classique** : états presque vides, corrélations invisibles, on retrouve Poisson.

**Ce qui rapporte en plus** : le **facteur de Fano** \(F=(\Delta N)^2/N\) : \(F<1\) fermions (sub-poissonien), \(F=1\) classique, \(F>1\) bosons (super-poissonien). Quantité mesurable, qui identifie expérimentalement la statistique d'un faisceau.

# Bloc F : méthodes

## Q26. L'approximation de champ moyen : principe, ce qu'on perd
*TD4 IV.3*

**Le principe** : quand chaque particule interagit avec ses voisines, on remplace les voisines fluctuantes par leur **valeur moyenne**. Chaque particule voit un *champ effectif* uniforme. Le problème à \(N\) corps couplés devient \(N\) problèmes à un corps, soluble. Le prix : une condition d'**auto-cohérence**, la moyenne injectée doit être celle qu'on obtient en sortie. Pour des spins sur réseau cubique (6 voisins) :

\[ m=\tanh(6\beta Jm) \]

**Discussion** : \(m=0\) est toujours solution. Des solutions \(m\ne0\) apparaissent dès que la pente à l'origine du membre de droite dépasse 1, soit \(6\beta J>1\), c'est-à-dire \(T<T_c=6J/k_B\). En dessous, aimantation spontanée sans champ : une transition de phase.

**Ce qu'on perd** : les *corrélations* et *fluctuations locales*, effacées par la moyenne. Le champ moyen surestime l'ordre (\(T_c\) trop élevée, mauvais exposants critiques), et peut prédire une transition là où il n'y en a pas (chaîne 1D). Il est d'autant meilleur que le nombre de voisins est grand. **Ce qu'on gagne** : un problème soluble, et l'essentiel est capturé (existence de la transition, rôle de \(T_c\), brisure spontanée de symétrie).

## Q27. Pourquoi l'énergie libre est-elle minimale par rapport à une variable interne ?
*TD4 IV.4*

Soit \(\lambda\) une variable interne (aimantation, fraction de phase, paramètre d'ordre) et \(\Omega(\lambda)\) les micro-états tels que \(\lambda(X)=\lambda\). Avec l'énergie libre *contrainte* \(F_\beta(\lambda)=-k_BT\ln Z_\beta(\lambda)\), \(Z_\beta(\lambda)=\sum_{X\in\Omega(\lambda)}e^{-\beta H(X)}\) :

\[ P_\beta(\lambda)=\frac{Z_\beta(\lambda)}{Z_\beta}=\exp\big[\beta\big(F_\beta-F_\beta(\lambda)\big)\big] \]

La valeur la plus probable de \(\lambda\) **maximise \(P_\beta\)**, donc **minimise \(F_\beta(\lambda)\)**.

**Ce qui rapporte en plus** : \(P\) dépend de \(F(\lambda)\) *exponentiellement*, et \(F\propto N\). Un écart \(\delta f\) par particule donne un facteur \(e^{-\beta N\delta f}\) : pour \(N\sim10^{23}\), la distribution est un pic d'une finesse inimaginable. \(\lambda_{\text{eq}}\) est donc la *seule* valeur observable, et \(\langle\lambda\rangle\simeq\lambda_{\text{eq}}\). En grand canonique, même raisonnement : \(P(\lambda)=\exp[\beta(J-J(\lambda))]\), l'équilibre minimise le grand potentiel.

## Q28. Le théorème d'équipartition de l'énergie

Dans la limite classique, **chaque degré de liberté quadratique dans l'énergie contribue \(\tfrac12k_BT\)** à l'énergie moyenne. Gaz monoatomique, 3 translations : \(E=\tfrac32Nk_BT\). Oscillateur 1D, un terme en \(p^2\) et un en \(x^2\) : \(k_BT\). Diatomique rigide, 3 translations + 2 rotations : \(\tfrac52Nk_BT\).

:::box
**Pièges**

L'équipartition est **classique**, valable seulement quand \(k_BT\) est grand devant l'écart entre niveaux. À basse température les degrés de liberté se « gèlent » un par un (vibrations, puis rotations). C'est ce que montre l'oscillateur quantique du TD3 : \(U\to Nk_BT\) seulement quand \(k_BT\gg E_0\).
:::

# Interprétations types : les phrases à ressortir

Toutes les questions d'interprétation du cours se ramènent à un petit nombre de raisonnements. Les voici sous la forme où il faut les écrire.

## 1. Limite \(T\to0\)

\(\beta\Delta E\to\infty\) : toutes les particules tombent dans le **niveau fondamental**. Un seul micro-état accessible, donc \(S\to k_B\ln g_0\), qui vaut 0 si \(g_0=1\) : c'est le **troisième principe**. L'énergie tend vers \(NE_0\), la capacité calorifique vers 0 (l'écart \(\Delta E\) est infranchissable).

## 2. Limite \(T\to\infty\), et le point où l'on se trompe

\(\beta\Delta E\to0\) : les écarts d'énergie deviennent négligeables devant l'agitation, **tous les niveaux deviennent équiprobables**, l'énergie tend vers la moyenne arithmétique des niveaux. Pour l'entropie, deux cas radicalement différents :
- **Spectre borné** (\(g\) niveaux) : \(S\) *sature* à \(Nk_B\ln g\). Les configurations disponibles sont épuisées, il n'y a plus rien à occuper.
- **Spectre non borné** (oscillateur) : \(S\) **croît sans limite**, comme \(Nk_B\ln(k_BT/E_0)\) ; le nombre de niveaux accessibles, \(\sim k_BT/E_0\), augmente indéfiniment.

:::box
**Pièges**

**Ne dis jamais « l'entropie sature » sans avoir regardé si le spectre est borné.** La saturation n'est pas une propriété de la température, c'est une propriété du *nombre de niveaux disponibles*. Piège classique entre l'exercice à deux niveaux (saturation à \(Nk_B\ln2\)) et l'oscillateur du TD3 (pas de saturation).
:::

## 3. Entropie non nulle à champ nul : la dégénérescence

[EXAMEN] *Question posée telle quelle en 2025 : « pourquoi, quand \(h=0\), toutes les particules sont à l'énergie \(E_0\) et pourtant \(S=k_BN\ln(2n+1)\neq0\) ? »*

Parce que **plusieurs états distincts partagent la même énergie**. À \(h=0\) les \(2n+1\) états d'aimantation différente sont **dégénérés** : même énergie \(E_0\), mais bien \(2n+1\) états différents, que la particule occupe avec la même probabilité. L'énergie ne distingue plus rien, l'information sur l'aimantation est entièrement perdue : \(S=k_B\ln(2n+1)^N=k_BN\ln(2n+1)\). L'entropie compte des *états*, pas des *niveaux d'énergie*.

Ce phénomène s'appelle **dégénérescence**, et l'entropie qui en résulte **entropie résiduelle** (ou de configuration) : elle subsiste à énergie fixée, et même à température nulle, quand le fondamental est dégénéré. Exemples : des spins libres ; la glace (entropie résiduelle de Pauling).

:::box
**Pièges**

C'est la seule exception au « \(S\to0\) quand \(T\to0\) » : le troisième principe donne \(S\to k_B\ln g_0\), nul seulement si le fondamental est *non dégénéré*. Ne récite pas « \(S\to0\) » sans vérifier \(g_0\).
:::

## 4. Effet d'un champ sur l'entropie

Un champ **lève la dégénérescence** : il sépare des niveaux confondus et rend un état plus favorable. La loi se concentre, donc **l'entropie diminue** : le champ ordonne le système. Au second ordre (TD3 III.1) :

\[ S\simeq Nk_B\ln 2-\frac{Nk_B}{2}\left(\frac{\alpha h}{k_BT}\right)^2 \]

Décroissance **quadratique** : pas d'effet au premier ordre, car renverser le champ ne change rien au désordre.

**Application : la désaimantation adiabatique.** On aimante à \(T\) fixée (l'entropie des spins chute, la chaleur part dans le thermostat), puis on isole et on coupe le champ : l'entropie des spins doit remonter, et ne peut le faire qu'en prenant de l'énergie au réseau, qui se refroidit.

## 5. Effet d'un champ sur l'énergie

\(E(h)\) est **paire** en \(h\) (renverser le champ échange les rôles des états et laisse l'énergie inchangée), donc le développement commence à l'ordre 2 : \(E\simeq N[E_0-\alpha^2h^2/k_BT]\). L'énergie **diminue** quand \(|h|\) augmente : le système peuple préférentiellement les états favorisés. La sensibilité \(\propto1/T\) : l'effet d'un champ est d'autant plus fort que la température est basse, car l'agitation concurrence l'ordre imposé. C'est la **loi de Curie**.

## 6. « Peut-on opérer le système par un champ ? »

[EXAMEN] *Question 5 du sujet 2025, après le calcul de \(\langle m\rangle/\sigma_m\).*

Pour l'aimantation totale, \(\langle M\rangle/\sigma_M\propto\sqrt N\) : les fluctuations relatives sont en \(1/\sqrt N\), **négligeables** pour un système macroscopique. La réponse au champ est **déterministe et reproductible** : à \(h\) donné correspond une aimantation bien définie. On peut piloter le système, lire son état, l'utiliser comme mémoire ou capteur. Pour un petit système (\(N\) faible), le bruit redevient comparable au signal : c'est la limite physique de la miniaturisation des mémoires magnétiques.

:::box
[A] **Pièges : une ambiguïté de l'énoncé 2025**

La formule de variance donnée par le sujet est celle de l'aimantation d'**une** particule : pour elle, \(\langle m\rangle/\sigma_m\) reste d'ordre 1. Le facteur \(\sqrt N\) concerne l'aimantation **totale** \(M=\sum_k m_k\). La question 5 suggère que c'est le \(\sqrt N\) qui est attendu. Écris dans ta copie quelle convention tu prends.
:::

## 7. « Pourquoi le champ moyen redonne-t-il le même résultat ? »

[EXAMEN] *Question 8 du sujet 2025.*

Parce que les particules sont **sans interaction** : chacune ne voit que le champ extérieur, jamais ses voisines. Remplacer les aimantations individuelles par leur moyenne ne supprime aucune information, il n'y avait pas de corrélation à détruire. Le champ moyen, approximation en général, est ici **exact** : il consiste à négliger les fluctuations des voisins, et sans couplage aux voisins il n'y a rien à négliger.

## 8. Deux populations distinctes (A et B)

[EXAMEN] *Sujet 2017 et rattrapage.*

\(Z=z_A^{N_A}z_B^{N_B}\), donc \(F=F_A+F_B\), \(E=E_A+E_B\), \(S=S_A+S_B\) : **deux sous-systèmes indépendants**, chacun calculé comme s'il était seul face au thermostat. **Le seul lien entre A et B est la température commune.**

**Ce que le mélange apporte** : deux températures caractéristiques \(\theta_A=\Delta_A/k_B\) et \(\theta_B=\Delta_B/k_B\). Si \(\Delta_A\ll\Delta_B\), l'entropie monte en **deux marches** (palier intermédiaire à \(N_Ak_B\ln2\)) et la capacité calorifique présente **deux pics de Schottky**. Mesurer \(C(T)\) permet de détecter qu'il y a deux types de particules et de mesurer leurs écarts d'énergie.

:::box
[A] **À retenir : les quatre réflexes pour tout exercice canonique**

1. **Lire les adjectifs de l'énoncé** : *indépendantes* (\(Z\) factorise), *discernables* (pas de \(1/N!\)), *thermostat* (canonique).
2. **Écrire \(z\) pour une particule**, puis \(Z=z^N\), puis \(\ln Z=N\ln z\). Ne jamais calculer \(Z\) directement.
3. **Tout dériver** : \(F=-k_BT\ln Z\), \(E=\partial(\beta F)/\partial\beta\), \(S=-\partial F/\partial T\). Vérifier par \(S=(E-F)/T\).
4. **Prendre les deux limites** \(T\to0\) et \(T\to\infty\) et vérifier qu'elles sont physiquement sensées. C'est gratuit, toujours demandé, et ça rattrape une erreur de calcul.
:::

*QCM de vérification ajouté par Claude, tiré uniquement de ce document. Une ou plusieurs bonnes réponses par question. Vise les interprétations : c'est ce que l'examen demande.*

:::qcm Vérification — questions de cours & interprétations
## Bloc A et B : ensembles et grandeurs
1. Un système canonique est un système…
a) fermé, indéformable, en contact avec un thermostat
b) isolé
c) qui échange de la matière avec un réservoir
d) dont \(T\), \(V\) et \(N\) sont fixés
= a,d · Fermé seul ne suffit pas : il faut aussi \(V\) fixé et un thermostat qui impose \(T\).
2. La définition statistique de la température est…
a) \(1/T=(\partial S/\partial E)_{V,N}\)
b) \(T=\langle E\rangle/k_B\)
c) une mesure de la croissance du nombre de micro-états avec l'énergie
d) une énergie
= a,c · \(k_BT\) est une énergie, \(T\) est une variable intensive conjuguée de \(S\).
3. Deux systèmes en contact thermique atteignent l'équilibre quand…
a) leurs énergies sont égales
b) \(\partial S_1/\partial E_1=\partial S_2/\partial E_2\)
c) leurs entropies sont égales
d) \(T_1=T_2\)
= b,d · L'équilibre maximise \(S_1+S_2\), ce qui égalise les dérivées, donc les températures.
4. Tu calcules \(-k_B(p\ln p+q\ln q)\) avec les probabilités d'une seule particule à deux niveaux. Pour l'entropie du système de \(N\) particules indépendantes…
a) c'est déjà \(S\)
b) il faut multiplier par \(N\)
c) il faut diviser par \(N\)
d) il faut ajouter \(k_B\ln N\)
= b · Avec les probabilités d'une particule on obtient \(s\) ; \(S=Ns\).
5. Le grand potentiel…
a) vaut \(J=-k_BT\ln\Xi=F-\mu N\)
b) est minimal à l'équilibre à \(T\), \(\mu\), \(V\) fixés
c) vaut \(-pV\) pour un système homogène
d) est intensif
= a,b,c · C'est une grandeur extensive.
## Bloc C : fluctuations
6. Le théorème de fluctuation-dissipation relie…
a) les fluctuations spontanées à l'équilibre et la réponse à une perturbation
b) la variance de l'énergie et la capacité calorifique
c) l'entropie et l'énergie libre
d) la variance de l'aimantation et la susceptibilité magnétique
= a,b,d · \(\langle H^2\rangle-\langle H\rangle^2=k_BC_vT^2\) et \(\partial\langle m\rangle/\partial h=\beta\,\mathrm{Var}(m)\).
7. Pour une mole de gaz parfait à 300 K, \(\sigma_E/E\) vaut environ…
a) \(10^{-1}\)
b) \(10^{-6}\)
c) \(10^{-12}\)
d) \(10^{-23}\)
= c · \(\sqrt{2/3N}\) avec \(N=6\cdot10^{23}\).
8. Pourquoi peut-on piloter un système macroscopique par un champ ?
a) parce que \(\langle M\rangle/\sigma_M\propto\sqrt N\) est énorme
b) parce que les fluctuations relatives sont en \(1/\sqrt N\)
c) parce que l'aimantation ne fluctue pas du tout
d) parce que la réponse est reproductible
= a,b,d · Les fluctuations existent, mais elles sont relativement négligeables.
9. L'anomalie de Schottky…
a) est un pic de \(C(T)\) vers \(k_BT\sim\Delta E\)
b) existe pour l'oscillateur harmonique
c) est la signature d'un spectre borné
d) donne deux pics s'il y a deux populations d'écarts différents
= a,c,d · L'oscillateur, spectre non borné, n'en a pas.
## Bloc D : probabilités et diffusion
10. Le TCL exige…
a) des variables indépendantes
b) une variance finie
c) des variables gaussiennes
d) une même loi pour toutes les variables
= a,b,d · La loi de départ est quelconque : c'est tout l'intérêt.
11. Pour la loi de Cauchy…
a) la moyenne empirique converge
b) la variance est infinie
c) c'est une loi stable d'indice \(\alpha=1\)
d) la somme de \(N\) tirages s'étale comme \(N\)
= b,c,d · La moyenne empirique reste une Cauchy de même largeur.
12. La fonction de Green de la diffusion…
a) est la réponse à un Dirac en espace et en temps
b) permet d'obtenir toute solution par convolution
c) est la densité de position d'une particule partie de l'origine
d) a une variance qui croît comme \(t^2\)
= a,b,c · La variance croît comme \(\chi^2t\).
13. L'étalement d'une marche aléatoire est en \(\sqrt t\) parce que…
a) les déplacements s'additionnent
b) les variances s'additionnent
c) les termes croisés \(\langle r_nr_m\rangle\) sont nuls
d) les pas sont tous identiques
= b,c · Pas indépendants et centrés : ce sont les variances qui s'ajoutent.
## Bloc E : quantique
14. On utilise le grand canonique en statistique quantique parce que…
a) les particules quantiques ne sont jamais à \(N\) fixé
b) en canonique la contrainte \(\sum N_n=N\) couple les occupations
c) \(\Xi\) se factorise état par état
d) c'est plus précis que le canonique
= b,c · Raison technique ; à la limite thermodynamique les deux donnent les mêmes moyennes.
15. Pour des bosons…
a) \(\mu<\varepsilon_0\)
b) \(\langle N_n\rangle\le1\)
c) les fluctuations sont super-poissoniennes
d) quand \(\mu\to\varepsilon_0^-\), une fraction macroscopique occupe le fondamental
= a,c,d · C'est pour les fermions que \(\langle N_n\rangle\le1\).
16. La limite classique est atteinte quand…
a) \(\langle n_X\rangle\ll1\) pour tous les états
b) \(e^{-\beta\mu}\gg1\)
c) \(n\lambda^3\ll1\)
d) le gaz est ultra-froid
= a,b,c · Gaz dilué et chaud ; les gaz ultra-froids sont justement quantiques.
## Interprétations
17. À \(h=0\), \(S=k_BN\ln(2n+1)\neq0\) alors que toutes les particules ont l'énergie \(E_0\). Pourquoi ?
a) les \(2n+1\) états sont dégénérés
b) l'entropie compte des états, pas des niveaux d'énergie
c) c'est une erreur de calcul
d) c'est une entropie résiduelle
= a,b,d · Plusieurs états distincts partagent la même énergie.
18. À haute température, l'entropie de l'oscillateur harmonique…
a) sature à \(Nk_B\ln2\)
b) croît comme \(Nk_B\ln(k_BT/E_0)\)
c) sature parce que toutes les configurations sont accessibles
d) ne sature pas, car le spectre est non borné
= b,d · La saturation n'existe que pour un spectre borné.
19. Un champ appliqué à des spins indépendants…
a) diminue l'entropie, quadratiquement en \(h\)
b) diminue l'énergie, quadratiquement en \(h\) à faible champ
c) a un effet d'autant plus fort que \(T\) est basse
d) augmente l'entropie
= a,b,c · Le champ ordonne ; l'effet est en \((h/T)^2\).
20. Dans l'exercice à deux populations A et B…
a) \(F=F_A+F_B\)
b) A et B échangent directement de l'énergie
c) l'entropie peut monter en deux marches
d) le seul lien entre A et B est la température commune
= a,c,d · Ils n'interagissent pas : ils ne communiquent que par le thermostat.
:::
