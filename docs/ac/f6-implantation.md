# Implantation et équilibrage : organiser dans l'espace et dans le temps

*Analyse et conception des systèmes · fiche · supports P4, P5 (cas LabNord) et TD 4*

:::box
**Où on va**

[COURS] Dernière partie : **où placer** les zones (méthode SLP, puis modèles en programmation linéaire en nombres entiers sur le laboratoire LabNord), et **comment répartir** les tâches d'une ligne entre postes (équilibrage, TD 4). Le TD le dit : l'équilibrage organise le travail **dans le temps**, l'implantation **dans l'espace**.
:::

## 1. Le cas LabNord

[COURS] Huit zones, 360 m² = **24 modules de 15 m²** : REC réception (30 m², 2 modules), PRE préparation (45, 3), PCH physico-chimie (90, 6), MIC microbiologie avec sas (75, 5), STK stockage froid et réactifs (30, 2), LAV laverie-stérilisation (30, 2), DEC déchets (15, 1), BUR bureaux (45, 3). Deux bâtiments possibles : l'existant 30 × 14 m (couloir central, deux rangées de 6 m) ou un neuf (forme libre, plus cher, ≈ 18 mois). Norme ISO/IEC 17025 : l'implantation doit empêcher les **contaminations croisées**.

## 2. La méthode SLP en dix étapes

:::box
**Où on va**

[AJOUT] **SLP** (*Systematic Layout Planning*, « planification systématique de l'implantation ») est une méthode pour répondre à une seule question : **dans quel ordre et à quel endroit placer les zones d'un bâtiment**. On part de trois informations : la liste des zones avec leur surface, **qui se déplace entre quelles zones et combien de fois**, et les zones qui ne doivent **jamais** se toucher. On arrive à un plan. Le principe clé : on dessine d'abord le plan idéal **sans bâtiment**, et on ne regarde le bâtiment réel qu'ensuite, pour mesurer ce qu'il coûte.
:::

[COURS] Les dix étapes, en cinq phases :

| Phase | Étape | Ce qu'on fait | Ce qu'on obtient sur LabNord |
|---|---|---|---|
| Analyser | 1 · Activités et parcours | suivre ce qui circule (échantillons, verrerie, déchets) | zones propres / sales, circuit sale MIC → LAV → DEC |
| Analyser | 2 · Matrice des flux | compter les déplacements entre chaque paire de zones | 278 déplacements/jour, 6 paires = 59 % |
| Analyser | 3 · Tableau relationnel | donner à chaque paire un code de proximité A à X | 3 A, 4 E, 4 X |
| Dimensionner | 4 · Surfaces en modules | traduire chaque surface en carrés de 15 m² | 24 modules |
| Dimensionner | 5 · Diagrammes relationnels | dessiner les zones reliées selon leurs codes | forme compacte autour de PRE |
| Concevoir | 6 · Idéal, sans bâtiment | placer les modules au mieux sur une grille | 2 625,9 m/jour (M1), 2 820,8 (M2) |
| Concevoir | 7 · Adaptation au bâtiment | faire entrer l'idéal dans les murs réels | + 12 % dans le bâtiment existant |
| Évaluer | 8 · Grille multicritère et sensibilité | comparer les plans sur plusieurs critères | |
| Décider | 9 · Recommandation | choisir et chiffrer | |
| Décider | 10 · Prise de recul | dire ce que le modèle ne voit pas | |

*Le bâtiment n'arrive qu'à l'étape 7 : imposer une forme dès le départ, c'est s'interdire de voir les autres.*

### Étape 1 · Activités et parcours : qui circule où

[COURS] On suit quatre parcours (échantillon de chimie, échantillon de microbiologie, verrerie sale vers la laverie, déchets). Ils séparent deux mondes : les **zones propres** (REC réception, PRE préparation, STK stockage, BUR bureaux), les **zones sales** (LAV laverie, DEC déchets), et la **microbiologie** MIC entre les deux, d'où son **sas** (une petite pièce tampon à l'entrée).

[COURS] **Marche en avant** : le circuit sale MIC → LAV → DEC ne passe ni par PRE ni par STK.

[EXPLICATION] « Marche en avant » veut dire : ce qui est sale avance toujours vers la sortie, sans jamais revenir croiser ce qui est propre. C'est la règle d'hygiène qui produira les codes X de l'étape 3.

### Étape 2 · Matrice des flux : combien de déplacements

[COURS] La **matrice des flux** est un tableau zones × zones : chaque case contient le nombre de déplacements par jour entre deux zones. On **additionne les deux sens** (REC → PRE 30 et PRE → REC 10 donnent 40 déplacements/jour). Total **278 déplacements/jour** ; six paires sur seize (REC–PRE 40, PRE–PCH 30, MIC–LAV 30, PRE–MIC 25, PRE–STK 20, PCH–LAV 20) en font 59 % : l'implantation se joue d'abord sur elles.

[[sim:acslpflux]]

### Étape 3 · Tableau relationnel : flux + exigences

[AJOUT] Chaque paire de zones reçoit un **code de proximité**, du plus fort au plus faible : **A** absolument nécessaire d'être proches, **E** spécialement important, **I** important, **O** ordinaire, **U** sans importance, **X** indésirable (il faut les éloigner).

[COURS] Sur LabNord : **A** pour REC–PRE, PRE–PCH, MIC–LAV (les trois plus gros flux) ; **E** pour PRE–MIC, PRE–STK, PCH–LAV ; **X** pour PCH–MIC (vapeurs, aérosols, ventilations opposées), DEC–PRE, DEC–STK, DEC–BUR (contamination, odeurs). LAV–DEC passe de I à E : flux faible, mais fin du circuit sale qu'on veut court. *Aucun X ne se lit dans une matrice de flux : le tableau relationnel fusionne flux et exigences sanitaires.*

[[sim:acslprel]]

### Étapes 4 et 5 · Modules et diagramme relationnel

[COURS] **Étape 4** : chaque surface est traduite en **modules** de 15 m² (≈ 3,9 × 3,9 m) : 360 m² = 24 modules, de 1 (DEC) à 6 (PCH). Avec des petits carrés, toutes les formes restent possibles.

[COURS] **Étape 5** : on dessine les zones reliées selon leurs codes, sans bâtiment. Lecture : un axe REC–PRE, deux branches PCH et MIC, LAV entre les deux, DEC au bout. Rien n'appelle une forme allongée : **la forme qui convient est compacte, autour de PRE**.

[[sim:acslpdiag]]

### Étapes 6 à 10 · De l'idéal au bâtiment, puis la décision

[EXPLICATION] L'étape 6 place réellement les 24 modules sur une grille pour minimiser les mètres parcourus : c'est ce que font les modèles M1 et M2 des parties 3 et 4. L'étape 7 refait le calcul dans les murs du bâtiment existant (30 × 14 m, couloir central) : l'écart avec l'idéal est le **prix du bâtiment** (12,0 %). Les étapes 8 à 10 comparent les plans sur plusieurs critères, recommandent, et disent les limites du modèle.

:::box
**À retenir**

- SLP = analyser (parcours, flux, codes) → dimensionner (modules, diagramme) → concevoir (idéal, puis bâtiment) → évaluer → décider.
- Flux d'abord, mais les exigences (X) ne se voient pas dans les flux.
- Idéal sans bâtiment avant adaptation : sinon on ne voit pas ce que coûte le bâtiment.
- Marche en avant : le sale ne croise jamais le propre.
:::

## 3. Modéliser l'implantation idéale : M1, formes libres

[COURS] Données : zones z (8), modules c = (i, j) (24) de centres \((x_c, y_c)\), surfaces \(n_z\), flux \(f_{ab}\) (16 paires), paires de modules voisins (38), paires interdites \(\mathcal X\) (4), modules du bord \(\partial\).

[COURS] Décision : \(u_{zc} \in \{0,1\}\), 1 si le module c est attribué à la zone z. **Clé** : \(n_z\) étant fixé, le centre de zone est **linéaire en u** :

\[ X_z = \frac{1}{n_z}\sum_c x_c\,u_{zc}, \qquad Y_z = \frac{1}{n_z}\sum_c y_c\,u_{zc}. \]

[COURS] Objectif (mètres parcourus par jour) et linéarisation de la valeur absolue, exacte puisqu'on minimise :

\[ \min \sum_{(a,b)} f_{ab}\,(\delta^x_{ab} + \delta^y_{ab}), \qquad \delta^x_{ab} \ge X_a - X_b,\quad \delta^x_{ab} \ge X_b - X_a \ (\text{idem en } y). \]

[COURS] Contraintes : \(\sum_c u_{zc} = n_z\) (surface) ; \(\sum_z u_{zc} = 1\) (partition) ; \(u_{ac} + u_{bc'} \le 1\) pour \((c,c')\) voisins et \((a,b) \in \mathcal X\) (pas de cloison commune) ; \(\sum_{c \in \partial} u_{zc} \ge 1\) pour REC et DEC (accès extérieur).

[COURS] Il manque « **une zone est d'un seul tenant** » : sans elle, le solveur coupe une zone en morceaux sans rien perdre. On l'écrit par un **flot** : \(s_{zc}\) = 1 si c est la source de z (une seule, \(\sum_c s_{zc} = 1\), \(s_{zc} \le u_{zc}\)) ; \(g_{z,cc'} \ge 0\) unités de flot de z envoyées de c vers son voisin c′ ; conservation \(\sum_{c'} g_{z,cc'} - \sum_{c'} g_{z,c'c} = n_z s_{zc} - u_{zc}\) ; le flot ne circule que dans la zone : \(g_{z,cc'} \le (n_z - 1)\,u_{zc}\) et \(\le (n_z - 1)\,u_{zc'}\). La source émet \(n_z - 1\) unités, chaque autre module en garde une : tous sont reliés à la source.

[COURS] Taille : 1 024 variables dont 384 binaires. Résultat : **2 625,9 m/jour** (meilleure solution trouvée en 400 s), sans preuve d'optimalité (borne ≈ 328 : relaxation continue trop faible), et des formes en C et en L difficiles à construire.

## 4. M2, la méthode des bandes

[COURS] On impose un **chemin** \(\pi\) qui serpente sur la grille (6 × 4 modules, 23,2 × 15,5 m) ; décision \(v_{zk} = 1\) si la zone z commence à la position k (\(k \le 24 - n_z + 1\)), \(\sum_k v_{zk} = 1\) ; \(u_{z,\pi(j)} = \sum_{k=j-n_z+1}^{j} v_{zk}\). Surface et « d'un seul tenant » sont **vraies par construction** ; 176 binaires. *Imposer un chemin transforme un problème de formes en problème d'ordre.*

[COURS] Optimum **2 820,8 m/jour** en 6 s, séquence REC → PRE → BUR → MIC → DEC → LAV → PCH → STK, confirmé par l'énumération (20 160 séquences, 652 faisables). *Deux méthodes indépendantes qui donnent le même optimum : c'est ainsi qu'on valide un modèle.* Une solution de M2 se construit et se vérifie à la main en dix minutes (positions, centres, coût paire par paire).

[COURS] Comparaison : glouton CORELAP 3 697,4 (infaisable : PCH–MIC, DEC–PRE, DEC–BUR), échanges de deux zones 3 214,6 (optimum local), échanges avec 100 départs 2 820,8 (atteint 10 fois sur 100, sans garantie), énumération et PLNE M2 2 820,8 (optimum de M2), PLNE M1 2 625,9. *L'heuristique propose, l'énumération ou la PLNE prouvent ; sans preuve, on dit « la meilleure que nous ayons trouvée ».*

[COURS] Prix chiffrés : **≥ 7,4 %** pour la régularité (M1 → M2), 1,2 % pour le couloir (bandes → neuf compact), **12,0 %** pour l'enveloppe existante 30 × 14 m. Limites : distance rectilinéaire entre centres (bonne pour classer, pas pour prédire les mètres), grille et formes choisies, complexité (généralise l'affectation quadratique, NP-difficile ; au-delà d'une vingtaine de zones, métaheuristiques et écart à la borne). *Un optimum vaut pour le modèle résolu.*

[[sim:aclabnord]]

:::box
**À retenir**

- Surface fixée ⇒ centre linéaire ⇒ PLNE. La connexité s'écrit par un flot.
- M2 ⊂ M1 : il ne peut pas faire mieux ; l'écart mesure le prix de la régularité.
- Toujours dire quel modèle est résolu (grille, formes, distance) et si l'optimum est prouvé.
:::

## 5. Équilibrer une ligne (TD 4)

[COURS] Rappels du TD : takt \(T_{takt}\) = temps disponible / demande ; nombre minimal de postes \(N_{min} = \lceil \sum_i t_i / T_{takt} \rceil\) ; efficacité \(E = \sum_i t_i / (N \times T_{takt})\) ; indice de lissage \(SI = \sqrt{\sum_k (S_{max} - S_k)^2}\) où \(S_k\) est la charge du poste k ; coût d'implantation \(C = \sum_{i,j} w_{ij} d_{ij}\).

[COURS] **LCR** (*largest candidate rule*) : parmi les tâches disponibles (prédécesseurs faits) qui tiennent dans le temps restant du poste, prendre la plus longue. **RPW** (*ranked positional weight*) : prendre celle dont le temps augmenté de celui de **toutes ses suivantes** est le plus grand.

[EXPLICATION] Une tâche ne peut entrer dans un poste que si tous ses prédécesseurs sont déjà affectés (à ce poste ou à un poste précédent), et la charge d'un poste ne dépasse jamais le takt. \(N_{min}\) est une borne : les précédences et l'indivisibilité des tâches peuvent l'empêcher d'être atteinte (TD 4, exercice 1, question 6).

[[sim:acequil]]

:::box
**À retenir**

- Le takt borne la charge de chaque poste ; \(N_{min}\) est une borne inférieure, pas une promesse.
- LCR regarde la tâche, RPW regarde la tâche et tout ce qu'elle bloque.
- Dans l'espace comme dans le temps, l'arrangement compte autant que le nombre.
:::

:::metier
- **La PLNE est ton outil de modélisation.** Linéariser une valeur absolue, rendre un centre linéaire en fixant une surface, écrire une connexité par un flot : ce sont les trois gestes classiques de la recherche opérationnelle, qui servent aussi à placer des capteurs ou à découper un domaine de simulation.
- **Valider un modèle par deux méthodes indépendantes** (PLNE et énumération) est la même discipline que comparer un code numérique à une solution analytique avant de lui faire confiance.
:::

## Vérification des connaissances

:::qcm Vérification — implantation et équilibrage
1. Pourquoi le centre d'une zone est-il linéaire en u dans M1 ?
a) parce que les modules sont carrés
b) parce que la surface \(n_z\) est fixée : on divise par une constante
c) parce que la distance est rectilinéaire
d) parce que u est continue
= b · \(X_z = \frac{1}{n_z}\sum_c x_c u_{zc}\) : somme pondérée par une donnée.
2. Que garantit le flot depuis une source unique par zone ?
a) la surface de la zone
b) que la zone est d'un seul tenant
c) que la zone est rectangulaire
d) que la zone touche le bord
= b · Chaque module doit recevoir une unité de flot venue de la source, en ne passant que par des modules de la zone.
3. M2 donne 2 820,8 m/jour et M1 2 625,9. Pourquoi M2 ne peut-il pas faire mieux ?
a) parce qu'il a moins de variables
b) parce que toute solution de M2 est une solution de M1 : c'est un cas particulier
c) parce qu'il est résolu plus vite
d) parce que sa séquence est fausse
= b · L'écart (≥ 7,4 %) mesure le prix de formes régulières.
4. Un X entre PCH et MIC vient…
a) de la matrice des flux
b) d'une exigence sanitaire (vapeurs, aérosols, ventilations opposées), invisible dans les flux
c) de la surface des zones
d) du coût du bâtiment
= b · Le tableau relationnel fusionne flux et exigences.
5. Takt 30 s, contenu de travail 168 s. \(N_{min}\) ?
a) 5
b) 6
c) 7
d) 168
= b · ⌈168/30⌉ = ⌈5,6⌉ = 6 ; le TD montre pourtant qu'aucun équilibrage à 6 postes n'existe.
6. La règle RPW choisit la tâche…
a) la plus longue qui tient dans le poste
b) dont le temps plus celui de toutes ses suivantes est le plus grand
c) qui a le moins de prédécesseurs
d) au hasard
= b · Elle priorise ce qui bloque le plus de travail en aval.
7. Une heuristique d'échanges trouve 2 820,8 m/jour 10 fois sur 100. On peut dire…
a) que c'est l'optimum, prouvé
b) que c'est la meilleure solution trouvée, sans garantie, sauf si une preuve (énumération, PLNE) le confirme
c) que l'heuristique est fausse
d) que M1 est inutile
= b · Ici l'énumération et la PLNE confirment que c'est l'optimum de M2.
:::
