# Chapitre 1 : modèles simples et notions de stabilité

*Instabilités et bifurcations des structures minces · N. Damil · fiche*

:::box
**Où on va**

*Première lecture : lis seulement les encadrés « Première lecture » de chaque partie, puis les « À retenir ». Les « Détails » repliés sont à retrouver dans tes docs le jour de l'examen, pas à apprendre.*

[COURS] L'objectif du chapitre est de comprendre ce qu'est une instabilité et une bifurcation, sans formalisme lourd. À la fin, tu dois pouvoir dire : je reconnais une perte de stabilité ; je comprends qu'il y a plusieurs solutions ; je visualise une bifurcation (diapo 4).
:::

## 1. Le phénomène : le flambage d'une poutre (Euler, 1744)

:::box
**Première lecture**

L'**idée** : sous une compression qui monte doucement, une poutre droite se courbe d'un coup à une charge précise, \(F_c\). Ni la poutre ni la charge n'ont changé de nature.

**Ce qui te sert** : trois mots. **Seuil** \(F_c\) ; **multiplicité** (au-delà, trois équilibres : droite, courbée d'un côté ou de l'autre) ; **stabilité** (avant, une pichenette s'amortit ; après, elle fait partir la poutre).
:::


[COURS] Diapo 13. Une poutre est **comprimée** par une force \(F\) à ses extrémités.

- Pour \(F < F_c\), elle reste droite. \(F_c\) est la **force critique**.
- Pour \(F > F_c\), elle se courbe d'un côté ou de l'autre. Il y a alors **trois solutions** d'équilibre : droite, courbée à gauche, courbée à droite. C'est la **multiplicité des solutions**.
- Le problème est symétrique, mais la poutre choisit un côté : c'est une **rupture de symétrie**.
- Avant le seuil, l'état droit est **stable** : une petite poussée s'amortit, la poutre revient. Après, il devient **instable** : la moindre poussée l'éloigne de l'état droit.

[AJOUT] Fais l'essai avec une règle en plastique entre tes paumes. Tu pousses doucement : rien. Tu pousses plus fort : elle se courbe d'un coup. Le **flambage** (en anglais *buckling*), c'est ce changement brutal de forme sous compression, alors que ni la structure ni le chargement n'ont changé de nature.

[COURS] Message de la diapo 4 : *une structure peut changer brutalement de comportement sans changer de modèle physique*.

## 2. Le modèle le plus simple : l'équation d'amplitude

:::box
**Première lecture**

L'**idée** : près du seuil, toute la structure se résume à un seul nombre \(a\), l'amplitude de la déformation, et à l'équation \(0 = (\lambda - \lambda_c)a - C_3 a^3\).

**Ce qui te sert** : factoriser par \(a\). Soit \(a = 0\), soit \(a^2 = (\lambda - \lambda_c)/C_3\). Le signe de \(C_3\) dit si les solutions déformées existent après le seuil (\(C_3 > 0\)) ou avant (\(C_3 < 0\)).

**Quand** : chaque fois qu'on te donne ou qu'on te fait calculer \(\lambda_c\) et \(C_3\) : c'est la grille de lecture de tous les chapitres.
:::


[COURS] Diapo 14. Toute structure complexe se ramène, près du seuil, à un modèle simple à **une seule variable** \(a\) :

- \(a\) est l'**amplitude** de la déformation : \(a = 0\) pour l'état non déformé, \(a \neq 0\) pour l'état déformé ;
- \(\lambda\) est le **paramètre de contrôle**, ici la charge. Le comportement change selon que \(\lambda < \lambda_c\), \(\lambda = \lambda_c\) ou \(\lambda > \lambda_c\).

[COURS] Diapo 15. L'équation d'évolution et l'équation d'équilibre sont :

\[ \frac{da}{dt} = (\lambda - \lambda_c)\,a - C_3 a^3 \qquad\qquad 0 = (\lambda - \lambda_c)\,a - C_3 a^3 \]

On les obtient l'une de l'autre en posant \(da/dt = 0\) (à l'équilibre, rien ne bouge). \(\lambda_c\) est la **charge critique**. Si \(C_3 > 0\) :

- pour \(\lambda < \lambda_c\), une seule solution : \(a = 0\) ;
- pour \(\lambda > \lambda_c\), on trouve \(a = 0\) **et** deux solutions \(a \neq 0\).

[EXPLICATION] On factorise : \(a\,[(\lambda - \lambda_c) - C_3 a^2] = 0\). Donc soit \(a = 0\), soit \(a^2 = (\lambda - \lambda_c)/C_3\). Ce carré n'a de solution réelle que si \((\lambda - \lambda_c)/C_3 \ge 0\), donc pour \(\lambda \ge \lambda_c\) quand \(C_3 > 0\). D'où les deux solutions \(a = \pm\sqrt{(\lambda-\lambda_c)/C_3}\) : la poutre courbée d'un côté ou de l'autre.

## 3. Le diagramme de bifurcation

:::box
**Première lecture**

L'**idée** : on dessine les équilibres dans le plan \((a, \lambda)\). La droite \(a = 0\) est la branche fondamentale, la parabole est la branche bifurquée, elles se croisent en \(\lambda_c\).

**Ce qui te sert** : savoir reconnaître la **fourche** sur un dessin, et que les autres formes existent (détail au ch. 2).
:::


[COURS] Diapo 16. On trace les solutions d'équilibre dans le plan \((a, \lambda)\) :

- la **branche fondamentale** (I) : \(a_I(\lambda) = 0\) ;
- la **branche secondaire** ou **bifurquée** (II) : \(a_{II}^2 = (\lambda - \lambda_c)/C_3\) ;
- elles se coupent en \((a, \lambda) = (0, \lambda_c)\), le **point de bifurcation**. Avec \(C_3 > 0\), la figure a la forme d'une fourche : on parle de bifurcation **en fourche**.

[[img:docs/ib/types.png]]

[AJOUT] La figure montre les trois formes possibles, détaillées au chapitre 2 (diapo 25). La fourche de ta diapo 16 est le cas (a).

## 4. Pourquoi l'état droit devient instable

:::box
**Première lecture**

L'**idée** : on perturbe un peu \(a = 0\). Elle évolue comme \(e^{(\lambda - \lambda_c)t}\) : elle s'éteint avant \(\lambda_c\), elle explose après.

**Ce qui te sert** : la phrase « le point de bifurcation est aussi le point de perte de stabilité » (échange de stabilité). Tout le cours la redémontre ensuite avec l'énergie.
:::


[AJOUT] Ton scan ne contient pas les diapos 5 à 12, qui traitent sans doute de la stabilité. Voici le raisonnement, tel que le chapitre 2 le formule (diapo 24).

On regarde ce que devient une petite perturbation \(a\) autour de \(a = 0\). Le terme \(a^3\) est négligeable devant \(a\), donc \(\frac{da}{dt} \approx (\lambda - \lambda_c)\,a\), dont la solution est \(a(t) = a(0)\,e^{(\lambda - \lambda_c)t}\).

- Si \(\lambda < \lambda_c\), l'exposant est négatif : la perturbation s'éteint. L'état \(a = 0\) est **stable**.
- Si \(\lambda > \lambda_c\), elle grandit exponentiellement : l'état \(a = 0\) est **instable**. La solution rejoint alors l'une des deux branches \(a \neq 0\), qui sont stables.

Le point de bifurcation est donc aussi le point où la solution fondamentale perd sa stabilité, qui passe aux nouvelles branches : c'est l'**échange de stabilité**.

:::box
**À retenir**

[COURS] Diapo 17 : *la bifurcation, c'est le fait qu'une solution unique devient multiple quand un paramètre dépasse un seuil*. Le modèle d'amplitude est juste le moyen le plus simple de le voir.

- Instabilité = un état d'équilibre qui existe toujours, mais qu'une petite perturbation fait quitter.
- Bifurcation = apparition de nouvelles solutions d'équilibre au seuil \(\lambda_c\), avec rupture de symétrie.
- Les deux se produisent au même \(\lambda_c\).
:::

## 4 bis. D'où viennent \(\lambda_c\) et \(C_3\) ?

:::box
**Où on va** · *transition ajoutée*

Ici, l'équation d'amplitude est donnée toute faite, avec \(\lambda_c\) et \(C_3\). Toute la suite du cours sert à **calculer** ces nombres pour une vraie structure. Ce tableau dit où.
:::

[AJOUT]

| Ce qu'on cherche | Dans l'équation d'amplitude | Où le cours le calcule |
|---|---|---|
| la charge du seuil | \(\lambda_c\) | ch. 2 : la charge où \(P_2\) s'annule · ch. 3 : poutre, \(F_c = \pi^2EI/l^2\) · ch. 4 : plaque, \(\lambda_c = \frac{\pi^2D}{b^2}k\) · ch. 5 : \([K_0] + \lambda[K_\sigma]\) singulière |
| la forme qui part | ce que mesure \(a\) (le **mode**) | le même calcul que \(\lambda_c\) |
| la nature de la bifurcation | \(C_3\) (et \(C_2\)) | ch. 2 : \(P_3, P_4 \to \lambda_1, \lambda_2\) · ch. 3 : \(\lambda_2 = F_c/8\) · ch. 4 : \(\lambda_2 > 0\) |
| l'effet d'un défaut | absent de ce modèle | ch. 2, partie 5 : la charge maximale \(\lambda_m\) · ch. 5 : méthode de Riks |

**Pourquoi deux calculs différents.** \(\lambda_c\) et le mode se lisent sur la partie quadratique de l'énergie : c'est un calcul **linéaire** (valeurs propres). \(C_2\) et \(C_3\) demandent les termes d'ordre 3 et 4 : c'est un calcul **non linéaire**. C'est le message de la diapo 37 du ch. 2.

[[sim:ibbif]]

:::box
**À retenir**

- L'équation d'amplitude est la grille de lecture ; les chapitres 2 à 5 fournissent ses nombres.
- \(\lambda_c\) et le mode : calcul linéaire. Le signe de \(C_3\) (stable ou non après le seuil) : calcul non linéaire.
- Un défaut n'est pas dans ce modèle : il se traite au ch. 2 (\(\lambda_m\)) et au ch. 5 (Riks).
:::

## 5. Mots clés du cours

[COURS] Diapo 18 :

- **Structure** : pièce mécanique plus ou moins complexe.
- **Contraintes** : représentation mathématique des efforts intérieurs (des tensions) dans une structure.
- **Élasticité** : le comportement mécanique où la structure revient à sa forme quand on relâche.
- **Calcul des structures** : utilisation de l'ordinateur pour calculer les contraintes dans une structure.
- **Méthode des éléments finis (MEF)** : la méthode la plus utilisée pour ce calcul, par exemple dans Abaqus.

[AJOUT] Les références de la diapo 19 (Timoshenko, Koiter, etc.) ne servent pas à l'examen.

:::qcm Vérification — chapitre 1
1. Une poutre comprimée sous \(F < F_c\)…
a) se courbe légèrement, proportionnellement à \(F\)
b) reste droite, et cet état est stable
c) reste droite, mais cet état est instable
d) n'a aucune position d'équilibre
= b · Avant le seuil, l'unique solution est la poutre droite, et une petite perturbation s'amortit.
2. Que signifie « rupture de symétrie » dans le flambage d'Euler ?
a) La poutre casse en deux morceaux
b) Le chargement devient dissymétrique
c) Le problème est symétrique, mais la poutre se courbe d'un côté particulier
d) Le matériau perd son isotropie
= c · Les deux côtés sont équivalents, la solution réalisée n'en choisit qu'un.
3. Dans \(0 = (\lambda - \lambda_c)a - C_3 a^3\) avec \(C_3 > 0\), combien de solutions pour \(\lambda > \lambda_c\) ?
a) une
b) deux
c) trois
d) une infinité
= c · \(a = 0\) et \(a = \pm\sqrt{(\lambda-\lambda_c)/C_3}\).
4. Le point de bifurcation est le point…
a) où la charge est maximale
b) où la branche fondamentale et la branche bifurquée se coupent, \((0, \lambda_c)\)
c) où \(C_3\) s'annule
d) où la structure casse
= b · C'est l'intersection des branches I et II dans le plan \((a, \lambda)\).
5. Autour de \(a = 0\), une perturbation évolue comme \(e^{(\lambda-\lambda_c)t}\). Donc…
a) \(a = 0\) est stable pour \(\lambda < \lambda_c\) et instable pour \(\lambda > \lambda_c\)
b) \(a = 0\) est toujours stable
c) \(a = 0\) est stable pour \(\lambda > \lambda_c\)
d) on ne peut rien dire sans \(C_3\)
= a · L'exposant est négatif avant le seuil (la perturbation s'éteint), positif après (elle grandit).
6. Quelle phrase résume la bifurcation selon le cours ?
a) Une solution multiple devient unique quand un paramètre dépasse un seuil
b) Une solution unique devient multiple quand un paramètre dépasse un seuil
c) La structure casse quand la contrainte dépasse la limite élastique
d) La réponse devient proportionnelle à la charge
= b · Diapo 17, mot pour mot.
:::
