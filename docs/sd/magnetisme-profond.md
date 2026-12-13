# Magnétisme : comprendre en profondeur

*Smart Devices · doc profond · à lire après la fiche « Magnétisme dans la matière »*

:::box
**Où on va**

[AJOUT] La fiche donne les résultats : \(\chi\) des grandes familles, \(\mu_B\), Hund, Brillouin, Curie, Pauli, échange, Weiss, domaines, parois, cycle. Ce doc répond aux **pourquoi** : pourquoi le magnétisme est forcément quantique, pourquoi le diamagnétisme est partout, pourquoi les ions d'un solide « perdent » une partie de leur moment, pourquoi il faut des températures de quelques kelvins pour saturer un paramagnétique, pourquoi le fer s'aimante seul, pourquoi il se découpe en domaines, pourquoi un aimant résiste, et d'où viennent les pertes d'un transformateur.

Fil rouge : **trois énergies se disputent les moments** : le champ (Zeeman), l'agitation thermique (\(k_BT\)), et les interactions (échange, anisotropie, énergie du champ de fuite). Chaque partie dit laquelle gagne. Tout ce qui n'est pas sur tes slides est marqué [AJOUT].
:::

## 1. Le magnétisme est quantique

:::box
**Où on va**
Avant les formules, un fait qui surprend : la physique classique interdit le magnétisme à l'équilibre. On voit pourquoi, et ce qui reste de l'image classique (le moment d'une orbite).
:::

[AJOUT] **Le moment d'une orbite.** Un électron (charge \(-e\)) sur un cercle de rayon \(r\), à la pulsation \(\omega\), fait un courant \(I = -e\omega/2\pi\) autour d'une surface \(\pi r^2\). Son moment vaut \(\mu = I\pi r^2 = -e\omega r^2/2\). Son moment cinétique vaut \(L = m\omega r^2\). Donc
\[ \boldsymbol\mu = -\frac{e}{2m}\,\mathbf L. \]
Avec \(L = \hbar\) on trouve \(\mu_B = e\hbar/2m\) : le magnéton de Bohr est le moment d'une orbite d'un quantum de moment cinétique. Le rapport \(\mu/L\) ne dépend ni du rayon ni de la vitesse : c'est pour cela que l'orbite a \(g = 1\). Le spin, lui, a \(g \approx 2\) : il n'a pas d'image classique (c'est l'équation de Dirac qui donne ce 2).

**Le théorème de Bohr–van Leeuwen.** En physique **classique**, un champ \(\mathbf B\) entre dans l'énergie seulement par \(\mathbf p - q\mathbf A\). Dans la fonction de partition, on intègre sur toutes les impulsions \(\mathbf p\) : un simple changement de variable \(\mathbf p' = \mathbf p - q\mathbf A\) fait disparaître \(\mathbf A\). L'énergie libre ne dépend donc pas de \(B\), et \(M = -\partial F/\partial B = 0\). **Aucun** matériau classique à l'équilibre n'est ni dia, ni para, ni ferro. Le magnétisme existe parce que le moment cinétique est **quantifié** et parce que le spin existe.

:::box
**À retenir**
- Une orbite : \(\boldsymbol\mu = -(e/2m)\mathbf L\), d'où \(\mu_B = e\hbar/2m\) et \(g = 1\). Le spin : \(g \approx 2\), pas d'image classique.
- Bohr–van Leeuwen : en classique, \(M = 0\) à l'équilibre. Tout magnétisme est quantique.
:::

## 2. Le diamagnétisme : la loi de Lenz dans chaque atome

:::box
**Où on va**
La fiche dit : le terme diamagnétique est toujours présent, opposé au champ, plus faible que le terme Zeeman. On voit pourquoi il est **universel**, pourquoi il est **opposé** au champ, et pourquoi il **ne dépend pas de la température**.
:::

[AJOUT] Allumons un champ \(\mathbf B\) perpendiculaire à une orbite. Pendant l'allumage, le flux à travers l'orbite varie : un champ électrique induit (loi de Faraday) accélère ou freine l'électron. Résultat, à rayon fixé : la pulsation change de
\[ \Delta\omega = \frac{eB}{2m} \quad\text{(pulsation de Larmor)}, \]
dans le sens qui crée un moment **opposé** à \(\mathbf B\), **quel que soit le sens de rotation** : c'est la loi de Lenz. Le changement de moment vaut \(\Delta\mu = -e\,\Delta\omega\,\rho^2/2 = -\frac{e^2\rho^2}{4m}B\), exactement le \(\langle\mu_z\rangle = -\frac{q^2\langle\rho^2\rangle}{4m}B\) de la fiche (\(\rho\) : distance à l'axe du champ).

[[sim:sdlarmor]]

**Trois conséquences.**
- **Universel** : tout atome a des électrons qui tournent ; les deux sens donnent le même \(\Delta\mu\). Même un atome à couches pleines (moment total nul) a une réponse diamagnétique.
- **Indépendant de \(T\)** : il n'y a rien à aligner. Le moment induit vient du mouvement de chaque électron, que l'agitation thermique ne désoriente pas.
- **Petit** : \(\chi = -\mu_0 n\,e^2\langle\rho^2\rangle/(4m)\). Avec \(n \sim 10^{29}\) électrons/m³ et \(\langle\rho^2\rangle\) de l'ordre de \((0{,}5\text{ Å})^2\), on trouve \(\chi \sim -10^{-6}\) ; les électrons les plus externes, plus éloignés, poussent vers \(-10^{-5}\). C'est l'ordre de grandeur du cuivre et de l'eau.

**Le diamagnétisme peut faire léviter.** Un matériau de susceptibilité \(\chi < 0\) est repoussé vers les champs faibles, avec une force par volume \(\frac{|\chi|}{\mu_0}B\frac{dB}{dz}\). Elle compense le poids si \(B\,dB/dz = \mu_0\rho g/|\chi|\). Pour l'eau : \(\approx 1{,}4\cdot10^3\) T²/m. C'est atteignable dans un électroaimant de 16 T : on y a fait léviter une grenouille (problème 3).

:::box
**À retenir**
- Champ allumé ⇒ champ électrique induit ⇒ \(\Delta\omega = eB/2m\) ⇒ \(\Delta\mu\) opposé à \(B\), pour les deux sens de rotation.
- Diamagnétisme : universel, indépendant de \(T\), \(\chi \sim -10^{-6}\) à \(-10^{-5}\).
:::

## 3. Le moment d'un ion dans un solide : Hund, puis l'extinction orbitale

:::box
**Où on va**
La fiche calcule le moment d'un **atome libre** avec Hund et \(g_J\). Dans un solide, pour les métaux de transition, le résultat mesuré est différent. On voit pourquoi, et pourquoi les terres rares échappent à ce problème.
:::

[AJOUT] **Hund sur un exemple.** Fe²⁺ : 3d⁶. On place d'abord 5 électrons de spin parallèle (un par orbitale, \(m_\ell = 2, 1, 0, -1, -2\)), puis le sixième de spin opposé dans \(m_\ell = 2\). Donc \(S = 2\), \(L = 2\). La couche est plus qu'à moitié pleine : \(J = L + S = 4\). Terme \(^5D_4\) (le même que l'atome de fer de ta fiche). Landé :
\[ g_J = 1 + \frac{4\cdot5 + 2\cdot3 - 2\cdot3}{2\cdot4\cdot5} = 1{,}5, \qquad p = g_J\sqrt{J(J+1)} = 1{,}5\sqrt{20} \approx 6{,}7. \]
**La mesure dans les sels de Fe²⁺ donne \(p \approx 5{,}4\).** Beaucoup plus proche de la valeur « spin seul » \(2\sqrt{S(S+1)} = 2\sqrt6 \approx 4{,}9\).

**Pourquoi.** Dans un cristal, les ions voisins créent un champ électrique non sphérique (le **champ cristallin**). Pour les ions 3d, ce champ est plus fort que le couplage spin-orbite : il impose des orbitales fixes, réelles, pour lesquelles le moment orbital moyen est nul. Le moment orbital est « éteint » (*quenching*), seul le spin reste (avec un petit reste d'orbite, d'où 5,4 et non 4,9).

**Les terres rares échappent à l'extinction.** Leur couche 4f est profonde, protégée par les couches 5s et 5p : le champ cristallin y est faible, et Hund s'applique. Gd³⁺ (4f⁷) : 7 spins parallèles, \(S = 7/2\), \(L = 0\), \(J = 7/2\), \(g_J = 2\), \(p = 2\sqrt{63/4} = \sqrt{63} \approx 7{,}94\). Mesure : \(\approx 8{,}0\). C'est pourquoi le gadolinium a le plus grand \(n_B\) de ton tableau après le dysprosium.

:::box
**À retenir**
- Hund donne le moment de l'atome **libre**. Dans un solide, le champ cristallin éteint \(L\) pour les ions 3d : \(p \approx 2\sqrt{S(S+1)}\).
- Les ions 4f (terres rares) gardent leur \(L\) : Hund + \(g_J\) marchent (Gd³⁺ : \(p \approx 7{,}94\)).
:::

## 4. Le paramagnétisme de Curie : le champ contre l'agitation

:::box
**Où on va**
La fiche donne Brillouin et Curie. On démontre le cas le plus simple (spin 1/2) en deux lignes, puis on comprend avec des nombres pourquoi un paramagnétique ne se sature presque jamais à température ambiante.
:::

[AJOUT] Un spin 1/2 de moment \(\mu_B\) dans un champ \(B\) a deux niveaux, \(\mp\mu_BB\). Boltzmann donne les populations \(\propto e^{\pm x}\) avec \(x = \mu_BB/k_BT\). L'aimantation est le moment moyen fois \(n\) :
\[ M = n\mu_B\,\frac{e^{x} - e^{-x}}{e^{x} + e^{-x}} = n\mu_B\tanh x. \]
Pour \(x \ll 1\), \(\tanh x \approx x\) : \(M = n\mu_B^2B/k_BT\), et avec \(\chi = \mu_0M/B\) :
\[ \chi = \frac{\mu_0 n\mu_B^2}{k_BT}. \]
C'est la loi de Curie de la fiche avec \(g_J = 2\), \(J = 1/2\), \(p^2 = 3\). Le \(1/T\) a une lecture simple : le champ crée un petit **excès** de spins alignés, proportionnel à \(\mu_BB/k_BT\).

**Les nombres.** \(n = 10^{28}\) m⁻³ à 300 K : \(\chi \approx 2{,}6\cdot10^{-4}\). Pour atteindre \(x = 1\) (aimantation à 76 % de la saturation), il faut \(\mu_BB = k_BT\) :
- à 300 K : \(B \approx 450\) T. Impossible en continu ;
- à 1 K : \(B \approx 1{,}5\) T. Un électroaimant de labo suffit.

D'où les mesures de saturation à l'hélium liquide. Et d'où l'ordre de grandeur de ta fiche : \(\mu_B \times 1\) T \(\approx 0{,}67\) K.

[[sim:brillouin]]

:::box
**À retenir**
- Spin 1/2 : \(M = n\mu_B\tanh(\mu_BB/k_BT)\), \(\chi = \mu_0n\mu_B^2/k_BT\) à faible champ.
- Saturer demande \(\mu_BB \sim k_BT\) : 450 T à 300 K, 1,5 T à 1 K.
:::

## 5. Pauli : pourquoi les électrons d'un métal répondent si peu

:::box
**Où on va**
Les électrons de conduction portent chacun \(\mu_B\). Si on leur appliquait Curie, \(\chi\) serait énorme et en \(1/T\). La fiche dit : \(\chi_\text{Pauli}\) est faible et constant. On voit de combien et pourquoi.
:::

[AJOUT] Pour retourner un spin dans un gaz d'électrons, il faut une place libre de l'autre spin à la même énergie. Sous le niveau de Fermi, tout est plein (principe de Pauli). Seuls les électrons dans une tranche \(\sim \mu_BB\) autour de \(E_F\) peuvent se retourner : leur nombre est \(g(E_F)\,\mu_BB\), **indépendant de \(T\)** tant que \(k_BT \ll E_F\) (toujours vrai : \(E_F\) vaut plusieurs eV, soit des dizaines de milliers de kelvins).

**Comparaison chiffrée.** Avec \(g(E_F) = 3n/(2E_F)\) (électrons libres), \(\chi_\text{Pauli} = \frac32\mu_0n\mu_B^2/E_F\). Le rapport à un Curie hypothétique \(\mu_0n\mu_B^2/k_BT\) vaut
\[ \frac{\chi_\text{Pauli}}{\chi_\text{Curie}} = \frac32\,\frac{k_BT}{E_F}. \]
À 300 K : 1/80 pour le sodium (\(E_F = 3{,}24\) eV), 1/180 pour le cuivre (\(E_F = 7{,}0\) eV). Seule une fraction \(\sim k_BT/E_F\) des électrons « participe », comme pour la capacité calorifique électronique en physique statistique.

[[sim:spauli]]

:::box
**À retenir**
- Pauli : seuls les électrons près de \(E_F\) se retournent ; leur nombre dépend de \(B\), pas de \(T\).
- \(\chi_\text{Pauli}/\chi_\text{Curie} = \frac32 k_BT/E_F \sim 10^{-2}\) à 300 K.
:::

## 6. L'échange : une interaction électrique déguisée en interaction magnétique

:::box
**Où on va**
Le fer s'aimante seul jusqu'à 1043 K. La fiche dit : ce n'est pas l'interaction entre dipôles, c'est l'échange, « électrostatique + Pauli ». On fait le calcul qui élimine les dipôles, puis on comprend ce que veut dire « électrostatique + Pauli ».
:::

[AJOUT] **Les dipôles sont trop faibles.** Deux moments \(\mu_B\) à \(r = 0{,}25\) nm ont une énergie d'interaction \(\sim \frac{\mu_0}{4\pi}\frac{\mu_B^2}{r^3} \approx 5\cdot10^{-25}\) J, soit **0,04 K**. Un ordre qui tiendrait jusqu'à 1000 K demande une énergie 25 000 fois plus grande.

**L'échange.** Les électrons sont indiscernables : la fonction d'onde totale doit changer de signe quand on les échange. Si les spins sont parallèles (triplet), la partie spatiale est antisymétrique : elle **s'annule** quand les deux électrons sont au même endroit. Ils s'évitent, et leur répulsion coulombienne \(\langle e^2/4\pi\varepsilon_0 r_{12}\rangle\) est plus faible. La différence d'énergie entre singulet et triplet vient donc de la **répulsion électrique**, de l'ordre de l'eV ou du dixième d'eV : de quoi tenir un ordre jusqu'à des centaines de kelvins.

**Pourquoi \(-J\,\mathbf S_1\cdot\mathbf S_2\) décrit cela.** \(\mathbf S = \mathbf S_1 + \mathbf S_2\) donne \(\mathbf S_1\cdot\mathbf S_2 = \frac12[S(S+1) - \frac32]\) : \(-3/4\) pour le singulet (\(S = 0\)), \(+1/4\) pour le triplet (\(S = 1\)). L'écart vaut \(J\). Ce terme ne contient **aucun champ magnétique** : c'est une énergie électrique qui dépend de l'orientation relative des spins à cause de Pauli.

**Le signe.** Dans H₂, l'électron gagne à être partagé entre les deux noyaux (liaison covalente) : singulet plus bas, \(J < 0\). Dans Fe, Co, Ni, l'éloignement imposé par le triplet gagne : \(J > 0\), ferromagnétisme. Le signe dépend de la distance entre atomes et du recouvrement des orbitales (courbe de ta fiche).

[[sim:sechange]]

:::box
**À retenir**
- Dipôles : \(\sim 0{,}04\) K. Échange : électrostatique, \(\sim\) eV, rendu dépendant du spin par Pauli.
- \(\mathbf S_1\cdot\mathbf S_2 = -3/4\) (singulet), \(+1/4\) (triplet) ; \(J > 0\) favorise le parallèle.
:::

## 7. Le champ moléculaire de Weiss : une aimantation qui s'entretient

:::box
**Où on va**
La fiche dit : on remplace les voisins par un champ moyen \(\lambda M\), et une solution \(M \ne 0\) apparaît sous \(T_c\). On le démontre pour des spins 1/2, on trouve \(T_c\), la loi de Curie-Weiss, la loi de \(M\) près de \(T_c\), et ce que signifient les « 1000 T » du fer.
:::

[AJOUT] Chaque spin voit \(B + \lambda M\). On reprend le § 4 avec ce champ :
\[ M = n\mu_B\tanh\frac{\mu_B(B + \lambda M)}{k_BT}. \]
**À \(B = 0\)** : on pose \(m = M/(n\mu_B)\) et \(T_c = n\mu_B^2\lambda/k_B\). L'équation devient \(m = \tanh(m\,T_c/T)\). On cherche où la droite \(y = m\) coupe la courbe \(y = \tanh(mT_c/T)\). La pente de la courbe en 0 vaut \(T_c/T\) :
- \(T > T_c\) : pente < 1, seule solution \(m = 0\) ;
- \(T < T_c\) : pente > 1, la courbe part au-dessus de la droite puis sature : il y a une solution \(m \ne 0\). **L'aimantation s'entretient elle-même.**

**Près de \(T_c\).** \(\tanh u \approx u - u^3/3\). On obtient \(m^2 \approx 3(1 - T/T_c)\), soit \(M \propto (T_c - T)^{1/2}\) : l'aimantation naît continûment (transition du second ordre).

**Au-dessus de \(T_c\)**, avec un petit \(B\) : \(M = n\mu_B^2(B + \lambda M)/k_BT\) donne
\[ M = \frac{n\mu_B^2 B}{k_B(T - T_c)}, \qquad \chi = \frac{C}{T - T_c}, \quad C = \frac{\mu_0n\mu_B^2}{k_B}. \]
C'est Curie-Weiss. Les voisins **amplifient** la réponse : \(\chi\) diverge en \(T_c\), pas en 0.

**Les 1000 T du fer.** À \(T = 0\), \(\lambda M_s = \lambda n\mu_B = k_BT_c/\mu_B\). Avec \(T_c = 1043\) K : \(\approx 1{,}5\cdot10^3\) T. Aucun aimant ne fait cela. Ce « champ » est une façon d'écrire l'**énergie d'échange** (§ 6) comme si c'était un champ magnétique. Une boussole placée dans le fer ne le sentirait pas.

**Antiferro.** Deux sous-réseaux A et B avec \(J < 0\) : chacun voit un champ moléculaire dû à l'autre, de signe opposé. Au-dessus de \(T_N\) : \(\chi = C/(T + \theta)\) (le \(1/\chi\) coupe l'axe des \(T\) en \(-\theta\)). Sous \(T_N\), les deux sous-réseaux sont figés en sens opposés et il est **plus difficile** de les faire tourner quand \(T\) baisse : \(\chi\) diminue. D'où le maximum en \(T_N\) de ta fiche.

[[sim:weiss]]

:::box
**À retenir**
- Weiss (spin 1/2) : \(m = \tanh(mT_c/T)\), \(T_c = n\mu_B^2\lambda/k_B\). Solution \(m \ne 0\) ssi \(T < T_c\) (pente > 1).
- Près de \(T_c\) : \(M \propto (T_c - T)^{1/2}\). Au-dessus : \(\chi = C/(T - T_c)\).
- Champ moléculaire du fer \(\sim 10^3\) T : c'est de l'échange, pas un vrai champ.
- Antiferro : \(\chi = C/(T + \theta)\) au-dessus de \(T_N\), maximum en \(T_N\).
:::

## 8. Les domaines : le même facteur de dépolarisation que dans les diélectriques

:::box
**Où on va**
Pourquoi un clou de fer n'est-il pas un aimant, alors que chaque région est aimantée à saturation ? Parce qu'un aimant uniforme paie une énergie énorme dans son champ de fuite. On la chiffre avec le facteur de dépolarisation du doc « Ondes » (même mathématique), puis on voit ce que coûte une paroi.
:::

[AJOUT] Un échantillon aimanté uniformément porte des « charges magnétiques » \(\mathbf M\cdot\mathbf n\) sur ses faces, exactement comme \(\sigma = \mathbf P\cdot\mathbf n\) pour un diélectrique. Elles créent un **champ démagnétisant** \(\mathbf H_d = -N\mathbf M\), avec le même \(N\) (1 pour une plaque aimantée perpendiculairement, 1/3 pour une sphère, 0 pour une aiguille le long de son axe). L'énergie correspondante vaut \(\frac{\mu_0}{2}NM^2\) par unité de volume.

Pour le fer (\(M_s = 1{,}7\cdot10^6\) A/m), une plaque aimantée perpendiculairement paierait \(\frac{\mu_0}{2}M_s^2 \approx 1{,}8\cdot10^6\) J/m³. C'est énorme. Deux conséquences :
- **Anisotropie de forme** : une couche mince s'aimante dans son plan (\(N \approx 0\)), une aiguille le long de son axe. C'est pour cela que les têtes et les couches des disques durs ont des formes étudiées.
- **Domaines** : en découpant l'échantillon en domaines alternés, les charges de surface alternent aussi, et le champ de fuite ne s'étend plus qu'à une distance de l'ordre de la largeur \(D\) des domaines. L'énergie de fuite par unité de surface devient \(\sim \mu_0M_s^2D\) (à un facteur numérique près qui dépend de la géométrie).

**Ce que coûte une paroi.** La fiche fait le calcul : l'échange veut une paroi large (\(N\) grand), l'anisotropie la veut étroite. Le minimum donne \(N \sim 300\) spins pour le fer, soit \(300 \times 0{,}287\) nm \(\approx 90\) nm. À l'optimum, les deux coûts sont **égaux** (c'est toujours le cas quand on minimise \(a/N + bN\)).

**La taille des domaines.** Pour une plaque d'épaisseur \(L\) découpée en bandes de largeur \(D\), on paie \(\sigma L/D\) en parois et \(\sim \mu_0M_s^2D\) en champ de fuite (par unité de surface de la plaque). Le minimum donne \(D \propto \sqrt{\sigma L/\mu_0M_s^2}\) : les domaines **grandissent comme la racine** de la taille de l'échantillon. Sous une certaine taille (quelques dizaines de nm pour beaucoup de matériaux), une seule paroi coûte plus que tout le champ de fuite : le grain reste **monodomaine** (§ 9).

[[sim:paroi]]

:::box
**À retenir**
- Champ démagnétisant \(\mathbf H_d = -N\mathbf M\), même \(N\) que pour \(\mathbf P\). Énergie \(\frac{\mu_0}{2}NM^2\) : \(1{,}8\cdot10^6\) J/m³ pour une plaque de fer aimantée perpendiculairement.
- Domaines : on échange de l'énergie de fuite contre de l'énergie de paroi. \(D \propto \sqrt L\). Petits grains : monodomaines.
- Paroi : à l'optimum, coût d'échange = coût d'anisotropie.
:::

## 9. La coercivité : pourquoi un aimant résiste, et pourquoi moins que prévu

:::box
**Où on va**
Le cycle d'hystérésis de la fiche a un champ coercitif \(H_c\). D'où vient cette résistance au retournement ? On le voit sur un grain monodomaine, puis on découvre que les vrais aimants basculent **bien avant** la valeur prévue, et pourquoi.
:::

[AJOUT] **Un grain monodomaine** (modèle de Stoner-Wohlfarth). Son aimantation fait un angle \(\theta\) avec l'axe facile ; on applique \(H\) le long de cet axe. Énergie par volume :
\[ E(\theta) = K\sin^2\theta - \mu_0M_sH\cos\theta. \]
On pose \(H_K = 2K/(\mu_0M_s)\) et \(h = H/H_K\) : \(E = K[\sin^2\theta - 2h\cos\theta]\). \(E''(0) = 2K(1 + h)\) : la vallée en \(\theta = 0\) existe tant que \(h > -1\). Si l'aimantation est en \(\theta = 0\) et qu'on applique un champ opposé, **elle reste** dans sa vallée, même quand l'autre vallée est plus basse. Elle ne bascule que lorsque sa vallée disparaît, en \(h = -1\). Champ coercitif : \(H_c = H_K\). C'est la **mémoire** de l'aimant : deux états stables séparés par une barrière.

[[sim:sdsw]]

**Le paradoxe de Brown.** Pour Nd₂Fe₁₄B : \(K \approx 4{,}9\cdot10^6\) J/m³, \(M_s \approx 1{,}28\cdot10^6\) A/m, donc \(H_K \approx 6\cdot10^6\) A/m. La fiche donne \(H_c = 1{,}1\cdot10^6\) A/m : **cinq fois moins**. La raison : un vrai aimant ne bascule pas d'un bloc. Le retournement commence en un point faible (défaut, joint de grain, coin où l'anisotropie est réduite) où un petit domaine inversé apparaît (**nucléation**), puis sa paroi se propage. Tout le travail des fabricants d'aimants est de contrôler les joints de grains pour se rapprocher de \(H_K\).

**Doux et dur.** Pour Fe-Si : \(K \approx 3{,}6\cdot10^4\) J/m³, \(M_s \approx 1{,}6\cdot10^6\) A/m, \(H_K \approx 3{,}6\cdot10^4\) A/m, mais \(H_c = 24\) A/m, **mille fois moins**. Dans un matériau doux, l'aimantation ne tourne pas : ce sont les **parois** qui se déplacent, et un champ minuscule suffit si rien ne les ancre. Doux = parois libres ; dur = retournement difficile à nucléer.

:::box
**À retenir**
- Monodomaine : deux vallées, basculement quand la vallée occupée disparaît, \(H_c = H_K = 2K/\mu_0M_s\).
- Vrais aimants : \(H_c < H_K\) (nucléation sur les défauts). Doux : parois mobiles, \(H_c \ll H_K\).
:::

## 10. Les pertes : l'aire du cycle, et les courants de Foucault

:::box
**Où on va**
La fiche dit : pertes = aire du cycle. On chiffre ce que cela donne pour un transformateur, puis on ajoute l'autre source de pertes, les courants de Foucault, qui relie ce chapitre à l'effet de peau du doc « Ondes ».
:::

[AJOUT] **Hystérésis.** À chaque cycle, chaque m³ perd \(\oint H\,dB\). Pour un cycle presque rectangulaire de largeur \(2H_c\) et de hauteur \(2\hat B\) : \(\approx 4H_c\hat B\). Fe-Si, \(H_c = 24\) A/m, \(\hat B = 1{,}5\) T : 144 J/m³ par cycle. À 50 Hz : 7,2 kW/m³, soit **0,94 W/kg**. Ordre de grandeur des tôles réelles : environ 1 W/kg. Ces pertes sont proportionnelles à \(f\).

**Courants de Foucault.** Le flux alternatif induit des courants dans le fer conducteur, qui chauffent par effet Joule. Dans une tôle d'épaisseur \(d\) bien plus petite que l'épaisseur de peau, la puissance par volume vaut
\[ P = \frac{\pi^2f^2\hat B^2d^2\sigma}{6}. \]
Elle croît comme \(d^2\) et \(f^2\). Fe-Si (\(\sigma = 2\cdot10^6\) S/m), 50 Hz, 1,5 T : 0,30 W/kg pour \(d = 0{,}35\) mm, mais 9,7 W/kg pour \(d = 2\) mm. D'où les **tôles isolées empilées**.

**Le lien avec l'effet de peau.** \(\delta = \sqrt{2/(\mu\sigma\omega)}\), avec ici \(\mu = \mu_0\mu_r\) et \(\mu_r \approx 5000\) : \(\delta \approx 0{,}7\) mm à 50 Hz. Une tôle plus épaisse que \(\delta\) ne laisse même plus entrer le flux en son cœur. À quelques kHz, \(\delta\) devient trop petit pour des tôles : on passe aux **ferrites**, qui sont isolantes (pas de courants de Foucault).

[[sim:sdedd]]

:::box
**À retenir**
- Hystérésis \(\approx 4H_c\hat B\) par cycle et par m³, \(\propto f\). Fe-Si à 50 Hz : \(\sim 1\) W/kg.
- Foucault \(= \pi^2f^2\hat B^2d^2\sigma/6\), \(\propto f^2d^2\) : tôles fines, ou ferrites isolantes à haute fréquence.
- Épaisseur de peau dans le fer : \(\sim 0{,}7\) mm à 50 Hz, à cause de \(\mu_r\).
:::

## 11. Problèmes profonds

*Cherche chaque problème sans regarder, au moins 15 min, avant d'ouvrir le corrigé. Chacun mélange plusieurs idées du doc.*

### Problème 1. Deux ions, deux histoires

1. Applique Hund à Gd³⁺ (4f⁷) et à Fe²⁺ (3d⁶) : \(S\), \(L\), \(J\), \(g_J\), \(p\).
2. Les mesures donnent \(p \approx 8{,}0\) pour Gd³⁺ et \(p \approx 5{,}4\) pour Fe²⁺. Lequel est bien décrit, et pourquoi pas l'autre ?
3. Calcule pour Fe²⁺ la valeur « spin seul ». Conclus.

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Gd³⁺ : 7 électrons, un par orbitale f, spins parallèles. \(S = 7/2\), \(L = 0\), \(J = 7/2\), \(g_J = 1 + [J(J+1) + S(S+1) - 0]/[2J(J+1)] = 2\), \(p = 2\sqrt{63/4} \approx 7{,}94\). Fe²⁺ : \(S = 2\), \(L = 2\), plus qu'à moitié plein donc \(J = 4\), \(g_J = 1{,}5\), \(p \approx 6{,}71\).
2. Gd³⁺ : excellent accord (7,94 contre 8,0) : couche 4f profonde, champ cristallin faible, et de toute façon \(L = 0\). Fe²⁺ : 6,7 contre 5,4, désaccord : le champ cristallin éteint \(L\).
3. \(2\sqrt{S(S+1)} = 2\sqrt6 \approx 4{,}90\), bien plus proche de 5,4. L'orbite est presque entièrement éteinte ; le reste (5,4 − 4,9) vient d'un petit moment orbital réintroduit par le couplage spin-orbite.
:::

### Problème 2. Saturer un sel paramagnétique

Un sel contient \(n = 10^{28}\) ions/m³ de spin 1/2 (moment \(\mu_B\)).
1. \(\chi\) à 300 K et à 1 K ?
2. Quel champ faut-il pour atteindre \(M = 0{,}76\,M_s\) à 300 K ? à 1 K ?
3. On mesure \(M(B, T)\) à plusieurs températures. Montre que toutes les courbes doivent se superposer si on les trace en fonction d'une seule variable. Laquelle ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\chi = \mu_0n\mu_B^2/k_BT\) : \(2{,}6\cdot10^{-4}\) à 300 K, \(7{,}8\cdot10^{-2}\) à 1 K (300 fois plus).
2. \(\tanh 1 = 0{,}76\), donc \(\mu_BB = k_BT\) : \(B = k_BT/\mu_B\) = 447 T à 300 K, 1,49 T à 1 K.
3. \(M/M_s = \tanh(\mu_BB/k_BT)\) ne dépend que de \(B/T\). Toutes les courbes \(M(B/T)\) se superposent : c'est le test expérimental classique de la fonction de Brillouin (et de l'absence d'interactions).
:::

### Problème 3. Faire léviter de l'eau

Une goutte d'eau (\(\chi = -0{,}91\cdot10^{-5}\), \(\rho = 1000\) kg/m³) est au-dessus d'un électroaimant.
1. Montre que l'énergie magnétique d'un petit volume \(V\) est \(-\frac{\chi}{2\mu_0}B^2V\) (pour \(|\chi| \ll 1\)), et déduis la force verticale.
2. Quelle valeur de \(B\,dB/dz\) faut-il pour léviter ?
3. Un électroaimant fait 16 T au centre et le champ tombe à 0 sur environ 10 cm. Est-ce plausible ? Pourquoi un morceau de cuivre lévite-t-il moins facilement qu'une goutte d'eau, alors que \(|\chi_\text{Cu}|\) est un peu plus grand ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Moment induit \(\mathbf m = \chi V\mathbf B/\mu_0\), énergie \(-\int_0^B m\,dB' = -\frac{\chi V}{2\mu_0}B^2\). Avec \(\chi < 0\), l'énergie **augmente** avec \(B\) : la goutte est poussée vers les champs faibles. Force \(F_z = \frac{\chi V}{\mu_0}B\frac{dB}{dz}\). Avec \(\chi < 0\), elle est de signe opposé à \(dB/dz\) : au-dessus d'un aimant, \(B\) décroît vers le haut (\(dB/dz < 0\)), donc \(F_z > 0\) : la goutte est poussée vers le haut.
2. \(\frac{|\chi|}{\mu_0}B\frac{dB}{dz} = \rho g\) : \(B\frac{dB}{dz} = \frac{4\pi\cdot10^{-7} \times 1000 \times 9{,}81}{0{,}91\cdot10^{-5}} \approx 1{,}4\cdot10^3\) T²/m.
3. Ordre de grandeur : \(B\,dB/dz \sim 16 \times 16/0{,}1 \approx 2{,}6\cdot10^3\) T²/m au mieux : oui, possible (c'est l'expérience de la grenouille, faite à 16 T). Le cuivre a \(|\chi| \approx 10^{-5}\) mais une masse volumique 8,9 fois plus grande : il lui faut \(\approx 8\) fois plus de \(B\,dB/dz\). Ce qui compte est \(|\chi|/\rho\).
:::

### Problème 4. Weiss à l'épreuve des nombres

Fer : \(T_c = 1043\) K. Modèle de Weiss pour des spins 1/2.
1. Calcule le champ moléculaire à \(T = 0\). Compare à l'énergie dipolaire entre voisins (§ 6).
2. Que vaut \(M/M_s\) à \(T = 0{,}9\,T_c\) ? Compare l'approximation \(\sqrt{3(1 - T/T_c)}\) et la solution exacte de \(m = \tanh(m/0{,}9)\) (itère \(m \leftarrow \tanh(m/0{,}9)\) depuis \(m = 1\)).
3. À \(T = 1{,}1\,T_c\), \(\chi\) est-il plus grand ou plus petit que celui d'un paramagnétique sans interactions à la même température ? De quel facteur ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(B_m = k_BT_c/\mu_B = 1{,}38\cdot10^{-23} \times 1043/9{,}27\cdot10^{-24} \approx 1{,}55\cdot10^3\) T. Énergie \(\mu_BB_m = k_BT_c\), soit 1043 K, contre 0,04 K pour les dipôles : facteur \(\sim 2\cdot10^4\). Ce ne peut pas être magnétique.
2. Approximation : \(\sqrt{0{,}3} \approx 0{,}55\). Exact : 0,525. L'approximation surestime un peu, car elle néglige les termes suivants de \(\tanh\) ; elle devient exacte quand \(T \to T_c\).
3. Curie-Weiss \(C/(T - T_c) = C/(0{,}1T_c)\), Curie \(C/(1{,}1T_c)\). Rapport 11 : les voisins amplifient la réponse d'un facteur \(T/(T - T_c)\), qui diverge en \(T_c\).
:::

### Problème 5. Lire une courbe \(1/\chi(T)\)

Trois matériaux A, B, C. Au-dessus de 150 K, \(1/\chi\) est une droite pour chacun ; prolongées, les droites coupent l'axe des \(T\) en \(T = 0\) (A), \(T = +40\) K (B), \(T = -60\) K (C).
1. Que dire de chacun au-dessus de 150 K ?
2. Que prévois-tu à basse température pour B et pour C ?
3. Un étudiant dit : « C a \(\theta < 0\), donc C est diamagnétique. » Corrige-le.

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Tous les trois sont paramagnétiques (\(\chi > 0\), en \(1/T\) décalé). A : moments sans interaction (Curie). B : interactions ferromagnétiques (Curie-Weiss, \(\theta = +40\) K). C : interactions antiferromagnétiques (\(\chi = C/(T + 60)\)).
2. B : ordre ferromagnétique vers 40 K (en champ moyen, \(T_c = \theta\)). C : ordre antiferromagnétique à une température \(T_N\) de l'ordre de quelques dizaines de K (en champ moyen à deux sous-réseaux, \(T_N = \theta\) ; en pratique \(T_N\) est souvent plus petit que \(\theta\)), avec un maximum de \(\chi\) en \(T_N\).
3. Faux : \(\chi\) de C est **positif** à toute température mesurée. Le signe de \(\theta\) dit le signe des interactions, pas le signe de \(\chi\). Un diamagnétique a \(\chi < 0\) et constant : pas de droite en \(1/\chi\) du tout.
:::

### Problème 6. Pourquoi les couches minces s'aimantent dans leur plan

Une couche de fer de 10 nm d'épaisseur, \(M_s = 1{,}7\cdot10^6\) A/m. Anisotropie cristalline \(K \approx 4{,}8\cdot10^4\) J/m³.
1. Calcule l'énergie démagnétisante par m³ si la couche est aimantée perpendiculairement, puis dans son plan.
2. Compare à l'anisotropie cristalline. Dans quelle direction l'aimantation se met-elle ?
3. Quel lien avec la plaque de diélectrique perpendiculaire du doc « Ondes » ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Perpendiculaire (\(N = 1\)) : \(\frac{\mu_0}{2}M_s^2 \approx 1{,}8\cdot10^6\) J/m³. Dans le plan (\(N \approx 0\)) : \(\approx 0\).
2. \(1{,}8\cdot10^6 \gg 4{,}8\cdot10^4\) : l'anisotropie de forme gagne d'un facteur 40. L'aimantation se couche dans le plan. (Pour obtenir une aimantation perpendiculaire, il faut des matériaux à très forte anisotropie d'interface, comme dans les mémoires magnétiques modernes.)
3. Même mathématique : charges \(\mathbf M\cdot\mathbf n\) (ou \(\mathbf P\cdot\mathbf n\)) sur les grandes faces, champ \(-N\mathbf M\) (ou \(-N\mathbf P/\varepsilon_0\)) avec \(N = 1\). Le diélectrique perpendiculaire écrante au maximum ; le ferro perpendiculaire paie le maximum d'énergie.
:::

### Problème 7. Le cahier des charges d'un aimant d'éolienne

Nd₂Fe₁₄B : \(K = 4{,}9\cdot10^6\) J/m³, \(M_s = 1{,}28\cdot10^6\) A/m, \(H_c\) mesuré \(1{,}1\cdot10^6\) A/m, \(T_c \approx 585\) K.
1. Calcule \(H_K\). Pourquoi \(H_c < H_K\) ?
2. En fonctionnement, l'aimant chauffe. Que deviennent \(K\) et \(M_s\) quand \(T\) se rapproche de \(T_c\) ? Que devient le risque de désaimantation ?
3. Pourquoi ajoute-t-on souvent du dysprosium aux joints de grains ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(H_K = 2K/(\mu_0M_s) = 2 \times 4{,}9\cdot10^6/(1{,}26\cdot10^{-6} \times 1{,}28\cdot10^6) \approx 6{,}1\cdot10^6\) A/m. \(H_c\) est 5,5 fois plus petit : le retournement commence localement sur des défauts (nucléation), pas par rotation d'un bloc (paradoxe de Brown).
2. Les deux diminuent et s'annulent à \(T_c\) (l'ordre disparaît). \(H_c\) baisse avec \(T\) : un champ inverse que l'aimant supporte à froid peut le désaimanter à chaud. D'où la température de fonctionnement comme paramètre critique (et incertain) en simulation.
3. Dy augmente l'anisotropie locale là où la nucléation commence (joints de grains) : on relève \(H_c\) sans trop réduire \(M_s\) dans le volume.
:::

### Problème 8. Le transformateur d'avion

Un transformateur à 50 Hz utilise des tôles Fe-Si de 0,35 mm, \(\hat B = 1{,}5\) T. Les avions utilisent du 400 Hz.
1. Estime les pertes par hystérésis et par Foucault à 50 Hz (W/kg).
2. Même noyau à 400 Hz : nouvelles pertes ? Quelle part domine ?
3. Que faut-il changer pour 400 Hz ? Pourquoi les réseaux d'avion utilisent-ils malgré tout 400 Hz ? (indice : pour transmettre la même puissance, que faut-il comme section de noyau quand \(f\) augmente ?)

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Hystérésis \(4H_c\hat Bf/\rho = 4 \times 24 \times 1{,}5 \times 50/7650 \approx 0{,}94\) W/kg. Foucault \(\pi^2f^2\hat B^2d^2\sigma/(6\rho) \approx 0{,}30\) W/kg.
2. Hystérésis × 8 : 7,5 W/kg. Foucault × 64 : 19 W/kg. Foucault domine.
3. Tôles plus fines (0,1 mm : Foucault divisé par \(3{,}5^2 \approx 12\)) et souvent un \(\hat B\) plus faible. Malgré cela, 400 Hz est rentable : la tension induite vaut \(V = N\,\omega\,\hat B\,S\) ; à \(V\) et \(\hat B\) donnés, la section \(S\) du noyau est 8 fois plus petite. Un transformateur bien plus **léger**, ce qui compte plus que les pertes en avion.
:::

## 12. Derniers retranchements

*Chaque question demande un raisonnement, pas un souvenir. Écris ta justification avant de cliquer.*

:::qcm Magnétisme : questions profondes
1. En physique purement classique, à l'équilibre thermique, l'aimantation d'un matériau est…
a) positive (paramagnétique)
b) négative (diamagnétique)
c) nulle
d) ça dépend du matériau
= c · Bohr–van Leeuwen : \(B\) entre par \(\mathbf p - q\mathbf A\), qui disparaît dans l'intégrale sur \(\mathbf p\).
2. Pourquoi le moment diamagnétique d'un atome est-il opposé au champ pour les deux sens de rotation des électrons ?
a) parce que les électrons tournent tous dans le même sens
b) loi de Lenz : le champ induit pendant l'allumage s'oppose toujours à la variation de flux
c) parce que \(g = 2\)
d) parce que le spin s'aligne
= b · L'un accélère, l'autre ralentit, mais les deux \(\Delta\mu\) sont opposés à \(B\).
3. Le diamagnétisme ne dépend pas de la température parce que…
a) il est trop faible
b) il n'y a rien à aligner contre l'agitation thermique : le moment est induit dans chaque orbite
c) il n'existe qu'à basse température
d) les électrons sont gelés
= b · Contrairement au para, aucune compétition alignement/agitation.
4. Les ions Fe²⁺ dans un cristal ont un moment mesuré proche de la valeur « spin seul ». La cause :
a) les règles de Hund ne s'appliquent pas
b) le champ cristallin éteint le moment orbital
c) le spin est éteint
d) le diamagnétisme compense
= b · Les ions 3d sont exposés au champ des voisins ; les 4f sont protégés.
5. Un paramagnétique de spin 1/2 à 300 K. Pour atteindre la moitié environ de la saturation, il faut un champ de l'ordre de…
a) 1 mT
b) 1 T
c) quelques centaines de teslas
d) \(10^6\) T
= c · \(\tanh x \approx 0{,}5\) pour \(x \approx 0{,}55\) : \(B \approx 0{,}55 \times 447 \approx 250\) T.
6. On trace \(M\) en fonction de \(B/T\) pour un sel paramagnétique mesuré à 2 K, 4 K et 10 K. Les courbes…
a) sont décalées en \(T\)
b) se superposent, s'il n'y a pas d'interactions
c) se croisent en un point
d) sont des droites
= b · \(M/M_s\) est une fonction de \(\mu_BB/k_BT\) seulement.
7. Pourquoi \(\chi_\text{Pauli}\) ne dépend-il pas de \(T\) ?
a) les électrons de conduction n'ont pas de spin
b) seuls les électrons à \(\mu_BB\) près de \(E_F\) peuvent se retourner, et leur nombre ne dépend pas de \(T\) tant que \(k_BT \ll E_F\)
c) parce que \(E_F\) dépend de \(T\)
d) parce que le diamagnétisme compense
= b · C'est le principe de Pauli qui bloque les autres.
8. L'interaction responsable du ferromagnétisme du fer est fondamentalement…
a) l'interaction entre dipôles magnétiques
b) la répulsion électrique entre électrons, rendue dépendante du spin par le principe de Pauli
c) la gravitation
d) l'interaction nucléaire
= b · Les dipôles donnent 0,04 K ; il faut ~1000 K.
9. Dans le modèle de Weiss, pourquoi n'y a-t-il pas d'aimantation spontanée au-dessus de \(T_c\) ?
a) le champ moléculaire disparaît
b) la pente de \(\tanh(mT_c/T)\) en 0 est < 1 : la seule intersection avec \(y = m\) est \(m = 0\)
c) les spins disparaissent
d) \(\lambda\) change de signe
= b · Résolution graphique.
10. Près de \(T_c\) (en dessous), le modèle de Weiss prévoit \(M \propto\)…
a) \(T_c - T\)
b) \((T_c - T)^{1/2}\)
c) \(1/(T_c - T)\)
d) \(e^{-T/T_c}\)
= b · \(m^2 \approx 3(1 - T/T_c)\).
11. Le « champ moléculaire » de 1000 T dans le fer…
a) dévierait fortement une boussole placée dans le métal
b) est une façon d'écrire l'énergie d'échange ; ce n'est pas un champ magnétique réel
c) existe seulement à la surface
d) est créé par les noyaux
= b · Aucun champ réel de 1000 T n'existe dans le fer.
12. Une couche mince ferromagnétique sans anisotropie particulière s'aimante…
a) perpendiculairement à son plan
b) dans son plan, car aimantée perpendiculairement elle paierait \(\frac{\mu_0}{2}M_s^2\)
c) au hasard
d) elle ne s'aimante pas
= b · Facteur démagnétisant \(N = 1\) perpendiculairement, \(\approx 0\) dans le plan.
13. Un grain monodomaine aimanté « vers le haut » reçoit un champ vers le bas égal à \(0{,}5\,H_K\). Il…
a) bascule immédiatement, car l'état « bas » est maintenant le plus bas en énergie
b) reste vers le haut : sa vallée existe encore (\(h > -1\))
c) se désaimante
d) tourne à 90°
= b · Le basculement attend la disparition de la vallée occupée : c'est l'hystérésis.
14. Les aimants réels ont un champ coercitif bien plus petit que \(H_K\) parce que…
a) \(K\) est surestimé
b) le retournement commence localement sur des défauts (nucléation) puis se propage par une paroi
c) les mesures sont fausses
d) la température est trop basse
= b · Paradoxe de Brown.
15. Dans un transformateur, on divise l'épaisseur des tôles par 2. Les pertes par courants de Foucault…
a) sont divisées par 2
b) sont divisées par 4
c) ne changent pas
d) doublent
= b · \(P \propto d^2\) ; l'hystérésis, elle, ne change pas.
:::
