# Conducteurs quantiques mésoscopiques
*Fiche QCM — Smart Devices (C. Feuillet-Palma, slides du 06/10/2026, 131 slides ; la version 2025 de 132 slides a le même contenu) + examen 2024, partie A*

:::box
**Mode d'emploi (1 h 30).** **1.** Lis la fiche, 45 min. **2.** Fais le QCM *sans* la fiche, 20 min. **3.** Corrige et recopie tes erreurs dans ton carnet, 15 min.
**Règle du QCM :** chaque case est un vrai/faux indépendant.
**Légende.** [SLIDES] écrit sur les transparents. [EXPLICATION] un point des slides que je développe. [AJOUT] hors slides, priorité basse.
**Ce que tu peux survoler.** Beaucoup de slides montrent des expériences et des images (fabrication, photos, articles). Le QCM porte surtout sur les **échelles**, le **quantum de conductance**, **Landauer**, **Aharonov-Bohm**, le **graphène** et la **jonction tunnel magnétique**.
:::

## L'idée du cours en trois phrases [EXPLICATION]

À l'échelle atomique, un électron est une onde. À l'échelle macroscopique, il se comporte comme une bille qui rebondit : c'est la loi d'Ohm. Entre les deux, sur des tailles de quelques nm à quelques µm et à basse température, l'électron garde sa phase sur tout le conducteur : c'est la **physique mésoscopique**, où la loi d'Ohm ne marche plus.

## 1. L'électron dans un solide [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Les chapitres précédents traitaient la matière par des grandeurs moyennes (\(\varepsilon_r\), \(\chi\), \(\sigma\)). Ici on descend à l'échelle où l'électron se comporte comme une **onde**. Point de départ : rappeler ce qu'est un électron dans un cristal (onde de Bloch, bandes), avant de voir quand cette nature d'onde se voit dans la conduction.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- L'électron est une onde \(\Psi\) ; dans un cristal, une onde de Bloch.
- En bord de zone de Brillouin (\(k=\pm\pi/a\)), onde stationnaire : c'est l'origine des bandes interdites.
:::

- L'électron est décrit par une **fonction d'onde** \(\Psi(\mathbf{r}, t)\) ; \(|\Psi|^2\) est la probabilité de le trouver en \(\mathbf{r}\) à l'instant \(t\).
- **Électron libre** : onde plane \(\Psi = \frac{1}{\sqrt{V}}e^{i\mathbf{k}\cdot\mathbf{r}}\), énergie \(E = \frac{\hbar^2}{2m}(k_x^2 + k_y^2 + k_z^2)\) (parabole).
- **Dans un cristal**, le potentiel \(V(\mathbf{r})\) a la périodicité du réseau. Les solutions sont des **ondes de Bloch** : \(\Psi = u_k(\mathbf{r})\,e^{i\mathbf{k}\cdot\mathbf{r}}\), avec \(u_k\) périodique comme le réseau.
- **Zone de Brillouin** : la « cellule » de l'espace des \(\mathbf{k}\) (\(b = 2\pi/a\)). En bord de zone (\(k = \pm\pi/a\)), une onde stationnaire s'établit, aucune énergie n'est propagée : un **gap** s'ouvre. [EXPLICATION] D'où les bandes de valence (BV) et de conduction (BC).

[[sim:bande]]

## 2. Le transport classique [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
On a vu l'électron comme une onde (partie 1). Mais dans un fil ordinaire, la loi d'Ohm marche très bien sans mécanique quantique. On rappelle donc le **transport classique** (Drude, \(G=\sigma S/L\)) : c'est la référence à laquelle on comparera les résultats quantiques de la partie 4.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Classique : \(G=\sigma S/L\), \(\sigma=ne^2\tau/m\) (Drude). Les résistances en série s'additionnent.
:::

\[ V = RI, \qquad I = GV, \qquad G = \sigma\frac{S}{L}, \qquad \sigma = \frac{ne^2\tau}{m}\ \ (\text{Drude-Sommerfeld}) \]
\(G\) : conductance (S) ; \(\sigma\) : conductivité ; \(S\) : section ; \(L\) : longueur ; \(\tau\) : temps moyen entre deux collisions ; \(n\) : densité d'électrons ; \(m\) : masse effective.

## 3. Les échelles caractéristiques [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Classique (partie 2) ou quantique (partie 1) : qu'est-ce qui décide ? Des **longueurs** : la distance entre collisions \(l_e\), la distance sur laquelle l'électron garde sa phase \(L_\phi\), comparées à la taille \(L\) du conducteur. Cette partie dit quand on sort de la loi d'Ohm et entre dans le régime mésoscopique.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- \(l_e=v_F\tau\) : distance entre collisions élastiques, ne dépend pas de \(T\).
- \(L_\phi(T)\) : distance où l'électron garde sa phase, limitée par les collisions inélastiques (phonons, e-e, spin-flip). ~30 nm à 300 K, ~µm à 4 K.
- \(L<l_e\) : balistique. \(L<L_\phi\) : mésoscopique, la loi d'Ohm ne marche plus (\(R_{1+2}\ne R_1+R_2\)). Il faut petit et froid.
:::

Deux longueurs décident du comportement :
- **libre parcours moyen élastique** \(l_e = v_F\tau\) : distance moyenne entre deux collisions *élastiques*. [EXPLICATION] (\(v_F\) : vitesse de Fermi ; collisions sur des impuretés, des défauts.) Ces collisions dévient l'électron sans détruire sa phase. \(l_e\) ne dépend pas de la température.
- **longueur de cohérence de phase** \(L_\phi(T)\) : distance sur laquelle l'électron garde sa phase. Elle est limitée par les collisions *inélastiques* : **phonons** (vibrations du réseau), **collisions électron-électron**, **impuretés magnétiques** (retournement de spin). Elle **dépend de** \(T\).

**Ordres de grandeur de \(L_\phi\)** [SLIDES] **:** \(\sim\)30 nm à 300 K ; \(\sim\)µm à 4 K ; \(>\) µm sous 0,1 K (slide 27 ; la slide 21 dit « \(\sim\)1 µm à 100 mK dans un semi-conducteur »).

[[sim:slphi]]


**Échelle des longueurs** [SLIDES] (en Å) : distance atomique \(a_0 \sim 0{,}5\) ; longueur d'onde de Fermi \(\lambda_F \sim 10\)–300 ; \(l_e \sim 100\)–\(10^5\) ; puis \(L_\phi\), puis la taille macroscopique \(L \gg L_\phi\).

| Régime | Condition | Ce que fait l'électron [EXPLICATION] |
|---|---|---|
| diffusif | \(l_e < W < L\) | rebondit beaucoup, marche au hasard |
| quasi-balistique | \(W < l_e < L\) | rebondit surtout sur les bords |
| balistique | \(W < L < l_e\) | traverse sans collision |
| **mésoscopique** | \(L < L_\phi\) | garde sa phase : conducteur **cohérent** |

(\(W\) : largeur, \(L\) : longueur du conducteur.)

[[sim:transport]]

**Conséquences de la cohérence** [SLIDES] **:** \(R_{1+2} \ne R_1 + R_2\) en série, \(G_{1+2} \ne G_1 + G_2\) en parallèle, \(G \ne \sigma S/L\). Il faut une **basse dimension** et une **basse température**.

[[sim:sserie]]


**Applications** [SLIDES] **:** loi de Moore (le nombre de transistors double tous les \(\sim\)2 ans) ; Kilby, 1958 : \(\sim\)100 µm ; aujourd'hui, quelques nm (2,5 nm). Feynman, 1959 : « There is plenty of room at the bottom ».


## 4. Le conducteur comme guide d'ondes

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 3 a montré que dans un conducteur très petit, l'électron garde sa phase et ne subit pas de collision. Il faut alors le traiter comme une onde dans un **guide d'onde** (même idée que les modes vus en ondes électromagnétiques). On en tire la formule de Landauer : la conductance compte les modes qui passent.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Un conducteur étroit est un guide d'onde : nombre fini \(N\) de modes.
- Chaque mode parfait apporte \(G_0=2e^2/h\) (avec spin) : résistance \(h/2e^2\approx12{,}9\) kΩ même sans collision.
- Landauer : \(G=\frac{2e^2}{h}\sum D_n\) (conductance = transmission). Deux chemins cohérents : terme d'interférence, \(G\ne G_a+G_b\).
:::

### Les modes de conduction [SLIDES]

Un conducteur étroit se comporte comme un guide d'onde pour les électrons : seul un nombre fini \(N\) de **modes** (canaux) peut le traverser.

| Conducteur | Nombre de modes | Pour \(W = 10\) nm |
|---|---|---|
| 3D (ruban de Cu, Ag) | \(N \sim 4W^2/\lambda_F^2\) | 1 à \(5\cdot10^3\) |
| 2D (gaz 2D AlGaAs, graphène) | \(N = 2W/\lambda_F\) | \(\sim\)1 à 10 |
| 1D (nanotube de carbone) | \(N = 2\) | \(W = 0{,}8\)–3 nm |

Un nanotube est un feuillet de graphène enroulé. Selon l'axe d'enroulement, \(\sim\)1/3 sont **métalliques**, \(\sim\)2/3 **semi-conducteurs**.

[[sim:smodes]]


### Conductance d'un conducteur parfait [SLIDES]

**Un mode, sans spin.** Avec une tension \(V\), chaque paquet d'onde porte l'énergie \(\Delta E = eV\). La relation de Heisenberg \(\Delta E\,\tau \sim h\) donne \(\tau \sim h/eV\) entre deux électrons. Le courant vaut \(I = e/\tau = (e^2/h)\,V\), donc
\[ G = \frac{e^2}{h}, \qquad R = \frac{h}{e^2} \approx 25{,}8\ \text{k}\Omega. \]
Conductance finie, résistance non nulle, **même sans aucune collision**.

\(N\) **modes sans spin** [SLIDES] (slide 39 de la version 2025) : \(G = N\,e^2/h\) ; chaque mode parfait apporte \(e^2/h\).

\(N\) **modes, avec spin** (le spin double le nombre de canaux) :
\[ G = N\frac{2e^2}{h}, \qquad G_0 = \frac{2e^2}{h} \approx 7{,}75\cdot10^{-5}\ \text{S}, \qquad R_0 = \frac{h}{2e^2} \approx 12{,}9\ \text{k}\Omega \]

\(G_0\) est le **quantum de conductance**. « Nano veut dire haute impédance » [SLIDES] : ruban 3D de 10 nm, \(R \sim 2\)–13 Ω ; gaz 2D, \(R \sim 1\)–13 kΩ ; nanotube, \(R \sim 1\)–13 kΩ.

### Formule de Landauer [SLIDES]

Si un mode \(n\) n'est transmis qu'avec la probabilité \(D_n\) (entre 0 et 1), avec \(|t|^2 = 1 - |r|^2\) (\(t\) et \(r\) : amplitudes transmise et réfléchie) :
\[ G = \frac{2e^2}{h}\sum_{n=1}^{N} D_n \qquad (\text{formule de Landauer : conductance = transmission}) \]

**Deux chemins cohérents A et B** (slides 102–103) : \(G_{a+b} = \frac{2e^2}{h}\big[T_a + T_b + 2\sqrt{T_aT_b}\cos\big(k_F(l_a - l_b)\big)\big] \ne G_a + G_b\). [EXPLICATION] Le terme en cosinus est une interférence entre les deux chemins, comme les fentes d'Young. En série aussi, \(R_{a+b} \ne R_a + R_b\). La formule de Landauer reste valable jusqu'à l'échelle atomique (contacts atomiques, jonctions à cassure).


## 5. Fabriquer et mesurer

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 4 était théorique. Ici on voit comment on **fabrique** ces conducteurs (lithographie, nanotubes, gaz 2D) et comment on **mesure** les effets prédits : plateaux du contact ponctuel quantique, Fabry-Pérot électronique dans un nanotube, interféromètres. C'est la preuve expérimentale de la partie 4.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Nanotube entre deux électrodes = boîte quantique / Fabry-Pérot électronique, \(\Delta E=hv_F/2L\) ; régimes Fabry-Pérot, Kondo, blocage de Coulomb.
- Gaz 2D (AlGaAs/GaAs) + contact ponctuel quantique : plateaux de conductance de \(2e^2/h\). Sous champ : états de bord, interféromètres.
:::

### Fabrication [SLIDES]

Nanotubes par dépôt chimique en phase vapeur (CVD : CH_{4}, H_{2}, Ar). Circuits par **lithographie électronique** : un faisceau d'électrons dessine dans une résine (PMMA). Longueur d'onde des électrons (de Broglie) : \(\lambda = h/p\) avec \(E = \frac12mv^2 = eV\), soit \(\lambda \approx 1{,}24/\sqrt{V}\) nm ; à 10 kV, \(\lambda = 0{,}0124\) nm ; résolution du MEB \(\approx 0{,}75\) nm.

[[sim:sbroglie]]


### Spectroscopie d'un nanotube [SLIDES]

Le nanotube entre deux électrodes (réservoirs L et R), avec une grille \(V_G\), forme une **boîte quantique**. En régime balistique, il se comporte comme un **interféromètre de Fabry-Pérot électronique** : les ondes font des allers-retours entre les deux contacts. Espacement des niveaux :
\[ \Delta E = \frac{hv_F}{2L}. \]
Dans le plan \((V_G, V_{SD})\), on voit des **losanges** ; \(G\) va jusqu'à \(N\,2e^2/h = 4e^2/h\) (\(N = 2\)). Selon le couplage aux électrodes, trois régimes : **Fabry-Pérot**, **Kondo**, **blocage de Coulomb**.

[[sim:fabry]]

### Gaz d'électrons 2D et contact ponctuel quantique [SLIDES]

Une **hétérostructure** AlGaAs/GaAs piège les électrons dans un puits quantique à l'interface : c'est un gaz d'électrons bidimensionnel (\(E_F \approx 10\) meV). Une grille crée un étranglement réglable : le **contact ponctuel quantique** (QPC). Quand on ouvre la grille, les modes s'ouvrent un par un (\(D_n\) passe de 0 à 1) : la conductance monte par **plateaux** de \(2e^2/h\) (Van Wees et al., 1988).

[[sim:landauer]]

### Interféromètres électroniques [SLIDES]

Sous champ magnétique, le courant circule par des **états de bord**, des canaux le long des bords, équipotentiels. [EXPLICATION] Dans l'interféromètre, les QPC jouent le rôle des **lames séparatrices** (figure de la slide 77). Interféromètre de **Mach-Zehnder** : \(I_{D1} \propto \cos^2(\Delta\varphi/2)\), \(I_{D2} \propto \sin^2(\Delta\varphi/2)\), avec \(\Delta\varphi\) la différence de phase entre les deux bras.

[[sim:machz]]

## 6. Le graphène [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Après les conducteurs fabriqués (partie 5), un matériau qui est mésoscopique « naturellement » : le **graphène**, une seule couche d'atomes de carbone. Sa structure donne aux électrons une dispersion inhabituelle (cônes de Dirac), qui explique sa grande mobilité.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Graphène : carbone sp², gap nul, symétrie électron-trou, dispersion linéaire (cônes de Dirac), forte mobilité. ARPES mesure la dispersion.
:::

- Carbone **hybridé sp²** (liaisons dans un plan, réseau en nid d'abeille) ; le diamant est sp³.
- Histoire : graphite connu depuis le XVI^{e} siècle ; crayon 1779 ; fullerènes 1985 (Kroto, Curl, Smalley, Nobel 1996) ; nanotubes 1991 (Iijima) ; théorie de bandes de Wallace (1947) ; graphène isolé par Novoselov, Geim (et De Heer). [AJOUT] Nobel de Geim et Novoselov en 2010.
- Électronique : **gap nul** (semi-métal), **symétrie électron-trou**, **dispersion linéaire** (cônes aux points \(K\), \(K'\) sur la figure ; [EXPLICATION] appelés « cônes de Dirac »), **très haute mobilité** à température ambiante.
- Slide 90 : sur un wafer de Si oxydé (couleur de référence), on distingue graphène, bicouche et couches plus épaisses. [EXPLICATION] On le repère donc au microscope optique, par contraste de couleur.
- **ARPES** (photoémission résolue en angle) : mesure directement la relation de dispersion, \(h\nu = \varepsilon_f - \varepsilon_i\), \(\mathbf{k} = \mathbf{k}_f - \mathbf{k}_i\).

[[sim:sdirac]]


## 7. Effet Aharonov-Bohm [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 5 a montré des interférences d'électrons. Ici, un cas particulier : un anneau traversé par un flux magnétique. Le flux déphase les deux chemins, même si le champ ne touche pas les électrons : c'est l'**effet Aharonov-Bohm**, la preuve la plus nette que l'électron garde sa phase sur tout l'anneau.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Anneau traversé par un flux \(\Phi\) : les deux chemins se déphasent de \(2\pi\Phi/\Phi_0\), \(\Phi_0=h/e\).
- La résistance oscille avec une période \(h/e\) en flux (à ne pas confondre avec \(h/2e\) en supra).
:::

Un anneau de cuivre (\(\sim\)1 µm) traversé par un flux magnétique \(\Phi\) : l'électron passe par les deux bras, comme dans les fentes d'Young. Si \(L < L_\phi\), les deux ondes interfèrent. Le potentiel vecteur \(\mathbf{A}\) (\(\mathbf{B} = \mathbf{rot}\,\mathbf{A}\)) entre dans le hamiltonien \(H = \frac{1}{2m}(\mathbf{p} + e\mathbf{A})^2\) et déphase l'électron :
\[ \Delta\theta = \Delta\theta_0 + 2\pi\frac{\Phi}{\Phi_0}, \qquad \Phi_0 = \frac{h}{e}\ \ (\text{quantum de flux}) \]
\(\Rightarrow\) la résistance **oscille avec une période** \(\Phi_0\) en flux. [EXPLICATION] Ici \(\Phi_0 = h/e\) (un électron) ; en supraconductivité, \(\Phi_0 = h/2e\) (paires de Cooper). Slide 105 : le moment conjugué est \(\mathbf{p} = m\mathbf{v} + q\mathbf{A}\). Il existe aussi un effet Aharonov-Bohm **non local** (« theorist blob »).

[[sim:ab]]

## 8. Spintronique et jonction tunnel magnétique [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Jusqu'ici on utilisait la charge et la phase de l'électron. Ici on utilise son **spin**, en reliant ce chapitre au magnétisme : une couche magnétique trie les électrons selon leur spin. Application : la jonction tunnel magnétique, dont la résistance dépend de l'orientation relative de deux couches (têtes de lecture, mémoires).
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Spintronique : une électrode magnétique polarise le courant en spin.
- Jonction tunnel : \(G_P\propto N_\uparrow^2+N_\downarrow^2\), \(G_{AP}\propto2N_\uparrow N_\downarrow\), donc \(R_{AP}>R_P\) ; TMR \(=2P^2/(1-P^2)\).
:::

**Spintronique** : utiliser le spin de l'électron (prix Nobel A. Fert, 2007). Pour convertir un courant de charge en courant de spin : utiliser une électrode magnétique. [EXPLICATION] Une électrode **ferromagnétique** (F) a plus d'électrons d'un spin que de l'autre (figure) : elle polarise le courant.

**Jonction tunnel magnétique** : F_{1} / isolant / F_{2}. Modèle de Jullière :
\[ P = \frac{N_\uparrow - N_\downarrow}{N_\uparrow + N_\downarrow}, \qquad G_P \propto |T|^2(N_\uparrow^2 + N_\downarrow^2), \qquad G_{AP} \propto |T|^2\,2N_\uparrow N_\downarrow, \qquad \text{TMR} = \frac{R_{AP} - R_P}{R_P} = \frac{2P^2}{1 - P^2} \]
\(P\) : polarisation en spin ; \(N_{\uparrow,\downarrow}\) : densités d'états des deux spins ; P/AP : aimantations parallèles/antiparallèles ; TMR : magnétorésistance tunnel. On a \(R_{AP} > R_P\). Les deux électrodes ont des **champs coercitifs différents** (\(H_{cL}\), \(H_{cR}\)) : en balayant \(H\), l'une bascule avant l'autre, l'état antiparallèle apparaît, la résistance fait un saut (signal de spin). Dans un nanotube entre deux électrodes F, celles-ci jouent le rôle de **polariseur** et d'**analyseur**, comme en optique.

[[sim:tmr]]

## 9. L'examen 2024, partie physique mésoscopique [EXAMEN]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Tu as vu tout le cours. Ici, les questions de l'**examen 2024** et les réponses attendues : c'est l'endroit pour vérifier que tu sais répondre en quelques lignes, avec les bons ordres de grandeur.
:::

Questions ouvertes (30 min, 10 points). Voici les réponses attendues ; la copie scannée en contient d'inexactes.

**1. Qu'est-ce que la physique mésoscopique ?** Placer les longueurs sur un axe, puis les définir.
- Axe [SLIDES] (slide 23) : \(a_0 \sim 0{,}5\) Å < \(\lambda_F \sim 10\)–\(300\) Å < \(l_e \sim 100\)–\(10^5\) Å < \(L_\phi\) < \(L\). Balistique : de \(\lambda_F\) à \(l_e\) ; mésoscopique : jusqu'à \(L_\phi\).
- \(L\) : taille de l'échantillon. \(L_\phi\) : distance sur laquelle l'électron garde sa **phase** (limitée par les collisions inélastiques : phonons, électron-électron, spin-flip ; dépend de \(T\)). \(l_e = v_F\tau\) : distance moyenne entre deux collisions **élastiques**. \(\lambda_F\) : **longueur d'onde de l'électron au niveau de Fermi** (la copie écrit « période entre deux niveaux d'énergie » : faux).
- Physique mésoscopique : conducteur assez petit et assez froid pour que \(L < L_\phi\) : il reste cohérent, la loi d'Ohm ne s'applique plus.

**2. Modèle de Drude.**
- Schéma : trajectoire en zigzag, segments de vol libre de longueur moyenne \(l_e\) entre des collisions sur les impuretés (élastiques), la phase se perdant sur \(L_\phi\) (collisions inélastiques).
- [AJOUT] Les 4 approximations classiques : électrons **indépendants** (pas d'interaction électron-électron) ; électrons **libres** entre deux collisions (pas d'interaction avec les ions) ; collisions **instantanées**, de probabilité \(dt/\tau\) pendant \(dt\) ; **thermalisation** : après une collision, la vitesse repart au hasard (moyenne nulle).
- Bilan sur \(dt\) : \(\langle\mathbf{p}(t + dt)\rangle = \big(1 - \frac{dt}{\tau}\big)\big(\langle\mathbf{p}(t)\rangle + \mathbf{F}\,dt\big)\), d'où l'équation de type Langevin \(\frac{d\langle\mathbf{p}\rangle}{dt} = \mathbf{F} - \frac{\langle\mathbf{p}\rangle}{\tau}\) [SLIDES] (cours de supraconductivité, diapo 20).
- Régime stationnaire avec \(\mathbf{F} = -e\mathbf{E}\) : \(\langle\mathbf{v}\rangle = -e\tau\mathbf{E}/m\), \(\mathbf{j} = -ne\langle\mathbf{v}\rangle\), donc \(\sigma = ne^2\tau/m\).
- Limites : à basse température, il reste \(\rho_0\) (impuretés) et le modèle ne prévoit ni la supraconductivité, ni les effets de cohérence ; [AJOUT] Drude ignore la statistique de Fermi-Dirac et les bandes. Autres théories : Sommerfeld (Fermi-Dirac), théorie des bandes de Bloch ; à l'échelle mésoscopique, le formalisme de **Landauer**.

**3. Quantification de la conductance et son origine.** Un conducteur étroit est un guide d'onde : il n'admet qu'un nombre fini \(N\) de modes. Chaque mode parfaitement transmis apporte \(e^2/h\) (\(2e^2/h\) avec le spin), par la relation \(\Delta E\,\tau \sim h\) avec \(\Delta E = eV\). D'où \(G = N\,2e^2/h\), et en général \(G = \frac{2e^2}{h}\sum D_n\) (Landauer) : plateaux dans un contact ponctuel.

**4. Effet Aharonov-Bohm dans un anneau d'or micrométrique.** L'électron passe par les deux bras ; un flux \(\Phi\) à travers l'anneau déphase les deux chemins de \(2\pi\Phi/\Phi_0\) (via le potentiel vecteur \(\mathbf{A}\)). Si \(L < L_\phi\) (basse température), les deux ondes interfèrent et la **résistance oscille avec une période \(\Phi_0 = h/e\)** en flux.

## 10. Perspectives et applications [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Pour finir, à quoi sert tout ça : métrologie (les unités électriques fixées par \(h\) et \(e\)), information quantique, composants ultimes. Peu de calcul, mais des questions de culture possibles au QCM.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Métrologie : \(K_J=2e/h\) (Josephson) et \(R_K=h/e^2\) (Hall quantique) relient les unités électriques à \(h\) et \(e\).
:::

Information quantique (qubits, processeurs, états topologiquement protégés), électrodynamique quantique en cavité sur circuit, transistors à nanotube (\(\sim\)18 nm). **Triangle de la métrologie quantique** : effet Josephson \(K_J = 2e/h\) (\(U = nf/K_J\)) ; effet Hall quantique \(R_K = h/e^2\) (\(I = U/R_K\)) ; pompe à électrons \(I = ef\). L'ampère et le volt sont définis à partir de \(h\) et \(e\).

:::metier
- **Métrologie et traçabilité.** L'ampère et le volt sont définis à partir de \(h\) et \(e\) (Josephson, Hall quantique) : toute mesure électrique de tes futurs capteurs est raccordée à ces étalons. Une incertitude de mesure s'exprime par une chaîne d'étalonnage qui remonte jusqu'à eux.
- **Quand le modèle macroscopique casse.** Ici, \(R_{1+2} \ne R_1 + R_2\) dès que \(L < L_\phi\) : la loi d'Ohm n'est valable qu'au-dessus d'une échelle. C'est la même leçon qu'en homogénéisation en simulation : un modèle effectif n'a de sens qu'au-dessus de la taille où les détails se moyennent.
:::

:::box
**À retenir pour le QCM**
- \(l_e = v_F\tau\) (élastique, indépendant de \(T\)) ; \(L_\phi(T)\) (inélastique : phonons, e-e, spin-flip) ; 30 nm à 300 K, µm à 4 K.
- Balistique \(L < l_e\) ; mésoscopique \(L < L_\phi\) ; alors \(R_{1+2} \ne R_1 + R_2\), \(G \ne \sigma S/L\).
- Modes : 3D \(4W^2/\lambda_F^2\), 2D \(2W/\lambda_F\), nanotube \(N = 2\).
- \(G_0 = 2e^2/h \approx 7{,}75\cdot10^{-5}\) S, \(R_0 = h/2e^2 \approx 12{,}9\) kΩ ; sans spin, \(h/e^2 \approx 25{,}8\) kΩ.
- Landauer : \(G = \frac{2e^2}{h}\sum D_n\) ; QPC : plateaux de \(2e^2/h\).
- Nanotube : Fabry-Pérot, \(\Delta E = hv_F/2L\) ; régimes Fabry-Pérot, Kondo, Coulomb.
- Graphène : sp², gap nul, symétrie e-h, dispersion linéaire, haute mobilité ; ARPES.
- Aharonov-Bohm : \(\Phi_0 = h/e\), \(R\) oscille en flux.
- TMR \(= 2P^2/(1 - P^2)\), \(R_{AP} > R_P\). Métrologie : \(K_J = 2e/h\), \(R_K = h/e^2\).
:::

:::box
**Pièges classiques**
- C'est \(L_\phi\) qui dépend de \(T\), pas \(l_e\).
- Un conducteur *parfait* (sans collision) a quand même une résistance finie : \(h/2e^2\) par mode.
- \(2e^2/h\) avec spin, \(e^2/h\) sans spin : vérifie si l'énoncé compte le spin.
- Aharonov-Bohm : \(\Phi_0 = h/e\) ; supraconducteurs : \(h/2e\) ; Josephson : \(K_J = 2e/h\) ; Hall : \(R_K = h/e^2\).
- \(G_P\) a les carrés (\(N_\uparrow^2 + N_\downarrow^2\)), \(G_{AP}\) le produit (\(2N_\uparrow N_\downarrow\)).
- Diffusif : \(l_e < W < L\) ; quasi-balistique : \(W < l_e < L\) ; ne pas les inverser.
- Fabry-Pérot : \(\Delta E = hv_F/2L\), inversement proportionnel à \(L\).
:::

## QCM d'entraînement — 31 questions

*Sans la fiche, 20 min. Chaque case est un vrai/faux indépendant.*

:::qcm QCM d'entraînement — physique mésoscopique
1. Électron dans un cristal :
a) exactement une onde plane libre
b) Ψ = u_{k}(r) e^{ik·r}
c) onde de Bloch
d) u_{k} a la périodicité du réseau
= b,c,d · Le potentiel périodique module l’onde plane par u_{k}.
2. Ouverture du gap :
a) une onde stationnaire s’établit
b) aucune énergie n’est propagée
c) au centre de la zone, en k = 0
d) en bord de 1^{re} zone de Brillouin
= a,b,d · Slide 10 : onde stationnaire en k = ±π/a.
3. Transport classique (Drude-Sommerfeld) :
a) G = σS/L
b) σ = ne^{2}τ/m
c) G = σL/S
d) τ : temps moyen entre deux collisions
= a,b,d · G augmente avec la section S, diminue avec la longueur L.
4. Libre parcours moyen élastique l_{e} :
a) c’est la longueur de cohérence de phase
b) lié aux collisions élastiques (impuretés, défauts)
c) l_{e} = v_{F} τ
d) dépend fortement de la température
= b,c · C’est L_{ϕ} qui dépend de T, pas l_{e}.
5. Ce qui limite la longueur de cohérence L_{ϕ} :
a) les impuretés magnétiques (spin-flip)
b) les phonons
c) les collisions électron-électron
d) la taille du noyau atomique
= a,b,c · Slide 21 : trois mécanismes inélastiques.
6. Valeurs de L_{ϕ} :
a) L_{ϕ} indépendant de T
b) L_{ϕ} augmente quand T diminue
c) ∼ 30 nm à 300 K
d) ∼ µm à 4 K
= b,c,d · Moins d’agitation ⇒ moins de collisions inélastiques.
7. Régimes de transport (W largeur, L longueur) :
a) diffusif : W < l_{e} < L
b) diffusif : l_{e} < W < L
c) quasi-balistique : W < l_{e} < L
d) balistique : W < L < l_{e}
= b,c,d · b décrit le quasi-balistique, pas le diffusif.
8. Conducteur mésoscopique :
a) G ≠ σS/L
b) L < L_{ϕ}
c) R_{1+2} = R_{1} + R_{2} en série
d) reste cohérent quantiquement
= a,b,d · Les lois d’Ohm d’addition ne marchent plus.
9. Pour observer des effets mésoscopiques, il faut…
a) une basse température
b) une haute température
c) une basse dimension
d) un échantillon macroscopique
= a,c · Slide 30.
10. Nombre de modes de conduction :
a) 2D : N = 2W/λ_{F}
b) nanotube : N ∼ 10^{3}
c) nanotube de carbone : N = 2
d) 3D : \(N \sim 4W^2/\lambda_F^2\)
= a,c,d · 10^{3}, c’est un ruban métallique 3D de 10 nm.
11. Nanotubes de carbone :
a) tous sont métalliques
b) ∼ 1/3 sont métalliques
c) ∼ 2/3 sont semi-conducteurs
d) diamètre ∼ 1 nm (0,8–3 nm)
= b,c,d · Dépend de l’axe d’enroulement du feuillet.
12. Un seul mode, sans spin, conducteur parfait :
a) vient de ∆E τ ∼ h avec ∆E = eV
b) R ≈ 25,8 kΩ
c) R = 0 car il n’y a aucune collision
d) G = e^{2}/h
= a,b,d · Résistance finie même sans collision.
13. Quantum de conductance :
a) G_{0} = e/h
b) R_{0} = h/2e^{2} ≈ 12,9 kΩ
c) G_{0} = 2e^{2}/h
d) G_{0} ≈ 7,75 · 10^{−5} S
= b,c,d · Le 2 vient du spin.
14. N modes parfaits, avec spin :
a) \(R = \frac{1}{N}\frac{h}{2e^2}\)
b) un nanoconducteur parfait a une résistance finie
c) G = N 2e^{2}/h
d) G = σS/L
= a,b,c · «Nano veut dire haute impédance».
15. Formule de Landauer :
a) D_{n} est la transmission du mode n
b) D_{n} peut dépasser 1
c) |t|^{2} = 1 − |r|^{2}
d) \(G = \frac{2e^2}{h}\sum_n D_n\)
= a,c,d · Une transmission est une probabilité, entre 0 et 1.
16. Deux chemins cohérents A et B en parallèle :
a) G_{a+b} = G_{a} + G_{b}
b) terme d’interférence en cos[k_{F}(l_{a} − l_{b})]
c) il contient \(2\sqrt{T_aT_b}\)
d) en série, R_{a+b} ≠ R_{a} + R_{b}
= b,c,d · L’interférence casse l’additivité.
17. Contact ponctuel quantique (QPC) dans un gaz 2D :
a) hétérostructure AlGaAs/GaAs
b) conductance qui varie linéairement avec la grille
c) conductance en plateaux, multiples de 2e^{2}/h
d) chaque plateau : un mode de plus avec D_{n} de 0 à 1
= a,c,d · Van Wees et al., 1988.
18. Spectroscopie d’un nanotube balistique :
a) ∆E = hv_{F} L
b) ∆E = hv_{F} /2L
c) interféromètre de Fabry-Pérot électronique
d) motifs en losanges dans le plan (V_{G}, V_{SD})
= b,c,d · Plus le tube est court, plus les niveaux sont espacés.
19. Régimes observés sur un nanotube (slide 65) :
a) Debye
b) Fabry-Pérot
c) blocage de Coulomb
d) Kondo
= b,c,d · Du couplage fort aux réservoirs au couplage faible.
20. Interféromètre de Mach-Zehnder électronique :
a) les QPC servent de lames séparatrices
b) I_{D2} ∝ cos^{2}(∆φ/2)
c) les états de bord servent de canaux
d) I_{D1} ∝ cos^{2}(∆φ/2)
= a,c,d · I_{D2} ∝ sin^{2}(∆φ/2).
21. Graphène, propriétés électroniques :
a) gap nul (semi-métal)
b) dispersion linéaire
c) symétrie électron-trou
d) dispersion parabolique comme l’électron libre
= a,b,c · Cônes de Dirac aux points K, K′.
22. Graphène, histoire et structure :
a) le diamant est sp^{3}
b) hybridation sp^{2}
c) isolé dès le XVI^{e} siècle
d) isolé par Novoselov et Geim
= a,b,d · Le XVI^{e} siècle, c’est le graphite.
23. ARPES :
a) mesure la résistance du graphène
b) hν = ε_{f} − ε_{i}
c) repose sur la photoémission
d) mesure la relation de dispersion ε(k)
= b,c,d · Angle-Resolved PhotoEmission Spectroscopy.
24. Microscope électronique (MEB) :
a) à 10 kV, λ ≈ 0,0124 nm
b) λ = h/p (de Broglie)
c) λ augmente avec la tension
d) λ ≈ 1,24/\(\sqrt{V}\) nm
= a,b,d · λ ∝ 1/\(\sqrt{V}\).
25. Effet Aharonov-Bohm :
a) nécessite L < L_{ϕ}
b) Φ_{0} = h/e
c) la résistance oscille avec une période Φ_{0} en flux
d) Φ_{0} = h/2e
= a,b,c · h/2e est le quantum des supraconducteurs.
26. Phase Aharonov-Bohm :
a) dépend de la masse de l’électron
b) vient du potentiel vecteur A
c) H = (p + eA)^{2}/2m
d) ∆θ = ∆θ_{0} + 2πΦ/Φ_{0}
= b,c,d · Seuls e, h et le flux interviennent.
27. Jonction tunnel magnétique :
a) ferro / isolant / ferro
b) P = (N_{↑} − N_{↓})/(N_{↑} + N_{↓})
c) R_{P} > R_{AP}
d) TMR = 2P^{2}/(1 − P^{2})
= a,b,d · L’état antiparallèle résiste plus.
28. Jonction tunnel magnétique (suite) :
a) électrodes de champs coercitifs différents
b) R_{AP} > R_{P}
c) \(G_{AP} \propto N_\uparrow^2 + N_\downarrow^2\)
d) spintronique : prix Nobel d’A. Fert, 2007
= a,b,d · G_{AP} ∝ 2N_{↑}N_{↓}, c’est G_{P} qui a les carrés.
29. Métrologie quantique :
a) pompe à électrons : I = ef
b) Hall quantique : R_{K} = h/e^{2}
c) R_{K} = h/2e
d) Josephson : K_{J} = 2e/h
= a,b,d · Ampère et volt définis à partir de h et e.
30. Loi de Moore et miniaturisation :
a) Kilby, 1958 : ∼ 100 µm
b) nombre de transistors doublé tous les ∼ 2 ans
c) transistors actuels : quelques nm
d) doublement tous les mois
= a,b,c · Slides 24 à 26. 1 h
31. Résistance de nanoconducteurs parfaits :
a) toujours nulle
b) gaz 2D de 10 nm : ∼ 1–13 kΩ
c) nanotube : ∼ kΩ
d) ruban métallique 3D de 10 nm : quelques Ω
= b,c,d · R = _{2e2} avec N grand ou petit. N
:::
