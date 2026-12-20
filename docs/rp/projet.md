# Mini-projet · Un mur sous une météo d'été aléatoire

*Random Processes · mini-projet · Python dans VS Code + une partie Abaqus · ajout de Claude, construit sur tes fiches 9, 11 et 12 · environ 2 h en Python, + 1 h pour Abaqus*

:::box
**Où on va**

Quand on vérifie le confort d'été d'un bâtiment, on lui applique souvent une **journée type** : un cycle jour/nuit qui se répète. Mais la météo réelle est **aléatoire** : un après-midi plus chaud que prévu, une vague de chaleur, un nuage. Ici tu traites la température extérieure comme un **processus aléatoire** (fiches 6 à 12), tu la fais traverser un mur de béton, et tu réponds à une question d'ingénieur :

**Pendant une semaine d'été, jusqu'où monte la surface intérieure du mur, et avec quelle probabilité dépasse-t-elle 28 °C ?**

Tu vas :
1. **fabriquer** des semaines de météo aléatoires à partir d'un **spectre** (fiche 12) ;
2. **vérifier** qu'elles ont la bonne moyenne, la bonne variance, la bonne corrélation (fiches 6, 7) ;
3. **calculer** la température dans le mur (différences finies en Python, puis éléments finis dans **Abaqus**) ;
4. faire un **Monte Carlo** de 500 semaines et lire la loi du pic ;
5. **prédire** le résultat directement avec le spectre (fiche 9), et constater que ça colle.
:::

:::box
**À quoi ça sert, en une phrase**

C'est exactement le travail d'un ingénieur **modélisation, simulation et incertitudes** en physique du bâtiment ou en énergie : une entrée qui est un **signal** aléatoire, un code de **simulation** (ici Abaqus) traité comme une boîte noire, et une **loi** de sortie au lieu d'un seul chiffre.
:::

## 1. Le modèle

**La météo.** La température extérieure (en °C, t en heures) est
\[ T_{ext}(t)=\bar T+A\cos\!\Big(\frac{2\pi(t-15)}{24}\Big)+X(t) \]
- \(\bar T\) = 26 °C : la moyenne d'été ;
- \(A\) = 6 °C : la demi-amplitude du cycle jour/nuit, le maximum étant à 15 h ;
- \(X(t)\) : la **fluctuation aléatoire**, un processus **gaussien stationnaire** de moyenne 0, d'écart-type σ = 3 °C et de fonction d'autocorrélation \(B_{XX}(\tau)=\sigma^2e^{-a\lvert\tau\rvert}\), avec 1/a = 6 h (la météo « oublie » en quelques heures).

Sa densité spectrale est celle de la fiche 9 :
\[ S_{XX}(\omega)=\frac{\sigma^2a}{\pi(a^2+\omega^2)}\qquad(\omega\text{ en rad/h}) \]

[AJOUT] Ces valeurs sont des **ordres de grandeur plausibles** choisis pour l'exercice, pas un ajustement sur une vraie station. Avec des mesures réelles, tu retirerais le cycle moyen jour/nuit, puis tu estimerais σ, a et le spectre de ce qui reste par périodogrammes moyennés (fiche 11).

**Le mur.**

| Grandeur | Valeur | Rôle |
|---|---|---|
| Épaisseur L | 0,20 m de béton | |
| Conductivité λ | 1,75 W/(m·K) | laisse passer la chaleur |
| Masse volumique ρ, capacité c | 2 300 kg/m³, 880 J/(kg·K) | stockent la chaleur (« inertie ») |
| Échange extérieur \(h_e\) | 25 W/(m²·K) | l'air extérieur chauffe la face extérieure |
| Échange intérieur \(h_i\), air intérieur | 8 W/(m²·K), 24 °C (pièce climatisée) | la face intérieure rend la chaleur à la pièce |

La sortie qui nous intéresse : \(T_{si}(t)\), la température de **surface intérieure**. C'est elle qui rayonne vers les occupants (confort) et qui fixe le flux \(h_i(T_{si}-24)\) que la climatisation doit évacuer.

:::box
**À retenir**

- Entrée = cycle déterministe + processus aléatoire stationnaire décrit par σ, a, ou de façon équivalente par son **spectre**.
- Sortie = la température de surface intérieure ; on cherche sa **loi**, pas une seule courbe.
:::

## 2. Fabriquer la météo : `meteo.py`

Crée un dossier `projet-mur`, ouvre-le dans VS Code, et crée le fichier `meteo.py` :

```
import numpy as np
# ---------- 1. Le modèle de la météo ----------
T_moy, A_jour = 26.0, 6.0        # °C : moyenne d'été, demi-amplitude du cycle jour/nuit
sigma, a = 3.0, 1/6              # fluctuation aléatoire : écart-type (°C), a en 1/h (mémoire 1/a = 6 h)
duree, dt = 240.0, 1/6           # 10 jours, pas de 10 min (en heures)
t = np.arange(0, duree + dt/2, dt)

def S(w):                        # densité spectrale bilatérale du processus exponentiel
    return sigma**2 * a / (np.pi * (a**2 + w**2))

# ---------- 2. Simulation par somme de cosinus (fiche 12) ----------
dw = 2*np.pi / (2*duree)         # période 2π/Δω = 480 h > 240 h simulées
w_max = a * np.tan(0.99*np.pi/2) # garde 99 % de la variance
K = int(np.ceil(w_max / dw))
wk = (np.arange(K) + 0.5) * dw
Ak = 2*np.sqrt(S(wk)*dw)

def fluctuation(rng):
    phi = rng.uniform(0, 2*np.pi, K)
    return (Ak[:, None]*np.cos(wk[:, None]*t[None, :] + phi[:, None])).sum(axis=0)

def T_ext(rng):
    cycle = A_jour*np.cos(2*np.pi*(t - 15)/24)   # max à 15 h
    return T_moy + cycle + fluctuation(rng)

if __name__ == "__main__":
    print("K =", K, " w_max =", round(w_max, 2), "rad/h  variance capturée =", round((Ak**2/2).sum(), 3), "sur", sigma**2)
    rng = np.random.default_rng(1)
    X = fluctuation(rng)
    print("une réalisation : moyenne", X.mean().round(3), " écart-type", X.std().round(3))
    # ---------- 3. Vérifications ----------
    Xs = np.array([fluctuation(rng) for _ in range(2000)])
    print("ensemble (2000 réalisations) à t=100 h : moyenne", Xs[:, 600].mean().round(3), " écart-type", Xs[:, 600].std().round(3))
    for lag_h in [0, 3, 6, 12, 24]:
        k = int(round(lag_h/dt))
        r = np.mean(Xs[:, 300]*Xs[:, 300+k]) / sigma**2
        print(f"corrélation à {lag_h:2d} h : {r:.3f}  (théorie {np.exp(-a*lag_h):.3f})")
```

**Ce que fait chaque bloc.**

| Ligne | Ce qu'elle fait | Lien avec le cours |
|---|---|---|
| `t = np.arange(0, duree + dt/2, dt)` | instants de 0 à 240 h, toutes les 10 min (1 441 valeurs) | discrétisation du temps |
| `def S(w)` | la densité spectrale du processus exponentiel | fiche 9, exemple du cours |
| `dw = 2*np.pi / (2*duree)` | écart entre deux pulsations : le signal se répète au bout de 2π/Δω = 480 h, deux fois la durée simulée | fiche 12 : la série est périodique |
| `w_max = a * np.tan(0.99*np.pi/2)` | la variance gardée jusqu'à ω_max vaut σ²·(2/π)·arctan(ω_max/a) ; on la veut à 99 % | fiche 12 |
| `Ak = 2*np.sqrt(S(wk)*dw)` | amplitude de chaque cosinus | fiche 9 [AJOUT] : A_k = 2√(SΔω) |
| `phi = rng.uniform(0, 2*np.pi, K)` | une phase au hasard par cosinus : **c'est là qu'est tout l'aléa** | fiche 12 |
| `(Ak[:, None]*np.cos(...)).sum(axis=0)` | somme des 811 cosinus à chaque instant (un tableau 811 × 1 441, puis somme sur les cosinus) | |

Lance `python meteo.py`. Tu dois lire :

```
K = 811  w_max = 10.61 rad/h  variance capturée = 8.91 sur 9.0
une réalisation : moyenne -0.802  écart-type 2.755
ensemble (2000 réalisations) à t=100 h : moyenne -0.019  écart-type 3.03
corrélation à  0 h : 0.978  (théorie 1.000)
corrélation à  3 h : 0.599  (théorie 0.607)
corrélation à  6 h : 0.369  (théorie 0.368)
corrélation à 12 h : 0.139  (théorie 0.135)
corrélation à 24 h : 0.025  (théorie 0.018)
```

(Les valeurs aléatoires dépendent de la version de numpy ; les ordres de grandeur, eux, doivent être là.)

## 3. Vérifier la météo avant de s'en servir

**Comment lire ces lignes.**

- **Variance capturée 8,91 sur 9** : il manque 1 %, volontairement (les pulsations au-delà de ω_max). D'où la corrélation à 0 h légèrement sous 1 : elle est divisée par σ² = 9 et non par 8,91, et elle contient le bruit d'estimation sur 2 000 réalisations.
- **Moyenne et écart-type d'ensemble** (verticalement, à t = 100 h, sur 2 000 réalisations) : 0 et 3, comme voulu (fiche 6).
- **Corrélation** : elle suit \(e^{-a\tau}\). La recette « spectre ⇒ cosinus » redonne bien la fonction d'autocorrélation, c'est Wiener–Khinchin (fiche 9) vérifié à la main.
- **Une seule réalisation de 10 jours a une moyenne de −0,80** au lieu de 0. Ce n'est **pas** une erreur : la moyenne temporelle sur une durée T a un écart-type d'environ \(\sqrt{\sigma^2\theta/T}=\sqrt{9\times12/240}\approx0{,}67\) °C, avec θ = 2/a = 12 h (fiche 9). C'est l'**ergodicité** de la fiche 7 en chiffres : il faut une durée très longue devant θ pour qu'une seule réalisation donne la moyenne d'ensemble.

:::box
**À retenir**

- Avant tout calcul, on vérifie que l'entrée simulée a la moyenne, la variance et la corrélation visées.
- Une réalisation unique et courte ne donne pas la moyenne : c'est normal, c'est l'ergodicité qui demande T ≫ θ.
:::

## 4. Le mur en Python : `mur.py`

On découpe l'épaisseur en 40 mailles de 5 mm, donc 41 **nœuds**. Chaque nœud a une **capacité** (combien d'énergie il faut pour le chauffer de 1 °C) et échange avec ses voisins par **conduction**. Les deux faces échangent avec l'air par **convection**. Le schéma **implicite** (on écrit l'équilibre à la fin du pas de temps) est stable quel que soit le pas : 10 min suffit.

```
import numpy as np
from meteo import t, dt, T_ext

# ---------- 4. Le mur : béton 20 cm, différences finies implicites ----------
L, n = 0.20, 40                      # épaisseur (m), nombre de mailles
lam, rho, c = 1.75, 2300.0, 880.0    # W/(m.K), kg/m3, J/(kg.K)
h_e, h_i, T_int = 25.0, 8.0, 24.0    # échanges extérieur / intérieur (W/(m2.K)), air intérieur (°C)
dx, dts = L/n, dt*3600               # pas d'espace (m), pas de temps (s)

# matrice du schéma implicite : (C/dts + K) T_new = C/dts T_old + f
N = n + 1
C = np.full(N, rho*c*dx); C[[0, -1]] /= 2       # capacité de chaque noeud (demi-maille aux bords)
K = np.zeros((N, N))
for i in range(n):                               # conduction entre noeuds voisins
    g = lam/dx
    K[i, i] += g; K[i+1, i+1] += g; K[i, i+1] -= g; K[i+1, i] -= g
K[0, 0] += h_e; K[-1, -1] += h_i                 # échanges convectifs aux deux faces
M = np.diag(C/dts) + K
Minv = np.linalg.inv(M)

def simule_mur(Te):
    T = np.full(N, T_int)
    Tsi = np.empty(len(Te)); Tsi[0] = T[-1]
    for k in range(1, len(Te)):                  # pas k : on passe de t[k-1] à t[k]
        f = C/dts*T
        f[0] += h_e*Te[k]; f[-1] += h_i*T_int    # implicite : météo prise à t[k]
        T = Minv @ f
        Tsi[k] = T[-1]
    return Tsi                                   # température de surface intérieure (°C)

if __name__ == "__main__":
    rng = np.random.default_rng(1)
    Te = T_ext(rng)
    Tsi = simule_mur(Te)
    ok = t >= 72                                 # on jette 3 jours de mise en route
    print("T_ext : moy %.2f  écart-type %.2f  max %.2f" % (Te[ok].mean(), Te[ok].std(), Te[ok].max()))
    print("T_si  : moy %.2f  écart-type %.2f  max %.2f" % (Tsi[ok].mean(), Tsi[ok].std(), Tsi[ok].max()))
```

| Ligne | Ce qu'elle fait |
|---|---|
| `C = np.full(N, rho*c*dx)` | capacité de chaque nœud (J/(m²·K)) ; les deux nœuds de bord n'ont qu'une demi-maille |
| `K[i, i] += g ...` | conductance λ/dx entre deux nœuds voisins (comme des ressorts thermiques) |
| `K[0, 0] += h_e; K[-1, -1] += h_i` | échanges avec l'air extérieur et intérieur |
| `M = np.diag(C/dts) + K` puis `Minv` | la matrice ne change pas d'un pas à l'autre : on l'inverse une seule fois |
| `f[0] += h_e*Te[k]` | la météo du moment entre par la face extérieure |
| `ok = t >= 72` | on jette les 3 premiers jours, où le mur « oublie » sa température initiale de 24 °C |

Lance `python mur.py` :

```
T_ext : moy 25.07  écart-type 4.69  max 34.81
T_si  : moy 24.46  écart-type 1.29  max 26.84
```

**Contrôle de bon sens.** En régime permanent, \(T_{si}\) est au prorata des résistances : \(24+\dfrac{1/h_i}{1/h_e+L/\lambda+1/h_i}(25{,}07-24)=24+0{,}448\times1{,}07=24{,}48\) °C. Le calcul donne 24,46 : le code est cohérent.

[[img:docs/rp/mur-signal.png]]

**Ce que montre la figure** (jours 4 à 7). Dehors, la météo aléatoire s'écarte franchement du cycle (de 13 à 33 °C). Dedans, la courbe est **lisse** : les variations de quelques heures ont disparu, il ne reste que les tendances lentes, en retard. Le jour 5, un épisode froid dehors fait baisser la paroi de 3 °C ; le jour 6, une journée chaude la fait dépasser son maximum « journée type ».

Le mur agit comme un **filtre passe-bas**. Le schéma suivant le montre période par période :

[[sim:rpmur]]

**Lecture chiffrée** (formule exacte du mur homogène, en [AJOUT] : méthode des quadripôles thermiques) : le cycle de 24 h arrive à l'intérieur multiplié par **0,26** et en retard de **5,1 h** ; une oscillation de 3 h est divisée par plus de 100 ; une variation de plusieurs jours passe avec le facteur 0,45 du régime permanent. Le code Python donne 0,256 pour le cycle de 24 h, soit 2 % de moins que la formule : c'est l'effet du pas de 10 min, acceptable ici.

:::box
**À retenir**

- Un mur massif laisse passer les variations **lentes** et arrête les **rapides** : c'est son « inertie ».
- On vérifie un code par un cas qu'on sait calculer à la main (régime permanent, sinusoïde pure).
:::

## 5. Le Monte Carlo : `mc.py`

```
import numpy as np
from meteo import t, T_ext, T_moy, A_jour
from mur import simule_mur, T_int

# ---------- 5. Monte Carlo ----------
N = 500
rng = np.random.default_rng(2026)
ok = t >= 72                                   # jours 4 à 10
Tmax = np.empty(N); heures = np.empty(N); sd = np.empty(N)
for j in range(N):
    Tsi = simule_mur(T_ext(rng))[ok]
    Tmax[j] = Tsi.max()                        # pic de la semaine
    heures[j] = (Tsi > 26).sum() / 6           # heures où la paroi dépasse 26 °C
    sd[j] = Tsi.std()
print("pic de T_si : moyenne %.2f  écart-type %.2f  min %.2f  max %.2f" % (Tmax.mean(), Tmax.std(), Tmax.min(), Tmax.max()))
print("quantile 95 %% du pic : %.2f °C" % np.quantile(Tmax, .95))
p = (Tmax > 27).mean(); print("P(pic > 27 °C) = %.3f  ± %.3f" % (p, 2*np.sqrt(p*(1-p)/N)))
print("heures > 26 °C par semaine : moyenne %.1f  quantile 95 %% %.1f" % (heures.mean(), np.quantile(heures, .95)))
# sans aléa : seulement le cycle jour/nuit
Tdet = simule_mur(T_moy + A_jour*np.cos(2*np.pi*(t-15)/24))[ok]
print("sans aléa : pic %.2f °C, heures > 26 °C : %.1f" % (Tdet.max(), (Tdet > 26).sum()/6))
np.save('Tmax.npy', Tmax)
```

Lance `python mc.py` (une dizaine de secondes) :

```
pic de T_si : moyenne 27.85  écart-type 0.59  min 26.17  max 29.76
quantile 95 % du pic : 28.81 °C
P(pic > 27 °C) = 0.940  ± 0.021
heures > 26 °C par semaine : moyenne 41.0  quantile 95 % 63.7
sans aléa : pic 26.43 °C, heures > 26 °C : 40.8
```

[[img:docs/rp/mur-pics.png]]

**Comment l'interpréter.**

1. **La journée type sous-estime le pic.** Sans aléa, la paroi plafonne à 26,43 °C. Avec une météo aléatoire de **même moyenne**, le pic de la semaine vaut en moyenne **27,85 °C**, et 28,81 °C une semaine sur vingt. Raison : le pic d'une semaine est un **maximum**, et le maximum d'un signal aléatoire est toujours au-dessus du maximum de sa moyenne.
2. **Le temps passé au-dessus de 26 °C ne bouge presque pas** (41,0 h contre 40,8 h en moyenne). L'aléa ne change pas les moyennes, il change les **extrêmes**. Un indicateur moyen ne voit pas le problème ; un indicateur de pic, si.
3. **Probabilités.** P(pic > 27 °C) = 0,94 ± 0,02 ; en ajoutant à `mc.py` la ligne `print((Tmax > 28).mean())`, P(pic > 28 °C) ≈ 0,37 ± 0,04. Le « ± » est l'erreur Monte Carlo de l'exo précédent (√(p(1−p)/N), ×2).

:::box
**À retenir**

- Pour un dimensionnement de confort ou de climatisation, c'est la **loi des extrêmes** qui compte, et une journée type ne la donne pas.
- Monte Carlo sur un signal = tirer des **phases** au hasard, simuler, et compter.
:::

## 6. Prédire le résultat avec le spectre

Le mur est **linéaire** : chaque cosinus de pulsation ω qui entre ressort multiplié par un facteur \(\lvert H(\omega)\rvert\) (le schéma du §4). Comme la puissance d'un cosinus est proportionnelle au carré de son amplitude :
\[ S_{\text{sortie}}(\omega)=\lvert H(\omega)\rvert^2\,S_{XX}(\omega)\qquad\Rightarrow\qquad\sigma_{\text{sortie}}^2=\int_{-\infty}^{\infty}\lvert H(\omega)\rvert^2S_{XX}(\omega)\,d\omega \]
(la seconde égalité est la fiche 9 : variance = aire sous le spectre).

Avec le \(\lvert H\rvert\) du mur, cette intégrale donne \(\sigma_{\text{sortie}}\) = **0,98 °C** pour la partie aléatoire de \(T_{si}\). Le Monte Carlo (300 réalisations, en retirant la réponse au cycle seul) donne **0,97 °C**. **Sans aucune simulation**, le spectre a prédit la dispersion à l'intérieur.

C'est **la** raison d'être du spectre en ingénierie : une structure linéaire (mur, bâtiment, pont, plateforme en mer) se caractérise par sa fonction de transfert \(H(\omega)\), une sollicitation par son spectre, et la réponse se calcule par un produit.

:::corrige Facultatif · le code de cette prédiction
```
import numpy as np
from mur import L, lam, rho, c, h_e, h_i
from meteo import S
alpha = lam/(rho*c)
def H(w_h):                                  # w en rad/h ; renvoie T_si / T_ext (complexe)
    k = np.sqrt(1j*(w_h/3600)/alpha)
    A, B, C = np.cosh(k*L), np.sinh(k*L)/(lam*k), lam*k*np.sinh(k*L)
    M01 = (A + C/h_e)/h_i + B + A/h_e        # terme de la chaîne film ext. × mur × film int.
    return (1/h_i)/M01
w = np.linspace(1e-6, 60, 200001)
print("sigma_sortie =", np.sqrt(2*np.sum(abs(H(w))**2*S(w))*(w[1]-w[0])))   # 0.978
print("cycle 24 h :", abs(H(2*np.pi/24)))                                   # 0.261
```
Le facteur 2 vient de ce que l'on n'intègre que sur ω > 0 alors que S est paire.
:::

:::box
**À retenir**

- Système linéaire : \(S_{\text{sortie}}=\lvert H\rvert^2S_{\text{entrée}}\), et la variance de sortie est l'aire sous \(S_{\text{sortie}}\).
- Le Monte Carlo et le calcul spectral doivent donner la même dispersion : c'est une vérification croisée.
:::

## 7. La partie Abaqus

**Pourquoi Abaqus, puisque Python suffit ?** Pour ce mur homogène à une dimension, Python suffit. Mais un vrai mur a plusieurs couches, des ponts thermiques (planchers, angles), du rayonnement : il faut un code d'éléments finis. La méthode reste la même et c'est **le** schéma industriel de l'UQ : un script Python **fabrique les entrées aléatoires**, **lance le code** de simulation N fois, **relit les résultats** et en tire la loi. Ici on le fait sur le cas simple, où Python donne la réponse exacte à comparer.

**Le modèle Abaqus.** Une bande de 20 cm × 5 mm, 40 éléments de transfert thermique **DC2D4** (comme les 40 mailles du §4), une condition d'échange (*Sfilm*) sur chaque face : dehors h = 25 avec une température d'air qui suit une **amplitude tabulée** (la météo simulée), dedans h = 8 vers 24 °C. Étape de chaleur **transitoire** de 240 h à pas fixe de 10 min.

**Fichier 1, `ecrire_inp.py`** : écrit le fichier d'entrée Abaqus (.inp) pour une réalisation de la météo.

```
# Écrit le fichier Abaqus d'un mur soumis à une série T_ext(t)
from mur import L, n, lam, rho, c, h_e, h_i, T_int

def ecrire_inp(nom, t_h, Te, dy=0.005):
    dx = L/n
    f = open(nom, "w")
    w = f.write
    w("*Heading\nMur beton 20 cm, temperature exterieure aleatoire\n")
    w("*Node\n")
    for i in range(n+1):
        w("%d, %.6f, 0.\n" % (i+1, i*dx))           # rangée du bas : noeuds 1 à 41
        w("%d, %.6f, %.6f\n" % (i+101, i*dx, dy))   # rangée du haut : noeuds 101 à 141
    w("*Nset, nset=NALL\n" + "".join("%d,\n" % (i+1) for i in range(n+1)) + "".join("%d,\n" % (i+101) for i in range(n+1)))
    w("*Nset, nset=NIN\n%d, %d\n" % (n+1, n+101))  # face intérieure
    w("*Element, type=DC2D4, elset=WALL\n")
    for i in range(1, n+1):
        w("%d, %d, %d, %d, %d\n" % (i, i, i+1, i+101, i+100))
    w("*Elset, elset=EOUT\n1,\n*Elset, elset=EIN\n%d,\n" % n)
    w("*Surface, type=ELEMENT, name=SOUT\nEOUT, S4\n")  # face x = 0 (extérieur)
    w("*Surface, type=ELEMENT, name=SIN\nEIN, S2\n")    # face x = L (intérieur)
    w("*Solid Section, elset=WALL, material=BETON\n1.,\n")
    w("*Material, name=BETON\n*Conductivity\n%g,\n*Density\n%g,\n*Specific Heat\n%g,\n" % (lam, rho, c))
    w("*Initial Conditions, type=TEMPERATURE\nNALL, %g\n" % T_int)
    w("*Amplitude, name=TEXT, definition=TABULAR\n")
    paires = ["%.1f, %.4f" % (th*3600, te) for th, te in zip(t_h, Te)]
    for k in range(0, len(paires), 4):
        w(", ".join(paires[k:k+4]) + "\n")
    dts, tot = (t_h[1]-t_h[0])*3600, t_h[-1]*3600
    w("*Step, name=CHALEUR, inc=100000\n*Heat Transfer, end=PERIOD\n%.1f, %.1f, %.1f, %.1f\n" % (dts, tot, dts, dts))
    w("*Sfilm, amplitude=TEXT\nSOUT, F, 1., %g\n" % h_e)
    w("*Sfilm\nSIN, F, %g, %g\n" % (T_int, h_i))
    w("*Output, field, frequency=36\n*Node Output\nNT,\n")
    w("*Output, history, frequency=1\n*Node Output, nset=NIN\nNT11,\n")
    w("*End Step\n")
    f.close()
```

**Fichier 2, `lire_odb.py`** : se lance avec le Python d'Abaqus et extrait la température de la face intérieure (nœud 41) du fichier de résultats .odb.

```
# A lancer avec :  abaqus python lire_odb.py mur_0.odb
# Ecrit mur_0_Tsi.csv : temps (h), temperature de la face interieure (degC)
import sys
from odbAccess import openOdb
nom = sys.argv[1]
odb = openOdb(nom, readOnly=True)
step = odb.steps['CHALEUR']
for cle in step.historyRegions.keys():
    reg = step.historyRegions[cle]
    if cle.endswith('.41') and 'NT11' in reg.historyOutputs.keys():
        data = reg.historyOutputs['NT11'].data
        out = open(nom.replace('.odb', '_Tsi.csv'), 'w')
        for (temps, T) in data:
            out.write('%.4f,%.5f\n' % (temps/3600.0, T))
        out.close()
        print('ecrit : %d valeurs' % len(data))
odb.close()
```

**Fichier 3, `mc_abaqus.py`** : la boucle Monte Carlo qui pilote Abaqus.

```
# A lancer dans une invite de commande ou "abaqus" fonctionne :  python mc_abaqus.py
import subprocess, numpy as np
from meteo import t, T_ext
from ecrire_inp import ecrire_inp
from mur import simule_mur

N = 20                                   # commence petit : chaque calcul prend ~30 s
ok = t >= 72
pics = []
for k in range(N):
    Te = T_ext(np.random.default_rng(1000 + k))      # graine fixe : réalisation k reproductible
    job = "mur_%d" % k
    ecrire_inp(job + ".inp", t, Te)
    subprocess.run("abaqus job=%s interactive ask_delete=OFF" % job, shell=True, check=True)
    subprocess.run("abaqus python lire_odb.py %s.odb" % job, shell=True, check=True)
    res = np.loadtxt(job + "_Tsi.csv", delimiter=",")
    T_abq = np.interp(t, res[:, 0], res[:, 1], left=24.0)   # Abaqus ne sort pas t = 0
    T_py = simule_mur(Te)
    print("réalisation %d : pic Abaqus %.3f  pic Python %.3f  écart max %.4f °C"
          % (k, T_abq[ok].max(), T_py[ok].max(), abs(T_abq - T_py).max()))
    pics.append(T_abq[ok].max())
pics = np.array(pics)
print("pic de la semaine sur %d réalisations : moyenne %.2f, écart-type %.2f" % (N, pics.mean(), pics.std()))
```

**Comment le lancer** (sur un PC où Abaqus est installé, par exemple en salle machine) :

1. Mets les 6 fichiers `.py` (meteo, mur, mc, ecrire_inp, lire_odb, mc_abaqus) dans un même dossier.
2. Ouvre l'**Abaqus Command** (menu Démarrer), va dans ce dossier avec `cd`.
3. **Un seul calcul d'abord** :
   `python -c "import numpy as np; from meteo import t, T_ext; from ecrire_inp import ecrire_inp; ecrire_inp('mur_0.inp', t, T_ext(np.random.default_rng(1000)))"`
   puis `abaqus job=mur_0 interactive ask_delete=OFF` (ask_delete=OFF évite qu'Abaqus demande s'il peut écraser un ancien calcul).
4. Ouvre `mur_0.odb` dans Abaqus/Viewer : *Result → History Output → NT11* au nœud 41. Ou lance `abaqus python lire_odb.py mur_0.odb`.
5. Si c'est bon, lance `python mc_abaqus.py` (20 calculs, environ 10 min).

**Ce que tu dois trouver** (calculé avec le code Python du §4 sur les mêmes graines) :

| Contrôle | Valeur attendue |
|---|---|
| Réalisation 0 : pic de \(T_{si}\) des jours 4 à 10 | 27,68 °C |
| Réalisation 0 : \(T_{si}\) à t = 120 h | 26,89 °C |
| Réalisations 1 et 2 : pic | 27,44 °C et 27,88 °C |
| 20 réalisations : moyenne et écart-type des pics | 27,84 °C et 0,38 °C |
| Écart Abaqus / Python | quelques centièmes de degré au plus (même maillage, même schéma implicite) |

Si l'écart dépasse 0,1 °C, il y a une erreur dans un des deux modèles : c'est précisément l'intérêt d'avoir une référence.

[AJOUT] Je n'ai pas pu lancer Abaqus de mon côté : le fichier .inp suit la syntaxe documentée d'Abaqus/Standard, et le code Python, lui, a été exécuté. Si Abaqus s'arrête sur une ligne, le message d'erreur est dans `mur_0.dat` ou `mur_0.msg` : envoie-le-moi. Si `python` ne trouve pas numpy dans l'Abaqus Command, utilise le Python où tu l'as installé pour VS Code, en vérifiant que la commande `abaqus` marche dans le même terminal.

:::box
**À retenir**

- Le code de calcul (Abaqus) est une boîte noire : le script fournit l'entrée (amplitude tabulée), lance, relit (.odb), et recommence.
- On valide toujours le modèle éléments finis contre une référence simple avant de lancer le Monte Carlo.
:::

## 8. Pour ton projet pro : comment présenter ce projet

**Le lien avec tes vœux.** Ton objectif est un métier d'ingénieur **modélisation, simulation et quantification des incertitudes**, côté énergie et physique du bâtiment. Ce projet coche les trois mots :
- **modélisation** : un modèle physique (conduction transitoire, échanges convectifs) et un modèle probabiliste de l'entrée (processus stationnaire, spectre) ;
- **simulation** : différences finies en Python, éléments finis dans Abaqus, validés l'un contre l'autre ;
- **incertitudes** : propagation par Monte Carlo, avec la loi de la sortie, un quantile, une probabilité de dépassement et son erreur.

Dans une lettre ou un entretien pour un parcours orienté énergie, thermique ou simulation, il montre que tu sais déjà **poser** une question incertaine, **choisir** un modèle et **vérifier** tes chiffres.

**Une version courte pour ton dossier** (à adapter à ta voix) :

> En autoformation, j'ai suivi le cours *Random Processes* de Johns Hopkins (Coursera) et je l'ai appliqué à un mini-projet de physique du bâtiment : la température extérieure d'été est modélisée comme un processus aléatoire stationnaire, simulée à partir de sa densité spectrale, puis propagée à travers un mur en béton par un calcul transitoire (différences finies en Python et éléments finis sous Abaqus, piloté par script). Le Monte Carlo montre que le pic de température de paroi dépasse de 1,4 °C celui obtenu avec une journée type, alors que la durée moyenne d'inconfort est inchangée ; le calcul spectral prédit la dispersion obtenue à 1 % près.

N'écris « sous Abaqus » que si tu as vraiment lancé la partie 7. Et puisque tu ne passes pas le certificat, écris « suivi », jamais « obtenu ».

**« Comment un étudiant de 2A connaît-il un spectre ? »** Réponse honnête et solide :
1. **Les maths que tu as déjà** : les séries de Fourier (un signal périodique = une somme de sinus) et la transformée de Fourier, son prolongement aux signaux non périodiques (fiche 8). C'est du programme de maths classique.
2. **Le cours en ligne** : la densité spectrale, Wiener–Khinchin, l'estimation et la simulation viennent du cours *Random Processes* de Johns Hopkins que tu as suivi (fiches 9 à 12).
3. **L'usage** : tu ne l'as pas seulement lu, tu t'en es servi pour **fabriquer** une météo, et tu l'as **vérifié** (corrélation retrouvée, σ de sortie prédit à 0,98 contre 0,97 mesuré).

**Ton explication orale en 30 secondes** : « Un signal aléatoire comme la température, c'est une somme de variations lentes et rapides. Le spectre dit combien de variance porte chaque vitesse de variation. Un mur laisse passer les lentes et bloque les rapides : en multipliant le spectre de la météo par la réponse du mur, j'obtiens directement la dispersion de la température intérieure, et le Monte Carlo confirme. »

**Trois questions qu'on peut te poser**, et les réponses :
- *Pourquoi un processus stationnaire, alors qu'il fait plus chaud en juillet qu'en juin ?* Sur une semaine, après avoir retiré le cycle jour/nuit, la fluctuation est raisonnablement stationnaire ; sur une saison, il faudrait une moyenne qui varie lentement.
- *Pourquoi gaussien ?* C'est l'hypothèse la plus simple, entièrement décrite par le spectre. Des données réelles peuvent avoir une asymétrie (fiche 2) : on passerait alors par une transformation (fiche 12, Nataf de la fiche 5).
- *D'où viennent σ = 3 °C et 1/a = 6 h ?* Ce sont des ordres de grandeur choisis pour l'exercice ; avec des mesures d'une station, on les estimerait par périodogrammes moyennés (fiche 11).

## Vérification des connaissances

:::qcm Mini-projet : le mur et la météo aléatoire
1. Dans `meteo.py`, où se trouve l'aléa d'une semaine simulée ?
a) Dans les amplitudes A_k
b) Dans les phases φ_k
c) Dans le choix de ω_max
d) Dans le cycle jour/nuit
= b · Les amplitudes sont fixées par le spectre ; seules les phases, tirées uniformément sur [0, 2π], changent d'une réalisation à l'autre.
2. Pourquoi Δω = 2π/(2 × 240 h) ?
a) Pour capturer 99 % de la variance
b) Pour que le signal simulé ne se répète pas pendant les 240 h
c) Pour respecter Nyquist
d) Pour que la moyenne soit nulle
= b · Une somme de cosinus aux multiples de Δω est périodique de période 2π/Δω = 480 h, plus longue que la durée simulée.
3. Une seule réalisation de 10 jours donne une moyenne de −0,8 °C au lieu de 0. Qu'en conclure ?
a) Le code est faux
b) Le processus n'est pas stationnaire
c) Rien d'anormal : la moyenne temporelle sur 240 h a un écart-type d'environ 0,7 °C, car θ = 12 h n'est pas négligeable devant 240 h
d) Il faut augmenter K
= c · Ergodicité : la moyenne temporelle ne converge vers la moyenne d'ensemble que si T ≫ θ ; son écart-type vaut environ √(σ²θ/T).
4. Le cycle de 24 h arrive sur la face intérieure multiplié par environ 0,26, une oscillation de 3 h par moins de 0,01. Comment s'appelle ce comportement ?
a) Filtre passe-haut
b) Filtre passe-bas
c) Résonance
d) Bruit blanc
= b · Les variations rapides sont absorbées par la masse du béton, les lentes traversent.
5. Avec une météo aléatoire de même moyenne que la journée type, le pic hebdomadaire de T_si passe de 26,4 °C à 27,9 °C en moyenne, mais les heures au-dessus de 26 °C restent à 41 h. Pourquoi ?
a) Le Monte Carlo n'a pas convergé
b) L'aléa ne change pas les moyennes mais élargit les extrêmes ; le pic est un maximum
c) Le mur amplifie l'aléa
d) Le cycle jour/nuit est mal modélisé
= b · Les heures au-dessus d'un seuil proche de la moyenne dépendent surtout du comportement moyen ; un maximum, lui, profite de toutes les fluctuations favorables.
6. Comment prédire l'écart-type de la partie aléatoire de T_si sans simulation ?
a) σ_sortie = σ × |H(0)|
b) σ_sortie² = ∫ |H(ω)|² S_XX(ω) dω
c) σ_sortie = σ × |H(2π/24)|
d) Impossible sans Monte Carlo
= b · Système linéaire : S_sortie = |H|²S_entrée, et la variance est l'aire sous le spectre (fiche 9). Résultat 0,98 °C, contre 0,97 °C par Monte Carlo.
7. Dans la partie Abaqus, quel est le rôle de l'amplitude tabulée TEXT ?
a) Elle donne la conductivité du béton
b) Elle fait varier dans le temps la température de l'air extérieur dans la condition d'échange *Sfilm
c) Elle fixe le pas de temps
d) Elle définit la température initiale
= b · La température de référence 1 est multipliée par l'amplitude, qui contient la météo simulée en °C, instant par instant.
8. Pourquoi comparer Abaqus au code Python avant le Monte Carlo ?
a) Parce qu'Abaqus est moins précis
b) Pour valider le modèle éléments finis sur un cas où l'on connaît la réponse, avant de lui faire confiance sur N calculs
c) Parce que Python est plus rapide
d) Ce n'est pas utile
= b · Une erreur de condition aux limites ou d'unité passerait inaperçue dans une loi de sortie ; la comparaison sur une réalisation la révèle.
:::
