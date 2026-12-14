# Chapitre 4 · Illustrations : variables, tri, cryptographie

*Théorie de l'information · cours de Ph. Dufourcq, version native*

:::box
**Où on va**

Trois usages de l'entropie. (1) Comparer **ce que différentes variables nous apprennent** d'une même expérience (le dé). (2) **Borner un nombre de questions** avant même de chercher une stratégie (reclasser 10 cartons). (3) Définir le **secret parfait** et prouver qu'il exige une clé au moins aussi « riche » que le message (Vernam, théorème de Shannon).

Légende : [COURS] ton polycopié, [EXPLICATION] développe, [AJOUT] vient de moi.
:::

## 1. Épreuve aléatoire et choix de la variable

:::box
**Où on va** · *transition ajoutée*

Une même expérience peut être observée de façon plus ou moins fine. L'entropie classe ces observations.
:::

[COURS] **Exemple 1.** On lance un dé non pipé et on considère :
- \(X_1\) = 0 si le nombre tiré est pair, 1 s'il est impair ;
- \(X_2\) = 0 pour 1 ou 2, 1 pour 3 ou 4, 2 pour 5 ou 6 ;
- \(X_3\) = le nombre tiré.

Intuitivement, \(X_3\) renseigne plus que \(X_2\), qui renseigne plus que \(X_1\). L'entropie le mathématise.

:::box
**Définition (cours) · Entropie d'une variable aléatoire discrète**

\[ H(X) = -\sum_x P(X=x)\log_2 P(X=x) \]

en **shannons** (ou bits). L'entropie de l'expérience elle-même, d'issues \(a_1,\dots,a_N\), est \(H(E) = -\sum P(a_i)\log P(a_i)\) : la définition physique (thermodynamique) de l'entropie, mesure du désordre. **X renseigne totalement sur l'expérience si \(H(X) = H(E)\).**
:::

[COURS] Si X est équidistribuée sur \(n\) valeurs, \(H(X) = \log n\), et c'est le maximum parmi les variables à \(n\) valeurs : une variable apporte en moyenne le plus d'information quand toutes ses valeurs sont également probables. Pour le dé :

\[ H(X_1) = \log 2 < H(X_2) = \log 3 < H(X_3) = \log 6, \]

et l'incertitude totale de l'expérience est \(\log 6\).

[[sim:thdice]]

:::box
**À retenir**

- \(H(X)\) mesure ce qu'**apprendre X** nous apprend en moyenne.
- \(X\) renseigne totalement sur l'expérience ssi \(H(X) = H(E)\) (dé : seule \(X_3\)).
- Une fonction de l'expérience ne peut pas avoir plus d'entropie que l'expérience.
:::

## 2. Reclasser 10 cartons : borner avant de chercher

[COURS] **Exemple 2.** On vous présente 10 cartons portant des nombres tous différents, face cachée. Vous pouvez demander « le nombre de ce carton est-il plus élevé que celui-là ? ». Vous payez 1 franc par question et recevez 15 francs quand vous savez réordonner les cartons. Jouez-vous ?

[COURS] Il y a \(10!\) ordres possibles ; l'incertitude vaut \(\log_2(10!) \approx 21{,}8\). Chaque réponse apporte **au plus un shannon**. Il faudra donc, du point de vue de la théorie de l'information, 22 questions en moyenne pour reconstituer l'ordre : **il ne faut pas jouer !** L'argument est heuristique : il ne dit pas quelles questions poser.

[EXPLICATION] La force de l'argument : il vaut pour **toute** stratégie, même celle qu'on n'a pas inventée. Une question oui/non a deux réponses, donc \(q\) questions distinguent au plus \(2^q\) cas ; pour séparer \(10! = 3\,628\,800\) ordres il faut \(2^q \ge 10!\), soit \(q \ge 22\) au pire, et l'entropie donne au moins 21,8 en moyenne. Le meilleur tri par comparaisons connu pour 10 éléments utilise 22 comparaisons au pire : la borne est atteinte.

[[sim:thsort]]

:::box
**À retenir**

- Nombre de questions ≥ incertitude / information maximale par question.
- Trier \(n\) objets par comparaisons : au moins \(\log_2(n!)\) questions (10 cartons : ≈ 22 > 15 francs).
:::

## 3. Entropie conditionnelle

[COURS] **Exemple 3.** Pour la cryptographie, la quantité importante est l'**entropie conditionnelle** de X sachant Y :

\[ H(X\mid Y) = -\sum_{x,y} p(X=x, Y=y)\log p(X=x\mid Y=y), \]

l'incertitude qui **reste** sur X quand on connaît Y. Remarque :

\[ H(X,Y) = H(Y) + H(X\mid Y) : \]

l'information apportée par X et Y vaut celle de Y seule plus celle de X quand on connaît déjà Y.

[EXPLICATION] Avec le dé : \(H(X_3\mid X_1) = \log 3\) (savoir « pair » laisse 3 faces), et \(H(X_1) + H(X_3\mid X_1) = \log 2 + \log 3 = \log 6 = H(X_3)\). Le schéma du § 1 affiche ces valeurs.

## 4. Application à la cryptographie

:::box
**Où on va** · *transition ajoutée*

Shannon traduit « secret » en entropie : un chiffrement est parfait si voir le message chiffré **ne change rien** à l'incertitude sur le message clair.
:::

[COURS] Modèle de Shannon : le message clair \(M\) est une variable aléatoire (ensemble des messages possibles), le chiffré \(C\) aussi ; avec la clé \(K\), \(C = f(K,M)\), \(f\) = fonction de chiffrement. L'incertitude du système est \(H(M)\) : un cryptanalyste doit obtenir de l'ordre de \(H(M)\) informations pour retrouver M. A priori il ne connaît que le système utilisé et C.

:::box
**Définition (cours) · Système parfait**

\[ H(M\mid C) = H(M) \]

La connaissance du chiffré n'apporte **aucune** information sur le clair.
:::

## 5. Le chiffre de Vernam

[COURS] On chiffre une phrase de \(m\) lettres. Messages, clés et chiffrés possibles ont tous pour cardinal \(n = 26^m\). Toutes les clés sont équiprobables : \(P(K=k) = \frac1n = \frac1{26^m}\). Pour tout clair \(x\) et tout chiffré \(y\), \(P(M=x\mid C=y) = P(M=x)\), d'où \(H(M\mid C) = H(M)\) : **le chiffre de Vernam est parfait**.

[EXPLICATION] Vernam : chaque lettre est décalée d'un nombre tiré au hasard, indépendamment, entre 0 et 25 (la clé a la longueur du message). Un chiffré donné, « QXK », peut venir de **n'importe quel** clair de 3 lettres, avec exactement une clé chacun ; comme toutes les clés sont équiprobables, voir C ne favorise aucun clair. Le schéma montre ce qui se passe quand la clé est **trop courte** (moins de décalages possibles) : C se met à renseigner sur M.

[[sim:thvern]]

:::box
**Théorème (cours, Shannon)**

Si un système cryptographique est parfait, alors \(H(K) \ge H(M)\).
:::

[COURS] L'information contenue dans la clé (sa taille) est au moins aussi grande que celle du message en clair : **il ne sert à rien d'inventer un système dont la clé serait plus courte que le message et qui serait aussi sûr que Vernam**. La théorie de Shannon prouve que c'est impossible.

[COURS] **Preuve.** Pour tout système :
\[ H(M\mid C) \le H((M,K)\mid C) = H(K\mid C) + H(M\mid C,K). \]
Le chiffrement est réversible : connaître C et K détermine M, donc \(H(M\mid C,K) = 0\). Ainsi \(H(M\mid C) \le H(K\mid C) \le H(K)\). Si le système est parfait, \(H(M) = H(M\mid C) \le H(K)\).

[EXPLICATION] Les trois briques : (1) ajouter une inconnue (K) ne diminue pas l'incertitude ; (2) la règle de la chaîne du § 3 ; (3) conditionner ne fait jamais augmenter l'entropie, \(H(K\mid C)\le H(K)\) (Proposition 2 du chapitre 3). Conséquence pratique : la sécurité des chiffrements courants (AES, RSA) n'est **pas** parfaite au sens de Shannon ; elle repose sur la difficulté de calcul, pas sur l'impossibilité d'information.

:::box
**À retenir**

- Parfait ⟺ \(H(M\mid C) = H(M)\) : le chiffré n'apprend rien.
- Vernam (clé aléatoire, uniforme, aussi longue que le message, jamais réutilisée) est parfait.
- Shannon : parfait ⇒ \(H(K) \ge H(M)\). Une clé plus courte ne peut pas être parfaite.
- Preuve en une ligne : \(H(M) = H(M\mid C) \le H(K\mid C) + H(M\mid C,K) = H(K\mid C) \le H(K)\).
:::

## Vérification des connaissances

:::qcm Chapitre 4 · illustrations et cryptographie
1. Dé équilibré, \(X_2\) = {1,2}→0, {3,4}→1, {5,6}→2. \(H(X_2)\) vaut…
a) 1 bit
b) \(\log_2 3 \approx 1{,}58\) bit
c) \(\log_2 6\)
d) 2 bits
= b · Trois valeurs équiprobables.
2. Laquelle des variables du dé renseigne totalement sur l'expérience ?
a) \(X_1\)
b) \(X_2\)
c) \(X_3\)
d) aucune
= c · \(H(X_3) = \log 6 = H(E)\).
3. \(H(X_3\mid X_1)\) (le résultat sachant la parité) vaut…
a) 0
b) \(\log_2 3\)
c) \(\log_2 6\)
d) 1
= b · Il reste 3 faces équiprobables ; et \(\log 2 + \log 3 = \log 6\).
4. Reclasser 10 cartons coûte au moins combien de questions « plus grand que ? » en moyenne ?
a) 10
b) environ 22
c) 45
d) 3,6 millions
= b · \(\log_2(10!) \approx 21{,}8\), chaque réponse vaut au plus 1 bit.
5. Pourquoi « chaque réponse apporte au plus un shannon » ?
a) parce que la réponse a 2 issues, et l'entropie de 2 issues est au plus \(\log_2 2 = 1\)
b) parce que les cartons sont 10
c) par définition du franc
d) parce que les nombres sont différents
= a · Théorème \(H \le \log n\) avec n = 2.
6. Un système cryptographique est parfait si…
a) \(H(M\mid C) = 0\)
b) \(H(M\mid C) = H(M)\)
c) \(H(K) = 0\)
d) \(H(C) = H(M)\)
= b · \(H(M\mid C) = 0\) serait l'inverse : C révélerait tout.
7. Dans la preuve de Shannon, pourquoi \(H(M\mid C,K) = 0\) ?
a) parce que la clé est aléatoire
b) parce qu'avec le chiffré et la clé, on déchiffre : M est déterminé
c) parce que M est uniforme
d) parce que H est toujours nulle
= b · Le chiffrement est réversible.
8. On chiffre un texte de 1 000 lettres avec une clé aléatoire de 20 lettres répétée. Le système peut-il être parfait ?
a) oui, si la clé est aléatoire
b) non : \(H(K) \le 20\log_2 26 \approx 94\) bits, très inférieur à H(M) pour un texte de 1 000 lettres
c) oui, si on la change chaque jour
d) cela dépend de l'alphabet
= b · Shannon : parfait ⇒ \(H(K)\ge H(M)\).
9. Vernam avec une clé dont chaque décalage est choisi seulement parmi {0, 1, 2}. Conséquence ?
a) toujours parfait
b) plus parfait : un chiffré ne peut venir que de 3 clairs par lettre, il renseigne sur M
c) plus sûr
d) impossible à déchiffrer
= b · \(H(K)\) baisse et \(H(M\mid C) < H(M)\).
10. La règle de la chaîne s'écrit…
a) \(H(X,Y) = H(X) + H(Y)\) toujours
b) \(H(X,Y) = H(Y) + H(X\mid Y)\)
c) \(H(X,Y) = H(X\mid Y) - H(Y)\)
d) \(H(X,Y) = H(X)H(Y)\)
= b · La somme simple n'est vraie que pour X, Y indépendants.
:::
