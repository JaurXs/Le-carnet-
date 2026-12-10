# En profondeur : choisir une technologie, la dimensionner, la rendre robuste

*Analyse et conception · compréhension profonde · étapes 5 et 6, et le TD 3*

:::box
**Où on va**

On sait **combien** d'eau retirer et **à quel rythme**. Il reste à décider **comment** : continu ou par lots, combien d'effets, quelle architecture parmi plusieurs, combien de têtes de remplissage, quel tampon, et comment une chaîne d'équipements imparfaits reste disponible. Chaque choix se justifie par une loi physique ou un calcul, jamais par l'habitude.

Légende : [COURS] vient de tes supports (P3, TD 3), [EXPLICATION] développe, [AJOUT] vient de moi.
:::

## 1. Une cuve évapore ce que sa paroi transmet

:::box
**Où on va** · *transition ajoutée*

Première décision : concentrer en continu ou par lots dans des cuves. Le calcul « par le débit » dit 14 cuves ; une seule loi physique le ramène à 77.
:::

[COURS] Pour évaporer de l'eau, il faut lui apporter sa chaleur latente (≈ 2 300 kJ/kg) à travers une paroi : \(Q = U\,A\,\Delta T\). Cuve : U ≈ 1 kW/m²·K, A ≈ 50 m², ΔT ≈ 50 K → Q = 2 500 kW → 3,9 t/h d'eau. Un lot (31 t d'eau) dure ≈ 8 h, pas 1 h.

[EXPLICATION] Les trois leviers sont fixés : U par le produit (un jus qui épaissit échange mal), ΔT par la vapeur disponible (120 °C) et la température maximale du produit (on bout sous vide vers 70 °C pour préserver couleur et lycopène), A par la géométrie de la cuve (une double enveloppe ne peut pas faire 400 m²). Le débit d'une cuve n'est donc **pas un choix** : c'est une conséquence. D'où le principe : **toute durée de cycle supposée doit être vérifiée par un bilan**.

[AJOUT] Pire : quand le niveau baisse de 37 t à 6 t, la paroi **mouillée** passe de ≈ 50 à ≈ 15 m² ; la fin du lot est encore plus lente. Les 77 cuves sont un minimum.

[[sim:aclots]]

## 2. Réutiliser la vapeur : les effets multiples

:::box
**Où on va** · *transition ajoutée*

En continu, le problème devient énergétique : évaporer 280 t/h coûte ≈ 180 MW. L'idée des effets multiples est de faire travailler la même vapeur plusieurs fois.
:::

[COURS] En simple effet, ≈ 308 t/h de vapeur vive pour 280 t/h d'eau, et ≈ 179 MW partent au condenseur. Avec 4 effets à pression décroissante (≈ 100, 82, 64, 45 °C), la vapeur sortie du jus du premier effet chauffe le deuxième, etc. : ≈ 77 t/h de vapeur vive suffisent.

[EXPLICATION] **Pourquoi ça marche.** La vapeur produite en ébullition dans l'effet 1 est à ≈ 100 °C ; elle peut encore céder sa chaleur latente à un liquide plus froid. En abaissant la pression dans l'effet 2, on y fait bouillir le jus à 82 °C : la vapeur de l'effet 1 s'y condense et fait bouillir le jus. Chaque kilogramme de vapeur vive évapore donc ≈ N kilogrammes d'eau : \(S \approx E/N\) (un peu plus en réalité).

[EXPLICATION] **Pourquoi la surface monte.** L'écart total de température est fixé (vapeur vive 120 °C, condenseur ≈ 45 °C, moins ≈ 10 K de pertes : ≈ 65 K utiles). N effets se le partagent : ≈ 65/N K chacun. Chaque effet transmet à peu près la même puissance (≈ E/N × λ) avec N fois moins de ΔT : surface par effet ≈ constante, surface totale ≈ N fois plus. D'où 1 840 m² en simple effet, ≈ 7 400 m² en 4 effets.

[EXPLICATION] **L'optimum.** Coût annuel \(C(N) = a/N + bN\) (énergie + annuité du capital). \(C'(N) = -a/N^2 + b = 0\) donne \(N^* = \sqrt{a/b}\) ≈ 4,4. Le minimum est plat : 4 ou 5, presque pareil. Si la campagne durait toute l'année, \(a\) serait plus grand (plus d'heures de vapeur) et \(N^*\) aussi ; avec seulement 1 840 h/an, on retient 4. Limite physique : ΔT par effet ne descend pas sous ≈ 8 K.

[[sim:aceffets]]

:::box
**À retenir**

- \(Q = UA\Delta T\) fixe ce qu'un appareil peut évaporer ; vérifier toute durée supposée.
- Vapeur ≈ E/N, surface ≈ N × surface simple effet ; \(N^* = \sqrt{a/b}\) dépend des heures de marche et du prix de la vapeur.
:::

## 3. Comparer des architectures sans se tromper de méthode

:::box
**Où on va** · *transition ajoutée*

Plusieurs architectures sont techniquement possibles (3 ou 4 effets, une ou deux lignes). Il faut les comparer sur plusieurs critères à la fois, et savoir ce que la méthode cache.
:::

[COURS] Somme pondérée : \(S_k = \sum_j w_j n_{kj}\) ; A 2,80, B 3,00, **C 3,85** (4 effets, 2 lignes à 50 %). Poids fixés avant la notation, sensibilité testée.

[EXPLICATION] **Compensation.** Une somme pondérée échange les critères à taux fixe : un point de résilience vaut \(w_{résilience}/w_{vapeur}\) = 0,15/0,25 = 0,6 point de vapeur. Une option excellente partout sauf en résilience (X fictive : 4,40) gagne, alors qu'une seule panne arrête toute l'usine. Les méthodes à **veto** (ELECTRE, PROMETHEE) éliminent une option qui a un défaut grave, quoi qu'elle fasse ailleurs.

[EXPLICATION] **Échelle.** Les notes 1 à 5 sont ordinales ; les additionner suppose que l'écart entre 1 et 2 vaut l'écart entre 4 et 5. Or 308 → 154 t/h de vapeur (− 154) et 77 → 62 (− 15) valent chacun un point. MACBETH reconstruit une échelle d'intervalles à partir de jugements d'écarts (« faible », « forte »…) et vérifie leur cohérence.

[EXPLICATION] **Prix.** Mettre le coût dans la note fixe un taux de change entre euros et technique que personne n'a validé. Séparer valeur V et coût C, écarter les options **dominées** (pire sur tout), et ne discuter que la frontière de Pareto : « 12 k€/an par point de résilience, est-ce acceptable ? » est une vraie question pour un comité.

[[sim:acmulti]]

[COURS] Empreinte de décision : options, critères, poids, résultat, hypothèses, **condition de remise en cause**.

:::box
**À retenir**

- Somme pondérée = compensation totale, échelle supposée linéaire, prix noyé.
- Remèdes : sensibilité aux poids, veto, MACBETH, Pareto, coût à part.
- Une décision tracée dit ce qui la ferait changer.
:::

## 4. Dimensionner un poste discret : têtes de remplissage et tampon

:::box
**Où on va** · *transition ajoutée*

Le remplissage est le poste le plus proche du takt. On y voit comment un cycle, un TRS et une marge se combinent, et pourquoi la marge n'est pas du luxe : c'est elle qui vide le tampon.
:::

[COURS] Takt 16,2 s ; cycle d'une tête 126,7 s dont 71,7 s de dosage ; TRS propre 0,866 ; 24,6 fûts/h effectifs par tête ; 10 têtes (u = 0,90) ; tampon de 30 m³ = 37 min d'arrêt couvert.

[EXPLICATION] **Le dosage est un plancher.** 245 kg à 4 kg/s, c'est 60 s minimum, plus la fin à petit débit pour la précision. Automatiser le reste (pose du sac, fermeture) ne gagne que 20 s, pour 40 % d'investissement en plus : la machine automatique est plus rapide mais plus chère **par fût**.

[EXPLICATION] **Pourquoi la marge vide le tampon.** Pendant un arrêt de 30 min, le stérilisateur continue : 27 t s'accumulent. Après l'arrêt, le tampon ne se vide que si les têtes remplissent **plus** que ce qui arrive. À u = 0,90 : 246 fûts/h × 0,245 = 60,3 t/h contre 54,5 : 5,8 t/h de vidange, soit ≈ 5 h pour vider 27 t (5,8 h pour 33,4 t). À u = 1, le tampon ne se viderait jamais, et le prochain arrêt le ferait déborder.

[[sim:acrempl]]

:::box
**À retenir**

- Nombre de têtes = demande / cadence effective (TRS compris), arrondi au-dessus.
- Tampon = débit × durée d'arrêt couverte ; temps de vidange = stock / (capacité aval − débit amont).
- Sans marge de capacité, aucun tampon ne se vide.
:::

## 5. Disponibilité d'une chaîne : série, parallèle, tampon

:::box
**Où on va** · *transition ajoutée*

Dernière question de robustesse (TD 3) : des équipements disponibles à 95-98 % chacun, mis en série, donnent une chaîne bien moins disponible. Deux remèdes s'offrent : doubler, ou découpler.
:::

[AJOUT] **Série.** Sans stock entre eux, la chaîne marche si tous marchent ; avec des pannes indépendantes, \(A = \prod_i A_i\) : 0,98 × 0,97 × 0,95 × 0,96 × 0,97 ≈ 0,841. Chaque maillon retire un peu ; cinq maillons retirent 16 %.

[AJOUT] **Parallèle.** Deux échangeurs dont un seul suffit : la fonction manque seulement si les deux sont en panne en même temps, \(1 - (1 - 0{,}95)^2 = 0{,}9975\). La chaîne passe à 0,883.

[AJOUT] **Tampon.** Une cuve entre deux équipements permet à l'aval de continuer pendant un arrêt de l'amont **tant que l'arrêt est plus court que l'autonomie du tampon**. Contre des arrêts courts et fréquents, il récupère presque toute la disponibilité perdue ; contre une panne longue, il ne sert à rien. Pour une matière périssable, la qualité borne l'autonomie (30 min pour le jus).

[AJOUT] **Marges empilées.** Six responsables qui prennent chacun 10 % sur l'annonce de l'aval surdimensionnent la première étape de 1,1⁶ − 1 ≈ 77 %. Une marge se décide une fois, au niveau du système.

[[sim:acdispo]]

:::box
**À retenir**

- Série : \(\prod A_i\) ; parallèle (un suffit) : \(1 - \prod (1 - A_i)\).
- Redondance contre les pannes longues ; tampon contre les arrêts courts.
- Les marges locales se multiplient ; une marge globale explicite les remplace.
:::

:::metier
- **Coût global et nombre d'effets.** Le compromis \(a/N + bN\) est celui de l'épaisseur d'isolant ou de la taille d'une pompe à chaleur en coût global : le bon dimensionnement dépend des heures d'usage et du prix de l'énergie, deux entrées incertaines à propager.
- **Fiabilité et UQ.** \(\prod A_i\) suppose des pannes indépendantes ; dès qu'une cause commune existe (vapeur, électricité), la vraie disponibilité est plus faible. C'est le même piège que de supposer des entrées indépendantes dans une propagation d'incertitude.
:::

## Vérification des connaissances

:::qcm Vérification — choisir et dimensionner
1. Pourquoi le débit d'une cuve par lots n'est-il pas un choix ?
a) parce qu'il est fixé par sa surface d'échange, U et ΔT : \(Q = UA\Delta T\)
b) parce que le fournisseur l'impose
c) parce que le Brix est fixé
d) parce que la cuve est en inox
= a · 2 500 kW ne font que 3,9 t/h d'eau.
2. Dans un évaporateur à N effets, la vapeur vive est d'environ…
a) E × N
b) E / N
c) E
d) E / N²
= b · Chaque kilogramme de vapeur vive sert ≈ N fois.
3. Pourquoi la surface augmente-t-elle avec N ?
a) les N effets se partagent le même écart total de température
b) U augmente
c) l'eau à évaporer augmente
d) la vapeur est plus chaude
= a · ΔT par effet ≈ 65/N K, donc ≈ N fois plus de surface au total.
4. Une option à 5 partout sauf 1 en résilience gagne la somme pondérée. Que révèle ce résultat ?
a) que la somme pondérée est compensatoire : un défaut grave disparaît dans la moyenne
b) que l'option est la meilleure
c) que les poids sont faux
d) rien
= a · D'où les méthodes à veto ou un seuil minimal sur les critères critiques.
5. Pourquoi viser u ≈ 0,90 plutôt que 1 au remplissage ?
a) pour réduire l'investissement
b) pour avoir de quoi vider le tampon aseptique après un arrêt
c) pour respecter le Brix
d) parce que la loi l'impose
= b · La vidange se fait à (capacité − arrivée) ; à u = 1 elle est nulle.
6. Cinq équipements en série à 0,98 · 0,97 · 0,95 · 0,96 · 0,97. Disponibilité de la chaîne ?
a) ≈ 0,95
b) ≈ 0,97
c) ≈ 0,84
d) ≈ 0,99
= c · Produit des disponibilités (pannes indépendantes, pas de stock).
7. Une cuve tampon est préférable à une redondance quand…
a) les arrêts sont courts et fréquents, plus courts que l'autonomie du tampon
b) les pannes sont longues
c) la matière est très périssable
d) jamais
= a · Contre une panne longue, seule la redondance aide.
:::
