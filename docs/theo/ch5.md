# Chapitre 5 · Codage des sources discrètes

*Théorie de l'information · cours de Ph. Dufourcq, version native*

:::box
**Où on va**

On boucle la boucle du chapitre 1 : le nombre moyen de questions devient le **nombre moyen de bits par lettre** d'un code. Trois étapes : (1) ce qu'est un code **déchiffrable** (et un code **préfixe**) ; (2) l'**efficacité** \(E = H/\bar m\) et ce que donnent les codes de **longueur fixe** ; (3) le **premier théorème de Shannon** : en codant par blocs de \(l\) lettres, on approche l'entropie d'aussi près qu'on veut, avec \(l > \frac{1}{\varepsilon H}\).

Légende : [COURS] ton polycopié, [EXPLICATION] développe, [AJOUT] vient de moi.
:::

## 1. Code et codage

:::box
**Où on va** · *transition ajoutée*

Les mots et notations dont tout le chapitre a besoin.
:::

[COURS] On code une source discrète sans mémoire en une suite binaire ; le décodage doit retrouver exactement la suite de lettres. Le nombre minimal moyen de symboles binaires par lettre sera l'**entropie** de la source.

[COURS] Exemple célèbre : le **code Morse**. La lettre e, très fréquente, est « · » ; la lettre q, moins fréquente, a un mot plus long. Ce sont des **codes à longueur variable**, ou simplement **codes**.

[AJOUT] Le poly écrit q = « · · − − » ; en Morse international, q = « − − · − » (« · · − − » est le Ü). L'idée du cours ne change pas.

[COURS] Notations : \(A^*\) = ensemble des **mots** sur l'alphabet \(A\), y compris le mot vide \(\varepsilon\) ; \(uv\) = concaténation ; \(|u|\) = nombre de lettres de \(u\). Un **codage** est une application **injective** de \(A^*\) dans \(\{0,1\}^*\). Cas particulier : on associe à chaque lettre \(a\) un mot \(c(a)\), et on code un mot par concaténation \(c(u_1\dots u_n) = c(u_1)\dots c(u_n)\). On note \(C = \{c(a) \mid a\in A\}\). \(c\) définit un codage si elle est injective sur \(A^*\) : le code est **à déchiffrage unique**.

:::box
**Définitions (cours) · Efficacité**

Longueur moyenne : \( \bar m = \sum_{a\in A} p(a)\,|c(a)| \).

Efficacité du **code** : \( E = \dfrac{H(A)}{\bar m} \).

Efficacité du **codage** : \( \displaystyle\lim_{k\to\infty}\frac{H(A)}{\bar m_k/k} \), où \(\bar m_k\) = nombre moyen de bits pour une suite de \(k\) lettres. Pour une source sans mémoire, \(\bar m_k = \sum_{|u|=k} p(u)|c(u)| = k\bar m\) : l'efficacité du codage égale celle du code.
:::

## 2. Codes déchiffrables, codes préfixes

:::box
**Où on va** · *transition ajoutée*

Tous les ensembles de mots ne se décodent pas sans ambiguïté. Les codes **préfixes** si : ce sont exactement les feuilles d'un arbre de questions du chapitre 1.
:::

[COURS] Un ensemble de mots \(C\) est un **code** (à déchiffrage unique) ssi pour tous mots \(u_1,\dots,u_n\) et \(v_1,\dots,v_m\) de \(C\), \(u_1\dots u_n = v_1\dots v_m\) implique \(n = m\) et \(u_i = v_i\).

[COURS] Un ensemble **préfixe** (aucun mot n'est le début d'un autre) est un code : un **code préfixe**. Il se représente par un arbre \(k\)-aire (\(k\) = taille de l'alphabet du code) : chaque nœud est un mot, le père de \(a_1\dots a_k\) est \(a_1\dots a_{k-1}\), la racine est le mot vide. Le code est préfixe ssi ses mots sont **les feuilles** de l'arbre. Un ensemble de mots de même longueur est un code : un **code de longueur fixe**.

[EXPLICATION] Pourquoi un code préfixe se décode sans ambiguïté et **sans attendre** : on lit les bits en descendant l'arbre ; dès qu'on touche une feuille, on sait que le mot est fini (aucun mot plus long ne commence pareil). Contre-exemple : {0, 01, 10} n'est pas préfixe, et « 010 » se lit 0·10 **ou** 01·0. Le schéma permet de tester tes propres codes.

[[sim:thprefix]]

:::corrige Facultatif · l'inégalité de Kraft (hors poly, utile pour comprendre)
Un code préfixe binaire de longueurs \(l_1,\dots,l_n\) existe **ssi** \(\sum_i 2^{-l_i} \le 1\) (chaque mot de longueur \(l\) « consomme » \(2^{-l}\) de l'arbre). McMillan : tout code à déchiffrage unique vérifie aussi cette inégalité, donc on ne perd rien à se limiter aux codes préfixes. C'est elle qui donne \(\bar m \ge H\) en une ligne avec l'inégalité de Gibbs du chapitre 1.
:::

:::box
**À retenir**

- Code = déchiffrage **unique** de toute concaténation.
- Préfixe (aucun mot n'en commence un autre) ⇒ code, et décodage **instantané** ; mots = feuilles de l'arbre.
- Longueur fixe ⇒ code.
:::

## 3. Codage avec un code de longueur fixe

:::box
**Où on va** · *transition ajoutée*

Le plus simple : tous les mots ont \(m\) bits. On voit ce que cela coûte, et l'astuce qui améliore tout : coder des **paires**, des **triplets** de lettres.
:::

[COURS] Une source de cardinal \(n\) se code avec un code de longueur fixe \(m\) tel que \(\log_2 n \le m < 1 + \log_2 n\). Efficacité \(E = H(A)/m\le 1\), avec \(E = 1\) ssi \(H(A) = \log_2 n\) (lettres **équiprobables**) **et** \(m = \log_2 n\) (\(n\) **puissance de 2**).

[COURS] **Exemple.** Chiffres 0 à 9 équiprobables, code de longueur 4 (0000, 0001, …, 1001). Efficacité \(\log_2 10/4 \approx 0{,}83\). On code plutôt les **paires** : \(A^2 = \{00,\dots,99\}\), 100 éléments équiprobables, \(H(A^2) = 2H(A)\) ; \(2^7 = 128 \ge 100\), code de longueur 7, efficacité \(2\log_2 10/7 \approx 0{,}95\). Avec \(A^3\) : 0,996.

[COURS] En général on considère \(A^l\) muni de la loi produit, \(H(A^l) = l\,H(A)\).

:::box
**Proposition 3 (cours)**

Il existe un code de longueur constante \(m_l\) pour \(A^l\) tel que
\[ \log_2 n \le \frac{m_l}{l} < \frac1l + \log_2 n. \]
(Appliquer \(\log_2 n^l \le m_l < 1 + \log_2 n^l\).)
:::

[COURS] Avec \(\bar m = m_l/l\) : \(E_l = \frac{lH(A)}{m_l} = \frac{H(A)}{\bar m}\) et \(\bar m \to \log_2 n\), donc

\[ \lim_{l\to\infty} E_l = \frac{H(A)}{\log_2 n}. \]

[COURS] Si \(H(A) < \log_2 n\), il est **impossible** d'approcher un codage optimal avec un code de longueur fixe ; pour une source uniforme, l'efficacité peut être arbitrairement proche de 1. « Plus l'entropie du message est faible, plus l'efficacité théorique maximale du codage est faible » (en longueur fixe). Dit dans le langage courant : il faut « brouiller les pistes ». Ce résultat est à la base du premier théorème de Shannon.

[[sim:thfix]]

:::box
**À retenir**

- Longueur fixe : \(E = H/m\) ; \(E = 1\) ssi uniforme **et** \(n = 2^m\).
- Coder par blocs de \(l\) lettres réduit le gaspillage d'arrondi à moins de \(1/l\) bit par lettre.
- Mais en longueur fixe, \(E \to H/\log_2 n\) : une source non uniforme exige des longueurs **variables**.
:::

## 4. Le premier théorème de Shannon

:::box
**Où on va** · *transition ajoutée*

On combine les deux idées : longueurs **variables** (les mots courts pour les lettres probables) **et** blocs de \(l\) lettres. Le gaspillage tombe sous \(1/l\) bit par lettre, et l'efficacité tend vers 1.
:::

[COURS] Pour une source discrète sans mémoire, le cours énonce (sans démonstration) trois propositions :
1. Pour toute source codée en binaire avec une longueur moyenne \(\bar m\) : \(E = \dfrac{H(A)}{\bar m} < 1\).
2. Il existe un code de longueur moyenne \(\bar m\) avec \(H(A) \le \bar m < H(A) + 1\).
3. Il existe un code pour \(A^l\) de longueur moyenne \(\bar M_l\) avec \(H(A) \le \dfrac{\bar M_l}{l} < H(A) + \dfrac1l\).

[AJOUT] **Correction de la proposition 1 :** c'est \(E \le 1\), pas \(<1\). L'égalité arrive quand toutes les probabilités sont des puissances de ½ : la source ½, ¼, ⅛, ⅛ du chapitre 2 codée par 0, 10, 110, 111 a \(\bar m = H = 1{,}75\), donc \(E = 1\) exactement. La proposition 2 se réalise par exemple avec les longueurs \(l_i = \lceil -\log_2 p_i\rceil\) (code de Shannon), ou mieux avec le code de **Huffman**, qui est optimal ; la 3 s'obtient en appliquant la 2 à \(A^l\), dont l'entropie est \(lH(A)\).

:::box
**Premier théorème de Shannon (cours)**

Pour toute source discrète sans mémoire, il existe un codage injectif dont l'efficacité est **arbitrairement proche de 1** : pour tout \(\varepsilon>0\), il existe un codage d'efficacité \(> 1-\varepsilon\). Pour augmenter l'efficacité, il faut augmenter \(l\).
:::

[COURS] **Preuve.** On fixe \(l\). Pour coder \(N = kl + r\) lettres (\(0\le r<l\)), on code les \(k\) premiers \(l\)-uplets avec le code de \(A^l\) ; le bloc restant (\(r\) lettres) est complété par \(l-r\) lettres aléatoires et codé pareil ; on transmet aussi \(r\) en binaire sur \(\log_2 l\) bits, pour l'injectivité. Il faut en moyenne \((k+1)\bar M_l + \log_2 l\) bits pour \(N\) lettres, soit par lettre
\[ \frac{\log_2 l + (k+1)\bar M_l}{kl + r} \xrightarrow[N\to\infty]{} \frac{\bar M_l}{l} = \bar m. \]
Avec \(E = H(A)/\bar m\) et la proposition 3 : \(\dfrac1E < 1 + \dfrac{1}{lH(A)}\). On choisit
\[ l > \frac{1}{\varepsilon H(A)}. \]

[EXPLICATION] Dernier pas, détaillé : \(\frac1E < 1+\frac{1}{lH}\) donne \(E > \frac{1}{1+1/(lH)} > 1-\frac{1}{lH}\) (car \(\frac1{1+x} > 1-x\) pour \(x>0\)) ; si \(\frac1{lH} < \varepsilon\), alors \(E > 1-\varepsilon\).

:::box
**Critère de dimension du codage (cours)**

Pour obtenir une efficacité \(1-\varepsilon\), connaissant l'entropie du message, il faut travailler sur des blocs \(A^l\) avec
\[ l > \frac{1}{\varepsilon\,H(A)}. \]
:::

[EXPLICATION] Lecture : plus la source a **peu** d'entropie, plus il faut de longs blocs. Une source binaire très biaisée (\(p = 0{,}05\), \(H \approx 0{,}29\) bit) coûte au moins 1 bit par lettre si on la code lettre à lettre (efficacité 29 %) ; il faut des blocs pour regrouper beaucoup de « 0 » dans un mot court. Le schéma calcule le code de Huffman des blocs et montre \(\bar M_l/l\) descendre vers H.

[[sim:thshan]]

:::box
**À retenir**

- \(H \le \bar m\) pour tout code ; il existe un code avec \(\bar m < H+1\) ; par blocs, \(\bar M_l/l < H + \frac1l\).
- Premier théorème de Shannon : efficacité aussi proche de 1 qu'on veut, en codant par blocs.
- Dimension : \(l > \frac{1}{\varepsilon H}\) pour \(E > 1-\varepsilon\).
- \(E = 1\) exactement possible (probabilités puissances de ½) : la proposition 1 du poly est \(E\le1\).
:::

## Vérification des connaissances

:::qcm Chapitre 5 · codage des sources
1. Lequel est un code préfixe ?
a) {0, 01, 11}
b) {0, 10, 110, 111}
c) {1, 10, 100}
d) {00, 0, 1}
= b · Dans a), 0 commence 01 ; dans c), 1 commence 10 ; dans d), 0 commence 00.
2. {0, 01, 10} est-il à déchiffrage unique ?
a) oui
b) non : 010 se lit 0·10 ou 01·0
c) oui car les mots sont différents
d) seulement en Morse
= b · Des mots distincts ne suffisent pas.
3. Pourquoi un code préfixe se décode-t-il sans attendre la suite ?
a) parce que ses mots sont courts
b) parce qu'en lisant on descend l'arbre, et une feuille signale à coup sûr la fin d'un mot
c) parce qu'il est de longueur fixe
d) il faut toujours attendre
= b · Aucun mot plus long ne commence de la même façon.
4. Chiffres 0–9 équiprobables, code de longueur fixe 4. Efficacité ?
a) 1
b) ≈ 0,83
c) 0,5
d) 0,95
= b · \(\log_2 10/4\).
5. En codant les paires de chiffres (100 cas) sur 7 bits, l'efficacité devient…
a) 0,83
b) ≈ 0,95
c) 1
d) 0,7
= b · \(2\log_2 10/7\).
6. Source binaire p(1) = 0,1 : avec un code de longueur fixe par blocs, l'efficacité tend vers…
a) 1
b) \(H/\log_2 2 = H_2(0{,}1) \approx 0{,}47\)
c) 0
d) 0,9
= b · En longueur fixe, on ne profite pas de la non-uniformité.
7. Pour une source quelconque, existe-t-il un code avec \(\bar m < H+1\) ?
a) non
b) oui (proposition 2), par exemple Huffman
c) seulement pour la loi uniforme
d) seulement par blocs
= b · Longueurs \(\lceil -\log_2 p\rceil\) suffisent déjà.
8. L'efficacité d'un code peut-elle valoir exactement 1 ?
a) jamais
b) oui, quand toutes les probabilités sont des puissances de ½
c) seulement pour 2 lettres
d) seulement par blocs infinis
= b · ½, ¼, ⅛, ⅛ avec 0, 10, 110, 111. Le poly écrit « < 1 » : c'est ≤ 1.
9. Pour une efficacité ≥ 0,99 sur une source d'entropie 0,5 bit/lettre, quelle taille de bloc suffit d'après le cours ?
a) l > 2
b) l > 200
c) l > 50
d) l > 0,5
= b · \(l > 1/(\varepsilon H) = 1/(0{,}01\times 0{,}5)\).
10. Que dit le premier théorème de Shannon ?
a) on peut compresser sous l'entropie
b) on peut approcher l'entropie (efficacité → 1) en codant par blocs, jamais descendre en dessous
c) tout code est optimal
d) le bruit est toujours corrigible
= b · \(H \le \bar M_l/l < H + 1/l\).
11. Dans la preuve, pourquoi transmettre r sur \(\log_2 l\) bits ?
a) pour la compression
b) pour que le décodeur sache combien de lettres du dernier bloc sont réelles (injectivité)
c) pour corriger les erreurs
d) pour le chiffrement
= b · Le dernier bloc est complété par des lettres aléatoires.
12. Plus l'entropie de la source est faible, plus il faut…
a) de petits blocs
b) de grands blocs pour une même efficacité
c) de bits par lettre
d) de clés
= b · \(l > 1/(\varepsilon H)\) grandit quand H diminue.
:::
