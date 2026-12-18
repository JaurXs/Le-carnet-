# Exo guidé · Faire tourner Monte Carlo sur la poutre du cours

*Quantification des incertitudes · atelier de 20 min, + 10 min pour l'étape 7 sur la distribution (+ 10 min d'installation la première fois) · dans VS Code · ajout de Claude, construit sur l'exemple de ta partie 9 (fiches 23 et 24)*

:::box
**Où on va**

Ton cours propage l'incertitude de la poutre avec **Taylor** : \(\mu_F \approx 18{,}75\) MPa et \(\sigma_F \approx 3{,}87\) MPa (fiche 24). Ici tu fais **toi-même** tourner **Monte Carlo** sur le même problème, en Python, sur ton PC dans **VS Code**. Le Carnet te donne le code et l'explique ligne par ligne.

À la fin, tu sauras :
1. tirer des nombres au hasard selon une loi normale ;
2. calculer la sortie du modèle pour chaque tirage ;
3. en tirer moyenne, écart-type et une **probabilité de dépassement**, ce que Taylor ne donne pas de façon fiable ;
4. voir l'erreur décroître en \(1/\sqrt N\) ;
5. faire apparaître la **distribution** de F et la lire (densité, queue, fonction de répartition).

**Mode d'emploi** : si Python n'est pas encore installé, fais d'abord l'étape 0 (10 min, une seule fois). Ensuite, pour chaque étape : copie le code dans VS Code, lance-le, regarde le résultat, puis lis l'explication ligne par ligne en dessous. Change ensuite un nombre et relance : c'est comme ça qu'on comprend.
:::

## Étape 0 · Installer Python et VS Code (une seule fois, 10 min)

[AJOUT] Sur ton PC Windows :

1. **Python** : va sur python.org, rubrique *Downloads*, télécharge la dernière version 3 pour Windows et lance l'installeur. **Coche la case « Add python.exe to PATH »** en bas de la première fenêtre (sinon le terminal ne trouvera pas Python), puis *Install Now*.
2. **VS Code** : s'il n'est pas déjà installé, code.visualstudio.com.
3. **L'extension Python** : dans VS Code, clique l'icône des carrés à gauche (*Extensions*, Ctrl+Maj+X), cherche **Python** (éditeur : Microsoft) et clique *Install*.
4. **Un dossier de travail** : *Fichier → Ouvrir le dossier…*, crée un dossier `monte-carlo` (par exemple dans Documents) et ouvre-le. Si VS Code demande si tu fais confiance aux auteurs, réponds oui : c'est ton dossier.
5. **Le fichier** : *Fichier → Nouveau fichier*, nomme-le `etape.py` (l'extension `.py` dit à VS Code que c'est du Python).
6. **numpy et matplotlib** (seulement pour l'étape 6) : ouvre le terminal (*Terminal → Nouveau terminal*, il s'ouvre en bas) et tape :

```
py -m pip install numpy matplotlib
```

`py` lance Python, `-m pip` lance son installeur de bibliothèques, `install numpy matplotlib` installe les deux. Attends le message *Successfully installed*.

**Lancer un programme** : avec `etape.py` ouvert, clique le triangle ▶ en haut à droite de l'éditeur (*Run Python File*). Le résultat s'affiche dans le terminal en bas. Autre façon : taper `py etape.py` dans le terminal.

**Test** : écris `print("Bonjour")` dans `etape.py`, enregistre (Ctrl+S) et lance. Si « Bonjour » s'affiche, tout marche.

:::corrige Si ça ne marche pas
- « py n'est pas reconnu » ou « python n'est pas reconnu » : Python n'est pas dans le PATH. Relance l'installeur de Python, choisis *Modify*, coche *Add Python to environment variables*, puis ferme et rouvre VS Code.
- Le ▶ n'apparaît pas : l'extension Python n'est pas installée, ou le fichier ne finit pas par `.py`.
- En bas à droite, VS Code affiche *Select Interpreter* : clique dessus et choisis le Python que tu viens d'installer.
- *IndentationError* : les lignes d'un même bloc doivent commencer par le même nombre d'espaces (4). VS Code met 4 espaces quand tu appuies sur Tab.
- *NameError* : un nom est utilisé avant d'être défini, ou mal orthographié (Python distingue majuscules et minuscules).
:::

## Le problème (1 min)

[COURS] Une poutre en flexion. La contrainte à la distance \(y\) de la fibre neutre vaut
\[ F = \frac{M\,y}{I} \]
avec \(M\) le moment de flexion et \(I\) le moment quadratique. Les données de la fiche 24 :

| Grandeur | Moyenne | Écart-type | COV |
|---|---|---|---|
| \(M\) (moment, N·m) | 10 000 | 2 000 | 20 % |
| \(I\) (moment quadratique, m⁴) | 8 × 10⁻⁵ | 0,4 × 10⁻⁵ | 5 % |
| \(y\) (distance, m) | 0,15 | fixe | 0 |

[AJOUT] Monte Carlo en une phrase : **on joue la poutre des milliers de fois**. À chaque partie on tire un \(M\) et un \(I\) au hasard selon leur loi, on calcule \(F\), et on garde le résultat. La liste des \(F\) obtenus **est** (approximativement) la loi de \(F\) : on n'a plus qu'à la décrire. Comme dans le cours, on prend \(M\) et \(I\) **normales** et **indépendantes**.

## Étape 1 · Tirer un nombre au hasard (3 min)

**Fichier `etape.py` · Étape 1 · cinq tirages de M** (copie tout le cadre dans VS Code à la place de l'ancien contenu, enregistre avec Ctrl+S, puis ▶)

```
import random

mu_M = 10000      # moyenne du moment M, en N·m
sigma_M = 2000    # écart-type de M, en N·m

for k in range(5):
    M = random.gauss(mu_M, sigma_M)
    print("Tirage", k + 1, ": M =", round(M), "N·m")
```

**Ligne par ligne**

| Ligne | Ce qu'elle fait |
|---|---|
| `import random` | Charge le module `random` de Python, qui sait tirer des nombres au hasard. Sans cette ligne, `random.gauss` n'existe pas. |
| `mu_M = 10000` | Crée une **variable** nommée `mu_M` et y range 10 000. Le `#` commence un commentaire : Python ignore la fin de la ligne. |
| `sigma_M = 2000` | Même chose pour l'écart-type. |
| `for k in range(5):` | Une **boucle** : le bloc en dessous est répété 5 fois, avec `k` = 0, 1, 2, 3, 4. Les deux-points `:` sont obligatoires. |
| `M = random.gauss(mu_M, sigma_M)` | Tire un nombre selon une **loi normale** de moyenne `mu_M` et d'écart-type `sigma_M`. Cette ligne est décalée de 4 espaces : c'est ce décalage (l'**indentation**) qui dit à Python qu'elle fait partie de la boucle. |
| `print(...)` | Affiche du texte et des nombres, séparés par des virgules. `round(M)` arrondit à l'entier. |

**À toi** : relance plusieurs fois. Les valeurs changent à chaque fois, mais restent le plus souvent entre 6 000 et 14 000 (moyenne ± 2 écarts-types, environ 95 % des tirages pour une normale).

## Étape 2 · Une poutre tirée au hasard (3 min)

**Fichier `etape.py` · Étape 2 · une seule « partie »** (copie tout le cadre dans VS Code à la place de l'ancien contenu, enregistre avec Ctrl+S, puis ▶)

```
import random

y = 0.15                         # distance à la fibre neutre, en m
mu_M, sigma_M = 10000, 2000      # moment M (N·m)
mu_I, sigma_I = 8e-5, 0.05 * 8e-5   # moment quadratique I (m⁴), COV 5 %

M = random.gauss(mu_M, sigma_M)  # on tire M
I = random.gauss(mu_I, sigma_I)  # on tire I, indépendamment de M
F = M * y / I / 1e6              # la contrainte, convertie en MPa

print("M =", round(M), "N·m")
print("I =", I, "m⁴")
print("F =", round(F, 2), "MPa")
```

**Ligne par ligne**

| Ligne | Ce qu'elle fait |
|---|---|
| `mu_M, sigma_M = 10000, 2000` | Range deux valeurs d'un coup : `mu_M` reçoit 10000, `sigma_M` reçoit 2000. |
| `8e-5` | Écriture scientifique : 8 × 10⁻⁵. `0.05 * 8e-5` = 5 % de la moyenne, soit l'écart-type de \(I\). En Python, la virgule décimale s'écrit avec un **point**. |
| `M = ...` et `I = ...` | Deux tirages **séparés** : c'est ce qui rend \(M\) et \(I\) indépendants. |
| `F = M * y / I / 1e6` | Le modèle du cours \(F = My/I\), en pascals, puis divisé par 10⁶ pour l'avoir en **MPa**. |
| `round(F, 2)` | Arrondit à 2 chiffres après la virgule. |

C'est **une** partie du jeu : une poutre possible parmi d'autres. Monte Carlo, c'est répéter cette étape un grand nombre de fois.

## Étape 3 · Répéter N fois et faire les statistiques (5 min)

**Fichier `etape.py` · Étape 3 · Monte Carlo complet** (copie tout le cadre dans VS Code à la place de l'ancien contenu, enregistre avec Ctrl+S, puis ▶)

```
import random
import math

y = 0.15
mu_M, sigma_M = 10000, 2000
mu_I, sigma_I = 8e-5, 0.05 * 8e-5

N = 100000            # nombre de tirages
F_liste = []          # une liste vide qui va recevoir les N contraintes

for k in range(N):
    M = random.gauss(mu_M, sigma_M)
    I = random.gauss(mu_I, sigma_I)
    F = M * y / I / 1e6
    F_liste.append(F)     # on ajoute ce F à la fin de la liste

moyenne = sum(F_liste) / N
variance = sum((F - moyenne) ** 2 for F in F_liste) / (N - 1)
ecart_type = math.sqrt(variance)

print("Nombre de tirages :", N)
print("Moyenne de F      :", round(moyenne, 2), "MPa   (Taylor : 18,75)")
print("Écart-type de F   :", round(ecart_type, 2), "MPa   (Taylor : 3,87)")
```

**Ligne par ligne**

| Ligne | Ce qu'elle fait |
|---|---|
| `import math` | Charge les fonctions mathématiques ; on s'en sert pour `math.sqrt` (racine carrée). |
| `F_liste = []` | Crée une **liste** vide, comme une colonne de tableur encore vide. |
| `for k in range(N):` | Répète N = 100 000 fois les 4 lignes indentées : c'est l'étape 2, en boucle. |
| `F_liste.append(F)` | Ajoute le \(F\) de cette partie au bas de la colonne. À la fin, la liste contient 100 000 valeurs. |
| `sum(F_liste) / N` | La moyenne empirique : somme des valeurs divisée par leur nombre. C'est l'estimation Monte Carlo de \(\mu_F\). |
| `(F - moyenne) ** 2 for F in F_liste` | Pour chaque \(F\) de la liste, l'écart à la moyenne **au carré** (`**` = puissance). `sum(...)` les additionne. |
| `/ (N - 1)` | Variance empirique (on divise par N − 1, la convention pour un échantillon ; avec N = 100 000, cela ne change rien de visible). |
| `math.sqrt(variance)` | L'écart-type est la racine de la variance. |

**Ce que tu dois trouver** : environ **18,8 MPa** et **3,9 MPa**, à quelques centièmes près (ce sont des tirages au hasard). C'est ce que dit ton cours : Monte Carlo avec un million de tirages donne 18,79 et 3,87, très proche de Taylor parce que le modèle est presque linéaire sur la plage des entrées.

[AJOUT] Pourquoi la moyenne Monte Carlo est un peu **au-dessus** de 18,75 : \(F\) contient \(1/I\), et \(1/I\) est une fonction **convexe**. En moyenne, \(1/I\) dépasse \(1/\mu_I\) d'environ \(\mathrm{COV}_I^2 = 0{,}25\,\%\), soit \(18{,}75 \times 1{,}0025 \approx 18{,}80\). Taylor à l'ordre 1 ne voit pas cette courbure (fiche 24, partie 4).

:::box
**À retenir**

- Monte Carlo = tirer les entrées selon leur loi → calculer la sortie → faire des statistiques sur la liste des sorties.
- Le modèle (ici une ligne : `F = M * y / I`) peut être remplacé par n'importe quel calcul, même un code de simulation entier : la boucle ne change pas. C'est pour cela que la méthode est **robuste**.
:::

## Étape 4 · Ce que Taylor ne donne pas : la probabilité de dépasser un seuil (4 min)

:::box
**Où on va** · *transition ajoutée par Claude*

Un ingénieur ne veut pas seulement la moyenne : il veut savoir **combien de poutres risquent de dépasser** une contrainte admissible. C'est une question sur la **queue** de la loi, et la fiche 24 prévient que Taylor ne dit rien de fiable sur les queues.
:::

**Fichier `etape.py` · Étape 4 · probabilité de dépassement et histogramme** (copie tout le cadre dans VS Code à la place de l'ancien contenu, enregistre avec Ctrl+S, puis ▶)

```
import random
import math

y = 0.15
mu_M, sigma_M = 10000, 2000
mu_I, sigma_I = 8e-5, 0.05 * 8e-5
N = 100000

F_liste = []
for k in range(N):
    M = random.gauss(mu_M, sigma_M)
    I = random.gauss(mu_I, sigma_I)
    F_liste.append(M * y / I / 1e6)

seuil = 30            # contrainte à ne pas dépasser, en MPa
n_depasse = 0
for F in F_liste:
    if F > seuil:
        n_depasse = n_depasse + 1
p_mc = n_depasse / N

# Ce que dirait Taylor si on supposait F normale de moyenne 18,75 et d'écart-type 3,87
z = (seuil - 18.75) / 3.87
p_taylor = 0.5 * (1 - math.erf(z / math.sqrt(2)))

print("P(F >", seuil, "MPa) par Monte Carlo :", round(100 * p_mc, 3), "%")
print("P(F >", seuil, "MPa) par Taylor + loi normale :", round(100 * p_taylor, 3), "%")
print()

# Histogramme en texte : on range les F dans des cases de 2 MPa
bas, haut, nb_cases = 5, 35, 15
largeur = (haut - bas) / nb_cases
comptes = [0] * nb_cases
for F in F_liste:
    j = int((F - bas) / largeur)
    if 0 <= j < nb_cases:
        comptes[j] = comptes[j] + 1
for j in range(nb_cases):
    debut = bas + j * largeur
    barre = "#" * round(50 * comptes[j] / max(comptes))
    print(str(round(debut)).rjust(3), "à", str(round(debut + largeur)).rjust(3), "MPa :", barre)
```

**Ligne par ligne (les nouveautés)**

| Ligne | Ce qu'elle fait |
|---|---|
| `F_liste.append(M * y / I / 1e6)` | Même boucle qu'à l'étape 3, écrite plus court : on calcule et on range en une ligne. |
| `for F in F_liste:` | Parcourt la liste : `F` prend tour à tour chacune des 100 000 valeurs. |
| `if F > seuil:` | Un **test** : le bloc en dessous ne s'exécute que si la condition est vraie. |
| `n_depasse = n_depasse + 1` | On compte une poutre de plus au-dessus du seuil. |
| `p_mc = n_depasse / N` | La probabilité estimée = **proportion** des parties où le seuil est dépassé. |
| `math.erf(...)` | La fonction d'erreur ; `0.5 * (1 - erf(z/√2))` donne \(P(Z > z)\) pour une normale centrée réduite. C'est le calcul « à la main » qu'on ferait avec la table de la loi normale. |
| `comptes = [0] * nb_cases` | Une liste de 15 zéros : un compteur par case de l'histogramme. |
| `j = int((F - bas) / largeur)` | Numéro de la case où tombe F (`int` coupe la partie décimale). |
| `"#" * round(...)` | Répète le caractère `#` : la longueur de la barre est proportionnelle au nombre de F dans la case. |
| `.rjust(3)` | Aligne le nombre à droite sur 3 caractères, pour que les barres commencent au même endroit. |

**Ce que tu dois trouver** : Monte Carlo donne environ **0,27 %** (entre 0,24 et 0,30 % selon les tirages : avec 100 000 tirages, seules ≈ 270 poutres dépassent, donc le chiffre bouge un peu à chaque lancement), Taylor + loi normale **0,18 %**. Taylor **sous-estime** le risque d'environ un tiers, alors qu'il donnait presque la bonne moyenne et le bon écart-type. La cause : la loi réelle de \(F\) a une queue droite plus lourde (toujours le \(1/I\)), et l'histogramme le montre à peine à l'œil. C'est exactement le message de ta fiche 24 : Taylor donne les **moments**, pas les **queues**.

**À toi** : remplace `seuil = 30` par `25`, relance, et compare les deux pourcentages. Plus le seuil est loin dans la queue, plus l'écart relatif grandit.

## Étape 5 · Combien de tirages faut-il ? (4 min)

:::box
**Où on va** · *explication réécrite par Claude*

À l'étape 3, tu as trouvé une moyenne d'environ 18,8 MPa. Relance le programme : tu n'obtiens **pas exactement** le même chiffre (18,79, puis 18,81…), parce que les tirages sont au hasard. La question de l'étape 5 est simple : **de combien ma moyenne Monte Carlo peut-elle se tromper, et combien de tirages faut-il pour qu'elle soit précise ?**
:::

### L'idée, avant le code

[AJOUT] Pense à un **sondage**. Si tu demandes à 100 personnes, le résultat peut être à quelques points de la vérité ; avec 10 000 personnes, il est beaucoup plus proche. Monte Carlo, c'est un sondage de poutres : chaque tirage est « une poutre interrogée », et la moyenne des N valeurs de F est le résultat du sondage.

Deux choses à ne pas mélanger :

| | Ce que c'est | Pour la poutre |
|---|---|---|
| \(\sigma_F\) (étape 3) | combien **les poutres** diffèrent entre elles | ≈ 3,88 MPa, quel que soit N |
| \(\sigma_F/\sqrt N\) (étape 5) | combien **ta moyenne calculée** peut se tromper | diminue quand N augmente |

**Pourquoi \(\sqrt N\) ?** En faisant la moyenne de N tirages, les tirages trop hauts et trop bas se **compensent en partie**. La compensation n'est pas parfaite : l'erreur ne diminue pas comme \(1/N\) mais seulement comme \(1/\sqrt N\) (la variance de la moyenne de N valeurs indépendantes vaut \(\sigma^2/N\), donc son écart-type \(\sigma/\sqrt N\)). Conséquence pratique : **pour 10 fois plus de précision, il faut 100 fois plus de tirages**.

Manipule d'abord : chaque point est une étude Monte Carlo complète avec N tirages.

[[sim:uqmcerr]]

### Ce que fait le programme, en une phrase

Il refait **tout le Monte Carlo de l'étape 3 quatre fois**, avec N = 100, puis 1 000, puis 10 000, puis 100 000 tirages, et pour chaque N il affiche la moyenne trouvée, l'écart à la vraie moyenne (18,80 MPa), et l'écart **prévu** par la formule \(\sigma_F/\sqrt N\).

**Fichier `etape.py` · Étape 5 · l'erreur décroît en 1/√N** (copie tout le cadre dans VS Code à la place de l'ancien contenu, enregistre avec Ctrl+S, puis ▶)

```
import random
import math

y = 0.15
mu_M, sigma_M = 10000, 2000
mu_I, sigma_I = 8e-5, 0.05 * 8e-5
reference = 18.80     # la « vraie » moyenne (calculée une fois avec 10 millions de tirages)

def moyenne_monte_carlo(N):
    total = 0
    for k in range(N):
        M = random.gauss(mu_M, sigma_M)
        I = random.gauss(mu_I, sigma_I)
        total = total + M * y / I / 1e6
    return total / N

for N in [100, 1000, 10000, 100000]:
    m = moyenne_monte_carlo(N)
    erreur = abs(m - reference)
    prevu = 3.88 / math.sqrt(N)
    print("N =", str(N).rjust(6), "  moyenne =", round(m, 3), "  erreur =", round(erreur, 3), "  ordre de grandeur prévu σ/√N =", round(prevu, 3))
```

**Ligne par ligne (les nouveautés)**

| Ligne | Ce qu'elle fait |
|---|---|
| `reference = 18.80` | La « vraie » moyenne de F, calculée une fois pour toutes avec 10 millions de tirages. Elle sert de juge pour mesurer l'erreur. |
| `def moyenne_monte_carlo(N):` | Définit une **fonction** : une recette réutilisable. On lui donne N, elle fait tout le Monte Carlo de l'étape 3 avec N tirages et renvoie la moyenne. Le bloc décalé (indenté) en dessous est la recette. |
| `total = 0` puis `total = total + M * y / I / 1e6` | On additionne les F au fur et à mesure, comme une calculatrice qui garde un sous-total. On n'a pas besoin de la liste complète pour une moyenne. |
| `return total / N` | La fonction rend son résultat : la somme divisée par N, donc la moyenne. |
| `for N in [100, 1000, 10000, 100000]:` | Répète le bloc en dessous pour chacune des quatre valeurs de N. |
| `m = moyenne_monte_carlo(N)` | Lance la recette avec ce N : m est la moyenne trouvée. |
| `erreur = abs(m - reference)` | L'écart réel à la vraie moyenne (`abs` = valeur absolue, pour ne pas avoir de signe). |
| `prevu = 3.88 / math.sqrt(N)` | L'écart **typique** annoncé par la théorie : \(\sigma_F/\sqrt N\) avec \(\sigma_F \approx 3{,}88\) MPa. |
| `str(N).rjust(6)` | Écrit N sur 6 caractères alignés à droite, pour que les colonnes soient alignées. Pure mise en page. |

### Ce que tu dois voir, et comment le lire

Un exemple réel (tes chiffres seront différents, c'est du hasard) :

```
N =    100   moyenne = 18.811   erreur = 0.011   ordre de grandeur prévu σ/√N = 0.388
N =   1000   moyenne = 18.723   erreur = 0.077   ordre de grandeur prévu σ/√N = 0.123
N =  10000   moyenne = 18.769   erreur = 0.031   ordre de grandeur prévu σ/√N = 0.039
N = 100000   moyenne = 18.794   erreur = 0.006   ordre de grandeur prévu σ/√N = 0.012
```

- **La dernière colonne** (prévu) est divisée par environ 3,16 (= √10) à chaque ligne, puisque N est multiplié par 10 : de 0,39 à 0,012 MPa.
- **La colonne erreur** suit la même tendance, mais **pas ligne par ligne** : ici, avec 100 tirages, on est tombé par chance très près (0,011). C'est normal, un sondage peut tomber juste par chance. La formule donne l'erreur **typique**, pas l'erreur de chaque essai.
- Pour voir la tendance, **relance 3 ou 4 fois** : à N = 100 l'erreur saute entre 0 et 0,8 environ ; à N = 100 000 elle reste presque toujours sous 0,03.

:::box
**À retenir**

- Une moyenne Monte Carlo n'est pas exacte : elle se trompe typiquement de \(\sigma_F/\sqrt N\) (ne pas confondre avec \(\sigma_F\), la dispersion des poutres).
- Pour la poutre : 100 tirages → ± 0,4 MPa environ ; 10 000 tirages → ± 0,04 MPa.
- **10 fois plus précis = 100 fois plus de tirages.** C'est le prix de Monte Carlo.
- Monte Carlo est lent pour les petites probabilités : avec une probabilité de 0,27 %, 100 000 tirages ne donnent que ≈ 270 poutres au-dessus du seuil. Pour un risque de 10⁻⁶, il faudrait des centaines de millions de tirages : c'est la raison d'être de la **réduction de variance** et des **modèles de substitution** (fiche 23).
:::

## Étape 6 · La version des ingénieurs : numpy et un vrai histogramme (3 min)

:::box
**Où on va** · *transition ajoutée par Claude*

Les boucles des étapes 1 à 5 montrent ce que fait Monte Carlo. En pratique, on écrit la même chose **sans boucle**, sur des tableaux entiers, avec **numpy** : un million de tirages en une fraction de seconde. **matplotlib** dessine l'histogramme.
:::

**Fichier `etape.py` · Étape 6 · numpy + matplotlib**

```
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng()                  # le générateur de hasard de numpy
N = 1_000_000                                  # un million de tirages
M = rng.normal(10000, 2000, N)                 # un tableau de N valeurs de M
I = rng.normal(8e-5, 0.05 * 8e-5, N)           # un tableau de N valeurs de I
F = M * 0.15 / I / 1e6                         # N contraintes calculées d'un coup, en MPa

print("Moyenne     :", round(F.mean(), 3), "MPa")
print("Écart-type  :", round(F.std(ddof=1), 3), "MPa")
print("P(F > 30)   :", round(100 * (F > 30).mean(), 3), "%")

plt.hist(F, bins=80, density=True)             # histogramme normalisé = densité de F
plt.axvline(30, color="red")                   # trait vertical au seuil
plt.xlabel("Contrainte F (MPa)")
plt.ylabel("Densité de probabilité")
plt.title("Monte Carlo sur la poutre (1 000 000 tirages)")
plt.show()                                     # ouvre la fenêtre du graphique
```

**Ligne par ligne**

| Ligne | Ce qu'elle fait |
|---|---|
| `import numpy as np` | Charge numpy sous le nom court `np`. |
| `import matplotlib.pyplot as plt` | Charge la partie « graphiques » de matplotlib sous le nom `plt`. |
| `rng = np.random.default_rng()` | Crée un générateur de nombres aléatoires. |
| `1_000_000` | Les `_` servent juste à lire le nombre ; Python les ignore. |
| `rng.normal(10000, 2000, N)` | Tire **N** valeurs d'une normale de moyenne 10 000 et d'écart-type 2 000 d'un seul coup : c'est un **tableau**, pas un seul nombre. |
| `F = M * 0.15 / I / 1e6` | Le calcul se fait **case par case** : le premier M avec le premier I, etc. C'est toute la boucle de l'étape 3 en une ligne. |
| `F.mean()`, `F.std(ddof=1)` | Moyenne et écart-type du tableau ; `ddof=1` = division par N − 1, comme à l'étape 3. |
| `(F > 30).mean()` | `F > 30` donne un tableau de vrai/faux ; la moyenne de vrai/faux est la **proportion** de vrai, donc P(F > 30). |
| `plt.hist(F, bins=80, density=True)` | Range les F dans 80 cases et dessine les barres ; `density=True` règle la hauteur pour que l'aire totale vaille 1 (une densité). |
| `plt.axvline(30, color="red")` | Trait vertical rouge à 30 MPa : tout ce qui est à droite, c'est le risque. |
| `plt.show()` | Affiche la fenêtre. Ferme-la pour que le programme se termine. |

**Ce que tu dois trouver** : environ 18,80 MPa, 3,88 MPa et 0,27 %. Avec un million de tirages, les chiffres bougent beaucoup moins qu'à l'étape 4.

## Étape 7 · Faire apparaître la distribution et la lire (10 min)

:::box
**Où on va** · *étape ajoutée par Claude*

À l'étape 6, tu as un tableau `F` d'un million de contraintes. Moyenne et écart-type le résument en deux chiffres, mais ils ne disent pas sa **forme**. Ici tu fais apparaître la distribution de trois façons (densité, queue en échelle log, fonction de répartition), tu la compares à ce que prédit Taylor, et tu apprends à lire chaque graphique. C'est ce graphique qu'un ingénieur met dans un rapport.
:::

### 7.1 Ce que veut dire « la distribution »

[AJOUT] Chaque tirage donne **une** poutre possible et **un** F. La distribution, c'est la réponse à : « parmi toutes les poutres possibles, quelle proportion a un F dans tel intervalle ? ». Pour la voir, on découpe l'axe des F en **cases** (par exemple de 0 à 40 MPa en 100 cases de 0,4 MPa) et on compte les tirages dans chaque case : c'est l'**histogramme**. Avec `density=True`, la hauteur est divisée par N et par la largeur de case, si bien que **l'aire sous les barres vaut 1** et que l'aire entre deux valeurs est la probabilité d'y tomber. Manipule d'abord, le code vient juste après.

[[sim:uqmcdist]]

### 7.2 Le code

**Fichier `etape.py` · Étape 7 · la distribution complète** (remplace tout l'ancien contenu, Ctrl+S, ▶ ; compte 3 à 5 secondes avant que la fenêtre s'ouvre)

```
import numpy as np
import matplotlib.pyplot as plt
from math import erf, sqrt

# ---------- 1. La simulation (la même qu'à l'étape 6) ----------
rng = np.random.default_rng()
N = 1_000_000
M = rng.normal(10000, 2000, N)
I = rng.normal(8e-5, 0.05 * 8e-5, N)
F = M * 0.15 / I / 1e6

moy = F.mean()
sig = F.std(ddof=1)

# ---------- 2. Les chiffres qui résument la distribution ----------
print("Moyenne        :", round(moy, 2), "MPa")
print("Écart-type     :", round(sig, 2), "MPa")
print("Asymétrie      :", round(((F - moy) ** 3).mean() / sig ** 3, 3), "(0 pour une normale)")
print("Quantile 5 %   :", round(np.quantile(F, 0.05), 2), "MPa")
print("Médiane        :", round(np.quantile(F, 0.50), 2), "MPa")
print("Quantile 95 %  :", round(np.quantile(F, 0.95), 2), "MPa")
print("Quantile 99,9 %:", round(np.quantile(F, 0.999), 2), "MPa")
print("P(F > 30)      :", round(100 * (F > 30).mean(), 3), "%")

# ---------- 3. La figure : trois panneaux côte à côte ----------
x = np.linspace(0, 40, 400)
taylor = np.exp(-0.5 * ((x - 18.75) / 3.87) ** 2) / (3.87 * np.sqrt(2 * np.pi))
fig, (ax1, ax2, ax3) = plt.subplots(1, 3, figsize=(15, 4.5))

# (a) la densité : histogramme + courbe de Taylor
ax1.hist(F, bins=100, range=(0, 40), density=True, alpha=0.6, label="Monte Carlo")
ax1.plot(x, taylor, "k--", label="Taylor + normale")
ax1.axvline(30, color="red", label="seuil 30 MPa")
ax1.set_xlabel("Contrainte F (MPa)")
ax1.set_ylabel("Densité de probabilité")
ax1.set_title("(a) La distribution de F")
ax1.legend()

# (b) la queue, en échelle logarithmique
ax2.hist(F, bins=100, range=(0, 40), density=True, alpha=0.6, label="Monte Carlo")
ax2.plot(x, taylor, "k--", label="Taylor + normale")
ax2.axvline(30, color="red")
ax2.set_yscale("log")
ax2.set_ylim(1e-6, 0.2)
ax2.set_xlabel("Contrainte F (MPa)")
ax2.set_title("(b) Zoom sur la queue (échelle log)")
ax2.legend()

# (c) la fonction de répartition : P(F <= x)
F_trie = np.sort(F)
proba = np.arange(1, N + 1) / N
ax3.plot(F_trie, proba, label="Monte Carlo")
ax3.plot(x, [0.5 * (1 + erf((t - 18.75) / (3.87 * sqrt(2)))) for t in x], "k--", label="Taylor + normale")
ax3.axhline(0.95, color="gray", linestyle=":")
ax3.axvline(30, color="red")
ax3.set_xlabel("Contrainte F (MPa)")
ax3.set_ylabel("P(F ≤ x)")
ax3.set_title("(c) Fonction de répartition")
ax3.legend()

plt.tight_layout()
plt.savefig("distribution_F.png", dpi=150)
plt.show()
```

**Ligne par ligne**

| Ligne | Ce qu'elle fait |
|---|---|
| `from math import erf, sqrt` | La fonction d'erreur, pour dessiner la courbe de répartition de la normale de Taylor (comme à l'étape 4). |
| `((F - moy) ** 3).mean() / sig ** 3` | Le coefficient d'**asymétrie** : 0 pour une courbe symétrique, positif si la queue droite est plus longue. |
| `np.quantile(F, 0.95)` | Le **quantile 95 %** : la valeur sous laquelle tombent 95 % des tirages. 0.50 donne la médiane. |
| `x = np.linspace(0, 40, 400)` | 400 points régulièrement espacés de 0 à 40 MPa, pour tracer les courbes lisses. |
| `taylor = np.exp(...) / (...)` | La densité de la normale de moyenne 18,75 et d'écart-type 3,87 (les chiffres de Taylor, fiche 24), calculée en chacun des 400 points. |
| `fig, (ax1, ax2, ax3) = plt.subplots(1, 3, figsize=(15, 4.5))` | Une figure de 15 × 4,5 pouces découpée en **3 panneaux** côte à côte ; `ax1`, `ax2`, `ax3` sont les trois zones de dessin. |
| `ax1.hist(F, bins=100, range=(0, 40), density=True, alpha=0.6, ...)` | L'histogramme : 100 cases entre 0 et 40 MPa, hauteur en densité, barres semi-transparentes (`alpha`) pour voir la courbe derrière. |
| `ax1.plot(x, taylor, "k--", ...)` | La courbe de Taylor, en noir (`k`) pointillé (`--`), par-dessus. |
| `label="..."` puis `ax1.legend()` | Chaque tracé reçoit un nom ; `legend()` affiche la légende. |
| `ax2.set_yscale("log")` | L'axe vertical en **échelle logarithmique** : chaque graduation vaut 10 fois la précédente. Les petites probabilités deviennent visibles. |
| `ax2.set_ylim(1e-6, 0.2)` | On regarde des densités de 10⁻⁶ à 0,2. |
| `F_trie = np.sort(F)` | Les F rangés du plus petit au plus grand. |
| `proba = np.arange(1, N + 1) / N` | 1/N, 2/N, …, 1 : le k-ième plus petit F a une proportion k/N de tirages sous lui. Tracer `proba` contre `F_trie` donne la **fonction de répartition** P(F ≤ x). |
| `ax3.axhline(0.95, ...)` | Trait horizontal au niveau 95 % : là où il coupe la courbe, on lit le quantile 95 %. |
| `plt.tight_layout()` | Écarte les panneaux pour que les titres ne se chevauchent pas. |
| `plt.savefig("distribution_F.png", dpi=150)` | Enregistre l'image dans ton dossier `monte-carlo`. **Avant** `plt.show()`, sinon l'image enregistrée est vide. |
| `plt.show()` | Ouvre la fenêtre. Le programme attend que tu la fermes. |

**Ce que tu dois trouver** (à quelques centièmes près) : moyenne 18,80 MPa, écart-type 3,88 MPa, asymétrie ≈ 0,07, quantile 5 % ≈ 12,5 MPa, médiane ≈ 18,75 MPa, quantile 95 % ≈ 25,3 MPa, quantile 99,9 % ≈ 31,3 MPa, P(F > 30) ≈ 0,27 %. Et cette figure :

[[img:docs/uq/mc-dist.png]]

:::corrige Si tu es resté en Python pur (étape 3, sans numpy)
matplotlib accepte directement une liste. Ajoute en haut `import matplotlib.pyplot as plt` puis, à la fin de l'étape 3 :

```
plt.hist(F_liste, bins=60, density=True)
plt.axvline(30, color="red")
plt.xlabel("Contrainte F (MPa)")
plt.ylabel("Densité de probabilité")
plt.show()
```

Il faut quand même avoir fait `py -m pip install matplotlib` (étape 0).
:::

:::corrige Si la fenêtre ne s'ouvre pas
- **Rien ne s'affiche et le terminal ne rend pas la main :** la fenêtre est peut-être derrière VS Code. Regarde la barre des tâches (icône de fenêtre Python).
- **`ModuleNotFoundError: No module named 'matplotlib'` :** refais `py -m pip install numpy matplotlib` dans le terminal de VS Code.
- **Le programme ne s'arrête pas :** c'est normal tant que la fenêtre du graphique est ouverte. Ferme-la.
- **L'image `distribution_F.png` est blanche :** `plt.savefig` est placé après `plt.show()`. Remets-le avant.
:::

### 7.3 Lire les trois panneaux

**(a) La densité.** La cloche est centrée vers 18,8 MPa ; la largeur à mi-hauteur est d'environ 2,35 écarts-types (≈ 9 MPa). La courbe de Taylor passe presque exactement sur les barres : pour le **gros** de la distribution, Taylor + normale suffit. Le seuil rouge est loin dans la queue : la surface à sa droite est trop petite pour être vue.

**(b) La queue en échelle log.** C'est ici que les deux méthodes se séparent. À droite du seuil, les barres sont **au-dessus** du pointillé : Monte Carlo trouve plus de poutres très chargées que la normale. À gauche, c'est l'inverse : les barres sont **sous** le pointillé. La distribution est un peu **asymétrique vers la droite** (asymétrie ≈ 0,07 > 0).

[AJOUT] D'où vient cette asymétrie : \(F\) contient \(1/I\). Quand \(I\) est un peu petit, \(1/I\) augmente **plus** qu'il ne diminue quand \(I\) est un peu grand (la courbe \(1/I\) est convexe, comme à l'étape 3). Les F élevés sont donc un peu étirés vers la droite. C'est exactement ce qui fait passer P(F > 30) de 0,18 % (normale) à 0,27 % (Monte Carlo) : **un écart de 50 % sur le risque, invisible sur le panneau (a)**.

**(c) La fonction de répartition.** La courbe monte de 0 à 1. Pour lire un quantile, pars du niveau voulu sur l'axe vertical (trait gris à 0,95), va horizontalement jusqu'à la courbe, descends sur l'axe des F : environ 25,3 MPa. Pour lire une probabilité, fais l'inverse : en x = 30 la courbe vaut ≈ 0,9973, donc P(F > 30) = 1 − 0,9973 ≈ 0,27 %. Cette vue est la plus précise pour les quantiles, mais elle écrase la queue (tout est collé à 1) : pour la queue, la vue (b) reste la bonne.

:::box
**À retenir**

- **Histogramme avec `density=True`** = la forme de la loi de F : aire totale 1, aire entre deux valeurs = probabilité.
- **Échelle log** sur l'axe vertical = la seule façon de voir la queue, là où se joue le risque de dépassement.
- **Fonction de répartition** = on y lit directement quantiles et probabilités \(P(F \le x)\).
- Sur la poutre : Taylor + normale colle au centre mais **sous-estime la queue droite** (0,18 % au lieu de 0,27 %), à cause de la courbure de \(1/I\).
- Ordre du code : calculs → tracés → `savefig` → `show`.
:::

### 7.4 Facultatif · Comparer des distributions : qui fait l'incertitude ?

:::corrige Ouvrir l'expérience (5 min)
La propagation d'incertitude se **voit** en comparant des distributions : on refait la simulation en annulant l'incertitude d'une entrée (écart-type 0), et on regarde ce que devient celle de F.

**Fichier `etape.py` · Étape 7 bis · comparer trois situations**

```
import numpy as np
import matplotlib.pyplot as plt
rng = np.random.default_rng()
N = 1_000_000
def simule(sigma_M, sigma_I):
    M = rng.normal(10000, sigma_M, N)
    I = rng.normal(8e-5, sigma_I, N)
    return M * 0.15 / I / 1e6
cas = {"M et I incertains": simule(2000, 0.4e-5),
       "seul M incertain (sigma_I = 0)": simule(2000, 0),
       "seul I incertain (sigma_M = 0)": simule(0, 0.4e-5)}
for nom, F in cas.items():
    print(nom, ": écart-type", round(F.std(ddof=1), 2), "MPa, P(F>30) =", round(100 * (F > 30).mean(), 3), "%")
    plt.hist(F, bins=100, range=(0, 40), density=True, histtype="step", linewidth=2, label=nom)
plt.axvline(30, color="red")
plt.xlabel("Contrainte F (MPa)")
plt.ylabel("Densité de probabilité")
plt.legend(loc="upper left")
plt.savefig("comparaison.png")
plt.show()
```

| Ligne | Ce qu'elle fait |
|---|---|
| `def simule(sigma_M, sigma_I):` | Définit une **fonction** : un bloc de code réutilisable qui reçoit deux écarts-types et renvoie le tableau des F. |
| `rng.normal(10000, 0, N)` | Avec un écart-type 0, toutes les valeurs valent la moyenne : M est **fixé**. |
| `cas = {"...": simule(...), ...}` | Un **dictionnaire** : à chaque nom de situation, son tableau de F. |
| `for nom, F in cas.items():` | Parcourt les trois situations, une par une. |
| `histtype="step", linewidth=2` | Histogramme dessiné en contour seulement, pour superposer trois histogrammes lisiblement. |

**Ce que tu dois trouver :**

| Situation | Écart-type de F | P(F > 30) |
|---|---|---|
| M et I incertains | ≈ 3,88 MPa | ≈ 0,27 % |
| seul M incertain | ≈ 3,75 MPa | ≈ 0,13 % |
| seul I incertain | ≈ 0,95 MPa | ≈ 0 % |

[[img:docs/uq/mc-comp.png]]

**Lecture :** la courbe « seul M » recouvre presque celle « M et I » : c'est M (COV 20 %) qui fait l'essentiel de la largeur. Avec seul I (COV 5 %), F reste entre 15 et 23 MPa et ne touche jamais 30. Mais I n'est pas négligeable pour le risque : l'ajouter à M **double** P(F > 30) (0,13 % → 0,27 %), alors qu'il ne change l'écart-type que de 3,5 %. Les écarts-types s'additionnent au carré (3,75² + 0,95² ≈ 3,87²), les probabilités de queue non.
:::

## Synthèse · Ce que Monte Carlo donne en sortie, et comment s'en servir

:::box
**Où on va** · *synthèse ajoutée à ta demande*

Tu as lu un résumé en trois points (ce que donne Monte Carlo, paramétrique ou non, Taylor ou Monte Carlo). Il est repris ici, remis en ordre, avec les nuances corrigées et les chiffres de la poutre. C'est la page à relire pour savoir **quoi faire de la liste des \(y_1, \dots, y_N\)**.
:::

### 1. Ce qu'on obtient : un échantillon, pas une formule

Le modèle ne sort pas une formule mais une **liste de N valeurs** \(y_1, y_2, \dots, y_N\) (dans l'exo : les N contraintes F). Cette liste est un **échantillon de la loi de la sortie**. On en tire deux choses de nature **différente** :

| Ce qu'on calcule | Ce que ça mesure | Que se passe-t-il si N augmente ? | Poutre, N = 10⁶ |
|---|---|---|---|
| Moyenne \(\bar y_N\) | la tendance centrale de la sortie | se stabilise sur la vraie moyenne | 18,80 MPa |
| Écart-type \(s_N\) | la **dispersion physique** : les poutres réelles sont différentes les unes des autres | **ne diminue pas**, il se stabilise | 3,88 MPa |
| Forme : histogramme, quantiles, P(dépassement) | ce qui compte pour la sécurité | se précise | quantile 95 % ≈ 25,3 MPa ; P(F > 30) ≈ 0,27 % |
| \(\pm 2\,s_N/\sqrt N\) | l'**erreur numérique** sur la moyenne, parce que N est fini | **tend vers 0** | ± 0,008 MPa |

[AJOUT] **Le piège à éviter :** \(\pm 2 s_N/\sqrt N\) n'est **pas** l'incertitude de la sortie. C'est le flou de **ton estimation** de la moyenne (intervalle à environ 95 %, valable quand N est grand). L'incertitude de la poutre, c'est \(s_N\) et toute la distribution : avec un milliard de tirages, la moyenne serait connue presque exactement, mais les poutres resteraient aussi dispersées (3,88 MPa). C'est la distinction que tu as faite toi-même : on connaît la loi, mais on ne sait pas quelle valeur aura **cette** poutre.

[AJOUT] **Ne pas réduire la sortie à « moyenne ± quelque chose ».** En ingénierie, la question posée est souvent un **quantile** (la valeur dépassée dans 5 % des cas) ou une **probabilité de dépassement** (P(F > 30 MPa)). Comment Monte Carlo l'estime, et avec quelle précision : juste en dessous.

### 1 bis. Estimer une probabilité de dépassement

**Le calcul.** On compte les tirages qui dépassent le seuil et on divise par N :
\[ \hat p = \frac{n_{\text{dépasse}}}{N} \]
C'est exactement la ligne `(F > 30).mean()` de l'étape 6. Cette **fréquence** converge vers la vraie probabilité \(p = P(F > 30)\) quand N augmente.

[AJOUT] **La nuance qui compte :** la probabilité \(p\) elle-même **ne dépend pas de N**. C'est une propriété de ta poutre (de la loi de M, de I et du seuil). Ce qui dépend de N, c'est la **précision de ton estimation** \(\hat p\).

**Pourquoi la précision dépend de N.** Chaque tirage est un pile ou face truqué (une loi de **Bernoulli**) : il dépasse le seuil avec la probabilité \(p\), il ne dépasse pas avec la probabilité \(1-p\). Le nombre de dépassements suit donc une loi binomiale, et l'**erreur type** de \(\hat p\) vaut
\[ \sigma_{\hat p} = \sqrt{\frac{p(1-p)}{N}} \qquad\text{soit une erreur relative}\qquad \frac{\sigma_{\hat p}}{p} \approx \frac{1}{\sqrt{N p}} = \frac{1}{\sqrt{\text{nombre de dépassements observés}}} \]
(l'approximation vaut quand \(p\) est petit, \(1-p \approx 1\)).

**Sur la poutre** (\(p \approx 0{,}27\,\%\)) :

| N | Dépassements observés ≈ N·p | Erreur relative ≈ 1/√(N·p) | Ce que vaut l'estimation |
|---|---|---|---|
| 1 000 | 2 ou 3 | ≈ 60 % | presque rien : tu peux trouver 0 %, 0,1 % ou 0,5 % |
| 10 000 | 27 | ≈ 19 % | l'ordre de grandeur |
| 100 000 | 270 | ≈ 6 % | correct |
| 1 000 000 | 2 700 | ≈ 2 % | précis |

**La règle pratique.** Pour une précision relative d'environ 10 %, il faut **observer environ 100 dépassements**, donc \(N \approx 100/p\). Pour la poutre : \(N \approx 100/0{,}0027 \approx 37\,000\). Pour un événement à \(10^{-6}\) (risque typique en sûreté), il faudrait \(10^8\) appels au modèle : c'est la limite de Monte Carlo simple, et la raison d'être des méthodes de tirage d'importance (hors de ton cours, juste pour situer).

[[sim:uqpbern]]

[[sim:uqmcdist]]

### 2. Tracer la distribution : non paramétrique d'abord

| Approche | Comment on trace | Quand l'utiliser |
|---|---|---|
| **Non paramétrique** (par défaut) | directement à partir des N points : **histogramme**, ou courbe lissée par noyaux (**KDE**, *kernel density estimation* : une petite bosse posée sur chaque point, puis on additionne) | par défaut. On ne suppose rien : asymétrie, deux bosses, queue lourde, tout apparaît. |
| **Paramétrique** (exception) | on choisit une famille de lois (normale, lognormale, Weibull…) et on ajuste ses paramètres sur l'échantillon (pour une normale : \(\bar y_N\) et \(s_N\)) | seulement avec une **raison** de croire à cette famille (physique, théorie), ou si N est trop petit pour un histogramme propre. |

[AJOUT] Le risque du paramétrique, chiffré sur la poutre : en mettant \(\bar y_N\) et \(s_N\) dans une loi normale, on retrouve P(F > 30) ≈ 0,18 % au lieu des 0,27 % que donnent les tirages eux-mêmes. L'erreur ne vient pas des paramètres mais de la **famille** : la normale n'a pas la bonne queue. C'est ce que montre l'animation ci-dessous (erreur de famille contre erreur d'estimation).

[[sim:uqparam]]

[AJOUT] Le résumé que tu as lu dit « dans 90 % des cas » : ce chiffre n'a pas de source, ignore-le. Retiens seulement : non paramétrique par défaut, paramétrique avec une justification.

### 3. Taylor ou Monte Carlo ?

| | **Taylor** (développement au 1er ordre) | **Monte Carlo** |
|---|---|---|
| Ce qu'il donne | moyenne et variance seulement | la distribution entière : moyenne, variance, quantiles, queues |
| Coût | peu d'appels au modèle (le point moyen + les dérivées) | N appels ; erreur en \(1/\sqrt N\), quel que soit le nombre d'entrées |
| Quand il marche | modèle **presque linéaire** sur la plage des entrées, incertitudes **petites** | toujours (il suffit de savoir tirer les entrées et lancer le modèle) |
| Quand le choisir | modèle **coûteux** et besoin seulement de moyenne et variance | modèle **non linéaire**, incertitudes **grandes**, ou besoin de la **forme** et des **risques extrêmes** |

[AJOUT] Sur la poutre, les deux disent la même chose pour la moyenne et l'écart-type (18,75 / 3,87 contre 18,80 / 3,88), parce que le modèle est presque linéaire sur la plage utile. Ils divergent sur le risque (0,18 % contre 0,27 %) : c'est exactement le cas où Monte Carlo est indispensable.

[[sim:uqmc]]

:::box
**À retenir**

- Monte Carlo donne un **échantillon** de la sortie, donc une estimation de **toute sa distribution**.
- \(s_N\) = dispersion **physique** (ne baisse pas avec N). \(\pm 2 s_N/\sqrt N\) = erreur **numérique** sur la moyenne (tend vers 0).
- La réponse utile est souvent un **quantile** ou une **probabilité de dépassement**, pas « moyenne ± écart ». Plus l'événement est rare, plus il faut de tirages.
- \(\hat p = n_{\text{dépasse}}/N\) ; \(p\) ne dépend pas de N, sa **précision** oui : erreur relative ≈ \(1/\sqrt{\text{nombre de dépassements}}\). 10 % de précision ⇒ environ 100 dépassements ⇒ \(N \approx 100/p\).
- Distribution : **non paramétrique** (histogramme, KDE) par défaut ; **paramétrique** seulement avec une justification, sinon la queue peut être fausse.
- **Taylor** : moments seulement, peu cher, modèle presque linéaire. **Monte Carlo** : tout, plus cher, marche toujours.
:::

## Vérification des connaissances

:::qcm Exo Monte Carlo
1. Dans Monte Carlo, que représente la liste `F_liste` à la fin de la boucle ?
a) la formule de Taylor
b) un échantillon de la loi de F, dont on tire les statistiques
c) la loi exacte de M
d) les dérivées de F
= b · Chaque élément est le F d'une « partie » tirée au hasard.

2. Pourquoi tire-t-on M et I par deux appels séparés à `random.gauss` ?
a) pour aller plus vite
b) parce que Python l'impose
c) pour qu'ils soient indépendants, comme dans le cours
d) pour que F soit normale
= c · Deux tirages séparés ne s'influencent pas.

3. Monte Carlo donne une moyenne de F légèrement supérieure à 18,75 MPa. Pourquoi ?
a) erreur de programmation
b) 1/I est convexe : sa moyenne dépasse 1/μ_I
c) M est mal tiré
d) Taylor est exact et Monte Carlo faux
= b · Effet de courbure que Taylor d'ordre 1 ignore (+ COV_I² ≈ 0,25 %).

4. Pour P(F > 30 MPa), Taylor + loi normale donne environ 0,18 % et Monte Carlo 0,27 %. Que faut-il en conclure ?
a) Monte Carlo se trompe, il faut plus de décimales
b) Taylor donne bien les moments mais sous-estime la queue
c) les deux sont équivalents
d) il faut augmenter le COV
= b · C'est la limite de Taylor rappelée par la fiche 24.

5. Avec 1 000 tirages l'erreur sur la moyenne est d'environ 0,12 MPa. Combien de tirages pour environ 0,012 MPa ?
a) 2 000
b) 10 000
c) 100 000
d) 1 000 000
= c · Erreur en 1/√N : diviser par 10 demande 100 fois plus de tirages.

6. Sur l'histogramme en densité, que vaut l'aire de toutes les barres ?
a) N
b) 1
c) la moyenne de F
d) 100
= b · `density=True` divise par N et par la largeur de case : l'aire totale est 1, l'aire entre deux valeurs est une probabilité.

7. Pourquoi tracer la densité en échelle logarithmique ?
a) pour que la cloche soit plus jolie
b) pour voir les très petites probabilités de la queue, là où se joue le dépassement du seuil
c) parce que F suit une loi lognormale
d) pour calculer la moyenne
= b · Sur l'échelle normale, la queue au-delà de 30 MPa est invisible ; en log, l'écart Monte Carlo / normale apparaît.

8. Sur la fonction de répartition, la courbe vaut 0,95 en x ≈ 25,3 MPa. Cela veut dire :
a) 95 % des poutres ont F ≤ 25,3 MPa
b) F vaut 25,3 MPa avec une probabilité 0,95
c) 5 % des poutres ont F ≤ 25,3 MPa
d) la moyenne vaut 25,3 MPa
= a · C'est le quantile 95 %.

9. Tu passes de N = 10⁴ à N = 10⁶ tirages. Que devient l'écart-type empirique \(s_N\) de F ?
a) il est divisé par 10
b) il est divisé par 100
c) il reste ≈ 3,88 MPa : c'est la dispersion physique des poutres
d) il tend vers 0
= c · Seule l'erreur sur la moyenne, \(2 s_N/\sqrt N\), est divisée par 10.

10. Pourquoi ajuster une loi normale sur \(\bar y_N\) et \(s_N\) donne-t-il un mauvais P(F > 30) ?
a) parce que la moyenne est fausse
b) parce que la famille normale n'a pas la bonne queue (erreur de famille)
c) parce que N est trop grand
d) parce que Taylor est faux
= b · Les paramètres sont bons, la forme de la queue ne l'est pas : 0,18 % au lieu de 0,27 %.

11. Sur la poutre, p = P(F > 30) ≈ 0,27 %. Combien de tirages faut-il environ pour l'estimer à 10 % près ?
a) 1 000
b) 37 000
c) 1 000 000
d) 100
= b · Il faut observer environ 100 dépassements : N ≈ 100/p ≈ 37 000.

12. Tu passes de N = 10⁴ à N = 10⁶. Que devient P(F > 30) ?
a) elle est divisée par 100
b) elle est multipliée par 10
c) elle ne change pas ; seule la précision de son estimation s'améliore (erreur relative divisée par 10)
d) elle tend vers 0
= c · p est une propriété de la poutre ; l'erreur relative ≈ 1/√(Np) est divisée par √100 = 10.
:::
