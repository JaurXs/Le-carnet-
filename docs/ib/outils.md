# Instabilité et bifurcation : mode d'emploi pour l'épreuve

*Examen du 24 déc., 8 h 30, documents autorisés · à lire en premier*

Les documents étant autorisés, tu n'as pas besoin de réciter des formules. Tu dois savoir **reconnaître le type d'exercice** et **dérouler la méthode** sans te perdre. Ce document sert d'aiguillage : chaque type d'exercice renvoie à la fiche qui le traite.

:::box
**Où on va : le cours en cinq phrases**

- **Ch. 1.** Une structure comprimée peut changer brutalement de forme (le **flambage**). Mathématiquement, une solution unique devient multiple quand la charge dépasse un seuil : c'est une **bifurcation**.
- **Ch. 2.** Pour qu'une bifurcation existe, il faut des équations **non linéaires**. On les écrit sous forme d'énergie potentielle \(P\). La stabilité se lit sur la courbure de \(P\), et la forme de la branche après le seuil se calcule avec le cadre de Koiter.
- **Ch. 3.** Appliqué à une poutre, ce cadre donne la **charge critique d'Euler** \(F_c\). On peut aussi calculer ce que fait la poutre juste après avoir flambé.
- **Ch. 4.** Le même travail pour les plaques : équations de von Kármán, puis charge critique d'une plaque rectangulaire, qui dépend du rapport \(L/b\). Après flambage, une plaque continue de porter.
- **Ch. 5.** Pour une vraie structure, l'ordinateur fait le travail. Il calcule \(F_c\) par un problème aux valeurs propres et suit la branche non linéaire pas à pas (Newton-Raphson, Riks).
:::

## Les types d'exercices probables

[COURS] La **séance de synthèse 6** est ton meilleur modèle d'examen. Elle contient deux cas d'étude complets, avec leurs réponses : la poutre comprimée (quatre conditions aux limites, longueur efficace, application numérique, post-flambage) et la plaque rectangulaire appuyée (von Kármán, modes, rapport d'aspect, post-flambage). Commence par la fiche de cette séance.

[AJOUT] Ma lecture des types de questions possibles, à partir du cours et de la séance :

| Ce qu'on te donne | Ce qu'on te demande | Méthode | Fiche |
|---|---|---|---|
| Une poutre, des liaisons, une compression | \(F_c\), le mode, la longueur efficace, comparaison à la limite élastique | \(EIv'''' + Fv'' = 0\), solution générale, conditions aux limites, déterminant nul, plus petite racine | Séance 6 (cas 1) et ch. 3 |
| Une énergie \(P(\theta, F)\) ou \(P(a, \lambda)\) | \(F_c\), nature de la bifurcation, \(\lambda_2\), effet d'un défaut | développer jusqu'à l'ordre 4 ; \(P_2\) donne \(F_c\), \(P_3\) puis \(P_4\) la nature | Séance 6 (cas 1, Q9 à Q12) et ch. 2 |
| Une plaque rectangulaire comprimée | \(\lambda_{mn}\), le mode critique, \(\sigma_c\), la nature du post-flambage | Navier, \(w_{mn}\) en sinus, \(k_{mn}\), \(n = 1\), entiers voisins de \(\alpha\) | Séance 6 (cas 2) et ch. 4 |
| Un système discret, une matrice | stable ou non, charge critique numérique | valeurs propres de \([K]\) ou de \([K_0] + \lambda[K_\sigma]\) | Ch. 2 et ch. 5 |
| Un problème \(R(q,\lambda) = 0\) | un pas de Newton-Raphson, choix de méthode | prédiction tangente, corrections ; Riks si point limite | Ch. 5 |

## La méthode commune à presque tout

1. **Écrire l'énergie potentielle** \(P\) : énergie de déformation moins travail des charges.
2. **Trouver la solution fondamentale**, celle qui existe pour toute charge (la poutre droite, \(a = 0\)).
3. **Regarder \(P_2\)**, la partie quadratique de \(P\) autour de cette solution. Tant que \(P_2 > 0\), c'est stable. La charge où \(P_2\) peut s'annuler pour un déplacement non nul est \(\lambda_c\), et ce déplacement est le **mode**.
4. **Pour la suite** (post-flambage) : \(P_3\) décide si la bifurcation est asymétrique ; si \(P_3 = 0\), \(P_4\) décide entre symétrique stable et instable.
5. **Avec un défaut** : écrire l'équilibre, imposer \(d\lambda/da = 0\), en déduire la charge maximale \(\lambda_m\).

:::box
**Pièges**

- **Le signe de \(N\).** En résistance des matériaux, l'effort normal \(N\) est positif en traction. Une compression d'intensité \(F > 0\) donne \(N = -F\).
- **La plus petite racine.** \(F_c\) est la **plus petite** valeur non nulle qui annule le déterminant, pas n'importe laquelle.
- **« Stable » ne veut pas dire « sans danger ».** La branche de la poutre d'Euler est symétrique stable, mais la force n'augmente presque plus après le flambage (+1/800 pour 0,1 rad) : en pratique, \(F_c\) est la charge de ruine.
- **Les conditions aux limites.** Le tableau de la diapo 7 du ch. 3 est recopié dans la fiche. Une erreur d'une seule condition change tout le résultat.
:::

## Ce qui manque encore

- **Chapitre 1** : les diapos 5 à 12 n'étaient pas dans ton scan.
- **Chapitres 3, 4 et 5** : les scans s'arrêtent à la diapo 20. Si le poly continue, envoie la suite.

## Comment utiliser les documents de l'étagère

- **Fiches** (synthèse et éclair) : à relire en 10 minutes, et à avoir sous la main le jour de l'épreuve.
- **Documents « profond »** : pour comprendre d'où viennent les formules, à lire une fois au calme, chapitre par chapitre.
- **QCM de fin** de chaque document : si tu en rates plus d'un, relis la section correspondante.
