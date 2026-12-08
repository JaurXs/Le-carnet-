# QCM complet — Data Analysis CM1/CM2
*Toutes les questions possibles sur la fiche de révision · une ou plusieurs bonnes réponses*
QCM ajouté par Claude, tiré uniquement de ta fiche de cours. Complète le QCM de 15 questions de la fiche.

:::qcm QCM complet — Data Analysis
## Vocabulaire et positionnement
1. « 120 accidents en septembre sur l'axe Marrakech–Agadir » est…
a) une donnée
b) une information
c) une information stratégique
d) une métadonnée
= a · Brute, sans contexte : c'est une donnée. Comparée à août, elle deviendrait une information.
2. Une information stratégique est une information…
a) susceptible de confirmer ou de remettre en cause la stratégie
b) forcément chiffrée
c) dite critique quand son impact est fort
d) stockée uniquement dans l'ODS
= a,c · Information critique = information stratégique à fort impact.
3. Le Data Analytics se distingue de la Data Science parce qu'il…
a) porte sur le passé (tendances, insights)
b) utilise surtout Excel, SQL, Power BI, Tableau
c) construit des modèles prédictifs par machine learning
d) relève de l'analyse descriptive et diagnostique
= a,b,d · Le prédictif et le machine learning relèvent de la Data Science.
4. Selon le cours, quelle part des projets data en entreprise relève de l'analyse/BI ?
a) environ 10 %
b) environ 50 %
c) environ 90 %
d) 100 %
= c · ≈ 90 % analyse/BI, ≈ 10 % IA. Sans donnée propre et structurée, pas d'IA fiable.
5. Les données de production sont inutilisables telles quelles par un décideur parce qu'elles sont…
a) détaillées
b) distribuées
c) hétérogènes
d) volatiles
= a,b,c,d · Les quatre défauts que toute la chaîne BI corrige un par un.
6. « Le 15/01 à 13h12, X a retiré 500 DH » est typique…
a) de l'OLTP
b) de l'OLAP
c) d'un Data Mart
d) d'une analyse prescriptive
= a · Transaction du quotidien, donnée détaillée et récente.
7. Les utilisateurs de l'OLAP sont…
a) des agents opérationnels nombreux
b) des décideurs peu nombreux
c) non concurrents
d) les mêmes que ceux de l'ERP
= b,c · Les agents nombreux et concurrents sont ceux de l'OLTP.
## Pile de stockage
8. L'ordre de la pile, du bas vers le haut, est…
a) Opérationnel → ODS → Data Warehouse → Data Marts → Data Mining
b) Opérationnel → Data Warehouse → ODS → Data Marts → Data Mining
c) ODS → Opérationnel → Data Marts → Data Warehouse → Data Mining
d) Opérationnel → Data Marts → Data Warehouse → ODS → Data Mining
= a · L'ODS est juste au-dessus des systèmes opérationnels ; les Data Marts dérivent du DW.
9. L'ODS sert à…
a) une décision ponctuelle
b) donner une vision immédiate et intégrée des systèmes opérants
c) conserver l'historique sur plusieurs années
d) remplacer le Data Warehouse
= a,b · Il est volatil, donc pas historique.
10. Un Data Mart est…
a) orienté sujet et non volatil
b) ciblé sur un métier (Finance, Ventes…)
c) doté d'un jeu limité de dimensions et de mesures
d) l'unique entrepôt de l'organisation
= a,b,c · L'entrepôt unique, c'est le Data Warehouse.
11. Le Data Lake…
a) stocke des données brutes, structurées ou non
b) est structuré et modélisé pour l'analyse
c) peut être le lieu de la transformation en ELT
d) est synonyme de Data Warehouse
= a,c · C'est le DW qui est structuré et modélisé.
12. Le Data Mining désigne…
a) les outils et méthodes pour dégager des tendances, segmenter, corréler
b) l'extraction des données sources dans l'ETL
c) un type de base de données
d) le sommet de la pile de stockage
= a,d · Ce n'est pas l'étape « Extract » de l'ETL.
13. La restitution (tableaux de bord) s'alimente…
a) directement aux systèmes opérationnels
b) au Data Warehouse ou aux Data Marts
c) à l'ODS uniquement
d) au Data Lake brut
= b · Jamais directement à l'opérationnel.
14. Le décisionnel et le transactionnel…
a) coexistent avec des modèles différents
b) le décisionnel remplace le transactionnel
c) le DW est alimenté par les systèmes transactionnels via ETL/ELT
d) les Data Marts alimentent le DW
= a,c · Ce sont les Data Marts qui dérivent du DW, pas l'inverse.
## Types d'analyse et CRISP-DM
15. « Quelles seront les ventes du mois prochain ? » relève de l'analyse…
a) descriptive
b) diagnostique
c) prédictive
d) prescriptive
= c · Que va-t-il se passer ?
16. Recommander des remises ou envoyer des chauffeurs vers les zones à forte demande, c'est de l'analyse…
a) descriptive
b) diagnostique
c) prédictive
d) prescriptive
= d · Que faire pour que cela arrive ?
17. Les quatre types d'analyse sont classés par ordre croissant de…
a) valeur
b) difficulté
c) volume de données
d) nombre d'utilisateurs
= a,b · Descriptive → diagnostique → prédictive → prescriptive.
18. CRISP-DM signifie…
a) Cross Industry Standard Process for Data Mining
b) Critical Reporting In Standard Data Models
c) un processus à six phases cycliques
d) un processus strictement linéaire
= a,c · On revient en arrière, par exemple après une évaluation ratée.
19. Le nettoyage (doublons, valeurs manquantes) et la feature selection appartiennent à la phase…
a) Data Understanding
b) Data Preparation
c) Modeling
d) Evaluation
= b · Data Understanding = collecter, décrire, explorer, évaluer la qualité.
20. En BI, la phase Modeling consiste surtout à…
a) entraîner un réseau de neurones
b) créer les relations et jointures entre les tables
c) rédiger la documentation
d) choisir les indicateurs métier
= b · En data science, ce serait le choix et l'entraînement des algorithmes.
21. « Anticiper une panne au moins 15 jours avant » est un critère…
a) technique de la phase Evaluation
b) métier de la phase Evaluation
c) de la phase Deployment
d) de Data Understanding
= b · Les critères techniques sont précision, rappel, RMSE, courbes ROC.
22. La documentation (manuel utilisateur, règles de rafraîchissement, définition des indicateurs) relève de…
a) Business Understanding
b) Evaluation
c) Deployment
d) Data Preparation
= c · Mise en production, documentation, suivi et mise à jour.
## Chaîne décisionnelle et Data Warehouse
23. L'ordre de la chaîne décisionnelle est…
a) Planification → ETL → Stockage → Analyses → Restitution
b) ETL → Planification → Stockage → Restitution → Analyses
c) Stockage → ETL → Analyses → Planification → Restitution
d) Planification → Stockage → ETL → Analyses → Restitution
= a · Réponse à connaître dans l'ordre.
24. Qu'un responsable RH voie le salaire de son équipe mais pas celui de son chef relève de…
a) la planification (stratégie de sécurité)
b) l'ETL
c) la restitution (gestion des droits)
d) la granularité
= a,c · La sécurité se conçoit dès la planification et s'applique à la restitution.
25. Les quatre caractéristiques d'Inmon sont…
a) orienté sujet
b) intégré
c) non volatil
d) historisé
= a,b,c,d · Définition d'Inmon (1990).
26. « Le train 101 desservait Casablanca en 2023 » ne se perd pas dans l'entrepôt grâce au caractère…
a) orienté sujet
b) intégré
c) non volatil
d) historisé
= d · Historisé : toutes les versions sont conservées avec leur date.
27. Un entrepôt organisé par Clients, Trains, Ventes plutôt que par application est…
a) orienté sujet
b) intégré
c) non volatil
d) historisé
= a · Organisé par sujet métier, pas par application.
28. Les trois niveaux d'abstraction pour concevoir un DW sont…
a) conceptuel, logique, physique
b) étoile, flocon, constellation
c) ODS, DW, Data Mart
d) donnée, information, connaissance
= a · Conceptuel (faits + dimensions), logique (étoile/flocon/constellation), physique (stockage, ETL).
## Modélisation multidimensionnelle
29. Une table de faits…
a) est numérique et grossit vite
b) contient surtout des clés étrangères et des mesures
c) est descriptive et stable
d) contient des mesures agrégeables
= a,b,d · Descriptive et stable, c'est une dimension.
30. Dans l'exercice Ventes / Produits / Clients / Magasins / Periode, Prix_Unitaire est…
a) une mesure
b) un attribut de dimension
c) une clé étrangère
d) une granularité
= b · On ne somme pas des prix unitaires ; la mesure est Montant.
31. Jour → mois → année est…
a) une hiérarchie de la dimension Temps
b) une granularité
c) un exemple de niveaux de granularité d'une dimension
d) une table de faits
= a,c · Une dimension peut avoir plusieurs hiérarchies alternatives.
32. Le libellé d'un produit, purement informationnel, rattaché à un paramètre, est…
a) un paramètre
b) un attribut faible
c) une mesure
d) une métadonnée
= b · Les paramètres définissent les niveaux de la hiérarchie.
33. Une vue (SQL)…
a) ne stocke rien
b) sert à masquer la complexité des jointures
c) stocke physiquement le résultat quand elle est matérialisée
d) est une table de faits
= a,b,c · La vue matérialisée accélère les requêtes en stockant le résultat.
34. Le nom des colonnes d'une table ou la date et le GPS d'une photo sont…
a) des données
b) des métadonnées
c) des dimensions
d) des faits
= b · Une métadonnée décrit une autre donnée.
35. « Ventes quotidiennes par magasin » vs « ventes mensuelles consolidées par région » illustre…
a) deux domaines différents
b) deux contextes différents
c) deux schémas différents
d) une différence de granularité
= b,d · Le domaine (ventes) est le même ; le contexte change, dont la granularité.
36. Taille des dimensions : étoile vs flocon ?
a) plus grande en étoile
b) plus grande en flocon
c) identique
d) l'étoile est privilégiée en BI car plus rapide et lisible
= a,d · L'étoile dénormalise, donc répète l'information.
37. Normaliser une table, c'est…
a) la découper pour éliminer les redondances
b) tout regrouper dans une table large
c) ce que fait le flocon sur les dimensions
d) ce que fait l'étoile sur les dimensions
= a,c · L'étoile dénormalise.
38. Dans un cube OLAP…
a) les colonnes catégorielles deviennent les dimensions
b) la colonne numérique devient la mesure
c) la rotation change l'axe de lecture
d) la sélection découpe une tranche du cube
= a,b,c,d · Les deux opérations du cours : rotation et sélection.
39. Jointure et cardinalité…
a) la jointure fait le lien entre deux tables
b) la cardinalité décrit la multiplicité du lien
c) en étoile, la cardinalité normale est dimension 1→∗ faits
d) un client et ses commandes est une relation ∗→∗
= a,b,c · Un client → plusieurs commandes : 1→∗.
40. Une relation ∗→∗ dans Power BI est presque toujours le signe…
a) d'une clé mal choisie
b) d'une table de dimension incomplète
c) d'un modèle en étoile correct
d) d'une mesure mal écrite
= a,b · Le filtrage doit descendre de la dimension vers les faits.
41. Étudiants et cours illustrent une cardinalité…
a) 1→1
b) 1→∗
c) ∗→∗
d) aucune
= c · Un employé et son badge : 1→1.
## Power BI
42. Les trois plateformes Power BI sont…
a) Desktop
b) Service (SaaS)
c) Mobile
d) Server Analytics
= a,b,c · Le TP utilise Desktop.
43. Un tableau de bord Power BI est…
a) une page unique de tuiles, partageable et imprimable
b) un ensemble de pages de visualisations interactives
c) un dataset
d) une connexion aux sources
= a · Plusieurs pages interactives, c'est un rapport.
44. DAX est…
a) le langage de formules de Power BI
b) une base de données
c) Data Analysis Expressions
d) un format de fichier
= a,c · Utilisé pour les mesures et colonnes calculées.
45. Une colonne calculée…
a) est évaluée en contexte de ligne
b) est stockée dans le modèle
c) sert à créer un axe (catégorie, tranche, clé)
d) est recalculée à chaque affichage selon les filtres
= a,b,c · Recalculée à l'affichage selon les filtres : c'est une mesure.
46. Une mesure…
a) est évaluée en contexte de filtre
b) ne stocke rien
c) sert à agréger (somme, moyenne, ratio, KPI)
d) est calculée au rafraîchissement des données
= a,b,c · Calculée au rafraîchissement : c'est une colonne calculée.
47. Pour une tranche d'âge client utilisée comme légende, on écrit…
a) une colonne calculée
b) une mesure
c) un Data Mart
d) une vue matérialisée
= a · Elle sert à découper, donc c'est un axe.
48. Les réflexes du TD sont…
a) formuler la question métier « combien de X par Y par Z »
b) fixer la granularité avant de construire
c) visualiser d'abord, nettoyer ensuite
d) structurer le rapport selon CRISP
= a,b,d · Nettoyer d'abord, modéliser ensuite, visualiser en dernier.
:::
