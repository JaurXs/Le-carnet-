# Physique statistique — le cours complet
*Un seul fil, neuf étapes, tout le vocabulaire défini en chemin*
Reconstruction destinée à être suffisante par elle-même pour les TD n°1 à n°5 · Construit à partir du poly de Ph. Dufourcq (2023) et des énoncés de TD · École Centrale Casablanca

:::box
**Ce document vise l'autonomie.** Il est écrit pour qu'on puisse le lire sans avoir le poly à côté : chaque terme technique est défini *à l'endroit où il apparaît*, dans un bloc « Définition », et non renvoyé à un glossaire. Les définitions sont celles de la thermodynamique et des probabilités standard ; quand le poly emploie un mot sans le définir, je le définis et je le signale.

**Organisation.** Le document se lit dans l'ordre, comme un cours, en **neuf étapes** numérotées : chaque étape répond à un manque laissé par la précédente. Pour savoir en permanence où tu es :
- chaque étape s'ouvre par un cadre **Repères** (d'où l'on vient, la question traitée, ce qu'on en ressort, les TD concernés) ;
- chaque étape se ferme par un bandeau **« Ce qui manque maintenant »**, qui amène la suivante ;
- le bandeau en haut de page rappelle l'étape en cours, et la carte de la page suivante montre l'enchaînement complet.

**Marques d'origine**, dans le titre de chaque bloc : [P] **Source** (repris du poly ou d'un énoncé, page indiquée) ; [E] **Explication développée** (un point que la source énonce sans le détailler, ou un terme qu'elle emploie sans le définir) ; [A] **Ajout** (mon analyse, un rapprochement, un ordre de grandeur que j'ai calculé, une remarque critique — à vérifier avec ton enseignant avant de l'utiliser en copie).

**Ce que ce document ne contient pas :** les calculs finaux des exercices. Il rassemble les connaissances, pas les corrigés.
:::

## La carte du cours

1. **Renoncer à la trajectoire** — décrire par des probabilités · *TD1*
   *on sait décrire une variable, mais la physique additionne des pas, des mesures, des énergies*
2. **Additionner** — fonction caractéristique et théorème central limite · *TD1*
   *on compte des pas, pas des secondes : il faut passer au temps continu*
3. **Du marcheur au nuage** — diffusion et fonction de Green · *TD2*
   *le hasard était dans le mouvement ; rien ne dit encore quel état occupe un système à température T*
4. **Les fondations** — systèmes, parois, micro-états, entropie · *transversal*
   *un système réel n'est pas isolé : il échange de l'énergie avec un thermostat*
5. **Le facteur de Boltzmann** — l'ensemble canonique et la fonction de partition · *TD2, TD3*
   *la machine est posée ; reste à savoir sommer selon la forme du spectre d'énergie*
6. **Faire tourner la machine** — trois géométries d'états, limites, développements · *TD3*
   *trois situations physiques réutilisent tout cela, et une seule idée les relie*
7. **Trois applications** — vitesses, magnétisme, énergie libre · *TD3, TD4*
   *tout cela suppose N fixé ; en quantique, les modes échangent des particules*
8. **Ouvrir le système** — grand canonique, Fermi–Dirac, Bose–Einstein · *TD5*
   *reste à ranger l'ensemble et à savoir reconnaître les cas limites*
9. **Récapitulatifs et annexes** — tableaux, fiche de calcul, check-list par TD

| Si tu révises… | lis les étapes |
|---|---|
| TD1 — mélange et marche aléatoire | 1 et 2, plus §3.1 pour le vocabulaire de la marche, plus l'annexe A |
| TD2 — diffusion et statistique de Gibbs | 3, puis 5 (et §2.4 pour l'exercice II.3), plus l'annexe B |
| TD3 — champ, oscillateur, continuum | 5 et 6, plus §7.2 pour le champ |
| TD4 — raie, fluctuations, magnétisme | §1.5 et §7.1 ; §5.4 ; §7.2 et §7.3 ; annexe B |
| TD5 — fermions et bosons | 8, en ayant relu 4 et 5 |

:::box
[A] **Les deux moitiés du cours, à ne pas confondre**

Le mot « probabilité » recouvre, dans ce cours, deux situations qui n'ont pas le même objet. Il faut les séparer dès maintenant, sous peine de chercher une fonction de partition dans un exercice de marche aléatoire.
- **Une particule, beaucoup d'instants** (étapes 1 à 3, TD1 et TD2). \(R_n\) est la position d'*un* marcheur, \(P(x,t)\) la densité de probabilité de *cette* particule. Le hasard porte sur la succession des pas, donc sur le temps. L'objet est une **trajectoire**.
- **Beaucoup de degrés de liberté, un instant** (étapes 4 à 8, TD2 à TD5). Une configuration est la description complète du système à un instant donné : \(6N\) coordonnées pour \(N\) atomes, ou \(N\) valeurs de spin. Le hasard porte sur l'ensemble des degrés de liberté. L'objet est une **configuration**.

**Ce qui relie les deux** tient en une ligne du poly (§4.3, p. 33) : en multipliant \(P\) par le nombre \(N\) de particules, on obtient la concentration \(\rho\). La même courbe se lit donc soit comme « où une particule a des chances d'être », soit comme « quelle proportion des \(N\) particules s'y trouve ». Ce passage n'est légitime que parce que les particules sont **indépendantes** : chacune fait sa marche sans voir les autres. C'est exactement l'hypothèse qui, à l'étape 5.5, autorise \(Z = z^N\). Dès qu'il y a interaction (le modèle du TD4), cette identification tombe.
:::

## 1. Renoncer à la trajectoire : décrire par des probabilités

:::box
**Repères**

**D'où l'on vient.** De la mécanique : un système, des équations, une trajectoire.
**La question de cette étape.** On ne peut pas suivre \(10^{23}\) trajectoires. Que met-on à la place, et avec quel langage ?
**Ce qu'on en ressort.** Tout le vocabulaire des variables aléatoires : moyennes, variances, densités, Dirac, gaussienne, lois à plusieurs variables.
**TD concernés.** TD1 (exercices 1, 2, 3), TD4 (exercice IV.1).
:::

### 1.1 Le vocabulaire de base

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Une variable aléatoire = des valeurs possibles + leurs probabilités (la loi).
- \(\langle X+Y\rangle=\langle X\rangle+\langle Y\rangle\) toujours ; la variance ne s'additionne que si les variables sont indépendantes.
- Pour \(n\) variables i.i.d. : \(\langle S_n\rangle=nm\), \(\sigma(S_n)=\sigma\sqrt{n}\). La dispersion relative décroît en \(1/\sqrt{n}\) : c'est le fil de tout le cours.
- **Comment l'interpréter :** un résultat en \(1/\sqrt N\) veut dire : pour \(10^{23}\) particules, la grandeur macroscopique est parfaitement définie même si chaque particule est imprévisible.
:::

:::box
[E] **Définition — Variable aléatoire, loi, réalisation**

Une **variable aléatoire** \(X\) est une grandeur dont on ne connaît pas la valeur, mais dont on connaît les valeurs possibles et leurs probabilités. Une **réalisation** est une valeur effectivement observée ; la **loi** de \(X\) est la donnée de toutes les valeurs possibles avec leurs probabilités. Une variable est **discrète** si ses valeurs possibles forment une liste (\(\pm 1\), les entiers), **continue** si elles forment un intervalle.
:::

:::box
[E] **Définition — Espérance, moment, variance, écart type**

L'**espérance** \(\langle X\rangle\) (ou moyenne) est la valeur moyenne de \(X\), pondérée par les probabilités. Le **moment d'ordre** \(k\) est \(\langle X^k\rangle\). La **variance** \(\mathrm{Var}(X) = \langle X^2\rangle - \langle X\rangle^2\) mesure la dispersion autour de la moyenne ; l'**écart type** \(\sigma = \sqrt{\mathrm{Var}\,X}\) a la même dimension que \(X\) et s'interprète comme « l'écart typique à la moyenne ».
:::

:::box
[E] **Définition — Indépendance, covariance, i.i.d.**

Deux variables sont **indépendantes** si connaître l'une n'apporte aucune information sur l'autre ; formellement, la probabilité de les observer ensemble est le produit des probabilités. La **covariance** \(\langle XY\rangle - \langle X\rangle\langle Y\rangle\) mesure leur liaison : elle est nulle si elles sont indépendantes (la réciproque est fausse en général). L'abréviation **i.i.d.** signifie « indépendantes et identiquement distribuées » : des variables indépendantes qui suivent toutes la même loi — typiquement, les pas successifs d'un marcheur.
:::

:::box
[P] **Règles de calcul (poly §2.2.2, p. 17–18)**

Pour une variable discrète de loi \(p_X(x)\) : \(\langle X\rangle = \sum_x x\,p_X(x)\), \(\langle g(X)\rangle = \sum_x g(x)\,p_X(x)\).
- \(\langle X+Y\rangle = \langle X\rangle + \langle Y\rangle\) et \(\langle aX\rangle = a\langle X\rangle\) : *toujours* vrai, sans aucune hypothèse ;
- \(\langle XY\rangle = \langle X\rangle\langle Y\rangle\) : *seulement* si \(X\) et \(Y\) sont indépendantes ;
- \(\mathrm{Var}(a+X) = \mathrm{Var}(X)\) et \(\mathrm{Var}(aX) = a^2\,\mathrm{Var}(X)\) ;
- \(\mathrm{Var}(X+Y) = \mathrm{Var}(X) + \mathrm{Var}(Y) + 2\big(\langle XY\rangle - \langle X\rangle\langle Y\rangle\big)\).

Pour \(n\) variables i.i.d. de moyenne \(m\) et de variance \(\sigma^2\), la somme \(S_n\) vérifie
\[ \langle S_n\rangle = n\,m, \qquad \mathrm{Var}(S_n) = n\,\sigma^2, \qquad \sigma(S_n) = \sigma\sqrt{n}. \]
:::

:::box
[E] **Pourquoi ce dernier résultat porte tout le cours**

La moyenne d'une somme s'additionne sans hypothèse ; la variance ne s'additionne que si la covariance est nulle, ce que garantit l'indépendance. La somme croît donc comme \(n\) et sa dispersion seulement comme \(\sqrt{n}\) : la dispersion *relative* décroît en \(1/\sqrt{n}\). C'est pour cette raison qu'un système de \(10^{23}\) particules a une énergie, une pression, une aimantation parfaitement définies alors que chaque particule est imprévisible. Ce \(1/\sqrt{N}\) réapparaîtra à l'étape 5.4 (fluctuations d'énergie) et à l'étape 7.3 (fluctuations d'une variable interne) : c'est le fil numérique du cours.
:::

:::box
[A] **Lecture d'ingénieur**

Des erreurs *aléatoires* indépendantes s'accumulent en \(\sqrt{n}\) (tolérances empilées, bruit de mesure), des erreurs *systématiques* en \(n\). Moyenner \(n\) mesures divise l'incertitude aléatoire par \(\sqrt{n}\) et ne change rien au biais.
:::

[[sim:psqrtn]]

### 1.2 Densité de probabilité

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Pour une variable continue, on ne parle que de la probabilité d'un intervalle : \(\Pr(X\in A)=\int_A\rho_X\).
- Une densité peut dépasser 1, une probabilité jamais. \(\rho_X\) a l'inverse de la dimension de \(x\).
- **Comment l'interpréter :** une densité se lit toujours « par unité de \(x\) » ; ce qui a un sens physique, c'est l'aire sur un intervalle.
:::

:::box
[E] **Définition — Densité de probabilité**

Pour une variable continue, un point isolé a une probabilité nulle : on ne peut parler que de la probabilité d'un intervalle. La **densité de probabilité** \(\rho_X\) est définie par
\[ \Pr(x < X < x+\mathrm{d}x) = \rho_X(x)\,\mathrm{d}x, \qquad \text{d'où} \qquad \Pr(X\in A) = \int_A \rho_X(x)\,\mathrm{d}x, \quad \int_{\mathbb{R}} \rho_X = 1. \]
Une *probabilité* est toujours \(\le 1\) ; une *densité* peut dépasser 1. Si \(x\) a une dimension (une longueur, une vitesse), \(\rho_X\) a l'inverse de cette dimension, puisque \(\rho_X\,\mathrm{d}x\) est sans dimension.
:::

[[sim:psdens]]

:::box
**Points de vigilance**

Une densité n'a de sens que *sous une intégrale* : ce qu'on calcule est toujours la probabilité d'un événement, et la densité n'est que ce qu'on intègre pour l'obtenir. Garder cet ordre évite la plupart des erreurs de l'étape 7.1 et de l'annexe B.
:::

### 1.3 La distribution de Dirac

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Le Dirac est défini par ce qu'il fait sous une intégrale : \(\int\delta(x-a)g(x)\,dx=g(a)\).
- Deux usages : écrire une loi discrète comme une densité \(\sum_k p_k\delta(x-x_k)\), et décrire un départ exact (incertitude nulle).
- **Comment l'interpréter :** \(\delta(X-X_0)\) = « on sait exactement où est la particule » ; c'est le point de départ de la fonction de Green.
:::

:::box
[E] **Définition — Distribution de Dirac**

\(\delta\) n'est pas une fonction mais une **distribution** : elle est définie par ce qu'elle fait à une fonction qu'on intègre contre elle,
\[ \int_{-\infty}^{+\infty} \delta(x-a)\,g(x)\,\mathrm{d}x = g(a), \]
c'est-à-dire qu'elle « prélève » la valeur en \(a\). On la visualise comme une cloche infiniment fine et infiniment haute, d'aire toujours égale à 1. En trois dimensions, \(\delta(x,y,z) = \delta(x)\delta(y)\delta(z)\).
:::

[[sim:psdirac]]

:::box
[P] **Deux usages dans ce cours (poly §4.1, p. 29 ; intro du TD2, p. 101)**

**(1) Unifier discret et continu.** Une loi qui prend les valeurs \(x_k\) avec les probabilités \(p_k\) s'écrit comme une densité, \(\rho_X(x) = \sum_k p_k\,\delta(x-x_k)\). Toutes les formules intégrales redonnent alors les formules discrètes — c'est ce qui permet d'écrire la fonction caractéristique d'une loi discrète avec la même intégrale que pour une loi continue (TD1 ex. 1.1).
**(2) Décrire un départ exact.** « La particule est posée exactement en \(X_0\) à l'instant \(t_0\) » se traduit par une densité initiale \(\delta(X-X_0)\) : une incertitude nulle. C'est cet usage qui donnera la fonction de Green à l'étape 3.
:::

:::box
[A] **L'analogie mécanique**

C'est exactement la charge ponctuelle \(F\,\delta(x-a)\) appliquée sur une poutre, par opposition à une charge répartie. Une densité continue, c'est du sable étalé ; une loi discrète, ce sont des billes posées en quelques points. Le Dirac permet de décrire les billes avec le langage du sable.
:::

### 1.4 La gaussienne

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Gaussienne \(\mathcal N(m,\sigma^2)\) : 68 % dans \(\pm\sigma\), 95 % dans \(\pm2\sigma\), 99,7 % dans \(\pm3\sigma\).
- Réflexe : toute densité \(C\,e^{-(\alpha x^2+\beta x)}\) est gaussienne ; on complète le carré : \(\sigma^2=1/(2\alpha)\), \(m=-\beta/(2\alpha)\). Inutile de calculer \(C\).
- **Comment l'interpréter :** si on trouve une exponentielle de polynôme de degré 2, on peut dire tout de suite « c'est gaussien », et en déduire moyenne et dispersion.
:::

:::box
[E] **Définition — Loi gaussienne (ou normale)**

\[ p(x) = \frac{1}{\sqrt{2\pi\sigma^2}}\exp\!\Big(-\frac{(x-m)^2}{2\sigma^2}\Big), \qquad \langle X\rangle = m, \quad \mathrm{Var}\,X = \sigma^2. \]
Elle est **centrée** si \(m=0\), **réduite** si \(\sigma = 1\). On note \(\mathcal{N}(m,\sigma^2)\).
:::

:::box
[P] **Ordres de grandeur (poly §2.2.5, p. 19)**

\(\Pr(|X-m| < \sigma) \approx 0{,}68\) ; \(2\sigma \to 0{,}95\) ; \(3\sigma \to 0{,}997\) ; \(4\sigma \to 0{,}99994\).
:::

[[sim:pssigma]]

:::box
[E] **Savoir la reconnaître sans calculer — réflexe utilisé trois fois dans les TD**

Toute densité de la forme \(C\exp\big[-(\alpha x^2 + \beta x + \gamma)\big]\) avec \(\alpha > 0\) est une gaussienne. On lit \(m\) et \(\sigma^2\) en **complétant le carré** :
\[ \alpha x^2 + \beta x = \alpha\Big(x + \frac{\beta}{2\alpha}\Big)^2 - \frac{\beta^2}{4\alpha}, \qquad \text{puis} \qquad \alpha = \frac{1}{2\sigma^2}, \quad m = -\frac{\beta}{2\alpha}. \]
Il est inutile de calculer \(C\) : la normalisation l'impose. S'il n'y a pas de terme linéaire (\(\beta = 0\)), la gaussienne est centrée. Ce réflexe sert au TD1 ex. 3, à la fonction de Green (étape 3.4) et à la distribution des vitesses (étape 7.1).
:::

[[sim:gauss]]

### 1.5 Lois à plusieurs variables

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Marginaliser = intégrer sur les autres variables.
- Densité produit + domaine en pavé ⇒ l'intégrale se sépare. Sur une boule, ça ne se sépare plus.
- Changement de variable : \(\rho_U(u)=\rho_X(g^{-1}(u))\,|dg^{-1}/du|\). Une transformation affine garde une gaussienne gaussienne.
- **Comment l'interpréter :** marginale = loi d'une variable quand on ignore les autres. Factorisation = les variables n'ont aucune influence l'une sur l'autre.
:::

:::box
[E] **Définition — Loi jointe, loi marginale, marginalisation**

La **loi jointe** de plusieurs variables est la loi du paquet \((X,Y,Z)\) pris ensemble ; sa densité \(\rho(x,y,z)\) donne la probabilité d'être simultanément dans une petite cellule autour de \((x,y,z)\). La **loi marginale** d'une seule des variables s'obtient en **marginalisant**, c'est-à-dire en intégrant sur toutes les autres :
\[ \rho_Z(z) = \iint \rho(x,y,z)\,\mathrm{d}x\,\mathrm{d}y. \]
:::

:::box
[E] **Factorisation et indépendance — avec la condition qu'on oublie**

Si \(\rho(x,y,z) = \rho_1(x)\rho_2(y)\rho_3(z)\) avec chaque facteur normalisé, les trois variables sont indépendantes. Comme l'exponentielle d'une *somme* est un *produit*, toute densité de la forme \(C\,e^{-(x^2+y^2+z^2)}\) se factorise automatiquement, et marginaliser ne demande alors aucun calcul : les facteurs intégrés valent 1.
**Mais attention** : factoriser l'exponentielle est de l'algèbre, factoriser l'*intégrale* est une hypothèse sur le domaine. La séparation \(\iiint = \int\cdot\int\cdot\int\) n'est licite que si la région est un pavé \(A\times B\times C\). Si l'événement est une boule (\(|\mathbf{v}| < v_{\max}\)), la densité reste un produit mais les variables *ne sont plus indépendantes*. L'annexe B détaille ce point.
:::

[[sim:psjoint]]

:::box
[E] **Définition — Changement de variable et jacobien**

Si \(U = g(X)\) avec \(g\) monotone dérivable, la densité de \(U\) est \(\rho_U(u) = \rho_X\big(g^{-1}(u)\big)\cdot\big|\frac{\mathrm{d}g^{-1}}{\mathrm{d}u}\big|\). Le facteur \(\big|\frac{\mathrm{d}g^{-1}}{\mathrm{d}u}\big|\) s'appelle le **jacobien** : il corrige l'étirement ou la compression de l'axe, de sorte que l'intégrale reste égale à 1. Pour une transformation **affine** \(u = \alpha x + \beta\), il vaut \(1/|\alpha|\), et une gaussienne reste gaussienne, sa moyenne et son écart type étant transportés par la même transformation.
:::

[[sim:psjacob]]

### 1.6 Probabilités conditionnelles et mélange

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Probabilités totales : \(\Pr(E)=\sum_k\Pr(E|B_k)\Pr(B_k)\). On multiplie le long des branches, on additionne les branches.
- Tout repose sur une vraie partition (pas de chevauchement, tout couvert).
- **Comment l'interpréter :** une loi de mélange = « on ne sait pas dans quel cas on est » : on fait la moyenne des cas pondérée par leur probabilité.
:::

:::box
[E] **Définition — Probabilité conditionnelle, partition**

\(\Pr(E\,|\,B)\) est la probabilité de \(E\) *sachant* que \(B\) est réalisé ; par définition \(\Pr(E\cap B) = \Pr(E\,|\,B)\,\Pr(B)\). Des événements \(B_1,\dots,B_M\) forment une **partition** s'ils sont deux à deux incompatibles et si l'un d'eux est nécessairement réalisé, de sorte que \(\sum_k \Pr(B_k) = 1\).
:::

:::box
[E] **Formule des probabilités totales (le poly utilise l'outil p. 16–17 sans l'énoncer ; TD1 ex. 2)**

Pour une partition \(B_1,\dots,B_M\) et un événement \(E\) quelconque,
\[ \Pr(E) = \sum_{k=1}^{M} \Pr(E\,|\,B_k)\,\Pr(B_k). \]
C'est un arbre à deux niveaux : on multiplie le long d'une branche, on additionne les branches favorables. Appliquée à des densités, la même idée donne une **loi de mélange** \(\sum_k c_k f_k\) : une moyenne pondérée de densités.
:::

[[sim:psarbre]]

:::box
**Points de vigilance**

La partition porte tout : si les cas se chevauchent on compte deux fois, s'ils ne couvrent pas tout les poids ne somment plus à 1. Dans un énoncé, repérer la phrase qui garantit la partition (par exemple « tous les sites sont occupés »).
:::

:::metier
- **Chaque entrée d'une simulation est une variable aléatoire.** Conductivité d'un isolant, débit d'infiltration, coefficient d'échange : en quantification d'incertitude, on ne renseigne plus une valeur mais une densité \(\rho_X\), avec sa moyenne et son écart type. C'est exactement le vocabulaire de cette étape, appliqué à des paramètres de code plutôt qu'à des positions de particules.
- **Compléter le carré, en pratique.** Quand une vraisemblance et un a priori sont gaussiens (calage bayésien d'un modèle thermique sur des mesures), le produit est une exponentielle de polynôme du second degré : on lit la moyenne et la variance a posteriori par le même geste, sans calculer de constante.
:::

> ***Ce qui manque maintenant.*** *On sait décrire une variable aléatoire. Mais en physique rien n'arrive seul : une position est une somme de pas, une énergie une somme d'énergies, une mesure une somme de contributions. Il faut donc savoir ce que devient la loi d'une **somme** — et, comme on va le voir, additionner des variables revient à convoluer des densités, ce qui est impraticable. L'étape 2 construit l'outil qui transforme cette convolution en produit.*

## 2. Additionner : fonction caractéristique et théorème central limite

:::box
**Repères**

**D'où l'on vient.** On sait décrire une variable isolée.
**La question de cette étape.** Que devient la loi d'une somme de variables indépendantes, et pourquoi la gaussienne apparaît-elle systématiquement ?
**Ce qu'on en ressort.** La fonction caractéristique, le théorème central limite avec ses hypothèses, et ce qui se passe quand elles tombent.
**TD concernés.** TD1 (exercices 1.1, 3, 4), TD2 (exercice II.3).
:::

### 2.1 Le problème : la somme est une convolution

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- La densité d'une somme de variables indépendantes est une convolution : impraticable à la main pour \(n\) termes.
- D'où l'idée : passer en Fourier, où la convolution devient un produit.
- **Comment l'interpréter :** la bosse de la somme vient du nombre de façons de partager la valeur : la valeur centrale a le plus de partages.
:::

:::box
[E] **Définition — Produit de convolution**

Si \(X\) et \(Y\) sont indépendantes de densités \(f_X\) et \(f_Y\), la densité de \(Z = X+Y\) est le **produit de convolution**
\[ f_Z(z) = \int_{-\infty}^{+\infty} f_X(x)\,f_Y(z-x)\,\mathrm{d}x \;=\; (f_X * f_Y)(z). \]
Lecture : pour obtenir la valeur \(z\), il faut que \(X\) vaille \(x\) *et* \(Y\) vaille \(z-x\) — d'où le produit, permis par l'indépendance — et on somme sur tous les partages possibles de \(z\), d'où l'intégrale.
:::

:::box
[E] **Pourquoi on cherche autre chose**

Convoluer deux densités est déjà pénible ; convoluer \(n\) fois est impraticable. Or le traitement du signal connaît la bascule qui résout ce problème : une convolution dans l'espace réel devient un simple *produit* dans l'espace de Fourier. La fonction caractéristique est exactement la transformée de Fourier d'une densité, et c'est pour cela qu'elle est l'outil central du TD1.
:::

:::box
[A] **L'image à retenir**

Deux dés : chacun est uniforme sur \(\{1,\dots,6\}\), mais leur somme a une loi en triangle, 7 étant le plus fréquent parce qu'il admet le plus de partages. La convolution fabrique cette bosse ; la convoluer encore l'arrondit. C'est déjà, visuellement, le théorème central limite.
:::

[[sim:conv]]

### 2.2 La fonction caractéristique

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- \(\varphi_X(\nu)=\langle e^{i\nu X}\rangle\) = transformée de Fourier de la densité. Seul son comportement près de \(\nu=0\) compte.
- Moments : \(\langle X\rangle=-i\varphi'(0)\), \(\langle X^2\rangle=-\varphi''(0)\).
- Indépendance : \(\varphi_{S_n}=\varphi_X^n\). Affine : \(\varphi_{aX+b}(\nu)=e^{i\nu b}\varphi_X(a\nu)\). Même \(\varphi\) ⇒ même loi.
- **Comment l'interpréter :** φ n'a pas de sens physique en soi ; on l'interprète seulement près de 0, où elle encode moyenne et variance.
:::

:::box
[E] **Définition — Fonction caractéristique (convention du poly)**

\[ \varphi_X(\nu) = \langle e^{i\nu X}\rangle = \int_{-\infty}^{+\infty} f_X(x)\,e^{i\nu x}\,\mathrm{d}x. \]
C'est la transformée de Fourier de la densité, avec la convention de signe \(+i\) choisie par le poly. La variable \(\nu\) n'a aucun sens physique : c'est une variable muette, et seul le comportement de \(\varphi\) *au voisinage de* \(\nu = 0\) contiendra de l'information utile.
:::

:::box
[P] **Propriétés (poly §2.2.6, p. 20)**

- (a) \(\varphi_X(0) = 1\) (c'est la normalisation) et \(|\varphi_X(\nu)| \le 1\) ;
- (b) **moments** : \(\langle X\rangle = -i\,\varphi'(0)\), \(\langle X^2\rangle = -\varphi''(0)\), d'où \(\mathrm{Var}(X) = -\varphi''(0) + \big(\varphi'(0)\big)^2\) ;
- (c) **indépendance** : \(\varphi_{X+Y} = \varphi_X\cdot\varphi_Y\), donc \(\varphi_{S_n} = (\varphi_X)^n\) pour \(n\) variables i.i.d. ;
- (d) gaussienne \((m,\sigma^2)\) : \(\varphi(\nu) = \exp\big(im\nu - \frac{\sigma^2\nu^2}{2}\big)\) ;
- (e) loi de Cauchy \(P_a(x) = \dfrac{a}{\pi(x^2+a^2)}\) : \(\varphi(\nu) = e^{-a|\nu|}\) (donné par l'énoncé du TD1).
:::

[[sim:psphi]]

:::box
[E] **Trois propriétés à ajouter, démontrables en une ligne chacune**

**Transformation affine** : \(\varphi_{aX+b}(\nu) = \langle e^{i\nu(aX+b)}\rangle = e^{i\nu b}\,\varphi_X(a\nu)\). C'est elle qui traite les facteurs 1/2 (TD1 ex. 3) et \(1/n\) (TD2 ex. II.3).
**Transformée d'un Dirac** : \(\delta(x-a) \mapsto e^{i\nu a}\), conséquence directe de la définition du Dirac ; par linéarité, une somme pondérée de Dirac a pour fonction caractéristique la même somme pondérée d'exponentielles — c'est le calcul du poly p. 29.
**Unicité** : deux variables ayant la même fonction caractéristique ont la même loi. Reconnaître une \(\varphi\) connue *prouve* donc la loi : c'est l'argument qui remplace un calcul de convolution.
:::

:::box
**Points de vigilance**

Les formules de moments supposent \(\varphi\) dérivable deux fois en 0, ce qui équivaut à l'existence des moments correspondants : une fonction caractéristique anguleuse en \(\nu = 0\), comme \(e^{-a|\nu|}\), signale un moment infini.
Pour dériver une puissance : \((g^n)' = n\,g^{n-1}g'\) et \((g^n)'' = n(n-1)g^{n-2}(g')^2 + n\,g^{n-1}g''\), à évaluer en \(\nu = 0\) où \(g(0) = 1\).
:::

### 2.3 Le théorème central limite

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- TCL : variables i.i.d. de variance finie ⇒ \((S_n-nm)/(\sigma\sqrt n)\) tend en loi vers \(\mathcal N(0,1)\).
- Le TCL n'est qu'un développement à l'ordre 2 de \(\varphi\) en 0. Pas de moment d'ordre 2, pas de théorème.
- Quatre hypothèses : indépendance, même loi, variance finie, \(\sigma>0\).
- **Comment l'interpréter :** c'est pour cela que tant de grandeurs physiques sont gaussiennes : elles sont la somme de nombreuses petites contributions indépendantes.
:::

:::box
[E] **Définition — Convergence en loi**

Dire qu'une suite de variables \(Y_n\) **converge en loi** vers \(Y\) signifie que les probabilités convergent : \(\Pr(Y_n\in A) \to \Pr(Y\in A)\). Ce n'est pas une convergence des valeurs — les \(Y_n\) ne se rapprochent de rien — mais une convergence des *histogrammes*. Le **théorème de Lévy** dit qu'il y a convergence en loi si et seulement si les fonctions caractéristiques convergent, ce qui est la clé de la démonstration ci-dessous.
:::

:::box
[P] **Énoncé (poly §2.2.7, p. 20 et annexe p. 22–23)**

Soit \((X_n)\) une suite de variables i.i.d. de *variance finie*, de moyenne \(m\) et de variance \(\sigma^2 > 0\), et \(S_n = \sum_{i=1}^n X_i\). Alors
\[ \frac{S_n - n\,m}{\sigma\sqrt{n}} \xrightarrow[n\to\infty]{\text{loi}} \mathcal{N}(0,1), \]
autrement dit : pour \(n\) grand, \(S_n\) est approximativement gaussienne de moyenne \(nm\) et de variance \(n\sigma^2\).
:::

:::box
[E] **Le squelette de la preuve, et ce qu'il révèle**

On se ramène à \(m = 0\), \(\sigma = 1\). Par indépendance puis transformation affine, \(\varphi_{S_n/\sqrt{n}}(t) = \big[\varphi_X(t/\sqrt{n})\big]^n\). On développe \(\varphi_X(u) = 1 - \frac{u^2}{2} + o(u^2)\) — *c'est ici, et seulement ici, qu'intervient l'existence du moment d'ordre 2* — puis le lemme \((1 + z_n/n)^n \to e^z\) donne \(e^{-t^2/2}\), qui est la fonction caractéristique de \(\mathcal{N}(0,1)\) ; le théorème de Lévy conclut.
**À retenir :** le TCL n'est rien d'autre qu'un développement à l'ordre 2 de la fonction caractéristique en zéro. Pas de moment d'ordre 2, pas de développement, pas de théorème.
:::

[[sim:pstcl]]

:::box
**Points de vigilance**

Quatre hypothèses, chacune indispensable : **indépendance** (sinon \(\varphi_{S_n} \ne \varphi_X^n\), et toute la preuve tombe) ; **même loi** (pour écrire une puissance \(n\)-ième) ; **variance finie** ; \(\sigma > 0\) (sinon la variable est constante, il n'y a rien à normaliser). Le poly avertit lui-même (p. 21) qu'appliquer la gaussienne « a priori » produit de très mauvais diagnostics hors équilibre ou en gestion des risques.
:::

### 2.4 Le détour obligé : quand la variance est infinie

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Variance infinie ⇒ pas de TCL. Exemple : Cauchy (\(\alpha=1\)) — la moyenne de \(n\) copies a la même loi qu'une seule.
- Critère : si \(P(x)\sim C|x|^{-\beta}\), le moment d'ordre \(k\) existe ssi \(\beta-k>1\).
- Toute la diffusion qui suit suppose une variance de pas finie.
- **Comment l'interpréter :** quand la variance est infinie, ce sont les rares événements énormes qui dominent : moyenne et écart type empiriques ne veulent plus rien dire.
:::

:::box
[E] **Définition — Loi stable, indice de stabilité**

Une loi est **stable** si une somme de \(n\) copies indépendantes a la même loi qu'une seule copie, à un changement d'échelle près : \(X_1 + \dots + X_n\) a la loi de \(a_n X\) (plus un décalage éventuel), avec \(a_n = n^{1/\alpha}\). Le nombre \(\alpha \in\, ]0,2]\) est l'**indice de stabilité**. Sur les fonctions caractéristiques, la condition s'écrit \(\big[\varphi(\nu)\big]^n = \varphi\big(n^{1/\alpha}\nu\big)\).
:::

:::box
[E] **Notion absente du poly mais nécessaire au TD1 ex. 4 et au TD2 ex. II.3**

Deux cas de référence :
- **gaussienne** : \(\alpha = 2\), \(a_n = \sqrt{n}\). La somme de \(n\) copies s'élargit comme \(\sqrt{n}\), donc la *moyenne* de \(n\) copies se resserre comme \(1/\sqrt{n}\) : c'est la loi des grands nombres, et le TCL dit que toute loi de variance finie est attirée vers cette gaussienne.
- **Cauchy** : \(\alpha = 1\), \(a_n = n\). La somme s'élargit comme \(n\), donc la moyenne de \(n\) copies a *exactement* la même loi qu'une seule : moyenner n'améliore rien. La densité décroît en \(1/x^2\), donc \(\int |x|P(x)\mathrm{d}x\) diverge : cette loi n'a ni variance ni même espérance, et le TCL ne s'applique pas.

**Critère pratique des moments.** Si \(P(x) \sim C|x|^{-\beta}\) à l'infini, \(\int x^k P(x)\mathrm{d}x\) converge si et seulement si \(\beta - k > 1\). Une densité à décroissance exponentielle a tous ses moments ; une décroissance en puissance n'en a qu'un nombre fini. L'annexe A détaille le diagnostic complet.
:::

[[sim:psmoyenne]]

:::box
[A] **Ce que cela change, et pourquoi ce détour compte pour la suite**

Quand plusieurs mécanismes indépendants se superposent, c'est celui qui a la queue la plus lourde (le plus petit \(\alpha\)) qui impose sa loi aux grandes échelles : de rares très grands événements dominent la somme. Les trajectoires correspondantes s'appellent des *vols de Lévy*, et la diffusion associée est dite *anormale* (\(\langle r^2\rangle\) ne croît plus proportionnellement à \(t\)). Retiens surtout ceci avant d'entamer l'étape 3 : **toute la théorie de la diffusion qui suit repose sur l'hypothèse d'une variance de pas finie.** Sans elle, l'équation de diffusion elle-même tombe.
:::

[[img:docs/ps/levy.png]]

*[A] Simulations que j'ai produites : même nombre de pas, même échelle de tracé. À gauche l'exploration est homogène ; à droite, des amas reliés par de rares très grands sauts, qui dominent à eux seuls l'étendue de la trajectoire.*

[[sim:levy]]

[[sim:psqueue]]

:::metier
- **Additionner des incertitudes.** Une consommation annuelle est la somme de milliers de contributions horaires ; une erreur de mesure globale, la somme de petites erreurs indépendantes. Le TCL explique pourquoi tant de sorties de simulation ont une allure gaussienne, et la loi en \(\sigma\sqrt{n}\) donne l'ordre de grandeur de leur dispersion.
- **Le détour par les queues lourdes est un garde-fou.** Avant d'écrire « résultat ± 2σ » sur une sortie de code, il faut vérifier que les contributions ont une variance finie. Des événements rares et énormes (pannes, vagues de froid extrêmes) relèvent plutôt du cas de Lévy : la moyenne et l'écart type empiriques ne convergent pas, et un intervalle gaussien serait faux.
:::

> ***Ce qui manque maintenant.*** *On sait additionner des pas, mais on compte encore des pas et non des secondes : la description est discrète, et elle ne dit rien de ce qui se passe entre deux instants. Pour parler de concentration, de flux, de sources — bref, pour faire de la physique des milieux continus — il faut une équation d'évolution en temps continu.*

## 3. Du marcheur au nuage : diffusion et fonction de Green

:::box
**Repères**

**D'où l'on vient.** Une somme de pas i.i.d. devient gaussienne, de variance proportionnelle au nombre de pas.
**La question de cette étape.** Comment passer de « la position après \(n\) pas » à « la densité \(P(x,t)\) à l'instant \(t\) », et comment résoudre le problème une fois pour toutes, quelle que soit la situation de départ ?
**Ce qu'on en ressort.** L'équation de diffusion, la fonction de Green, le principe de superposition.
**TD concerné.** TD2 (exercice II.1).
:::

### 3.1 La marche aléatoire et son vocabulaire

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Marche aléatoire : \(R_n=\sum r_i\). Sans mémoire + stationnaire = somme de variables i.i.d. ⇒ l'étape 2 s'applique.
- **Comment l'interpréter :** « sans mémoire » et « stationnaire » sont des hypothèses physiques : elles justifient d'appliquer le TCL à la position.
:::

:::box
[P] **Définition — Marche aléatoire, et les trois adjectifs du poly (§4.2, p. 31)**

La **marche aléatoire** est le processus dont la position après \(n\) pas est \(R_n = \sum_{i=1}^n r_i\), les \(r_i\) étant les pas successifs. Elle est dite :
- **sans mémoire** si le pas ne dépend pas des positions passées ⇒ les \(r_i\) sont indépendants ;
- **stationnaire** si la loi du pas ne dépend pas du temps ⇒ les \(r_i\) ont tous la même loi ;
- **homogène** si elle ne dépend pas de la position.

Donc « marche stationnaire sans mémoire » = somme de variables i.i.d., et toute l'étape 2 s'y applique.
:::

:::box
[P] **Le cas traité en détail par le poly (§4.1, p. 29–30)**

Pas à deux issues \(\pm 1\) : écriture du pas avec des Dirac, fonction caractéristique du pas, puissance \(n\)-ième, loi binomiale exacte, puis convergence vers la gaussienne (théorème de Moivre–Laplace). C'est le modèle direct de l'exercice 1.1 du TD1, qui y ajoute une troisième issue.
:::

### 3.2 Le passage au temps continu

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Variables du temps continu : \(t=n\tau\), \(v=m/\tau\) (vitesse de dérive), \(\chi^2=\sigma^2/\tau\).
- \(\chi^2\) = variance gagnée par unité de temps : \(\mathrm{Var}\,X(t)=\chi^2t\), largeur en \(\sqrt t\).
- Piège : deux conventions, \(\chi^2=2D\). Temps de traversée d'une épaisseur \(L\) : \(L^2/\chi^2\).
- **Comment l'interpréter :** la dérive \(vt\) est le déplacement d'ensemble, l'étalement \(\chi\sqrt t\) est l'incertitude qui grandit. Le \(\sqrt t\) dit : doubler la distance coûte 4 fois plus de temps.
:::

:::box
[P] **Les bonnes variables (poly p. 32)**

Avec \(\tau\) la durée d'un pas :
\[ t = n\tau, \qquad v_X = \frac{m_X}{\tau}, \qquad \chi_X^2 = \frac{\sigma_X^2}{\tau}, \qquad \text{d'où} \qquad P_{X,t}(x) = \frac{1}{\chi_X\sqrt{2\pi t}}\exp\!\Big[-\frac{(x - v_X t)^2}{2\chi_X^2\,t}\Big]. \]
En 3D avec des directions indépendantes, la densité est le *produit* des trois densités 1D.
:::

[[sim:psmarche]]

:::box
[P] **Définition — Dérive, isotropie**

La diffusion est **sans dérive** si \(v_X = v_Y = v_Z = 0\) : il n'y a pas de déplacement d'ensemble, le nuage s'étale sur place. Elle est **isotrope** si \(\chi_X = \chi_Y = \chi_Z = \chi\) : aucune direction n'est privilégiée. La **dérive** (on dit aussi advection) est le déplacement global à vitesse moyenne non nulle, par exemple quand un courant emporte le nuage.
:::

:::box
[E] **Pourquoi ces combinaisons-là et pas d'autres**

On veut faire tendre \(\tau \to 0\) (des pas de plus en plus rapprochés) en gardant un résultat fini à \(t\) fixé. Comme \(\langle R_n\rangle = \frac{t}{\tau}m\), la dérive n'est finie que si \(m/\tau\) l'est : c'est une *vitesse*. Comme \(\mathrm{Var}(R_n) = \frac{t}{\tau}\sigma^2\), l'étalement n'est fini que si \(\sigma^2/\tau\) l'est : c'est \(\chi^2\), homogène à \(\mathrm{m^2\,s^{-1}}\). Autrement dit :
\[ \boxed{\chi^2 \text{ est la variance acquise par unité de temps.}} \]
\[ \mathrm{Var}\big(X(t)\big) = \chi^2 t \ \text{par direction}, \qquad \langle r^2\rangle = 3\chi^2 t \ \text{en 3D sans dérive.} \]
:::

:::box
**Points de vigilance**

**Deux conventions coexistent dans le poly** : \(\partial_t W = D\,\Delta W\) dans l'introduction du TD2 (p. 102) et \(\partial_t P = \frac{\chi^2}{2}\Delta P\) au §4.3, avec \(\chi^2 = 2D\), où \(D\) est le coefficient de diffusion usuel. Vérifier laquelle est en jeu avant toute comparaison de formules ou application numérique : c'est le piège de calcul le plus probable de l'exercice II.1.
:::

:::box
[A] **Ordres de grandeur, et pourquoi on remue son café**

Pour la diffusion thermique dans l'eau, \(\chi^2 \sim 10^{-7}\,\mathrm{m^2/s}\) : traverser 1 mm prend quelques secondes, mais traverser 10 cm prendrait \(10^4\) fois plus longtemps, soit des heures — doubler la distance multiplie le temps par 4. Le temps de traversée d'une épaisseur \(L\) vaut \(L^2/\chi^2\), et c'est ce genre de chiffre qui décide d'un dimensionnement (épaisseur d'isolant, temps de séchage d'un mur, carbonatation d'un béton). C'est aussi pourquoi les cellules vivantes sont petites et pourquoi les poumons subdivisent leur surface en alvéoles : on rend la distance de diffusion minuscule.
:::

### 3.3 L'équation de diffusion

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- \(\partial_tP=\frac{\chi^2}{2}\Delta P\) (isotrope, sans dérive) ; avec dérive on ajoute \(-\mathbf v\cdot\nabla P\).
- Les bosses s'aplatissent, les creux se remplissent. L'équation n'est pas réversible en temps.
- **Comment l'interpréter :** le laplacien compare un point à ses voisins : la diffusion efface les différences. C'est l'irréversibilité : on ne « dé-diffuse » pas.
:::

:::box
[E] **Définition — Équation aux dérivées partielles, laplacien**

Une **équation aux dérivées partielles** (EDP) relie les dérivées d'une fonction de plusieurs variables — ici de l'espace *et* du temps. Le **laplacien** \(\Delta = \partial_x^2 + \partial_y^2 + \partial_z^2\) compare, en un point, la valeur de la fonction à la moyenne de ses voisins immédiats : il est positif dans un creux, négatif sur une bosse.
:::

:::box
[P] **Forme générale et cas isotrope (poly §4.3, p. 32–33)**

\[ \frac{\partial P}{\partial t} = -\mathbf{v}^T\cdot\nabla P + \mathcal{H}_\chi P, \qquad \mathcal{H}_\chi P = \sum_i \frac{\chi_i^2}{2}\frac{\partial^2 P}{\partial x_i^2}; \qquad \text{isotrope sans dérive :} \quad \boxed{\frac{\partial P}{\partial t} = \frac{\chi^2}{2}\Delta P} \]
Le premier terme est la *dérive* (le nuage se déplace en bloc), le second la *diffusion* (il s'étale). En multipliant par le nombre \(N\) de particules, la même équation régit la concentration \(\rho = NP\) ; l'équation de la chaleur a exactement la même forme.
:::

:::box
[E] **Ce que dit l'équation, et d'où vient l'irréversibilité**

Au sommet de la cloche, le point dépasse ses voisins, donc \(\Delta P < 0\) et la densité baisse ; sur les flancs, c'est l'inverse. L'équation dit donc : « les bosses s'aplatissent, les creux se remplissent, proportionnellement à l'écart avec le voisinage ». Changer \(t\) en \(-t\) change le signe du membre de gauche et pas celui du membre de droite : l'équation n'est **pas réversible**, alors que la mécanique dont elle est issue l'est. L'irréversibilité est apparue au moment où l'on est passé d'une trajectoire à une *probabilité* — on y reviendra à l'étape 4.3 avec le théorème de Poincaré.
:::

[[img:docs/ps/diffusion.png]]

*[E] L'aire sous chaque courbe vaut 1 : le paquet s'aplatit exactement autant qu'il s'élargit. La largeur est multipliée par 2 quand le temps est multiplié par 4.*

[[sim:diffu]]

### 3.4 Le départ exact, et la fonction de Green

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- \(G\) = ce que devient un Dirac au bout du temps \(t\) : une gaussienne de largeur \(\chi\sqrt t\) (puissance 3 en 3D).
- Trois lectures : réponse impulsionnelle, densité conditionnelle \(P[\mathbf r,t|\mathbf 0,0]\), invariance (milieu homogène et stationnaire).
- **Comment l'interpréter :** \(G\) = la carte des endroits probables pour une particule partie de l'origine, ou la réponse du système à un « coup de marteau ».
:::

Jusqu'ici on savait d'où partait la particule, sans savoir l'écrire. Au départ, toute la probabilité est concentrée en un point : c'est le Dirac du §1.3. Et quand le temps passe, cette cloche infiniment fine s'élargit en une gaussienne de largeur \(\chi\sqrt{t}\). D'où la formulation la plus directe de tout ce chapitre :

> **\(G\) est ce que devient un Dirac dans l'espace au bout d'un temps \(t\).**

:::box
[P] **Définition — Fonction de Green (introduction du TD2, p. 101)**

Pour un opérateur différentiel **linéaire** \(\mathcal{D}\) — c'est-à-dire tel que \(\mathcal{D}(af + bg) = a\mathcal{D}(f) + b\mathcal{D}(g)\) — et une source \(S\), on cherche \(\phi_S\) tel que \(\mathcal{D}(\phi_S) = S\). La **fonction de Green** \(G\) est la solution du cas élémentaire \(\mathcal{D}(G) = \delta\), et alors
\[ \phi_S = G * S, \qquad \text{soit en Fourier} \qquad \widehat{\phi_S} = \widehat{G}\cdot\widehat{S}. \]
Vocabulaire d'ingénieur, donné par le poly : \(G\) est la **réponse impulsionnelle** du système (sa réponse à un « coup de marteau »), et \(\widehat{G}\) sa **fonction de transfert**.
:::

:::box
[P] **Fonction de Green de la diffusion (poly §4.4, p. 33 ; énoncé du TD2)**

Solution de \(\partial_t P = \frac{\chi^2}{2}\Delta P\) pour la condition initiale \(P(\mathbf{r},0) = \delta(\mathbf{r})\) :
\[ G(x,y,z,t) = \Big(\frac{1}{\chi\sqrt{2\pi t}}\Big)^3 \exp\!\Big[-\frac{x^2+y^2+z^2}{2\chi^2 t}\Big], \qquad t > 0, \]
la puissance 3 venant de la dimension de l'espace — produit de trois facteurs 1D ; ce serait 2 dans un plan, 1 en dimension 1.
:::

:::box
[E] **Les trois lectures d'un même objet**

**(1) La réponse impulsionnelle.** On donne un « coup de marteau » très bref — ici la particule posée en un point précis, c'est-à-dire le Dirac — et on enregistre la réaction, la cloche qui s'étale. C'est l'idée de la réponse impulsionnelle \(h(t)\) et de la fonction de transfert \(H(\omega)\) en dynamique des structures ; « fonction de Green » n'est que l'étiquette mathématique de cette réponse.
**(2) La densité conditionnelle.** Le poly (p. 34) écrit \(G(\mathbf{r},t) = P[\mathbf{r},t\,|\,\mathbf{0},0]\) : la densité de probabilité de trouver la particule en \(\mathbf{r}\) à l'instant \(t\) *sachant* qu'elle était à l'origine à \(t = 0\). \(G\) n'a donc rien de mystérieux : c'est la carte des endroits probables pour une particule partie de
l'origine.
**(3) L'invariance.** Si le milieu est *homogène* (mêmes propriétés partout) et *stationnaire* (mêmes propriétés à tout instant), seules comptent les différences : \(P[\mathbf{r},t\,|\,\mathbf{r}_0,t_0] = G(\mathbf{r}-\mathbf{r}_0,\ t-t_0)\). Ce sont deux hypothèses physiques, pas des évidences mathématiques : près d'une paroi, l'homogénéité tombe et la formule est fausse.
**Contrôle de cohérence :** quand \(t \to 0^+\), la cloche se resserre et *redevient* un Dirac — la phrase encadrée, lue à l'envers.
:::

### 3.5 Superposer : conditions initiales quelconques et sources

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Toute condition initiale = somme de Dirac ⇒ la solution = somme de \(G\) : \(\rho=\sum_n c_nG(\mathbf r-\mathbf r_n,t-t_n)\).
- Contrôles : intégrale = 1, \(t\to0^+\) redonne un Dirac, \(G\) en m⁻³, largeur \(\chi\sqrt t\). Piège : un paquet émis à \(t_n\) s'étale pendant \(t-t_n\).
- **Comment l'interpréter :** la linéarité permet de découper n'importe quel problème en coups élémentaires et d'additionner les réponses.
:::

:::box
[E] **L'idée en une phrase**

Si tu connais la réponse à un coup de marteau, tu connais la réponse à n'importe quoi, parce que n'importe quelle situation de départ est un tas de « coups » posés à différents endroits. Chaque goutte d'encre déposée devient sa propre cloche, centrée là où on l'a posée, et la carte totale est la somme des cloches, chacune pesée par son poids. C'est tout ce que dit la formule de convolution, et c'est permis *uniquement* parce que l'équation est linéaire.
:::

:::box
[P] **Formules (poly §4.4–4.5, p. 33–34)**

Pour une condition initiale quelconque \(F_0\) :
\[ P(\mathbf{r},t) = \iiint F_0(\mathbf{r}')\,G(\mathbf{r}-\mathbf{r}',t)\,\mathrm{d}^3r', \]
où \(\mathbf{r}'\) est l'endroit d'où part la particule, \(F_0(\mathbf{r}')\) la probabilité qu'elle en parte, et \(\mathbf{r}\) l'endroit où on la cherche. Si l'on injecte \(c_n\) particules en \(\mathbf{r}_n\) à l'instant \(t_n\), alors pour \(t\) postérieur à toutes les injections
\[ \rho(\mathbf{r},t) = \sum_n c_n\,G(\mathbf{r}-\mathbf{r}_n,\ t-t_n), \]
et l'équation avec un terme source continu s'écrit \(\partial_t\rho = \frac{\chi^2}{2}\Delta\rho + s(\mathbf{r},t)\).
:::

[[sim:green]]

:::box
**Points de vigilance**

**Quatre contrôles** sur toute solution de diffusion : (i) \(\iiint G\,\mathrm{d}^3r = 1\) à tout instant — conservation des particules ; l'intégrale triple se factorise en trois intégrales 1D ; (ii) \(t \to 0^+\) redonne un Dirac ; (iii) dimensions : \(G\) est en \(\mathrm{m^{-3}}\), car \(\chi\sqrt{t}\) est une longueur ; (iv) la largeur \(\chi\sqrt{t}\) est la seule longueur du problème.
**Deux pièges** : la *causalité* — un paquet émis à \(t_n\) n'existe que pour \(t > t_n\) et s'est étalé pendant \(t - t_n\), pas pendant \(t\) ; et la différence entre densité de probabilité (intégrale égale à 1) et concentration (intégrale égale à \(N\), avec \(\rho = NP\)).
**Domaine de validité** : cette fonction de Green suppose un milieu *infini*, homogène, isotrope et sans dérive. Avec une paroi, une source permanente ou une dérive, l'expression change.
:::

:::box
[A] **Le même schéma, partout — et à quoi \(G\) te servira**

Réponse impulsionnelle d'une structure en vibration, noyau de flou en traitement d'image, potentiel d'une charge ponctuelle en électrostatique : à chaque fois, une source quelconque est une somme pondérée de sources ponctuelles, et la réponse est la même somme pondérée de réponses élémentaires. La fonction de Green est à l'EDP ce que la fonction caractéristique de l'étape 2 est aux sommes de variables aléatoires — dans les deux cas, une convolution devient un produit en Fourier.

Usage très concret en simulation numérique : \(G\) fournit une **solution exacte de référence** contre laquelle vérifier qu'un code de diffusion ou de thermique converge bien à l'ordre annoncé.
:::

:::metier
- **L'équation de diffusion est celle de la chaleur.** \(\partial_t T = a\,\Delta T\) dans un mur a exactement la forme de cette étape, avec la diffusivité thermique \(a = \lambda/(\rho c)\) à la place de \(\chi^2/2\). La largeur en \(\sqrt{t}\) donne directement le temps de traversée d'un mur : doubler l'épaisseur multiplie ce temps par quatre. C'est l'inertie thermique d'un bâtiment.
- **La fonction de Green, outil de vérification de code.** Une solution exacte comme \(G\) sert à vérifier qu'un solveur éléments finis ou différences finies converge vers la bonne réponse (cas test « source ponctuelle »). C'est aussi la base des méthodes de réponse impulsionnelle (facteurs de réponse, fonctions de transfert) utilisées dans les logiciels de simulation thermique dynamique.
:::

> ***Ce qui manque maintenant.*** *Jusqu'ici, le hasard était dans le* mouvement *: une particule se promène, on décrit où elle a des chances d'être. Mais une question toute différente reste sans réponse : à l'équilibre, à la température \(T\), quel* état *un système occupe-t-il, et avec quelle probabilité ? Rien de ce qui précède ne relie énergie et probabilité. Avant d'écrire ce lien, il faut poser le cadre : qu'est-ce qu'un système, ce qu'il échange, ce qu'est un micro-état, et ce qu'est l'entropie.*

## 4. Les fondations : systèmes, parois, micro-états, entropie

:::box
**Repères**

**D'où l'on vient.** On sait décrire du hasard et le propager dans le temps.
**La question de cette étape.** Quel est le cadre qui permet de parler d'un système à l'équilibre : quelles grandeurs, quels objets, quelle hypothèse fondamentale, et de quel droit fait-on des moyennes ?
**Ce qu'on en ressort.** Le vocabulaire thermodynamique complet, les micro-états, l'entropie statistique, et la définition \(1/T = \partial S/\partial E\) dont tout le reste dépend.
**TD concernés.** Aucune question n'y porte directement, mais tout le reste en dépend — en particulier le TD2 (ex. II.2), le TD4 (ex. IV.4) et le TD5.
:::

### 4.1 Le système, sa frontière, et ce qui la traverse

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Tout dépend de ce que la paroi laisse passer : chaleur, travail, particules.
- Isolé (rien) ⇒ microcanonique ; chaleur seulement ⇒ canonique ; chaleur + particules ⇒ grand canonique.
- Fermé ≠ isolé. Un ensemble est un choix de description, pas une propriété du système.
- **Comment l'interpréter :** choisir un ensemble, c'est dire ce qui est imposé de l'extérieur (\(E\), \(T\) ou \(\mu\)) et donc ce qui fluctue.
:::

C'est le point de départ que le poly suppose connu, et sans lequel les trois « ensembles » de l'étape 9 ressemblent à une liste arbitraire.

:::box
[E] **Définition — Système, extérieur, paroi**

Un **système** est la portion de l'univers qu'on choisit d'étudier ; tout le reste est l'**extérieur** (ou environnement). Entre les deux se trouve une **paroi**, réelle (la bouteille) ou fictive (un cube imaginaire tracé dans un gaz). Tout le reste du cours dépend d'une seule question : *que peut traverser cette paroi ?*
:::

:::box
[E] **Définition — Les trois échanges possibles, et les parois qui les bloquent**

- de l'énergie sous forme de **chaleur** : la paroi est **diatherme** (conductrice de chaleur) ou **adiabatique** (isolante, dite aussi calorifugée) ;
- de l'énergie sous forme de **travail**, quand la paroi se déplace : paroi **mobile** ou **fixe**, donc volume variable ou constant. Une paroi fixe interdit le travail des forces de pression ;
- des **particules** : paroi **perméable** ou **imperméable**.

Un système est dit **isolé** si rien ne traverse, **fermé** s'il échange de l'énergie mais pas de matière, et **ouvert** s'il échange les deux. **Attention : « fermé » ne veut pas dire « isolé ».** Un système fermé échange de l'énergie.
:::

:::box
[E] **Définition — Thermostat (ou réservoir)**

Un **thermostat** est un corps extérieur assez grand pour que sa température ne change pas quand il cède ou reçoit de l'énergie du système : sa capacité calorifique est infinie devant celle du
système. Une fiole posée dans une grande pièce : la pièce est le thermostat. Ce n'est pas qu'une image, c'est l'hypothèse de calcul \(E_\sigma \ll E_{tot}\) qui permettra le développement au premier ordre de l'étape 5.3. Un **réservoir de particules** joue le même rôle pour le nombre de particules, en imposant son potentiel chimique.
:::

:::box
[E] **Définition — Ensemble statistique**

Un **ensemble** (le mot est de Gibbs) est une collection imaginaire d'un très grand nombre de copies du même système, toutes préparées sous les mêmes contraintes macroscopiques et réparties sur les micro-états. \(P(\sigma)\) est la fraction des copies qui se trouvent dans l'état \(\sigma\). C'est une construction de pensée : on n'a qu'un seul système réel, d'où le besoin de l'ergodicité (§4.3) pour relier cette moyenne à une mesure effective. Le mot **canonique**, lui, signifie seulement « forme de référence, forme standard » : il n'a aucun contenu physique, ne cherche pas de sens dedans.
:::

:::box
[E] **Les trois réglages de parois donnent les trois ensembles**

- **Rien ne traverse** ⇒ système isolé ⇒ ensemble **microcanonique** : \(E\), \(V\), \(N\) fixés (étape 4.4).
- **La chaleur traverse**, paroi fixe et imperméable ⇒ ensemble **canonique** : \(T\), \(V\), \(N\) fixés (étape 5).
- **Chaleur et particules traversent** ⇒ ensemble **grand canonique** : \(T\), \(V\), \(\mu\) fixés (étape 8).

**Un ensemble n'est donc pas une propriété du système, c'est un choix de description.** Le même bloc de métal peut être traité dans les trois ; on prend celui qui correspond aux contraintes de l'expérience, et pour un grand système les trois répondent pareil (§9.1).
:::

### 4.2 Thermodynamique macroscopique : les grandeurs et les deux principes

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Extensif ∝ taille (\(V,N,E,S\)) ; intensif indépendant (\(T,P,\mu\)).
- \(F=U-TS\) ; \(dE=TdS-PdV+\mu dN\).
- La définition clé : \(1/T=\partial S/\partial E\). La température n'est pas « l'agitation ».
- **Comment l'interpréter :** un système dont l'entropie augmente peu quand on lui donne de l'énergie est chaud. L'équilibre égalise \(T\), \(P\), \(\mu\) selon ce que la paroi laisse passer.
:::

:::box
[P] **Définition — Extensif, intensif, variables conjuguées (poly §3.1, p. 24)**

Une grandeur **extensive** est proportionnelle à la taille du système (\(V\), \(N\), \(E\), \(S\)) : couper le système en deux la divise par deux. Une grandeur **intensive** n'en dépend pas (\(T\), \(P\), \(\mu\)) : les deux moitiés ont la même température. Le rapport de deux extensives est intensif (une densité, une concentration). Deux grandeurs sont **conjuguées** si leur produit est une énergie : \(P\cdot V\) est un travail, \(T\cdot S\) une chaleur, \(\mu\cdot N\) une énergie chimique.
:::

:::box
[E] **Définition — Potentiel chimique, capacité calorifique, degré de liberté**

Le **potentiel chimique** \(\mu\) est l'énergie qu'il faut fournir pour ajouter une particule au système à entropie et volume constants : c'est le « prix d'entrée » d'une particule. La **capacité calorifique** \(C_V = \partial E/\partial T\) à volume constant est l'énergie à fournir pour élever la température d'un kelvin. Un **degré de liberté** est une coordonnée indépendante nécessaire pour décrire l'état d'une particule : trois pour les translations d'un atome, auxquelles s'ajoutent les rotations et vibrations d'une molécule. Un degré de liberté est dit **quadratique** si l'énergie en dépend par un carré (\(\frac12 mv_x^2\), \(\frac12 kx^2\)).
:::

:::box
[P] **Potentiels thermodynamiques et relations différentielles (poly §3.2, p. 24–26)**

\[ U\ \text{(énergie interne)}, \qquad H = U + PV, \qquad F = U - TS, \qquad G = U + PV - TS. \]
\(U\) est la moyenne de l'énergie mécanique sur les micro-états ; \(F\), l'**énergie libre**, est l'énergie interne diminuée de la part calorifique \(TS\), c'est-à-dire « l'énergie convertible en travail ».
\[ \mathrm{d}E = T\mathrm{d}S - P\mathrm{d}V + \sum_k \mu_k\mathrm{d}N_k, \qquad \mathrm{d}S = \frac{1}{T}\mathrm{d}E + \frac{P}{T}\mathrm{d}V - \sum_k\frac{\mu_k}{T}\mathrm{d}N_k, \qquad \mathrm{d}F = -S\mathrm{d}T - P\mathrm{d}V + \mu\,\mathrm{d}N. \]
On y lit le travail \(\delta W = -P\mathrm{d}V\) et la chaleur \(\delta Q = T\mathrm{d}S\).
:::

:::box
[P] **Les deux principes (poly §3.3.5, p. 26–28)**

**Premier principe** (conservation) : \(\Delta U_{\text{sys}} + \Delta U_{\text{ext}} = 0\).
**Second principe** (évolution) : \(\Delta S_{\text{total}} = \Delta S_{\text{sys}} + \Delta S_{\text{ext}} \ge 0\), et l'équilibre d'un système isolé est celui qui *maximise* l'entropie compte tenu des contraintes. Conséquences : la chaleur va du chaud vers le froid jusqu'à égalité des températures ; à travers une paroi mobile, les pressions s'égalisent ; à travers une paroi perméable, les potentiels chimiques s'égalisent.
:::

:::box
[E] **La définition de la température dont tout le cours dépend**

De \(\mathrm{d}S = \frac{1}{T}\mathrm{d}E + \frac{P}{T}\mathrm{d}V - \frac{\mu}{T}\mathrm{d}N\) on tire les définitions *statistiques* des variables intensives :
\[ \boxed{\frac{1}{T} = \frac{\partial S}{\partial E}\Big|_{V,N}}, \qquad \frac{P}{T} = \frac{\partial S}{\partial V}\Big|_{E,N}, \qquad \frac{\mu}{T} = -\frac{\partial S}{\partial N}\Big|_{E,V}. \]
Autrement dit, la température n'est *pas* « l'agitation » : c'est la façon dont l'entropie répond à un apport d'énergie. Un système dont l'entropie croît peu quand on lui donne de l'énergie est chaud. C'est cette définition, et elle seule, qui permettra de dériver le facteur de Boltzmann (§5.3) et de traiter l'équilibre entre deux sous-systèmes (§7.3).
:::

[[sim:psomega]]

:::box
**Points de vigilance**

Le poly insiste sur un point conceptuel (p. 10) : la température n'est pas une énergie. Pour produire de la chaleur, elle doit agir sur sa variable conjuguée, l'entropie. L'écriture \(\frac12 m\overline{v^2} = \frac32 k_BT\) est une *conséquence* pour le gaz parfait, pas une définition générale.
:::

### 4.3 Espace des phases, micro-états, ergodicité

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Micro-état = description complète ; macro-état = \(E,V,N\) seulement.
- Probabilité d'une énergie = probabilité d'un micro-état × dégénérescence.
- Ergodicité : moyenne dans le temps = moyenne sur l'ensemble. C'est ce qui légitime les calculs du cours.
- **Comment l'interpréter :** on calcule des moyennes sur des copies imaginaires ; l'ergodicité garantit que c'est bien ce que mesure un instrument dans le temps.
:::

:::box
[P] **Définition — Micro-état, macro-état, espace des phases (poly §5.1, p. 35–36)**

Un **micro-état** est la description microscopique *complète* du système à un instant : pour \(N\) atomes ponctuels, la position *et* la vitesse de chacun, soit \(6N\) nombres ; pour \(N\) spins valant \(\pm1\), les \(N\) valeurs. Un **macro-état** est la donnée des seules grandeurs macroscopiques (\(E\), \(V\), \(N\)). L'**espace des phases** est l'espace dont un point est un micro-état : de dimension 6 pour un point matériel, \(6N\) pour \(N\) atomes, et pour \(N\) spins les \(2^N\) sommets d'un hypercube. Un très grand nombre de micro-états correspond au même macro-état : c'est tout le problème.
:::

:::box
[E] **Définition — Dégénérescence**

Le **nombre de dégénérescence** d'une valeur d'énergie est le nombre de micro-états qui ont cette énergie. Il faut distinguer soigneusement *la probabilité d'un micro-état* \(P(\sigma)\) et *la probabilité d'observer une énergie* \(E\), qui vaut \(P(\sigma)\) multipliée par le nombre de micro-états d'énergie \(E\). Une énergie peu probable micro-état par micro-état peut être la plus observée si elle est très dégénérée — c'est exactement le mécanisme de l'étape 7.3.
:::

:::box
[P] **Définition — Ergodicité (poly §5.2–5.3, p. 36–39)**

Un système est **ergodique** si les seuls sous-ensembles de l'espace des phases invariants par l'évolution sont l'ensemble vide et l'espace entier : au cours du temps, toutes les configurations sont visitées. *Propriété* (et non définition, le poly y insiste) : pour un système ergodique et stationnaire, la **moyenne temporelle** (sur un seul système suivi longtemps) égale la **moyenne d'ensemble** \(\langle M\rangle = \sum_X M[X]\,P(X)\).
:::

:::box
[P] **Deux théorèmes (poly §5.4, p. 39–40)**

**Liouville** : pour un système isolé, le volume occupé dans l'espace des phases est conservé au cours de l'évolution.
**Retour de Zermelo–Poincaré** : le volume des points qui quittent un sous-ensemble sans jamais y revenir est nul ; le système repasse donc au voisinage de tout point de l'espace des phases. Conséquence soulignée par le poly : la mécanique classique ne décrit pas directement l'irréversibilité macroscopique.
:::

:::box
[A] **Pourquoi ce chapitre existe, alors qu'aucune question de TD n'y porte**

Il répond à une question de légitimité. Quand tu mesures une pression, l'instrument met un certain temps à répondre : il te donne une moyenne *dans le temps*, sur un seul système. Or tout le cours calcule une moyenne *sur un ensemble de copies imaginaires*. Rien n'oblige a priori ces deux nombres à coïncider : l'ergodicité est exactement la propriété qui le garantit. C'est le même argument qu'en turbulence, où personne ne dispose de mille souffleries identiques et où l'on enregistre donc un signal long sur une seule.
Et le théorème de Poincaré éclaire l'étape 3 : puisque la mécanique ramène toujours le système près de son état initial, l'irréversibilité de l'équation de diffusion ne vient pas d'elle — elle est apparue au moment du passage au langage probabiliste.
:::

### 4.4 L'ensemble microcanonique et l'entropie

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Système isolé : tous les micro-états accessibles sont équiprobables, \(P=1/\Omega\).
- \(S=k_B\ln\Omega\), et en général \(S=-k_B\sum P\ln P\). L'entropie mesure l'information manquante.
- On ne parle pas de l'entropie d'un micro-état : jamais \(\sum p_is_i\).
- **Comment l'interpréter :** \(S\) mesure ce qu'il nous manque pour connaître le micro-état. \(S=0\) : on sait tout ; \(S\) maximale : tout est équiprobable.
:::

:::box
[P] **Hypothèse fondamentale (poly §6.2, p. 44)**

Pour un système **isolé** (\(E\), \(V\), \(N\) fixés), tous les \(\Omega(E,V,N)\) micro-états de même énergie sont **équiprobables** : \(P(\sigma) = 1/\Omega\). C'est le postulat de départ de toute la physique statistique — il ne se démontre pas, il se justifie par l'ergodicité et par ses conséquences.
:::

:::box
[P] **Définition — Entropie statistique (poly §6.3, p. 44–45)**

\[ S(E,V,N) = k_B\ln\Omega(E,V,N) \quad \text{(formule de Boltzmann)}, \qquad \text{ou, dans le cas général,} \qquad S = -k_B\sum_X P(X)\ln P(X), \]
avec \(k_B = 1{,}38\cdot10^{-23}\) J/K. Propriétés établies par le poly : bonne unité (J/K), \(S \ge 0\), additivité pour des sous-systèmes indépendants, extensivité, et maximalité à l'équilibre.
:::

:::box
[E] **Les deux écritures n'en font qu'une, et l'entropie mesure une ignorance**

Avec \(P = 1/\Omega\) pour chacun des \(\Omega\) états : \(-k_B\sum P\ln P = -k_B\,\Omega\cdot\frac{1}{\Omega}\ln\frac{1}{\Omega} = k_B\ln\Omega\). La formule générale redonne donc celle de Boltzmann ; c'est la seconde qu'on utilisera à l'étape 5, où les états ne sont plus équiprobables.
L'interprétation donnée par le poly est l'**information microscopique manquante** : connaissant le macro-état, combien d'information me faudrait-il encore pour identifier le micro-état ? Si \(S = 0\), un seul micro-état est possible et on sait tout ; \(S\) est maximale quand tous les états accessibles sont équiprobables, et vaut alors \(k_B\ln M\) pour \(M\) états. C'est la même quantité qu'en théorie de l'information (entropie de Shannon).
:::

:::box
**Points de vigilance**

L'entropie n'est *pas* la moyenne d'une grandeur définie micro-état par micro-état : le poly le dit explicitement p. 72 (« on ne peut pas parler de l'entropie d'un seul micro-état »). C'est une fonctionnelle de *toute* la distribution de probabilité. On la calcule donc à partir des \(p_i\), ou via \(F = -k_BT\ln Z\), jamais comme \(\sum p_i s_i\).
:::

:::box
[A] **L'image qui fixe la formule**

Le jeu du « devine à quoi je pense » : s'il y a \(M\) possibilités également probables, il faut \(\log_2 M\) questions à réponse oui/non pour trouver. L'entropie, en unités de \(k_B\), vaut \(\ln M\), soit ce nombre de questions multiplié par \(\ln 2\). Une pièce de monnaie : une question.
:::

[[sim:entropie]]

### 4.5 Un exemple de dénombrement : le gaz parfait

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Particules indiscernables ⇒ diviser par \(N!\). Sans lui, l'entropie n'est pas extensive (paradoxe de Gibbs).
- \(h\) fixe la taille d'une cellule de l'espace des phases : sans elle, « compter les états » n'a pas de sens.
- **Comment l'interpréter :** permuter deux molécules identiques ne change rien physiquement : il ne faut pas compter cet état deux fois.
:::

:::box
[E] **Définition — Discernabilité**

Des particules sont **discernables** si on peut les étiqueter sans ambiguïté — typiquement des atomes fixés sur des sites repérables, où « l'atome du site 17 » a un sens. Elles sont **indiscernables** si permuter deux d'entre elles ne produit pas un nouvel état physique, comme les molécules d'un gaz. Dans ce second cas il faut diviser le nombre d'états par \(N!\), le nombre de permutations.
:::

:::box
[P] **Résultat du dénombrement (poly ch. 8, p. 62–69)**

\[ \Omega(E,N,V) = \frac{1}{N!}\,V^N A_{3N}\,\frac{(2mE)^{3N/2}}{h^{3N}}, \]
le même résultat en mécanique classique et en mécanique quantique, à condition de prendre \(h\) (constante de Planck) comme taille de la cellule élémentaire de l'espace des phases. On en déduit \(S(E,N,V)\) puis, par dérivation, toute la thermodynamique du gaz parfait.
:::

:::box
[E] **Deux idées à retenir plutôt que la formule**

**(1) Le facteur \(1/N!\)** corrige l'indiscernabilité. Sans lui, l'entropie ne serait pas extensive — c'est le paradoxe de Gibbs : en réunissant deux récipients de même gaz, on trouverait une création d'entropie alors qu'il ne s'est rien passé.
**(2) Le \(h^{3N}\)** fixe l'unité de volume de l'espace des phases. En mécanique classique, « compter les états » n'a aucun sens sans cellule élémentaire, puisque l'espace des phases est continu ; la mécanique quantique en fournit une. Le poly note que cette approximation tombe pour les gaz ultra-froids — ce sera précisément le sujet de l'étape 8.
:::

[[sim:psgibbs]]

:::metier
- **Entropie et information, le même outil.** En UQ, l'entropie d'une loi mesure ce qu'on ignore : le principe d'entropie maximale sert à choisir une loi a priori quand on ne connaît que quelques contraintes (une moyenne, des bornes). Avec seulement des bornes, il donne la loi uniforme ; avec une moyenne fixée sur \([0,+\infty[\), il donne l'exponentielle.
- **Savoir de quel système on parle.** Délimiter le système et la nature de ses parois (adiabatique, diathermane, perméable), c'est ce qu'on fait en posant les conditions aux limites d'un modèle de bâtiment : un mur mitoyen adiabatique, une façade qui échange avec l'extérieur, une ventilation qui échange de la matière.
:::

> ***Ce qui manque maintenant.*** *Le cadre est posé, mais il ne décrit que des systèmes* isolés, *dont l'énergie est fixée. Or un système réel est en contact avec le reste du monde : c'est sa température qui lui est imposée, et c'est son énergie qui fluctue. Il faut donc une loi de probabilité pour un système en contact avec un thermostat. C'est l'étape 5, et c'est le cœur du cours.*

## 5. Le facteur de Boltzmann : l'ensemble canonique

:::box
**Repères**

**D'où l'on vient.** Système isolé, micro-états équiprobables, \(S = k_B\ln\Omega\), et \(1/T = \partial S/\partial E\).
**La question de cette étape.** Quelle est la probabilité d'un micro-état quand c'est la *température* qui est imposée et non l'énergie ?
**Ce qu'on en ressort.** L'ensemble canonique, la loi de Gibbs, la fonction de partition \(Z\), et la machine à dériver qui donne \(E\), \(F\), \(S\) et les fluctuations.
**TD concernés.** TD2 (exercice II.2), TD3 (les trois exercices), TD4 (exercice IV.2).
:::

### 5.1 Le cas fondateur : le gaz dans le champ de pesanteur

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Loi barométrique : \(n(z)=n_0e^{-mgz/k_BT}\). Gravité contre agitation thermique, arbitrées par \(k_BT\).
- La gravité n'entre qu'à travers l'énergie : c'est l'annonce du facteur de Boltzmann.
- **Comment l'interpréter :** exponentielle décroissante = compétition entre une énergie qui ordonne (gravité) et l'agitation thermique \(k_BT\) qui disperse.
:::

:::box
[P] **Loi barométrique (poly §1.3, p. 11–12)**

L'équilibre mécanique d'une tranche de gaz isotherme d'épaisseur \(\mathrm{d}z\) — le poids compense la différence de pression — joint à l'équation d'état \(p = nk_BT\), donne \(\dfrac{\mathrm{d}n}{\mathrm{d}z} = -\dfrac{mg}{k_BT}\,n(z)\), soit
\[ n(z) = n_0\exp\!\Big(-\frac{mgz}{k_BT}\Big), \qquad p(z) = p_0\exp\!\Big(-\frac{mgz}{k_BT}\Big). \]
Relecture probabiliste donnée par le poly : une particule prise au hasard a une probabilité d'être à l'altitude \(z\) proportionnelle à \(\exp\big[-\text{énergie potentielle}(z)/k_BT\big]\).
:::

[[sim:psbaro]]

:::box
[E] **Ce que ce résultat annonce**

Deux tendances s'affrontent : la gravité veut toutes les molécules en bas, là où leur énergie est la plus faible ; l'agitation thermique veut les disperser uniformément. Le résultat est une exponentielle décroissante dont l'échelle d'énergie est \(k_BT\). Et dans cette formule, **la gravité n'apparaît qu'à travers l'énergie** — c'est l'observation qui permet de tout généraliser.
:::

### 5.2 L'ensemble canonique : le montage expérimental

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Canonique = fermé, volume fixe, en contact avec un thermostat ⇒ \(T,V,N\) fixés.
- La température est imposée, c'est l'énergie qui fluctue : on calcule \(\langle E\rangle\) et \(\mathrm{Var}(E)\).
- **Comment l'interpréter :** en canonique, le système n'a plus « une » énergie : une moyenne et une dispersion, qui devient invisible pour \(N\) grand.
:::

:::box
[E] **Définition — Ensemble canonique**

L'**ensemble canonique** décrit un système **fermé et indéformable en contact avec un thermostat** à la température \(T\). Décodage mot à mot de cette phrase, qui est la spécification complète du montage :
- *fermé* : n'échange pas de matière, donc \(N\) est fixé (mais il échange de l'énergie — ce n'est pas isolé) ;
- *indéformable* : volume constant, donc pas de travail des forces de pression, donc \(V\) est fixé ;
- *en contact avec un thermostat* : l'échange de chaleur est autorisé, et le thermostat impose sa température.

Restent donc fixés \(T\), \(V\), \(N\).
:::

:::box
[E] **Le renversement par rapport au microcanonique — c'est le vrai contenu de l'étape**

En microcanonique, l'énergie est fixée et la température se déduit. En canonique, c'est l'inverse : **la température est imposée et c'est l'énergie qui fluctue.** Le système n'a plus « une » énergie : il a une moyenne \(\langle E\rangle\) et une dispersion \(\mathrm{Var}(E)\). Toute la machinerie qui suit n'a pas d'autre raison d'être — il faut calculer l'énergie comme une moyenne pondérée, parce qu'elle n'est plus donnée.
Et comme la dispersion relative est en \(1/\sqrt{N}\) (étape 1.1), un système macroscopique ne laisse rien voir de ces fluctuations : c'est pourquoi les trois ensembles donnent les mêmes résultats, et pourquoi on peut choisir celui qui rend le calcul le plus simple.
:::

### 5.3 La loi de Gibbs

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Loi de Gibbs : \(P(\sigma)=e^{-\beta E_\sigma}/Z\), \(\beta=1/k_BT\), \(Z=\sum_\sigma e^{-\beta E_\sigma}\).
- Froid (\(\beta\to\infty\)) : tout dans le fondamental. Chaud (\(\beta\to0\)) : équiprobabilité.
- Le facteur de Boltzmann est le premier ordre du développement de l'entropie du thermostat.
- **Comment l'interpréter :** un état d'énergie élevée n'est pas interdit, il est exponentiellement rare ; \(k_BT\) est l'échelle qui dit ce qui est « élevé ».
:::

:::box
[P] **Énoncé (poly §9.1, p. 70–71 ; rappel de l'énoncé du TD2)**

\[ \boxed{P(\sigma) = \frac{1}{Z}\,e^{-\beta E_\sigma}}, \qquad \beta = \frac{1}{k_BT}, \qquad Z = \sum_\sigma e^{-\beta E_\sigma}. \]
:::

:::box
[E] **Définition — Fonction de partition, facteur de Boltzmann**

Le **facteur de Boltzmann** est le poids \(e^{-\beta E_\sigma}\) attribué au micro-état \(\sigma\). La **fonction de partition** \(Z\) est la somme de tous ces poids : ce n'est rien d'autre que la constante de normalisation, imposée par \(\sum_\sigma P(\sigma) = 1\). L'énoncé du TD2 l'appelle \(A = 1/Z\). Malgré son nom, \(Z\) n'est pas une « partition » : c'est une traduction de l'allemand *Zustandssumme*, « somme sur les états » — nom beaucoup plus parlant.
:::

:::box
[E] **Pourquoi une exponentielle : deux arguments, à connaître tous les deux**

**(1) Argument d'additivité.** Pour deux sous-systèmes indépendants, les énergies s'ajoutent (\(E = E_1 + E_2\)) tandis que les probabilités se multiplient (\(P = P_1P_2\)). On cherche donc une fonction vérifiant \(f(E_1+E_2) = f(E_1)f(E_2)\) : seule l'exponentielle le fait. Le signe \(-\) traduit que les états de basse énergie sont les plus probables.
**(2) Dérivation microcanonique** — c'est la vraie démonstration du poly, p. 70. On prend le système \(A\) et le thermostat \(R\), isolés *ensemble* : tous les micro-états du tout sont équiprobables (étape 4.4), donc la probabilité que \(A\) soit dans l'état \(\sigma\) est proportionnelle au nombre \(\Omega_R(E_{tot} - E_\sigma)\) de micro-états du thermostat compatibles. En écrivant \(k_B\ln\Omega_R = S_R\) et en développant \(S_R(E_{tot} - E_\sigma)\) à l'ordre 1 — licite car \(E_\sigma \ll E_{tot}\), c'est la définition du thermostat — avec \(\partial S/\partial E = 1/T\) (étape 4.2), il vient \(\Omega_R(E_{tot} - E_\sigma) \propto e^{-E_\sigma/k_BT}\).
**Autrement dit : le facteur de Boltzmann est le premier ordre du développement de l'entropie du thermostat.**
:::

:::box
[P] **Les deux régimes (poly p. 72)**

À **basse** température (\(\beta\) grand), le niveau fondamental a une probabilité proche de 1 et tous les autres une probabilité quasi nulle. À **haute** température, tous les micro-états dont l'écart au fondamental est petit devant \(k_BT\) deviennent équiprobables.
:::

:::box
[E] **Comment on voit ces deux régimes : factoriser le fondamental**

Note \(E_0\) l'énergie du niveau fondamental et \(\Delta E_\sigma = E_\sigma - E_0 \ge 0\) l'écart de chaque état au fondamental. En factorisant \(e^{-\beta E_0}\) au numérateur comme au dénominateur, ce facteur se simplifie :
\[ Z = e^{-\beta E_0}\Big[1 + \sum_{\sigma\ne0} e^{-\beta\Delta E_\sigma}\Big] \qquad\Longrightarrow\qquad P(\sigma) = \frac{e^{-\beta\Delta E_\sigma}}{1 + \sum_{\sigma'\ne0} e^{-\beta\Delta E_{\sigma'}}}. \]
Tout ne dépend plus que des *écarts* — l'origine des énergies a disparu, ce qui justifie au passage la remarque du §6.2 — et les deux régimes se lisent alors sur une seule exponentielle.
- \(\beta\to\infty\) **(froid)** : chaque \(\Delta E_\sigma > 0\) donne \(e^{-\beta\Delta E_\sigma} \to 0\). Le dénominateur tend vers 1, donc \(P(\text{fondamental}) \to 1\), et chaque état excité voit sa probabilité s'annuler *exponentiellement*.
- \(\beta\to0\) **(chaud)** : chaque \(e^{-\beta\Delta E_\sigma} \to 1\). Tous les numérateurs valent 1, le dénominateur vaut le nombre \(M\) de ces états, et chaque probabilité tend vers \(1/M\) : équiprobabilité.

**Sur le cas à deux niveaux**, avec \(x = \beta\Delta E\) : \(P_0 = \dfrac{1}{1+e^{-x}}\) et \(P_1 = \dfrac{e^{-x}}{1+e^{-x}}\). À \(x = 5\) (froid), \(P_1 \approx 0{,}67\,\%\) : le niveau excité est pratiquement vide. À \(x = 0{,}1\) (chaud), \(P_1 \approx 47{,}5\,\%\) : on est quasiment à 50/50. Le basculement se fait autour de \(x \approx 1\), c'est-à-dire \(k_BT \approx \Delta E\).
:::

[[sim:boltz]]

:::box
[A] **Le même facteur, partout**

\(e^{-E/k_BT}\) gouverne la loi d'Arrhenius en cinétique chimique (\(E\) = énergie d'activation), la pression de vapeur saturante, la densité de porteurs dans un semi-conducteur (\(E\) = largeur de bande interdite), le fluage des métaux, la prise du béton par temps froid. Chaque fois qu'un phénomène thermiquement activé double tous les 10 °C, c'est ce facteur qui parle. Ordre de grandeur que je calcule ici : à \(T = 300\) K, \(k_BT \approx 4{,}1\cdot10^{-21}\) J, soit environ 1/40 eV.
:::

### 5.4 Tout tirer de \(Z\)

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- \(\langle E\rangle=-\partial_\beta\ln Z\), \(\mathrm{Var}(E)=k_BT^2C_V\), \(F=-k_BT\ln Z\), \(S=(\langle E\rangle-F)/T\).
- \(\partial/\partial\beta=-k_BT^2\,\partial/\partial T\).
- **Comment l'interpréter :** \(\mathrm{Var}(E)=k_BT^2C_V\) : les fluctuations spontanées d'énergie et la réponse à un chauffage sont la même chose (fluctuation-dissipation).
:::

:::box
[P] **Les formules maîtresses (poly §9.2, p. 72–75 ; rappelées dans les énoncés TD3 et TD4)**

\[ \langle E\rangle = -\frac{\partial\ln Z}{\partial\beta}, \qquad \mathrm{Var}(E) = -\frac{\partial\langle E\rangle}{\partial\beta} = k_BT^2C_V, \]
\[ F = -k_BT\ln Z, \qquad S = \frac{\langle E\rangle - F}{T} = -k_B\sum_\sigma P(\sigma)\ln P(\sigma), \]
puis, \(F\) étant connue : \(S = -\partial F/\partial T\), \(p = -\partial F/\partial V\), \(\mu = \partial F/\partial N\).
:::

[[sim:psschottky]]

:::box
[E] **Pourquoi dériver par rapport à \(\beta\), et comment revenir à \(T\)**

\(\beta\) apparaît *linéairement* dans l'exponentielle : dériver \(e^{-\beta E}\) par rapport à \(\beta\) fait simplement descendre un facteur \(-E\), ce qui transforme une somme de probabilités en une moyenne d'énergie. D'où \(\langle E\rangle\) et \(\mathrm{Var}(E)\) comme dérivées première et seconde de \(\ln Z\). Pour revenir à la température :
\[ \frac{\mathrm{d}\beta}{\mathrm{d}T} = -\frac{1}{k_BT^2}, \qquad \text{donc} \qquad \frac{\partial}{\partial\beta} = -k_BT^2\frac{\partial}{\partial T}, \]
et c'est ce chemin qui fait apparaître \(C_V = \partial\langle E\rangle/\partial T\) dans la relation de fluctuation.
:::

:::box
[P] **Théorème de fluctuation–dissipation (poly p. 73)**

\(\mathrm{Var}(E) = k_BT^2C_V\) : les fluctuations spontanées d'énergie d'un système à l'équilibre sont proportionnelles à sa capacité calorifique, c'est-à-dire à sa réponse à un apport de chaleur.
:::

:::box
[A] **Lire cette relation dans les deux sens**

À gauche, une grandeur *statistique* que personne ne mesure directement ; à droite, une grandeur *thermodynamique* qu'un calorimètre mesure. Une mesure macroscopique renseigne donc sur l'amplitude du désordre microscopique, et réciproquement. C'est le prototype des relations de réponse linéaire, qu'on retrouvera avec la susceptibilité magnétique (§7.2). Ordre de grandeur : \(\langle E\rangle \propto N\) et \(\mathrm{Var}\,E \propto N\) donnent \(\sigma_E/\langle E\rangle \propto 1/\sqrt{N}\), soit \(\sim 10^{-12}\) pour une mole.
:::

### 5.5 Passer de une à \(N\) particules : la factorisation

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Particules indépendantes : \(Z=z^N\) (discernables), \(z^N/N!\) (indiscernables).
- Avec \(\ln Z\), tout devient extensif : \(\langle E\rangle=N\langle\varepsilon\rangle\), \(S=Ns\).
- Piège : \(-k_B\sum p\ln p\) avec les probabilités d'une particule donne \(s\), pas \(S\).
- **Comment l'interpréter :** \(\ln Z\) transforme le produit en somme : les grandeurs deviennent proportionnelles à \(N\), donc extensives.
:::

:::box
[E] **Le problème que cette section résout**

Un micro-état du système, c'est l'état de la particule 1 *et* celui de la particule 2, etc. Si chaque particule a deux états et qu'il y en a \(N\), le système a \(2^N\) micro-états, et \(Z\) est une somme sur \(2^N\) termes. Pour \(N = 10^{23}\), aucune machine ne fera jamais cette somme. Il faut donc une propriété qui la casse — et c'est l'absence d'interaction.
:::

:::box
[E] **Comment la somme se casse, vu sur deux particules**

Sans interaction, l'énergie totale est une somme d'énergies individuelles, sans aucun terme croisé : \(E(x_1,\dots,x_N) = \varepsilon(x_1) + \dots + \varepsilon(x_N)\). L'exponentielle transforme alors cette somme en produit. Sur deux particules à deux états, les quatre micro-états donnent
\[ Z = e^{-\beta(\varepsilon_1+\varepsilon_1)} + e^{-\beta(\varepsilon_1+\varepsilon_2)} + e^{-\beta(\varepsilon_2+\varepsilon_1)} + e^{-\beta(\varepsilon_2+\varepsilon_2)} = \big(e^{-\beta\varepsilon_1} + e^{-\beta\varepsilon_2}\big)^2 = z^2. \]
C'est exactement \((a+b)(a+b) = aa + ab + ba + bb\), lu à l'envers : **sommer sur toutes les combinaisons d'états individuels, c'est développer un produit**. Une somme de \(2^N\) termes devient une somme de 2 termes élevée à la puissance \(N\).
:::

:::box
[P] **Les trois écritures (poly §9.3, p. 75–77)**

Pour des particules **sans interaction** :
\[ Z = z_1z_2\cdots z_N \ \text{(particules différentes)}, \qquad Z = z^N \ \text{(identiques, discernables)}, \qquad Z = \frac{z^N}{N!} \ \text{(identiques, indiscernables)}. \]
La probabilité de l'état d'une particule se factorise aussi : \(P(x_i) = \frac{1}{z_i}e^{-\beta\epsilon_i(x_i)}\), et \(\langle\epsilon_i\rangle = -\partial\ln z_i/\partial\beta\).
:::

:::box
[E] **Pourquoi on prend ensuite le logarithme**

Toutes les grandeurs du cours sont des dérivées de \(\ln Z\), jamais de \(Z\). Or \(\ln Z = N\ln z\) : le produit devient une somme, et chaque grandeur du système vaut \(N\) fois celle d'une particule,
\[ \langle E\rangle = N\langle\varepsilon\rangle, \qquad \mathrm{Var}(E) = N\,\mathrm{Var}(\varepsilon), \qquad S = Ns, \qquad F = Nf. \]
C'est la traduction mathématique de l'extensivité (§4.2), et c'est la raison pratique pour laquelle tous les exercices du TD3 se traitent entièrement sur *une* particule, le facteur \(N\) n'étant rajouté qu'à la dernière ligne.
:::

:::box
**Points de vigilance**

**\(s\) ou \(S\) ? La formule de l'entropie ne dit pas d'elle-même à quelle échelle elle s'applique.** C'est l'erreur la plus facile à commettre dans un exercice. La formule \(S = -k_B\sum P\ln P\) s'applique à l'échelle où vivent les probabilités qu'on y met :
- on y met \(p\) et \(q\), probabilités d'**une particule** ⇒ on obtient \(s\), l'entropie *par particule*, qu'il faut ensuite multiplier par \(N\) ;
- on y met les \(P(\sigma)\) des micro-états du **système** ⇒ on obtient \(S\) directement.

**Et les deux routes coïncident**, ce qui justifie le \(\times N\) au lieu de le poser. Pour le système à deux niveaux du TD2 ex. II.2, un micro-état où \(n\) particules sont en haut a pour probabilité \(P(\sigma) = p^{N-n}q^n\), les particules étant indépendantes. Donc \(\ln P(\sigma) = (N-n)\ln p + n\ln q\), et
\[ S = -k_B\sum_\sigma P(\sigma)\ln P(\sigma) = -k_B\big[\langle N-n\rangle\ln p + \langle n\rangle\ln q\big] = -Nk_B\big(p\ln p + q\ln q\big) = N\,s, \]
en utilisant \(\langle n\rangle = Nq\). C'est l'indépendance qui fait tout : elle rend la probabilité multiplicative, donc le logarithme additif. La même remarque vaut pour \(\langle E\rangle\) et \(\mathrm{Var}(E)\) — calculés avec \(p\) et \(q\), ce sont les grandeurs d'une particule.
:::

:::box
**Points de vigilance**

« Discernables » est la précision que les énoncés des TD3 et TD4 prennent soin d'écrire : elle t'autorise à utiliser \(z^N\) sans correction. Pour un gaz, les particules sont indiscernables et il faut le \(1/N!\), car « A dans l'état 1, B dans l'état 2 » et « B dans l'état 1, A dans l'état 2 » apparaîtraient comme deux termes alors que c'est physiquement la même situation.
Erreur d'algèbre à éviter : \(\ln(z^N) = N\ln z\), mais \(\ln(z^N/N!) = N\ln z - \ln N!\), où intervient alors la formule de **Stirling** \(\ln N! \simeq N\ln N - N\) (poly p. 16), valable pour \(N\) grand.
:::

:::box
[A] **La limite de toute l'étape, et ce qu'elle annonce**

Tout ceci repose sur « sans interaction ». Dès que les particules se couplent — les spins voisins du TD4 ex. IV.3 — l'énergie n'est plus une somme de termes individuels, l'exponentielle ne se factorise plus, \(Z\) non plus, et les \(2^N\) termes reviennent. C'est précisément le mur qui oblige à inventer l'approximation de champ moyen (§7.2) : elle sert à rendre artificiellement les particules indépendantes pour pouvoir refactoriser.
:::

:::metier
- **Le facteur de Boltzmann partout en ingénierie.** La loi d'Arrhenius, \(k \propto e^{-E_a/k_BT}\), est un facteur de Boltzmann : elle gouverne le vieillissement des isolants et des polymères, la dégradation des batteries, la diffusion dans les matériaux de structure nucléaire. Les essais de vieillissement accéléré en étuve reposent entièrement sur ce rapport \(E_a/k_BT\).
- **Fonction de partition et énergie libre.** Minimiser une énergie libre est le principe des modèles de matériaux (changement de phase, matériaux à changement de phase pour le stockage thermique) que tu retrouveras dans les codes éléments finis comme Abaqus.
:::

> ***Ce qui manque maintenant.*** *La machine est posée : une loi de probabilité, une somme à calculer, des dérivées à prendre. Reste la seule chose qui change d'un système à l'autre — la* forme du spectre d'énergie, *qui décide de la façon dont on effectue la somme. C'est l'objet de l'étape 6, et c'est tout le TD3.*

## 6. Faire tourner la machine : trois géométries d'états

:::box
**Repères**

**D'où l'on vient.** \(Z = \sum_\sigma e^{-\beta E_\sigma}\), et tout se déduit de \(\ln Z\).
**La question de cette étape.** Comment effectue-t-on concrètement cette somme, et comment lit-on le résultat ?
**Ce qu'on en ressort.** Les trois façons de sommer, le paramètre sans dimension qui gouverne les limites, et la méthode des développements limités.
**TD concerné.** TD3, dont les trois exercices sont exactement les trois géométries.
:::

### 6.1 Trois façons de sommer

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- \(z=\sum_{\text{niveaux}}g(E)\,e^{-\beta E}\) : nombre d'états × poids d'un état.
- Trois géométries : discret non dégénéré (\(g=1\)), discret dégénéré (\(g=\binom Nn\)), continu (\(g\to\rho(\varepsilon)d\varepsilon\)).
- Continuum \([0,A]\) : \(z=(1-e^{-\beta A})/(\beta A)\).
- **Comment l'interpréter :** la probabilité d'observer une énergie dépend du nombre d'états (\(g\)) autant que de leur poids : une énergie peu probable par état peut gagner par le nombre.
:::

:::box
[E] **Définition — Spectre d'énergie, densité d'états**

Le **spectre** d'un système est l'ensemble de ses niveaux d'énergie accessibles. Quand ce spectre est continu, le nombre d'états compris entre \(\varepsilon\) et \(\varepsilon + \mathrm{d}\varepsilon\) s'écrit \(\rho(\varepsilon)\mathrm{d}\varepsilon\), et \(\rho(\varepsilon)\) s'appelle la **densité d'états**. La somme \(\sum_\sigma\) devient alors \(\int\rho(\varepsilon)\,\mathrm{d}\varepsilon\) : la densité d'états est ce qui remplace le comptage.
:::

:::box
[E] **Le facteur de comptage a toujours été là**

Écrite au niveau des *niveaux d'énergie* plutôt que des micro-états, la fonction de partition est toujours
\[ z = \sum_{\text{niveaux}} \underbrace{g(E)}_{\text{combien d'états}} \times \underbrace{e^{-\beta E}}_{\text{poids d'un état}} \]
où \(g(E)\) est la dégénérescence du §4.3. Le facteur de comptage n'apparaît donc pas au moment du continuum : il était déjà là, il valait simplement 1 et restait invisible.
- *Discret non dégénéré* — les deux niveaux du III.1, l'oscillateur du III.2 : \(g = 1\) pour chaque niveau, le facteur disparaît.
- *Discret dégénéré* — l'assemblée de \(N\) spins du chapitre 6 du poly, où le niveau correspondant à \(n\) spins retournés compte \(g = \binom{N}{n}\) configurations. Ce coefficient est énorme pour \(n \approx N/2\), et c'est lui seul, pas le poids de Boltzmann, qui explique que l'aimantation observée soit quasi nulle.
- *Continu* : \(g\) devient \(\rho(\varepsilon)\,\mathrm{d}\varepsilon\).

**Conséquence à garder** : la probabilité d'un micro-état vaut \(e^{-\beta E}/z\), celle d'*observer* l'énergie \(E\) vaut \(g(E)\,e^{-\beta E}/z\). Tant que \(g = 1\) les deux se confondent — et c'est précisément ce qui rend le passage au continuum déroutant quand on arrive dessus.
:::

:::box
[A] **L'image de la route, pour fixer la densité d'états**

Une route de 100 km le long de laquelle vivent 1000 personnes réparties régulièrement. Combien entre le km 20 et le km 21 ? Pas besoin de les compter : \(1000/100 = 10\) personnes par kilomètre, donc 10 sur 1 km, 5 sur 0,5 km, et \(10\,\mathrm{d}x\) sur une petite longueur \(\mathrm{d}x\). Le nombre dans une tranche, c'est la densité multipliée par la largeur de la tranche.
Remplace la route par l'axe des énergies \([0,A]\) et les habitants par les états : « répartis uniformément » veut dire exactement « étalés régulièrement le long de la route », pas de village, pas de zone déserte. S'il y a \(\mathcal{N}\) états en tout, la densité vaut \(\mathcal{N}/A\) et la tranche en contient \(\mathcal{N}\,\mathrm{d}\varepsilon/A\). L'énoncé pose \(\mathcal{N} = 1\), c'est-à-dire qu'il compte en *proportions* plutôt qu'en nombres absolus : la tranche contient \(\mathrm{d}\varepsilon/A\) du total.
Et c'est pourquoi on ne compte pas les états un par un : « combien exactement à l'énergie 0,5 ? » n'a pas plus de sens que « combien de personnes habitent exactement au km 20,000000 ? ». On ne peut parler que de tranches — c'est cela, un continuum.
:::

:::box
[E] **Une seule méthode, trois mises en œuvre**

Calculer \(Z\), c'est toujours « sommer \(e^{-\beta E}\) sur tous les états ». Ce qui change d'un système à l'autre, c'est seulement la nature de l'ensemble d'états.
1. **Nombre fini de niveaux** (deux niveaux, spin dans un champ — TD3 ex. III.1) : somme finie, écrite directement. *Réflexe* : factoriser l'exponentielle du niveau fondamental pour ne garder que les *écarts* d'énergie, puis reconnaître les fonctions hyperboliques via \(e^x + e^{-x} = 2\cosh x\).
2. **Infinité dénombrable de niveaux équidistants** (oscillateur harmonique — TD3 ex. III.2) : la somme est une **série géométrique**, \(\sum_{n\ge0} q^n = \frac{1}{1-q}\) pour \(|q| < 1\), avec \(q = e^{-\beta E_0}\). *Réflexes* : vérifier la condition de convergence \(|q| < 1\), et faire attention à l'indice de départ (l'énoncé précise \(n\) entier strictement positif, ce qui donne \(\frac{q}{1-q}\) et non \(\frac{1}{1-q}\)).
3. **Continuum d'états** (TD3 ex. III.3) : la somme devient une intégrale pondérée par la densité d'états, ici \(\mathrm{d}\varepsilon/A\) sur \([0,A]\) comme le rappelle l'énoncé. *Réflexes* : \(\int e^{-\beta\varepsilon}\mathrm{d}\varepsilon\) et \(\int\varepsilon\,e^{-\beta\varepsilon}\mathrm{d}\varepsilon\), par primitive ou par parties.
:::

:::box
[P] **Moyenne dans le cas continu (justification demandée au TD3 ex. III.3)**

Par définition de l'espérance et de la densité canonique,
\[ \langle\varepsilon\rangle = \int\varepsilon\,P(\varepsilon)\,\mathrm{d}\varepsilon \qquad\text{avec}\qquad P(\varepsilon)\,\mathrm{d}\varepsilon = \frac{1}{z}\,e^{-\beta\varepsilon}\,\frac{\mathrm{d}\varepsilon}{A}, \]
la densité d'états \(\mathrm{d}\varepsilon/A\) jouant le rôle du « nombre d'états » de la somme discrète.
:::

:::box
[E] **Le continuum déroulé : d'où sortent \(z\) puis \(P\)**

**\(z\), en groupant par tranche.** Une tranche \([\varepsilon, \varepsilon + \mathrm{d}\varepsilon]\) est si fine que tous ses états ont le même poids \(e^{-\beta\varepsilon}\), et il y en a \(\mathrm{d}\varepsilon/A\). Elle apporte donc à \(z\) le produit (poids d'un état) × (nombre d'états), et en additionnant toutes les tranches :
\[ z = \int_0^A e^{-\beta\varepsilon}\,\frac{\mathrm{d}\varepsilon}{A} = \frac{1}{A}\Big[\frac{-e^{-\beta\varepsilon}}{\beta}\Big]_0^A = \frac{1 - e^{-\beta A}}{\beta A}. \]
**\(P\), comme part d'une tranche dans le total.**
\[ P(\varepsilon)\,\mathrm{d}\varepsilon = \frac{e^{-\beta\varepsilon}\,\mathrm{d}\varepsilon/A}{z} = e^{-\beta\varepsilon}\,\frac{\mathrm{d}\varepsilon}{A}\cdot\frac{\beta A}{1 - e^{-\beta A}} \qquad\Longrightarrow\qquad P(\varepsilon) = \frac{\beta\,e^{-\beta\varepsilon}}{1 - e^{-\beta A}}. \]
Contrôle : en intégrant de 0 à \(A\), le numérateur redonne \((1 - e^{-\beta A})/\beta\), qui annule le dénominateur. On trouve 1.
**Les deux limites.** À basse température (\(\beta A \gg 1\)), \(e^{-\beta A} \to 0\) et \(P(\varepsilon) \to \beta e^{-\beta\varepsilon}\) : une exponentielle pure d'échelle \(k_BT\), concentrée dans la tranche basse, et \(A\) a disparu — le système ne voit même plus le haut du spectre. À haute température (\(\beta A \ll 1\)), le numérateur vaut \(\approx 1\) puisque \(\beta\varepsilon \le \beta A \ll 1\), et le dénominateur \(\approx \beta A\), donc \(P(\varepsilon) \to 1/A\) : la densité uniforme sur \([0,A]\), c'est-à-dire l'équiprobabilité — exacte cette fois, le spectre étant borné.
*Ce calcul est la première question de l'exercice III.3 : refais-le une fois sans regarder.*
:::

[[sim:continu]]

:::box
**Points de vigilance**

**Où le \(1/A\) survit, et où il disparaît.** C'est d'abord une nécessité dimensionnelle : \(\mathrm{d}\varepsilon\) est une énergie, et \(z\) doit être sans dimension puisqu'on en prend le logarithme pour calculer \(F = -k_BT\ln z\) — un logarithme de joules n'a aucun sens. \(A\) est la seule énergie disponible pour normaliser.
Ensuite, le \(1/A\) apparaît au numérateur *et* dans \(z\) : il se simplifie donc dans \(P(\varepsilon)\), et par conséquent dans \(\langle\varepsilon\rangle\), qui se calcule à partir de \(P\). Dit autrement, l'enlever ajouterait un \(\ln A\) constant à \(\ln z\), et une constante disparaît quand on dérive par rapport à \(\beta\). Mais il reste dans \(z\) lui-même, donc dans \(F\) et dans \(S\) : l'oublier décalerait l'entropie de \(k_B\ln A\). Dans le \(P\) final, le \(A\) qui subsiste vient de la *borne d'intégration*, via \(e^{-\beta A}\), et non de la densité d'états.
:::

:::box
**Points de vigilance**

Trois vérifications systématiques sur un \(z\) qu'on vient de calculer : (i) \(z\) est sans dimension, et tend vers le nombre d'états accessibles quand \(T \to \infty\) ; (ii) la limite \(\beta \to \infty\) ne doit laisser survivre que le niveau fondamental ; (iii) la moyenne \(\langle\varepsilon\rangle\) obtenue doit rester comprise entre l'énergie minimale et l'énergie maximale accessibles — c'est une moyenne pondérée, elle ne peut pas en sortir.
:::

### 6.2 Le seul paramètre qui compte : \(\beta\,\Delta E\)

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Tout se joue sur \(x=\beta\Delta E=\Delta E/k_BT\).
- \(k_BT\ll\Delta E\) : gelé dans le fondamental. \(k_BT\gg\Delta E\) : équiprobable. \(k_BT\sim\Delta E\) : \(C_V\) et fluctuations maximales.
- Technique : factoriser le fondamental avant de passer à la limite. Spectre non borné : pas d'équiprobabilité possible.
- **Comment l'interpréter :** toujours comparer l'énergie caractéristique à \(k_BT\) : plus grande ⇒ degré de liberté gelé ; plus petite ⇒ tout est accessible ; comparable ⇒ c'est là que tout bouge.
:::

:::box
[E] **Méthode générale des comportements limites**

Dans tout système canonique, les grandeurs ne dépendent que de nombres *sans dimension* du type
\[ x = \beta\,\Delta E = \frac{\Delta E}{k_BT}, \]
où \(\Delta E\) est un écart caractéristique entre niveaux : l'écart entre deux niveaux, le quantum \(E_0\) de l'oscillateur, la largeur \(A\) du continuum, \(\alpha h\) pour un champ. L'origine des énergies, elle, n'a aucun sens physique : un décalage global de tous les niveaux multiplie \(Z\) par une constante, donc décale \(F\) sans rien changer aux probabilités, à \(\mathrm{Var}(E)\) ni à \(S\).
- \(k_BT \ll \Delta E\) (basse température, \(\beta\) grand) : l'agitation thermique n'a pas de quoi payer le ticket d'entrée \(\Delta E\). Le système est gelé dans le fondamental, l'occupation des niveaux excités est exponentiellement petite, les fluctuations tendent vers zéro (il n'y a plus de hasard : on sait où est le système) et l'entropie aussi (un seul état accessible).
- \(k_BT \gg \Delta E\) (haute température) : les écarts deviennent invisibles devant l'agitation, les états accessibles deviennent *équiprobables*, l'énergie moyenne tend vers la moyenne arithmétique des niveaux, les fluctuations saturent à une valeur fixée par \(\Delta E\) seul, et l'entropie tend vers sa valeur maximale, \(k_B\ln(\text{nombre d'états accessibles})\) par particule.
- \(k_BT \sim \Delta E\) : zone de dégel, où les fluctuations d'énergie et \(C_V\) passent par un maximum.

**Technique de calcul** : ne jamais faire tendre une variable dans une expression brute. Factoriser d'abord le terme dominant (l'exponentielle du fondamental), de sorte que la limite porte sur des \(e^{-x} \to 0\) ou \(x \to 0\) clairement identifiés.
:::

:::box
[E] **L'image du niveau d'eau, et pourquoi \(M\) dépend de la température**

Ce qui décide du sort d'un état, c'est le *rapport* \(\Delta E_\sigma/k_BT\), et non \(\Delta E_\sigma\) seul : \(e^{-\Delta E_\sigma/k_BT}\) vaut \(\approx 1\) si \(\Delta E_\sigma \ll k_BT\), et \(\approx 0\) si \(\Delta E_\sigma \gg k_BT\), la frontière se situant vers \(\Delta E_\sigma \approx k_BT\). Donc \(k_BT\) **trace une ligne dans le spectre** : c'est le budget énergétique de l'agitation thermique. Le spectre est une échelle de barreaux, \(k_BT\) un niveau d'eau ; les barreaux immergés sont peuplés à peu près également, les barreaux émergés sont vides, et chauffer monte le niveau d'eau. C'est pour cela que le nombre \(M\) d'états atteints croît avec \(T\).
:::

:::box
[E] **Spectre borné ou non : la limite haute température n'a pas le même sens**

**Spectre borné** — deux niveaux, \(N\) spins, le continuum \([0,A]\) du III.3. Il n'y a qu'un nombre fini de barreaux : une fois la ligne passée au-dessus du dernier, \(M\) atteint le nombre total d'états et s'arrête là, et chauffer davantage ne change plus rien. C'est une vraie **saturation** : \(\langle E\rangle\) plafonne à la moyenne des niveaux, \(S\) plafonne à \(k_B\ln(\text{nombre total})\), et \(C_V\) redescend vers zéro après la bosse de Schottky.
**Spectre non borné** — l'oscillateur du III.2, dont les niveaux sont espacés de \(E_0\). L'écart du niveau \(n\) vaut \(nE_0\), donc le dernier barreau immergé porte le numéro \(M \approx k_BT/E_0\) :


| température | \(k_BT\) | \(M \approx k_BT/E_0\) | atteints | au-dessus |
|---|---|---|---|---|
| 300 K | 0,025 eV | 2,5 | 0 à 2 | 3, 4, 5, …à l'infini |
| 3 000 K | 0,25 eV | 25 | 0 à 25 | 26, 27, …à l'infini |
| 30 000 K | 2,5 eV | 250 | 0 à 250 | 251, 252, …à l'infini |

(valeurs calculées pour \(E_0 = 0{,}01\) eV). Multiplier \(T\) par 10 multiplie \(M\) par 10 — et surtout, la colonne de droite n'est jamais vide : il reste toujours une infinité de barreaux au-dessus de l'eau, puisque l'échelle n'a pas de sommet. **Aucune température n'atteint tout.**
:::

[[sim:niveaux]]

:::box
**Points de vigilance**

**Pour un spectre non borné, l'équiprobabilité n'est pas seulement inatteinte : elle n'existe pas.** Une probabilité uniforme sur une infinité dénombrable d'états ne se normalise pas — si chaque état avait la même probabilité \(p > 0\) la somme vaudrait l'infini, et si \(p = 0\) elle vaudrait 0. La distribution ne devient d'ailleurs jamais plate : avec \(P(n) \propto q^n\) et \(q = e^{-E_0/k_BT}\), les poids décroissent géométriquement, toujours ; seule la *vitesse* de cette décroissance change avec \(T\). Ils restent comparables, à moins d'un facteur \(e\), jusqu'à \(n \approx M\), puis s'effondrent.
**Et cela se lit directement sur \(z\).** La série géométrique ne converge que si \(q < 1\) — la condition que l'énoncé du III.2 te fait vérifier. Ce n'est pas une formalité technique : elle dit exactement que les états ne peuvent pas être peuplés uniformément. Quand \(T\to\infty\), \(q \to 1\) et *\(z\) diverge*. Compare avec deux niveaux, où \(z = 1 + e^{-\beta\Delta E} \to 2\) : **\(z\) reste fini à température infinie si et seulement si le spectre est borné**, et c'est exactement dans ce cas que l'équiprobabilité est un énoncé exact.
:::

:::box
[E] **Ce que les deux limites donnent pour l'entropie**

On reporte les probabilités dans \(S = -k_B\sum p\ln p\).
**Basse température.** Le fondamental contribue \(1\times\ln1 = 0\) ; un état excité contribue \(p\ln p\) avec \(p \to 0\), soit la forme indéterminée \(0\times(-\infty)\). Avec \(p \approx e^{-x}\) et donc \(\ln p \approx -x\), le produit vaut \(-x\,e^{-x} \to 0\) : l'exponentielle écrase le facteur linéaire. Tous les termes s'annulent, donc \(S \to 0\). Si l'on sait que le système est dans son fondamental, il ne manque aucune information pour l'identifier — c'est le contenu du troisième principe de la thermodynamique.
**Haute température.** \(M\) états se partagent la probabilité, \(p = 1/M\) chacun, et la somme a \(M\) termes identiques :
\[ S = -k_B\sum_{M\ \text{termes}}\frac{1}{M}\ln\frac{1}{M} = -k_B\cdot M\cdot\frac{1}{M}\cdot\ln\frac{1}{M} = k_B\ln M, \]
c'est-à-dire la formule de Boltzmann du §4.4 avec \(\Omega = M\). Pour deux niveaux, \(S \to k_B\ln2 \approx 0{,}69\,k_B\) par particule, et s'arrête là définitivement. Pour l'oscillateur, \(S \approx k_B\ln(k_BT/E_0)\) croît sans fin, mais *logarithmiquement* : il faut multiplier \(T\) par 10 pour gagner \(k_B\ln10 \approx 2{,}3\,k_B\).
:::

:::box
[A] **Un nom à connaître, et une conséquence que tu connais déjà**

La bosse de \(C_V\) au voisinage de \(k_BT \sim \Delta E\) pour un système à deux niveaux porte un nom : l'*anomalie de Schottky*. C'est la signature expérimentale d'un système à deux niveaux dans un matériau. Le même raisonnement explique pourquoi certains degrés de liberté « ne comptent pas » : à température ambiante, les vibrations d'une molécule de diazote sont gelées (\(\Delta E \gg k_BT\)) alors que ses rotations sont actives (\(\Delta E \ll k_BT\)), ce qui fixe la capacité calorifique de l'air.
:::

### 6.3 Développements limités : lire une sensibilité

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Si l'énergie est symétrique en \(h\to-h\) : \(Z\), \(\langle E\rangle\), \(S\) sont paires ; l'aimantation est impaire.
- La susceptibilité = la pente en \(h=0\). DL utiles : \(\ln\cosh x\approx x^2/2\), \(\tanh x\approx x\).
- **Comment l'interpréter :** le signe et la parité disent ce qui se passe si on inverse le champ ; la pente en 0 dit à quel point le système réagit à un petit champ.
:::

:::box
[P] **Ce que demandent les énoncés (TD3 ex. III.1, questions 4 et 7)**

« Faire un développement limité de l'énergie moyenne, puis de l'entropie, en fonction de \(h\), et interpréter » : il s'agit de développer à petit champ, c'est-à-dire pour \(\beta\alpha h \ll 1\), et de lire à quel ordre apparaît le premier effet.
:::

:::box
[E] **Définition — Susceptibilité**

La **susceptibilité** d'un système à une sollicitation est la dérivée de la grandeur qui répond par rapport à la sollicitation : \(\chi = \partial m/\partial h\) pour l'aimantation soumise à un champ. C'est, au signe près, une dérivée seconde de l'énergie libre par rapport au champ — donc, structurellement, le même objet que \(C_V\) pour la température.
:::

:::box
[E] **Comment on lit un développement en \(h\)**

- **Parité.** Si l'énergie des états est symétrique sous \(h \to -h\) (les deux niveaux s'échangent), alors \(Z\), \(\langle E\rangle\) et \(S\) sont des fonctions *paires* de \(h\) : leur développement ne contient que des puissances paires, et le premier terme non trivial est en \(h^2\). Conséquence : à petit champ, l'effet sur l'énergie est *quadratique*, donc faible — le système est peu sensible — alors qu'une grandeur impaire comme l'aimantation répond *linéairement*.
- **Inverser ou annuler le champ.** Inverser \(h\) échange les deux niveaux : toute grandeur paire est inchangée, toute grandeur impaire change de signe. Annuler \(h\) rend les niveaux dégénérés : les probabilités s'égalisent et l'entropie remonte à sa valeur d'équiprobabilité, \(k_B\ln2\) par particule pour deux niveaux.

**Développements utiles** : \(e^x = 1 + x + \frac{x^2}{2} + o(x^2)\) ; \(\ln(1+x) = x - \frac{x^2}{2} + o(x^2)\) ; \(\cosh x = 1 + \frac{x^2}{2} + o(x^2)\), donc \(\ln\cosh x = \frac{x^2}{2} + o(x^2)\) ; \(\tanh x = x - \frac{x^3}{3} + o(x^3)\).
:::

[[sim:psparite]]

:::metier
- **Spectre borné ou non : une question de modélisation.** Savoir si un modèle sature (deux niveaux) ou grimpe sans fin (oscillateur) est la même question que celle des bornes physiques d'une entrée incertaine : une humidité relative est bornée, une charge thermique ne l'est pas forcément. Choisir une loi bornée ou non pour un paramètre de simulation change la queue des résultats.
- **Le niveau d'eau \(k_BT\) comme ordre de grandeur.** Comparer une énergie caractéristique à \(k_BT\) (environ 0,025 eV à 300 K) indique tout de suite si un phénomène est gelé ou actif à température ambiante : un réflexe utile pour juger un modèle de matériau.
:::

> ***Ce qui manque maintenant.*** *On sait calculer. Trois situations physiques, qui sont le cœur des TD3 et TD4, réutilisent toute cette machinerie : un gaz dont on observe les vitesses, un ensemble de spins dans un champ, et un système dont on suit une variable interne. La dernière contient en germe la réponse à la question « pourquoi l'équilibre est-il là plutôt qu'ailleurs ».*

## 7. Trois applications qui réutilisent tout

:::box
**Repères**

**D'où l'on vient.** La machine canonique complète.
**La question de cette étape.** Comment s'en sert-on sur des systèmes réels, et que peut-on en lire ?
**Ce qu'on en ressort.** La distribution des vitesses et l'équipartition ; le passage des spins indépendants aux spins en interaction par le champ moyen ; le principe de minimisation de l'énergie libre.
**TD concernés.** TD3 (ex. III.1), TD4 (ex. IV.1, IV.3, IV.4).
:::

### 7.1 Un gaz : vitesses, raies spectrales, équipartition

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- \(v_x,v_y,v_z\) sont des gaussiennes indépendantes d'écart type \(\sqrt{k_BT/m}\).
- Équipartition : \(\frac12m\langle v_x^2\rangle=\frac12k_BT\), obtenue et non postulée.
- Toute grandeur affine en \(v_z\) reste gaussienne (ex. décalage Doppler ⇒ largeur des raies).
- **Comment l'interpréter :** chaque direction de mouvement reçoit \(\frac12k_BT\) ; un atome plus lourd va moins vite à la même température ; une raie plus large = gaz plus chaud.
:::

:::box
[P] **Le gaz parfait, côté cinétique (poly ch. 1, p. 10–12)**

\[ \tfrac12 m\overline{v^2} = \tfrac32 k_BT, \qquad \overline{v_x^2} = \overline{v_y^2} = \overline{v_z^2} = \tfrac13\overline{v^2}, \qquad P = \tfrac13 mn\overline{v^2} \ \text{avec}\ n = N/V, \qquad \text{d'où}\ PV = Nk_BT. \]
Ordres de grandeur du poly : à 300 K, la vitesse quadratique moyenne vaut environ 520 m/s pour N₂ et 1900 m/s pour H₂.
:::

:::box
[E] **Définition — La barre, et la vitesse quadratique moyenne**

La barre désigne une **moyenne sur les particules** : \(\overline{v^2}\) est la moyenne des \(v^2\) prise sur toutes les molécules à un instant donné. C'est le même objet que les crochets \(\langle\cdot\rangle\) employés partout ailleurs — le poly change de notation entre le chapitre 1 et le chapitre 2, sans changer de concept.
Point à ne pas rater : \(\overline{v^2}\) est *la moyenne des carrés*, pas le carré de la moyenne. Le vecteur vitesse, lui, a une moyenne nulle (\(\overline{v_x} = 0\)) puisqu'autant de molécules vont à gauche qu'à droite ; c'est le carré qui empêche les compensations, et c'est pourquoi toute la thermodynamique du gaz passe par \(\overline{v^2}\) et jamais par \(\overline{v}\). La racine \(\sqrt{\overline{v^2}}\) s'appelle la **vitesse quadratique moyenne**.
:::

:::box
[P] **Distribution des vitesses (forme utilisée par le TD4 ex. IV.1)**

L'énergie cinétique d'un atome étant \(\frac12 m(v_x^2 + v_y^2 + v_z^2)\), la loi de Gibbs donne
\[ P_\beta(v_x,v_y,v_z) = \frac{1}{Z_\beta^{(3)}}\exp\!\Big[-\frac{\beta}{2}m(v_x^2+v_y^2+v_z^2)\Big], \qquad Z_\beta^{(3)} = \iiint\exp\!\Big[-\frac{\beta}{2}m(v_x^2+v_y^2+v_z^2)\Big]\mathrm{d}v_x\mathrm{d}v_y\mathrm{d}v_z. \]
:::

:::box
[E] **Ce qu'il faut voir dans cette formule, en quatre étapes**

**(1) Factorisation.** L'exposant est une somme, donc l'exponentielle est un produit ; et comme le domaine est \(\mathbb{R}^3\), donc un pavé, l'intégrale triple se sépare aussi : \(Z_\beta^{(3)} = (z_1)^3\) avec \(z_1 = \int_{\mathbb{R}} e^{-\beta mu^2/2}\mathrm{d}u = \sqrt{2\pi/\beta m}\). La densité s'écrit donc \(f(v_x)f(v_y)f(v_z)\) avec chaque facteur *normalisé* : les trois composantes sont **indépendantes**. Cela n'allait pas de soi, et c'est la forme de l'énergie cinétique — une somme sans terme croisé — qui le produit.
**(2) Identification.** Chaque facteur vaut \(e^{-\beta mv_x^2/2}\) ; comparé à la forme standard \(e^{-v_x^2/2\sigma^2}\), on lit \(\frac{1}{2\sigma^2} = \frac{\beta m}{2}\), soit
\[ \boxed{\sigma_v^2 = \frac{1}{\beta m} = \frac{k_BT}{m}} \]
sans calculer la moindre intégrale. La gaussienne est *centrée* car il n'y a pas de terme linéaire : le gaz est au repos, aucune direction n'est privilégiée.
**(3) L'équipartition tombe toute seule.** Comme \(\langle v_x\rangle = 0\), on a \(\langle v_x^2\rangle = \sigma_v^2 = k_BT/m\), donc \(\frac12 m\langle v_x^2\rangle = \frac12 k_BT\) : c'est l'équipartition, non plus postulée mais *obtenue*. En additionnant les trois directions on retrouve \(\frac12 m\overline{v^2} = \frac32 k_BT\), ce qui boucle avec le premier encadré.
**(4) Deux conséquences pour le TD4.** Marginaliser sur \(v_x\) et \(v_y\) ne change rien à la densité de \(v_z\), les facteurs correspondants étant normalisés. Et toute grandeur *affine* en \(v_z\) reste gaussienne, son écart type étant transporté par le même facteur affine (§1.5).
:::

:::box
[E] **La marginale, calculée**

\[ P_\beta(v_z) = \iint_{\mathbb{R}^2} P_\beta(v_x,v_y,v_z)\,\mathrm{d}v_x\mathrm{d}v_y = \frac{e^{-\frac{\beta m}{2}v_z^2}}{Z_\beta^{(3)}}\cdot z_1\cdot z_1 = \frac{z_1^2}{z_1^3}\,e^{-\frac{\beta m}{2}v_z^2}, \]
soit
\[ \boxed{P_\beta(v_z) = \sqrt{\frac{\beta m}{2\pi}}\,e^{-\frac{\beta m}{2}v_z^2} = \sqrt{\frac{m}{2\pi k_BT}}\,\exp\!\Big(-\frac{mv_z^2}{2k_BT}\Big)} \]
une gaussienne centrée d'écart type \(\sigma_v = \sqrt{k_BT/m}\). Contrôles : la normalisation est automatique puisque le préfacteur vaut \(1/z_1\) ; la dimension \(\sqrt{\mathrm{kg/J}} = \mathrm{s/m}\) est bien celle d'une densité en vitesse ; et quand \(T \to 0\) la densité se resserre vers un Dirac en zéro (gaz figé).
:::

[[sim:maxwell]]

:::box
[P] **Équipartition et lois de Joule (poly §3.2.1, p. 24)**

Chaque degré de liberté quadratique contribue \(\frac12 k_BT\) à l'énergie moyenne. Gaz parfait monoatomique : \(E = \frac32 Nk_BT\) (trois translations) ; diatomique : \(\frac52 Nk_BT\) en ajoutant deux rotations. D'où \(C_V = \partial E/\partial T\), soit \(\frac32 Nk_B\) et \(\frac52 Nk_B\).
:::

:::box
[A] **Pourquoi une raie spectrale a une largeur, et ce que ça permet de mesurer**

Le décalage Doppler \(\lambda = \lambda_0 + \lambda_0 v_z/c\) est une fonction *affine* de \(v_z\) : le profil observé est donc gaussien, d'écart type \(\lambda_0\sigma_v/c\), c'est-à-dire croissant comme \(\sqrt{T/m}\). Mesurer la largeur d'une raie, c'est donc mesurer la température d'un gaz à distance — c'est l'élargissement Doppler, base de la spectroscopie astronomique. Pour les applications numériques : \(N_A \approx 6\cdot10^{23}\), \(R = N_Ak_B \approx 8{,}31\) J/(mol·K), et à 300 K l'énergie interne d'une mole de gaz monoatomique vaut \(\frac32 RT \approx 3{,}7\cdot10^3\) J.
:::

[[sim:psdoppler]]

### 7.2 Des spins : du paramagnétisme au champ moyen

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Spins indépendants : \(\langle s\rangle=\tanh(\beta h)\).
- Champ moyen : on remplace les voisins par \(m\) ⇒ \(m=\tanh(am)\).
- \(a<1\) : seule solution \(m=0\). \(a>1\) : aimantation spontanée. \(a=1\) : température critique. Le champ moyen surestime l'ordre.
- **Comment l'interpréter :** aimantation spontanée = ordre qui apparaît sans champ extérieur, par l'interaction entre voisins, sous une température critique.
:::

:::box
[E] **Définition — Aimantation, paramagnétisme, ferromagnétisme, antiferromagnétisme**

L'**aimantation** \(m\) est la moyenne des spins, \(m = \langle s\rangle\) : elle vaut 0 si les orientations se compensent, \(\pm1\) si tous les spins sont alignés. Un matériau est **paramagnétique** s'il ne s'aimante qu'en présence d'un champ extérieur et perd son aimantation dès qu'on le coupe ; **ferromagnétique** s'il conserve une aimantation spontanée à champ nul, les spins voisins ayant tendance à s'aligner ; **antiferromagnétique** si les spins voisins ont tendance à s'opposer.
:::

:::box
[P] **Spins indépendants dans un champ (poly §6.1 et 6.3, p. 41–51 ; énoncé du TD3 ex. III.1)**

\(N\) particules indépendantes et discernables dont l'énergie, en présence d'un champ \(h\), passe de \(E_0\) à \(E_0 \pm \alpha h\) : deux états par particule, système canonique, \(Z = z^N\). Le poly traite le même système en microcanonique (assemblée de spins) et y montre que l'état macroscopique observé est celui qui maximise \(\ln\Omega\), que l'aimantation quasi nulle est écrasante en nombre de micro-états, et que l'entropie croît quand la température retourne des spins.
:::

:::box
[E] **Le même système vu dans deux ensembles**

En **microcanonique** on fixe l'énergie et on compte les configurations : l'aimantation observée est celle de la grande majorité des micro-états — c'est un argument de *dégénérescence* (§4.3). En **canonique** on fixe la température et on pèse les configurations par \(e^{-\beta E}\) : l'aimantation résulte d'un compromis entre l'énergie, qui aligne les spins sur le champ, et l'entropie, qui les désordonne. Les deux descriptions donnent les mêmes résultats pour un grand système — c'est exactement le contenu du §7.3. Comprendre cette équivalence est plus utile que de refaire les deux calculs.
:::

:::box
[A] **Loi de Curie, et le manque qui motive la suite**

Pour des spins indépendants, l'aimantation est une fonction *impaire* du champ, linéaire à petit champ : la susceptibilité \(\chi = \partial m/\partial h\) décroît comme \(1/T\), c'est la *loi de Curie*. Interprétation : plus il fait chaud, plus l'agitation thermique défait l'alignement, donc moins le matériau répond au champ.
Point essentiel pour la suite : sans interaction entre spins, il n'y a **jamais** d'aimantation spontanée à champ nul. C'est précisément ce manque qui oblige à introduire le modèle suivant.
:::

:::box
[P] **Le modèle en interaction (énoncé du TD4 ex. IV.3)**

\(N\) spins \(s_i \in \{-1,+1\}\) placés aux nœuds d'un réseau cubique, en interaction seulement avec leurs plus proches voisins :
\[ H[X] = J\sum_{(i,j)} s_is_j, \qquad J > 0, \]
la somme portant sur les paires de voisins. Sur un réseau cubique, **chaque site a 6 voisins** (deux par direction d'espace) ; la somme comporte donc \(3N\) termes, et chacun des 6 termes contenant un spin donné le couple à l'un de ses voisins.
:::

:::box
[E] **Définition — Approximation de champ moyen, équation d'auto-cohérence**

L'**approximation de champ moyen** consiste à remplacer, dans le calcul, les spins voisins d'un spin donné par leur valeur *moyenne* \(m\) : chaque spin ne voit alors plus ses voisins individuellement, mais un **champ effectif** produit par eux. Une **équation d'auto-cohérence** (ou self-consistante) est une équation où l'inconnue apparaît des deux côtés, parce que le champ effectif dépend lui-même de la moyenne cherchée ; on la résout comme un problème de point fixe.
:::

:::box
[E] **Pourquoi on en passe par là, et comment on conclut**

Le problème exact est insoluble parce que les spins sont *couplés* : l'énergie contient des produits de deux variables, l'exponentielle ne se scinde plus, \(Z\) ne se factorise pas et toute l'étape 5.5 tombe — il reste \(2^N\) termes.
**Le geste du champ moyen.** On isole les termes de \(H\) contenant un spin donné \(s_i\) : ils valent \(s_i\) multiplié par \(J\) fois la somme de ses 6 voisins. En remplaçant chaque voisin par \(m\), ce terme devient \(6Jm\,s_i\), c'est-à-dire une énergie **linéaire** en \(s_i\). Et c'est là qu'est l'idée : \(6Jm\) joue exactement le rôle du champ \(h\) du §7.2 précédent. On est donc retombé sur le système à deux niveaux du TD3 ex. III.1, avec un champ qu'on fabrique soi-même — d'où la probabilité que l'énoncé donne, une exponentielle en \(s_i\) divisée par la somme des deux exponentielles possibles, ce dénominateur étant la fonction de partition \(z\) d'un spin unique.
**Mais ce champ dépend de \(m\)**, qui est justement la moyenne cherchée : on obtient une équation d'auto-cohérence de la forme \(m = \tanh(am)\), où \(a\) regroupe le nombre de voisins, la constante de couplage et \(\beta\).
:::

:::box
[E] **Définition — Transition de phase, température critique**

Une **transition de phase** est un changement qualitatif de l'état d'équilibre quand on fait varier un paramètre (ici la température) : apparition ou disparition d'un ordre. La **température critique** \(T_c\) est la valeur à laquelle ce changement se produit. On parle de **brisure de symétrie** quand le système choisit l'une de deux solutions symétriques, alors que rien dans les équations ne privilégiait l'une ou l'autre.
:::

:::box
[E] **Méthode de discussion d'une équation d'auto-cohérence**

On cherche les intersections des courbes \(y = m\) et \(y = \tanh(am)\) :
- \(m = 0\) est *toujours* solution ;
- la pente de \(\tanh(am)\) en 0 vaut \(a\) : si \(a < 1\), la droite est au-dessus et \(m = 0\) est la seule solution — phase désordonnée ; si \(a > 1\), deux solutions symétriques non nulles apparaissent — phase ordonnée, aimantation spontanée ;
- la valeur \(a = 1\) définit la **température critique** \(T_c\) : c'est une transition de phase, et c'est le résultat que le champ moyen est fait pour produire.

Une discussion complète vérifie ensuite quelles solutions sont *stables*, c'est-à-dire lesquelles minimisent l'énergie libre (§7.3).
:::

[[sim:champmoyen]]

:::box
**Points de vigilance**

Deux points de calcul sur cet exercice. **Le signe** : le poids de Boltzmann est \(e^{-\beta E}\), donc avec \(H = J\sum s_is_j\) il faut s'attendre à un exposant négatif ; l'énoncé écrit un exposant positif, ce qui suppose une convention à expliciter avant de dériver quoi que ce soit. **Le double comptage** : si l'on somme sur les \(N\) spins l'énergie vue par chacun, chaque paire est comptée deux fois, d'où un facteur \(\frac12\) pour l'énergie totale — facteur qui n'existe pas quand on regarde un seul spin.
:::

:::box
[A] **Deux remarques critiques**

**(1) Signe de \(J\) et nom du phénomène.** Avec \(H = J\sum s_is_j\) et \(J > 0\), le produit \(s_is_j\) vaut \(-1\) quand les voisins sont antiparallèles : l'énergie est donc abaissée par l'anti-alignement, c'est de l'antiferromagnétisme, d'où le titre de l'exercice. Or un traitement de champ moyen à une *seule* aimantation \(m\) décrit plutôt la brisure de symétrie de type ferromagnétique ; la description propre d'un antiferromagnétique demande *deux* sous-réseaux avec \(m_A = -m_B\). L'énoncé simplifie ce point : c'est la question à poser en séance.
**(2) Ce que le champ moyen perd.** Il néglige les corrélations entre voisins et surestime l'ordre : il prédit une transition de phase même en dimension 1, où l'on sait qu'il n'y en a pas. Il donne la bonne *allure* du phénomène, pas les bons exposants critiques. C'est une approximation de référence, pas une solution exacte.
:::

### 7.3 Variable interne : pourquoi l'équilibre est là plutôt qu'ailleurs

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Isolé : l'équilibre maximise \(S\). À \(T\) fixée : il minimise \(F=E-TS\).
- La largeur du pic de probabilité autour du minimum donne les fluctuations (dérivée seconde).
- **Comment l'interpréter :** à \(T\) fixée, le système fait un compromis entre basse énergie (ordre) et grande entropie (désordre) : à froid l'énergie gagne, à chaud l'entropie.
:::

:::box
[E] **Définition — Variable interne**

Une **variable interne** est une grandeur macroscopique dont la valeur n'est pas imposée de l'extérieur et peut se répartir librement à l'intérieur du système : l'énergie d'une moitié du système, l'aimantation, le nombre de particules dans un compartiment, le degré d'avancement d'une réaction. On regroupe alors les micro-états par valeur de cette variable, et on cherche la valeur la plus probable.
:::

:::box
[P] **Version microcanonique (poly §7.1.2, p. 54–56)**

Un système isolé est coupé en deux sous-systèmes \(A\) et \(B\) qui échangent une grandeur extensive ; \(E_A\) est la variable interne. Comme \(\Omega_{\text{contraint}} = \Omega_A\Omega_B\), on a \(S_{\text{contraint}}(E_A) = S_A(E_A) + S_B(E - E_A)\) et
\[ \ln\big(\Pr(E_A)\big) \sim \frac{1}{k_B}\big[S_{\text{contraint}}(E_A) - S_{\text{libre}}\big]. \]
La valeur la plus probable *maximise* donc \(S_{\text{contraint}}\), ce qui s'écrit \(\partial S_A/\partial E_A = \partial S_B/\partial E_B\), soit \(T_A = T_B\). Un développement à l'ordre 2 autour du maximum donne une *gaussienne*, de variance \(\sigma_E^2 = -k_B\big/\big(\partial^2S_A/\partial E_A^2 + \partial^2S_B/\partial E_B^2\big)\).
:::

:::box
[P] **Version canonique (poly §9.2.1, p. 73–74)**

À température fixée, \(\ln\Pr(E) = -\beta\big[E - TS(E) + k_BT\ln Z\big]\) : l'énergie la plus probable est celle qui **minimise** \(E - TS(E)\), c'est-à-dire l'énergie libre. Et à l'équilibre, \(F = -k_BT\ln Z\).
:::

:::box
[E] **Le schéma général, qui est celui du TD4 ex. IV.4**

Soit une variable interne \(x\). On regroupe les micro-états par valeur de \(x\), on définit l'énergie libre *contrainte* \(F_\beta(x)\) du sous-ensemble correspondant, et la probabilité d'observer \(x\) s'écrit \(\Pr(x) = \exp\big[\beta\big(F_\beta - F_\beta(x)\big)\big]\). Comme \(\beta\) est grand devant l'inverse des écarts d'énergie macroscopiques, cette exponentielle est extrêmement piquée : la valeur observée est celle qui *minimise* \(F_\beta(x)\).
Trois lectures du même fait :
- système isolé : l'équilibre **maximise l'entropie** ;
- système à \(T\) fixée : l'équilibre **minimise l'énergie libre** \(F = E - TS\) ;
- la largeur du pic autour du minimum donne les **fluctuations**, et se lit sur la dérivée seconde.

Le compromis se lit directement dans \(F = E - TS\) : à basse température le terme \(E\) domine et le système s'ordonne ; à haute température le terme \(-TS\) domine et il se désordonne. C'est l'explication, en une ligne, de la transition de phase du §7.2.
:::

[[sim:psvarint]]

:::box
[A] **Pourquoi c'est le résultat le plus réutilisable du cours**

C'est le principe qui justifie, bien au-delà de la physique statistique : la minimisation de l'énergie potentielle en mécanique des structures (le cas \(T = 0\)), les critères d'équilibre de phases et de réactions en génie des procédés, les méthodes variationnelles et les formulations énergétiques des éléments finis. À chaque fois le même geste : écrire une fonctionnelle, la minimiser sur une variable interne, discuter la stabilité par la dérivée seconde.
:::

:::metier
- **Maxwell et les échanges en façade.** La distribution des vitesses des molécules d'air est à la base de la conductivité des gaz et des lames d'air dans les vitrages et les isolants : c'est pourquoi un gaz lourd (argon, krypton) isole mieux qu'un gaz léger dans un double vitrage, ses molécules étant plus lentes à température égale.
- **Champ moyen et modèles réduits.** Remplacer des voisins par leur moyenne est le geste de base de nombreuses méthodes d'ingénierie : homogénéisation des matériaux composites, modèles nodaux de bâtiment où une pièce entière est représentée par une seule température. Et l'équation d'auto-cohérence se résout par point fixe, comme un couplage thermique-aéraulique itératif dans un logiciel de simulation.
:::

> ***Ce qui manque maintenant.*** *Tout ce qui précède suppose un nombre de particules* fixé. *Or, pour traiter un gaz quantique, on veut regarder chaque état quantique à une particule — chaque « mode » — comme un petit système à part. Mais ces modes s'échangent des particules : à \(N\) total fixé ils restent couplés par la contrainte \(\sum_X n_X = N\), et \(Z\) ne se factorise plus. Il faut donc un ensemble où le nombre de particules est libre.*

## 8. Ouvrir le système : grand canonique et statistiques quantiques

:::box
**Repères**

**D'où l'on vient.** Canonique : \(T\) imposée, \(N\) fixé.
**La question de cette étape.** Que devient la théorie quand le système échange aussi des particules, et qu'en déduit-on pour les fermions et les bosons ?
**Ce qu'on en ressort.** La loi grand canonique, la factorisation sur les modes, Fermi–Dirac et Bose–Einstein, la limite classique et les fluctuations de \(N\).
**TD concerné.** TD5 en entier.
:::

### 8.1 La loi grand canonique

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Grand canonique : \(T,V,\mu\) fixés, \(P(\sigma)=e^{-\beta(E_\sigma-\mu N_\sigma)}/\Xi\).
- \(\langle N\rangle=\frac1\beta\partial_\mu\ln\Xi\), \(J=-PV\).
- On change d'ensemble pour que chaque mode devienne un système indépendant.
- **Comment l'interpréter :** \(\mu\) est le « prix d'entrée » d'une particule ; le réservoir l'impose, et c'est \(N\) qui fluctue.
:::

:::box
[E] **Définition — Ensemble grand canonique**

L'**ensemble grand canonique** décrit un système de volume fixé en contact avec un réservoir qui lui fournit température *et* particules : la paroi est diatherme, fixe et *perméable*. Sont donc fixés \(T\), \(V\) et \(\mu\) — le potentiel chimique imposé par le réservoir — tandis que \(E\) *et* \(N\) fluctuent tous les deux.
:::

:::box
[P] **Loi et grand potentiel (poly §10.1, p. 79–80)**

\[ P(\sigma) = \frac{1}{\Xi}\,e^{-\beta(E_\sigma - \mu N_\sigma)}, \qquad \Xi(T,\mu,V) = \sum_\sigma e^{-\beta(E_\sigma - \mu N_\sigma)}, \]
\(\Xi\) étant la **grande fonction de partition**. On en tire
\[ \langle E\rangle - \mu\langle N\rangle = -\frac{\partial\ln\Xi}{\partial\beta}, \qquad \langle N\rangle = \frac{1}{\beta}\frac{\partial\ln\Xi}{\partial\mu}, \]
et le **grand potentiel** \(J = -k_BT\ln\Xi = F - \mu N\), avec \(\mathrm{d}J = -S\mathrm{d}T - P\mathrm{d}V - N\mathrm{d}\mu\), donc \(S = -\partial J/\partial T\), \(P = -\partial J/\partial V\), \(N = -\partial J/\partial\mu\). Comme \(J\) est extensive et ne dépend que de \(V\) (extensif), \(T\) et \(\mu\) (intensifs), elle lui est proportionnelle, d'où
\[ \boxed{J = -PV \qquad\text{soit}\qquad \ln\Xi = \frac{PV}{k_BT}} \]
:::

:::box
[E] **Lire \(\mu\), et répondre à la question « pourquoi pas le canonique ? »**

Le facteur \(e^{-\beta(E-\mu N)}\) se lit comme le facteur de Boltzmann usuel, corrigé d'un « prix d'entrée » \(\mu\) par particule : \(\mu\) est l'énergie à payer au réservoir pour ajouter une particule. Un \(\mu\) élevé favorise les micro-états peuplés.
**Pourquoi changer d'ensemble**, alors que le canonique suffisait jusqu'ici ? Parce qu'en physique quantique on veut traiter chaque *mode* comme un petit système indépendant. À \(N\) total fixé, les modes sont couplés par la contrainte \(\sum_X n_X = N\) — si un mode se remplit, les autres doivent se vider — et \(Z\) ne se factorise pas. En relâchant \(N\) et en fixant \(\mu\), la contrainte disparaît et \(\Xi\) se factorise mode par mode. C'est tout l'intérêt de l'ensemble, et la réponse attendue à la question correspondante du TD5.
:::

### 8.2 Factorisation sur les modes

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- \(\Xi=\prod_X\xi_X\) : on traite chaque mode seul, \(\overline{n_X}=\frac1\beta\partial_\mu\ln\xi_X\).
- **Comment l'interpréter :** chaque mode se comporte comme un petit système indépendant échangeant des particules avec le réservoir.
:::

:::box
[E] **Définition — Mode, nombre d'occupation**

Un **mode** (ou état à une particule) est un état quantique individuel accessible, d'énergie \(\epsilon_X\) : une orbitale, une onde stationnaire dans une boîte. Le **nombre d'occupation** \(n_X\) est le nombre de particules qui se trouvent dans ce mode. Un micro-état du système entier est la donnée de tous les nombres d'occupation \((n_1, n_2, \dots)\) — c'est un changement de point de vue : on ne numérote plus les particules, on compte combien il y en a dans chaque case.
:::

:::box
[P] **Résultats (poly §10.2, p. 81)**

Pour des particules sans interaction, \(N_\sigma = \sum_X n_X\) et \(E_\sigma = \sum_X n_X\epsilon_X\), donc
\[ \Xi = \prod_X\xi_X, \qquad \xi_X = \sum_{n_X} e^{-\beta(\epsilon_X - \mu)n_X}, \qquad P(n_X) = \frac{1}{\xi_X}e^{-\beta(\epsilon_X-\mu)n_X}, \qquad \overline{n_X} = \frac{1}{\beta}\frac{\partial\ln\xi_X}{\partial\mu}, \]

puis \(N = \sum_X\overline{n_X}\), \(E = \sum_X\overline{n_X}\,\epsilon_X\) et \(\dfrac{PV}{k_BT} = \sum_X\ln\xi_X\).
:::

:::box
[E] **Le point conceptuel**

Ce n'est pas seulement le dénominateur qui se factorise, mais aussi le numérateur de la probabilité : les modes deviennent *statistiquement indépendants*. C'est ce qui autorise à écrire la loi d'un seul mode et à en déduire son occupation moyenne sans jamais revenir au système complet. On est passé d'un problème à \(N\) particules couplées à une collection de problèmes à une variable — exactement ce que faisait \(Z = z^N\) à l'étape 5.5, mais cette fois mode par mode et non particule par particule.
:::

### 8.3 Fermi–Dirac et Bose–Einstein

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Fermions : \(n\in\{0,1\}\), \(\overline n=1/(e^{\beta(\epsilon-\mu)}+1)\), vaut 1/2 en \(\epsilon=\mu\), marche d'escalier à \(T\to0\).
- Bosons : \(\overline n=1/(e^{\beta(\epsilon-\mu)}-1)\) ; il faut \(\mu<\) niveau fondamental, sinon divergence (condensation).
- **Comment l'interpréter :** fermions : au plus une particule par état (Pauli). Bosons : ils peuvent s'accumuler sans limite dans le même état.
:::

:::box
[E] **Définition — Fermion, boson, principe de Pauli**

Un **fermion** est une particule qui obéit au **principe d'exclusion de Pauli** : deux fermions identiques ne peuvent pas occuper le même état quantique, donc \(n_X \in \{0,1\}\). Un **boson** n'a pas cette contrainte : \(n_X\) peut être n'importe quel entier positif. D'après le poly (p. 82), électrons, protons et neutrons sont des fermions de spin 1/2 ; une particule composite est un fermion si elle associe un nombre impair de fermions élémentaires (³He) et un boson sinon (⁴He).
:::

:::box
[P] **Les deux statistiques (poly §10.3, p. 82 ; rappels de l'énoncé du TD5)**

Fermions : \(\xi_X^F = 1 + e^{-\beta(\epsilon_X-\mu)}\), \(\quad\overline{n_X}^F = \dfrac{1}{1 + e^{\beta(\epsilon_X-\mu)}}\).
Bosons : \(\xi_X^B = \dfrac{1}{1 - e^{-\beta(\epsilon_X-\mu)}}\), \(\quad\overline{n_X}^B = \dfrac{1}{e^{\beta(\epsilon_X-\mu)} - 1}\).
Écriture compacte : \(\ln\xi_X^{F/B} = \pm\ln\big(1 \pm e^{-\beta(\epsilon_X-\mu)}\big)\) et \(\overline{n_X} = \dfrac{1}{e^{\beta(\epsilon_X-\mu)} \pm 1}\), le signe \(+\) valant pour les fermions.
:::

:::box
[E] **D'où viennent ces deux formules, et où est la contrainte sur \(\mu\)**

Les deux \(\xi_X\) sont la *même* somme \(\sum_n e^{-\beta(\epsilon_X-\mu)n}\), évaluée sur deux ensembles d'indices différents : \(n \in \{0,1\}\) donne une somme à deux termes, \(n \in \mathbb{N}\) donne une série géométrique de raison \(q = e^{-\beta(\epsilon_X-\mu)}\) (§6.1, cas 2). **Toute la physique de Pauli tient dans le domaine de sommation.**
- **Bosons** : la série ne converge que si \(q < 1\), donc \(\epsilon_X > \mu\) pour *tous* les modes : \(\mu\) doit rester inférieur à l'énergie du niveau fondamental. Quand \(\mu\) s'en approche, l'occupation du fondamental diverge : c'est la **condensation de Bose–Einstein**, l'accumulation macroscopique de particules dans un seul état.
- **Fermions** : la somme est finie, elle converge toujours, aucune contrainte sur \(\mu\). À \(T \to 0\), \(\overline{n_X}\) tend vers une marche d'escalier : tous les états sous \(\mu\) sont occupés, tous ceux au-dessus sont vides. Cette valeur de \(\mu\) à température nulle s'appelle l'**énergie de Fermi**.

**Pour tracer l'allure** demandée par l'énoncé, trois éléments suffisent : la valeur en \(\epsilon_X = \mu\) (soit 1/2 pour les fermions), les limites \(\epsilon_X \to \pm\infty\) (en fermions \(\overline{n}\) est bornée par 1 ; en bosons elle diverge quand \(\epsilon_X \to \mu^+\)), et l'effet de la température, qui n'intervient que par l'échelle \(k_BT\) sur laquelle la courbe s'adoucit autour de \(\mu\).
:::

[[sim:psbose]]

[[sim:fdbe]]

:::box
[A] **Les allures à savoir tracer en copie**

- **Fermi-Dirac**, n̄ en fonction de ε : plateau à 1 sous μ, chute autour de μ, tend vers 0 au-dessus. Point obligatoire : \(\overline n=1/2\) en \(\epsilon=\mu\). À \(T=0\) : marche d'escalier (états pleins jusqu'à l'énergie de Fermi). Quand \(T\) augmente, la marche s'adoucit sur une largeur de quelques \(k_BT\) autour de \(\mu\) ; la courbe reste symétrique par rapport au point \((\mu, 1/2)\) et ne dépasse jamais 1 (Pauli).
- **Bose-Einstein**, n̄ en fonction de ε (pour \(\epsilon>\mu\)) : décroissante, sans borne, asymptote verticale en \(\epsilon=\mu\). Comme les états commencent à \(\epsilon_0\), il faut \(\mu<\epsilon_0\) ; quand \(\mu\to\epsilon_0^-\), le fondamental se peuple massivement (condensation).
- **Comparaison** à même \(\epsilon-\mu\) : \(\overline n_{FD}<\overline n_{MB}<\overline n_{BE}\). Les trois se confondent pour \(\epsilon-\mu\gg k_BT\), où \(\overline n\approx e^{-\beta(\epsilon-\mu)}\ll1\) : c'est la limite classique du §8.4.
:::

[[sim:psallure]]

### 8.4 La limite classique

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- Limite classique : \(e^{-\beta\mu}\gg1\) ⇒ \(\overline n\approx e^{-\beta(\epsilon-\mu)}\) (Maxwell-Boltzmann).
- Critère pratique : \(n\lambda^3\ll1\) (particules plus espacées que leur longueur d'onde thermique).
- **Comment l'interpréter :** \(n\lambda^3\ll1\) = les particules sont bien plus espacées que leur taille quantique : l'indiscernabilité ne joue pas, le classique suffit.
:::

:::box
[E] **Définition — Longueur d'onde thermique (maille quantique)**

La **longueur d'onde thermique** \(\lambda\) est l'extension quantique typique d'une particule à la température \(T\) : plus il fait froid, plus elle est grande. Le poly l'appelle « maille quantique » et montre que la fonction de partition à une particule d'un gaz libre s'écrit \(z = V/\lambda^3\), c'est-à-dire le nombre de « cases » de taille \(\lambda^3\) qui tiennent dans le volume.
:::

:::box
[P] **Condition et conséquences (poly §10.4, p. 82–83)**

On ne distingue plus fermions et bosons quand le \(\pm1\) du dénominateur devient négligeable, c'est-à-dire quand
\[ e^{-\beta\mu} \gg 1 \qquad\Longrightarrow\qquad \overline{n_X} \approx e^{-\beta(\epsilon_X-\mu)} = e^{\beta\mu}e^{-\beta\epsilon_X}, \]
qui est la **statistique de Maxwell–Boltzmann**. En reportant dans \(N = \sum\overline{n_X}\) et \(PV/k_BT = \sum\ln\xi_X\), on retrouve la loi des gaz parfaits et \(z = \sum_X e^{-\beta\epsilon_X} = V/\lambda^3\). La relation classique entre \(N\) et \(\mu\) devient \(\mu = k_BT\ln(n\lambda^3)\) avec \(n = N/V\), et la condition \(e^{-\beta\mu} \gg 1\) équivaut à
\[ \boxed{n\lambda^3 \ll 1} \]
qui est aussi la condition de validité de la correction \(1/N!\) de l'étape 4.6.
:::

:::box
[E] **Lire la condition \(n\lambda^3 \ll 1\)**

\(\lambda\) est l'extension quantique d'une particule ; \(n^{-1/3}\) est la distance moyenne entre particules. La condition dit donc : **les particules sont beaucoup plus éloignées que leur propre étendue quantique, elles ne se recouvrent pas.** Leur indiscernabilité n'a alors aucune conséquence observable, et toutes les occupations moyennes sont très petites devant 1 — chaque mode est soit vide, soit occupé une fois, de sorte que fermions et bosons ne peuvent pas se distinguer.
Le régime quantique commence quand \(n\lambda^3 \sim 1\), c'est-à-dire à basse température ou à forte densité ; et comme \(\lambda\) croît quand \(T\) décroît, « froid » et « dense » jouent le même rôle.
:::

[[sim:pslambda]]

### 8.5 Fluctuations du nombre de particules

:::box
**À retenir** · *l'essentiel de cette partie, repris de ton texte*
- \((\Delta N)^2=\frac1\beta\partial N/\partial\mu\).
- Fermions : fluctuations réduites \(\overline n(1-\overline n)\). Classique : \(\overline n\) (Poisson). Bosons : augmentées \(\overline n(1+\overline n)\).
- **Comment l'interpréter :** fermions : l'exclusion lisse les fluctuations ; bosons : ils « s'attirent » statistiquement ; classique : particules placées indépendamment (Poisson).
:::

:::box
[P] **Formule (énoncé du TD5, partie III)**

\[ (\Delta N)^2 = \frac{1}{\beta}\frac{\partial N}{\partial\mu}, \]
analogue exact, pour le couple \((N,\mu)\), de \(\mathrm{Var}(E) = -\partial\langle E\rangle/\partial\beta\) pour le couple \((E,\beta)\) en canonique.
:::

:::box
[E] **Ce que disent les trois résultats attendus**

En dérivant \(N = \sum_X\overline{n_X}\) par rapport à \(\mu\), on obtient une somme sur les modes de termes qui s'expriment avec les \(\overline{n_X}\) eux-mêmes, d'où trois lectures :
- **fermions** : les fluctuations sont *réduites* par rapport au cas classique, parce que l'exclusion interdit d'empiler les particules — un mode déjà occupé ne peut rien accueillir de plus ;
- **bosons** : elles sont *augmentées*, l'occupation d'un mode n'étant pas bornée ; les bosons « s'attirent » statistiquement ;
- **Maxwell–Boltzmann** : \((\Delta N)^2 = N\), signature d'une loi de Poisson, c'est-à-dire de particules qui se placent indépendamment les unes des autres.
:::

[[sim:psfano]]

:::box
[A] **Pourquoi c'est mesurable**

Le rapport \((\Delta N)^2/N\) s'appelle le *facteur de Fano* : il vaut 1 pour une source classique, est inférieur à 1 pour des électrons dans un conducteur (bruit de grenaille réduit) et supérieur à 1 pour des photons thermiques. Ces écarts se mesurent en optique quantique et en nanoélectronique : les statistiques quantiques se lisent dans le bruit d'un signal.
:::

:::metier
- **Les statistiques quantiques derrière les matériaux énergétiques.** Fermi-Dirac décrit les électrons dans les semi-conducteurs : c'est la base du rendement des cellules photovoltaïques et des capteurs de température électroniques. Bose-Einstein, appliquée aux photons, donne la loi de Planck, donc le rayonnement thermique des parois et des vitrages à faible émissivité.
- **Ouvrir un système, c'est ce que fait une simulation de bâtiment.** Une zone ventilée échange à la fois énergie et matière (air, vapeur d'eau) avec l'extérieur : le cadre grand canonique, où le nombre de particules fluctue, est l'analogue statistique d'un volume de contrôle ouvert.
:::

> ***Ce qui manque maintenant.*** *Le parcours est terminé. Il ne reste qu'à ranger : voir les trois ensembles côte à côte, rassembler les outils de calcul, et savoir quoi réviser pour quel TD.*

## 9. Récapitulatifs

:::box
**Repères**

**Ce que contient cette étape.** Le tableau des trois ensembles, la fiche de calcul transversale, les constantes, et la check-list de révision TD par TD. Les deux annexes qui suivent traitent deux points techniques à part.
:::

### 9.1 Les trois ensembles en un tableau

[P] [E] *(synthèse que j'ai mise en tableau à partir des chapitres 6, 9 et 10)*

| Ensemble | Ce qui est fixé | Loi de probabilité | Fonction de partition | Potentiel |
|---|---|---|---|---|
| Microcanonique | \(E, V, N\) (isolé) | \(P(\sigma) = 1/\Omega\) (équiprobabilité) | \(\Omega(E,V,N)\) | \(S = k_B\ln\Omega\), maximale à l'équilibre |
| Canonique | \(T, V, N\) (thermostat) | \(P(\sigma) = \frac{1}{Z}e^{-\beta E_\sigma}\) | \(Z = \sum_\sigma e^{-\beta E_\sigma}\) | \(F = -k_BT\ln Z\), minimale à l'équilibre |
| Grand canonique | \(T, V, \mu\) (réservoir) | \(P(\sigma) = \frac{1}{\Xi}e^{-\beta(E_\sigma-\mu N_\sigma)}\) | \(\Xi = \sum_\sigma e^{-\beta(E_\sigma-\mu N_\sigma)}\) | \(J = -k_BT\ln\Xi = F - \mu N = -PV\) |

:::box
[E] **La règle commune aux trois**

(i) Identifier ce que l'extérieur impose et ce qui fluctue — c'est-à-dire lire les parois (§4.1) ; (ii) écrire la loi de probabilité correspondante ; (iii) calculer la fonction de partition, qui n'est que la constante de normalisation ; (iv) dériver son logarithme par rapport aux paramètres (\(\beta\), \(\mu\), \(V\)) pour obtenir moyennes et fluctuations ; (v) identifier le potentiel thermodynamique, extrémal à l'équilibre. Les trois ensembles donnent les mêmes résultats pour un grand système : les fluctuations relatives étant en \(1/\sqrt{N}\), fixer \(E\) ou fixer \(T\) revient au même.
:::

### 9.2 Fiche de calcul transversale

:::box
[E] **Les formules qui reviennent dans tous les TD**

**Sommes.** \(\displaystyle\sum_{n\ge0}q^n = \frac{1}{1-q}\) (\(|q| < 1\)) ; \(\displaystyle\sum_{n\ge1}q^n = \frac{q}{1-q}\) ; \(\displaystyle\sum_{n\ge0}nq^n = \frac{q}{(1-q)^2}\), obtenue en dérivant la première par rapport à \(q\).
**Intégrales.** \(\displaystyle\int_{-\infty}^{+\infty}e^{-u^2/(2a^2)}\mathrm{d}u = a\sqrt{2\pi}\) ; \(\displaystyle\int_{-\infty}^{+\infty}u^2e^{-u^2/(2a^2)}\mathrm{d}u = a^3\sqrt{2\pi}\) ; \(\displaystyle\int_{\mathbb{R}}e^{-\alpha u^2}\mathrm{d}u = \sqrt{\pi/\alpha}\) ; \(\displaystyle\int_0^{+\infty}e^{-\alpha x}\mathrm{d}x = \frac{1}{\alpha}\) ; \(\displaystyle\int_0^{+\infty}xe^{-\alpha x}\mathrm{d}x = \frac{1}{\alpha^2}\) ; \(\displaystyle\int_0^{+\infty}x^ke^{-x}\mathrm{d}x = k!\) ; \(\displaystyle\int\frac{\mathrm{d}x}{1+x^2} = \arctan x\). Une intégrale gaussienne multidimensionnelle dont l'exposant est une somme se factorise en intégrales 1D, *si* le domaine est un pavé (annexe B).
**Développements.** \(e^x\), \(\ln(1+x)\), \(\cosh x\), \(\ln\cosh x\), \(\tanh x\) (§6.3). Stirling : \(\ln N! \simeq N\ln N - N\).
**Hyperboliques.** \(e^x + e^{-x} = 2\cosh x\), \(e^x - e^{-x} = 2\sinh x\), \(\tanh x = \sinh x/\cosh x\), \(\frac{\mathrm{d}}{\mathrm{d}x}\ln\cosh x = \tanh x\), \(\tanh' = 1 - \tanh^2\).
**Passages \(\beta \leftrightarrow T\).** \(\beta = 1/k_BT\), \(\dfrac{\mathrm{d}\beta}{\mathrm{d}T} = -\dfrac{1}{k_BT^2}\), \(\dfrac{\partial}{\partial\beta} = -k_BT^2\dfrac{\partial}{\partial T}\). Attention : \(\beta \to \infty\) correspond à \(T \to 0\).
**Dérivées de puissances.** \((g^n)' = ng^{n-1}g'\) ; \((g^n)'' = n(n-1)g^{n-2}(g')^2 + ng^{n-1}g''\), évaluées en \(\nu = 0\) où \(g(0) = 1\).
:::

:::box
[A] **Constantes et ordres de grandeur (valeurs que j'ai rassemblées)**

\(k_B = 1{,}38\cdot10^{-23}\) J/K ; \(N_A \approx 6{,}02\cdot10^{23}\) mol⁻¹ ; \(R = N_Ak_B \approx 8{,}31\) J/(mol·K) ; \(h = 6{,}63\cdot10^{-34}\) J·s ; 1 eV = \(1{,}60\cdot10^{-19}\) J.
À 300 K : \(k_BT \approx 4{,}1\cdot10^{-21}\) J ≈ 1/40 eV ; \(RT \approx 2{,}5\) kJ/mol.
Fluctuation relative d'énergie pour une mole : de l'ordre de \(1/\sqrt{N_A} \approx 10^{-12}\).
:::

### 9.3 Check-list de révision, TD par TD

:::box
[E] **Ce qu'il faut savoir refaire sans regarder**

**TD1** *(étapes 1 et 2, annexe A).* Écrire une loi discrète avec des Dirac et donner sa fonction caractéristique ; retrouver \(\langle X\rangle\) et \(\mathrm{Var}\,X\) à partir de \(\varphi\) ; dériver deux fois \(g(\nu)^n\) ; énoncer le TCL avec *toutes* ses hypothèses et dire où sert la variance finie ; décider, à partir de la décroissance d'une densité, si ses moments existent ; énoncer la formule des probabilités totales et l'hypothèse de partition.
**TD2** *(étapes 3 et 5, annexe B).* Relier \(t = n\tau\), \(v = m/\tau\), \(\chi^2 = \sigma^2/\tau\) et dire pourquoi ces combinaisons ; écrire l'équation de diffusion et nommer ses deux termes ; dire en une phrase ce qu'est \(G\) et donner ses trois lectures ; vérifier la normalisation de \(G\) par séparation des variables ; justifier \(P[\mathbf{r},t\,|\,\mathbf{r}_0,t_0] = G(\mathbf{r}-\mathbf{r}_0, t-t_0)\) par homogénéité et stationnarité ; écrire la loi de Gibbs, dire ce qu'est \(Z\), et énoncer la formule des probabilités totales.
**TD3** *(étapes 5 et 6).* Calculer un \(z\) dans les trois géométries d'états ; passer de \(z\) à \(Z\) pour \(N\) particules discernables et dire pourquoi ; retrouver \(F\), \(U\), \(S\) à partir de \(\ln Z\) ; faire un DL à petit champ et lire la parité ; raconter les limites \(k_BT \ll \Delta E\) et \(k_BT \gg \Delta E\) pour \(U\), \(\mathrm{Var}(E)\) et \(S\).
**TD4** *(étapes 1.5, 5.4 et 7).* Factoriser une gaussienne multidimensionnelle et marginaliser ; transporter un écart type par un changement de variable affine ; établir \(\langle E\rangle = -\partial_\beta\ln Z\) et \(\mathrm{Var}(E) = k_BT^2C_V\) ; mener une discussion graphique d'équation d'auto-cohérence ; énoncer le principe de minimisation de l'énergie libre sur une variable interne.
**TD5** *(étape 8, après relecture des étapes 4 et 5).* Dire pourquoi on passe au grand canonique ; écrire \(\Xi\), \(J\), et les dérivées donnant \(N\) et \(E\) ; factoriser sur les modes ; retrouver \(\xi_X\) pour fermions et bosons à partir du domaine de sommation ; énoncer la contrainte sur \(\mu\) pour les bosons ; écrire la condition de limite classique et la traduire en \(n\lambda^3 \ll 1\) ; interpréter les trois régimes de fluctuation de \(N\).
:::

:::box
[A] **Le fil, en une phrase**

Si tu ne devais retenir qu'une chose de ces cinq TD : **toute la physique statistique consiste à écrire une loi de probabilité sur les micro-états, à en calculer la constante de normalisation, puis à dériver son logarithme.** Le reste — microcanonique, canonique, grand canonique, Fermi, Bose — n'est que le choix de ce que l'extérieur impose et de l'ensemble sur lequel on somme.
:::

## Annexe A — Comment sait-on si le TCL s'applique ?

:::box
**Repères**

**À rattacher à l'étape 2.4.** Le corps du cours dit ce qui se passe quand la variance est infinie, mais pas comment on reconnaît qu'on y est. Voici les deux critères analytiques, ceux qu'on applique quand l'énoncé fournit une densité ou une fonction caractéristique — la situation de tous les exercices.
:::

### A.1 Si tu as la densité : regarde sa décroissance à l'infini

:::box
[E] **Le critère exact**

Le TCL exige une variance finie : on teste donc la convergence de \(\int x^2P(x)\mathrm{d}x\) aux bornes infinies.
- **Décroissance exponentielle** (\(e^{-|x|}\), gaussienne) ou **support borné** : tous les moments existent, on est dans le TCL, rien d'autre à vérifier.
- **Décroissance en puissance** : écris \(P(x) \sim C/|x|^{1+\alpha}\) quand \(|x| \to \infty\). Ce \(\alpha\) est l'**indice de queue**, et il décide de tout. Par la règle de Riemann appliquée à \(\int^\infty x^k x^{-1-\alpha}\mathrm{d}x\), qui converge si et seulement si \(1 + \alpha - k > 1\) :
\[ \boxed{\text{le moment d'ordre } k \text{ existe} \iff k < \alpha} \]
:::

| Indice \(\alpha\) | Moments | Ce qui arrive aux sommes |
|---|---|---|
| \(\alpha \ge 2\) | moyenne et variance finies | TCL : loi limite gaussienne, normalisation en \(\sqrt{n}\) |
| \(1 < \alpha < 2\) | moyenne finie, variance infinie | loi stable d'indice \(\alpha\), normalisation en \(n^{1/\alpha}\) |
| \(\alpha \le 1\) | pas même de moyenne | loi stable, et aucune loi des grands nombres |

:::box
[E] **Application à la loi de Cauchy (TD1 ex. 4, TD2 ex. II.3)**

\(P_a(x) = \dfrac{a}{\pi(x^2+a^2)}\) se comporte comme \(\dfrac{a}{\pi x^2}\) à l'infini, donc \(1 + \alpha = 2\), donc \(\boxed{\alpha = 1}\) : le cas limite où même la *moyenne* n'existe pas. C'est la raison exacte pour laquelle écrire « la moyenne est nulle par symétrie » y est une erreur et non une approximation : l'intégrale \(\int xP(x)\mathrm{d}x\) ne converge pas absolument, et la symétrie ne suffit pas à définir une moyenne qui n'existe pas.
:::

### A.2 Si tu as la fonction caractéristique : regarde son comportement en \(\nu = 0\)

C'est le critère le plus rapide, et c'est celui que demande l'exercice II.3 du TD2, où l'énoncé fournit \(\varphi\) sans fournir la densité.

:::box
[E] **Le critère**

On développe \(\varphi\) au voisinage de zéro.
- \(\varphi(\nu) = 1 - \dfrac{\sigma^2\nu^2}{2} + o(\nu^2)\), c'est-à-dire \(\varphi\) **deux fois dérivable en 0** : la variance est finie, le TCL s'applique. C'est exactement l'étape du développement à l'ordre 2 dans la démonstration de l'annexe du poly (p. 22–23).
- \(\varphi(\nu) = 1 - c|\nu|^\alpha\) avec \(\alpha < 2\) : il y a un **point anguleux en zéro**, la dérivée seconde n'existe pas, donc le moment d'ordre 2 non plus, donc pas de TCL.

**Et l'exposant du \(|\nu|\) *est* l'indice \(\alpha\).** Ainsi \(e^{-a|\nu|}\) se lit immédiatement : \(\alpha = 1\), c'est Cauchy — sans jamais revenir à la densité.
:::

:::box
[E] **Pourquoi les deux critères sont le même**

\(\varphi\) est la transformée de Fourier de \(P\). Or la régularité d'une transformée en zéro est le miroir de la décroissance de la fonction à l'infini : plus la densité traîne une queue lourde, moins sa transformée est lisse à l'origine. Le critère A.1 (décroissance de \(P\)) et le critère A.2 (régularité de \(\varphi\)) sont donc deux lectures d'un même fait, et c'est pourquoi le même \(\alpha\) apparaît des deux côtés.
:::

:::box
[A] **Quand plusieurs mécanismes se superposent : le plus petit \(\alpha\) gagne**

C'est le ressort de l'exercice II.3 du TD2. Les variables indépendantes s'additionnent, donc les fonctions caractéristiques se multiplient, et les exposants cohabitent dans un même produit — par exemple \(\varphi(\nu) = e^{-a|\nu|}\cdot e^{-L\sigma^2\nu^2/2}\). Au voisinage de zéro, \(|\nu|\) écrase \(\nu^2\) : c'est donc le terme de plus petit exposant qui fixe le comportement, et le terme gaussien devient négligeable. Traduction : **la queue la plus lourde impose sa loi à la somme**, et un seul mécanisme à variance infinie suffit à ruiner le TCL, même noyé dans un grand nombre de contributions bien élevées.
:::

:::box
**Points de vigilance**

**« Le TCL s'applique » ne veut pas dire « la gaussienne est précise pour mon \(n\) ».** Une loi très dissymétrique a une variance finie mais peut converger si lentement que l'approximation gaussienne reste inutilisable à \(n = 1000\). L'erreur d'approximation décroît en \(1/\sqrt{n}\) avec un préfacteur qui fait intervenir le moment d'ordre 3 : c'est l'inégalité de Berry–Esseen. La variance finie garantit la convergence, pas sa vitesse.
**Et ces deux critères supposent une loi écrite.** Sur des données, on n'observe pas la queue, on l'estime — et une loi à variance finie mais énorme est indiscernable d'une loi à variance infinie sur un échantillon fini.
:::


## Annexe B — Densités, mesure de référence, et le cas continu

:::box
**Repères**

**À rattacher aux étapes 5.3 et 7.1.** Le cours écrit la loi de Gibbs pour des micro-états discrets, puis l'applique telle quelle à des vitesses continues (TD4 ex. IV.1) sans signaler ce qui change. Voici ce qui manque.
:::

### B.1 Une densité n'a de sens que sous une intégrale

:::box
[E] **L'ordre d'écriture correct**

Ce qu'on calcule, ce n'est jamais une densité, c'est la **probabilité d'un événement** : \(P(A) = \int_A\rho\). La densité n'existe que sous le signe intégral — c'est pourquoi elle peut dépasser 1 sans contradiction, et c'est exactement le mode d'existence du Dirac, qui n'est défini que par ce qu'il fait à une fonction intégrée contre lui.
Pour l'indépendance des composantes de la vitesse, il faut donc partir de l'événement :
\[ P(v_x\in A,\ v_y\in B,\ v_z\in C) = \iiint_{A\times B\times C}\rho(v_x,v_y,v_z)\,\mathrm{d}v_x\mathrm{d}v_y\mathrm{d}v_z. \]
C'est *à l'intérieur* de cette intégrale qu'on voit \(\rho\) se réécrire en \(f(v_x)f(v_y)f(v_z)\), ce qui permet de scinder l'intégrale en \(P(v_x\in A)\cdot P(v_y\in B)\cdot P(v_z\in C)\). Et cette dernière ligne **est** la définition de l'indépendance : une égalité entre probabilités d'événements, pas entre densités. La factorisation de la densité n'en est que le critère commode.
De même pour la marginale : l'objet est \(P(v_z\in C) = \int_C\big[\iint_{\mathbb{R}^2}\rho\,\mathrm{d}v_x\mathrm{d}v_y\big]\mathrm{d}v_z\), et c'est en développant l'intérieur qu'apparaissent les deux intégrales valant 1.
:::

:::box
**Points de vigilance**

**Factoriser l'exponentielle est de l'algèbre ; factoriser l'intégrale est une hypothèse sur le domaine.** La séparation \(\iiint = \int\cdot\int\cdot\int\) n'est licite que parce que la région est un pavé \(A\times B\times C\) : chaque variable parcourt son intervalle indépendamment des autres. Si l'événement n'est pas un produit — « la molécule va vite », \(|\mathbf{v}| < v_{\max}\), qui est une boule — la densité reste un produit mais l'intégrale ne se scinde plus, et les composantes *ne sont plus indépendantes* : savoir que \(v_x\) est grande limite les valeurs possibles de \(v_y\).
L'indépendance demande donc deux conditions, pas une : une énergie qui se sépare **et** un domaine qui se sépare. C'est la même paire que pour la factorisation \(Z = z^N\) de l'étape 5.5 — pas d'interaction dans l'énergie, et des états de chaque particule libres indépendamment de ceux des autres.
:::

### B.2 La loi de Gibbs dans le cas continu : il manque la mesure

:::box
[E] **Ce qu'il faut ajouter quand les états sont continus**

Un point isolé a une probabilité nulle : on ne peut plus parler de « la probabilité de l'état \(X\) », seulement de celle d'un petit volume autour de \(X\). La loi s'écrit alors
\[ \mathrm{d}P(X) = \frac{1}{Z}\,e^{-\beta E(X)}\,\mathrm{d}\mu(X), \qquad Z = \int e^{-\beta E(X)}\,\mathrm{d}\mu(X). \]
La somme est devenue une intégrale, et surtout : \(e^{-\beta E}\) **n'est plus une probabilité**, c'est une densité *relativement à la mesure* \(\mathrm{d}\mu\). La structure de la loi est inchangée ; ce qui manque à l'énoncé discret, c'est \(\mathrm{d}\mu\).
:::

:::box
[E] **D'où vient \(\mathrm{d}\mu\), et pourquoi ce n'est pas un choix libre**

Pour un système mécanique, \(\mathrm{d}\mu\) est la mesure uniforme de l'espace des phases, \(\mathrm{d}^3r\,\mathrm{d}^3p\) (divisée par \(h^{3N}\) et par \(N!\), poly ch. 8). Deux raisons, l'une physique, l'autre mathématique :
- l'hypothèse d'équiprobabilité de l'étape 4.4 dit que le poids d'une cellule est proportionnel à son volume de phase ;
- le **théorème de Liouville** (étape 4.3) dit que ce volume est conservé par la dynamique : c'est donc la seule mesure qu'une évolution laisse invariante, et toute autre pondération se déformerait avec le temps, donc ne pourrait pas décrire un équilibre.

Le chapitre 5 du poly, qui a l'air d'une parenthèse de culture, est ainsi ce qui *justifie* l'écriture continue du chapitre 9.
:::

:::box
[E] **Deux contrôles qui montrent que la mesure est bien là**

**Dimensions.** \(e^{-\beta E}\) est sans dimension, alors qu'une densité en vitesse doit être en \(\mathrm{s^3/m^3}\). Dans la formule du TD4, c'est donc \(1/Z_\beta^{(3)}\) qui porte la dimension — ce qui n'arrive jamais dans le cas discret, où \(Z\) est un nombre pur.
**Le \(h^3\).** Il rend \(Z\) sans dimension, ce qui est indispensable puisqu'on en prend le logarithme pour calculer \(F\) et \(S\) : un logarithme de grandeur dimensionnée n'a pas de sens.
:::

:::box
[E] **La preuve par le changement de variables**

Passe des composantes à la norme de la vitesse. En sphériques, \(\mathrm{d}^3v = 4\pi v^2\mathrm{d}v\), et la densité de la vitesse *scalaire* devient
\[ \rho(v) = 4\pi v^2\Big(\frac{m}{2\pi k_BT}\Big)^{3/2}e^{-mv^2/2k_BT}. \]
Le \(v^2\) n'a rien de physique : c'est le jacobien, c'est-à-dire le fait qu'il y a beaucoup plus de directions disponibles pour une grande vitesse que pour une petite. Même loi de Gibbs, même exponentielle, mais la densité n'est plus l'exponentielle — et c'est pourquoi cette distribution s'annule en \(v = 0\) et passe par un maximum, alors que la densité de \(v_z\), elle, est maximale en zéro.
C'est la mécanique de l'étape 6.1 : la somme discrète devient \(\int\rho_{\text{états}}(\varepsilon)\mathrm{d}\varepsilon\), où la densité d'états pondère la mesure. Pour les composantes de la vitesse elle est constante et on l'oublie ; dans le continuum du TD3 ex. III.3, elle est écrite noir sur blanc, \(\mathrm{d}\varepsilon/A\).
:::

:::box
[A] **Le renversement final : c'est le discret qui est fondamental**

En mécanique quantique, les états d'un système confiné sont réellement dénombrables et \(Z\) est une vraie somme. Le continu est l'**approximation** classique de cette somme, valable quand les niveaux sont serrés devant \(k_BT\) ; et le \(h^3\) n'est rien d'autre que la taille d'une cellule élémentaire, c'est-à-dire le souvenir du comptage discret sous-jacent. C'est le sens du résultat du chapitre 8 : classique et quantique donnent la même chose à condition de prendre \(h\) comme unité de volume de phase. Le cas continu n'est donc pas un cas où la loi de Gibbs échoue — c'est un cas où il faut lui rappeler comment on comptait les états.
:::

## Vérification des connaissances

*QCM de fin de cours ajouté par Claude, tiré uniquement de ce cours. Ton examen demande beaucoup d'interprétation : la plupart des questions portent sur ce que veut dire un résultat, pas seulement sur la formule. Une ou plusieurs bonnes réponses par question. En dessous de 17 / 24, relis les sections des questions ratées : le bouton « Voir la réponse dans le cours » t'y emmène.*

:::qcm Vérification — Physique statistique
## Étapes 1 à 3 : probabilités, TCL, diffusion
1. Pour \(n\) variables i.i.d. de moyenne \(m\) et d'écart type \(\sigma\), la somme \(S_n\) vérifie…
a) \(\langle S_n\rangle = nm\) et \(\sigma(S_n)=\sigma\sqrt n\)
b) \(\sigma(S_n)=n\sigma\)
c) une dispersion relative qui décroît en \(1/\sqrt n\)
d) une variance qui s'additionne même sans indépendance
= a,c · La moyenne s'additionne toujours ; la variance seulement si les variables sont indépendantes.
2. Comment interpréter un résultat en \(1/\sqrt N\) pour \(10^{23}\) particules ?
a) La grandeur macroscopique est parfaitement définie, même si chaque particule est imprévisible
b) Chaque particule devient prévisible
c) Les fluctuations macroscopiques sont énormes
d) La mécanique quantique devient nécessaire
= a · C'est le fil de tout le cours.
3. Une densité de probabilité…
a) peut dépasser 1
b) a l'inverse de la dimension de \(x\)
c) donne directement \(\Pr(X=x)\)
d) se lit « par unité de \(x\) » ; seule l'aire sur un intervalle a un sens physique
= a,b,d · Pour une variable continue, on ne parle que de la probabilité d'un intervalle.
4. On trouve une densité de la forme \(C\,e^{-(\alpha x^2+\beta x)}\). Que peut-on dire ?
a) Elle est gaussienne, de variance \(1/(2\alpha)\) et de moyenne \(-\beta/(2\alpha)\)
b) Il faut d'abord calculer \(C\)
c) Ce n'est une gaussienne que si \(\beta=0\)
d) Ce n'est pas une densité
= a · On complète le carré ; inutile de calculer \(C\).
5. Quelles sont les hypothèses du théorème central limite ?
a) Indépendance
b) Même loi
c) Variance finie et \(\sigma>0\)
d) Loi de départ gaussienne
= a,b,c · Rien n'impose une loi de départ gaussienne : le TCL n'est qu'un développement à l'ordre 2 de \(\varphi\) en 0.
6. Pour une loi de Cauchy (variance infinie)…
a) la moyenne de \(n\) copies a la même loi qu'une seule copie
b) le TCL s'applique quand même
c) ce sont les rares événements énormes qui dominent
d) moyenne et écart type empiriques gardent tout leur sens
= a,c · Variance infinie : pas de TCL.
7. Avec \(\chi^2=\sigma^2/\tau\), la largeur d'un nuage de diffusion croît en \(\chi\sqrt t\). Conséquence ?
a) Doubler la distance parcourue coûte 4 fois plus de temps
b) Doubler la distance coûte 2 fois plus de temps
c) Le temps de traversée d'une épaisseur \(L\) est de l'ordre de \(L^2/\chi^2\)
d) La dérive \(vt\) et l'étalement sont la même chose
= a,c · La dérive est le déplacement d'ensemble ; l'étalement est l'incertitude qui grandit.
8. Quelles affirmations sur l'équation de diffusion sont justes ?
a) Les bosses s'aplatissent et les creux se remplissent
b) Elle n'est pas réversible en temps
c) Le laplacien compare un point à ses voisins
d) Attention aux conventions : \(\chi^2 = 2D\)
= a,b,c,d · On ne « dé-diffuse » pas : c'est l'irréversibilité.
9. La fonction de Green \(G\) de la diffusion est…
a) ce que devient un Dirac au bout du temps \(t\) : une gaussienne de largeur \(\chi\sqrt t\)
b) la densité conditionnelle de présence pour une particule partie de l'origine
c) la réponse impulsionnelle du système
d) une solution valable seulement en 1D
= a,b,c · Par linéarité, toute condition initiale se découpe en Dirac, et la solution est une somme de \(G\).
## Étapes 4 et 5 : fondations et canonique
10. Quelle association paroi → ensemble est juste ?
a) Rien ne passe → microcanonique
b) Chaleur seulement → canonique
c) Chaleur et particules → grand canonique
d) Fermé = isolé
= a,b,c · Fermé ≠ isolé. Choisir un ensemble, c'est dire ce qui est imposé (\(E\), \(T\) ou \(\mu\)) et donc ce qui fluctue.
11. La définition clé de la température est \(1/T=\partial S/\partial E\). Comment l'interpréter ?
a) Un système dont l'entropie augmente peu quand on lui donne de l'énergie est chaud
b) La température est simplement l'agitation des particules
c) Un système dont l'entropie augmente beaucoup est chaud
d) \(T\) est extensive
= a · \(T\) est intensive ; ce n'est pas « l'agitation ».
12. L'ergodicité, c'est…
a) moyenne dans le temps = moyenne sur l'ensemble des copies
b) ce qui légitime les calculs de moyennes sur des copies imaginaires
c) l'équiprobabilité des micro-états
d) l'extensivité de l'entropie
= a,b · Elle garantit que la moyenne d'ensemble est bien ce que mesure un instrument dans le temps.
13. Quelles affirmations sur l'entropie sont justes ?
a) Microcanonique : \(S=k_B\ln\Omega\)
b) En général : \(S=-k_B\sum P\ln P\)
c) Elle mesure l'information manquante sur le micro-état
d) On peut parler de l'entropie d'un micro-état
= a,b,c · On ne parle jamais de l'entropie d'un micro-état (jamais \(\sum p_is_i\)).
14. Pourquoi divise-t-on par \(N!\) pour le gaz parfait ?
a) Parce que les particules sont indiscernables : sans ce facteur, l'entropie n'est pas extensive (paradoxe de Gibbs)
b) Pour fixer la taille d'une cellule de l'espace des phases
c) Pour normaliser la gaussienne des vitesses
d) Parce que le gaz est quantique
= a · C'est \(h\) qui fixe la taille de la cellule.
15. Dans la loi de Gibbs \(P(\sigma)=e^{-\beta E_\sigma}/Z\)…
a) un état d'énergie élevée n'est pas interdit, il est exponentiellement rare
b) à froid (\(\beta\to\infty\)), tout est dans le fondamental
c) à chaud (\(\beta\to0\)), les états deviennent équiprobables
d) c'est l'énergie qui est imposée, la température fluctue
= a,b,c · En canonique, la température est imposée par le thermostat et c'est l'énergie qui fluctue.
16. \(\mathrm{Var}(E)=k_BT^2C_V\) signifie que…
a) les fluctuations spontanées d'énergie et la réponse à un chauffage sont la même chose
b) les fluctuations sont nulles en canonique
c) \(C_V\) ne dépend pas de \(T\)
d) c'est une relation de fluctuation-dissipation
= a,d · Pour \(N\) grand, la dispersion relative devient invisible, mais elle ne s'annule pas.
17. Piège : on calcule \(-k_B\sum p\ln p\) avec les probabilités d'une seule particule. On obtient…
a) \(S\), l'entropie du système
b) \(s\), l'entropie par particule
c) zéro
d) \(F/T\)
= b · Pour \(N\) particules indépendantes, \(S=Ns\) (en tenant compte du \(N!\) si elles sont indiscernables).
## Étapes 6 et 7 : faire tourner la machine
18. Tout se joue sur \(x=\Delta E/k_BT\). Quelles affirmations sont justes ?
a) \(k_BT\ll\Delta E\) : le degré de liberté est gelé dans le fondamental
b) \(k_BT\gg\Delta E\) : les états sont équiprobables (si le spectre est borné)
c) \(k_BT\sim\Delta E\) : \(C_V\) et les fluctuations sont maximales
d) \(k_BT\gg\Delta E\) : tout est gelé
= a,b,c · Toujours comparer l'énergie caractéristique à \(k_BT\).
19. Dans \(z=\sum g(E)\,e^{-\beta E}\), une énergie peu probable par état peut quand même dominer parce que…
a) son nombre d'états \(g\) est grand
b) son poids de Boltzmann est plus grand
c) \(Z\) est normalisée
d) c'est impossible
= a · La probabilité d'observer une énergie dépend du nombre d'états autant que de leur poids.
20. Gaz classique : quelles affirmations sont justes ?
a) \(v_x,v_y,v_z\) sont des gaussiennes indépendantes d'écart type \(\sqrt{k_BT/m}\)
b) Chaque direction reçoit \(\frac12k_BT\) (équipartition, obtenue et non postulée)
c) Une raie spectrale plus large indique un gaz plus chaud
d) Un atome plus lourd va plus vite à la même température
= a,b,c · Plus lourd ⇒ écart type plus petit ⇒ plus lent.
21. Champ moyen : \(m=\tanh(am)\). Quelles affirmations sont justes ?
a) \(a<1\) : seule la solution \(m=0\) existe
b) \(a>1\) : aimantation spontanée, sans champ extérieur
c) \(a=1\) correspond à la température critique
d) Le champ moyen sous-estime l'ordre
= a,b,c · Le champ moyen surestime l'ordre.
22. À température fixée, l'équilibre d'une variable interne…
a) minimise \(F=E-TS\)
b) maximise \(E\)
c) résulte d'un compromis : à froid l'énergie gagne, à chaud l'entropie
d) a des fluctuations données par la dérivée seconde au minimum
= a,c,d · Système isolé : l'équilibre maximise \(S\) ; à \(T\) fixée, il minimise \(F\).
## Étape 8 : grand canonique et statistiques quantiques
23. Fermions et bosons : quelles affirmations sont justes ?
a) Fermi–Dirac : \(\overline n\) vaut 1/2 en \(\epsilon=\mu\) et devient une marche d'escalier quand \(T\to0\)
b) Bose–Einstein : il faut \(\mu\) inférieur au niveau fondamental, sinon divergence (condensation)
c) Fluctuations : réduites pour les fermions, \(\overline n(1-\overline n)\) ; augmentées pour les bosons, \(\overline n(1+\overline n)\)
d) Plusieurs fermions peuvent occuper le même état
= a,b,c · Pauli : au plus un fermion par état. Les bosons, eux, peuvent s'accumuler.
24. Quand peut-on utiliser la limite classique (Maxwell–Boltzmann) ?
a) Quand \(n\lambda^3\ll1\) : les particules sont bien plus espacées que leur longueur d'onde thermique
b) Pour les gaz ultra-froids
c) Quand \(e^{-\beta\mu}\gg1\)
d) Toujours
= a,c · Dans ce cas, l'indiscernabilité ne joue pas. Les gaz ultra-froids sont justement le cas où l'approximation tombe.
:::
