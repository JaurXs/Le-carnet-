# Supraconductivité et électrodynamique des supraconducteurs
*Fiche QCM — Smart Devices (C. Feuillet-Palma, « Electrodynamics of superconductors », 126 diapos, 19/11/2025) + examen 2024*

:::box
**Mode d'emploi (1 h 30).** Lis la fiche (45 min), fais le QCM sans la fiche (25 min), corrige et note tes erreurs (15 min).
**Règle du QCM :** chaque case est un vrai/faux indépendant.
**Légende.** [SLIDES] écrit sur les transparents (le numéro renvoie à la page du PDF). [EXPLICATION] un point des slides que je développe, ou ma lecture d'une figure. [AJOUT] hors slides : nécessaire pour certaines questions de la prof, mais à réviser en dernier. [EXAMEN] repris de l'examen de 2024.
**Ce que contient ce cours.** Les diapos 43 à 56 reprennent exactement le chapitre « lignes de transmission » : voir la fiche 1. Elles servent ici à comprendre les résonateurs coplanaires.
:::

## 1. Les trois signatures d'un supraconducteur

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Dernier chapitre. Le chapitre mésoscopique montrait des électrons qui gardent leur phase sur quelques µm. Dans un supraconducteur, ils la gardent sur **tout l'échantillon**. On commence par ce qu'on observe : résistance nulle, expulsion du champ (Meissner), et les limites \(T_c\), \(H_c\), \(J_c\).
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Supra seulement si \(T<T_c\), \(H<H_c\) et \(J<J_c\).
- Meissner (1933) : il expulse \(B\) même refroidi sous champ. Un conducteur parfait, lui, fige le champ.
- Trois signatures : \(R=0\) (vue en premier, 1911), diamagnétisme complet, effet quantique macroscopique.
:::

**Historique [SLIDES]** (diapos 3 à 9). Course à la liquéfaction des gaz au début du XX^{e} siècle ; Kamerlingh Onnes liquéfie l'hélium en **1908** (4,2 K) à Leyde. Question de l'époque : que devient la résistance d'un métal à \(T = 0\) ? En **1911**, la résistance du **mercure** tombe à zéro vers **4,2 K**. Preuve que la résistance est vraiment nulle : un **courant persistant** circule dans un anneau sans s'amortir.

[[sim:onnes]]

**Diagramme de phase [SLIDES]** (diapo 10). L'état supraconducteur exige trois conditions à la fois : \(T < T_c\) (**température critique**), \(H < H_c\) (**champ critique**), \(J < J_c\) (**densité de courant critique**). Dépasser une seule des trois détruit l'état supraconducteur.

[[sim:sdiagphase]]


**Effet Meissner-Ochsenfeld, 1933 [SLIDES]** (diapos 11, 26). On applique \(H\) au-dessus de \(T_c\), puis on refroidit : des **courants d'écrantage** apparaissent et \(B = 0\) dans le volume. Un supraconducteur est donc **plus qu'un conducteur parfait** : un conducteur parfait refroidi sous champ *garde* le champ qu'il contenait ; le supraconducteur l'*expulse*.

[[sim:meissner]]

[EXPLICATION] Pourquoi : dans un conducteur parfait, \(\mathbf{E} = 0\) impose seulement \(\partial\mathbf{B}/\partial t = 0\) (le champ est figé). Le supraconducteur impose \(\mathbf{B} = 0\) quel que soit le chemin suivi. C'est un vrai **état d'équilibre** (diamagnétisme parfait, \(\chi = -1\)), pas une histoire de chemin.

**Les trois « hallmarks » [SLIDES]** (diapo 18) : **résistance nulle** ; **diamagnétisme complet** ; **effet quantique macroscopique** (quantification du flux \(\Phi = n\Phi_0\), effets Josephson). « La supraconductivité est une illustration d'un phénomène quantique macroscopique. »

**Autres jalons [SLIDES]** (diapos 14 à 17) : **effet isotope** (1950) : \(T_c\) dépend de la masse de l'isotope, donc les **vibrations du réseau (phonons)** sont en jeu ; **gap** dans la densité d'états mesuré par effet tunnel (Giaever) ; **effet Josephson** entre deux supraconducteurs (pseudo-fonction d'onde macroscopique, contrôle de la différence de phase) ; Nobel 2003 (Leggett) et 2016 (Kosterlitz, Thouless) pour la supraconductivité et la superfluidité **à deux dimensions**.

## 2. Conduction normale et conduction supraconductrice

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 1 a montré les faits. Pour voir ce qu'ils ont d'étrange, on compare avec la **conduction normale** (Drude, résistivité qui vient des collisions), puis on donne l'idée clé : dans l'état supra, tous les électrons appariés partagent une seule fonction d'onde.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Drude : \(\sigma=ne^2\tau/m\), \(\rho=\rho_0+aT^2+bT^5\) (impuretés, électrons, phonons).
- État normal : \(N\) fonctions d'onde indépendantes. Supra : une seule \(\Psi_0e^{i\theta}\) pour tout le condensat.
:::

**Métaux, semi-conducteurs, isolants [SLIDES]** (diapo 19) : dans un semi-conducteur, \(\sigma \sim e^{-E_g/2k_BT}\) (\(E_g\) : gap entre bandes). [EXPLICATION] La conductivité *augmente* avec \(T\) ; dans un métal, elle diminue.

**Modèle de Drude [SLIDES]** (diapos 20 à 22) :
\[ \frac{d\mathbf{p}}{dt} = q\mathbf{E} - \frac{\mathbf{p}}{\tau}, \qquad \sigma = \frac{ne^2\tau}{m}, \qquad \rho = \rho_0 + aT^2 + bT^5 + \cdots, \qquad \frac{1}{\tau} = \frac{1}{\tau_\text{imp}} + \frac{1}{\tau_\text{e-e}} + \frac{1}{\tau_\text{e-ph}} \]
\(n\) : densité d'électrons de conduction ; \(m\) : masse effective ; \(\tau\) : durée moyenne de vol libre entre deux collisions (impuretés, autres électrons, phonons). [EXPLICATION] Les taux de collision s'**additionnent** (règle de Matthiessen) : \(\rho_0\) (impuretés) reste à \(T = 0\), les termes en \(T^2\) (électron-électron) et \(T^5\) (électron-phonon) s'éteignent quand on refroidit. Un métal normal garde donc une résistance résiduelle \(\rho_0\) ; le supraconducteur, lui, tombe à \(\rho = 0\).

[[sim:smatth]]


**Une seule fonction d'onde [SLIDES]** (diapo 24) :

| | Métal normal | Supraconducteur |
|---|---|---|
| fonction d'onde | \(\Psi = \Psi_1\Psi_2\cdots\Psi_N\), une par électron, \(\Psi_n = \Psi_{n0}e^{i\theta_n}\) | \(\Psi = \Psi_0 e^{i\theta}\), **une seule pour tous** |
| nombre | \(N \approx 10^{23}\) phases indépendantes | une phase commune |

[[sim:sunephase]]


**État normal [SLIDES]** (diapo 25) : \(\mathbf{B} = \mu_0(\mathbf{H} + \mathbf{M})\), \(\mathbf{M} = \chi\mathbf{H}\) ; ordres de grandeur \(\chi_\text{Cu} \sim -1\cdot10^{-5}\) (diamagnétique), \(\chi_\text{Al} \sim +2\cdot10^{-5}\) (paramagnétisme de Pauli).

## 3. Trois théories, trois époques [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
On sait ce qu'il faut expliquer (parties 1 et 2). Trois théories l'ont fait, à des niveaux différents. Cette partie les situe (London, Ginzburg-Landau, BCS) ; les trois parties suivantes les détaillent une par une.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- London (phénoménologique), Ginzburg-Landau (paramètre d'ordre), BCS (microscopique, 1957).
:::

(diapos 13, 27)

| Année | Théorie | Ce qu'elle décrit |
|---|---|---|
| 1935 | **F. et H. London** : modèle à **deux fluides** | l'électrodynamique (pénétration du champ) |
| 1950 | **Ginzburg-Landau** : théorie des transitions de phase du 2^{e} ordre | le paramètre d'ordre \(\psi\), « théorie quantique phénoménologique » |
| 1957 | **BCS** (Bardeen, Cooper, Schrieffer) | le mécanisme microscopique : condensation de **paires de Cooper** dans un état de type boson |

## 4. London : deux fluides et longueur de pénétration [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Première théorie (annoncée en partie 3) : **London**. Elle ne dit pas pourquoi l'état supra existe, mais elle explique l'effet Meissner : le champ ne pénètre que sur une petite épaisseur \(\lambda_L\). Le modèle à deux fluides introduit ici resservira en partie 11.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Deux fluides : \(n=n_s+n_n\). London : \(\Delta\mathbf B=\mathbf B/\lambda_L^2\) ⇒ \(B=B_0e^{-x/\lambda_L}\).
- \(\lambda_L=\sqrt{m/(\mu_0n_se^2)}\) : le champ ne pénètre que sur \(\lambda_L\).
- \(\lambda_L(T)=\lambda_0[1-(T/T_c)^4]^{-1/2}\) augmente et diverge en \(T_c\) (car \(n_s\to0\)).
:::

(diapos 29 à 33) Sous \(T_c\), les électrons forment deux fluides : \(n = n_s + n_n\) (superfluide + normal), \(\mathbf{j} = \mathbf{j}_s + \mathbf{j}_n\). Quand \(T \to 0\), \(n \to n_s\) ; quand \(T \to T_c\), \(n \to n_n\). Les électrons normaux obéissent à la loi d'Ohm, \(\mathbf{j}_n = \sigma_n\mathbf{E}\). Les électrons superfluides ne subissent pas de collision :

1. PFD sans frottement : \(m\,d\mathbf{v}_s/dt = -e\mathbf{E}\), donc \(d\mathbf{j}_s/dt = (n_s e^2/m)\,\mathbf{E}\), soit \(\mathbf{E} = \Lambda\,d\mathbf{j}_s/dt\) avec \(\Lambda = m/(n_s e^2)\).
2. Faraday (\(\mathbf{rot}\,\mathbf{E} = -\partial\mathbf{B}/\partial t\)) : \(\frac{d}{dt}\big(\mathbf{rot}\,\mathbf{j}_s + \frac{n_s e^2}{m}\mathbf{B}\big) = 0\). London postule que la constante est nulle : \(\mathbf{rot}\,\mathbf{j}_s = -\frac{n_s e^2}{m}\mathbf{B}\).
3. Ampère (\(\mathbf{rot}\,\mathbf{B} = \mu_0\mathbf{j}\)) puis \(\mathbf{rot}\,\mathbf{rot} = \mathbf{grad}\,\mathrm{div} - \Delta\) avec \(\mathrm{div}\,\mathbf{B} = 0\) :

\[ \Delta\mathbf{B} = \frac{\mu_0 n_s e^2}{m}\,\mathbf{B} = \frac{\mathbf{B}}{\lambda_L^2} \quad\Rightarrow\quad B(x) = B_0\,e^{-x/\lambda_L}, \qquad \lambda_L = \sqrt{\frac{m}{\mu_0 n_s e^2}} \]

Le champ ne pénètre que sur une épaisseur de l'ordre de \(\lambda_L\), la **longueur de pénétration de London**.

**Dépendance en température [SLIDES]** (diapo 33) :
\[ \lambda_L(T) = \lambda_0\Big[1 - \Big(\frac{T}{T_c}\Big)^4\Big]^{-1/2}, \qquad \frac{1}{\mu_0\lambda^2(T)} = \frac{e^2 n_s(T)}{m} = \frac{\hbar^2}{4e^2 L_K(T)} = \frac{\hbar^2}{4e^2}\,\omega\sigma_2(\omega, T) \]
[EXPLICATION] \(n_s\) diminue quand \(T \to T_c\), donc \(\lambda_L \propto 1/\sqrt{n_s}\) **augmente** et diverge en \(T_c\) : le champ finit par entrer partout.

[[sim:london]]

:::box
**À quoi ça sert en exo**
L'examen 2024 demandait exactement cette dérivation : « Décrivez quantitativement le modèle à deux fluides des frères London qui vous permet d'exprimer la longueur de pénétration \(\lambda_L\) ». Il faut savoir enchaîner les trois étapes (PFD sans frottement → Faraday → Ampère) et finir par \(B(x) = B_0e^{-x/\lambda_L}\), avec un petit schéma de la décroissance.
:::

## 5. Ginzburg-Landau : un paramètre d'ordre [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
London (partie 4) décrit la réponse au champ. **Ginzburg-Landau** décrit la transition elle-même, avec un paramètre d'ordre \(\psi\) qui vaut zéro au-dessus de \(T_c\) et grandit en dessous. C'est la même démarche que l'aimantation spontanée du ferromagnétisme.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Paramètre d'ordre \(\psi\) : non nul sous \(T_c\), nul au-dessus. \(f_s=f_n+\alpha|\psi|^2+\frac\beta2|\psi|^4\), \(\alpha\propto T-T_c\).
- Minimum \(|\psi|^2=-\alpha/\beta\), qui s'annule en \(T_c\) : transition continue. \(|\psi|^2=n_s/2\) compte des paires.
:::

(diapo 35) Théorie de Landau des transitions de phase du second ordre : un **paramètre d'ordre** \(\psi\) non nul dans la phase ordonnée (\(T < T_c\)), nul dans la phase désordonnée (\(T > T_c\)). On développe l'énergie libre en puissances de \(\psi\) :
\[ f_s = f_n + \alpha|\psi|^2 + \frac{\beta}{2}|\psi|^4 + \cdots, \qquad \alpha(T) \approx \alpha\,(T - T_c), \qquad \beta(T) \approx \beta \]
avec \(\psi(\mathbf{r}) = |\psi(\mathbf{r})|\,e^{i\varphi(\mathbf{r})}\) et \(n_s(\mathbf{r})/2 = |\psi(\mathbf{r})|^2\) (densité de **paires**). Sous \(T_c\), \(\alpha < 0\) et le minimum de \(f_s\) est en \(\psi \neq 0\) (courbe en « chapeau mexicain »).

[[sim:gl]]

[EXPLICATION] Le facteur \(1/2\) dans \(n_s/2\) : chaque paire contient deux électrons. Le minimum vaut \(|\psi|^2 = -\alpha/\beta\), qui s'annule en \(T_c\) : la transition est continue (second ordre).

## 6. BCS : les paires de Cooper [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Les parties 4 et 5 décrivent le supra sans dire d'où il vient. **BCS** donne le mécanisme : deux électrons s'attirent par l'intermédiaire du réseau (phonons) et forment une paire de Cooper. On en déduit le gap \(\Delta\), mesurable par effet tunnel.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Effet isotope ⇒ les phonons sont en jeu. Deux électrons s'attirent via le réseau : paire de Cooper.
- Les paires se condensent dans un même état. Gap \(\Delta\) au niveau de Fermi, mesuré par effet tunnel (Al/AlOx/Pb). \(\Delta\approx1{,}76\,k_BT_c\).
:::

(diapos 14, 15, 37 à 40)
- **Effet isotope** : \(T_c\) dépend de la masse des isotopes, donc des **phonons**.
- **Mécanisme** (schéma de la diapo 38) : l'électron 1 attire les ions positifs et déforme le réseau (il émet un phonon) ; l'électron 2 est attiré par cette zone plus positive (il absorbe le phonon). Cette attraction **électron-phonon-électron** forme une **paire de Cooper**.

[[sim:scooper]]

- Les paires se **condensent** dans un même état quantique : c'est la fonction d'onde unique \(\Psi_0 e^{i\theta}\).
- **Gap dans la densité d'états** : les électrons étant appariés, il n'y a plus d'électron seul au niveau de Fermi. Mesure par effet tunnel (Giaever) dans une jonction **Al/AlOx/Pb** : la conductance est proportionnelle à la densité d'états.

[[sim:bcsdos]]

[AJOUT] Formules BCS hors slides, utiles pour les questions de la prof : à \(T = 0\), \(\Delta \approx 1{,}76\,k_BT_c\) ; densité d'états \(N(E) \propto E/\sqrt{E^2 - \Delta^2}\), nulle dans le gap et **divergente en \(E = \Delta\)** ; le gap est contrôlé par la force du **couplage électron-phonon**.

## 7. Hors slides : types I et II, flux, Josephson [AJOUT]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Compléments hors slides, utiles si le QCM va plus loin : les deux types de supraconducteurs, la quantification du flux (où l'on retrouve la charge \(2e\) des paires de la partie 6) et l'effet Josephson.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- \(\kappa=\lambda/\xi\) : type I si \(\kappa<1/\sqrt2\), type II (vortex entre \(H_{c1}\) et \(H_{c2}\)) si \(\kappa>1/\sqrt2\).
- Flux quantifié : \(\Phi_0=h/2e\) (charge \(2e\) des paires). Josephson AC : \(f=2eV/h\).
:::

Ces notions n'apparaissent pas dans les diapos, mais 10 des 35 questions de la prof les utilisent.
- \(\xi\) : **longueur de cohérence**, taille d'une paire de Cooper, échelle sur laquelle \(\psi\) varie.
- \(\kappa = \lambda/\xi\) : **type I** si \(\kappa < 1/\sqrt{2}\) (Meissner jusqu'à \(H_c\), puis destruction brutale) ; **type II** si \(\kappa > 1/\sqrt{2}\) : Meissner jusqu'à \(H_{c1}\), **état mixte** (vortex) entre \(H_{c1}\) et \(H_{c2}\), état normal au-delà. \(H_{c2} = \Phi_0/(2\pi\mu_0\xi^2) \propto 1/\xi^2\).
- Chaque **vortex** porte un quantum de flux et un champ local non nul.
- \(\Phi_0 = h/2e \approx 2{,}07\cdot10^{-15}\) Wb (charge \(2e\) des paires). La quantification vient de la **phase** de \(\psi\), qui doit retrouver sa valeur à \(2\pi\) près après un tour d'anneau.

[[sim:sflux]]

- **Effet Josephson AC** : sous tension \(V\), le courant oscille à \(f = 2eV/h\).

[[sim:sjosephson]]


[[sim:types]]

## 8. Lignes coplanaires et résonateurs [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
On passe de la physique aux **dispositifs**. Une ligne coplanaire supraconductrice (une ligne de transmission, comme au premier chapitre) fait un résonateur presque sans pertes. On voit comment le caractériser (facteur de qualité, couplage), ce qui sert dans les parties 9 et 10.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Résonateur \(\lambda/2\) coplanaire : \(f=c/(2l\sqrt{\varepsilon_r})\) ; \(S_{21}(f)\) lorentzienne, \(Q_L=f_0/\kappa\).
- \(1/Q_L=1/Q_c+1/Q_{\text{int}}\). Sous-couplé (petite \(C_c\)) : \(Q\) élevé. Sur-couplé : \(Q\) faible, pertes d'insertion ≈ 0.
:::

(diapos 41 à 71) Un **guide d'onde coplanaire** (CPW, *coplanar waveguide*) est une ligne de transmission plate sur une puce : une piste centrale (signal S) entre deux plans de masse (G), sur un diélectrique \(\varepsilon_r\). On l'utilise en ligne de transmission large bande ou en **résonateur**.

**Résonateur \(\lambda/2\)** (diapo 58) : une portion de ligne isolée par deux coupures (capacités de couplage \(C_c\)) forme une **cavité** :
\[ l_\text{cav} = \frac{\lambda_\text{cav}}{2}, \qquad f_\text{cav} = \frac{c}{2\,l_\text{cav}\sqrt{\varepsilon_r}} \]
- Mesure par **analyseur de réseau vectoriel** (VNA) : matrice \(S\) ; \(S_{11}\) = réflexion, \(S_{21}\) = transmission (diapos 61-62).
- Près de la résonance, \(S_{21}(f)\) est une **lorentzienne** (diapos 67-68) ; \(IL\) : pertes d'insertion ; \(\kappa\) : largeur à −3 dB ; \(Q_L = f_0/\kappa\).
- \(\frac{1}{Q_L} = \frac{1}{Q_c} + \frac{1}{Q_\text{int}}\) : facteur de qualité chargé = couplage + pertes internes ; pour la cavité \(\lambda/2\), \(Q_\text{int} = 2\pi f_0 RC\).
- **Couplage** (diapos 69-71) : petite capacité \(C_c\) (0,82 fF, grandes coupures) → **sous-couplé** : onde confinée, \(IL\) élevé, photon à longue durée de vie, \(Q_L \approx Q_\text{int}\) élevé (utile pour les systèmes quantiques hybrides et la RPE). Grande capacité (39 fF, doigts interdigités) → **sur-couplé** : transmission presque totale (\(IL \approx 0\)), large bande, \(Q_L \approx Q_c \approx 10\)–\(100\).

[[sim:cpw]]

[EXPLICATION] Lien avec la fiche 1 : la coupure aux deux bouts est presque un **circuit ouvert** (\(\Gamma \approx +1\)), donc tension maximale aux extrémités : il tient exactement une demi-longueur d'onde. Dans un \(\lambda/4\) avec un bout court-circuité, le **courant est maximal au court-circuit**.

## 9. Résonance de spin (RPE) dans une cavité [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Le résonateur de la partie 8 sert de **sonde** : on y place des spins, et quand leur fréquence de résonance (Zeeman, vu en magnétisme) égale celle de la cavité, ils échangent de l'énergie. On lit ce couplage sur la transmission \(S_{21}\).
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- RPE : résonance quand \(hf_0=g\mu_BB_0\) (\(S_{21}\) chute).
- Anticroisement / double pic = couplage fort spin-cavité ; écart minimal \(2\Omega\) = dédoublement de Rabi. Coopérativité \(C\gg1\) : couplage fort.
:::

(diapos 72 à 80)
- Un spin 1/2 est un système paramagnétique dégénéré. **Effet Zeeman** : un champ statique \(B_0\) sépare un état fondamental et un état excité. Un champ oscillant perpendiculaire \(B_1\) induit la transition quand \(\hbar\omega_\text{RF} = g\,\mu_B B_0\) (**résonance de spin**).
- Mesure avec un résonateur YBCO et des spins de **DPPH** à 3 K : quand \(B\) augmente, \(S_{21}\) chute (le photon est absorbé), minimum à \(B_0 = 197\) mT, où \(hf_0 = g\mu_B B_0\).
- Un **double pic** et un **anticroisement** des fréquences révèlent le **couplage fort spin-cavité** (états hybridés, intriqués) : modèle de **Jaynes-Cummings** (un spin), **Tavis-Cummings** pour \(N_s\) spins avec \(\Omega \to \Omega\sqrt{N_s}\).
- Fréquences hybridées : \(f_\pm = f_0 + \frac{\Delta}{2} \pm \frac{\sqrt{\Delta^2 + 4\Omega^2}}{2}\), \(\Delta\) : désaccord ; l'écart minimal \(2\Omega\) est le **dédoublement de Rabi**.
- Système quantique **ouvert** : pertes de la cavité (\(\kappa\)) et des spins (\(\gamma\) : relaxation spin-réseau et déphasage spin-spin). **Coopérativité** \(C\) : \(C \gg 1\) = régime très coopératif, transfert cohérent.
- La polarisation des spins suit Boltzmann : \(N_s(T) = N_0\tanh\big(g\mu_B B_0/2k_BT\big)\) ; une déviation à basse \(T\) a révélé la transition **antiferromagnétique** du DPPH.

[[sim:spolspin]]


[[sim:rabi]]

## 10. Détecteurs supraconducteurs [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Autre usage du supra : **détecter** un photon. Un photon casse des paires de Cooper (le gap de la partie 6), et différents détecteurs lisent cette perturbation à des moments différents (SNSPD, KID, bolomètres).
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Un photon casse des paires ⇒ quasiparticules ⇒ phonons ⇒ chaleur. Détecteurs hors équilibre lisent le début, bolomètres la fin.
- SNSPD : nanofil ~5 nm, le photon crée un point chaud qui devient résistif. KID : le photon change \(L_K\), donc la fréquence d'un résonateur.
:::

(diapos 83 à 118)

**Figures de mérite d'un détecteur de photons uniques** (diapos 88 à 91) : **efficacité de détection** (fraction des photons incidents détectés) ; **taux de comptage maximal** (photons bloqués par un signal précédent) ; **taux de coups d'obscurité** (*dark count* : impulsions sans photon) ; **gigue** (*jitter* : variation du délai entre photon et signal).

**Avantages des supraconducteurs** (diapo 93) : beaucoup de quasiparticules créées en cassant des paires (\(\Delta\) petit) ; transition normal-supra très raide ; faible capacité calorifique ; variation de l'inductance cinétique ; large choix de matériaux.

**Cascade d'énergie** (diapos 94-95) :

| Étape | Processus | Durée |
|---|---|---|
| 1 | absorption de l'énergie, diffusion électron-électron | 0 à \(10^{-15}\) s |
| 2 | conversion vers le bas, diffusion électron-phonon | \(10^{-12}\) s |
| 3 | quasiparticules et phonons : cassure de paires, recombinaison | \(10^{-9}\) à \(10^{-6}\) s |
| 4 | thermalisation (phonons thermiques) | \(10^{-3}\) s |

Les détecteurs **hors équilibre** lisent les étapes 2-3 ; les **bolomètres** (détecteurs thermiques) lisent l'étape 4.

[[sim:scascade]]


**Familles** (diapo 100) : TES (*transition edge sensor*, variation de résistance sur la transition) ; HEPS (point chaud) ; **KID** (variation d'inductance cinétique) ; STJ (jonction tunnel : cassure de paires, plus de quasiparticules, plus de courant tunnel) ; jonction Josephson (baisse de \(I_c\)).

**SNSPD** (*superconducting nanowire single photon detector*, diapos 102 à 111) : nanofil d'environ **5 nm d'épaisseur**, une centaine de nm de large, centaines de µm de long, polarisé avec \(I < I_c\) à \(T < T_c\). **Modèle du point chaud** : le photon crée une petite zone normale (*hotspot*) ; le courant la contourne, la densité de courant dépasse \(J_c\) sur les bords, une **section normale** barre le fil, une **tension** apparaît (\(V \neq 0\)), puis le fil refroidit et redevient supraconducteur. Meilleures performances à 1 K (efficacité 98 % à 1550 nm).

[[sim:snspd]]

**KID** (*kinetic inductance detector*, diapos 112 à 118) : un film supraconducteur intégré à un circuit **RLC résonant parallèle** (0,1 à 5 GHz), faiblement couplé par capacité à une ligne de lecture. Un photon casse des paires : \(n_s\) baisse, \(L_K\) augmente, la **résonance se décale** vers le bas et s'élargit. On lit des matrices de **10 000 pixels** sur une seule ligne.

[[sim:skid]]


## 11. Électrodynamique : le modèle à deux fluides en circuit [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Pour relier tout ça aux circuits, on reprend les deux fluides de London (partie 4) sous forme de **circuit** : une résistance pour les électrons normaux, une inductance cinétique pour les paires. C'est ce qui explique la transmission mesurée dans les dispositifs des parties 8 à 10.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Deux chemins en parallèle : \(R\) (quasiparticules, pertes) et \(L_K=\mu_0\lambda^2\) (paires, inductance).
- \(\sigma=\sigma_1+i\sigma_2\) : réel = électrons normaux, imaginaire = paires. Au-dessus de \(T_c\) : transmission faible ; en dessous : quasi parfaite.
:::

(diapos 120 à 126) Modèle de **Gorter-Casimir** : deux chemins en parallèle, une résistance \(R\) (**quasiparticules**, électrons non appariés) et une inductance cinétique \(L_K\) (**paires de Cooper**).
\[ G_\text{tot}(\omega, T) = G_1 - jG_2, \qquad G_1 = \frac{1}{R}, \qquad G_2 = \frac{1}{\omega L_K}, \qquad L_K = \mu_0\lambda^2 = \frac{m}{n_s e^2} \]
**Mattis-Bardeen** : \(\sigma(\omega) = \sigma_1 + i\sigma_2\). La partie **réelle** est la réponse des électrons normaux ; la partie **imaginaire** est liée à l'inductance cinétique des paires, corrélée à la **rigidité de phase**. À \(T = 0\) et pour \(1\ \text{GHz} < \omega \ll \Delta/\hbar\) : \(\sigma_2 = 1/(\omega L_K)\).

**Mesure de \(\lambda\) en hyperfréquence** (diapos 122 à 124) : un résonateur RLC dont la fréquence dépend de \(L_K(T)\) ; loi de **Gorter-Casimir** \(L_K(T) = L_0/\big[1 - (T/T_c)^\alpha\big]\) avec \(\alpha = 2\) ; on en tire \(\lambda_0 \approx 186\)–\(200\) nm (YBCO).

**Deux régimes** (diapos 125-126) : au-dessus de \(T_c\), transmission faible (\(S_{21} \approx -15\) dB, transport dissipatif) ; en dessous, transmission quasi parfaite (\(S_{21} \approx 0\) dB). \(G_2\) décroît et s'annule à la transition ; un pic de \(G_1\) près de la transition est attribué aux **vortex thermiques BKT**.

[[sim:lk]]

## 12. L'examen 2024, partie supraconductivité [EXAMEN]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Tu as vu tout le cours. Ici, les questions de l'**examen 2024** et les réponses attendues : vérifie que tu sais justifier chacune en quelques lignes.
:::

Questions ouvertes (30 min, 10 points). Les réponses ci-dessous sont les bonnes ; la copie scannée que tu as en contient plusieurs fausses.

| Question | Réponse attendue |
|---|---|
| Date de découverte dans le mercure | **1911** |
| Premier effet observé | **la résistance nulle** (pas la lévitation, ni l'expulsion du flux, observée en 1933) |
| Trois grandes propriétés | **résistance nulle**, **diamagnétisme parfait** (effet Meissner), **effet quantique macroscopique** (quantification du flux, Josephson). La copie écrit « gap de courant » : faux. |
| « Les électrons d'un métal normal sont décrits par … fonction(s) d'onde ; ceux d'un supraconducteur par … » | normal : **une fonction d'onde par électron** (\(N \approx 10^{23}\)) ; supraconducteur : **une seule pour tous**. La copie inverse le sens. |
| Trois applications impossibles avec un métal normal | IRM (aimants supraconducteurs), transport/stockage d'énergie sans pertes Joule, lévitation (trains), détecteurs de photons uniques (SNSPD, KID), qubits |
| Combien de théories, et leurs principes | **trois** : London (deux fluides, électrodynamique), Ginzburg-Landau (paramètre d'ordre, transition de phase), BCS (paires de Cooper via les phonons). Meissner et Josephson sont des *effets*, pas des théories. |
| Modèle à deux fluides de London | voir la section 4 |

:::box
**À retenir pour le QCM**
- 1908 : hélium liquide ; 1911 : \(R = 0\) dans Hg vers 4,2 K ; 1933 : Meissner ; 1950 : effet isotope et Ginzburg-Landau ; 1957 : BCS.
- État supra si \(T < T_c\), \(H < H_c\), \(J < J_c\). Plus qu'un conducteur parfait : il **expulse** \(B\).
- Trois signatures : \(R = 0\), diamagnétisme complet, effet quantique macroscopique.
- Normal : \(N\) fonctions d'onde ; supra : **une seule** \(\Psi_0 e^{i\theta}\).
- London : \(n = n_s + n_n\), \(\Delta B = B/\lambda_L^2\), \(\lambda_L = \sqrt{m/\mu_0 n_s e^2}\), \(\lambda_L(T) = \lambda_0[1 - (T/T_c)^4]^{-1/2}\).
- GL : \(f_s = f_n + \alpha|\psi|^2 + \frac{\beta}{2}|\psi|^4\), \(\alpha \propto T - T_c\), \(n_s/2 = |\psi|^2\).
- BCS : phonons, paires de Cooper, gap au niveau de Fermi, tunnel Al/AlOx/Pb.
- CPW \(\lambda/2\) : \(f = c/(2l\sqrt{\varepsilon_r})\), \(1/Q_L = 1/Q_c + 1/Q_\text{int}\) ; sous-couplé = \(Q\) élevé, sur-couplé = large bande.
- RPE : \(\hbar\omega = g\mu_B B_0\) ; anticroisement = couplage fort ; Rabi, coopérativité.
- SNSPD : point chaud ; KID : \(L_K\) ; deux fluides : \(R\) (quasiparticules) \(\parallel\) \(L_K\) (paires), \(L_K = \mu_0\lambda^2\).
:::

:::box
**Pièges classiques**
- Le **premier** effet observé est \(R = 0\) (1911) ; l'expulsion du flux est venue 22 ans plus tard.
- Conducteur parfait ≠ supraconducteur : seul le second expulse le champ s'il est refroidi sous champ.
- \(\lambda_L\) **augmente** près de \(T_c\) (car \(n_s\) diminue).
- \(n_s/2 = |\psi|^2\) : \(|\psi|^2\) compte des **paires**.
- \(\Phi_0 = h/2e\) en supra, \(h/e\) pour Aharonov-Bohm dans un métal normal.
- Partie **réelle** de \(\sigma\) = électrons normaux (pertes) ; partie **imaginaire** = paires (inductance).
- Sous-couplé (petite \(C_c\)) = \(Q\) élevé ; sur-couplé (grande \(C_c\)) = \(Q\) faible mais \(IL \approx 0\).
- \(\lambda_L(T)\) : exposant 4 (diapo 33) ; \(L_K(T)\) mesuré sur YBCO : exposant \(\alpha = 2\) (diapo 124). Ne pas les mélanger.
- La date de BCS : 1957 (diapos 13, 27), mais 1956 sur les diapos 38-39.
:::

## QCM d'entraînement — 58 questions

:::qcm QCM supraconductivité
## Les 35 questions de la prof sur la supraconductivité
1. Quel phénomène distingue un supraconducteur d’un conducteur parfait ?
a) La résistivité faible
b) La présence de trous
c) L’effet Meissner
d) L’effet Hall
= c · [SLIDES] Un conducteur parfait garde le flux ; le supraconducteur l’expulse.
2. Quel modèle décrit la coexistence des deux fluides ?
a) Le modèle de Debye
b) Le modèle de Drude
c) Le modèle de Sommerfeld
d) Le modèle à deux fluides de London
= d · [SLIDES] Électrons superfluides n_{s} + électrons normaux n_{n}.
3. Quel paramètre caractérise la pénétration du champ ?
a) κ_{B}
b) λ_{L}
c) δ
d) ξ_{0}
= b · [SLIDES] Longueur de pénétration de London.
4. Qui a élaboré la théorie BCS ?
a) Bragg, Condon
b) Bardeen, Cooper, Schrieffer
c) Landau, Bloch
d) Bohr, Rutherford
= b · [SLIDES] Les initiales B, C, S (1957).
5. Qu’indiquent les mesures tunnel de Giaever ?
a) L’existence d’un gap
b) Un pic Hall
c) Une diffusion élevée
d) Une transition optique
= a · [SLIDES] Pas de courant tunnel tant que eV < ∆.
6. Quel quantum gouverne le flux magnétique ?
a) k_{B}
b) e/h
c) µ_{0}
d) Φ_{0} = h/2e
= d · [AJOUT] Charge 2e des paires de Cooper.
7. Comment évolue n_{s}(T) quand T → T_{c} ?
a) Il diverge
b) Il reste constant
c) Il décroît
d) Il augmente
= c · [SLIDES] n_{s} → 0 en T_{c} : plus de paires.
8. Quelle grandeur est cohérente à grande échelle ?
a) La vitesse
b) La fonction d’onde
c) La masse
d) La chaleur
= b · [SLIDES] Une seule fonction d’onde macroscopique (paramètre d’ordre).
9. Quel élément domine l’inductance des CPW ?
a) L’inductance cinétique
b) La dispersion optique
c) Le bruit thermique
d) La résistance
= a · [EXPLICATION] Dans un film supraconducteur mince, l’inertie des paires domine.
10. Quel système permet de mesurer λ_{L} ?
a) Un calorimètre
b) Un résonateur supraconducteur
c) Un spectromètre Raman
d) Un AFM
= b · [SLIDES] λ_{L} fixe l’inductance cinétique, donc la fréquence de résonance.
11. Dans la théorie BCS, quel paramètre contrôle l’ouverture du gap énergétique ?
a) La masse effective des électrons
b) La permittivité du substrat
c) La force de couplage électron-phonon
d) Le taux d’impureté
= c · [EXPLICATION] Le couplage électron-phonon crée l’attraction qui forme les paires.
12. Quel critère sépare les supraconducteurs de type I et II selon Ginzburg-Landau ?
a) Le gap ∆
b) La valeur de H_{c2}
c) La température critique
d) Le paramètre κ = λ/ξ
= d · [AJOUT] Type I si κ < 1/\(\sqrt{2}\), type II si κ > 1/\(\sqrt{2}\).
13. Quel phénomène implique l’apparition d’un état mixte vortex-matière ?
a) La diffusion Compton
b) La condensation de Bose
c) L’effet Hall quantique
d) Le régime de champ intermédiaire H_{c1} < H < H_{c2}
= d · [AJOUT] Type II : le champ entre en vortex entre H_{c1} et H_{c2}.
14. Dans une jonction Josephson, la fréquence d’oscillation AC est donnée par :
a) f = 2eV /h
b) f = h/2eV
c) f = eV /h
d) f = V /2e
= a · [AJOUT] Effet Josephson AC, K_{J} = 2e/h.
15. Quel terme domine l’impédance de surface Z_{s} d’un supraconducteur à très basse température ?
a) La diffusion magnétique
b) La résistance de surface
c) La conductivité longitudinale
d) L’inductance cinétique
= d · [EXPLICATION] Presque plus de quasiparticules : la partie inductive domine.
16. Dans un résonateur CPW, où se situe le ventre de courant pour un mode λ/4 ?
a) À l’extrémité ouverte
b) À l’extrémité court-circuitée
c) À un point nodal aléatoire
d) Au milieu du résonateur
= b · [EXPLICATION] Courant maximal au court-circuit, tension maximale au bout ouvert.
17. Quel processus limite la qualité Q interne à très basse température ?
a) Les quasiparticules résiduelles ou paires non appariées
b) Les pertes normales DC
c) La diffusion Raman
d) L’ionisation thermique totale
= a · [EXPLICATION] Les électrons non appariés dissipent.
18. Dans l’effet Meissner, quel terme apparaît dans les équations de London ?
a) ∇× E = −∂B/∂t
b) ∇· E = ρ/ε_{0}
c) ∇· B = 0
d) ∇^{2}B = B/λ^{2}
= d · [SLIDES] B décroît exponentiellement sur λ.
19. Dans le régime BCS propre, la densité d’états N(E) près du gap présente :
a) Une annulation linéaire
b) Une valeur constante
c) Un minimum en E = ∆
d) Une divergence en E = ∆
= d · [AJOUT] Les états chassés du gap s’accumulent à son bord.
20. Lequel influence directement H_{c2} dans un supraconducteur de type II ?
a) La masse du phonon optique
b) La largeur du CPW
c) La permittivité du substrat
d) La longueur de cohérence ξ
= d · [AJOUT] H_{c2} = Φ_{0}/(2πµ_{0}ξ^{2}).
21. Que représente le paramètre ξ dans la théorie de Ginzburg-Landau ?
a) La perméabilité locale
b) Le libre parcours moyen
c) La longueur de cohérence ou taille des paires de Cooper
d) La profondeur de peau
= c · [AJOUT] Distance sur laquelle varie l’ordre supraconducteur.
22. Dans un anneau supraconducteur, quel phénomène produit la quantification du flux ?
a) La quantification de la phase de la fonction d’ordre
b) La barrière de potentiel phononique
c) Le couplage spin-orbite
d) Le confinement électrostatique
= a · [AJOUT] La phase doit revenir à elle-même (à 2π près) après un tour.
23. Quel mécanisme détruit les paires de Cooper lorsqu’un courant trop élevé est appliqué ?
a) L’ionisation thermique
b) La diffusion élastique
c) La recombinaison photonique
d) La force de Lorentz dépasse J_{c}
= d · [SLIDES] Seule option liée au courant critique J_{c} (énoncé maladroit). (réponse probable)
24. Dans un supraconducteur, la conductivité imaginaire σ_{2} est liée à :
a) Le taux de diffusion
b) La conductivité Hall
c) La densité d’impuretés
d) La densité du condensat
= d · [SLIDES] σ_{2} ∝ n_{s} (réponse inductive des paires).
25. Dans une expérience ESR couplée à une cavité, l’anticrossing révèle :
a) La diffusion Raman
b) Le fort couplage spin-photon
c) La réduction du facteur g
d) La relaxation T_{2}
= b · [SLIDES] Les deux modes se repoussent quand le couplage est fort.
26. Que signifie la présence d’un mode plasmon dans un CPW supraconducteur ?
a) Passage au régime normal
b) Ionisation du condensat
c) Résonance phononique
d) Couplage charge-photon dispersif
= d · [AJOUT] Oscillation collective des charges couplée à l’onde (réponse la plus cohérente). (réponse probable)
27. Lequel est un indicateur direct de la présence de vortex ?
a) Un champ magnétique local non nul
b) Une chute de résonance optique
c) Un pic Raman
d) Une variation de permittivité
= a · [AJOUT] Chaque vortex porte un quantum de flux.
28. Pourquoi λ_{L} augmente-t-elle lorsque la température approche T_{c} ?
a) Parce que n_{s} augmente
b) Parce que n_{s} diminue
c) Parce que H_{c} augmente
d) Parce que ξ augmente
= b · [SLIDES] λL ∝ 1/\(\sqrt{ns}\).
29. Dans un film mince supraconducteur, l’inductance cinétique est :
a) Plus grande que dans le bulk
b) Plus petite que dans le bulk
c) Indépendante de l’épaisseur
d) Négative
= a · [AJOUT] Moins de matière porte le même courant : L_{k} augmente.
30. Quel phénomène réduit le facteur Q lorsqu’on place un échantillon paramagnétique dans un résonateur ?
a) L’absorption magnétique
b) Le transport tunnel direct
c) L’effet photo-Hall
d) La diffusion Bragg
= a · [SLIDES] Les spins absorbent l’énergie du mode.
31. Dans un SNSPD, la largeur minimale des nanofils est imposée par :
a) La permittivité
b) La longueur de cohérence ξ de l’ordre supraconducteur
c) La conductivité Hall
d) La densité d’états
= b · [AJOUT] En dessous de ξ, l’ordre supraconducteur ne tient plus. (réponse probable)
32. Quel phénomène permet la détection de photons uniques dans un KID ?
a) Effet Raman
b) Effet photo-Hall
c) Variation de l’inductance cinétique
d) Effet transistor
= c · [SLIDES] Le photon casse des paires, L_{k} change, la résonance se décale.
33. Dans la limite propre BCS, le gap dépend approximativement de :
a) ∆= k_{B}T_{c}
b) ∆= 0,1 k_{B}T_{c}
c) ∆= 5 k_{B}T_{c}
d) ∆= 1,76 k_{B}T_{c}
= d · [AJOUT] Résultat BCS à T = 0.
34. Dans un supraconducteur de type II, H_{c2} dépend principalement de :
a) n_{n}
b) 1/λ
c) 1/ξ^{2}
d) σ supraconducteur fortement
= c · [AJOUT] H_{c2} ∝ Φ_{0}/ξ^{2}.
35. Lequel caractérise un supraconducteur fortement désordonné ?
a) Une diminution du gap
b) Un λ_{L} nul
c) Un T_{c} divergent
d) Une augmentation de l’inductance cinétique
= d · [AJOUT] Le désordre réduit n_{s} : L_{k} augmente (réponse attendue). (réponse probable)
## Questions tirées des diapos 2025
36. Kamerlingh Onnes…
a) liquéfie l'hélium en 1908
b) observe R = 0 dans le mercure en 1911
c) observe l'expulsion du flux en 1911
d) mesure R = 0 vers 4,2 K
= a, b, d · [SLIDES] diapos 4 à 7. L'expulsion du flux, c'est Meissner-Ochsenfeld en 1933.
37. L'état supraconducteur exige…
a) T < T_{c}
b) H < H_{c}
c) J < J_{c}
d) une seule des trois conditions suffit
= a, b, c · [SLIDES] diapo 10 : les trois à la fois.
38. Un conducteur parfait refroidi sous champ puis un supraconducteur refroidi sous champ :
a) le conducteur parfait garde le champ à l'intérieur
b) le supraconducteur expulse le champ
c) les deux expulsent le champ
d) le supraconducteur est « plus qu'un conducteur parfait »
= a, b, d · [SLIDES] diapo 26.
39. Les trois « hallmarks » de la supraconductivité :
a) résistance nulle
b) diamagnétisme complet
c) effet quantique macroscopique
d) gap de courant
= a, b, c · [SLIDES] diapo 18. Le « gap de courant » n'existe pas (erreur de la copie d'examen).
40. L'effet isotope montre que…
a) T_{c} dépend de la masse des isotopes
b) les phonons participent au mécanisme
c) les spins nucléaires sont en jeu
d) T_{c} est indépendante du réseau
= a, b · [SLIDES] diapos 14 et 37.
41. Dans un supraconducteur, les électrons sont décrits par…
a) une seule fonction d'onde Ψ₀e^{iθ}
b) N ≈ 10^{23} fonctions d'onde indépendantes
c) une phase commune
d) Ψ = Ψ₁Ψ₂…Ψ_{N}
= a, c · [SLIDES] diapo 24 : b et d décrivent le métal normal.
42. Modèle de Drude (diapos 20 à 22) :
a) σ = ne^{2}τ/m
b) 1/τ = 1/τ_{imp} + 1/τ_{e-e} + 1/τ_{e-ph}
c) ρ = ρ₀ + aT^{2} + bT^{5} + …
d) ρ → 0 quand T → 0 pour tout métal
= a, b, c · [SLIDES] Il reste ρ₀ (impuretés) dans un métal normal.
43. Dans un semi-conducteur, la conductivité…
a) varie comme e^{−E_{g}/2k_{B}T}
b) augmente avec T
c) diminue avec T comme un métal
d) est nulle à toute température
= a, b · [SLIDES] diapo 19.
44. Les trois théories de la supraconductivité, dans l'ordre :
a) London 1935, Ginzburg-Landau 1950, BCS 1957
b) BCS 1935, London 1950, GL 1957
c) London : électrodynamique ; GL : transition de phase ; BCS : microscopique
d) Meissner, Josephson, BCS
= a, c · [SLIDES] diapos 13 et 27. Meissner et Josephson sont des effets.
45. Dans le modèle à deux fluides de London…
a) n = n_{s} + n_{n}
b) T → 0 : n → n_{s}
c) T → T_{c} : n → n_{n}
d) les électrons superfluides obéissent à la loi d'Ohm
= a, b, c · [SLIDES] diapo 29 : ce sont les électrons normaux qui obéissent à j = σE.
46. Longueur de pénétration de London :
a) λ_{L} = √(m/µ₀n_{s}e^{2})
b) B(x) = B₀e^{−x/λ_{L}}
c) λ_{L}(T) = λ₀[1 − (T/T_{c})^{4}]^{−1/2}
d) λ_{L} diminue quand T → T_{c}
= a, b, c · [SLIDES] diapos 31 à 33 ; λ_{L} augmente près de T_{c}.
47. Ginzburg-Landau :
a) f_{s} = f_{n} + α|ψ|^{2} + (β/2)|ψ|^{4}
b) α(T) ≈ α(T − T_{c})
c) n_{s}/2 = |ψ|^{2}
d) ψ ≠ 0 au-dessus de T_{c}
= a, b, c · [SLIDES] diapo 35 : ψ = 0 dans la phase désordonnée (T > T_{c}).
48. Mesure tunnel de Giaever :
a) jonction Al/AlOx/Pb
b) conductance proportionnelle à la densité d'états
c) révèle un gap
d) mesure la résistance du mercure
= a, b, c · [SLIDES] diapo 15.
49. Résonateur coplanaire λ/2 :
a) l_{cav} = λ_{cav}/2
b) f_{cav} = c/(2l_{cav}√ε_{r})
c) couplé par des capacités C_{c}
d) f_{cav} = c·2l_{cav}√ε_{r}
= a, b, c · [SLIDES] diapo 58.
50. Facteurs de qualité :
a) 1/Q_{L} = 1/Q_{c} + 1/Q_{int}
b) sous-couplé : Q_{L} ≈ Q_{int}, élevé
c) sur-couplé : IL ≈ 0, large bande
d) sur-couplé : photon à longue durée de vie
= a, b, c · [SLIDES] diapos 67 à 71 ; la longue durée de vie, c'est le sous-couplé.
51. Résonance de spin dans une cavité :
a) ħω = gµ_{B}B₀
b) l'anticroisement révèle le couplage fort
c) Ω → Ω√N_{s} pour N_{s} spins
d) S_{21} augmente à la résonance
= a, b, c · [SLIDES] diapos 72 à 75 : S_{21} chute (le photon est absorbé).
52. Figures de mérite d'un détecteur de photons uniques :
a) efficacité de détection
b) taux de coups d'obscurité
c) gigue (jitter)
d) champ coercitif
= a, b, c · [SLIDES] diapos 88 à 91 (et le taux de comptage maximal).
53. Cascade d'énergie dans un détecteur :
a) diffusion e-e en ~10^{−15} s
b) diffusion e-phonon en ~10^{−12} s
c) thermalisation en ~10^{−3} s
d) thermalisation en ~10^{−15} s
= a, b, c · [SLIDES] diapo 94.
54. SNSPD :
a) nanofil d'environ 5 nm d'épaisseur
b) polarisé avec I < I_{c}
c) le photon crée un point chaud normal
d) fonctionne à température ambiante
= a, b, c · [SLIDES] diapos 102 à 111 (meilleures performances à 1 K).
55. KID (détecteur à inductance cinétique) :
a) film supraconducteur dans un circuit RLC résonant
b) le photon casse des paires
c) la résonance se décale
d) lecture en courant continu
= a, b, c · [SLIDES] diapos 112 à 118 : lecture micro-onde, 0,1 à 5 GHz.
56. Modèle à deux fluides en circuit (Gorter-Casimir) :
a) R : quasiparticules
b) L_{K} : paires de Cooper
c) L_{K} = µ₀λ^{2} = m/(n_{s}e^{2})
d) R et L_{K} sont en série
= a, b, c · [SLIDES] diapo 120 : en parallèle.
57. σ = σ₁ + iσ₂ (Mattis-Bardeen) :
a) σ₁ : électrons non appariés
b) σ₂ : inductance cinétique des paires
c) à T = 0, σ₂ = 1/(ωL_{K})
d) σ₁ : paires de Cooper
= a, b, c · [SLIDES] diapo 121.
58. Transmission d'une ligne YBCO (diapos 125-126) :
a) au-dessus de T_{c}, S_{21} ≈ −15 dB
b) en dessous, S_{21} ≈ 0 dB
c) G₂ s'annule à la transition
d) le pic de G₁ près de T_{c} est attribué aux vortex BKT
= a, b, c, d · [SLIDES]
:::
