# Data Analysis — Fiche de révision rapide
*K. Dahi · CM1/CM2 · Fiche éclair · TD 14h*
CM1 & CM2 : BI, chaîne décisionnelle, Data Warehouse, modélisation multidimensionnelle, Power BI

> **Le fil rouge du cours en une phrase.** Les données de production sont détaillées, distribuées, hétérogènes et volatiles — donc inutilisables telles quelles par un décideur qui n'est ni informaticien ni statisticien. Toute la chaîne BI (ETL → entrepôt → modèle en étoile → tableau de bord) n'existe que pour corriger ces quatre défauts, un par un.

## 1. Vocabulaire à ne pas confondre (c'est là que le QCM se joue)

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Donnée = brute, sans contexte ; information = contextualisée, porteuse de sens.
- OLTP = transactions du quotidien, détaillées ; OLAP = analyse, agrégée, historique.
- Pile : opérationnel → ODS (seul étage volatil) → Data Warehouse (un seul) → Data Marts (plusieurs, par métier) → Data Mining.
- ETL transforme avant de charger ; ELT charge le brut puis transforme.
:::

### ▶ Donnée vs Information
- **Donnée** : résultat brut d'une mesure, sans contexte. « 120 accidents en septembre sur l'axe Marrakech–Agadir. »
- **Information** : donnée contextualisée, traitée, agrégée ⇒ porteuse de sens. « −10 % d'accidents par rapport à août. »
- **Information stratégique** : information susceptible de confirmer ou de remettre en cause la stratégie. On parle d'**information critique** quand l'impact est fort.

### ▶ Data Analytics vs Data Science
| | Data Analytics (*ce cours*) | Data Science |
|---|---|---|
| Focus | Le passé : tendances, insights | Le futur : modèles prédictifs |
| Techniques | Descriptif + diagnostique, reporting | Machine/deep learning, modélisation statistique |
| Outils | Excel, SQL, Power BI, Tableau | Python, R, TensorFlow, Hadoop |
| Résultat | Aide à la décision sur données passées | Prédiction et automatisation |

> **Chiffre à retenir** : ≈ 90 % des projets data en entreprise sont de l'analyse/BI, ≈ 10 % de l'IA. Sans donnée propre et structurée, pas d'IA fiable.

### ▶ OLTP vs OLAP
| | OLTP (*On-Line Transaction Processing*) | OLAP (*On-Line Analytical Processing*) |
|---|---|---|
| Rôle | Exécuter les transactions du quotidien | Piloter, analyser en transversal |
| Utilisateurs | Agents opérationnels, nombreux, concurrents | Décideurs, peu nombreux, non concurrents |
| Support | ERP, bases de production | Entrepôt de données |
| Données | Détaillées, récentes, réparties, non homogènes | Globalisées, historiques, centralisées, intégrées |
| Question type | « Le 15/01 à 13h12, X a retiré 500 DH. » | « Volume des ventes par produit et par région au T2 ? » |

### ▶ Les quatre structures de stockage (à connaître dans l'ordre)
Empilement du bas vers le haut : **Systèmes opérationnels → ODS → Data Warehouse → Data Marts → Data Mining / Analysis**.
- **ODS** (*Operational Data Store*) : données orientées sujet mais **volatiles**, pour une **décision ponctuelle**. Donne la vision immédiate et intégrée de l'état des systèmes opérants. C'est le seul étage volatil.
- **Data Warehouse** : collection orientée sujet, intégrée, **non volatile**, historisée. Il y en a **un seul** par organisation.
- **Data Mart** : magasin orienté sujet, non volatil, ciblé sur un **métier** (Finance, Ventes…), avec un jeu limité de dimensions et de mesures. Il y en a **plusieurs**.
- **Data Mining** : l'ensemble des outils et méthodes d'analyse pour dégager des tendances, segmenter, établir des corrélations.
- **Data Lake** (évoqué au quiz) : stocke les données **brutes**, structurées ou non. À ne pas confondre avec le DW, qui est structuré et modélisé pour l'analyse.

> **ETL vs ELT.** ETL = Extract → Transform → Load : on transforme **avant** de charger. ELT : on charge d'abord le brut, la transformation se fait **après**, dans le Data Warehouse ou le Data Lake (qui ont la puissance de calcul). C'est la seule différence : où et quand a lieu la transformation.

[[sim:dapile]]


[[sim:daquiz]]



## 2. Les 4 types d'analyse — la question à laquelle chacune répond

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Descriptive : que s'est-il passé ? Diagnostique : pourquoi ? Prédictive : que va-t-il se passer ? Prescriptive : que faire ?
- Les deux premières = Data Analytics, les deux dernières = Data Science.
:::
| Type | Question | Exemple |
|---|---|---|
| Descriptive | Que s'est-il passé ? | Rapport des ventes du mois dernier ; heures de pointe du site web |
| Diagnostique | Pourquoi cela s'est-il produit ? | Pourquoi les ventes ont chuté au T3 (retours clients, concurrence) |
| Prédictive | Que va-t-il se passer ? | Ventes du mois prochain ; risque de panne d'un équipement |
| Prescriptive | Comment faire pour que cela arrive ? | Recommander des remises ; envoyer les chauffeurs vers les zones à forte demande |

*Ordre croissant de valeur et de difficulté. La descriptive et la diagnostique relèvent du Data Analytics ; la prédictive et la prescriptive basculent vers la Data Science.*

## 3. CRISP-DM — le cycle de vie d'un projet data

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Six phases cycliques : Business Understanding, Data Understanding, Data Preparation, Modeling, Evaluation, Deployment.
- La première conditionne tout ; une évaluation ratée renvoie en arrière. C'est le plan de ton rapport.
:::
*Cross Industry Standard Process for Data Mining.* Six phases, **cycliques** (on revient en arrière) :
1. **Business Understanding** — objectifs métier, évaluation de la situation (ressources, contraintes, risques), traduction en objectifs analytiques + critères de succès, plan de projet. C'est la phase qui conditionne la réussite du projet.
2. **Data Understanding** — collecter, décrire, explorer (tendances, anomalies, distributions, corrélations), évaluer la qualité.
3. **Data Preparation** — sélection des variables pertinentes ; nettoyage (doublons, valeurs manquantes, erreurs) ; transformation (normalisation, extraction de *features*, puis *feature selection*).
4. **Modeling** — choix d'algorithmes (Random Forest, régression logistique, K-Means…) ; en BI, cette phase = créer les relations et jointures entre les tables ; entraînement et comparaison de modèles.
5. **Evaluation** — critères techniques (précision, rappel, RMSE, courbes ROC) et critères métier (ex. anticiper une panne au moins 15 jours avant).
6. **Deployment** — mise en production : dashboards, documentation (modèle, manuel utilisateur, règles de rafraîchissement, définition des indicateurs), suivi et mise à jour.

> **Rappel évaluation** : le rapport du projet doit détailler la méthode CRISP ⇒ ces six phases sont votre plan de rapport.

[[sim:dacrisp]]


## 4. La chaîne décisionnelle (architecture BI)

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Planification → ETL → Stockage → Analyses → Restitution.
- L'ETL conditionne la qualité de tout ; la restitution est la seule partie visible.
:::
**Planification → ETL → Stockage → Analyses → Restitution**
- **Planification** : cadrage et administration du projet, avec surtout une stratégie de sécurité (ex. RH : un responsable voit le salaire de son équipe, pas celui de son chef).
- **ETL** : extraction depuis des sources multiples, transformation/agrégation, chargement dans l'entrepôt. Phase incontournable : elle conditionne la qualité de tout le reste.
- **Stockage** : choix du modèle de l'entrepôt (étoile, flocon…).
- **Analyses** : statistique, économétrie, data mining, recherche opérationnelle.
- **Restitution** : tableaux de bord et rapports — la partie émergée de l'iceberg, la seule que voient la plupart des utilisateurs, avec gestion des droits.

## 5. Le Data Warehouse : définition d'Inmon et ses 4 caractéristiques

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Inmon : orienté sujet, intégré, non volatil, historisé.
- Non volatil = rien n'est supprimé (un billet annulé reste). Historisé = toutes les versions avec leur date.
:::
> **Inmon (1990)** : « collection de données **orientées sujet**, **intégrées**, **non volatiles** et **évolutives dans le temps** (historisées), organisées pour le support d'un processus d'aide à la décision. »

1. **Orienté sujet** : organisé par sujet métier (Clients, Trains, Ventes, Ponctualité) et non par application. Permet de répondre à « quels trains sont les plus rentables entre Casablanca et Tanger ? ».
2. **Intégré** : les sources sont hétérogènes, il faut normaliser. Ex. « H/F » et « Homme/Femme » → un seul format ; euros et dirhams → tout en MAD ; « Casa–Tgr » et « Casablanca–Tanger » → un seul libellé.
3. **Non volatile** : ni mise à jour ni suppression. Un billet annulé disparaît de la base opérationnelle mais reste dans l'entrepôt — sinon impossible de calculer un taux d'annulation.
4. **Historisé** : toutes les versions sont conservées avec leur date. L'opérationnel ne garde que la dernière version (on perd que le train 101 desservait Casablanca en 2023).

[[sim:dainmon]]


*Trois niveaux d'abstraction pour le concevoir* : **conceptuel** (faits + dimensions, vue métier) → **logique** (étoile, flocon, constellation, vue organisationnelle) → **physique** (stockage et ETL, vue technique).

## 6. Modélisation multidimensionnelle

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Fait = ce qu'on mesure (numérique, agrégeable) ; dimension = axe d'analyse (ce qui suit « par »).
- Granularité = ce que représente une ligne de la table de faits ; à fixer avant de construire.
- Étoile (dimensions aplaties, peu de jointures) ; flocon (dimensions normalisées) ; constellation (plusieurs tables de faits).
- Jointure = le lien ; cardinalité = sa multiplicité (dimension 1 → ∗ faits).
:::

### ▶ Faits et dimensions
- **Fait** : ce qu'on **mesure**, quantitatif et agrégeable (nombre de billets vendus, taux de pannes, revenus).
- **Dimension** : l'**axe d'analyse** qui contextualise le fait (Temps, Train, Gare/Région, Client).

> **Le test du « par ».** Dans « Combien de billets ont été vendus par mois, par ligne et par type de client ? » : ce qu'on compte ou somme = le **fait** ; tout ce qui suit « par » = une **dimension**. En pratique : la table de faits est numérique, elle grossit vite et ne contient presque que des clés étrangères + des mesures ; une dimension est descriptive, textuelle et relativement stable.

[[sim:par]]

### ▶ Hiérarchies, granularité, domaine et contexte
- **Hiérarchie** : les membres d'une dimension s'organisent par niveaux de granularité (jour → mois → année ; magasin → ville → région → pays). Une dimension peut avoir plusieurs hiérarchies alternatives.
- **Paramètres** : les attributs qui définissent les niveaux de la hiérarchie. **Attributs faibles** : les attributs purement informationnels rattachés à un paramètre (ex. le libellé d'un produit).
- **Granularité** : le niveau de détail de la table de faits, c'est-à-dire **ce que représente une ligne**. Fine = une vente individuelle ; agrégée = le total par jour et par magasin. Elle fixe la taille de l'entrepôt et la finesse des analyses possibles ⇒ à figer et documenter **avant** de concevoir le modèle.
- **Domaine** : le périmètre métier (ventes, achats, RH, maintenance) — sur quoi on analyse. **Contexte** : la situation d'usage (source, période, granularité) — ex. « ventes quotidiennes par magasin » vs « ventes mensuelles consolidées par région ».
- **Vue** : table virtuelle définie par une requête SQL, qui ne stocke rien et sert à masquer la complexité des jointures. Une **vue matérialisée** stocke physiquement le résultat pour accélérer les requêtes.
- **Métadonnée** : une donnée qui décrit une autre donnée (nom des colonnes, types, clés pour une table SQL ; date, GPS, appareil pour une photo). Sert à l'organisation, la recherche, la sécurité et l'interopérabilité.

[[sim:dagranul]]


### ▶ Les trois schémas
| Schéma | Structure | Bilan |
|---|---|---|
| **Étoile** | 1 table de faits au centre, dimensions **dénormalisées** (aplaties) autour ; les dimensions ne sont pas reliées entre elles | + navigation simple, peu de jointures, bonnes performances, agrégats faciles. − redondance dans les dimensions, alimentation complexe |
| **Flocon** | L'étoile dont on **normalise** les dimensions (on les éclate en sous-tables) ; la table de faits ne change pas | + moins de redondance. − il faut des jointures pour reconstruire la dimension |
| **Constellation** | Plusieurs étoiles fusionnées partageant des dimensions communes : **plusieurs tables de faits** | Une « série d'étoiles » |

> **Normaliser** = découper une table pour éliminer les redondances ; **dénormaliser** = tout regrouper dans une seule table large, au prix de la répétition. À retenir : taille des dimensions en étoile > en flocon, mais l'étoile est privilégiée en BI car plus rapide et plus lisible.

[[sim:schema]]

### ▶ Cube OLAP
Les colonnes catégorielles deviennent les **dimensions** (arêtes du cube), la colonne numérique devient la **mesure** (valeur à l'intersection). Opérations : **rotation** (changer d'axe de lecture) et **sélection** (découper une tranche du cube).

[[sim:cube]]

### ▶ Jointures et cardinalité
- **Jointure** : l'opération qui combine deux tables sur une clé commune — le « pont technique ». Types : interne, externe gauche, externe droite, externe complète.
- **Cardinalité** : la nature du lien — combien de lignes de A correspondent à combien de lignes de B. 1→1 (un employé, un badge) ; 1→∗ (un client, plusieurs commandes) ; ∗→∗ (étudiants et cours).

> **Ne pas confondre** : la jointure **fait le lien**, la cardinalité **décrit sa multiplicité**. Dans un modèle en étoile, la cardinalité normale est **dimension 1→∗ faits** (un produit → plusieurs ventes), avec un filtrage qui descend de la dimension vers les faits. Une relation ∗→∗ dans Power BI est presque toujours le symptôme d'une clé mal choisie ou d'une table de dimension incomplète.

[[sim:dajoin]]


## 7. Power BI (l'essentiel avant le TP)

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Colonne calculée : contexte de ligne, stockée, sert d'axe. Mesure : contexte de filtre, calculée à l'affichage, sert à agréger.
- Un ratio est toujours une mesure : la somme des ratios n'est pas le ratio des sommes.
:::
- Service d'analyse Microsoft dans le cloud : outils de visualisation, applications et connecteurs de données. Trois plateformes : **Desktop** (application de bureau, celle du TP), **Service** (SaaS, en ligne), **Mobile** (iOS/Android).
- **Get Data** : connexion aux sources. **Dataset** : jeu unique construit à partir de plusieurs sources. **Filtres** : sous-ensembles pertinents. **Rapport** : pages de visualisations interactives. **Tableau de bord** : page unique, collection de tuiles, partageable et imprimable.
- **DAX** (*Data Analysis Expressions*) : le langage de formules de Power BI.

**Mesure vs colonne calculée** — annoncé au programme du TP1 mais non détaillé dans les slides ; c'est le point qui coûte le plus cher si on se trompe.

| | Colonne calculée | Mesure |
|---|---|---|
| Quand ? | Au rafraîchissement des données | À l'affichage, dans chaque visuel |
| Stockage | Stockée dans le modèle (occupe de la mémoire) | Rien n'est stocké, recalculée à la volée |
| Contexte | **Contexte de ligne** : évaluée ligne par ligne | **Contexte de filtre** : dépend des filtres, segments et axes du visuel |
| Usage | Créer un **axe** : catégorie, tranche, clé de relation | **Agréger** : somme, moyenne, ratio, KPI |

> **Règle de décision** : le résultat doit-il servir à découper (axe, filtre, légende) ? → colonne calculée. Doit-il être affiché comme valeur agrégée ? → mesure.

> **Piège classique** : un ratio (marge %, taux) écrit en colonne calculée donne un total faux, car la somme des ratios n'est pas le ratio des sommes. Un ratio est **toujours** une mesure.

[[sim:ratio]]

## 8. Corrigé du quiz des slides
| Q | Rép. | Justification en une ligne |
|---|---|---|
| 1 | C | Le DW centralise et structure les données pour l'analyse (pas du brut : c'est le Data Lake ; pas le quotidien : c'est l'OLTP). |
| 2 | B | L'ODS donne la vision immédiate et intégrée des systèmes opérants ; il est volatil, donc pas historique (A). |
| 3 | A | Le Data Mart est spécialisé par domaine métier, avec dimensions et mesures limitées. |
| 4 | B | La restitution s'alimente au Data Warehouse ou aux Data Marts, jamais directement à l'opérationnel. |
| 5 | B | Le DW est alimenté par les systèmes transactionnels via ETL/ELT ; ce sont les Data Marts qui dérivent du DW, pas l'inverse. |
| 6 | C | ETL transforme **avant** chargement, ELT **après**. |
| 7 | D | En ELT, la transformation se fait dans le DW ou le Data Lake. |
| 8 | A | Le Data Lake stocke du brut, structuré ou non. |
| 9 | B | Le décisionnel consolide le transactionnel, il ne le remplace pas : les deux coexistent avec des modèles différents. |

## 9. Corrigé de l'exercice « Faits et dimensions ? »
Tables données : **Ventes**, **Produits**, **Clients**, **Magasins**, **Periode**.
1. **Table de faits : Ventes.** Elle contient les mesures numériques agrégeables (*Quantité*, *Montant*) et presque uniquement des clés étrangères. C'est elle qui enregistre un événement et qui grossit en permanence.
2. **Dimensions : Produits, Clients, Magasins, Periode.** Attributs descriptifs (nom, catégorie, marque, sexe, ville, région, mois, trimestre), stables dans le temps, servant d'axes d'analyse.
3. **Clés primaires** : *ID_Vente* pour les faits ; *ID_Produit*, *ID_Client*, *ID_Magasin*, *ID_Periode* pour les dimensions — qui deviennent clés étrangères dans *Ventes*.
4. **Modèle en étoile** : *Ventes* au centre, les quatre dimensions autour, aucune reliée aux autres. Cardinalités : chaque dimension 1→∗ *Ventes*.
5. **Granularité** : une ligne = une ligne de vente (un produit, un client, un magasin, une date). C'est le niveau le plus fin, donc tous les agrégats restent possibles.

> *Prix_Unitaire* est dans *Produits* : c'est un **attribut de dimension**, pas une mesure — on ne somme pas des prix unitaires. La mesure est *Montant*. Ne pas non plus mettre *Ville* ou *Région* deux fois (dans *Clients* et *Magasins*) sans se demander laquelle sert d'axe : ce sont deux dimensions géographiques différentes.

## 10. Réflexes pour le TD
1. Avant de toucher à l'outil, formuler la question métier : « combien de X, par Y, par Z ». Elle donne directement le fait et les dimensions.
2. Fixer la granularité de la table de faits avant de construire quoi que ce soit.
3. Vérifier chaque relation : sens du filtrage, cardinalité 1→∗, aucune ∗→∗ non voulue.
4. Nettoyer d'abord (doublons, valeurs manquantes, formats de dates et de libellés), modéliser ensuite, visualiser en dernier.
5. Pour tout indicateur : agrégation ou ratio ⇒ **mesure** ; axe de découpage ⇒ **colonne calculée**.
6. Documenter au fil de l'eau : les livrables du projet sont le fichier Power BI et un rapport structuré selon CRISP.

:::metier
**Ton futur métier (modélisation, simulation, UQ en physique du bâtiment et énergie) vit sur exactement cette chaîne.**
- **Le monitoring d'un bâtiment est un problème BI.** Une GTB (gestion technique du bâtiment) produit des milliers de mesures par heure : températures de zones, débits, consommations de chaque compteur. Ce sont des données « de production » au sens du cours : détaillées, réparties sur plusieurs automates, hétérogènes (°C et °F, pas de 1 min et de 15 min), volatiles (l'automate écrase ses anciennes valeurs). Avant de calibrer un modèle thermique, il faut un entrepôt.
- **Le modèle en étoile d'un parc de bâtiments.** Fait : énergie consommée (kWh), température mesurée. Dimensions : Temps (pas de 10 min → heure → jour → saison), Bâtiment → Zone → Capteur, Usage (chauffage, climatisation, éclairage), Météo. Le test du « par » marche tel quel : « kWh de chauffage par mois, par bâtiment et par type d'usage ».
- **La granularité, c'est ta résolution temporelle.** Un modèle dynamique (simulation thermique au pas horaire) exige des faits au moins horaires. Agréger trop tôt au jour détruit l'information dont la calibration a besoin. C'est le réflexe n° 2 du TD, appliqué à la simulation.
- **Le piège du ratio existe aussi en énergie.** L'intensité énergétique (kWh/m²) d'un parc n'est pas la moyenne des intensités des bâtiments : c'est Σ kWh / Σ m². Même piège que la marge %.
- **CRISP-DM recoupe la démarche UQ.** Business Understanding = définir la quantité d'intérêt (QoI) ; Data Preparation = nettoyer les mesures qui serviront à calibrer ; Evaluation = critère métier (ex. erreur sur la consommation annuelle). Le cours d'UQ du Carnet pose le cadre y = M(x, θ) : l'entrepôt est l'endroit où vivent les x et les observations de y.
:::

## Vérification des connaissances

*QCM de fin de cours ajouté par Claude, tiré uniquement de ta fiche. Une ou plusieurs bonnes réponses par question. En dessous de 11 / 15, relis les sections des questions ratées : le bouton « Voir la réponse dans le cours » t'y emmène.*

:::qcm Vérification — Data Analysis CM1/CM2
## Vocabulaire
1. « −10 % d'accidents par rapport à août » est…
a) une donnée
b) une information
c) une métadonnée
d) un fait au sens du modèle en étoile
= b · Une donnée est brute, sans contexte (« 120 accidents en septembre ») ; comparée à août, elle devient contextualisée et porteuse de sens : c'est une information.
2. Quelles affirmations sur OLTP et OLAP sont justes ?
a) L'OLTP sert les transactions du quotidien, avec des données détaillées et récentes
b) L'OLAP s'appuie sur l'entrepôt de données, avec des données historiques et intégrées
c) Les utilisateurs OLAP sont nombreux et concurrents
d) « Volume des ventes par produit et par région au T2 » est une question OLAP
= a,b,d · Les utilisateurs nombreux et concurrents sont ceux de l'OLTP (agents opérationnels) ; l'OLAP sert peu de décideurs, non concurrents.
3. Quel étage de stockage est le seul à être volatil ?
a) Le Data Warehouse
b) L'ODS
c) Le Data Mart
d) Le Data Lake
= b · L'ODS est orienté sujet mais volatil, pour une décision ponctuelle. DW et Data Marts sont non volatils.
4. Combien y a-t-il de Data Warehouses et de Data Marts dans une organisation ?
a) Un DW, plusieurs Data Marts (un par métier)
b) Plusieurs DW, un Data Mart
c) Un DW et un Data Mart
d) Autant de DW que de métiers
= a · Le DW est unique ; les Data Marts sont ciblés chacun sur un métier (Finance, Ventes…), donc plusieurs.
5. La différence entre ETL et ELT porte sur…
a) les sources de données utilisées
b) le moment et le lieu de la transformation
c) le fait de charger ou non les données
d) le type de base cible (SQL ou non)
= b · ETL transforme avant de charger ; ELT charge le brut puis transforme dans le DW ou le Data Lake. C'est la seule différence.
## Analyse et démarche
6. « Pourquoi les ventes ont-elles chuté au T3 ? » relève de l'analyse…
a) descriptive
b) diagnostique
c) prédictive
d) prescriptive
= b · Descriptive : que s'est-il passé ? Diagnostique : pourquoi ? Prédictive : que va-t-il se passer ? Prescriptive : que faire ?
7. Quelles analyses relèvent du Data Analytics (et non de la Data Science) ?
a) Descriptive
b) Diagnostique
c) Prédictive
d) Prescriptive
= a,b · Les deux premières sont du Data Analytics (tournées vers le passé), les deux dernières basculent vers la Data Science.
8. Dans CRISP-DM, quelle phase conditionne la réussite du projet ?
a) Data Preparation
b) Modeling
c) Business Understanding
d) Deployment
= c · Business Understanding fixe les objectifs métier, les critères de succès et le plan : tout en découle. Les phases sont cycliques, on peut revenir en arrière.
9. Dans la chaîne décisionnelle, quelle étape conditionne la qualité de tout le reste, et laquelle est la seule visible des utilisateurs ?
a) La planification ; les analyses
b) L'ETL ; la restitution
c) Le stockage ; l'ETL
d) Les analyses ; le stockage
= b · L'ETL est incontournable et conditionne la qualité ; la restitution (tableaux de bord) est la partie émergée de l'iceberg.
## Entrepôt et modélisation
10. Un billet annulé disparaît de la base opérationnelle mais reste dans l'entrepôt. Quelle caractéristique d'Inmon est en jeu ?
a) Orienté sujet
b) Intégré
c) Non volatil
d) Historisé
= c · Non volatil : ni mise à jour ni suppression. Sinon, impossible de calculer un taux d'annulation.
11. Ramener « H/F » et « Homme/Femme » à un seul format illustre la caractéristique…
a) orienté sujet
b) intégré
c) non volatil
d) historisé
= b · Intégré : les sources sont hétérogènes, il faut normaliser les formats, les unités, les libellés.
12. « Combien de billets vendus par mois, par ligne et par type de client ? » Quelles affirmations sont justes ?
a) Le nombre de billets est le fait
b) Mois, ligne et type de client sont des dimensions
c) Le type de client est une mesure
d) Le mois est une hiérarchie de la table de faits
= a,b · Le test du « par » : ce qu'on compte est le fait ; tout ce qui suit « par » est une dimension.
13. La granularité d'une table de faits, c'est…
a) le nombre de dimensions
b) ce que représente une ligne
c) le niveau de normalisation des dimensions
d) la fréquence de rafraîchissement
= b · Elle fixe la taille de l'entrepôt et la finesse des analyses ; on la fige avant de concevoir le modèle.
14. Quelles affirmations sur les schémas sont justes ?
a) En étoile, les dimensions sont dénormalisées et ne sont pas reliées entre elles
b) Le flocon normalise les dimensions, ce qui demande des jointures pour les reconstruire
c) La constellation contient plusieurs tables de faits
d) Le flocon modifie la table de faits
= a,b,c · Le flocon éclate les dimensions en sous-tables, mais la table de faits ne change pas.
15. Dans Power BI, une marge en % doit être écrite…
a) en colonne calculée, car elle se calcule ligne par ligne
b) en mesure, car la somme des ratios n'est pas le ratio des sommes
c) indifféremment, le total est le même
d) dans la table de dimension Produits
= b · Un ratio est toujours une mesure (contexte de filtre) ; en colonne calculée, le total serait faux.
:::
