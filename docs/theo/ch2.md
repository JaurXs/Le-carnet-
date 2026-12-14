# Chapitre 2 · Introduction aux systèmes de communication

*Théorie de l'information · cours de Ph. Dufourcq, version native*

:::box
**Où on va**

Le chapitre 1 mesurait l'incertitude d'**un** choix. Ici on la fait voyager : une **source** émet des lettres, un **codeur** les met en bits, un **canal** bruité les transporte, un **décodeur** les restitue. On sépare deux métiers : le codage de **source** (compresser, au plus près de l'entropie) et le codage de **canal** (protéger contre le bruit, sous la capacité).

Légende : [COURS] ton polycopié, [EXPLICATION] développe, [AJOUT] vient de moi.
:::

## 1. Le schéma de Shannon

:::box
**Où on va** · *transition ajoutée*

Avant les modèles : qui fait quoi dans une transmission.
:::

[COURS] La théorie des communications s'intéresse aux moyens de transmettre une information depuis la **source** jusqu'à un **utilisateur** à travers un **canal**. La source peut être une voix, un signal électromagnétique, une suite de symboles binaires. Le canal peut être une ligne téléphonique, une liaison radio, un support magnétique ou optique ; la transmission peut se faire dans l'espace ou dans le **temps** (un disque dur est un canal vers le futur).

[COURS] Le **codeur** regroupe les opérations faites sur la sortie de la source avant transmission : modulation, compression, brouillage, ajout de redondance contre le bruit, adaptation au spectre. Le **décodeur** doit restituer de façon acceptable l'information de la source à partir de la sortie du canal.

[COURS] La théorie a été créée par C. E. Shannon dans les années 1940 : une théorie mathématique de modèles de source et de canal (probabilités, automates finis), bien plus simples que les sources et canaux physiques mais qui en donnent une bonne approximation. On étudie séparément :
- le **codeur de source** : représenter la sortie de la source en une suite binaire, **de la façon la plus économique possible** ;
- le **codeur de canal** et son décodeur : reproduire **le plus fidèlement possible** cette suite binaire malgré le bruit du canal.

[[sim:thchain]]

:::box
**À retenir**

- Source → codeur de source → codeur de canal → canal (bruit) → décodeur de canal → décodeur de source → utilisateur.
- Codage de source = **enlever** la redondance (économie). Codage de canal = **ajouter** une redondance utile (fiabilité).
:::

## 2. Sources et codage de source

:::box
**Où on va** · *transition ajoutée*

Pourquoi modéliser une source par du hasard ? Parce que la statistique de la source décide quel code est le meilleur. L'exemple du cours le montre avec deux codes et deux lois.
:::

[COURS] On étudie surtout les **sources discrètes sans mémoire** : la sortie est une suite de lettres d'un alphabet fini \(A = \{a_1,\dots,a_n\}\), chaque lettre tirée selon une loi \(p\) **indépendante du temps** (et des lettres précédentes).

[COURS] **Exemple.** Quatre lettres, deux codages :

| Lettre | Codage 1 | Codage 2 |
|---|---|---|
| a1 | 00 | 0 |
| a2 | 01 | 10 |
| a3 | 10 | 110 |
| a4 | 11 | 111 |

[COURS] Lettres équiprobables : le codage 1 utilise 2 symboles par lettre, le codage 2 en utilise \(1\cdot\frac14 + 2\cdot\frac14 + 3\cdot\frac14 + 3\cdot\frac14 = 2{,}25\) : le 1 est meilleur. Avec \(p = (\frac12, \frac14, \frac18, \frac18)\) : le codage 1 reste à 2, le codage 2 tombe à \(\frac12\cdot 1 + \frac14\cdot 2 + \frac28\cdot 3 = 1{,}75\) : il a réalisé une **compression**. **Pour bien coder une source, il faut connaître son comportement statistique.**

[AJOUT] Avec \(p = (\frac12,\frac14,\frac18,\frac18)\), l'entropie vaut exactement \(\frac12\cdot1+\frac14\cdot2+\frac18\cdot3+\frac18\cdot3 = 1{,}75\) bit : le codage 2 atteint **exactement** l'entropie, parce que chaque longueur vaut \(-\log_2 p\) (toutes les probabilités sont des puissances de ½). C'est le cas d'égalité \(H = \bar m\) ; il servira au chapitre 5.

[[sim:thsrc]]

[COURS] Réflexion sur la stratégie de codage :
- pour **compresser**, on code les choix les plus probables avec peu de caractères et on réserve les longues chaînes aux improbables ; mais une troncature au décodage (liée à sa capacité) ne conserverait que les valeurs les plus probables : on perd en qualité (filtrage des extrêmes ; « la frustration des mélomanes qui écoutent du mp3 ») ;
- la stratégie inverse maximise la longueur codée et, en cas de troncature, fait disparaître les valeurs les plus probables (filtrage des valeurs moyennes) ;
- le codage correspond donc toujours à une stratégie de **cryptage et de filtrage**.

[AJOUT] **Nuance à garder en tête.** Un code comme le codage 2 est **sans perte** : décodé en entier, il rend exactement le message, rien n'est filtré. La perte n'apparaît que si l'on **tronque** ou **quantifie** volontairement (mp3, JPEG) : c'est un autre problème, le codage avec distorsion, que le cours évoque au § 4 (« minimiser le nombre de symboles pour un niveau de distorsion donné »).

## 3. Entropie d'une source discrète

[COURS] Si une lettre \(a\) a la probabilité \(p(a)\), son information propre est \(I(a) = -\log_2 p(a)\), nulle si \(p(a)=1\). La moyenne sur l'alphabet est l'**entropie de la source** :

\[ H(A) = -\sum_{a\in A} p(a)\log p(a). \]

[COURS] Comme \(x\log x \to 0\) quand \(x\to 0\), une lettre d'information propre très grande participe très peu à l'entropie : « les informations dominantes se cachent derrière le désordre ».

[COURS] Une source de \(n\) lettres équiprobables a une entropie \(\log_2 n\) ; si \(n = 2^r\), elle vaut \(r\), et il faut justement \(r\) cases binaires pour représenter \(2^r\) lettres. Si une lettre est émise toutes les \(t_e\) secondes, l'entropie en bits/s vaut \(H/t_e\).

:::box
**À retenir**

- Entropie de la source = information moyenne **par lettre**, en bits ; en bits/s : \(H/t_e\).
- Lettres équiprobables, \(n = 2^r\) : \(H = r\) = nombre de bits du code de longueur fixe.
:::

## 4. Autres modèles de source

[COURS] On distingue aussi les sources discrètes **avec mémoire** (finie ou infinie), pour lesquelles on définit une entropie de façon analogue, et les sources **continues** (une tension fonction du temps) qu'il faut coder par une suite binaire : le problème devient de **minimiser le nombre de symboles transmis pour un niveau de distorsion donné**.

## 5. Canaux et codage de canal

:::box
**Où on va** · *transition ajoutée*

Un canal se décrit entièrement par les probabilités de recevoir chaque lettre quand on en envoie une. L'exemple roi est le canal binaire symétrique.
:::

[COURS] Pour modéliser un canal, on spécifie les entrées et sorties possibles. Le plus simple est le **canal discret sans mémoire** : entrée dans \(A = \{a_1,\dots,a_n\}\), sortie dans \(B = \{b_1,\dots,b_m\}\), chaque lettre reçue ne dépendant statistiquement que de la lettre émise **de même position**. Il est entièrement décrit par les probabilités conditionnelles \(p(b\mid a)\).

[COURS] **Le canal binaire symétrique** : \(A = B = \{0,1\}\) ; un symbole reste inchangé avec la probabilité \(1-p\) et est inversé avec la probabilité \(p\) (\(0\le p\le 1\)). Il est traité en détail au chapitre 3.

[COURS] Il existe aussi des canaux discrets **à mémoire**, où chaque lettre de sortie peut dépendre de plusieurs lettres d'entrée.

## 6. Canaux continus

[COURS] Les **canaux continus**, plus proches des canaux physiques, ont des entrées et sorties fonctions continues du temps. On sépare le codeur en deux : le **codeur de canal discret** transforme la suite binaire en lettres d'un alphabet \(A\) ; le **modulateur** envoie, pendant un temps \(t_c\), l'une des fonctions prédéfinies \(s_1(t),\dots,s_n(t)\). À la sortie, le **démodulateur** reconvertit le signal en lettres d'un alphabet \(B\), au rythme d'une lettre toutes les \(t_c\) secondes. L'ensemble modulateur + canal + démodulateur forme un **canal discret**.

## 7. Capacité du canal

[COURS] Le paramètre le plus important d'un canal est sa **capacité** : on peut transmettre de l'information à **n'importe quel taux inférieur à la capacité avec une probabilité d'erreur arbitrairement faible**.

[AJOUT] **Correction de la définition du taux.** Le poly définit le taux comme « le nombre de symboles émis en entrée divisé par le nombre de symboles reçus en sortie » : ce rapport vaut toujours 1 pour un canal sans mémoire. La définition standard est : **taux \(R = k/n\)** = nombre de bits d'**information** transportés divisé par le nombre de symboles **envoyés sur le canal**. Exemple : répéter chaque bit 3 fois donne \(R = 1/3\). La capacité est le plus grand \(R\) possible avec erreur → 0 ; pour le canal binaire symétrique, \(C = 1 - H_2(p)\) bit par symbole (\(H_2\) = entropie binaire du chapitre 1). Le schéma « chaîne de transmission » ci-dessus montre la répétition : elle réduit les erreurs mais en payant beaucoup de débit ; le théorème de Shannon dit qu'on peut faire bien mieux, jusqu'à \(C\).

:::box
**À retenir**

- Canal discret sans mémoire = matrice des \(p(b\mid a)\).
- Canal binaire symétrique : inversion avec probabilité \(p\).
- Capacité \(C\) : en dessous, erreur aussi petite qu'on veut ; taux \(R = k/n\) bits d'info par symbole envoyé ; pour le canal binaire symétrique \(C = 1-H_2(p)\).
:::

## Vérification des connaissances

:::qcm Chapitre 2 · systèmes de communication
1. Le codeur de source a pour but…
a) d'ajouter de la redondance contre le bruit
b) de représenter la source en binaire de la façon la plus économique
c) de chiffrer le message
d) de moduler le signal
= b · La protection contre le bruit est le rôle du codeur de canal.
2. Un disque dur peut être vu comme…
a) une source
b) un canal, qui transmet dans le temps
c) un décodeur
d) rien de tout cela
= b · Le cours : la transmission peut se faire dans l'espace ou dans le temps.
3. Source à 4 lettres équiprobables : quel code est le meilleur ?
a) 00, 01, 10, 11 (2 bits par lettre)
b) 0, 10, 110, 111 (2,25 bits par lettre)
c) ils se valent
d) aucun n'est déchiffrable
= a · Pour la loi uniforme, l'entropie vaut 2 bits et le code de longueur fixe l'atteint.
4. Même source, loi ½, ¼, ⅛, ⅛. Longueur moyenne du code 0, 10, 110, 111 ?
a) 2
b) 1,75, égale à l'entropie
c) 2,25
d) 1,5
= b · Chaque longueur vaut \(-\log_2 p\) : égalité \(\bar m = H\).
5. Une source émet 1 000 lettres par seconde d'entropie 1,75 bit/lettre. Son entropie en bits/s ?
a) 1,75
b) 1 750
c) 571
d) 1 000
= b · \(H/t_e\) avec \(t_e = 1\) ms.
6. Un canal discret sans mémoire est entièrement décrit par…
a) son débit
b) les probabilités \(p(b\mid a)\) de recevoir b quand on envoie a
c) la loi de la source
d) sa longueur
= b · C'est sa matrice de transition.
7. Dans un canal binaire symétrique de paramètre p = 0,1…
a) 10 % des bits sont inversés en moyenne
b) 90 % des bits sont inversés
c) seul le 0 peut être inversé
d) le canal n'a pas de bruit
= a · Inversion avec probabilité p, dans les deux sens.
8. On répète chaque bit 3 fois. Quel est le taux de transmission ?
a) 3
b) 1/3
c) 1
d) 2/3
= b · R = bits d'information / symboles envoyés = 1/3.
9. Que garantit le théorème de capacité ?
a) aucune erreur possible à n'importe quel débit
b) une probabilité d'erreur aussi petite qu'on veut pour tout taux inférieur à la capacité
c) une erreur nulle pour un taux supérieur à la capacité
d) une capacité infinie
= b · Au-dessus de C, l'erreur ne peut pas tendre vers 0.
10. Le codage 2 (0, 10, 110, 111), décodé en entier, perd-il de l'information ?
a) oui, il filtre les lettres rares
b) non, il est sans perte ; la perte vient seulement d'une troncature ou d'une quantification volontaire
c) oui, comme le mp3
d) seulement si la source est uniforme
= b · Un code préfixe se décode exactement.
:::
