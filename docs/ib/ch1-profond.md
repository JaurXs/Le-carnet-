# Chapitre 1 en profondeur : stabilité et bifurcation, de zéro

*Instabilités et bifurcations · compréhension profonde · un seul fil, chaque notion naît d'un manque de la précédente*

:::box
**Où on va**

Ce chapitre installe les quatre mots du cours : **équilibre**, **stabilité**, **bifurcation**, **rupture de symétrie**. On part d'une règle qu'on écrase entre ses mains et on arrive à l'équation d'amplitude. À la fin, le paysage d'énergie, qui sert de pont vers le chapitre 2, apparaît de lui-même.

Légende : [COURS] vient de tes diapos, [EXPLICATION] développe un point des diapos, [AJOUT] vient de moi. Les diapos 5 à 12 du chapitre manquaient dans ton scan : ce qui les remplace est marqué [AJOUT].
:::

## 1. Un équilibre ne suffit pas à décrire une structure

[COURS] Diapo 13. Une poutre comprimée par une force \(F\) reste droite tant que \(F < F_c\), puis se courbe d'un côté ou de l'autre pour \(F > F_c\).

[AJOUT] Commence par le mot **équilibre** : un état où les forces s'annulent, donc où rien ne bouge si on n'y touche pas. Le problème, c'est qu'une poutre droite est *toujours* en équilibre, même au-delà de \(F_c\) : la force est exactement dans l'axe, elle n'a aucune raison de la courber. Si l'équilibre suffisait à décrire les choses, la poutre droite resterait droite pour toute charge. Elle ne le fait pas.

**Image.** Pose un crayon sur sa pointe et un autre suspendu par sa pointe à un fil. Les deux sont en équilibre (le poids passe par le point d'appui). Mais le premier tombe au moindre souffle et le second revient. Il manque donc une notion pour distinguer ces deux équilibres.

## 2. La stabilité : ce que devient une petite perturbation

[AJOUT] On définit la **stabilité** par une expérience de pensée : on pousse très légèrement le système hors de son équilibre et on regarde ce qui se passe.

- Si la perturbation s'éteint et que le système revient, l'équilibre est **stable**.
- Si elle grandit et que le système s'éloigne, il est **instable**.

[COURS] Diapo 13 : avant la bifurcation, l'état « poutre droite » est stable ; après, il devient instable. Une **instabilité**, c'est donc un équilibre qui existe toujours mais qu'on ne peut plus observer, parce que la moindre imperfection (un défaut de rectitude, un souffle, une vibration) suffit à le quitter.

[AJOUT] **Lecture en termes d'information.** Un équilibre stable « oublie » la perturbation : l'état final ne dépend pas de la petite poussée initiale. Un équilibre instable l'**amplifie** : un détail infime, invisible à la mesure, décide de l'état final. C'est pour ça que la poutre « choisit » un côté : le choix est dicté par un défaut si petit qu'on ne le voit pas.

## 3. Comment tester la stabilité en pratique

Il faut un outil pour savoir si une perturbation grandit ou s'éteint, sans faire l'expérience.

[COURS] Le chapitre 1 ramène tout à une seule variable \(a\), l'**amplitude** de la déformation (diapo 14) : \(a = 0\) pour la poutre droite, \(a \neq 0\) pour la poutre courbée. L'évolution de \(a\) est donnée par l'équation d'amplitude (diapo 15) :
\[ \frac{da}{dt} = (\lambda - \lambda_c)\,a - C_3a^3 \]
où \(\lambda\) est la charge (le **paramètre de contrôle**) et \(\lambda_c\) sa valeur critique.

[EXPLICATION] Pour tester l'équilibre \(a = 0\), on suppose \(a\) très petit. Alors \(a^3\) est négligeable devant \(a\) (si \(a = 0{,}01\), \(a^3 = 0{,}000001\)), et il reste
\[ \frac{da}{dt} \approx (\lambda - \lambda_c)\,a \quad\Rightarrow\quad a(t) = a(0)\,e^{(\lambda - \lambda_c)t} \]
C'est la **linéarisation** : on ne garde que le terme dominant près de l'équilibre. Le verdict tient dans le signe de \(\lambda - \lambda_c\) : négatif, la perturbation s'éteint (stable) ; positif, elle explose (instable).

:::box
**À retenir**

Pour juger la stabilité d'un équilibre : linéariser autour de lui, puis regarder si la perturbation décroît ou croît. Dans le cours, tout se joue sur le signe de \(\lambda - \lambda_c\).
:::

## 4. Que devient la poutre quand elle quitte l'état droit ?

La linéarisation dit que la perturbation explose pour \(\lambda > \lambda_c\). Mais une poutre réelle ne se courbe pas à l'infini : elle prend une nouvelle forme et s'y arrête. La linéarisation ne peut pas le dire, puisqu'elle a jeté le terme qui compte quand \(a\) n'est plus petit.

[EXPLICATION] C'est le rôle du terme \(-C_3a^3\). Le **poids de chaque terme** :

- \((\lambda - \lambda_c)\,a\) : décide de la naissance de l'instabilité. Il fait croître la perturbation si \(\lambda > \lambda_c\).
- \(-C_3a^3\) avec \(C_3 > 0\) : un **frein**. Négligeable pour \(a\) petit, il grandit plus vite que le premier et finit par l'équilibrer. La croissance s'arrête quand les deux termes se compensent.
- Sans ce terme cubique, \(a\) grandirait sans limite : le modèle linéaire prédirait une poutre infiniment courbée, ce qui n'a pas de sens.

[COURS] Diapo 15. À l'équilibre (\(da/dt = 0\)) : \(0 = (\lambda - \lambda_c)a - C_3a^3\). Pour \(\lambda < \lambda_c\), seule \(a = 0\) ; pour \(\lambda > \lambda_c\), \(a = 0\) et deux nouvelles solutions \(a = \pm\sqrt{(\lambda - \lambda_c)/C_3}\). **C'est ça, une bifurcation** : retenir, *apparition de nouvelles solutions*.

## 5. Le diagramme de bifurcation

[COURS] Diapo 16. On trace les équilibres dans le plan \((a, \lambda)\) :

- la **branche fondamentale** \(a = 0\), qui existe pour toute charge ;
- la **branche bifurquée** \(a^2 = (\lambda - \lambda_c)/C_3\), une parabole couchée ;
- leur point commun \((0, \lambda_c)\) est le **point de bifurcation**. La figure a la forme d'une fourche.

[[img:docs/ib/types.png]]

[AJOUT] **L'échange de stabilité.** En linéarisant autour des nouvelles branches, on trouve \(\frac{db}{dt} = -2(\lambda - \lambda_c)b\) : elles sont stables pour \(\lambda > \lambda_c\) (chapitre 2, diapo 24). Au point de bifurcation, la stabilité **passe** de la branche fondamentale aux branches bifurquées. La poutre ne fait que suivre l'équilibre stable : droite avant, courbée après.

[COURS] Diapo 17 : *la bifurcation, c'est le fait qu'une solution unique devient multiple quand un paramètre dépasse un seuil. Le modèle d'amplitude est juste le moyen le plus simple de le voir.*

## 6. Pourquoi deux solutions symétriques : la rupture de symétrie

[COURS] Diapo 13 : passer de « poutre droite » à « poutre courbée », soit dans un sens soit dans l'autre, s'appelle une **rupture de symétrie**.

[EXPLICATION] La poutre parfaite n'a pas de côté préféré. L'équation doit donc rester la même si on remplace \(a\) par \(-a\) : c'est pour ça qu'elle ne contient que des puissances **impaires** de \(a\) (\(a\), \(a^3\)). Ses solutions viennent alors par paires \(\pm a\). Le problème est symétrique, mais chaque solution réalisée ne l'est pas : c'est ce que « rupture » veut dire.

[AJOUT] **Poids de l'hypothèse de symétrie.** Si la structure a un côté préféré (une poutre courbée dès le départ, un ressort plus raide dans un sens), un terme pair \(C_2a^2\) apparaît. La fourche se transforme en bifurcation **asymétrique** (transcritique), cas (c) de la figure : d'un côté la structure se stabilise, de l'autre elle s'effondre. Le chapitre 2 le traite en détail.

[AJOUT] **Poids du signe de \(C_3\).** Avec \(C_3 < 0\), le terme cubique n'est plus un frein mais un accélérateur. Les branches bifurquées partent vers \(\lambda < \lambda_c\) et sont instables (cas b). Au seuil, aucun équilibre voisin ne retient la structure : elle saute ailleurs. C'est le cas dangereux.

## 7. Le même phénomène vu par l'énergie

[AJOUT] On peut écrire l'équation d'amplitude sous la forme \(\frac{da}{dt} = -\frac{dP}{da}\) avec
\[ P(a) = -(\lambda - \lambda_c)\frac{a^2}{2} + C_3\frac{a^4}{4} \]
Le système « descend la pente » de \(P\), comme une bille sur un terrain. Les équilibres sont les points plats (\(dP/da = 0\)) ; les stables sont les **creux**, les instables les **bosses**.

[[img:docs/ib/energie.png]]

Avant le seuil, \(P\) a un seul creux en \(a = 0\). Après, ce creux devient une bosse et deux creux apparaissent de part et d'autre : les deux positions courbées. Tout le chapitre 2 repose sur cette lecture : **la stabilité se lit sur la forme de l'énergie**, et le seuil est le moment où la courbure en \(a = 0\) s'annule.

## 8. Pourquoi ce cours parle de structures minces

[COURS] Diapo 4 : *une structure peut changer brutalement de comportement sans changer de modèle physique.*

[AJOUT] Une règle en acier se plie entre tes mains alors que l'acier supporte des centaines de mégapascals : elle n'a pas cassé, elle a flambé. Plus une structure est mince (poteau élancé, tôle, coque), plus elle flambe tôt par rapport à la résistance de son matériau. Calculer qu'aucune pièce ne dépasse la limite élastique ne suffit donc pas : il faut aussi vérifier qu'aucun équilibre ne devient instable. C'est l'objet du cours.

[COURS] Mots clés (diapo 18) : **structure** (pièce mécanique), **contraintes** (représentation mathématique des efforts intérieurs), **élasticité** (comportement réversible), **calcul des structures** (calcul des contraintes, en général par ordinateur), **méthode des éléments finis** (la méthode de calcul la plus utilisée, par exemple dans Abaqus).

:::box
**À quoi ça sert en exo**

- Reconnaître dans un énoncé la solution fondamentale (souvent \(a = 0\), la structure non déformée) et la tester par linéarisation.
- Lire sur une équation d'amplitude ou une énergie : \(\lambda_c\) (le coefficient de \(a\) ou de \(a^2\) qui change de signe), la nature de la bifurcation (signe de \(C_3\), présence de \(C_2\)).
- Dessiner le diagramme de bifurcation avec stable en trait plein, instable en pointillés.
:::

:::qcm Vérification — chapitre 1 en profondeur
1. Une poutre droite comprimée au-delà de \(F_c\)…
a) n'est plus en équilibre
b) est toujours en équilibre, mais cet équilibre est instable
c) casse
d) est stable
= b · La force est dans l'axe, donc l'état droit reste un équilibre ; une perturbation infime suffit à le quitter.
2. « Linéariser autour d'un équilibre » veut dire…
a) remplacer la structure par une poutre droite
b) ne garder que les termes dominants pour une perturbation très petite
c) supprimer la charge
d) résoudre l'équation exactement
= b · Par exemple, \(a^3\) est négligé devant \(a\).
3. Quel est le rôle du terme \(-C_3a^3\) avec \(C_3 > 0\) ?
a) Il déclenche l'instabilité
b) Il freine la croissance et fixe l'amplitude de la nouvelle position d'équilibre
c) Il rend la bifurcation asymétrique
d) Il n'a aucun rôle
= b · Sans lui, \(a\) grandirait sans limite.
4. Pourquoi l'équation de la poutre parfaite ne contient-elle que des puissances impaires de \(a\) ?
a) Par convention
b) Parce que le problème ne change pas si on remplace \(a\) par \(-a\) : aucun côté n'est préféré
c) Parce que \(C_2\) est toujours nul
d) Parce que la charge est faible
= b · Symétrie du problème, d'où les solutions par paires \(\pm a\).
5. Que signifie « échange de stabilité » ?
a) La charge change de signe
b) Au point de bifurcation, la stabilité passe de la branche fondamentale aux branches bifurquées
c) La structure change de matériau
d) Les modes s'échangent
= b · Avant \(\lambda_c\), \(a = 0\) est stable ; après, ce sont les branches \(a \neq 0\).
6. Dans le paysage d'énergie \(P(a)\), un équilibre stable correspond à…
a) une bosse
b) un creux
c) un point d'inflexion
d) une valeur nulle de \(P\)
= b · La bille revient au fond du creux.
7. Avec \(C_3 < 0\), que se passe-t-il au seuil ?
a) La poutre se courbe doucement
b) Aucun équilibre voisin stable n'existe : la structure saute vers un autre état
c) Rien
d) La charge critique double
= b · Bifurcation symétrique instable (sous-critique).
:::
