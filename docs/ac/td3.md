# TD 3 : débits, capacités et TRS

*Analyse et conception · TD 3 · énoncé de ton TD, méthode et corrigé*

:::box
**Où on va**

[COURS] Rappel du TD :

\[ TRS = A \times P \times Q = \frac{T_F}{T_R} \times \frac{n\,t_c}{T_F} \times \frac{n_{bons}}{n} = \frac{n_{bons}\,t_c}{T_R}, \qquad N = \frac{D_{requis}}{C_{nom} \times TRS}. \]

\(T_R\) temps requis, \(T_F\) temps de fonctionnement, \(t_c\) temps de cycle théorique, \(D_{requis}\) débit requis **sur le temps requis**, \(C_{nom}\) capacité nominale d'une machine.

Légende : [COURS] = ton énoncé ; [AJOUT] = mon corrigé (pas de corrigé fourni), chaque nombre recalculé.
:::

## Exercice 1 : TRS du poste de remplissage

[COURS] Poste de 8 h ; \(t_c\) = 13 s/fût ; nominal constructeur 265 fûts/h. Ouverture 480 min, pause planifiée 30 min, panne de la tête 22 min, changement de lot et NEP 18,4 min, attente de concentré 10 min ; 1 588 fûts remplis, 1 553 conformes.

[AJOUT]
1. \(T_R\) = 480 − 30 = **450 min** (la pause planifiée sort du temps requis). \(T_F\) = 450 − 22 − 18,4 − 10 = **399,6 min** (tous les arrêts non planifiés ou induits, y compris le manque de concentré venu de l'amont).
2. \(A\) = 399,6/450 = **0,888**. \(P\) = 1 588 × 13 s = 20 644 s = 344,07 min, / 399,6 = **0,861**. \(Q\) = 1 553/1 588 = **0,978**. **TRS = 0,888 × 0,861 × 0,978 ≈ 0,748**.
3. Méthode directe : 1 553 × 13 / 60 = 336,5 min de temps utile, / 450 = **0,748**. ✓
4. Débits : théorique 3 600/13 ≈ **276,9 fûts/h** ; nominal **265 fûts/h** (le constructeur garantit déjà ≈ 96 % du théorique) ; réel 1 553 / 7,5 h ≈ **207 fûts/h** sur le temps requis (≈ 194 fûts/h sur les 8 h d'ouverture). Le réel vaut TRS × théorique : 0,748 × 276,9 ≈ 207.
5. **Analyse.** 0,748 < 0,76 (TRS minimal du TD 1) : **la ligne ne tient plus la demande**. Pertes en minutes : disponibilité 50,4 min, performance 399,6 − 344,1 = **55,5 min** (micro-arrêts, ralentissements), qualité 35 × 13 s = 7,6 min. Levier prioritaire : la **performance** (P = 0,861) ; la porter à 0,95 donne TRS ≈ 0,825. Ensuite la panne (22 min) : la supprimer donne 0,789. Supprimer l'attente de concentré (10 min) donne 0,766 : un problème d'**interface** avec l'évaporateur, pas de la remplisseuse.

[[sim:actrs]]

## Exercice 2 : nombre de machines par étape

[COURS] 655 000 t de tomates en 2 160 h d'ouverture ; sur 1 840 h utiles : 357 t/h de tomates, 336 t/h de jus, 280 t/h d'eau, 247 fûts/h.

[AJOUT]
1. Les débits du cours sont déjà **sur temps utile** : les pertes de temps sont déjà retirées. Les diviser par \(C_{nom} \times TRS\) retire les pertes une seconde fois. La formule demande un débit sur le **temps requis** (ici l'ouverture, la campagne tournant 24 h/24).
2. Débits sur ouverture (tonnage / 2 160, ou débit utile × 1 840/2 160) : tomates **303,2 t/h**, jus **286,2 t/h**, eau **238,5 t/h**, fûts **210,4 fûts/h**.
3. Nombre de machines et taux d'utilisation \(u = (D/(C_{nom}\,TRS))/N\) :

| Étape | \(C_{nom} \times TRS\) | \(D/(C_{nom} TRS)\) | N | u |
|---|---|---|---|---|
| lavage | 120 × 0,90 = 108 | 2,81 | 3 | 0,94 |
| broyage | 100 × 0,88 = 88 | 3,45 | 4 | 0,86 |
| raffinage | 90 × 0,90 = 81 | 3,53 | 4 | 0,88 |
| évaporation | 80 × 0,85 = 68 | 3,51 | 4 | 0,88 |
| remplissage | 277 × 0,85 = 235,5 | 0,89 | 1 | 0,89 |

Total **16 machines**.

4. Avec les débits utiles (erreur) : 4 + 5 + 5 + 5 + 2 = **21 machines**, + 31 % : c'est l'erreur du calcul naïf du chapitre 1, en plus petit.
5. Avec le TRS mesuré 0,748 : 210,4 / (277 × 0,748) ≈ **1,02 → 2 remplisseuses**. Une seule ne suffit plus : la décision bascule sur 2 points de TRS.
6. Pour 3 broyeurs : \(C_{nom} \ge 303{,}2/(3 \times 0{,}88) \approx\) **114,9 t/h** (≈ 115 t/h).

## Exercice 3 : marges et disponibilité en série

[COURS] **Partie a.** 6 étapes ; chaque responsable prend 10 % de marge sur ce que lui annonce l'étape aval.

[AJOUT]
1. La dernière étape dimensionne à 1,1 × besoin, l'avant-dernière à 1,1² × besoin… la première à **1,1⁶ ≈ 1,77** : **+ 77 %** de surdimensionnement.
2. Placer **une seule marge, explicite et globale**, décidée au niveau du système, sur le besoin réel communiqué à toutes les étapes ; et la mettre là où elle sert (goulot, poste dont la panne coûte cher) ou là où elle coûte le moins (réception), pas partout par empilement.

[COURS] **Partie b.** Cinq équipements en série sans stock : 0,98, 0,97, 0,95, 0,96, 0,97.

[AJOUT]
3. En série, la chaîne marche si tous marchent (pannes indépendantes) : \(A = \prod A_i\) = **0,841**.
4. Deux échangeurs en parallèle, un seul suffit : \(A_{éch} = 1 - (1 - 0{,}95)^2 = 0{,}9975\) ; chaîne **0,883** (+ 4,2 points).
5. **Redondance ou cuve tampon ?** La redondance supprime l'effet des pannes de l'équipement doublé, quelle que soit leur durée, mais coûte un équipement. Une cuve tampon découple amont et aval **tant que l'arrêt est plus court que l'autonomie du tampon** ; elle est efficace contre des arrêts courts et fréquents, inutile contre une panne longue. Ici, la qualité borne les tampons (30 min pour le jus, cours étape 4) : pour un équipement dont les pannes durent plusieurs heures, la redondance s'impose ; pour des micro-arrêts, le tampon suffit.

[[sim:acdispo]]

## Synthèse

[AJOUT] **Une capacité n'a de sens qu'avec sa base de temps et son TRS.** « 277 fûts/h » (théorique), « 265 » (nominal) et « 207 » (réel) décrivent la même machine. Un débit requis sur temps utile se compare à une capacité théorique ; sur temps requis, à une capacité réelle \(C_{nom} \times TRS\). Mélanger les bases compte les pertes deux fois (21 machines au lieu de 16) ou les oublie.

:::box
**À retenir**

- \(T_R\) = ouverture − arrêts planifiés ; \(T_F\) = \(T_R\) − tous les autres arrêts ; TRS = \(n_{bons} t_c / T_R\).
- N = \(D_{requis}\) (sur \(T_R\)) / (\(C_{nom}\) × TRS), arrondi au-dessus.
- Les marges empilées se multiplient : 1,1⁶ ≈ 1,77.
- Série : \(\prod A_i\). Parallèle (un seul suffit) : \(1 - \prod(1 - A_i)\).
:::
