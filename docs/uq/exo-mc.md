# Exo guidé · Faire tourner Monte Carlo sur la poutre du cours

*Quantification des incertitudes · atelier de 20 min (+ 10 min d'installation la première fois) · dans VS Code · ajout de Claude, construit sur l'exemple de ta partie 9 (fiches 23 et 24)*

:::box
**Où on va**

Ton cours propage l'incertitude de la poutre avec **Taylor** : \(\mu_F \approx 18{,}75\) MPa et \(\sigma_F \approx 3{,}87\) MPa (fiche 24). Ici tu fais **toi-même** tourner **Monte Carlo** sur le même problème, en Python, sur ton PC dans **VS Code**. Le Carnet te donne le code et l'explique ligne par ligne.

À la fin, tu sauras :
1. tirer des nombres au hasard selon une loi normale ;
2. calculer la sortie du modèle pour chaque tirage ;
3. en tirer moyenne, écart-type et une **probabilité de dépassement**, ce que Taylor ne donne pas de façon fiable ;
4. voir l'erreur décroître en \(1/\sqrt N\).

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

**Fichier `etape.py` · Étape 5 · l'erreur décroît en 1/√N** (copie tout le cadre dans VS Code à la place de l'ancien contenu, enregistre avec Ctrl+S, puis ▶)

```
import random
import math

y = 0.15
mu_M, sigma_M = 10000, 2000
mu_I, sigma_I = 8e-5, 0.05 * 8e-5
reference = 18.797    # moyenne exacte (calculée avec des millions de tirages)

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
| `def moyenne_monte_carlo(N):` | Définit une **fonction** : un morceau de code réutilisable, qui reçoit N et fait tout le Monte Carlo. Le bloc indenté est son contenu. |
| `total = total + ...` | On additionne les F au fur et à mesure, sans garder la liste (plus économe en mémoire). |
| `return total / N` | Ce que la fonction renvoie : la moyenne. |
| `for N in [100, 1000, 10000, 100000]:` | La boucle parcourt directement une liste de valeurs. |
| `abs(m - reference)` | Valeur absolue de l'écart à la vraie moyenne. |
| `3.88 / math.sqrt(N)` | L'**erreur type** de la moyenne : \(\sigma_F/\sqrt N\). C'est la taille typique de l'erreur attendue. |

**Ce que tu dois voir** : quand N est multiplié par 100, l'erreur est divisée par environ **10**. C'est la règle de ta fiche 23 : précision en \(1/\sqrt N\), donc diviser l'erreur par 10 coûte 100 fois plus de calculs. L'erreur d'une ligne isolée fluctue (c'est du hasard) : relance deux ou trois fois pour voir la tendance.

:::box
**À retenir**

- Moyenne Monte Carlo : erreur typique \(\sigma/\sqrt N\). Pour la poutre, 10 000 tirages donnent la moyenne à environ 0,04 MPa près.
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
:::
