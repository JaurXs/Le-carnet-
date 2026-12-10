# Étapes 1 et 2 : comprendre le besoin, définir le système

*Concevoir une usine de concentré de tomate · fiche · support P2 (phase A)*

:::box
**Où on va**

[COURS] Étape 1 : transformer « 100 000 t/an de concentré pour valoriser les surplus » en **exigences vérifiables** et en un **registre des hypothèses**, sans rien calculer avant d'avoir défini. Étape 2 : décider **ce que l'on mesure** (fonctions, frontière, unités de flux, interfaces) pour que les débits de l'étape 3 aient un sens.
:::

## 1. Besoin, exigence, solution

[COURS] **Besoin** : pourquoi le système doit exister. **Exigence** : énoncé vérifiable de ce qu'il doit faire ou respecter, indépendamment de la solution ; elle précise un objet, un critère, un niveau et une flexibilité. **Solution** : comment il le fera (étape 5). « Produire 100 000 t/an » est un besoin, pas une exigence.

[COURS] Bête à cornes du cas. À qui rend-il service ? Aux clients industriels (sauces, ketchup) et aux producteurs qui ne savent pas écouler leurs surplus. Sur quoi agit-il ? Sur les tomates de surplus : matière d'œuvre périssable, au Brix variable. Dans quel but ? Transformer pendant la campagne les surplus en concentré stable, conditionné selon le marché, livré aux clients industriels.

## 2. Les cinq questions à poser à toute donnée

[COURS] Appliquées à « 100 000 t/an » :

| Question | Ce qu'on vérifie | Réponse pour le cas |
|---|---|---|
| Quoi ? | objet compté, spécification | concentré à 28 °Brix, pas des tomates |
| Où ? | point de mesure | sortie de remplissage aseptique (ce qui est expédié) |
| Quand ? | période, horizon | par an, mais on ne produit que pendant la campagne |
| Quel statut ? | objectif, observation, donnée validée | objectif commercial non validé |
| D'où ? | source, propriétaire | client ; à confronter au marché et au gisement |

[COURS] Ces cinq questions deviennent **les colonnes du registre des hypothèses**.

## 3. Confronter l'objectif au marché et à la ressource

[COURS] **Le marché.** Le Maroc produit ≈ 21 000 t de conserves de tomate par an, pour un besoin national ≈ 35 000 t. L'usine produirait ≈ 3 fois la consommation nationale : la capacité visée est une **hypothèse commerciale** (marchés d'export, concurrents, prix cible à nommer).

[COURS] **Le gisement.** Il faut ≈ 655 000 t de tomates de surplus par an, soit ≈ 46 % de la production nationale (plus de 1,4 Mt) et ≈ 4,7 fois la récolte de tomates industrielles (≈ 140 000 t). Un surplus est résiduel : il fond les bonnes années. *On dimensionne sur un gisement mesuré et sécurisé, pas sur un objectif.*

[COURS] **La matière première.** Des surplus de tomates de table : Brix plus faible, plus d'eau, maturités hétérogènes ; à tonnage égal, moins de concentré, plus d'eau à évaporer, plus de pertes au tri ; livrées en caisses, d'où dépotage, lavage et retour des contenants. *Une intuition juste ne vaut que traduite en conséquences chiffrées.*

[EXPLICATION] D'où vient 655 000 t : le bilan matière de l'étape 3 donne ≈ 0,15 t de concentré à 28 °Brix par tonne de tomates à 4,5 °Brix, donc 100 000 / 0,153 ≈ 655 000 t.

## 4. Parties prenantes et exigences

[COURS] Une **partie prenante** influence le projet ou en subit les effets ; ses attentes deviennent des exigences (à satisfaire) ou des contraintes (à respecter).

| Partie prenante | Attente | Exigence ou contrainte |
|---|---|---|
| Agriculteurs, stations | enlèvement rapide, prix stable | réception capable d'absorber les pointes (≈ 714 t/h) |
| Clients à l'export | spécification, régularité, certifications | 28 ± 1 °Brix, aseptique, traçabilité |
| Administration de l'eau | prélèvements limités | prélèvement net minimal, condensats recyclés |
| ONSSA | sécurité des aliments | stérilité commerciale, libération des lots |
| Riverains | rejets maîtrisés | effluents traités au rythme de la campagne |
| Investisseurs | rentabilité | coût par tonne compétitif à l'export |

[COURS] L'exigence principale vérifiable : **« Livrer 100 000 t/an (± 5 %) de double concentré à 28 °Brix, en fûts aseptiques, à partir de 2029 »**. Chaque morceau a son rôle (point de mesure, niveau, flexibilité, objet et critère, conditionnement, échéance), son origine et sa vérification (pesée à l'expédition, écart annuel au contrat, réfractomètre sur chaque lot, tests de stérilité, date de la première campagne).

:::box
**À retenir**

- Le besoin dit pourquoi ; l'exigence dit quoi, combien, sous quelle forme, quand, et comment on le vérifiera.
- Toute donnée passe les cinq questions : quoi, où, quand, quel statut, d'où.
- Piège classique : « le chiffre vient du client, il est donc juste ». Confronter au marché et au gisement.
:::

## 5. Fonctions avant solutions

[COURS] Deux pièges : **penser en équipements** (« fosse, laveuse, évaporateur… » fige les choix) et **oublier les autres flux** (vapeur, eau, électricité, fûts, analyses, effluents). Réflexe : écrire chaque bloc avec **un verbe à l'infinitif et un complément**.

[COURS] Une **fonction** est une action attendue, sans référence à une solution technique. Fonctions de service (relation avec l'environnement) et fonctions techniques (internes). « Retirer l'eau du jus » plutôt que « évaporateur » : la fonction admet le multi-effet, la recompression de vapeur (MVR), la préconcentration membranaire.

[COURS] Cinq fonctions techniques : **recevoir et préparer** (décharger, laver, trier), **préparer le jus** (broyer, chauffer, extraire, raffiner), **concentrer** (retirer l'eau en préservant la couleur), **stabiliser et conditionner** (stériliser, refroidir, remplir aseptiquement), **stocker et expédier**.

[COURS] Le **diagramme pieuvre** relie le système aux éléments du milieu : fonctions principales FP (relient deux éléments) et fonctions contraintes FC (souvent oubliées). Chaque fonction reçoit critère, niveau, flexibilité : FP1 Brix 28 ± 1 ; FP2 débit de pointe absorbé, flexibilité faible (périssable) ; FC2 stérilité, aucune ; FC3 prélèvement d'eau minimal ; FC5 vapeur ≈ 1,4 t par t de concentré ; FC6 Brix 4 à 5, pointe ≈ 1,45 × moyenne ; FC10 disponibilité ≥ 0,92, NEP ≤ 6 h toutes les 70 h…

## 6. Frontière, System Map et interfaces

[COURS] **Frontière** : limite entre ce qui est conçu (dedans) et ce qui est donné (dehors). Débits, stocks et temps n'ont de sens qu'à l'intérieur d'une frontière précisée. Retenue : **de la réception à l'expédition**, niveau site.

[COURS] La **System Map 360°** montre aussi ce dont la ligne dépend : laboratoire, vapeur et énergie, eau et nettoyage, emballages, maintenance et opérateurs, entrepôt, effluents. *Une ligne peut s'arrêter sans panne de machine* : vapeur insuffisante, lot non libéré par le labo, fûts absents, entrepôt plein.

[COURS] Une **interface** est un point où deux éléments échangent matière, énergie, information ou décision. On la caractérise par l'objet échangé, le niveau requis, les conditions, la responsabilité et la criticité. **Deux composants parfaits peuvent échouer ensemble.**

[COURS] Exemple : un évaporateur dimensionné à 259 t/h plafonne à 240 t/h aux heures chaudes. Ce n'est pas le fournisseur : l'eau de refroidissement plus chaude dégrade le vide au dernier effet. C'est une interface mal définie.

| Interface | Si elle est mal définie |
|---|---|
| Vapeur → évaporateur | pression plus basse que celle des garanties : capacité non atteinte |
| Eau de refroidissement → condenseur | eau chaude l'été : vide dégradé, évaporation en baisse en pleine campagne |
| Électricité → ligne | micro-coupure : stérilisateur arrêté, lot non stérile, heures de redémarrage |
| Contrôle-commande | un automate par équipementier : stérilisation non tracée, lots non libérables |
| Apports → réception | fosse calculée sur la moyenne : files de camions de plusieurs heures en pointe |
| Production → effluents | station calculée sur le débit moyen : la vidange d'une NEP la dépasse |
| Conditionnement → logistique | évacuation des fûts sous-dimensionnée : la remplisseuse s'arrête, puis l'évaporateur |

[[sim:acinterf]]

:::box
**À retenir**

- Un bloc = un verbe + un complément, jamais un nom de machine.
- Dessiner tous les flux : utilités, emballages, effluents, information.
- Chaque interface a un objet, un niveau, des conditions, un responsable, une criticité.
:::

:::metier
- **La frontière, c'est le volume de contrôle.** En thermique du bâtiment comme en mécanique des fluides, un bilan n'a de sens que sur un volume de contrôle déclaré ; ici c'est la même idée appliquée à une usine.
- **Les interfaces sont des conditions aux limites.** L'évaporateur qui perd sa capacité l'été parce que l'eau de refroidissement est plus chaude, c'est un modèle juste avec une condition aux limites fausse. En simulation, la moitié des écarts aux mesures viennent de là.
:::

## Vérification des connaissances

:::qcm Vérification — étapes 1 et 2
1. « Produire 100 000 t/an » est…
a) une exigence vérifiable
b) un besoin : ni objet précis, ni point de mesure, ni tolérance, ni échéance
c) une solution
d) une contrainte réglementaire
= b · L'exigence ajoutera objet, niveau, flexibilité, forme et date, chacun avec sa vérification.
2. La question « Où ? » appliquée à 100 000 t/an conduit à…
a) compter ce qui sort de l'évaporateur
b) compter ce qui est expédié au client, en sortie de remplissage
c) compter les tomates reçues
d) compter la capacité installée
= b · Le point de mesure est l'expédition : pesée et bons de livraison.
3. Pourquoi écrire « retirer l'eau du jus » plutôt que « évaporateur » ?
a) c'est plus court
b) la fonction laisse ouvertes plusieurs solutions (multi-effet, MVR, membranes) et leurs critères
c) l'évaporateur n'est pas utile
d) pour respecter une norme
= b · Nommer une solution trop tôt ferme l'espace de conception.
4. Un évaporateur conforme plafonne à 240 t/h l'été au lieu de 259. Le plus probable ?
a) le fournisseur s'est trompé
b) une interface mal définie : eau de refroidissement plus chaude, vide dégradé
c) le Brix du concentré est trop élevé
d) le TRS est trop faible
= b · Deux composants corrects peuvent échouer ensemble : c'est une question d'interface.
5. Une fonction contrainte (FC) est…
a) une fonction qui relie deux éléments du milieu à travers le système
b) une contrainte imposée par un élément du milieu, souvent oubliée
c) une fonction technique interne
d) une solution technique
= b · Les FP relient deux éléments ; les FC traduisent ce que le milieu impose.
6. Pourquoi le gisement de surplus est-il une hypothèse fragile ?
a) parce qu'un surplus est résiduel : il fond quand le frais et l'export se vendent bien
b) parce que la tomate n'a pas de Brix
c) parce que le marché national est trop grand
d) parce que la campagne dure toute l'année
= a · On dimensionne sur un gisement mesuré et sécurisé, éventuellement complété par des contrats de culture.
:::
