# Chapitre 1 : de l'intention stratégique au problème de conception

*Analyse et conception des systèmes de production · F. Riane · fiche · support P1*

:::box
**Où on va**

[COURS] Le chapitre répond à une seule question : **que doit accomplir le système, avant de chercher comment le construire** (phase P0, « cadrer »). On y apprend à transformer une phrase de client en exigences vérifiables, à classer les données par confiance, et à tester plusieurs architectures dans plusieurs futurs. Il se termine par un calcul « naturel » de l'usine de tomate qui donne 514 machines : ce sera le contre-exemple de tout le cours.

Légende : [COURS] vient de tes supports, [EXPLICATION] développe un point des supports, [AJOUT] vient de moi.
:::

## 1. Concevoir n'est pas piloter

[COURS] Deux métiers qu'on confond :

| | Conception des systèmes d'opérations | Management des opérations |
|---|---|---|
| Question | Quelle architecture ? | Comment faire tourner au quotidien ? |
| Contenu | comment le travail est réalisé, comment les flux circulent, quelles ressources et capacités, comment elles sont organisées et connectées, selon quelles règles | planification, ordonnancement, affectation, stocks, qualité, maintenance, réaction aux aléas, amélioration |

[COURS] Trois horizons de décision : **stratégique** (quel système voulons-nous ? localisation, capacité globale, technologie majeure), **tactique** (comment allouer les ressources ? plan de production, équipes, stocks, maintenance planifiée), **opérationnel** (comment piloter aujourd'hui ? séquence, priorités, réaction aux aléas). Le design doit anticiper les deux niveaux du dessous.

[COURS] Biens et services, mêmes abstractions, réalités différentes : l'unité de flux est une tomate ou un patient, l'attente est un encours qui dégrade la matière ou une file qui dégrade l'expérience et le risque.

:::box
**À retenir**

- Concevoir = fixer l'architecture (flux, ressources, capacités, règles). Piloter = la faire tourner.
- Trois horizons : stratégique, tactique, opérationnel ; la conception prépare les deux autres.
- Mêmes concepts pour biens et services, conséquences physiques, humaines et éthiques différentes.
:::

## 2. Le piège de la solution évidente

[COURS] « Construisons une usine de concentré de tomate de 100 000 tonnes par an. » Cette phrase contient **huit décisions cachées** : transformer, faire du concentré, internaliser, 100 000 t/an, le marché, le site, la technologie, le mode d'exploitation. Le premier acte de conception est de **rouvrir raisonnablement l'espace du problème**.

[COURS] Cinq mots à ne pas confondre : **situation** (état observé), **symptôme** (manifestation jugée indésirable), **besoin** (résultat attendu), **problème** (écart entre l'état actuel ou prévisible et l'état souhaité, *expliqué et contextualisé*), **solution** (réponse candidate). Observation ≠ cause ≠ besoin ≠ solution.

[COURS] Exemple du support : symptôme « livraisons avec 2 jours de retard » ; problème « en pointe, la ligne est limitée à 80 unités/jour pour une demande de 110 » ; besoin « absorber les pointes sans augmenter les retards » ; spécification « au moins 115 unités/jour, défauts < 1 %, sécurité, investissement ≤ X € ».

[COURS] Gabarit du *problem statement* : « Dans [contexte], le [système] présente [écart, problème ou opportunité], ce qui entraîne [impacts]. Le projet vise [besoin], avec [objectifs mesurables], dans le respect de [contraintes]. » Il doit être **assez précis pour orienter, assez neutre pour ne pas verrouiller la solution**.

[COURS] **Test de neutralité technologique** : pourrait-on satisfaire l'énoncé par plusieurs solutions différentes ? « Installer un évaporateur triple effet » est une solution ; « réduire la teneur en eau jusqu'à la concentration cible » est un besoin. « Ajouter 20 lits » devient « absorber les variations de la demande d'hospitalisation en maintenant le niveau de service ».

[[sim:acneutre]]

:::box
**À retenir**

- Une phrase de client cache des décisions : les lister avant de calculer.
- Problème = écart + contexte + mécanisme + impact ; ce n'est ni le symptôme ni la solution.
- Un bon énoncé passe le test de neutralité : plusieurs solutions doivent rester possibles.
:::

## 3. La filière avant l'usine

[COURS] Une usine n'est qu'un maillon : amont agricole → collecte → transformation → aval → marché, traversés par **trois flux interdépendants : matière, information, valeur**. Le cas a deux origines : la tomate d'industrie du **Gharb** (flux principal, dimensionne la ligne) et les surplus de primeur du **Souss-Massa** (flux secondaire, ≈ 700 km d'Agadir à Kénitra). Deux architectures restent ouvertes : transporter le fruit frais (pertes, dégradation) ou un **atelier satellite** de prétraitement près des champs.

[COURS] **Optimiser l'usine ne garantit pas d'optimiser la filière** : une usine centrale moins chère par tonne mais loin des récoltes peut perdre plus en transport, pertes et qualité. *Value chain before plant design.*

[COURS] **La frontière change les décisions possibles** : A = usine (réception → stockage), B = chaîne étendue (collecte → stockage), C = filière (amont → marché). Ce qui est dehors devient une contrainte ; ce qui est dedans peut devenir un levier.

:::box
**À retenir**

- Trois flux : matière, information, valeur.
- Le bon optimum se cherche à l'échelle de la filière, pas de l'usine seule.
- Choisir la frontière, c'est choisir ce qu'on a le droit de modifier.
:::

## 4. De l'attente à l'exigence vérifiable

[COURS] Une attente devient exigence en cinq champs : **fonction** (ce que le système doit faire), **critère** (ce qu'on mesure), **niveau** (la valeur), **flexibilité/tolérance** (la variation acceptée), **vérification** (comment on prouvera). Exemple : concentrer le jus, critère °Brix, niveau 28 °Brix, tolérance ± 1, vérification au réfractomètre.

[COURS] Repères de °Brix : tomate fraîche 4–6, jus 5–8, concentré léger 12–18, **double concentré 28–30**, triple concentré 36–40.

[COURS] « Bonne qualité », « livraison rapide », « maintenance facile » sont trop vagues. Test : *si deux équipes peuvent conclure différemment sur la conformité d'une même solution, l'exigence est mal définie.*

[COURS] **Classes de flexibilité** : F0 impératif (seuil réglementaire, sécurité), F1 très peu flexible (durée de conservation contractuelle), F2 négociable dans une plage (capacité initiale), F3 souhaitable. *Un critère F0 ne se compense jamais par un meilleur CAPEX.*

[COURS] La **matrice de traçabilité des exigences** (RTM) garde pour chaque exigence : ID, fonction, critère, niveau, tolérance, flexibilité, source, vérification.

:::box
**À retenir**

- Exigence = fonction + critère + niveau + tolérance + vérification.
- F0 > F1 > F2 > F3 : on n'échange pas un F0 contre de l'argent.
- La RTM relie chaque exigence à sa source et à sa preuve future.
:::

## 5. Concevoir sous incertitude

[COURS] **Trois statuts de maturité** des données : **V** validée (mesurée, contractuelle : peut soutenir une décision engageante), **O** ordre de grandeur (benchmark, estimation argumentée : conception préliminaire, confirmation requise), **H** hypothèse (valeur de travail : à suivre et tester). La maturité est relative à l'usage : un O suffit pour comparer des concepts, pas pour signer un contrat.

[COURS] **Priorité d'une hypothèse ∝ incertitude × impact sur la décision.** Incertitude forte et impact fort : rechercher/tester en priorité. Incertitude faible et impact fort : valider avant décision. Incertitude forte et impact faible : documenter/différer. Les deux faibles : surveiller.

[[sim:acmatur]]

[COURS] Deux réponses complémentaires à l'incertitude : des **concepts** (ce que je peux décider : C1 intégré sur un site, C2 déporté avec prétraitement près des champs, C3 externalisé) et des **scénarios** (ce que je ne maîtrise pas : S0 référence, S1 bas −25 %, S2 haut +30 % avec pics, S3 rupture, énergie ou réglementation). On croise **concepts × scénarios** : la question n'est plus « quelle est la meilleure solution ? » mais **« quel concept reste acceptable dans les futurs plausibles ? »**

[COURS] Le fil complet : exigences → maturité V/O/H → incertitudes critiques → concepts → scénarios → évaluation → choix robuste. On ne cherche pas à supprimer toute incertitude, mais à savoir **lesquelles peuvent changer la décision**.

:::box
**À retenir**

- V / O / H : le statut dit quel engagement une donnée peut porter.
- Incertitude × impact classe les hypothèses à tester d'abord.
- Robustesse = rester acceptable dans plusieurs scénarios, pas être optimal dans un seul.
:::

## 6. Le dimensionnement « naturel » : 514 machines

[COURS] Méthode tentante : partir des 100 000 t en sortie, **remonter la ligne** et diviser à chaque poste par son TRS et ses taux (rendement matière η, qualité q). On obtient 1 940 581 t de tomates à acheter, ≈ 900 t/h en réception (36 camions de 25 t par heure, 24 h/24 pendant 90 jours), **514 machines, ≈ 18 000 m²**, ≈ 100 M€ d'équipements. *Aucune erreur d'arithmétique, le tableur ne proteste jamais.*

[COURS] Trois signaux d'alerte : **la physique** (19,4 t de tomates par t de concentré, contre ≈ 6,6 au maximum physique : la matière sèche ne se crée pas) ; **le gisement** (1,94 Mt, plus que toute la production marocaine de 1,44 Mt) ; **l'usine** (19 tonnes « perdues » pour 1 transformée, 800 camions de déchets par jour). *Un ordre de grandeur se contrôle à chaque étape, pas à la fin.*

[COURS] Les **quatre erreurs de raisonnement** :

1. **Le TRS mesure du temps perdu, pas de la matière perdue.** Une laveuse arrêtée ne détruit pas de tomates : elles attendent. Le TRS dimensionne une capacité (t/h), jamais un tonnage à acheter (t/an).
2. **L'eau évaporée n'est pas une perte** : c'est la fonction de l'évaporateur ; ses ≈ 516 000 t de vapeur deviennent des condensats utiles.
3. **La même perte comptée deux fois** : le Q de la remplisseuse et le « contrôle des fûts » sont une seule donnée, et un concentré hors Brix est recyclé, pas jeté.
4. **Le produit change de nature, l'unité aussi** : tomates, jus, eau évaporée, concentré, fûts. On ne propage pas « des tonnes » sans dire de quoi.

[COURS] D'où vient le facteur 3 : × 2,78 parce que les TRS ont été divisés comme des rendements, × 1,05 pour la qualité comptée deux fois ; seul le reste est physique. **Les deux tiers du résultat viennent d'une confusion entre temps et matière.** Au dernier poste, l'erreur d'unité (« 8 fûts/h » lus comme 8 t/h, alors qu'un fût fait 200 kg) l'emporte : 10 remplisseuses au lieu de 37, la ligne ne livrerait que ≈ 28 % de l'objectif. *Les erreurs ne vont pas toutes dans le même sens.*

[[sim:acnaif]]

:::box
**À retenir**

- Pertes de matière (bilan matière) et pertes de temps (TRS, capacité) ne se mélangent jamais.
- Contrôler l'ordre de grandeur à chaque poste : t de tomates par t de concentré, gisement, déchets.
- À chaque poste, demander d'abord : quelle grandeur le dimensionne, et dans quelle unité ?
:::

:::metier
- **En quantification d'incertitude, le tableau V/O/H est ton outil quotidien.** Une simulation thermique de bâtiment a des entrées mesurées (V), tirées de normes (O) et supposées (H). La règle « incertitude × impact » est exactement ce que fait une analyse de sensibilité (indices de Sobol) : on ne réduit l'incertitude que sur les entrées qui changent la décision.
- **Concepts × scénarios, c'est de la conception robuste.** Choisir une isolation ou un système de chauffage acceptable sous plusieurs climats futurs plutôt qu'optimal pour un seul relève du même raisonnement.
:::

## 7. La démarche du cours en huit étapes

[COURS] **Phase A, comprendre** : 1 besoin (que produire, pour qui, à partir de quoi ?), 2 système (que contient l'usine, de quoi dépend-elle ?), 3 flux (combien passe, à quel rythme, quand ?), 4 accumulations (où la matière attend-elle, combien de temps ?). **Phase B, concevoir** : 5 solutions (quelle technologie par fonction ?), 6 dimensionnement (quelle capacité, quelles marges ?), 7 performances (tient-elle ses promesses ?), 8 décision (était-ce la bonne usine ?). Deux boucles : si les performances déçoivent, on redimensionne ; si la capacité visée n'était pas la bonne, on revient au besoin.

## Vérification des connaissances

:::qcm Vérification — chapitre 1
1. « Installer un évaporateur triple effet » est…
a) un besoin
b) une solution, qui ne passe pas le test de neutralité technologique
c) une exigence vérifiable
d) un symptôme
= b · Une seule solution satisfait l'énoncé. La version neutre est « réduire la teneur en eau jusqu'à la concentration cible ».
2. Un problème, au sens du cours, relie…
a) un écart, un contexte, des causes ou mécanismes et un impact sur la performance
b) un objectif chiffré et un budget
c) une machine et sa capacité
d) une plainte de client et une date
= a · C'est ce qui le distingue d'un symptôme (ce qu'on observe) et d'une solution (comment agir).
3. Une exigence de classe F0…
a) peut être relâchée si le CAPEX baisse beaucoup
b) est impérative : on ne la compense jamais par un meilleur coût
c) est simplement souhaitable
d) est négociable dans une plage
= b · Exemple : un seuil réglementaire ou une sécurité critique.
4. Une donnée de statut O (ordre de grandeur)…
a) suffit pour signer un contrat
b) suffit pour comparer des concepts, mais demande une confirmation avant engagement
c) doit être ignorée
d) est une valeur mesurée
= b · La maturité est relative à l'usage.
5. Quelle hypothèse faut-il tester en priorité ?
a) incertitude faible, impact faible
b) incertitude forte, impact faible
c) incertitude forte, impact fort
d) incertitude faible, impact fort
= c · Criticité ∝ incertitude × impact sur la décision.
6. Dans le calcul naïf, diviser le tonnage par le TRS de chaque poste revient à…
a) compter des heures perdues comme des tonnes perdues
b) appliquer correctement le bilan matière
c) tenir compte de l'eau évaporée
d) prendre une marge de sécurité raisonnable
= a · Une machine arrêtée ne détruit pas de matière : le TRS dimensionne une capacité, pas un tonnage à acheter.
7. Pourquoi le calcul naïf donne-t-il trop peu de remplisseuses (10 au lieu de 37) ?
a) parce que le TRS est compté deux fois
b) parce que « 8 fûts/h » a été lu comme 8 t/h, alors qu'un fût fait environ 0,2 t
c) parce que la remplisseuse n'a pas de TRS
d) parce que le marché est trop petit
= b · L'erreur d'unité (÷ 5) l'emporte au dernier poste sur les erreurs qui gonflent le tonnage.
8. La question robuste, après le croisement concepts × scénarios, est…
a) quelle est la meilleure solution dans le scénario de référence ?
b) quel concept reste acceptable dans les futurs plausibles ?
c) quel scénario est le plus probable ?
d) quel concept coûte le moins ?
= b · On cherche une architecture défendable, pas un optimum fragile.
:::
