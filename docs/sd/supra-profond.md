# Supraconductivité : comprendre en profondeur

*Smart Devices · doc profond · à lire après la fiche « Supraconductivité et électrodynamique des supraconducteurs »*

:::box
**Où on va**

[AJOUT] La fiche donne les faits (résistance nulle, Meissner, flux quantifié), les trois théories (London, Ginzburg-Landau, BCS) et les dispositifs (résonateurs, RPE, détecteurs). Ce doc répond aux **pourquoi** : pourquoi Meissner est plus que « résistance nulle », d'où vient le postulat de London, pourquoi \(\lambda_L\) est la même longueur que l'écran d'un métal sous sa fréquence plasma, pourquoi un courant ne s'arrête jamais, pourquoi le flux vient par paquets de \(h/2e\), pourquoi les électrons s'attirent, et pourquoi les supraconducteurs font les meilleurs résonateurs et détecteurs.

Une seule idée relie tout : **tous les électrons appariés partagent une seule fonction d'onde \(\psi = |\psi|e^{i\varphi}\), avec une phase rigide**. Elle donne Meissner, la quantification, Josephson et la persistance du courant. Les trois docs profonds précédents reviennent souvent (Drude, Weiss, Aharonov-Bohm, lignes) : c'est voulu. Tout ce qui n'est pas sur tes slides est marqué [AJOUT].
:::

## 1. Meissner : un état d'équilibre qui a un prix

:::box
**Où on va**
La fiche dit : un conducteur parfait fige le champ, un supraconducteur l'expulse. On en tire la conséquence thermodynamique : expulser le champ coûte de l'énergie, et le champ critique mesure exactement ce que le supraconducteur gagne à exister.
:::

[AJOUT] Puisque l'état supraconducteur (avec \(B = 0\) dedans) est un **état d'équilibre**, on peut comparer des énergies libres. Expulser un champ \(B\) d'un volume coûte l'énergie magnétique \(B^2/2\mu_0\) par m³. Le supraconducteur, lui, gagne l'**énergie de condensation** \(f_n - f_s\) en passant à l'état supraconducteur. Tant que le gain est plus grand que le coût, il expulse ; au-delà, il redevient normal. D'où la définition du champ critique thermodynamique :
\[ f_n - f_s = \frac{B_c^2}{2\mu_0}. \]
Aluminium (\(B_c \approx 10{,}5\) mT) : 44 J/m³. Niobium (\(B_c \approx 0{,}2\) T) : \(1{,}6\cdot10^4\) J/m³.

**C'est minuscule.** Rapporté à chaque électron de conduction de l'aluminium (\(n \approx 1{,}8\cdot10^{29}\) m⁻³), cela fait \(\sim 1{,}5\cdot10^{-9}\) eV, alors que \(k_BT_c \approx 10^{-4}\) eV. Explication (BCS, § 6) : seuls les électrons à moins de \(\sim\Delta\) du niveau de Fermi participent, une fraction \(\Delta/E_F\), et chacun gagne \(\sim\Delta\). Le gain est \(\sim n\Delta^2/E_F\) : avec \(\Delta = 0{,}18\) meV et \(E_F = 11{,}7\) eV, \(\frac34\Delta^2/E_F \approx 2\cdot10^{-9}\) eV par électron. Même ordre de grandeur.

:::box
**À retenir**
- Meissner = équilibre ⇒ on compare des énergies : \(f_n - f_s = B_c^2/2\mu_0\).
- Énergie de condensation très faible par électron (\(\sim\Delta^2/E_F\)) : seuls les électrons près de \(E_F\) s'apparient.
:::

## 2. London : d'où vient le postulat, et pourquoi \(\lambda_L = c/\omega_p\)

:::box
**Où on va**
La fiche dérive \(\lambda_L\) en posant « la constante est nulle ». Sans ce postulat, on n'a qu'un conducteur parfait. On voit d'où il vient (la phase unique), puis on découvre que \(\lambda_L\) est exactement la longueur sur laquelle un métal écrante une onde sous sa fréquence plasma (doc « Ondes », § 9).
:::

[AJOUT] **D'où vient le postulat.** Pour une particule de charge \(q\), la vitesse est liée à la phase de son onde par \(m\mathbf v = \hbar\nabla\varphi - q\mathbf A\). Pour un électron seul dans un métal normal, cela ne contraint rien : il y a \(10^{23}\) phases indépendantes. Dans un supraconducteur, **toutes les paires** (charge \(-2e\), masse \(2m\)) ont **la même** phase \(\varphi\). Dans un échantillon simplement connexe au repos, on peut prendre \(\nabla\varphi = 0\) partout ; alors \(2m\mathbf v_s = 2e\mathbf A\), et avec \(\mathbf j_s = -n_se\mathbf v_s\) :
\[ \mathbf j_s = -\frac{n_se^2}{m}\mathbf A \quad\Rightarrow\quad \mathbf{rot}\,\mathbf j_s = -\frac{n_se^2}{m}\mathbf B. \]
C'est l'équation de London, **avec** la constante nulle. Le postulat n'est autre que la rigidité de la phase commune.

**\(\lambda_L = c/\omega_p\).** Avec \(\omega_p^2 = n_se^2/(m\varepsilon_0)\) et \(c^2 = 1/(\mu_0\varepsilon_0)\) :
\[ \frac{c^2}{\omega_p^2} = \frac{m}{\mu_0 n_se^2} = \lambda_L^2. \]
Ce n'est pas une coïncidence : le superfluide est un gaz de Drude **sans frottement** (\(\Gamma = 0\)). Sous \(\omega_p\), le doc « Ondes » montrait que le champ est évanescent sur \(c/\sqrt{\omega_p^2 - \omega^2} \approx c/\omega_p\). À fréquence nulle, un métal normal ne fait plus cet écran (le frottement laisse entrer un champ statique), mais le superfluide, lui, continue. Aluminium : \(\hbar\omega_p = 15{,}8\) eV donne \(\lambda_L = \hbar c/(15{,}8\text{ eV}) = 197{,}3/15{,}8 \approx 12{,}5\) nm (mesuré : environ 16 nm).

**Une conductivité purement inductive.** Drude avec \(\tau \to \infty\) (convention \(e^{-i\omega t}\)) : \(\sigma = \frac{ne^2\tau/m}{1 - i\omega\tau} \to i\frac{n_se^2}{m\omega}\). Purement imaginaire : le courant est en quadrature avec \(\mathbf E\), aucune puissance moyenne n'est absorbée (doc « Ondes », § 5). C'est une **inductance**, l'inductance cinétique \(L_K = m/(n_se^2)\) par unité de longueur et de section, qui vient de l'inertie des paires. Mais à \(\omega \ne 0\), le champ électrique accélère aussi les quelques électrons normaux (deux fluides) : **la résistance n'est nulle qu'en continu**. Leur nombre varie comme \(e^{-\Delta/k_BT}\) : à \(T \ll T_c\), les pertes sont infimes (§ 7).

**Films minces.** Pour une plaque d'épaisseur \(d\) dans un champ parallèle, la solution exacte de London est \(B(x) = B_0\cosh(x/\lambda)/\cosh(d/2\lambda)\). Si \(d \ll \lambda\), le champ traverse : pas d'effet Meissner visible, mais toujours \(R = 0\) et une grande inductance cinétique. C'est le cas des films de quelques nm des détecteurs.

[[sim:sdslab]]

:::box
**À retenir**
- Postulat de London = phase commune rigide : \(\mathbf j_s = -(n_se^2/m)\mathbf A\).
- \(\lambda_L = c/\omega_p\) : l'écran plasma d'un gaz de Drude sans frottement, qui marche aussi à fréquence nulle.
- \(\sigma_s = i n_se^2/m\omega\) : inductance cinétique, pas de dissipation ; \(R = 0\) seulement en continu.
- Film \(d \ll \lambda\) : le champ traverse, mais la supraconductivité reste.
:::

## 3. Pourquoi le flux vient par paquets de \(h/2e\)

:::box
**Où on va**
La fiche donne \(\Phi_0 = h/2e\). On le démontre en deux lignes à partir de la phase, et on compare avec l'\(h/e\) d'Aharonov-Bohm du doc « Mésoscopique ».
:::

[AJOUT] Dans un anneau supraconducteur épais (plus épais que \(\lambda\)), le courant est nul au cœur du métal. On prend un contour \(\mathcal C\) au cœur. \(\mathbf v_s = 0\) donne \(\hbar\nabla\varphi = q\mathbf A\) avec \(q = -2e\). La phase doit reprendre sa valeur, à \(2\pi n\) près, après un tour :
\[ \oint_\mathcal C\nabla\varphi\cdot d\mathbf l = 2\pi n \quad\Rightarrow\quad \frac{2e}{\hbar}\oint\mathbf A\cdot d\mathbf l = 2\pi|n| \quad\Rightarrow\quad \Phi = n\,\frac{h}{2e}. \]
Le flux enfermé est **quantifié**, \(\Phi_0 = h/2e \approx 2{,}07\cdot10^{-15}\) Wb. Les expériences de 1961 ont trouvé \(h/2e\), pas \(h/e\) : la preuve directe que les porteurs ont la charge \(2e\), avant même qu'on puisse voir les paires autrement.

**Comparaison avec Aharonov-Bohm.** Dans un anneau métallique **normal**, la même phase \((e/\hbar)\Phi\) existe pour chaque électron, mais rien n'oblige le flux à être quantifié : la conductance **oscille** avec \(\Phi\), période \(h/e\), avec un faible contraste et seulement si \(L < L_\phi\). Dans le supraconducteur, la phase est celle de tout le condensat, sur tout l'échantillon, à toute distance : c'est le flux lui-même qui s'ajuste.

Un anneau de 10 µm de diamètre (aire \(7{,}9\cdot10^{-11}\) m²) contient un quantum pour \(B = 26\) µT : refroidi dans le champ terrestre (\(\sim 50\) µT), il piège environ 2 quanta (problème 4).

:::box
**À retenir**
- Phase qui doit se refermer + courant nul au cœur ⇒ \(\Phi = nh/2e\).
- \(h/2e\) mesuré en 1961 : les porteurs ont la charge \(2e\).
- Métal normal : la conductance oscille en \(h/e\) ; supraconducteur : le flux est quantifié en \(h/2e\).
:::

## 4. Pourquoi le courant ne s'arrête jamais

:::box
**Où on va**
« Résistance nulle » se dit vite. Mais pourquoi aucun défaut, aucun phonon ne freine-t-il le courant ? On voit que le courant est un état de **tout** le condensat, repéré par un nombre entier, et que le changer coûte énormément.
:::

[AJOUT] Dans un anneau, le courant correspond à une phase qui fait \(n\) tours le long de l'anneau (avec le § 3). L'énergie dépend de \(n - \Phi/\Phi_0\) (énergie cinétique des paires) : chaque \(n\) est une **vallée**. Pour que le courant diminue, il faut que \(n\) change d'une unité. Or \(n\) est un nombre de tours : il ne peut pas varier continûment. Pour le changer, il faut qu'en un point de l'anneau \(|\psi|\) tombe à **zéro** sur toute la section, le temps que la phase « glisse » d'un tour (un **glissement de phase**). Cela coûte l'énergie de condensation d'un volume \(\sim\xi \times\) section : à basse température, des milliers de fois \(k_BT\). La probabilité d'un tel événement est en \(e^{-E/k_BT}\) : astronomiquement petite.

Un défaut ou un phonon peut diffuser **un** électron, mais il ne peut pas changer le nombre de tours de la phase **commune**. Résultat expérimental : on n'a jamais mesuré de décroissance d'un courant permanent dans un anneau supraconducteur massif, même après des années.

C'est la même logique que l'aimant du doc « Magnétisme » (§ 9) : un état reste piégé dans sa vallée tant qu'elle existe. Ici, la vallée disparaît quand le courant atteint le courant critique.

[[sim:sdring]]

:::box
**À retenir**
- Courant dans un anneau = nombre entier \(n\) de tours de phase. Changer \(n\) demande \(|\psi| = 0\) en un point (glissement de phase).
- Barrière \(\gg k_BT\) : courant permanent sans décroissance mesurable.
- Une impureté diffuse un électron, pas la phase commune.
:::

## 5. Ginzburg-Landau : le même raisonnement que Weiss

:::box
**Où on va**
La fiche présente Ginzburg-Landau. On voit que c'est le même raisonnement que le champ moyen de Weiss (doc « Magnétisme », § 7), on en tire comment \(B_c\), \(n_s\), \(\lambda\) et \(\xi\) se comportent près de \(T_c\), et pourquoi il y a deux types de supraconducteurs.
:::

[AJOUT] **Le parallèle.** Weiss : \(m\) nul au-dessus de \(T_c\), \(m \propto (T_c - T)^{1/2}\) en dessous. Ginzburg-Landau : \(f_s - f_n = \alpha|\psi|^2 + \frac\beta2|\psi|^4\) avec \(\alpha \propto T - T_c\). Minimum en \(|\psi|^2 = -\alpha/\beta \propto T_c - T\). Même forme, même transition continue.

**Ce qui en découle près de \(T_c\).**
- \(n_s = 2|\psi|^2 \propto T_c - T\), donc \(\lambda \propto n_s^{-1/2} \propto (T_c - T)^{-1/2}\). La formule de la fiche le confirme : \(1 - (T/T_c)^4 \approx 4(1 - T/T_c)\) près de \(T_c\).
- Énergie au minimum : \(f_s - f_n = -\alpha^2/2\beta = -B_c^2/2\mu_0\) (§ 1). Donc \(B_c \propto |\alpha| \propto T_c - T\).
- Le terme qui coûte de l'énergie quand \(\psi\) varie dans l'espace (\(\propto |\nabla\psi|^2\)) définit la **longueur de cohérence** \(\xi = \hbar/\sqrt{2m^*|\alpha|}\) : la distance sur laquelle \(\psi\) peut passer de 0 à sa valeur d'équilibre. Elle aussi diverge en \(T_c\), comme \(\lambda\) : le rapport \(\kappa = \lambda/\xi\) reste à peu près constant.

**Pourquoi deux types.** Considère une frontière entre une région normale (où le champ entre) et une région supraconductrice. Sur une épaisseur \(\sim\xi\), \(\psi\) est réduit : on **perd** de l'énergie de condensation. Sur une épaisseur \(\sim\lambda\), le champ pénètre : on **gagne** une partie de l'énergie d'expulsion. Le bilan de la frontière est donc \(\sim(\xi - \lambda)B_c^2/2\mu_0\) par unité de surface.
- \(\xi > \lambda\) : frontière coûteuse, le supraconducteur évite d'en créer. Meissner jusqu'à \(B_c\), puis tout bascule : **type I**.
- \(\lambda > \xi\) : frontière **rentable**. Le supraconducteur se laisse traverser par autant de frontières que possible : des tubes de flux, chacun portant le plus petit flux possible, \(\Phi_0\) (§ 3) : les **vortex**, **type II**. Le calcul exact de GL place la limite en \(\kappa = 1/\sqrt2\).

[[sim:gl]]

:::box
**À retenir**
- GL = Weiss pour \(\psi\) : \(|\psi|^2 \propto T_c - T\), \(B_c \propto T_c - T\), \(\lambda\) et \(\xi\) divergent en \(T_c\).
- Frontière normal/supra : coût \(\sim\xi\), gain \(\sim\lambda\). \(\lambda > \xi\) : vortex (type II), limite exacte \(\kappa = 1/\sqrt2\).
:::

## 6. BCS : pourquoi deux électrons s'attirent

:::box
**Où on va**
Deux électrons se repoussent. La fiche dit qu'ils s'attirent via les phonons. On voit comment, pourquoi l'effet isotope le prouve, et ce que le gap \(\Delta\) fixe concrètement (énergie de seuil des détecteurs).
:::

[AJOUT] **Le sillage.** Un électron traverse le réseau à la vitesse de Fermi (\(\sim 10^6\) m/s). Il attire les ions positifs voisins, qui commencent à bouger. Mais les ions sont lourds : ils réagissent sur un temps \(\sim 1/\omega_D\) (\(\omega_D\) : pulsation de Debye), bien plus long que le temps de passage de l'électron. Quand les ions se sont rapprochés, l'électron est déjà loin : il laisse derrière lui un **sillage** de charge positive. Un second électron, qui passe là un peu plus tard, est attiré par ce sillage. Comme les deux électrons ne sont jamais au même endroit au même moment, la répulsion coulombienne directe est en grande partie évitée. L'attraction est **retardée**.

**L'effet isotope le prouve.** La pulsation du réseau varie comme \(M^{-1/2}\) (masse des ions). BCS donne \(T_c \propto \omega_D\) : \(T_c \propto M^{-1/2}\). C'est ce qu'on mesure dans les supraconducteurs classiques (le mercure, l'étain…) : la preuve que le réseau est l'intermédiaire.

**Le gap en chiffres.** \(\Delta \approx 1{,}76\,k_BT_c\) à \(T = 0\).
- Aluminium (\(T_c = 1{,}2\) K) : \(\Delta \approx 0{,}18\) meV. Casser une paire coûte \(2\Delta \approx 0{,}36\) meV, soit un photon de **88 GHz**.
- Niobium (\(T_c = 9{,}2\) K) : \(\Delta \approx 1{,}4\) meV, \(2\Delta/h \approx 675\) GHz.
Un photon d'énergie supérieure à \(2\Delta\) casse des paires : c'est le principe des détecteurs (§ 7). Et tout ce qui a moins de \(2\Delta\) (micro-ondes de quelques GHz) ne casse rien : c'est pourquoi les résonateurs à quelques GHz ont si peu de pertes.

[[sim:bcsdos]]

:::box
**À retenir**
- Attraction retardée : sillage d'ions laissé par un électron rapide, qui attire un second électron plus tard.
- Effet isotope \(T_c \propto M^{-1/2}\) : le réseau est l'intermédiaire.
- \(2\Delta\) = seuil de cassure : Al 88 GHz, Nb 675 GHz. En dessous, pas de cassure.
:::

## 7. Josephson, SQUID, résonateurs, détecteurs : la phase au travail

:::box
**Où on va**
Les dispositifs de la fiche exploitent tous la phase ou le gap. On voit la règle commune et on chiffre chacun.
:::

[AJOUT] **Josephson.** Entre deux supraconducteurs séparés par une barrière très fine, les paires passent par effet tunnel. Le courant dépend de la **différence de phase** \(\phi\) : \(I = I_c\sin\phi\). Une tension \(V\) fait tourner cette différence : \(d\phi/dt = 2eV/\hbar\). Le courant oscille donc à \(f = 2eV/h\), soit **483,6 GHz par mV**. À l'envers, une jonction irradiée à \(f\) présente des marches de tension exactement \(f/K_J\) : l'étalon de volt (doc « Mésoscopique », § 9).

**SQUID.** Deux jonctions dans une boucle : les deux chemins interfèrent, comme deux fentes, avec la phase \(2\pi\Phi/\Phi_0\). Le courant critique vaut \(2I_c|\cos(\pi\Phi/\Phi_0)|\) : une frange par quantum de flux. Boucle de 1 mm² : une frange tous les **2 nT**. En mesurant une petite fraction de frange, on descend au femtotesla (champs magnétiques du cerveau).

[[sim:sdsquid]]

**Résonateurs à très grand \(Q\).** Le résonateur coplanaire \(\lambda/2\) est une ligne du doc « Lignes » (§ 7) dont les conducteurs ne dissipent presque pas : les pertes viennent des quasiparticules (électrons non appariés), dont le nombre varie comme \(e^{-\Delta/k_BT}\). Aluminium à 100 mK : \(\Delta/k_BT \approx 21\), \(e^{-21} \approx 8\cdot10^{-10}\). D'où des \(Q\) internes de \(10^5\) à \(10^6\), contre \(\sim 10^2\) pour une ligne en cuivre à température ambiante.

**Détecteurs.**
- **KID** : un photon (\(> 2\Delta\)) casse des paires, \(n_s\) baisse, l'inductance cinétique \(L_K \propto 1/n_s\) augmente, et la fréquence du résonateur \(f \propto 1/\sqrt{L}\) baisse. Si \(L_K\) représente une fraction \(\alpha\) de l'inductance totale, \(\delta f/f = -\frac{\alpha}{2}\,\delta L_K/L_K\). On lit des milliers de KID sur une seule ligne, chacun à sa fréquence.
- **SNSPD** : un nanofil (\(\sim\)5 nm d'épaisseur, \(\ll \lambda\)) parcouru par un courant juste sous \(I_c\). Le photon crée un point chaud normal, le courant le contourne, dépasse localement le courant critique, et une zone résistive traverse le fil : impulsion de tension. Pour un film de NbN de 5 nm (\(\lambda \approx 450\) nm), l'inductance cinétique vaut \(\mu_0\lambda^2/d \approx 50\) pH par carré : elle fixe le temps de récupération du détecteur.
- Pourquoi mieux que le silicium : un photon de 1 eV crée un seul électron-trou dans le silicium (gap 1,1 eV), mais des milliers de quasiparticules dans l'aluminium (\(\Delta\) 6000 fois plus petit). Plus d'excitations, meilleure résolution en énergie.

**RPE dans une cavité.** Résonance quand \(hf = g\mu_BB_0\) : pour le DPPH (\(g = 2{,}0036\)) à 197 mT, \(f \approx 5{,}52\) GHz, la fréquence du résonateur de la fiche. Un spin seul se couple très faiblement à la cavité ; \(N_s\) spins ensemble se couplent avec \(\Omega\sqrt{N_s}\) : c'est ce qui permet le couplage fort (anticroisement).

:::box
**À retenir**
- Josephson : \(I = I_c\sin\phi\), \(f = 2eV/h\) = 483,6 GHz/mV. SQUID : frange par \(\Phi_0\), 2 nT pour 1 mm².
- Résonateurs : pertes \(\propto e^{-\Delta/k_BT}\), \(Q\) de \(10^5\)–\(10^6\).
- KID : photon ⇒ \(n_s\) ↓ ⇒ \(L_K\) ↑ ⇒ \(f\) ↓. SNSPD : point chaud dans un nanofil polarisé près de \(I_c\).
- Couplage collectif \(\Omega\sqrt{N_s}\).
:::

## 8. Problèmes profonds

*Cherche chaque problème sans regarder, au moins 15 min, avant d'ouvrir le corrigé. Chacun mélange plusieurs idées du doc.*

### Problème 1. Le prix de l'expulsion

Aluminium : \(B_c = 10{,}5\) mT, \(T_c = 1{,}2\) K, \(n = 1{,}8\cdot10^{29}\) m⁻³, \(E_F = 11{,}7\) eV.
1. Énergie de condensation par m³ et par électron.
2. Compare à \(k_BT_c\) et à l'estimation BCS \(\frac34\Delta^2/E_F\) avec \(\Delta = 1{,}76\,k_BT_c\). Interprète.
3. Une sphère d'aluminium supraconductrice est dans un champ uniforme de 8 mT. Le champ à l'équateur de la sphère vaut \(\frac32B_0\) (comme le facteur 3/(…) du doc « Ondes »). Que se passe-t-il ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(B_c^2/2\mu_0 = (0{,}0105)^2/(2{,}51\cdot10^{-6}) \approx 44\) J/m³. Par électron : \(44/1{,}8\cdot10^{29} \approx 2{,}4\cdot10^{-28}\) J \(\approx 1{,}5\cdot10^{-9}\) eV.
2. \(k_BT_c \approx 1{,}0\cdot10^{-4}\) eV : \(10^5\) fois plus. BCS : \(\Delta \approx 1{,}82\cdot10^{-4}\) eV, \(\frac34\Delta^2/E_F \approx 2{,}1\cdot10^{-9}\) eV : même ordre. Seule une fraction \(\sim\Delta/E_F \sim 10^{-5}\) des électrons participe, chacun gagnant \(\sim\Delta\).
3. \(\frac32 \times 8 = 12\) mT \(> B_c\) à l'équateur : la sphère ne peut pas rester entièrement en Meissner. Pour un type I, des régions normales apparaissent (état intermédiaire) dès \(B_0 = \frac23B_c = 7\) mT. Comme en diélectrique, la **forme** compte (facteur de démagnétisation).
:::

### Problème 2. \(\lambda_L\) de deux façons

1. Calcule \(\lambda_L\) de l'aluminium avec \(n = 1{,}8\cdot10^{29}\) m⁻³ (tous les électrons appariés à \(T = 0\)).
2. Calcule \(c/\omega_p\) avec \(\hbar\omega_p = 15{,}8\) eV (doc « Ondes »). Compare.
3. La valeur mesurée est \(\approx 16\) nm. Donne une raison de l'écart.

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\lambda = \sqrt{m/(\mu_0ne^2)} = \sqrt{9{,}11\cdot10^{-31}/(1{,}257\cdot10^{-6} \times 1{,}8\cdot10^{29} \times 2{,}57\cdot10^{-38})} \approx 12{,}5\) nm.
2. \(\hbar c/\hbar\omega_p = 197{,}3\text{ eV·nm}/15{,}8\text{ eV} \approx 12{,}5\) nm : identique, c'est la même formule.
3. Le modèle suppose une réponse locale et des électrons libres. En réalité, la masse effective diffère de \(m\), et dans l'aluminium (\(\xi \approx 1\) µm \(\gg \lambda\)) la réponse est **non locale** : le courant en un point dépend du champ sur une distance \(\sim\xi\) (lien avec la « localité » de ta fiche Ondes). Ces effets augmentent la longueur effective.
:::

### Problème 3. Film épais, film mince

Plaque de niobium, \(\lambda_0 = 40\) nm, dans un champ parallèle de 10 mT.
1. Champ au centre pour \(d = 400\) nm, à \(T = 0\).
2. Champ au centre pour \(d = 40\) nm.
3. À quelle température \(\lambda\) double-t-il ? Que devient le champ au centre du film de 400 nm ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(d/2\lambda = 5\) : \(B = 10/\cosh 5 \approx 0{,}13\) mT.
2. \(d/2\lambda = 0{,}5\) : \(B = 10/\cosh 0{,}5 \approx 8{,}9\) mT. Le champ traverse presque entièrement.
3. \([1 - t^4]^{-1/2} = 2 \Rightarrow t^4 = 3/4 \Rightarrow T \approx 0{,}93\,T_c\). Alors \(d/2\lambda = 2{,}5\), \(B = 10/\cosh 2{,}5 \approx 1{,}6\) mT.
:::

### Problème 4. Combien de quanta dans un anneau ?

Anneau épais de diamètre moyen 10 µm, refroidi sous \(T_c\) dans un champ de 50 µT (champ terrestre), puis on coupe le champ.
1. Flux initial en unités de \(\Phi_0\).
2. Que vaut le flux piégé après la coupure ? Que fait le courant ?
3. Même expérience avec un anneau de métal normal : que se passe-t-il ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Aire \(\pi(5\cdot10^{-6})^2 \approx 7{,}9\cdot10^{-11}\) m². \(\Phi \approx 3{,}9\cdot10^{-15}\) Wb \(\approx 1{,}9\,\Phi_0\).
2. Au refroidissement, le flux se fixe au quantum entier le plus proche : \(n = 2\) (l'anneau ajuste un petit courant pour passer de 1,9 à 2). Quand on coupe le champ extérieur, \(n\) ne peut pas changer (§ 4) : un courant permanent apparaît, qui maintient seul \(\Phi = 2\Phi_0\), indéfiniment.
3. Le changement de flux induit un courant qui décroît en \(L/R\) (quelques ns ou moins) : le flux s'en va. Aucune quantification, aucun courant permanent.
:::

### Problème 5. Une jonction qui chante

1. Une jonction Josephson est polarisée à 10 µV. Fréquence du courant alternatif ?
2. On l'irradie à 10 GHz. Hauteur des marches de tension ?
3. Pourquoi un supraconducteur ordinaire ne produit-il pas de tension continue, alors qu'une jonction peut en avoir une ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(f = 2eV/h = 483{,}6\text{ GHz/mV} \times 0{,}01\text{ mV} \approx 4{,}84\) GHz.
2. \(V = f/K_J = 10/483\,597{,}8\) V \(\approx 20{,}7\) µV.
3. Dans un supraconducteur continu, une tension ferait tourner la phase sans limite, donc accélérerait les paires sans fin (\(d\mathbf j_s/dt \propto \mathbf E\)) : le seul état stationnaire est \(E = 0\). Dans la jonction, la phase peut tourner, car le courant \(I_c\sin\phi\) reste borné : la différence de phase tourne à \(2eV/\hbar\) et le courant oscille au lieu de croître.
:::

### Problème 6. Lire un photon avec une fréquence

Un KID en aluminium résonne à 5 GHz, \(Q = 10^5\), fraction d'inductance cinétique \(\alpha = 0{,}1\).
1. Un rayonnement réduit \(n_s\) de \(10^{-5}\) en relatif. Décalage de fréquence ?
2. Compare à la largeur de la résonance. Est-ce mesurable ?
3. Pourquoi faut-il travailler à \(T \approx 0{,}1\,T_c\) et non à \(0{,}5\,T_c\) ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\delta L_K/L_K = +10^{-5}\), \(\delta f/f = -\frac{0{,}1}{2} \times 10^{-5} = -5\cdot10^{-7}\), soit \(-2{,}5\) kHz.
2. Largeur \(f/Q = 50\) kHz. Décalage de 5 % de la largeur : mesurable avec une lecture en phase (le déphasage de \(S_{21}\) varie fortement près de la résonance).
3. À \(0{,}5\,T_c\), \(\Delta/k_BT \approx 3{,}5\) : beaucoup de quasiparticules thermiques, qui ajoutent du bruit et des pertes (\(Q\) baisse). À \(0{,}1\,T_c\), \(\Delta/k_BT \approx 17{,}6\), \(e^{-17{,}6} \approx 2\cdot10^{-8}\) : le fond thermique disparaît.
:::

### Problème 7. Quel matériau pour quel photon ?

1. Seuil de cassure \(2\Delta/h\) de l'aluminium et du niobium.
2. On veut détecter le fond diffus cosmologique vers 150 GHz. Aluminium ou niobium ?
3. Pourquoi un capteur supraconducteur donne-t-il une meilleure résolution en énergie qu'un capteur au silicium pour un photon de 1 eV ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Al : 88 GHz. Nb : 675 GHz.
2. Aluminium : 150 GHz > 88 GHz, les photons cassent des paires. Dans le niobium (seuil 675 GHz), ils ne cassent rien.
3. Nombre d'excitations \(\sim E/\varepsilon\) (\(\varepsilon\) : énergie par excitation). Silicium : \(\varepsilon \approx 3{,}6\) eV en moyenne, moins d'une paire électron-trou. Aluminium : \(\varepsilon \sim 1{,}7\Delta \approx 0{,}3\) meV, environ 3000 quasiparticules. La fluctuation relative varie en \(1/\sqrt N\) : bien plus petite.
:::

### Problème 8. Combien de spins pour un couplage fort ?

Un spin seul se couple à un résonateur avec \(\Omega_1/2\pi \approx 10\) Hz. Le résonateur perd ses photons au taux \(\kappa/2\pi = 50\) kHz, les spins se déphasent au taux \(\gamma/2\pi = 1\) MHz.
1. Le couplage fort demande \(\Omega\sqrt{N_s} > \kappa, \gamma\). Combien de spins ?
2. Le signal de RPE du DPPH est à 197 mT pour 5,52 GHz. Vérifie avec \(g = 2{,}0036\).
3. Pourquoi la polarisation des spins, \(\tanh(g\mu_BB_0/2k_BT)\), compte-t-elle aussi ? Calcule-la à 3 K et à 20 mK.

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(10\sqrt{N_s} > 10^6 \Rightarrow N_s > 10^{10}\).
2. \(f = g\mu_BB/h = 2{,}0036 \times 9{,}274\cdot10^{-24} \times 0{,}197/6{,}626\cdot10^{-34} \approx 5{,}52\) GHz. ✓
3. Seule la différence de population participe au couplage (doc « Magnétisme », § 4). \(g\mu_BB_0 = hf\) : \(hf/2k_BT = 6{,}626\cdot10^{-34} \times 5{,}52\cdot10^9/(2 \times 1{,}38\cdot10^{-23}T)\). À 3 K : \(0{,}044\), polarisation 4,4 %. À 20 mK : \(6{,}6\), polarisation \(\approx 100\) %. Refroidir multiplie le nombre de spins efficaces par 23.
:::

## 9. Derniers retranchements

*Chaque question demande un raisonnement, pas un souvenir. Écris ta justification avant de cliquer.*

:::qcm Supraconductivité : questions profondes
1. On refroidit un conducteur **parfait** (résistance nulle, sans Meissner) dans un champ, puis on coupe le champ. Il reste…
a) aucun champ
b) le champ qu'il avait, figé par des courants induits
c) un champ opposé
d) un champ quantifié
= b · \(\partial\mathbf B/\partial t = 0\) seulement. Le supraconducteur, lui, avait déjà expulsé le champ.
2. Le champ critique thermodynamique mesure…
a) la résistance de l'état normal
b) l'énergie de condensation : \(f_n - f_s = B_c^2/2\mu_0\)
c) la masse des paires
d) la vitesse de Fermi
= b · Expulser coûte \(B^2/2\mu_0\) ; on s'arrête quand c'est plus que le gain.
3. Le « postulat » de London (constante nulle) traduit…
a) l'absence de collisions
b) la rigidité de la phase commune de toutes les paires
c) l'effet isotope
d) la quantification de \(E\)
= b · \(\nabla\varphi = 0\) ⇒ \(\mathbf j_s = -(n_se^2/m)\mathbf A\).
4. La longueur de London est égale à…
a) la longueur de cohérence
b) \(c/\omega_p\) du superfluide
c) le libre parcours moyen
d) la longueur d'onde de Fermi
= b · \(c^2/\omega_p^2 = m/\mu_0n_se^2\).
5. À 5 GHz et \(T = 0{,}5\,T_c\), un résonateur supraconducteur a des pertes…
a) nulles, car \(R = 0\)
b) non nulles : le champ alternatif accélère les quasiparticules (fluide normal)
c) infinies
d) égales à celles du cuivre
= b · \(R = 0\) seulement en continu.
6. Le flux dans un anneau supraconducteur épais est quantifié parce que…
a) les électrons tournent en rond
b) la phase doit se refermer à \(2\pi n\) près et le courant est nul au cœur
c) le champ est nul partout
d) les vortex l'imposent
= b · \(\oint\nabla\varphi = 2\pi n\) avec \(\hbar\nabla\varphi = q\mathbf A\).
7. Un anneau de métal normal (cohérent) et un anneau supraconducteur dans un flux variable. Lequel montre une période \(h/e\) ?
a) le supraconducteur
b) le métal normal (Aharonov-Bohm)
c) les deux
d) aucun
= b · Supraconducteur : \(h/2e\), charge des paires.
8. Pour qu'un courant permanent diminue dans un anneau, il faut…
a) une impureté
b) que \(|\psi|\) s'annule en un point de l'anneau pour que la phase glisse d'un tour
c) un phonon
d) une tension continue
= b · Le nombre de tours est entier.
9. Près de \(T_c\), Ginzburg-Landau prévoit \(B_c \propto\)…
a) \((T_c - T)^{1/2}\)
b) \(T_c - T\)
c) \((T_c - T)^2\)
d) constant
= b · \(B_c^2 \propto \alpha^2 \propto (T_c - T)^2\).
10. Un supraconducteur de type II laisse entrer des vortex parce que…
a) \(\xi > \lambda\) : les frontières coûtent cher
b) \(\lambda > \xi\) : une frontière normal/supra est rentable, il en crée le plus possible, chacune avec \(\Phi_0\)
c) il est sale
d) il est plus chaud
= b · Bilan de frontière \(\sim(\xi - \lambda)\).
11. L'effet isotope \(T_c \propto M^{-1/2}\) montre que…
a) le noyau porte la supraconductivité
b) l'attraction passe par les vibrations du réseau
c) la masse des électrons compte
d) les spins s'alignent
= b · \(\omega_D \propto M^{-1/2}\).
12. Pourquoi l'attraction entre électrons via le réseau l'emporte-t-elle sur leur répulsion ?
a) elle est plus forte à toute distance
b) elle est retardée : le second électron passe dans le sillage quand le premier est déjà loin
c) les électrons n'ont plus de charge
d) elle ne l'emporte pas
= b · Les ions sont lents, les électrons rapides.
13. Un photon de 30 GHz frappe un KID en aluminium. Il…
a) casse une paire
b) ne casse aucune paire (seuil 88 GHz)
c) casse 100 paires
d) détruit la supraconductivité
= b · \(hf < 2\Delta\).
14. Une jonction Josephson à tension continue \(V\) donne…
a) un courant continu \(V/R\)
b) un courant alternatif à \(2eV/h\)
c) aucun courant
d) un courant croissant
= b · \(d\phi/dt = 2eV/\hbar\), \(I = I_c\sin\phi\).
15. Un SQUID de 1 mm² a une période en champ de…
a) 2 mT
b) 2 µT
c) 2 nT
d) 2 fT
= c · \(\Phi_0/\text{aire} = 2{,}07\cdot10^{-15}/10^{-6}\).
:::
