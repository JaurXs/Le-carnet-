# Étapes 5 et 6 : choisir les solutions, dimensionner les équipements

*Concevoir une usine de concentré de tomate · fiche · support P3 (phase B)*

:::box
**Où on va**

[COURS] On sait combien d'eau retirer, à quel rythme et où la matière attend. Étape 5 : **avec quelles technologies** réaliser chaque fonction, choisies sur des critères explicites et non par habitude. Étape 6 : **dimensionner** autour du poste critique, placer les marges là où elles servent, chiffrer les utilités et le coût complet.
:::

## 1. Des fonctions aux opérations unitaires

| Fonction | Opération unitaire | Contraintes (étapes 3 et 4) |
|---|---|---|
| recevoir et stocker | pesage, déchargement, fosse hydraulique | ≈ 430 t/h ; séjour ≤ 4 h |
| préparer | lavage, tri, broyage | ≈ 357 t/h de tomates |
| inactiver les enzymes | break chaud ou froid | délai broyage-chauffage très court |
| extraire le jus | passoire, raffineuse | ≈ 336 t/h de jus, η ≈ 0,95 |
| concentrer | évaporation sous vide | ≈ 280 t/h d'eau |
| stériliser et conditionner | stérilisateur, remplissage aseptique | ≈ 54 t/h, ≈ 220 fûts/h |

[COURS] Le **break** : on broie les tomates puis on chauffe aussitôt la purée ; cette chauffe est le break.

## 2. Explorer : la matrice morphologique

[COURS] Une ligne par **fonction**, au moins trois solutions par ligne ; une architecture est un chemin qui retient une solution par ligne. Six fonctions à trois solutions : jusqu'à 3⁶ = 729 combinaisons ; on élimine les incompatibles et on garde 3 à 5 architectures **vraiment différentes**.

[COURS] Pour l'usine : réception (vrac en benne, caisses palettisées, mixte) ; break (hot, cold, mixte) ; évaporation (par lots en cuve chauffée, continue 4 effets, MVR) ; configuration (1 ligne × 100 %, 2 × 50 %, 2 × 60 %) ; conditionnement (fûts 220 L, IBC 1 000 L, mixte) ; transfert (pompage hydraulique, bande, canal). **Architecture A** : 3 effets, une ligne. **Architecture C** : 4 effets, deux lignes à 50 %.

## 3. Continu ou par lots ? Le calcul qui tranche

[COURS] Une cuve chauffée de 37 m³ : Ø 3,4 m, double enveloppe **A ≈ 50 m²**, **U ≈ 1 kW/m²·K**, vapeur 120 °C contre produit 70 °C sous vide, **ΔT ≈ 50 K**, chaleur latente ≈ 2 300 kJ/kg. Un lot de 6 t de concentré à 28 °Brix contient 1,7 t de MS, donc 37 t de jus à 4,55 °Brix à charger et **31 t d'eau à évaporer** (84 % de la charge).

[COURS] Calcul naïf « par le débit » : cycle supposé 1 h 30 (remplir 15, concentrer 60, vider 15 min), 4 t/h par cuve, 54/4 → **14 cuves**. L'hypothèse cachée (31 t d'eau en 60 min) n'a jamais été vérifiée.

[COURS] Ce que la paroi transmet : \(Q = U A \Delta T\) = 1 × 50 × 50 = **2 500 kW**, soit 2 500/2 300 ≈ 1,1 kg/s ≈ **3,9 t/h d'eau**, donc 31/3,9 ≈ **8 h** de concentration. Pour 31 t en 1 h il faudrait ≈ 20 MW et ≈ 400 m². Cycle réel 8 h 30 : 0,7 t/h par cuve, **≈ 77 cuves**, 216 lots par jour, et c'est optimiste (la paroi mouillée passe de 50 à 15 m² quand le niveau baisse). *Le débit d'une cuve n'est pas un choix : il est fixé par sa surface d'échange.*

[COURS] Le lot reste le bon choix à quelques t/h, avec de nombreuses recettes (sauces, ketchup en aval). Pour concentrer 54 t/h : **continu**.

[[sim:aclots]]

## 4. Dimensionner un évaporateur : quatre équations

1. **Bilan matière** → eau à enlever \(E = F(1 - B_e/B_s)\) : 336 × (1 − 4,5/28) ≈ 280 t/h. E est fixé par le procédé, pas par l'équipement.
2. **Bilan d'énergie** : évaporer 1 kg coûte ≈ 2 300 kJ, contre 420 kJ pour le chauffer de 0 à 100 °C. E = 280 t/h → ≈ 179 MW ; en simple effet ≈ **308 t/h de vapeur vive**, ≈ 188 MW, et ≈ 179 MW partent dans l'eau de refroidissement.
3. **Effets multiples** : la vapeur du jus d'un effet chauffe l'effet suivant, à pression et température plus basses (≈ 100, 82, 64, 45 °C). En 4 effets, ≈ **77 t/h** de vapeur vive évaporent 4 × 70 = 280 t/h. Vapeur ≈ 308/N : 308, 154, 103, 77, 62 t/h ; chaque effet en plus rapporte de moins en moins (− 15 t/h pour le 5ᵉ).
4. **Transfert thermique** \(A = Q/(U\,\Delta T)\) : les N effets se partagent le même écart total (120 → 45 °C, ≈ 65 K utiles après ≈ 10 K de pertes) : ≈ 16 K par effet en 4 effets. Surface ≈ 1 840 m² en simple effet, ≈ 7 400 m² en 4 effets ; U chute quand le produit épaissit (≈ 2,5 → 0,8 kW/m²·K) : le dernier effet est le plus gros.

[COURS] **Compromis** : énergie \(a/N\), capital \(b\,N\), coût total minimal en \(N^* = \sqrt{a/b}\) ≈ 4,4 (vapeur 25 €/t, 3 500 €/m², annuité 0,117, 1 840 h/an). 4 ou 5, presque pareil ; avec seulement 1 840 h/an, **on retient 4 effets** (l'énergie s'amortit lentement). Si l'usine tournait toute l'année, N* serait plus grand ; limite physique : ΔT par effet < 8 K.

[[sim:aceffets]]

[COURS] À fixer **avant** de consulter un fournisseur : débit de jus de conception et son Brix le plus défavorable, Brix visé, température maximale du produit (couleur, lycopène), pression de vapeur, température de l'eau de refroidissement (été), heures de marche, prix de la vapeur, coût installé, amortissement, NEP. *Le procédé fixe E, les températures et les heures ; le fournisseur apporte U et les surfaces.*

[COURS] Ordres de grandeur : 47 MW (4 effets) ≈ 24 000 bouilloires, 5 TGV ; ≈ 4,5 t de fioul par heure. En simple effet (190 MW), ≈ 18 t/h : un camion-citerne toutes les 2 h pendant 90 jours.

:::box
**À retenir**

- Une cuve évapore ce que sa paroi transmet : \(Q = UA\Delta T\). Vérifier toute durée de cycle supposée.
- Vapeur ≈ E/N, surface ≈ N : le nombre d'effets est un compromis économique, ici 4.
- E se fixe par les Brix ; le Brix d'entrée de conception est le plus défavorable.
:::

## 5. Vrac ou caisses ?

[COURS] Même tomate, mêmes 714 t/h en pointe, deux chaînes logistiques. **Caisses** de 25 kg : camion plateau ≈ 15 t, déchargement ≈ 40 min, ≈ 1 million de caisses en circulation (une caisse revient en ≈ 3 jours), flux retour à laver. **Vrac** : benne ≈ 25 t, déchargement hydraulique ≈ 15 min, la benne repart avec le camion. Les caisses multiplient par 4 les postes de déchargement. Elles protègent les tomates de table fragiles, les petits producteurs sans benne et la traçabilité par producteur ; le vrac exige des variétés d'industrie fermes et des contrats. Troisième voie : un **centre de collecte** (pesée, Brix, vidage en bennes) qui garde les caisses près des champs. *Le mode de réception déplace la frontière de l'usine, pas celle du système.*

## 6. Décider : matrice multicritère et ses limites

[COURS] **Matrice multicritère pondérée** : note \(n_{kj}\) de 1 à 5, poids \(w_j\) fixés **avant** de noter, score \(S_k = \sum_j w_j n_{kj}\). Critères indépendants, échelle définie, **sensibilité aux poids** testée.

| Critère | Poids | A · 3 eff., 1 × 100 % | B · 4 eff., 1 × 100 % | C · 4 eff., 2 × 50 % |
|---|---|---|---|---|
| vapeur | 25 % | 2 | 4 | 4 |
| investissement | 20 % | 4 | 3 | 2 |
| suivi des apports | 20 % | 2 | 2 | 5 |
| résilience | 15 % | 2 | 2 | 5 |
| qualité | 10 % | 3 | 3 | 4 |
| simplicité | 10 % | 5 | 4 | 3 |
| **score** | | **2,80** | **3,00** | **3,85** |

[COURS] *Le score ne décide pas : il rend le désaccord discutable.* Trois limites de la somme pondérée : **tout se compense** (une option fictive X, 5 partout sauf 1 en résilience, gagne avec 4,40) ; **les notes déforment les écarts** (308 → 154 et 77 → 62 t/h valent chacun un point) ; **le prix est noyé dans la note** (20 % et 20 % fixent un taux de change entre euros et performance). Remèdes : échelles justifiées (MACBETH), écarter sans poids les options dominées (Pareto), tenir le coût à part.

[COURS] Autres méthodes : AHP (comparaisons par ratios, cohérence mesurée, inversion de rang possible), TOPSIS (distance à l'idéal), ELECTRE / PROMETHEE (surclassement avec veto, non compensatoire), MACBETH (le décideur juge des écarts « faible, forte, extrême », un programme en fait une échelle cohérente), dominance de Pareto (aucun poids). Avec la valeur V (MACBETH) et le coût C séparés, il reste la frontière B–C ; au comité : 12 k€/an par point de résilience et de suivi, acceptable : **on retient C**.

[COURS] **Empreinte de décision** : options, critères et poids, résultat, hypothèses (reliées au registre), **condition de remise en cause**, date, auteur. Exemple : C dépend des apports variables (H) et du prix de la vapeur (H) ; revoir si le gisement devient régulier ou si l'investissement devient dominant.

[[sim:acmulti]]

:::box
**À retenir**

- Poids avant les notes, puis sensibilité : un classement qui bascule pour 5 points de poids est fragile.
- Somme pondérée = compensation totale ; un défaut grave peut disparaître dans la moyenne.
- Séparer valeur et coût, écarter les options dominées, tracer la décision et sa condition de remise en cause.
:::

## 7. Dimensionner le remplissage des fûts (6a)

[COURS] Le poste le plus proche du takt : 54 466 kg/h ÷ 245 kg = **222,3 fûts/h**, un fût toutes les **16,2 s**. Une machine seule devrait remplir un fût en 16,2 s : impossible, le dosage dure plus de 70 s.

[COURS] Cycle d'une tête (semi-automatique) : transfert 8 s, pose du sac 25 s, stérilisation du bouchon 12 s, **dosage 71,7 s** (97 % à 4,0 kg/s puis 3 % à 0,6 kg/s, ces 3 % coûtent 12,3 s), fermeture 10 s : **126,7 s**. Le dosage, fixé par le produit, fait 57 % du cycle : une tête ne dépassera jamais ≈ 28 fûts/h.

[COURS] TRS propre de la tête : 0,93 × 0,95 × 0,98 = **0,866**. Cadence effective 3 600/126,7 × 0,866 ≈ **24,6 fûts/h**. Deux calculs qui concordent : par les cadences, 222,3 / 24,6 = 9,04 → **10 têtes** (5 machines à 2 têtes, 246 fûts/h, u = 0,90) ; par les temps, une tête dispose de 10 × 16,2 = 162 s ≥ 126,7/0,866 = 146 s. Neuf têtes : 221,4 fûts/h < 222,3, demande non tenue et aucune marge.

| | Manuel assisté | Semi-automatique | Automatique |
|---|---|---|---|
| cycle | 163,7 s | 126,7 s | 106,7 s |
| TRS | 0,794 | 0,866 | 0,894 |
| cadence par tête | 17,5 | 24,6 | 30,2 fûts/h |
| têtes | 13 | 10 | 8 |
| u | 0,98 | 0,90 | 0,92 |
| opérateurs/poste | 8 | 3 | 3 |
| investissement | 0,78 M€ | 1,10 M€ | 1,52 M€ |
| coût par fût | 0,54 € | **0,50 €** | 0,65 € |

[COURS] Retenu : **semi-automatique**. *Le bon choix n'est pas la machine la plus rapide, c'est celle qui tient la cadence avec une marge, au plus faible coût par fût.*

[COURS] **Tampon aseptique** : le stérilisateur (54,5 t/h) ne doit pas s'arrêter (1 à 2 h de restérilisation). Le plus long arrêt récurrent du remplissage est le changement de format, 30 min. Volume : 54,5 × 0,5 / 1,115 ≈ 24,4 m³ → cuve standard **30 m³** (≈ 33,4 t), soit **37 min** d'arrêt couvert. Il se vide grâce à la marge des têtes : à cadence effective, 246 × 0,245 ≈ 60,3 t/h, soit 5,8 t/h de plus que l'arrivée → vide en ≈ **5,8 h** ; à cadence nominale (≈ 69,6 t/h) → 15,1 t/h → ≈ 2,2 h. *On dimensionne un tampon sur la durée d'arrêt qu'il couvre ; sans marge de capacité, il ne se viderait jamais.*

[[sim:acrempl]]

## 8. Utilités et coût complet (6b)

[COURS] Tout part du débit : stérilisateur 54,5 t/h porté à 110 °C ; évaporateur et hot break ; ≈ 135 t/h de vapeur en pointe → **3 chaudières de 50 t/h** ; moteurs 3 229 kW → **3 × 2 000 kVA**. Chaque année ≈ 9,9 M€ de fioul + 0,8 M€ d'électricité = 10,7 M€, **≈ 107 € par tonne de concentré**. *Les utilités ne se choisissent pas : elles découlent du besoin de production.*

[COURS] Coût complet ≈ 1 092 €/t : OPEX 981 €/t (90 %), dont tomates 655 € (6,55 t à 100 €/t, 60 %), emballage 110, énergie 107, main-d'œuvre 98, maintenance, frais, portage du stock, eau-chimie-labo ; CAPEX 111 €/t. Hors tomates (437 €/t), **l'énergie est le premier poste** et le seul qui dépend directement des choix de dimensionnement : fioul + 30 % → + 30 €/t ; un effet de plus → ≈ − 11 €/t ; la facture annuelle pèse 8 fois l'équipement qui la produit.

[COURS] Au Maroc : la tomate et l'eau fixent la taille (655 000 t de tomates ≈ 8 000 ha irrigués, 40–50 Mm³ d'eau ; la filière transforme 100–130 kt par an, 4 usines). L'usine, elle, apporte son eau : 5,5 t évaporées par tonne de concentré, des condensats réutilisés (lavage, NEP, appoint des tours) ; reste critique : les effluents. Énergie : 16 500 t de fioul par an, ≈ 52 000 t de CO₂, 87,9 % de l'énergie importée. Leviers décidés à la conception : condensats et économiseur, un effet de plus (≈ − 20 % de vapeur), chaudière biomasse (grignons d'olive), MVR + électricité renouvelable.

:::box
**À retenir**

- Têtes = demande / cadence effective par tête (TRS compris), arrondi au-dessus, en gardant une marge (u ≈ 0,9).
- Tampon = débit × durée d'arrêt à couvrir ; il se vide grâce à la marge de capacité aval.
- Hors matière première, l'énergie est le premier coût, et c'est la conception qui le fixe.
:::

:::metier
- **Le compromis a/N + bN est universel.** Épaisseur d'isolant (perte thermique en 1/e, coût du matériau en e), nombre d'effets, taille d'un échangeur : l'optimum \(\sqrt{a/b}\) se déplace avec les heures de marche et le prix de l'énergie. C'est exactement ce qu'on fait en optimisation énergétique du bâtiment sur coût global.
- **Ne jamais croire une durée de cycle sans bilan thermique.** Le calcul des 14 cuves est l'erreur type d'un modèle non vérifié par la physique ; \(Q = UA\Delta T\) le casse en une ligne.
:::

## Vérification des connaissances

:::qcm Vérification — étapes 5 et 6
1. Pourquoi faut-il ≈ 77 cuves par lots et non 14 ?
a) parce que la cuve est trop petite en volume
b) parce que sa paroi ne transmet que ≈ 2 500 kW : 31 t d'eau demandent ≈ 8 h, pas 1 h
c) parce que le Brix est trop bas
d) parce que le TRS est faible
= b · \(Q = UA\Delta T = 1 \times 50 \times 50\) kW ; l'hypothèse « 1 h » n'avait jamais été vérifiée.
2. En simple effet, pour évaporer 280 t/h, il faut environ…
a) 77 t/h de vapeur vive
b) 308 t/h de vapeur vive
c) 28 t/h de vapeur vive
d) 3 080 t/h de vapeur vive
= b · On achète plus de vapeur qu'on n'évapore d'eau, et l'énergie part au condenseur.
3. Quand on passe de 1 à 4 effets…
a) la vapeur et la surface sont divisées par 4
b) la vapeur est divisée par ≈ 4, la surface multipliée par ≈ 4
c) la surface diminue
d) rien ne change pour la chaudière
= b · Les effets se partagent le même écart de température : ΔT par effet baisse, la surface monte.
4. Le nombre d'effets optimal \(N^* \approx \sqrt{a/b}\) augmente si…
a) l'usine tourne plus d'heures par an ou la vapeur coûte plus cher
b) l'acier devient moins cher seulement
c) la campagne raccourcit
d) le Brix de sortie baisse
= a · a (énergie annuelle) croît avec les heures et le prix de la vapeur.
5. Limite principale de la somme pondérée ?
a) elle est trop compliquée
b) elle est totalement compensatoire : une note de 1 en résilience peut disparaître dans la moyenne
c) elle interdit de changer les poids
d) elle ne permet pas de classer
= b · D'où les remèdes : MACBETH, Pareto, coût à part, veto (ELECTRE).
6. Combien de têtes de remplissage, avec 222,3 fûts/h et 24,6 fûts/h effectifs par tête ?
a) 9
b) 10
c) 13
d) 4
= b · 9,04 → 10 ; neuf têtes ne tiennent pas la demande et ne laissent aucune marge.
7. Sur quoi dimensionne-t-on le tampon aseptique ?
a) sur le débit du stérilisateur seulement
b) sur la durée d'arrêt du remplissage qu'il doit couvrir, convertie en volume par le débit
c) sur le stock moyen
d) sur la taille de l'entrepôt
= b · 30 min de changement de format × 54,5 t/h → cuve standard de 30 m³ (37 min).
8. Hors tomates, le premier poste de coût du concentré est…
a) la main-d'œuvre
b) l'énergie (fioul et électricité, avec la chaufferie et le poste)
c) le laboratoire
d) le portage du stock
= b · Et c'est le seul qui dépend directement des choix de dimensionnement.
:::
