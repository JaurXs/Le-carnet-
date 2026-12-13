# TD 1 : analyse des flux et des temps de production

*Analyse et conception · TD 1 · énoncé de ton TD, méthode et corrigé*

:::box
**Où on va**

[COURS] Trois exercices sur la ligne de remplissage et la fosse : passer d'un tonnage à un **takt**, trouver le **goulot** et la marge de la ligne, puis calculer un **temps de traversée** et l'accumulation d'une journée de pointe.

Légende : [COURS] = ton énoncé ; [AJOUT] = mon corrigé (ton TD n'a pas de corrigé fourni). Chaque nombre a été recalculé deux fois.

**Comment travailler ce TD** : chaque exercice donne ton énoncé, puis le corrigé **replié**. Cherche d'abord avec la fiche « Méthodes des TD » (méthodes M1 à M18 indiquées sous chaque énoncé), puis ouvre le corrigé.
:::

## Exercice 1 : takt time de la campagne

[COURS] L'usine doit livrer 100 000 t de concentré conditionné en fûts aseptiques de 220 kg nets. La campagne dure 90 jours, l'usine tourne 24 h/24. Le TRS global retenu au cours est de 0,85. *(25 min)*

1. Calculer le nombre de fûts à produire.
2. Calculer le temps d'ouverture (h) et le temps utile (h).
3. Calculer le takt time (s/fût) et la cadence demandée (fûts/h) sur chacune des deux bases.
4. Analyse : quelle valeur faut-il comparer à la cadence théorique d'une machine, et laquelle à sa cadence réelle observée ? Pourquoi ?

*Méthodes : M1 bases de temps, M2 takt.*

:::corrige Corrigé (à ouvrir après avoir cherché)
[AJOUT] **Méthode.** Compter les unités (fûts), choisir la base de temps, diviser.

1. Fûts : 100 000 / 0,22 = 454 545,5 → **454 546 fûts** (on arrondit au-dessus : on ne livre pas un demi-fût).
2. Temps d'ouverture : 90 × 24 = **2 160 h**. Temps utile : 0,85 × 2 160 = **1 836 h**.
3. Sur l'ouverture : takt = 2 160 × 3 600 / 454 546 ≈ **17,1 s/fût**, cadence ≈ **210,4 fûts/h**. Sur le temps utile : takt ≈ **14,5 s/fût**, cadence ≈ **247,6 fûts/h**.
4. **Analyse.** Le temps utile est le temps où la machine produit des fûts bons à sa cadence théorique : la cadence demandée sur temps utile (247,6) se compare à la **cadence théorique** de la machine. La cadence réelle observée inclut déjà les arrêts et ralentissements : elle se compare à la demande sur **temps d'ouverture** (210,4). Comparer 247,6 à une cadence réelle compterait les pertes deux fois.

[[sim:actrs]]
:::

## Exercice 2 : goulot de la ligne de remplissage

[COURS] La ligne de remplissage comporte cinq postes en série. *(35 min)*

| Poste | Temps de cycle |
|---|---|
| P1 positionnement du fût et stérilisation de la tête | 10 s/fût |
| P2 remplissage aseptique | 13 s/fût |
| P3 fermeture | 9 s/fût |
| P4 pesage et étiquetage | 8 s/fût |
| P5 palettisation | 40 s par palette de 4 fûts |

Le bureau des méthodes prévoit un TRS de 0,85 pour cette ligne.

1. Ramener chaque poste à un temps par fût et identifier le goulot.
2. Calculer la capacité théorique de la ligne (fûts/h) et la cadence réelle prévue.
3. La ligne tient-elle la demande ? Calculer la marge de capacité.
4. Calculer le TRS minimal que doit tenir la ligne.
5. Analyse : un collègue compare 235 fûts/h à 247 fûts/h et conclut que la ligne est sous-dimensionnée. Que pensez-vous de ce raisonnement ?

*Méthodes : M3 goulot, M4 capacité, marge, TRS minimal.*

:::corrige Corrigé (à ouvrir après avoir cherché)
[AJOUT]
1. P5 ramené au fût : 40/4 = **10 s/fût**. Temps : 10, 13, 9, 8, 10 s. **Goulot : P2 (13 s)**.
2. Capacité théorique = 3 600/13 ≈ **276,9 fûts/h** ; cadence réelle prévue = 0,85 × 276,9 ≈ **235,4 fûts/h**.
3. Demande sur temps d'ouverture : 210,4 fûts/h < 235,4 : la ligne tient. Marge = 235,4 / 210,4 − 1 ≈ **+ 11,9 %**.
4. TRS minimal : 210,4 / 276,9 ≈ **0,76**.
5. **Analyse.** 235 fûts/h est une cadence *réelle* (base ouverture) ; 247 fûts/h est une demande *sur temps utile*. Les comparer mélange deux bases de temps et compte le TRS deux fois. Les bonnes comparaisons : 235 contre 210 (réel contre demande sur ouverture) ou 277 contre 248 (théorique contre demande sur utile). Les deux donnent la même conclusion : la ligne tient, avec ≈ 12 % de marge.
:::

## Exercice 3 : temps de traversée et journée de pointe

[COURS] *(35 min)* **Partie a.** Un chronométrage sur la ligne de remplissage donne les attentes moyennes d'un fût devant chaque poste : 40 s devant P2, 25 s devant P3, 20 s devant P4 et 45 s devant P5 (attente de la palette complète comprise). L'attente devant P1 est négligeable.

1. Calculer le temps opératoire total d'un fût, puis son temps de traversée.
2. Calculer la part de valeur ajoutée. Analyse : où agir en premier pour réduire le temps de traversée ?

**Partie b.** Lors d'une journée de pointe, les camions livrent 714 t/h de tomates entre 6 h et 18 h. L'usine traite 357 t/h en continu, 24 h/24. Le stock en fosse est nul à 6 h. Les tomates sont traitées dans l'ordre d'arrivée.

3. Comparer la quantité livrée et la quantité traitée sur 24 h.
4. Tracer sur 24 h la cadence d'arrivée, la cadence de traitement et le stock en fosse.
5. Calculer le stock maximal et l'heure à laquelle il est atteint.
6. Calculer l'attente maximale d'une tomate et dire quel camion la subit.
7. Analyse : la cadence moyenne des arrivées égale la cadence de traitement. Pourquoi le système pose-t-il quand même un problème ?

*Méthodes : M5 traversée et valeur ajoutée, M6 accumulation, M7 attente maximale FIFO.*

:::corrige Corrigé (à ouvrir après avoir cherché)
[AJOUT] **Partie a.** Hypothèse : un fût subit l'opération de palettisation complète (40 s), puisqu'il est sur la palette pendant toute l'opération.

1. Temps opératoire : 10 + 13 + 9 + 8 + 40 = **80 s**. Traversée : 80 + 40 + 25 + 20 + 45 = **210 s**.
2. Part de valeur ajoutée : 80 / 210 ≈ **38 %** (si l'on compte 10 s par fût à P5 : 50 / 180 ≈ 28 %). **Où agir ?** Sur les attentes, qui font plus de 60 % de la traversée : d'abord devant P5 (45 s, l'attente de la palette complète, qu'une palettisation au fil de l'eau ou une palette plus petite réduirait), puis devant P2, normale puisque P2 est le goulot (on n'y gagne qu'en augmentant sa capacité). Accélérer P1, P3 ou P4 ne sert à rien.

[AJOUT]
3. Livré : 714 × 12 = **8 568 t** ; traité : 357 × 24 = **8 568 t**. Égal.
4. Arrivée : 714 t/h de 6 h à 18 h, 0 ensuite ; traitement : 357 t/h constant ; stock : monte de 357 t/h de 6 h à 18 h, puis descend de 357 t/h jusqu'à 6 h (triangle).
5. Stock maximal : (714 − 357) × 12 = **4 284 t, à 18 h**.
6. Attente maximale : la tonne livrée juste avant 18 h trouve 4 284 t devant elle ; en FIFO à 357 t/h, elle attend 4 284 / 357 = **12 h**. C'est le **dernier camion** de la journée.
7. **Analyse.** La moyenne est égale, mais pas le **calendrier** : tout arrive en 12 h et sort en 24 h. L'écart de rythme devient un stock (étape 4), et la tomate, périssable, attend jusqu'à 12 h.

[[sim:acfosse]]
:::

## Synthèse

[COURS] *(15 min)* Pourquoi la marge apparente de la ligne de remplissage est-elle fragile ? Le vrai goulot de l'usine est-il le remplissage, l'évaporation ou la réception ?

:::corrige Corrigé (à ouvrir après avoir cherché)
[AJOUT] **Pourquoi la marge est fragile.** Les 12 % reposent sur un TRS *hypothétique* de 0,85 alors que le TRS minimal est 0,76 : 9 points d'écart seulement. Le TD 3 mesure un TRS réel de 0,748 sur ce poste : la marge a disparu. **Quel est le vrai goulot de l'usine ?** Le remplissage est le goulot *de la ligne de remplissage* ; mais l'usine dépend aussi de l'évaporation (acheté en eau, sensible au Brix, poste le plus cher, qui ne s'arrête pas) et de la réception (qui doit absorber des pointes à 714 t/h et dont un laboratoire sous-dimensionné bride toute l'usine). Le vrai goulot est l'étape dont la capacité, rapportée à **la même unité de flux et à la même base de temps**, est la plus faible par rapport au besoin : il faut le vérifier poste par poste, pas le supposer.
:::

:::box
**À retenir**

- Toujours dire sur quelle base de temps est un débit : ouverture (réel) ou utile (théorique).
- Le goulot se trouve en ramenant chaque poste à la même unité (s/fût).
- Totaux égaux ≠ pas de stock ; attente maximale en FIFO = stock devant / débit de sortie.
:::
