# Chapitre 5 en profondeur : faire calculer le flambage par l'ordinateur

*Instabilités et bifurcations · compréhension profonde · et ce qu'Abaqus fait de tout cela*

:::box
**Où on va**

Les chapitres 3 et 4 ont donné des formules parce que les géométries étaient simples (sinus, rectangle). Une vraie structure (un panneau raidi, un fuselage, une coque percée) n'a pas de solution à la main. Ce chapitre montre comment l'ordinateur fait les deux calculs du cours :

- le **calcul linéaire** : la charge critique et le mode, par un problème aux valeurs propres (§ 1 à 3) ;
- le **calcul non linéaire** : la courbe complète charge-déplacement, point par point (§ 4 à 9).

Légende : [COURS] tes diapos, [EXPLICATION] développement d'un point du cours, [AJOUT] apport de ma part. Ton scan s'arrête à la diapo 20.
:::

## 1. D'abord, l'état avant flambage

[COURS] Diapos 2-3. Exemple : une plaque chargée dans son plan par \(\lambda F^0\). L'équilibre \(\delta P = 0\) se sépare en une partie « tension » (dans le plan) et une partie « flexion » (hors du plan). L'**état fondamental** est la plaque plate : \(w = 0\), \(M = 0\), \(u_\alpha = \lambda u^0_\alpha\), \(N_{\alpha\beta} = \lambda N^0_{\alpha\beta}\).

[EXPLICATION] On calcule donc d'abord, pour une charge unité, les efforts de membrane \(N^0\) qui règnent dans la structure avant tout flambage. C'est un calcul d'élasticité plane, linéaire et classique. Ces efforts sont ensuite multipliés par \(\lambda\) : toute la question est de trouver le \(\lambda\) qui fait flamber.

## 2. L'équilibre adjacent, discrétisé

[COURS] Diapo 3. On cherche un équilibre infiniment proche : \(w = w^1\), \(M = M^1\), \(u = \lambda u^0 + u^1\), \(N = \lambda N^0 + N^1\). La partie tension donne \(u^1 = 0\), \(N^1 = 0\). La partie flexion, linéarisée :
\[ \int_\omega D_{\alpha\beta\gamma\delta}K^1_{\gamma\delta}\,\delta K_{\alpha\beta}\,d\omega + \lambda\int_\omega N^0_{\alpha\beta}\,w^1_{,\alpha}\,\delta w_{,\beta}\,d\omega = 0\quad\forall\,\delta w\qquad(*) \]

[COURS] Diapos 4-5. On discrétise par éléments finis : \(w^1 = [N]\{q^e\}\) sur chaque élément, où \([N]\) contient les **fonctions de forme** (des polynômes définis par morceaux) et \(\{q^e\}\) les valeurs inconnues aux nœuds. Courbures \(\{K^1\} = [B_f]\{q^e\}\), pentes \(\{w_{,\alpha}\} = [G]\{q^e\}\), loi de flexion \([D] = \frac{Eh^3}{12(1-\nu^2)}\begin{bmatrix}1&\nu&0\\\nu&1&0\\0&0&\frac{1-\nu}{2}\end{bmatrix}\). On somme sur les éléments (l'**assemblage**), et \((*)\) devient
\[ {}^t\{\delta q\}[K_0]\{q\} + \lambda\,{}^t\{\delta q\}[K_\sigma]\{q\} = 0\ \ \forall\{\delta q\}\quad\Longrightarrow\quad\boxed{([K_0] + \lambda[K_\sigma])\{q\} = 0} \]

[AJOUT] C'est exactement la méthode de Galerkin de ton cours d'EDP (chapitre 3) : on remplace l'espace des champs par un espace de dimension finie, et la formulation faible devient un système matriciel. Ici, la formulation faible est le PPV linéarisé, et le système est un problème aux valeurs propres plutôt qu'un système \(AU = B\).

## 3. Ce que représente la rigidité géométrique

[COURS] Diapo 5. \([K_0]\) est la **matrice de rigidité élastique** (la flexion). \([K_\sigma]\) est la **matrice de rigidité géométrique** : elle représente l'apport de rigidité dû à la contrainte de membrane \(N^0\).

[AJOUT] **Image : la corde de guitare.** Une corde détendue est molle : on la pousse sans effort. Tends-la, elle devient raide latéralement, et sa note monte. Cette raideur ne vient pas du matériau mais de la **tension** : c'est une rigidité géométrique. Une compression, c'est une tension négative : elle **retire** de la raideur. Quand la compression est telle que la raideur totale \([K_0] + \lambda[K_\sigma]\) s'annule dans une direction, la structure n'offre plus de résistance à cette forme : elle flambe.

[COURS] Diapo 6. **Il y a flambage lorsque \([K_0] + \lambda[K_\sigma]\) devient singulière** : \(\det([K_0] + \lambda[K_\sigma]) = 0\). Analogie avec les vibrations, \(([K_0] - \omega^2[M])\{q\} = 0\). En vibration, \([M]\) et \([K_0]\) sont définies positives, donc toutes les valeurs propres \(\omega^2\) sont positives. En flambage, \([K_\sigma]\) ne l'est pas : on trouve des \(\lambda_i > 0\) et des \(\lambda_i < 0\).

[AJOUT] Une valeur \(\lambda < 0\) veut dire : « en **inversant** le chargement, la structure flamberait à cette intensité » (une zone tendue devient comprimée). L'analogie va plus loin : sous compression, les fréquences propres d'une structure **baissent**, et la plus basse tombe à zéro exactement à la charge critique. Une structure sur le point de flamber vibre de plus en plus lentement.

[AJOUT] **Dans Abaqus**, c'est l'étape *Buckle* (analyse de perturbation linéaire). On applique une charge de référence ; les « eigenvalues » affichées sont les multiplicateurs \(\lambda\) de cette charge, et les modes sont les vecteurs propres. Ce calcul ne dit rien de l'après-flambage ni de l'effet des défauts (chapitre 2, diapo 37) : il faut le calcul non linéaire.

## 4. Le problème non linéaire : une courbe, pas un point

[COURS] Diapos 7 à 10. En élasticité non linéaire, \(P(u,\lambda) = \int_{\Omega_0}\frac12\gamma:D:\gamma\,d\Omega_0 - \lambda P_d(u)\). On discrétise \(u = [N]\{q\}\). La déformation contient une partie linéaire et une partie quadratique :
\[ \{\gamma\} = [B_L]\{q\} + \tfrac12[B_{nl}(q)]\{q\},\qquad \{\delta\gamma\} = [B(q)]\{\delta q\},\quad [B(q)] = [B_L] + [B_{nl}(q)] \]
On assemble les **forces intérieures** \(\{F_{int}\} = \sum_e\int_{\Omega_e}{}^t[B(q)]\{S\}\,d\Omega\). En linéaire, \(\{F_{int}\} = [K]\{q\}\) ; en non linéaire, \(\{F_{int}\}\) est **cubique** en \(q\) (\([B]\) est linéaire en \(q\), \(\{S\} = [D]\{\gamma\}\) quadratique). L'équilibre discret s'écrit :
\[ \{R(q,\lambda)\} = \{F_{int}(q)\} - \lambda\{F_{ext}\} = 0 \]
C'est un système non linéaire de \(n\) équations à \(n\) inconnues **plus un paramètre** \(\lambda\).

[EXPLICATION] \(\{R\}\) est le **résidu** : la force non équilibrée en chaque nœud. Avec une inconnue de plus que d'équations, les solutions ne forment pas un point isolé mais une **courbe** dans l'espace \((q, \lambda)\) : la branche d'équilibre, celle des diagrammes de bifurcation.

## 5. Pourquoi avancer pas à pas

[COURS] Diapo 11. Il n'y a pas de solution analytique \(q(\lambda)\). On décrit la branche point par point : c'est la **technique incrémentale**. Connaissant un point \((q_i, \lambda_i)\) qui vérifie \(R(q_i, \lambda_i) = 0\), on cherche l'incrément \((\Delta q, \Delta\lambda)\) tel que \(R(q_i + \Delta q, \lambda_i + \Delta\lambda) = 0\).

[AJOUT] Pourquoi ne pas résoudre directement à la charge finale ? Pour deux raisons. Un système non linéaire peut avoir plusieurs solutions (c'est tout le cours !) : il faut savoir sur quelle branche on est, donc suivre l'histoire du chargement. Et les méthodes itératives comme Newton ne convergent que si l'on part assez près de la solution : le point précédent sert de point de départ.

## 6. Le pas tangent : une prédiction qui dérive

[COURS] Diapos 12-13. On impose \(\Delta\lambda\) et on développe \(R\) à l'ordre 1 :
\[ [K_T(q_i)]\{\Delta q\} = \Delta\lambda\{F_{ext}\},\qquad [K_T] = \Big[\frac{\partial R}{\partial q}\Big] = [K_0] + [K_u] + [K_\sigma] \]
\([K_T]\) est la **matrice de rigidité tangente** : une partie constante \([K_0]\), une partie \([K_u]\) qui dépend du déplacement, une partie \([K_\sigma]\) qui dépend de la contrainte. Ce pas approche localement la branche par sa tangente. Le nouveau point est à côté de la branche ; l'erreur est faible si \(\Delta\lambda\) est petit.

[AJOUT] C'est exactement **Euler explicite** de ton cours de méthodes numériques, appliqué à \(\frac{dq}{d\lambda} = [K_T]^{-1}\{F_{ext}\}\). Et il a le même défaut : il dérive, les erreurs s'accumulent d'un pas à l'autre. D'où les corrections.

## 7. Newton-Raphson : prédire, puis corriger

[COURS] Diapos 14 à 16.

1. **Prédiction** : \([K_T(q_i)]\{\Delta q_0\} = \Delta\lambda\{F_{ext}\}\).
2. **Résidu** (« out of balance force ») : \(\{R_0\} = -\{R(q_i + \Delta q_0, \lambda_i + \Delta\lambda)\}\). C'est ce qui manque pour être en équilibre.
3. **Correction** à charge fixée : \([K_T(q_i + \Delta q_0)]\{\Delta q_1\} = \{R_0\}\). On recommence : \(\{R_1\}\), \(\{\Delta q_2\}\), etc.
4. Après \(p\) itérations : \(q_{i+1} = q_i + \Delta q_0 + \dots + \Delta q_p\), \(\lambda_{i+1} = \lambda_i + \Delta\lambda\). Coût : **\(p + 1\) systèmes linéaires**.

[[img:docs/ib/nr-riks.png]]

[AJOUT] Près de la solution, Newton converge **quadratiquement** : le nombre de chiffres justes double à chaque itération. En pratique, deux à cinq corrections par pas suffisent.

[COURS] Diapo 17. On arrête les itérations quand le résidu est petit (\(\max\|R_i\| \le R_{max}\), avec \(R_{max}\) de \(10^{-2}\) à \(10^{-4}\) fois les forces en jeu, puisque chaque composante est une force non équilibrée en un nœud), ou quand la dernière correction est petite devant le cumul des précédentes.

## 8. Newton-Raphson modifiée : économiser, au prix de la robustesse

[COURS] Diapo 18. Même principe, mais on ne réactualise pas \([K_T]\) : on la décompose une seule fois par incrément. Intéressant pour un très grand nombre de degrés de liberté si \([K_T]\) évolue peu. **Déconseillée pour le flambage et le contact.**

[EXPLICATION] Factoriser une grande matrice coûte cher ; la réutiliser fait gagner beaucoup de temps. Mais une tangente figée converge plus lentement (linéairement) et peut ne plus converger si la raideur change vite. Or c'est précisément ce qui se passe près du flambage : la raideur chute vers zéro.

## 9. Les points limites et la méthode de Riks

[COURS] Diapo 19. Quand il y a des **points limites** (charge maximale), les méthodes précédentes ne marchent pas.

[EXPLICATION] Au sommet de la courbe, \([K_T]\) est singulière, et au-delà il n'existe aucun équilibre à la charge \(\lambda_i + \Delta\lambda\) : on demande l'impossible. Or c'est justement après ce sommet que se passe le claquement du chapitre 2.

[COURS] Diapos 19-20. **Solution** : imposer une **longueur de pas** \(\Delta l\) le long de la tangente, puis corriger orthogonalement. \(\lambda\) devient une inconnue, et on ajoute une équation.

- **Pas tangent** : résoudre \([K_T(q_i)]\{\Delta\hat q_0\} = \{F_{ext}\}\), puis \(\Delta l^2 = {}^t\{\Delta q_0\}\{\Delta q_0\} + \Delta\lambda_0^2\) donne \(\Delta\lambda_0 = \frac{\Delta l}{\sqrt{{}^t\{\Delta\hat q_0\}\{\Delta\hat q_0\} + 1}}\) et \(\{\Delta q_0\} = \Delta\lambda_0\{\Delta\hat q_0\}\).
- **Itérations** : \([K_T(q_i)]\{\Delta q_i\} - \Delta\lambda_i\{F_{ext}\} = \{R_{i-1}\}\) et \({}^t\{\Delta q_0\}\{\Delta q_i\} + \Delta\lambda_0\,\Delta\lambda_i = 0\) : \(n + 1\) équations pour \(n + 1\) inconnues.

Riks passe les points limites. En cas de **points de rebroussement** (la courbe revient en arrière en déplacement), on réduit le pas.

[AJOUT] **Image : la route de montagne.** Newton-Raphson monte par marches de hauteur fixe : au sommet du col, la marche suivante tombe dans le vide. Riks avance par pas de longueur fixe **le long de la route**, en mesurant le chemin parcouru plutôt que l'altitude : il passe le col et redescend de l'autre côté sans difficulté. La deuxième équation des itérations impose que la correction soit perpendiculaire au pas : on corrige « en travers de la route », et \(\lambda\) peut baisser si la route descend.

[AJOUT] Le signe de \(\Delta\lambda_0\) se choisit pour continuer dans le même sens que le pas précédent (sinon l'algorithme repart en arrière sur ce qu'il vient de calculer).

## 10. En pratique : la chaîne de calcul d'un flambage

[AJOUT] Une difficulté que tes diapos ne traitent pas : sur une structure **parfaite**, l'algorithme reste sur la branche fondamentale et passe à côté du point de bifurcation sans le voir, car rien ne pousse la solution vers la branche bifurquée. On utilise donc le chapitre 2 : un **petit défaut** transforme la bifurcation en point limite, que Riks sait suivre. D'où la chaîne classique, celle qu'on utilise sous Abaqus :

1. **Buckle** : calcul linéaire, on obtient \(\lambda_c\) et les modes.
2. **Imperfection** : on ajoute à la géométrie une petite fraction du premier mode (par exemple 1 % de l'épaisseur).
3. **Riks** : calcul non linéaire de la structure imparfaite, qui donne la courbe charge-déplacement réelle et la charge maximale \(\lambda_m\).

En comparant \(\lambda_m\) et \(\lambda_c\), on lit la sensibilité aux défauts : faible pour une poutre ou une plaque, forte pour une coque.

:::box
**À quoi ça sert en exo**

- Écrire le problème aux valeurs propres \(([K_0] + \lambda[K_\sigma])\{q\} = 0\) et dire ce que représente chaque matrice.
- Expliquer pourquoi des \(\lambda\) négatifs apparaissent, contrairement aux vibrations.
- Dérouler un pas de Newton-Raphson (prédiction, résidu, correction) et compter les systèmes linéaires.
- Choisir la méthode : valeurs propres pour \(\lambda_c\) ; Newton pour une courbe sans maximum ; Riks dès qu'il y a un point limite ; jamais Newton modifiée en flambage.
:::

:::qcm Vérification — chapitre 5 en profondeur
1. Avant de calculer la charge critique numériquement, on calcule…
a) les modes de vibration
b) les efforts de membrane \(N^0\) de l'état fondamental, par un calcul d'élasticité plane
c) la courbe non linéaire complète
d) les défauts
= b · Ils alimentent la matrice \([K_\sigma]\).
2. Une corde de guitare plus tendue sonne plus aigu. Quel rapport avec \([K_\sigma]\) ?
a) Aucun
b) La tension ajoute une raideur géométrique ; une compression en retire, jusqu'à annuler la raideur totale au flambage
c) \([K_\sigma]\) représente la masse
d) La corde ne flambe jamais
= b · Rigidité géométrique, positive en traction, négative en compression.
3. Le pas tangent seul, c'est l'analogue de…
a) Runge-Kutta 4
b) Euler explicite : il dérive de la branche
c) Euler implicite
d) la méthode de Riks
= b · \(dq/d\lambda = [K_T]^{-1}\{F_{ext}\}\) intégré par Euler explicite.
4. Que contient le vecteur résidu \(\{R\}\) ?
a) Les déplacements
b) Les forces non équilibrées en chaque nœud
c) Les valeurs propres
d) Les défauts
= b · D'où le critère d'arrêt relatif aux forces en jeu.
5. Pourquoi Newton-Raphson modifiée est-elle déconseillée en flambage ?
a) Elle est trop coûteuse
b) Sa tangente figée converge mal quand la raideur chute rapidement, ce qui arrive près du flambage
c) Elle ne calcule pas les modes
d) Elle impose \(\lambda < 0\)
= b · Diapo 18.
6. Pourquoi Newton à \(\Delta\lambda\) imposé échoue-t-il à un point limite ?
a) Parce que la matrice est trop grande
b) Parce qu'au-delà du maximum de charge il n'existe aucun équilibre à la charge demandée
c) Parce que le résidu est nul
d) Parce que la structure est parfaite
= b · On demande un point qui n'existe pas.
7. Que fait Riks de différent ?
a) Il impose la charge exactement
b) Il impose une longueur d'arc et laisse \(\lambda\) varier pendant les corrections, perpendiculaires au pas
c) Il supprime les itérations
d) Il utilise la matrice de masse
= b · \(n + 1\) inconnues, \(n + 1\) équations.
8. Pourquoi ajoute-t-on un petit défaut avant un calcul de Riks sur une structure parfaite ?
a) Pour accélérer le calcul
b) Pour transformer la bifurcation, que l'algorithme ne verrait pas, en point limite qu'il sait suivre
c) Pour diminuer la charge critique
d) Parce qu'Abaqus l'impose
= b · Chaîne Buckle → imperfection → Riks.
:::
