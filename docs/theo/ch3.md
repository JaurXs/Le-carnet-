# Chapitre 3 · Mesure de l'information

*Théorie de l'information · cours de Ph. Dufourcq, version native*

:::box
**Où on va**

Au chapitre 1, l'information mesurait **un** choix. Pour un canal, il y a **deux** choses aléatoires : ce qu'on envoie (A) et ce qu'on reçoit (B). Ce chapitre mesure ce que B nous apprend sur A : l'**information mutuelle** \(I(a;b) = \log\frac{p(a\mid b)}{p(a)}\), et sa moyenne \(I(A;B) = H(A) - H(A\mid B)\). Tout repose sur une seule chose : comparer \(p(a\mid b)\) à \(p(a)\).

Légende : [COURS] ton polycopié, [EXPLICATION] développe, [AJOUT] vient de moi.
:::

## 1. Espace probabilisé discret

[COURS] On considère des ensembles finis munis d'une probabilité discrète \(p\) : l'espace probabilisé \((A,p)\). La loi est **uniforme** si \(p(a) = 1/n\), \(n = \operatorname{card}(A)\). Une **variable aléatoire** est une fonction de \(A\) dans un ensemble quelconque ; elle est réelle si elle va dans \(\mathbb R\), et son **espérance** est

\[ E(v) = \sum_{a\in A} p(a)\,v(a). \]

## 2. Espace joint, probabilités conditionnelles

:::box
**Où on va** · *transition ajoutée*

Pour un canal, on regarde les couples (envoyé, reçu). Trois lois en sortent : la **jointe**, les **marginales**, les **conditionnelles**.
:::

[COURS] On considère \(A\times B\), l'ensemble des couples \((a,b)\), muni d'une loi **jointe** \(p_{AB}(a,b)\) : la probabilité d'avoir simultanément \(a\) en entrée et \(b\) en sortie. Les lois **marginales** :

\[ p_A(a) = \sum_{b\in B} p_{AB}(a,b), \qquad p_B(b) = \sum_{a\in A} p_{AB}(a,b). \]

[COURS] La probabilité **conditionnelle** d'avoir \(b\) en sortie sachant \(a\) en entrée (\(p(a)>0\)) :

\[ p(b\mid a) = \frac{p_{AB}(a,b)}{p_A(a)}. \]

[COURS] \(\{A=a\}\) et \(\{B=b\}\) sont **indépendants** si \(p_{AB}(a,b) = p_A(a)\,p_B(b)\) ; si c'est vrai pour tous les couples, les espaces sont indépendants (espace **produit**). Attention : avec \(A = B = \{0,1\}\), \(p_{A\mid B}(0\mid 1)\) peut très bien différer de \(p_{B\mid A}(0\mid 1)\).

:::box
**À retenir**

- Jointe \(p(a,b)\) ; marginales = sommes de lignes ou de colonnes ; conditionnelle \(p(b\mid a) = p(a,b)/p(a)\).
- Indépendance : \(p(a,b) = p(a)p(b)\).
- \(p(a\mid b) \ne p(b\mid a)\) en général.
:::

## 3. Incertitude et information

:::box
**Où on va** · *transition ajoutée*

Recevoir « b s'est produit » modifie la probabilité de a : de \(p(a)\) on passe à \(p(a\mid b)\). L'information, c'est la mesure de cette modification.
:::

[COURS] Fournir une information, c'est lever une incertitude sur l'issue d'une expérience aléatoire. La notion d'information est déjà dans la probabilité conditionnelle : \(p(a\mid b)\) est la probabilité de \(a\) **modifiée** par la nouvelle « \(b\) s'est réalisé ». Ainsi :
- si \(p(a\mid b) \le p(a)\), l'incertitude sur \(a\) **augmente** ;
- si \(p(a\mid b) \ge p(a)\), l'incertitude sur \(a\) **diminue**.

[COURS] Une erreur courante, notamment dans les médias, est de croire la seconde impossible, en pensant qu'« imposer » \(b\) laisse moins de cas pour \(a\). On confond **imposer** \(b\) (ce qui correspond à \(p(a,b)\)) et **connaître** \(b\) (ce qui correspond à \(p(a\mid b)\)). Or

\[ p(a\mid b) - p(a) = \frac{p(a,b) - p(a)p(b)}{p(b)}, \]

nul seulement si \(p(a,b) = p(a)p(b)\) (indépendance). **Chercher une corrélation entre \(a\) et \(b\), c'est estimer si \(p(a\mid b) - p(a)\) est non nul.**

[AJOUT] Dans le poly, la formule est écrite avec « \(p_A(b)\) » au dénominateur : il faut lire \(p_B(b)\).

[COURS] **« Âneries » tirées des médias.**
- « 95 % des accidents de voiture se produisent à moins de 5 km du domicile » ; conclusion : « le conducteur est naturellement moins prudent près de chez lui ». Qu'en pensez-vous ?
- « Le taux d'accident augmente quand il pleut » ; conclusion des politiques : contrôler les pneus, sensibiliser, réduire la vitesse. Analyse complète ?

[AJOUT] **Réponses.**
- **Domicile.** 95 % est \(p(\text{près}\mid\text{accident})\). Pour parler de prudence, il faut comparer \(p(\text{accident}\mid\text{près})\) à \(p(\text{accident}\mid\text{loin})\), c'est-à-dire tenir compte de la part des kilomètres roulés près de chez soi. Si 95 % des trajets sont près du domicile, 95 % des accidents y ont lieu **sans aucune** différence de prudence : \(p(a\mid b) = p(a)\). Le schéma ci-dessous le montre.
- **Pluie.** La corrélation est réelle, mais elle a plusieurs causes possibles : adhérence et visibilité (ce que visent les mesures), mais aussi **plus de trafic** quand il pleut (on prend la voiture au lieu de marcher), d'autres heures, d'autres conducteurs. Une analyse complète compare le taux d'accident **par kilomètre parcouru**, pluie contre temps sec, puis cherche le mécanisme. Sans cela, on peut viser la mauvaise cause.

[[sim:thcond]]

[COURS] Pour mesurer la variation d'incertitude, on prend une fonction **décroissante** et **continue** de la probabilité : le logarithme, justifié au chapitre 1. On note \(I(a)\) l'incertitude sur \(a\), ou **information propre** :

\[ I(a) = -\log_2 p(a). \]

L'information « \(b\) est réalisé » diminue l'incertitude sur \(a\) de

\[ I(a) - I(a\mid b) = \log\frac{p(a\mid b)}{p(a)}, \]

l'**information mutuelle** de \(a\) et \(b\).

[COURS] Pour deux événements indépendants, \(I(a,b) = I(a) + I(b)\). Si l'on ajoute un axiome dit **de regroupement**, le logarithme est la **seule** fonction possible : \(I(a) = \lambda\log p(a)\) avec \(\lambda<0\), \(\lambda\) fixant l'unité. Le **bit** est l'information fournie par le choix d'une alternative parmi deux équiprobables : \(I(0) = \lambda\log_2\tfrac12 = -\lambda = 1\), d'où \(I(a) = -\log_2 p(a)\).

[AJOUT] Le poly écrit ici « \(I(a) = \log_e p(a)\) avec \(<0\) » : le symbole \(\lambda\) a sauté à l'impression. Lis \(I(a) = \lambda\log p(a)\), \(\lambda<0\) ; en base 2, la condition « une alternative équiprobable = 1 bit » donne \(\lambda = -1\).

[COURS] Le bit est à prendre au sens de *binary unit*, pas *binary digit* : la confusion vient de ce qu'il faut \(n\) symboles binaires pour représenter \(n\) bits d'information. **Exemple** : 16 lettres équiprobables, \(I(a) = -\log_2\frac1{16} = 4\) bits, et il faut bien 4 chiffres binaires. Cela n'est vrai que parce que les lettres sont **équiprobables** ; sinon l'information propre moyenne peut être strictement inférieure à 4.

:::box
**À retenir**

- Connaître b fait passer \(p(a)\) à \(p(a\mid b)\) : l'incertitude peut monter **ou** baisser.
- Corrélation ⟺ \(p(a\mid b) \ne p(a)\). Pourcentage « parmi les accidents » ≠ risque.
- \(I(a) = -\log_2 p(a)\) ; information mutuelle \(I(a;b) = \log\frac{p(a\mid b)}{p(a)}\).
- 1 bit = une alternative équiprobable (unité), à ne pas confondre avec un chiffre binaire.
:::

## 4. Information mutuelle, information propre

:::box
**Où on va** · *transition ajoutée*

On étudie le signe de \(I(a;b)\), puis on l'applique au canal binaire symétrique : recevoir un 0 rend-il le 0 envoyé plus probable ?
:::

[COURS] L'information mutuelle entre \(\{A=a\}\) et \(\{B=b\}\) :

\[ I(a;b) = \log\frac{p(a\mid b)}{p(a)} = I(b;a) = \log_2\frac{p(a,b)}{p(a)p(b)}, \]

car \(p(a,b) = p(a\mid b)p(b) = p(b\mid a)p(a)\). Son signe :
- \(I(a;b) > 0\) : si l'un se réalise, la probabilité de l'autre **augmente** ;
- \(I(a;b) < 0\) : elle **diminue** ;
- \(I(a;b) = 0\) : les deux événements sont **indépendants**.

[COURS] **Exemple : canal binaire symétrique.** Entrées \(a_1,a_2\) équiprobables, sorties \(b_1,b_2\). La matrice de transition \(\Pi_{ij} = p(b_j\mid a_i)\) vaut

\[ \Pi = \begin{pmatrix} 1-p & p \\ p & 1-p \end{pmatrix}. \]

Donc \(p(a_i,b_j) = \Pi_{ij}\,p(a_i)\) ; avec \(p(a_1)=p(a_2)=\frac12\) : \(p(a_1,b_1) = p(a_2,b_2) = \frac{1-p}2\), \(p(a_1,b_2) = p(a_2,b_1) = \frac p2\), et \(p(b_1) = p(b_2) = \frac12\). D'où

\[ I(a_1;b_1) = I(a_2;b_2) = \log 2(1-p) = 1 + \log(1-p), \qquad I(a_1;b_2) = I(a_2;b_1) = \log 2p = 1+\log p. \]

[COURS] Si \(p<\frac12\), \(I(a_1;b_1)>0\) et \(I(a_1;b_2)<0\) : observer \(b_1\) rend \(a_1\) plus probable, observer \(b_2\) le rend moins probable. Si \(p>\frac12\), c'est l'inverse. Si \(p=\frac12\), toutes les informations mutuelles sont nulles : entrée et sortie sont indépendantes, **ce qui n'est pas souhaitable**.

[[sim:thbsc]]

[COURS] **Information mutuelle d'un événement avec lui-même.** Si \(\{B=b\}\) détermine \(\{A=a\}\) (\(p(a\mid b)=1\)), alors \(I(a;b) = \log\frac1{p(a)} = I(a)\) : c'est la quantité **maximale** d'information que peut fournir \(\{A=a\}\), son information propre. Elle est toujours positive ou nulle ; plus l'événement est improbable, plus elle est grande ; un événement certain n'apporte rien. « Il suffit de regarder un journal télévisé pour s'en convaincre… Par définition, l'information est **catastrophiste** : \(I = -\log p\). »

[COURS] **Information propre conditionnelle** : \(I(a\mid b) = -\log p(a\mid b)\), l'information fournie par \(a\) quand on sait déjà \(b\). Donc

\[ I(a;b) = I(a) - I(a\mid b). \]

:::box
**À retenir**

- \(I(a;b)\) est **symétrique** et peut être **négative** (b rend a moins probable).
- Canal binaire symétrique, entrées équiprobables : \(I(a_1;b_1) = 1+\log(1-p)\) ; à \(p = \frac12\), le canal ne transmet rien.
- \(I(a;a) = I(a)\) : l'information propre est le maximum de l'information mutuelle.
:::

## 5. Information mutuelle moyenne, entropie

:::box
**Où on va** · *transition ajoutée*

On moyenne tout sur les couples : on obtient \(I(A;B)\), \(H(A)\), \(H(A\mid B)\), reliés par \(I(A;B) = H(A) - H(A\mid B)\). Deux théorèmes : \(H \le \log n\), et \(I(A;B) \ge 0\) (connaître B n'augmente jamais l'incertitude **en moyenne**).
:::

[COURS] **Information mutuelle moyenne** :

\[ I(A;B) = \sum_{a,b} p(a,b)\,I(a;b) = \sum_{a,b} p(a,b)\log\frac{p(a,b)}{p(a)p(b)}. \]

[COURS] Moyenne de l'information propre = **entropie** :

\[ H(A) = \sum_a p(a)I(a) = -\sum_a p(a)\log p(a). \]

[AJOUT] Le poly écrit la seconde égalité sans le signe moins ; il est indispensable (sinon H serait négative).

[COURS] **Entropie conditionnelle** de A sachant B (moyenne de l'information propre conditionnelle) :

\[ H(A\mid B) = -\sum_{a,b} p(a,b)\log p(a\mid b), \qquad \text{et} \qquad I(A;B) = H(A) - H(A\mid B). \]

[COURS] Le poly ajoute : « si A et B sont indépendants l'information mutuelle moyenne est nulle, sans que la réciproque soit obligatoirement vraie ».

[AJOUT] **Correction.** La réciproque **est** vraie, et c'est la Proposition 2 juste en dessous : \(I(A;B) = 0\) **si et seulement si** A et B sont indépendants. (C'est la corrélation linéaire, pas l'information mutuelle, qui peut être nulle sans indépendance. C'est même un grand avantage de l'information mutuelle : elle détecte **toute** dépendance.)

[COURS] Outil des preuves : pour tout \(x>0\), \(\ln x \le x-1\), égalité seulement en \(x=1\).

:::box
**Théorème 1 (cours)**

\((A,p)\) de cardinal \(n\) : \(H(A) \le \log_2 n\), égalité **ssi** la loi est uniforme.

Preuve : \(H_e(A) - \ln n = \sum_a p(a)\ln\frac{1}{n\,p(a)} \le \sum_a p(a)\Big(\frac1{n\,p(a)} - 1\Big) = \sum_a \frac1n - \sum_a p(a) = 0.\)
:::

[AJOUT] Le poly conclut « égalité si et seulement si \(p(a) = 1\) pour tout a » : il faut lire \(p(a) = 1/n\) (c'est le cas \(x = \frac{1}{np(a)} = 1\)).

[COURS] Une source de taille \(2^r\) a donc une entropie **au plus \(r\) bits** (déjà vu au chapitre 1, ici démontré).

:::box
**Proposition 2 (cours)**

\(I(A;B) \ge 0\), nulle **ssi** A et B sont indépendants.

Preuve : \(-I(A;B) = K\sum p(a,b)\ln\frac{p(a)p(b)}{p(a,b)} \le K\sum p(a,b)\Big(\frac{p(a)p(b)}{p(a,b)}-1\Big) = K\Big(\sum p(a)p(b) - \sum p(a,b)\Big) = 0\), \(K>0\) (changement de base).
:::

[COURS] **En moyenne, connaître b diminue toujours l'incertitude sur A**, sauf si A et B sont indépendants, auquel cas aucune information n'est apportée.

[EXPLICATION] « En moyenne » est essentiel : un b particulier peut **augmenter** l'incertitude sur A (\(I(a;b)<0\) au § 4), mais la moyenne sur tous les b ne peut pas. Le schéma montre les quatre quantités comme des aires : \(H(A)\) et \(H(B)\) se recouvrent sur \(I(A;B)\).

[[sim:thvenn]]

:::box
**À retenir**

- \(I(A;B) = H(A) - H(A\mid B) = H(B) - H(B\mid A) \ge 0\).
- \(I(A;B) = 0 \iff\) A et B indépendants (dans les deux sens, contrairement à ce que dit le poly).
- \(H(A) \le \log_2 n\), égalité ssi uniforme.
- Un b particulier peut tromper ; la moyenne, jamais.
:::

## Vérification des connaissances

:::qcm Chapitre 3 · mesure de l'information
1. 95 % des accidents ont lieu à moins de 5 km du domicile. Quelle probabilité ce chiffre donne-t-il ?
a) p(accident | près du domicile)
b) p(près du domicile | accident)
c) p(accident)
d) p(près du domicile)
= b · Pour juger la prudence il faudrait p(accident | près) contre p(accident | loin).
2. Si 95 % des kilomètres sont roulés près du domicile et que le risque par km est partout le même, la part des accidents près du domicile est…
a) 5 %
b) 50 %
c) 95 %
d) impossible à dire
= c · p(près | accident) = p(près) quand l'accident est indépendant du lieu.
3. Connaître b peut-il rendre a moins probable qu'avant ?
a) jamais
b) oui : \(p(a\mid b) < p(a)\), information mutuelle négative
c) seulement si a et b sont indépendants
d) seulement en base 2
= b · Exemple : canal binaire symétrique avec p < ½, recevoir \(b_2\) rend \(a_1\) moins probable.
4. Canal binaire symétrique, p = 0,1, entrées équiprobables. \(I(a_1;b_1)\) vaut…
a) \(1 + \log_2 0{,}9 \approx 0{,}85\) bit
b) 1 bit
c) 0
d) \(1+\log_2 0{,}1\)
= a · Recevoir \(b_1\) fait passer \(p(a_1)\) de 0,5 à 0,9 : \(\log_2(0{,}9/0{,}5)\).
5. Pour quel p le canal binaire symétrique ne transmet-il rien ?
a) p = 0
b) p = 1/2
c) p = 1
d) jamais
= b · À p = 1 il inverse tout, ce qui transmet parfaitement (il suffit de réinverser).
6. \(I(a;a)\) (information mutuelle d'un événement avec lui-même) vaut…
a) 0
b) 1
c) \(-\log p(a)\), l'information propre
d) \(+\infty\)
= c · C'est le maximum d'information que a peut fournir.
7. Quelle relation est vraie ?
a) \(I(A;B) = H(A) + H(A\mid B)\)
b) \(I(A;B) = H(A) - H(A\mid B)\)
c) \(H(A\mid B) \ge H(A)\)
d) \(I(A;B) \le 0\)
= b · Et donc \(H(A\mid B) \le H(A)\).
8. \(I(A;B) = 0\). Que peut-on conclure ?
a) rien de précis
b) A et B sont indépendants
c) A et B sont égaux
d) H(A) = 0
= b · Proposition 2 : nulle ssi indépendants. Le poly affirme le contraire juste avant : c'est une erreur.
9. Deux variables ont une corrélation linéaire nulle. Sont-elles indépendantes ?
a) oui toujours
b) pas forcément ; si leur information mutuelle est nulle, alors oui
c) oui si elles sont discrètes
d) non jamais
= b · Exemple : X uniforme sur {−1, 0, 1}, Y = X² : corrélation nulle, mais Y dépend de X.
10. 16 lettres non équiprobables : l'information propre moyenne est…
a) toujours 4 bits
b) au plus 4 bits, égale à 4 seulement si uniforme
c) au moins 4 bits
d) 16 bits
= b · Théorème 1.
11. Que veut dire « bit » dans « 4 bits d'information » ?
a) quatre chiffres binaires obligatoirement
b) une unité : 4 fois l'information d'une alternative équiprobable
c) 4 octets
d) 4 lettres
= b · *Binary unit* ; il faut au moins autant de chiffres binaires pour l'écrire.
12. Pourquoi le logarithme pour mesurer l'information ?
a) par habitude
b) c'est la seule fonction décroissante et continue de p qui rend l'information additive pour des événements indépendants (avec l'axiome de regroupement)
c) parce que p est petit
d) pour avoir des entiers
= b · \(I(a,b) = I(a)+I(b)\) quand \(p(a,b) = p(a)p(b)\).
:::
