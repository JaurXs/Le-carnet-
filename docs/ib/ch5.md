# Chapitre 5 : méthodes numériques pour le flambage

*Instabilités et bifurcations des structures minces · N. Damil · fiche*

:::box
**Où on va**

*Première lecture : lis seulement les encadrés « Première lecture » de chaque partie, puis les Pièges. Les « Détails » repliés sont à retrouver dans tes docs le jour de l'examen, pas à apprendre.*

[AJOUT] Pour une vraie structure, il n'y a pas de solution à la main. L'ordinateur fait deux calculs, qui reprennent les deux étages du chapitre 2 :

- **5.1, le calcul linéaire** : la charge critique et le mode, par un problème aux valeurs propres \(([K_0] + \lambda[K_\sigma])\{q\} = 0\) ;
- **5.2-5.3, le calcul non linéaire** : la branche d'équilibre complète, point par point (Newton-Raphson, puis Riks quand il y a un point limite).
:::

## 5.1 Calcul numérique de la charge critique

:::box
**Première lecture**

L'**idée** : pour une vraie structure, l'ordinateur cherche la charge critique comme au chapitre 2. Il prend l'état non flambé, le perturbe, et regarde quand la raideur s'annule.

**Ce qui te sert** : une seule équation,
\[ ([K_0] + \lambda[K_\sigma])\{q\} = 0 \]
- \([K_0]\) : la raideur de flexion ;
- \([K_\sigma]\) : la raideur « géométrique » apportée par la membrane. Une compression **en retire**, une traction en ajoute.

La plus petite \(\lambda > 0\) donne la charge critique, et le vecteur propre donne le mode. C'est l'étape *Buckle* d'Abaqus.

**Quand** : chaque fois qu'on veut **seulement** la charge critique et le mode, sans la courbe après flambage.
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapos 2-3. L'exemple est une **plaque chargée dans son plan** : une plaque mince, tirée ou comprimée par des forces \(\lambda F^0\) sur son bord, qui peut flamber hors de son plan. Les inconnues :

- \(u_\alpha\) : les déplacements dans le plan ; \(w\) : la **flèche**, le déplacement perpendiculaire à la plaque ;
- \(N_{\alpha\beta}\) : les **efforts de membrane**, les forces par unité de longueur dans le plan de la plaque ;
- \(M_{\alpha\beta}\) : les **moments de flexion** ; \(K_{\alpha\beta}\) : les **courbures**.

L'équilibre \(\delta P = 0\) se sépare en deux parties :
\[ \text{tension :}\ -\int_\omega N_{\alpha\beta}\,\delta u_{\alpha,\beta}\,d\omega + \lambda P_d(\delta u_\alpha) = 0,\qquad \text{flexion :}\ -\int_\omega \big(M_{\alpha\beta}\,\delta K_{\alpha\beta} + (N_{\alpha\beta}w_{,\alpha})\,\delta w_{,\beta}\big)d\omega = 0 \]

**Méthode de l'équilibre adjacent.**

1. La **solution fondamentale** est la plaque plate, sollicitée seulement dans son plan : \(w = 0\), \(M = 0\), \(u_\alpha = \lambda u^0_\alpha\), \(N_{\alpha\beta} = \lambda N^0_{\alpha\beta}\).
2. On la perturbe : \(w = w^1\), \(M = M^1\), \(u = \lambda u^0 + u^1\), \(N = \lambda N^0 + N^1\).
3. La partie tension est un problème d'élasticité plane sans force : \(u^1 = 0\), \(N^1 = 0\).
4. La partie flexion, linéarisée, donne :
\[ \int_\omega D_{\alpha\beta\gamma\delta}\,K^1_{\gamma\delta}\,\delta K_{\alpha\beta}\,d\omega + \lambda\int_\omega N^0_{\alpha\beta}\,w^1_{,\alpha}\,\delta w_{,\beta}\,d\omega = 0 \quad \forall\,\delta w \qquad (*) \]

[EXPLICATION] Le premier terme est la raideur de flexion de la plaque. Le second est l'effet de la membrane : une compression (\(N^0 < 0\)) **retire** de la raideur, une traction en ajoute. C'est le même mécanisme que le terme \(-Nv''\) de la poutre.

**Discrétisation par éléments finis** (diapos 4-5). On écrit \(w^1 = [N]\{q^e\}\) sur chaque élément, avec \([N]\) les fonctions de forme et \(\{q^e\}\) les inconnues nodales. Les courbures valent \(\{K^1\} = [B_f]\{q^e\}\) et les pentes \(\{w_{,\alpha}\} = [G]\{q^e\}\). La loi de flexion est
\[ [D] = \frac{Eh^3}{12(1-\nu^2)}\begin{bmatrix}1 & \nu & 0\\ \nu & 1 & 0\\ 0 & 0 & \frac{1-\nu}{2}\end{bmatrix} \]
où \(h\) est l'épaisseur. On assemble les éléments, et \((*)\) devient
\[ \boxed{([K_0] + \lambda[K_\sigma])\{q\} = 0} \]

- \([K_0]\) : la **matrice de rigidité élastique**, celle de la flexion ;
- \([K_\sigma]\) : la **matrice de rigidité géométrique**, l'apport de raideur dû à la contrainte de membrane \(N^0\).

[COURS] Diapo 6. **Il y a flambage quand \([K_0] + \lambda[K_\sigma]\) devient singulière** : \(\det([K_0] + \lambda[K_\sigma]) = 0\). C'est un **problème aux valeurs propres**. La plus petite valeur positive \(\lambda\) donne la charge critique, le vecteur propre \(\{q\}\) donne le mode.

[COURS] Analogie avec les vibrations :

- flambage : \(([K_0] + \lambda[K_\sigma])\{q\} = 0\) ;
- vibration : \(([K_0] - \omega^2[M])\{q\} = 0\).

En vibration, \([M]\) et \([K_0]\) sont définies positives, donc toutes les valeurs propres sont positives. En flambage, \([K_\sigma]\) n'est pas positive : on trouve des \(\lambda_i > 0\) et des \(\lambda_i < 0\).

[AJOUT] Une valeur \(\lambda < 0\) correspond au chargement inversé : une zone qui était tendue devient comprimée et peut flamber. Dans Abaqus, c'est l'étape *Buckle* : les valeurs propres affichées sont ces multiplicateurs \(\lambda\) de la charge appliquée.
:::

## 5.2 Écrire le problème non linéaire

:::box
**Première lecture**

L'**idée** : pour avoir toute la courbe charge–déplacement, on écrit l'équilibre discret comme « forces intérieures = forces extérieures » :
\[ \{R(q,\lambda)\} = \{F_{int}(q)\} - \lambda\{F_{ext}\} = 0 \]

**Ce qui te sert** : \(R\) est le **résidu**, la force qui n'est pas encore équilibrée. On a \(n\) équations pour \(n\) inconnues plus \(\lambda\), donc les solutions forment une **courbe**, la branche d'équilibre. En non linéaire, \(F_{int}\) n'est plus \([K]\{q\}\) : il ne suffit pas d'inverser une matrice.

**Quand** : pour justifier pourquoi il faut une méthode incrémentale (partie 5.3).
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapos 7 à 10. En élasticité non linéaire :
\[ P(u,\lambda) = \int_{\Omega_0} \frac12\,\gamma : D : \gamma\,d\Omega_0 - \lambda P_d(u),\qquad \delta P = 0 \iff \int_{\Omega_0}\delta\gamma : S\,d\Omega_0 - \lambda P_d(\delta u) = 0,\quad S = D:\gamma \]

On discrétise : \(u = [N]\{q\}\). La déformation a une partie linéaire et une partie quadratique en \(q\) :
\[ \{\gamma\} = [B_L]\{q\} + \tfrac12[B_{nl}(q)]\{q\},\qquad \{\delta\gamma\} = [B(q)]\{\delta q\},\quad [B(q)] = [B_L] + [B_{nl}(q)] \]
On assemble les **forces intérieures** élément par élément :
\[ \{F^e_{int}\} = \int_{\Omega_e} {}^t[B(q)]\{S\}\,d\Omega \]

- En linéaire : \(\{F_{int}\} = [K]\{q\}\).
- En non linéaire : \(\{F_{int}\}\) est **cubique** en \(q\).

[COURS] Le problème discret est
\[ \boxed{\{R(q,\lambda)\} = \{F_{int}(q)\} - \lambda\{F_{ext}\} = 0} \]
C'est un système non linéaire de **\(n\) équations** à **\(n\) inconnues plus un paramètre \(\lambda\)**. Ses solutions forment une courbe, la branche d'équilibre. \(\{R\}\) est le **résidu**, la force non équilibrée.
:::

## 5.3 Suivre la branche : les méthodes incrémentales

:::box
**Première lecture**

L'**idée** : on avance sur la branche pas à pas. Chaque méthode répond à « comment faire le pas suivant ? ».

| Méthode | Ce qu'elle fait | Quand l'utiliser |
|---|---|---|
| pas tangent | suit la tangente, sans correction | jamais seule : elle dérive de la branche |
| Newton-Raphson | tangente, puis corrections jusqu'à \(R \approx 0\) | courbe sans maximum de charge |
| Newton-Raphson modifiée | garde la même \([K_T]\) pendant tout le pas | gros modèle où \([K_T]\) change peu, **jamais** en flambage |
| Riks | impose une **longueur** de pas, \(\lambda\) devient une inconnue | la charge passe par un **maximum** (point limite) |

**À comprendre** : à un point limite, \([K_T]\) est singulière et il n'y a plus de point d'équilibre plus haut. Imposer \(\Delta\lambda\) échoue alors, et Riks avance le long de la courbe au lieu de monter en charge.

**Quand** : la question type est « quelle méthode, et pourquoi ? ». Les formules de chaque algorithme sont dans le cours, diapos 12 à 20.
:::

:::corrige Détails (à retrouver dans tes docs, pas à apprendre)
[COURS] Diapo 11. Il n'y a pas de solution analytique \(q(\lambda)\). On décrit la branche **point par point** : connaissant \((q_i, \lambda_i)\) avec \(R(q_i, \lambda_i) = 0\), on cherche l'incrément \((\Delta q, \Delta\lambda)\) tel que \(R(q_i + \Delta q, \lambda_i + \Delta\lambda) = 0\).

### Le pas tangent (diapos 12-13)

On impose \(\Delta\lambda\) et on développe \(R\) à l'ordre 1 :
\[ [K_T(q_i)]\{\Delta q\} = \Delta\lambda\{F_{ext}\},\qquad [K_T] = \Big[\frac{\partial R}{\partial q}\Big] = [K_0] + [K_u] + [K_\sigma] \]
\([K_T]\) est la **matrice de rigidité tangente** : une partie constante \([K_0]\), une partie \([K_u]\) qui dépend du déplacement, et une partie \([K_\sigma]\) qui dépend de la contrainte. Ce pas suit la tangente à la branche. Le nouveau point est à côté de la branche, et l'erreur s'accumule si \(\Delta\lambda\) n'est pas petit.

### Newton-Raphson (diapos 14 à 17)

On ajoute des corrections pour revenir sur la branche :

1. **Prédiction** : \([K_T(q_i)]\{\Delta q_0\} = \Delta\lambda\{F_{ext}\}\).
2. **Résidu** (« out of balance force ») : \(\{R_0\} = -\{R(q_i + \Delta q_0, \lambda_i + \Delta\lambda)\}\).
3. **Correction** : \([K_T(q_i + \Delta q_0)]\{\Delta q_1\} = \{R_0\}\). On recommence avec \(\{R_1\}\), \(\{\Delta q_2\}\), etc.
4. Après \(p\) itérations : \(q_{i+1} = q_i + \Delta q_0 + \Delta q_1 + \dots + \Delta q_p\) et \(\lambda_{i+1} = \lambda_i + \Delta\lambda\).

Un incrément avec \(p\) itérations coûte la résolution de **\(p + 1\) systèmes linéaires**.

**Critères d'arrêt** (diapo 17) :

- sur le résidu : \(\max\|R_i\| \le R_{max}\), avec \(R_{max}\) petit devant les forces en jeu (un rapport de \(10^{-2}\) à \(10^{-4}\)) ;
- sur le déplacement : la correction \(\|\Delta q_p\|\) est petite devant le cumul \(\|\Delta q_0 + \dots + \Delta q_{p-1}\|\).

### Newton-Raphson modifiée (diapo 18)

Même principe, mais on garde \([K_T(q_i)]\) pendant tout l'incrément : on ne la factorise qu'une fois, ce qui économise du calcul. Elle convient aux problèmes à très grand nombre de degrés de liberté si \([K_T]\) évolue peu. Elle est **déconseillée pour le flambage et le contact**.

### Riks : passer les points limites (diapos 19-20)

[COURS] Quand il y a des points limites (charge maximale, comme au chapitre 2), les méthodes précédentes échouent. Au-delà du maximum, il n'existe aucun point de la branche à la hauteur \(\lambda_i + \Delta\lambda\).

[COURS] **Solution** : imposer une **longueur de pas** \(\Delta l\) le long de la tangente, puis corriger orthogonalement. \(\lambda\) devient une inconnue, et on ajoute une équation :

- **pas tangent** : résoudre \([K_T(q_i)]\{\Delta\hat q_0\} = \{F_{ext}\}\), puis \(\Delta\lambda_0 = \dfrac{\Delta l}{\sqrt{{}^t\{\Delta\hat q_0\}\{\Delta\hat q_0\} + 1}}\) et \(\{\Delta q_0\} = \Delta\lambda_0\{\Delta\hat q_0\}\). Cela vient de \(\Delta l^2 = {}^t\{\Delta q_0\}\{\Delta q_0\} + \Delta\lambda_0^2\) ;
- **itérations** : \([K_T(q_i)]\{\Delta q_i\} - \Delta\lambda_i\{F_{ext}\} = \{R_{i-1}\}\) et \({}^t\{\Delta q_0\}\{\Delta q_i\} + \Delta\lambda_0\,\Delta\lambda_i = 0\). Ce sont \(n + 1\) équations pour \(n + 1\) inconnues ; la seconde impose que la correction soit perpendiculaire au pas.

Riks permet de passer les points limites. S'il y a des **points de rebroussement** (la branche revient en arrière en \(q\)), on réduit le pas.

[AJOUT] Le signe de \(\Delta\lambda_0\) se choisit pour continuer dans le même sens que le pas précédent. Sinon, l'algorithme repart en arrière sur la branche déjà calculée.

[[img:docs/ib/nr-riks.png]]
:::

## 5.4 Pourquoi deux calculs, et lequel choisir ?

:::box
**Où on va** · *transition ajoutée*

Les parties 5.1 et 5.3 sont les deux étages du ch. 2, faits par l'ordinateur. Cette partie fait le lien.
:::

[AJOUT] **Le calcul aux valeurs propres (5.1), c'est \(P_2\).** La matrice \([K_0] + \lambda[K_\sigma]\) est la raideur de la structure précontrainte, c'est-à-dire la matrice de \(P_2\). Elle devient singulière quand \(P_2\) s'annule dans une direction : c'est exactement le critère du ch. 2 (partie 6). Il donne \(\lambda_c\) et le mode, rien de plus, comme le calcul de la poutre au ch. 3, partie 2.

[AJOUT] **Le calcul incrémental (5.3), c'est l'après.** Il suit toute la branche, ce que font \(P_3\), \(P_4\) et le défaut à la main au ch. 2. C'est lui qui dit si la charge continue de monter (bifurcation stable, comme la plaque du ch. 4) ou plafonne à \(\lambda_m\) (cas instable avec défaut). En pratique, on met souvent un petit défaut qui a la forme du premier mode trouvé en 5.1, puis on lance Riks.

**Lequel choisir.** Seulement la charge critique → 5.1. Le comportement après le seuil, l'effet d'un défaut, une charge maximale → 5.3, avec Riks dès qu'un point limite est possible.

[[sim:ibk]]

:::box
**À retenir**

- Valeurs propres (5.1) = le \(P_2\) du ch. 2 : \(\lambda_c\) et le mode, calcul linéaire.
- Newton-Raphson ou Riks (5.3) = l'après-flambage, calcul non linéaire, indispensable pour un défaut ou une charge maximale.
- Les deux se complètent : le mode de 5.1 sert souvent de défaut pour 5.3.
:::

:::box
**Méthode : quelle méthode choisir ?**

[AJOUT] Juste la charge critique et le mode → valeurs propres (5.1). Toute la courbe, sans maximum de charge → Newton-Raphson. Une matrice tangente qui change peu et un très gros modèle → Newton-Raphson modifiée, mais jamais en flambage. Une charge qui passe par un maximum (claquement, structure avec défaut) → Riks.
:::

:::box
**Pièges**

- \([K_\sigma]\) n'est pas définie positive : c'est pour ça qu'on peut avoir des \(\lambda\) négatifs, contrairement aux vibrations.
- Le pas tangent seul dérive de la branche. Ce sont les itérations qui ramènent dessus.
- À un point limite, \([K_T]\) est singulière. Imposer \(\Delta\lambda\) ne marche plus, d'où Riks.
:::

[AJOUT] Ton scan s'arrête à la diapo 20. Si le chapitre continue (par exemple avec la méthode asymptotique numérique, développée par ton enseignant), envoie la suite.

:::qcm Vérification — chapitre 5
1. Dans \(([K_0] + \lambda[K_\sigma])\{q\} = 0\), que représente \([K_\sigma]\) ?
a) La matrice de masse
b) La rigidité géométrique : l'apport de raideur dû à la contrainte de membrane \(N^0\)
c) La rigidité de flexion
d) La matrice des forces extérieures
= b · Une compression la rend « négative » et fait baisser la raideur totale.
2. Comment obtient-on la charge critique numériquement ?
a) En résolvant \(R(q,\lambda) = 0\) par Newton
b) En cherchant la plus petite valeur positive de \(\lambda\) qui rend \([K_0] + \lambda[K_\sigma]\) singulière
c) En inversant \([K_0]\)
d) En calculant \(\det[K_0]\)
= b · \(\det([K_0] + \lambda[K_\sigma]) = 0\) : problème aux valeurs propres.
3. Pourquoi trouve-t-on des \(\lambda_i\) négatifs en flambage, mais jamais de \(\omega^2\) négatifs en vibration ?
a) Erreur numérique
b) Parce que \([M]\) est définie positive, alors que \([K_\sigma]\) ne l'est pas
c) Parce que \([K_0]\) est singulière
d) Parce que la plaque est mince
= b · Diapo 6.
4. \(\{R(q,\lambda)\} = 0\) comporte…
a) \(n\) équations, \(n\) inconnues
b) \(n\) équations, \(n\) inconnues + le paramètre \(\lambda\)
c) \(n+1\) équations, \(n\) inconnues
d) une seule équation
= b · D'où une courbe de solutions : la branche.
5. Dans Newton-Raphson, que fait l'étape de correction ?
a) Elle change \(\Delta\lambda\)
b) À \(\lambda\) fixé, elle résout \([K_T]\{\Delta q\} = \{R\}\) pour annuler le résidu et revenir sur la branche
c) Elle réduit le pas
d) Elle calcule les valeurs propres
= b · Prédiction tangente, puis corrections à charge fixée.
6. Combien de systèmes linéaires pour un incrément Newton-Raphson avec \(p\) itérations ?
a) \(p\)
b) \(p + 1\)
c) \(2p\)
d) 1
= b · Une prédiction plus \(p\) corrections.
7. Pourquoi Newton-Raphson échoue-t-il à un point limite ?
a) Parce que \([K_0]\) est nulle
b) Parce qu'au-delà du maximum de charge, il n'existe aucun équilibre à la hauteur \(\lambda_i + \Delta\lambda\)
c) Parce que le résidu est trop petit
d) Parce que la structure est linéaire
= b · D'où Riks, qui impose une longueur d'arc et laisse \(\lambda\) libre.
8. Newton-Raphson modifiée est…
a) recommandée pour le flambage
b) déconseillée pour le flambage et le contact
c) identique à Riks
d) plus précise que Newton-Raphson
= b · Diapo 18 : elle garde une matrice tangente figée, inadaptée quand la raideur change vite.
:::
