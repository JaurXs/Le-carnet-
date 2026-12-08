# Magnétisme dans la matière
*Fiche QCM — Smart Devices (C. Feuillet-Palma : « Magnetism and its applications », 45 diapos, et diapos 51 à 60 du cours « Ondes EM »)*

:::box
**Mode d'emploi (1 h 15).** Lis la fiche (35 min), fais le QCM sans la fiche (20 min), corrige et note tes erreurs (15 min).
**Règle du QCM :** chaque case est un vrai/faux indépendant.
**Légende.** [SLIDES] écrit sur les transparents : « M 12 » renvoie à la page 12 du cours de magnétisme, « O 53 » à la diapo 53 du cours « Ondes EM ». [EXPLICATION] un point des slides que je développe, ou ma lecture d'une figure. [AJOUT] hors slides.
**Ce qui a changé.** Avec ton cours de magnétisme, presque tout ce qui venait de ton doc de compréhension est maintenant vérifié sur les transparents.
:::

## 1. Décrire un matériau magnétique [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Le chapitre sur les ondes a traité la réponse **électrique** de la matière (\(\mathbf P\), \(\varepsilon_r\)). Ici, sa réponse **magnétique**. On commence par le vocabulaire : aimantation \(\mathbf M\), susceptibilité \(\chi\), et les grandes familles (dia, para, ferro…) que la suite du chapitre va expliquer une à une.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- \(\mathbf B=\mu_0(\mathbf H+\mathbf M)\), \(\chi=M/H\) sans dimension, \(\mu_r=1+\chi\).
- Dia \(\sim-10^{-5}\) (constant) ; para \(>0\) (baisse avec \(T\)) ; Pauli (constant) ; ferro très grand ; antiferro monte jusqu'au point de Néel ; supra \(-1\).
:::

(M 5, M 6, O 53)
\[ \mathbf{B} = \mu\mathbf{H} = \mu_0\mathbf{H} + \mu_0\mathbf{M}, \qquad \chi = \frac{M}{H} = \frac{\partial M}{\partial H}, \qquad \mu = \mu_0(1 + \chi), \qquad \mu_r = 1 + \chi \]
\(\mathbf{B}\) : densité de flux (T) ; \(\mathbf{H}\) : champ magnétique (A/m), « induit par le champ » appliqué ; \(\mathbf{M}\) : aimantation (A/m), « induite par l'échantillon » ; \(\chi\) : susceptibilité, **sans dimension** (O 53). Deux complications citées (M 5) : la **non-linéarité** et l'**anisotropie**.

**Tableau du cours de magnétisme (M 6) :**

| Comportement | \(\chi\) typique | Quand \(T\) augmente | Dépend du champ ? |
|---|---|---|---|
| diamagnétisme | \(-8\cdot10^{-6}\) (Cu) | ne change pas | non |
| paramagnétisme | | diminue | non |
| paramagnétisme de Pauli | \(8{,}3\cdot10^{-4}\) (Mn) | ne change pas | non |
| ferromagnétisme | \(5\cdot10^3\) (Fe) | diminue | oui |
| antiferromagnétisme | 0 à \(10^{-2}\) | augmente | (oui) |

**Exemples des diapos « Ondes EM » (O 51, O 53) :** dia : Bi (\(-16{,}6\cdot10^{-5}\)), diamant, Cu (\(-1{,}6\cdot10^{-5}\)), Pb, eau (\(-0{,}91\cdot10^{-5}\)), Ag ; para : Al (\(2{,}2\cdot10^{-5}\)), CaO, Ca, O_{2} liquide, FeCl_{2}, Pt ; ferro : Fe, Ni, Co, PdNi, Fe_{2}O_{3}, avec \(50 < \chi_m(H) < 10^6\). Le ferro garde une **aimantation rémanente** à \(B = 0\) ; para et dia ont une aimantation nulle à \(B = 0\).

[EXPLICATION] Le cuivre vaut \(-8\cdot10^{-6}\) dans un cours et \(-1{,}6\cdot10^{-5}\) dans l'autre : retiens l'ordre de grandeur \(\sim -10^{-5}\). Le supraconducteur est le cas extrême, \(\chi = -1\).

**Courbes \(\chi(T)\) de M 6 :** paramagnétique et ferromagnétique au-dessus du point de Curie décroissent ; l'antiferromagnétique monte jusqu'au **point de Néel** puis décroît.

[[sim:invchi]]

## 2. Qui porte le magnétisme ? L'électron [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 1 a classé les matériaux d'après leur \(\chi\). Pour comprendre d'où vient ce \(\chi\), il faut savoir **qui porte** le moment magnétique : l'électron, par son orbite et par son spin. On introduit le magnéton de Bohr \(\mu_B\), l'unité de moment qui sert dans tout le chapitre.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Les électrons portent le magnétisme. \(\mu_B=e\hbar/2m=9{,}274\cdot10^{-24}\) J/T.
- Orbite : \(g=1\). Spin : \(g\approx2\). Le proton est ~2000 fois plus faible.
- \(\mu_B\times1\) T ≈ 0,67 K : le paramagnétisme est faible à 300 K.
:::

(M 8, M 10, O 52)
- Les électrons sont la source principale ; les nucléons contribuent très peu (mais assez pour la RMN).
- **Moment orbital** (électron qui tourne autour du noyau) : \(\boldsymbol{\mu}_L = -\mu_B\mathbf{L}/\hbar\), avec le **magnéton de Bohr** \(\mu_B = e\hbar/2m = 9{,}274\cdot10^{-24}\) J/T.
- **Moment de spin** (grandeur quantique intrinsèque, spin 1/2, matrices de Pauli) : \(\boldsymbol{\mu}_s = -g\mu_B\mathbf{s}\) avec le **facteur de Landé** \(g_s = 2{,}0023\ldots\), soit \(\boldsymbol{\mu}_s \approx -2\mu_B\mathbf{s}\), projection \(\mp\mu_B\).
- Proton : \(g_p = 5{,}585\), \(\mu_p = e\hbar/2m_p \approx \mu_B/2000\).
- L'aimantation \(\mathbf{M}\) équivaut à des **courants « fictifs »** (O 52) ; \(\mathbf{j}_M = \mathbf{rot}\,\mathbf{M}\) (cours ondes).

[EXPLICATION] Ordre de grandeur clé : \(\mu_B \times (1\ \text{T})/k_B \approx 0{,}67\) K. Un tesla donne à un électron moins d'un kelvin d'énergie : c'est pourquoi le paramagnétisme est si faible à 300 K.

[[sim:sbohr]]


## 3. Le moment d'un atome [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
On connaît le moment d'**un électron** (partie 2). Un atome en contient plusieurs : comment leurs moments se combinent-ils ? Les règles de Hund et le facteur de Landé \(g_J\) donnent le moment total de l'atome, et expliquent pourquoi certains atomes sont magnétiques et d'autres non.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- \(\mathbf J=\mathbf L+\mathbf S\), \(2J+1\) valeurs de \(M_J\), règles de Hund (Fe : \(^5D_4\)), facteur \(g_J\) de Landé.
- Couches pleines : moment nul. 79 atomes sur 103 sont magnétiques.
:::

(M 11, M 12)
- **Couplage spin-orbite** : \(\mathbf{J} = \mathbf{L} + \mathbf{S}\), \(|L - S| \le J \le L + S\), \(M_J = -J, \ldots, +J\) (\(2J + 1\) valeurs).
- Atomes à plusieurs électrons : \(\mathbf{L} = \sum\mathbf{L}_i\), \(\mathbf{S} = \sum\mathbf{S}_i\), remplis selon les **règles de Hund**. Exemple du cours : **Fe** (4s^{2}3d^{6}) donne le terme \(^5D_4\).
- Moment total : \(\boldsymbol{\mu}_\text{tot} = -\mu_B(\mathbf{L} + 2\mathbf{S})/\hbar\), projeté sur \(\mathbf{J}\) : \(\boldsymbol{\mu}_J = -g_J\mu_B\mathbf{J}/\hbar\) avec
\[ g_J = 1 + \frac{J(J+1) + S(S+1) - L(L+1)}{2J(J+1)} \]
- **79 atomes sur 103** sont magnétiques (couche incomplète).

[EXPLICATION] Les couches pleines ont un moment nul (tout se compense) : seules les couches incomplètes comptent.

[[sim:shund]]


## 4. Un atome dans un champ [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
On a le moment d'un atome (partie 3). On le place maintenant dans un champ \(B\) : ses niveaux d'énergie se séparent (effet Zeeman), ce qui pousse le moment à s'aligner. On voit aussi la réponse diamagnétique, présente dans tous les atomes. Ce sont les deux briques des paramagnétismes de la partie 5.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Terme Zeeman (paramagnétique) : favorise l'alignement, exige \(L\) ou \(S\ne0\), \(E=\mu_Bg_JM_JB\).
- Terme diamagnétique : toujours présent, moment opposé au champ, mais bien plus faible : masqué dès qu'il y a un moment permanent.
:::

(M 13, O 54) \(H = (\mathbf{p} - q\mathbf{A})^2/2m + V(r)\) se décompose en trois termes :
- \(H_1 = \frac{g_J\mu_B}{\hbar}\mathbf{J}\cdot\mathbf{B} = -\boldsymbol{\mu}_J\cdot\mathbf{B}\) : **terme Zeeman**, paramagnétique, il **favorise l'alignement** avec le champ ; il **nécessite \(L\) ou \(S\) non nul** ;
- \(H_2 = \frac{e^2B^2}{8m}R_\perp^2\) : **terme diamagnétique**, **toujours présent**, donne \(\langle\mu_z\rangle = -\frac{q^2\langle\rho^2\rangle}{4m}B\) (moment opposé au champ) ;
- \(H_2 \ll H_1\) : le diamagnétisme est masqué dès qu'il y a un moment permanent.

**Valeurs propres du terme Zeeman (M 17) :** \(E_n = \mu_B g_J M_J B\), \(M_J = -J \ldots +J\) : **\(2J + 1\) valeurs**.

[[sim:zeeman]]

## 5. Moments sans interaction : les paramagnétismes [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Un seul atome dans un champ (partie 4), c'est réglé. On passe à un **grand nombre** d'atomes, en supposant qu'ils ne se parlent pas. L'agitation thermique s'oppose à l'alignement : c'est Boltzmann qui tranche, d'où la loi de Curie. On voit aussi le cas des électrons de conduction (paramagnétisme de Pauli).
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Curie : Boltzmann sur les \(2J+1\) niveaux → fonction de Brillouin, saturation à fort champ, \(\chi\propto1/T\) à faible champ.
- Pauli : seuls les électrons proches de \(E_F\) se retournent ⇒ \(\chi\) faible et indépendant de \(T\).
:::

**Curie (M 17 à M 19).** L'agitation thermique peuple les \(2J + 1\) niveaux selon Boltzmann. \(F = -k_BT\ln Z\), \(M = -\frac{N}{V}\frac{\partial F}{\partial B}\), d'où
\[ M = \frac{N}{V}g_J\mu_B J\,B_J(y), \qquad y = \frac{g_J\mu_B JB}{k_BT} \]
- \(B_J\) : **fonction de Brillouin** ; valeur de **saturation** \(M_s = \frac{N}{V}g_J\mu_B J\) ; limite \(J \to \infty\) : **fonction de Langevin**, résultat classique.
- Petit \(y\) (\(k_BT \gg g\mu_BB\)) : \(B_J(y) \simeq \frac{J+1}{3J}y\), d'où la **loi de Curie**
\[ \chi = \frac{\mu_0}{3}\frac{N}{V}\frac{\mu_B^2p^2}{k_BT} \propto \frac{1}{T}, \qquad p = g_J[J(J+1)]^{1/2} \]

[[sim:brillouin]]

**Pauli (M 20).** Électrons libres, chacun un spin 1/2 et un moment \(\mu_B\) : \(E_\pm = E_\text{cin} \pm \mu_BB\) avec \(\mu_BB \ll E_\text{cin}\). L'aimantation est la différence de population des deux spins :
\[ M_z = \mu_B^2 g(E_F)B, \qquad \chi_\text{Pauli} = \mu_0\mu_B^2g(E_F) = \frac{3}{2}\mu_0 n\frac{\mu_B^2}{E_F} \]
[EXPLICATION] Seuls les électrons proches de \(E_F\) peuvent se retourner (principe de Pauli) : \(\chi_\text{Pauli}\) est faible et **indépendant de \(T\)**.

[[sim:spauli]]


## 6. L'ordre ferromagnétique [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 5 supposait des moments indépendants : sans champ, pas d'aimantation. Pourtant le fer est aimanté tout seul. Il faut donc une **interaction** entre moments qui les aligne : l'échange, d'origine quantique. C'est elle qui donne l'ordre ferro (ou antiferro) sous la température de Curie, décrit ici avec le champ moléculaire de Weiss.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Sous \(T_c\) : aimantation spontanée. L'interaction dipolaire est trop faible (\(T_c\sim0{,}1\) K) : c'est l'échange.
- Échange = électrostatique + Pauli. \(\mathcal H=-J\mathbf S_1\cdot\mathbf S_2\) : \(J>0\) ferro (Fe, Co, Ni), \(J<0\) antiferro (Mn, Cr).
- Weiss : \(B_{\text{eff}}=B+\lambda M\) ; au-dessus de \(T_c\), Curie-Weiss \(\chi=C/(T-\theta)\). Le champ interne du fer (~1000 T) est effectif.
:::

**Susceptibilité qui diverge (M 21, M 22).** Dans EuO, \(\chi = 1/(T - T_c)\) diverge à une température non nulle, la **température de Curie** \(T_c\) ; en dessous, **aimantation spontanée**.

**Pourquoi pas l'interaction dipolaire (O 58, M 23).** \(E_\text{int} \sim n\frac{\mu_0}{4\pi}\mu_B^2\) donne \(T_c \sim 0{,}1\) K : beaucoup trop faible.

**L'échange (M 23 à M 26, O 58).** Origine **électrostatique + principe de Pauli**. Molécule H_{2} : deux configurations de spin, **singulet** \(S = 0\) et **triplet** \(S = 1\). La fonction d'onde totale (espace × spin) doit changer de signe quand on permute deux électrons : singulet → partie d'espace **symétrique**, triplet → partie d'espace **antisymétrique**. L'écart d'énergie \(E_s - E_t\) est l'**énergie d'échange** ; dans H_{2}, le **singulet est plus bas**.
- Image de O 58 : \(S = 1\) → spins « éloignés » (Pauli) → répulsion \(\langle e^2/r_{12}\rangle\) faible ; \(S = 0\) → spins proches possibles → répulsion forte.
- Hamiltonien de **Heisenberg** : \(\mathcal{H} = -J\,\mathbf{S}_1\cdot\mathbf{S}_2\), avec \(\mathbf{S}_1\cdot\mathbf{S}_2 = -3/4\) (singulet) et \(+1/4\) (triplet). **\(J > 0\) : spins alignés, ferromagnétique ; \(J < 0\) : anti-alignés, antiferromagnétique.**
- Courbe de \(J\) (O 59) : Fe, Co, Ni ont \(J > 0\) ; Mn, Cr ont \(J < 0\).

[[sim:sechange]]


**Champ moyen de Weiss (M 27 à M 29).** Chaque spin voit le champ moyen de ses \(\nu\) voisins. On résout comme pour les spins libres, mais avec \(B_\text{eff} = B + \lambda M\) : l'aimantation est une fonction de Brillouin de \(y\), et une **solution non nulle existe même à \(B = 0\)** en dessous de \(T_c\).

[[sim:weiss]]

**Ordres de grandeur pour le fer (M 30) :** \(S = 1\), \(g = 2\), \(T_c \approx 1000\) K, \(M_s = 1700\) G. Champ interne **énorme** : \((B_\text{int})_\text{Fe} \sim 10^7\) G \(= 10^3\) T, alors qu'aucun champ réel de 1000 T n'existe dans le métal. Constante d'échange : \(J = \frac{3k_BT_c}{\nu S(S+1)} \sim k_BT_c/10 \sim 14\) meV.

| | \(M_s\) à 300 K (G) | \(M_s\) à 0 K (G) | \(n_B\) (0 K) | \(T_c\) (K) |
|---|---|---|---|---|
| Fe | 1707 | 1740 | 2,22 | 1043 |
| Co | 1400 | 1446 | 1,72 | 1388 |
| Ni | 485 | 510 | 0,606 | 627 |
| Gd | — | 2060 | 7,63 | 292 |
| Dy | — | 2920 | 10,2 | 88 |

(M 30) \(n_B\) : nombre de magnétons de Bohr par unité de formule.

**Au-dessus de \(T_c\) (M 31, O 57)** : comportement paramagnétique, \(\chi = C/(T - \theta)\) (**Curie-Weiss**). Le fer se désaimante quand \(T > 1043\) K : rupture de l'ordre ferromagnétique.

## 7. Domaines, parois, anisotropie, hystérésis [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 6 explique pourquoi les moments s'alignent. Mais un morceau de fer n'est pas forcément aimanté : il se découpe en **domaines**. On voit pourquoi, ce qu'est une paroi entre domaines, le rôle de l'anisotropie, et comment tout cela donne le **cycle d'hystérésis** qu'on mesure dans un aimant ou un transformateur.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Cycle : saturation \(M_s\), rémanence \(M_r\), champ coercitif \(H_c\). Pertes = aire du cycle.
- Domaines : réduisent l'énergie du champ de fuite. Paroi de Bloch : échange ⇒ épaisse, anisotropie ⇒ mince (~300 spins pour le fer).
- Doux (\(H_c\) petit) : moteurs, transformateurs. Dur (\(H_c\) grand) : aimants, enregistrement.
:::

**Cycle (M 33, O 55).** En partant de \(H = 0\) et en augmentant \(H\) : **aimantation à saturation** \(M_s\), **aimantation rémanente** \(M_r\) (à \(H = 0\)), **champ coercitif** \(H_c\) (qui annule \(M\)). Mécanismes sur le schéma : **nucléation**, **ancrage** (*pinning*) des parois.

**Origine des domaines (M 35).** Le champ de fuite autour de l'échantillon coûte de l'énergie ; se diviser en domaines la diminue ; il existe une taille minimale des domaines. « Taille = énergie magnétique vs. paroi » (O 55).

[[sim:sdomaines]]


**Anisotropie magnéto-cristalline (M 36).** La courbe d'aimantation dépend de l'orientation cristalline ; effet dû au **couplage spin-orbite** ; l'aimantation spontanée s'aligne sur l'**axe facile** ; énergie
\[ U = k_1\sin^2\theta + k_2\sin^4\theta \]
\(\theta\) : angle avec l'axe c ; \(k_1, k_2\) : constantes d'anisotropie. Fer : axe facile [100], difficile [111] ; cobalt : axe facile [0001].

[[sim:sanisom]]


**Parois de Bloch (M 37, M 38).** Passage d'un domaine à l'autre par une **rotation lente** des spins. Deux spins voisins à l'angle \(\varphi\) coûtent \(\frac12JS^2\varphi^2\) ; tourner de \(\pi\) sur \(N\) spins coûte \(\Delta U_\text{éch} = \frac12 JS^2\pi^2/N\) (l'échange veut \(N\) grand). Mais les spins hors de l'axe facile coûtent de l'anisotropie : \(\sigma_\text{anis} = KNa\) (l'anisotropie veut \(N\) petit). On minimise \(\sigma_p = \sigma_\text{éch} + \sigma_\text{anis}\) :
\[ \sigma_\text{éch} = \frac{JS^2\pi^2}{2Na^2}, \qquad N = \Big(\frac{\pi^2JS^2}{2Ka^3}\Big)^{1/2}, \qquad N \sim 300 \text{ pour le fer} \]
(\(a\) : paramètre de maille.)

[[sim:paroi]]

**Coercivité (M 39, M 40).** Le déplacement des parois est facile ou non selon l'**anisotropie** ; comportement complexe.

**Énergie d'un cycle (M 41, O 56).** \(W = -\oint\mu_0\mathbf{M}\cdot d\mathbf{H}\) (M 41) ou \(W_\text{pertes} = \oint H\,dB\) (O 56) : l'**aire du cycle**.

| | Doux (*soft*) | Dur (*hard*) |
|---|---|---|
| cycle | étroit, \(H_c\) petit | large, \(H_c\) grand |
| pertes | faibles | élevées |
| usage | champs variables : **moteurs, transformateurs** | champs permanents : **enregistrement, aimants** |
| exemples (O 56) | Fe 4 % Si (\(H_c\) = 24 A/m), Mumetal (2,4), ferrite Mn-Zn (16) | acier (4000), Alnico (130 000), Nd_{2}Fe_{14}B (\(1{,}1\cdot10^6\), \(B_r = 1{,}3\) T) |

**Quatre caractéristiques d'un ferro pour les applications (M 42) :** température de Curie, aimantation rémanente, coercivité, perméabilité. Aimants durs (O 60) : moteurs synchrones et de trains, disques durs, drones, éoliennes.

[[sim:hyst]]

:::metier
- **Matériaux doux dans l'énergie.** Les tôles Fe-Si des transformateurs et des alternateurs sont choisies pour leur cycle étroit : les pertes par hystérésis (aire du cycle × fréquence × volume) sont une part importante des pertes d'un transformateur, et un poste clé des bilans énergétiques de réseau.
- **Aimants durs et transition énergétique.** Les aimants Nd-Fe-B des éoliennes et des moteurs de véhicules perdent leur aimantation si la température s'approche trop de \(T_c\) : en simulation, la température de fonctionnement est un paramètre incertain qu'on propage pour vérifier la marge vis-à-vis de la désaimantation.
:::

:::box
**À retenir pour le QCM**
- \(\mathbf{B} = \mu_0(\mathbf{H} + \mathbf{M})\), \(\chi = M/H\) sans dimension, \(\mu_r = 1 + \chi\). Dia \(\sim -10^{-5}\) ; para \(> 0\) ; ferro \(50\)–\(10^6\) ; antiferro 0 à \(10^{-2}\), maximum au point de Néel ; supra \(-1\).
- \(\mu_B = e\hbar/2m = 9{,}274\cdot10^{-24}\) J/T ; \(\mu_L = -\mu_B L/\hbar\) ; \(\mu_s = -g\mu_B s\) avec \(g_s \approx 2\).
- \(J = L + S\), règles de Hund (Fe : \(^5D_4\)), \(g_J\) de Landé ; 79 atomes magnétiques sur 103.
- Zeeman (\(H_1\), paramagnétique, exige \(L\) ou \(S \ne 0\)) \(\gg\) diamagnétique (\(H_2 \propto B^2\), toujours présent). \(E_n = \mu_Bg_JM_JB\) : \(2J + 1\) niveaux.
- Curie : Brillouin, saturation \(M_s = \frac{N}{V}g_J\mu_BJ\), Langevin si \(J \to \infty\), \(\chi \propto p^2/T\), \(p = g_J\sqrt{J(J+1)}\). Pauli : \(\chi = \mu_0\mu_B^2g(E_F)\), constant.
- Échange : électrostatique + Pauli ; H_{2} : singulet plus bas ; \(-J\,\mathbf{S}_1\cdot\mathbf{S}_2\) ; \(J > 0\) ferro (Fe, Co, Ni), \(J < 0\) antiferro (Mn, Cr). Dipolaire : \(T_c \sim 0{,}1\) K.
- Weiss : \(B_\text{eff} = B + \lambda M\), solution \(M \ne 0\) à \(B = 0\) sous \(T_c\) ; fer : \(B_\text{int} \sim 10^3\) T, \(J \sim 14\) meV.
- Anisotropie \(U = k_1\sin^2\theta + k_2\sin^4\theta\) (spin-orbite, axe facile). Paroi : \(N = (\pi^2JS^2/2Ka^3)^{1/2} \sim 300\) spins pour le fer.
- Pertes \(= \oint H\,dB\) = aire. Doux : moteurs, transformateurs ; dur : aimants, enregistrement.
:::

:::box
**Pièges classiques**
- Le diamagnétisme existe *dans tous* les matériaux ; il est seulement masqué quand il y a un moment permanent (\(H_2 \ll H_1\)).
- \(g = 1\) pour l'orbite, \(g \approx 2\) pour le spin.
- \(J > 0 \Rightarrow\) ferro avec la convention \(-J\,\mathbf{S}_1\cdot\mathbf{S}_2\).
- \(\chi\) de l'antiferro **augmente** avec \(T\) jusqu'à \(T_N\) ; celui du para et du ferro (au-dessus de \(T_c\)) **diminue**.
- Curie-Weiss diverge en \(T = T_c\), pas en \(T = 0\).
- L'anisotropie favorise une paroi *mince*, l'échange une paroi *épaisse*.
- Les deux cours ne donnent pas les mêmes \(T_c\) : Co 1404 K (O 57) contre 1388 K (M 30), Ni 631 K contre 627 K. Le fer vaut 1043 K dans les deux.
- Les 1000 T du champ interne du fer sont un champ *effectif* (l'échange), pas un champ magnétique réel.
:::

## QCM d'entraînement — 41 questions

*Sans la fiche, 20 min. Chaque case est un vrai/faux indépendant.*

:::qcm QCM d'entraînement — magnétisme
1. Champs magnétiques :
a) B = µ_{0}(H + M)
b) M : moment magnétique par unité de volume
c) H et M s’expriment en A/m
d) M s’exprime en tesla
= a,b,c · B est en tesla, H et M en A/m.
2. Susceptibilité magnétique :
a) µ_{r} = 1 + χ
b) χ = M/H
c) χ_{m} est sans dimension
d) χ_{m} s’exprime en H/m
= a,b,c · Slide 53 : «χ_{m} est sans dimension».
3. Diamagnétisme :
a) χ < 0
b) n’existe que si l’atome a un moment permanent
c) indépendant de T
d) |χ| ∼ 10^{−5}
= a,c,d · Il est universel : toujours présent, même sans moment permanent.
4. Matériaux diamagnétiques (slides) :
a) eau
b) Al
c) Bi
d) Cu
= a,c,d · Al est paramagnétique (χ = 2,2 · 10^{−5}).
5. Matériaux paramagnétiques (slides) :
a) Pt
b) Bi
c) Al
d) O_{2} liquide
= a,c,d · Bi est le plus diamagnétique du tableau (−16,6 · 10^{−5}).
6. Ferromagnétisme :
a) χ < 0
b) 50 < χ_{m}(H) < 10^{6}
c) Fe, Co, Ni
d) aimantation rémanente à B = 0
= b,c,d · Slides 51 et 53.
7. Supraconducteur :
a) diamagnétique parfait
b) χ = −1
c) B = 0 à l’intérieur
d) χ = +1
= a,b,c · B = 0 ⇒ M = −H.
8. Moment magnétique orbital :
a) vient du mouvement de l’électron autour du noyau
b) facteur g = 2
c) facteur g = 1
d) \(\mu_L = -\frac{\mu_B}{\hbar}L\)
= a,c,d · g ≈ 2, c’est pour le spin.
9. Moment magnétique de spin :
a) projection ±µ_{B}
b) spin de l’électron = 1/2
c) spin de l’électron = 1
d) \(\mu_S = -2\frac{\mu_B}{\hbar}S\)
= a,b,d · Projections ±ħ/2 du spin, donc ∓µ_{B} du moment.
10. Magnéton de Bohr µ_{B} :
a) ≈ 1 J/T
b) ≈ 9,27 · 10^{−24} J/T
c) explique la faiblesse du paramagnétisme à 300 K
d) µ_{B} × 1 T/k_{B} ≈ 0,67 K
= b,c,d · 1 T donne à un électron moins d’1 K d’énergie.
11. Moment d’un atome :
a) les couches pleines ont un moment nul
b) Mn^{2+} (3d^{5}) : S = 5/2, L = 0
c) les règles de Hund donnent S, L, J
d) les couches pleines dominent le moment
= a,b,c · Seules les couches incomplètes comptent.
12. Effet Zeeman :
a) fusionne les orbitales
b) sépare les niveaux en 2J + 1 énergies
c) favorise l’alignement du moment
d) E = g_{J}µ_{B}M_{J}B
= b,c,d · Le champ lève la dégénérescence.
13. Hamiltonien sous champ (slide 54) :
a) le terme paramagnétique est toujours présent
b) terme paramagnétique \(\frac{\mu_B}{\hbar}B(L_z + 2S_z)\)
c) le terme paramagnétique exige L ou S non nul
d) le terme diamagnétique \(\frac{q^2B^2\rho^2}{8m}\) est toujours présent
= b,c,d · Le diamagnétisme est universel, pas le paramagnétisme.
14. Loi de Curie :
a) χ ∝ T
b) concerne les moments localisés indépendants
c) C ∝ n p^{2}, \(p = g_J\sqrt{J(J+1)}\)
d) χ = C/T
= b,c,d · L’agitation thermique désaligne les moments.
15. Fonction de Brillouin :
a) saturation à fort champ et basse T
b) M = M_{s} B_{J}(y) avec y ∝ B/T
c) J → ∞ : fonction de Langevin
d) décrit les électrons libres d’un métal
= a,b,c · Les électrons libres, c’est Pauli.
16. Paramagnétisme de Pauli :
a) χ ∝ 1/T
b) électrons libres d’un métal
c) indépendant de T
d) seuls les électrons proches de E_{F} répondent
= b,c,d · χ_{Pauli} = µ_{0}µ_{B}^{2}g(E_{F}).
17. Interaction dipolaire entre moments :
a) trop faible pour expliquer le fer
b) explique T_{c} = 1043 K pour le fer
c) donnerait T_{c} ∼ 0,1 K
d) énergie de l’ordre du µeV
= a,c,d · Slide 58 : l’origine est ailleurs, dans l’échange.
18. Interaction d’échange :
a) J > 0 : ferromagnétisme
b) J > 0 : antiferromagnétisme
c) E_{12} = −J S_{1} · S_{2}
d) principe de Pauli + répulsion électrostatique
= a,c,d · J > 0 favorise les spins parallèles.
19. Échange, image de la slide 58 :
a) l’échange est une interaction dipolaire
b) S = 1 : électrons éloignés (Pauli)
c) S = 0 : électrons proches possible
d) S = 1 : répulsion ⟨e^{2}/r_{12}⟩plus faible
= b,c,d · C’est de l’électrostatique «déguisée».
20. Courbe de J selon les métaux (slide 59) :
a) Mn, Cr : J < 0, antiferromagnétiques
b) antiferro : ⟨M⟩ ≠ 0
c) ferro : ⟨M⟩ ≠ 0
d) Fe, Co, Ni : J > 0, ferromagnétiques
= a,c,d · Antiferro : moments alternés, total nul.
21. Champ moyen de Weiss :
a) prédit M = 0 à toute température
b) prédit une transition à T_{c}
c) chaque spin voit le champ moyen de ses voisins
d) B_{eff} = B + λM
= b,c,d · Solution M ≠ 0 en champ nul sous T_{c}.
22. Au-dessus de T_{c} :
a) loi de Curie-Weiss χ = C/(T − θ)
b) ferro : 1/χ coupe l’axe en T_{c} > 0
c) le matériau est paramagnétique
d) χ diverge en T = 0
= a,b,c · χ diverge en T = T_{c}.
23. Températures de Curie (slide 57) :
a) Co : 1404 K
b) Ni : 631 K
c) Fe : 1043 K
d) Fe : 300 K
= a,b,c · Au-delà, désaimantation.
24. Transition ferro → para :
a) changement chimique
b) rupture de l’ordre ferromagnétique
c) transition à T_{c}
d) transition d’ordre
= b,c,d · Rien ne change chimiquement.
25. Domaines magnétiques :
a) existent pour augmenter l’énergie
b) réduisent l’énergie du champ de fuite
c) chaque domaine est aimanté à M_{s}
d) séparés par des parois de Bloch
= b,c,d · Ils minimisent l’énergie totale.
26. Paroi de domaine :
a) l’anisotropie vient du couplage spin-orbite
b) l’échange favorise une paroi épaisse
c) compromis entre échange et anisotropie
d) l’anisotropie favorise une paroi épaisse
= a,b,c · L’anisotropie veut une paroi mince.
27. Cycle d’hystérésis :
a) pertes indépendantes du matériau
b) M_{r} : aimantation à H = 0
c) pertes = \(\oint H\,dB\) (aire du cycle)
d) H_{c} : champ qui annule M
= b,c,d · Slide 56.
28. Mécanismes dans le cycle :
a) déplacement des parois puis rotation
b) ancrage (pinning) des parois sur les défauts
c) fusion du matériau
d) nucléation de domaines
= a,b,d · Slide 55.
29. Doux et durs :
a) dur : H_{c} élevé (Nd_{2}Fe_{14}B 1,1 · 10^{6} A/m)
b) doux : pour les transformateurs
c) doux : H_{c} faible (Mumetal 2,4 A/m)
d) dur : pour les transformateurs
= a,b,c · Doux = pertes faibles ; dur = aimants permanents.
30. Applications des aimants durs (slide 60) :
a) éoliennes
b) moteurs synchrones (trains)
c) disques durs et drones
d) noyaux de transformateurs
= a,b,c · Un noyau de transformateur doit être doux.
31. Signature en température (1/χ en fonction de T) :
a) paramagnétique : droite passant par l’origine
b) antiferro : coupe l’axe à une T négative
c) Pauli : droite passant par l’origine
d) ferro au-dessus de T_{c} : coupe l’axe en T_{c} > 0
= a,b,d · Pauli : χ constant, donc 1/χ horizontal.
## Questions sur le cours de magnétisme
32. Le magnéton de Bohr :
a) µ_{B} = eħ/2m
b) vaut 9,274·10^{−24} J/T
c) µ_{p} ≈ µ_{B}/2000 pour le proton
d) vaut 1 J/T
= a, b, c · [SLIDES] M 8 et M 10.
33. Règles de Hund et couplage spin-orbite :
a) J = L + S
b) |L − S| ≤ J ≤ L + S
c) le fer (3d^{6}) donne le terme ⁵D₄
d) les couches pleines dominent le moment
= a, b, c · [SLIDES] M 11 : les couches pleines ont un moment nul.
34. Sur la diapo M 6, quand T augmente, χ…
a) du diamagnétique ne change pas
b) du paramagnétique diminue
c) de l'antiferromagnétique augmente (jusqu'à T_{N})
d) de Pauli augmente
= a, b, c · [SLIDES] Pauli : ne change pas.
35. Hamiltonien d'un atome dans un champ (M 13) :
a) H₁ : terme Zeeman
b) H₂ = e^{2}B^{2}R_{⊥}^{2}/8m : terme diamagnétique
c) H₂ ≪ H₁
d) H₂ ≫ H₁
= a, b, c · [SLIDES]
36. Molécule H₂ (M 23 à M 25) :
a) singulet S = 0, triplet S = 1
b) S₁·S₂ = −3/4 pour le singulet
c) le singulet est plus bas en énergie
d) l'échange a une origine dipolaire magnétique
= a, b, c · [SLIDES] Origine électrostatique + Pauli.
37. Pour le fer (M 30) :
a) B_{int} ∼ 10^{3} T
b) J ∼ 14 meV
c) T_{c} = 1043 K
d) M_{s} ≈ 1700 G
= a, b, c, d · [SLIDES]
38. Anisotropie magnéto-cristalline (M 36) :
a) U = k₁sin^{2}θ + k₂sin^{4}θ
b) due au couplage spin-orbite
c) l'aimantation spontanée suit l'axe facile
d) indépendante de l'orientation cristalline
= a, b, c · [SLIDES]
39. Paroi de Bloch (M 37-38) :
a) N ∼ 300 spins pour le fer
b) le coût d'échange varie en 1/N
c) le coût d'anisotropie varie en N
d) N = (π^{2}JS^{2}/2Ka^{3})^{1/2}
= a, b, c, d · [SLIDES]
40. Les quatre caractéristiques d'un ferro pour les applications (M 42) :
a) température de Curie
b) aimantation rémanente
c) coercivité
d) masse volumique
= a, b, c · [SLIDES] La quatrième est la perméabilité.
41. Susceptibilité de Pauli (M 20) :
a) χ = µ₀µ_{B}^{2}g(E_{F})
b) χ = (3/2)µ₀nµ_{B}^{2}/E_{F}
c) vient d'une différence de population des deux spins
d) χ ∝ 1/T
= a, b, c · [SLIDES]
:::
