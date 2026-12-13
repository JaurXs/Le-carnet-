# Conducteurs mésoscopiques : comprendre en profondeur

*Smart Devices · doc profond · à lire après la fiche « Conducteurs quantiques mésoscopiques »*

:::box
**Où on va**

[AJOUT] La fiche donne les longueurs (\(l_e\), \(L_\phi\)), le quantum de conductance, Landauer, le Fabry-Pérot du nanotube, le graphène, Aharonov-Bohm, la jonction tunnel. Ce doc répond aux **pourquoi** : pourquoi un conducteur sans aucune collision a une résistance, pourquoi \(e^2/h\) est **le même** pour tous les matériaux, où passe l'énergie dissipée, comment la loi d'Ohm **sort** de Landauer quand on perd la phase, pourquoi il faut être petit **et** froid, et pourquoi les étalons électriques reposent sur ces effets.

Une seule idée relie tout : **l'électron est une onde qui garde sa phase sur \(L_\phi\)**. En dessous, on additionne des amplitudes (interférences) ; au-dessus, des probabilités (Ohm). Tout ce qui n'est pas sur tes slides est marqué [AJOUT].
:::

## 1. Quand l'électron se comporte comme une onde dans un fil

:::box
**Où on va**
La fiche dit qu'un conducteur étroit est un guide d'onde à \(N\) modes. On voit d'où vient \(N\), et pourquoi les expériences se font dans des gaz 2D de semi-conducteurs plutôt que dans des fils de cuivre.
:::

[AJOUT] **Compter les modes.** Dans un ruban de largeur \(W\) à bords durs, l'onde transverse doit s'annuler aux deux bords : \(k_y = n\pi/W\). Un mode \(n\) conduit s'il reste de l'énergie pour avancer, c'est-à-dire si \(k_y < k_F\). Donc
\[ N = \Big\lfloor \frac{k_FW}{\pi} \Big\rfloor = \Big\lfloor \frac{2W}{\lambda_F} \Big\rfloor, \]
exactement la formule 2D de ta fiche. Chaque fois que \(W\) augmente de \(\lambda_F/2\), un mode de plus s'ouvre.

**Pourquoi pas le cuivre.** Dans un métal, \(\lambda_F\) est atomique : cuivre, \(k_F = 1{,}36\cdot10^{10}\) m⁻¹, \(\lambda_F \approx 0{,}46\) nm. Un fil de 10 nm a déjà des milliers de modes (ta fiche : \(R \sim\) quelques ohms), et ouvrir les modes un par un demanderait de contrôler la largeur à l'atome près. Dans un gaz 2D de GaAs, la densité est faible (\(n \approx 3\cdot10^{15}\) m⁻²) : \(k_F = \sqrt{2\pi n}\), \(\lambda_F \approx 46\) nm. Une grille peut faire varier \(W\) de 0 à quelques centaines de nm : on ouvre les modes un par un. C'est le contact ponctuel quantique.

[[sim:smodes]]

:::box
**À retenir**
- Bords durs : \(k_y = n\pi/W\), donc \(N = \lfloor 2W/\lambda_F \rfloor\). Un mode de plus tous les \(\lambda_F/2\).
- Métal : \(\lambda_F \sim 0{,}5\) nm, des milliers de modes. Gaz 2D : \(\lambda_F \sim 50\) nm, quelques modes, réglables par une grille.
:::

## 2. Le quantum de conductance, démontré

:::box
**Où on va**
La fiche obtient \(e^2/h\) avec la relation d'incertitude (un argument d'ordre de grandeur). On le démontre exactement, et on voit pourquoi le résultat ne dépend **pas** du matériau. Puis on répond à la question qui dérange : un conducteur parfait n'a aucune collision, alors où est dissipée l'énergie ?
:::

[AJOUT] **Le calcul.** Un mode relie deux réservoirs. Le réservoir de gauche remplit les états qui vont vers la droite jusqu'à \(\mu_L\) ; celui de droite remplit les états qui vont vers la gauche jusqu'à \(\mu_R = \mu_L - eV\). Les états en dessous de \(\mu_R\) sont remplis dans les deux sens : leurs courants s'annulent. Restent les états qui vont vers la droite entre \(\mu_R\) et \(\mu_L\).

Par unité de longueur, un intervalle \(dk\) contient \(dk/2\pi\) états (par spin). Chacun porte le courant \(e\,v\) (charge × vitesse, par unité de longueur). Avec \(v = \frac{1}{\hbar}\frac{dE}{dk}\) :
\[ I = e\int \frac{dk}{2\pi}\,v = e\int_{\mu_R}^{\mu_L}\frac{dE}{2\pi\hbar} = \frac{e}{h}(\mu_L - \mu_R) = \frac{e^2}{h}V. \]
La **vitesse s'est simplifiée** avec la densité d'états. Bande plate : beaucoup d'états, mais lents. Bande raide : peu d'états, mais rapides. Le produit est le même. C'est pour cela que \(e^2/h\) est universel : même valeur dans l'or, le GaAs ou un nanotube. Avec les deux spins : \(G_0 = 2e^2/h\).

[[sim:sdlandc]]

**Où passe l'énergie ?** La puissance \(VI\) est bien dissipée, mais **pas dans le conducteur**. Les électrons qui sortent à droite ont une énergie jusqu'à \(eV\) au-dessus de \(\mu_R\) : ils la perdent dans le réservoir de droite (collisions inélastiques, chaleur). La résistance \(h/2e^2\) est une **résistance de contact** : elle vient du passage d'un réservoir large (une infinité de modes) à un guide étroit (un mode). C'est un goulot, pas un frottement.

**Conséquence surprenante.** Deux contacts ponctuels parfaits en série, sans perte de phase ni réflexion (un étranglement à 3 modes puis un à 5 modes, bien raccordés) : la conductance totale vaut \(3G_0\), celle du plus étroit. **Pas** \(R_1 + R_2\). La résistance n'est pas « dans » chaque étranglement.

:::box
**À retenir**
- \(I = e\int\frac{dk}{2\pi}v = \frac{e}{h}(\mu_L - \mu_R)\) : densité d'états et vitesse se compensent, d'où \(e^2/h\) par mode et par spin, pour tout matériau.
- La dissipation a lieu dans les réservoirs. \(h/2e^2\) est une résistance de contact (goulot), pas un frottement.
:::

## 3. Comment la loi d'Ohm sort de Landauer

:::box
**Où on va**
La fiche dit : si \(L < L_\phi\), \(R_{1+2} \ne R_1 + R_2\). Mais alors, pourquoi la loi d'Ohm marche-t-elle dans tous les fils ordinaires ? On la **retrouve** à partir de Landauer en ajoutant une seule hypothèse : la phase est perdue entre deux obstacles.
:::

[AJOUT] **Deux obstacles sans cohérence.** Obstacles de transmissions \(T_1\), \(T_2\) (réflexions \(R_i = 1 - T_i\)). L'électron peut traverser directement, ou faire 1, 2, 3… allers-retours entre eux. Sans phase, on additionne les **probabilités** :
\[ T_{12} = T_1T_2(1 + R_1R_2 + (R_1R_2)^2 + \dots) = \frac{T_1T_2}{1 - R_1R_2}. \]
Un petit calcul (\(1 - R_1R_2 = T_1 + T_2 - T_1T_2\)) donne
\[ \frac{1 - T_{12}}{T_{12}} = \frac{1 - T_1}{T_1} + \frac{1 - T_2}{T_2}. \]
La grandeur \(\frac{h}{2e^2}\frac{1 - T}{T}\) **s'additionne** en série : c'est la vraie « résistance de l'obstacle ». La résistance mesurée, elle, est \(\frac{h}{2e^2}\frac{1}{T} = \frac{h}{2e^2} + \frac{h}{2e^2}\frac{1 - T}{T}\) : contact + obstacle.

**\(N\) obstacles, puis un fil.** Avec \(N\) obstacles identiques : \(R = \frac{h}{2e^2}\big[1 + N\frac{1 - T}{T}\big]\). Le second terme est **proportionnel à \(N\)**, donc à la longueur : c'est la loi d'Ohm, plus une résistance de contact qui ne dépend pas de la longueur. Dans un fil réel, \(N\) est proportionnel à \(L/l_e\) : \(R \approx \frac{h}{2e^2N_\text{modes}}\big(1 + \frac{L}{l_e}\big)\) à un facteur numérique près. Pour \(L \gg l_e\), \(G \propto N_\text{modes}\,l_e/L \propto W/L\) : on retrouve \(G = \sigma W/L\) (en 2D).

**Avec cohérence.** On additionne les **amplitudes**, avec une phase \(\theta\) qui dépend de la distance entre obstacles :
\[ T_{12} = \frac{T_1T_2}{1 + R_1R_2 - 2\sqrt{R_1R_2}\cos\theta}. \]
Pour \(T_1 = T_2\) et \(\cos\theta = 1\), \(T_{12} = 1\) : deux obstacles **ensemble** peuvent laisser passer **tout** (résonance de Fabry-Pérot), et pour \(\cos\theta = -1\) beaucoup moins que sans cohérence. Rien ne s'additionne plus. Avec beaucoup d'obstacles cohérents dans un fil à un mode, la résistance croît même exponentiellement avec la longueur (localisation, au-delà de ton cours).

[[sim:sdohm]]

:::box
**À retenir**
- Sans cohérence : \((1 - T)/T\) s'additionne. \(R = \frac{h}{2e^2}[1 + N(1 - T)/T]\) : contact + partie proportionnelle à la longueur = Ohm.
- Avec cohérence : on additionne des amplitudes, \(T_{12}\) dépend de la phase, de 0 à 1. \(R_{1+2} \ne R_1 + R_2\).
:::

## 4. Perdre la phase : collisions inélastiques et température

:::box
**Où on va**
Pourquoi une collision **élastique** sur une impureté ne détruit-elle pas la cohérence, alors qu'une collision **inélastique** sur un phonon la détruit ? Et pourquoi, même sans collision, faut-il descendre à 100 mK pour voir des interférences ?
:::

[AJOUT] **Élastique : phase changée, mais toujours de la même façon.** Une impureté est immobile. Elle déphase l'onde, mais d'une quantité **fixe** : chaque électron qui suit le même chemin reçoit le même déphasage. Les interférences existent toujours, simplement brouillées de façon reproductible (la figure est figée, propre à l'échantillon). C'est pour cela que \(l_e\) ne dépend pas de \(T\) et ne limite pas la cohérence.

**Inélastique : le chemin est « enregistré ».** Un phonon émis ou absorbé laisse une trace dans le cristal (son état a changé). En principe, cette trace dit par quel chemin l'électron est passé. Or, dès qu'on peut savoir par quel chemin est passée l'onde, les interférences disparaissent (comme dans les fentes d'Young avec un détecteur sur une fente). Le nombre de phonons et de collisions électron-électron augmente avec \(T\) : \(L_\phi\) diminue quand \(T\) monte (30 nm à 300 K, µm à 4 K).

**L'étalement en énergie, même sans collision.** Les électrons qui conduisent ont des énergies étalées sur \(\sim k_BT\) autour de \(E_F\). Deux énergies différentes donnent deux \(k\) différents : \(\Delta k = k_BT/\hbar v_F\). Pour un écart de chemin \(\Delta L\), leurs déphasages diffèrent de \(\Delta k\,\Delta L\). Si cette différence dépasse \(\sim 2\pi\), chaque électron a sa propre figure d'interférence, décalée, et la moyenne est plate. On définit la **longueur thermique** \(L_T = \hbar v_F/k_BT\). Le calcul exact (moyenne sur la distribution de Fermi) donne un contraste \(u/\sinh u\), avec \(u = \pi\Delta L/L_T\).

Gaz 2D de GaAs (\(v_F \approx 2{,}4\cdot10^5\) m/s) : \(L_T \approx 1{,}8\) µm à 1 K, 18 µm à 100 mK.

[[sim:sdtherm]]

:::box
**À retenir**
- Élastique (impureté fixe) : déphasage reproductible, la cohérence reste. Inélastique (phonon, électron-électron) : information « quel chemin », la cohérence est perdue.
- Même sans collision, l'étalement \(k_BT\) brouille les franges dès que \(\Delta L \gtrsim L_T = \hbar v_F/k_BT\).
- D'où « petit **et** froid ».
:::

## 5. Le nanotube : un Fabry-Pérot à électrons

:::box
**Où on va**
La fiche donne \(\Delta E = hv_F/2L\) et trois régimes (Fabry-Pérot, Kondo, blocage de Coulomb). On démontre l'espacement, on chiffre la température qu'il faut, et on voit ce qui décide du régime.
:::

[AJOUT] **L'espacement.** Les électrons font des allers-retours entre les deux contacts. Une résonance a lieu quand l'aller-retour ajoute un nombre entier de longueurs d'onde : \(2kL = 2\pi n\), soit un écart \(\Delta k = \pi/L\) entre résonances. Avec la dispersion linéaire du nanotube, \(\Delta E = \hbar v_F\Delta k\) :
\[ \Delta E = \frac{\pi\hbar v_F}{L} = \frac{hv_F}{2L}. \]
\(v_F = 8\cdot10^5\) m/s, \(L = 500\) nm : \(\Delta E \approx 3{,}3\) meV, soit 38 K. Il faut \(k_BT \ll \Delta E\) : quelques kelvins.

**Qui décide du régime : le contact.** Si les contacts sont **transparents**, l'électron entre et sort facilement : on voit les ondes et leurs résonances (Fabry-Pérot). Si les contacts sont **opaques** (barrières tunnel), l'électron reste longtemps dans le tube, et sa **charge** compte : ajouter un électron coûte l'énergie de charge \(e^2/C\). Pour une capacité de 10 aF, \(e^2/C \approx 16\) meV : tant que \(eV\) et \(k_BT\) sont plus petits, aucun électron ne passe (blocage de Coulomb), d'où les losanges. Entre les deux, le régime Kondo.

[[sim:fabry]]

:::box
**À retenir**
- Résonance : \(2kL = 2\pi n\), donc \(\Delta E = hv_F/2L\) (dispersion linéaire). 500 nm : 3,3 meV ≈ 38 K.
- Contacts transparents : Fabry-Pérot (ondes). Contacts opaques : blocage de Coulomb (charge, \(e^2/C\)).
:::

## 6. Aharonov-Bohm : un flux que l'électron ne touche pas

:::box
**Où on va**
Dans l'anneau, le champ magnétique peut être nul là où passent les électrons, et pourtant la résistance oscille avec le flux. On voit pourquoi, on calcule la période, et on rencontre un piège : l'oscillation en \(h/2e\) dans les anneaux désordonnés n'a rien à voir avec les paires de Cooper.
:::

[AJOUT] **La phase vient de \(\mathbf A\).** En présence d'un potentiel vecteur, l'onde d'un électron (charge \(-e\)) gagne une phase \(\frac{-e}{\hbar}\int\mathbf A\cdot d\mathbf l\) le long d'un chemin. La différence entre les deux bras de l'anneau est l'intégrale sur la boucle fermée :
\[ \Delta\theta = \frac{e}{\hbar}\oint\mathbf A\cdot d\mathbf l = \frac{e}{\hbar}\Phi = 2\pi\frac{\Phi}{h/e}. \]
(Le signe dépend du sens de parcours.) \(\mathbf A\) n'est pas nul sur les bras même si \(\mathbf B\) l'est : seule la circulation de \(\mathbf A\), donc le flux **enfermé**, compte. Période en flux : \(\Phi_0 = h/e\).

**Période en champ.** Anneau de 1 µm de diamètre : aire \(7{,}9\cdot10^{-13}\) m², période \(\Delta B = (h/e)/\text{aire} \approx 5{,}3\) mT. Un champ de quelques dizaines de mT suffit pour voir plusieurs périodes.

**Le piège \(h/2e\).** Dans un cylindre ou un réseau d'anneaux **désordonnés**, on observe aussi une période \(h/2e\) (effet Altshuler-Aronov-Spivak). Elle vient de paires de chemins qui font le tour **complet** de l'anneau en sens opposés (ils enferment deux fois le flux, d'où \(2e\)). Ce n'est **pas** une charge \(2e\). Le \(h/2e\) des supraconducteurs, lui, vient bien des paires de Cooper.

[[sim:ab]]

:::box
**À retenir**
- \(\Delta\theta = 2\pi\Phi/(h/e)\) : seul le flux enfermé compte, même si \(\mathbf B = 0\) sur le trajet.
- Anneau de 1 µm : période ≈ 5 mT.
- \(h/2e\) dans un anneau désordonné : chemins renversés dans le temps, pas des paires.
:::

## 7. Le graphène et le nanotube : une dispersion linéaire

:::box
**Où on va**
La fiche dit : gap nul, dispersion linéaire, cônes de Dirac. On voit ce que la dispersion linéaire change concrètement, et pourquoi exactement un tiers des nanotubes sont métalliques.
:::

[AJOUT] **Linéaire veut dire vitesse constante.** Près des points \(K\), \(E = \pm\hbar v_F|\mathbf k|\) avec \(v_F \approx 10^6\) m/s. La vitesse \(\frac{1}{\hbar}\frac{dE}{dk} = v_F\) ne dépend pas de l'énergie, comme pour la lumière : on parle d'électrons « sans masse ». Conséquence : la densité d'états en 2D est proportionnelle à \(|E|\), elle s'annule au point de Dirac (semi-métal), et une grille peut faire passer le graphène continûment d'une conduction par électrons à une conduction par trous (symétrie électron-trou).

**Pourquoi un tiers des nanotubes sont métalliques.** Enrouler le feuillet impose que l'onde se raccorde à elle-même autour de la circonférence : \(k_\perp\) ne prend que des valeurs discrètes, des lignes parallèles dans le plan des \(\mathbf k\). Le tube est métallique seulement si l'une de ces lignes passe **exactement** par un point \(K\) (là où le gap est nul). Pour un tube d'indices \((n, m)\), cela arrive si et seulement si \(n - m\) est multiple de 3 : un tube sur trois au hasard.

[[sim:sdirac]]

:::box
**À retenir**
- Dispersion linéaire : \(v_F\) constante (\(\sim 10^6\) m/s), densité d'états \(\propto |E|\), nulle au point de Dirac.
- Nanotube métallique ssi une ligne de \(k_\perp\) quantifié passe par \(K\) : \(n - m\) multiple de 3, soit 1/3 des tubes.
:::

## 8. La jonction tunnel magnétique : un tri par le spin

:::box
**Où on va**
La fiche donne le modèle de Jullière. On le démontre à partir d'une seule hypothèse, on chiffre la TMR, et on voit pourquoi les jonctions modernes dépassent largement ce modèle.
:::

[AJOUT] **L'hypothèse : le spin ne se retourne pas en traversant la barrière.** Un électron de spin ↑ part d'un état ↑ de l'électrode 1 et arrive dans un état ↑ de l'électrode 2. Le courant de chaque spin est proportionnel au produit des densités d'états des deux côtés. Notons \(a = N_\uparrow\), \(b = N_\downarrow\) pour l'électrode 1 (même matériau pour la 2).
- Aimantations **parallèles** : les majoritaires vont vers les majoritaires. \(G_P \propto a\cdot a + b\cdot b\).
- **Antiparallèles** : les majoritaires de 1 arrivent dans les minoritaires de 2. \(G_{AP} \propto a\cdot b + b\cdot a = 2ab\).

Comme \(a^2 + b^2 \ge 2ab\), \(G_P \ge G_{AP}\), donc \(R_{AP} \ge R_P\). Avec \(P = (a - b)/(a + b)\), on obtient \(\text{TMR} = 2P^2/(1 - P^2)\). \(P = 0{,}5\) : TMR = 67 %.

**Au-delà de Jullière.** Les jonctions CoFeB/MgO/CoFeB atteignent plusieurs centaines de % à température ambiante, ce qui demanderait \(P \approx 0{,}87\) dans la formule, bien plus que la polarisation mesurée autrement dans ces métaux. La barrière cristalline de MgO laisse passer surtout les électrons d'une certaine symétrie d'orbitale, qui sont presque tous majoritaires : le tri ne se fait plus seulement par les densités d'états. Jullière donne le mécanisme, pas les chiffres modernes.

[[sim:tmr]]

:::box
**À retenir**
- Spin conservé dans la barrière ⇒ \(G_P \propto a^2 + b^2\), \(G_{AP} \propto 2ab\), \(R_{AP} > R_P\), TMR \(= 2P^2/(1 - P^2)\).
- MgO cristallin : filtrage par symétrie, TMR de plusieurs centaines de %, au-delà de Jullière.
:::

## 9. Pourquoi les étalons électriques sont quantiques

:::box
**Où on va**
La fiche cite \(K_J = 2e/h\) et \(R_K = h/e^2\). On voit pourquoi ces effets donnent des valeurs **exactes**, indépendantes de l'échantillon, ce qui en fait des étalons.
:::

[AJOUT] Le § 2 a montré que \(e^2/h\) ne dépend pas du matériau : la densité d'états et la vitesse se compensent. L'effet Hall quantique pousse cela à l'extrême : sous fort champ, le courant passe par des états de bord où la rétrodiffusion est interdite (aller en sens inverse demanderait de traverser tout l'échantillon). Les plateaux valent \(R_K/i\), avec \(R_K = h/e^2\), à mieux que \(10^{-9}\) près, quel que soit l'échantillon. De même, une jonction Josephson irradiée à la fréquence \(f\) présente des marches de tension exactement \(f/K_J\), \(K_J = 2e/h\).

Depuis 2019, \(h\) et \(e\) ont des valeurs **fixées** dans le SI. Donc \(R_K = 25\,812{,}807\ldots\) Ω et \(K_J = 483\,597{,}848\ldots\) GHz/V sont exacts : le volt et l'ohm d'un laboratoire national sont réalisés par ces effets.

:::box
**À retenir**
- Pas de rétrodiffusion sur les états de bord ⇒ plateaux \(h/(ie^2)\) exacts. Marches Josephson \(f/K_J\) exactes.
- \(h\) et \(e\) fixés (SI 2019) : \(R_K\) et \(K_J\) sont des étalons exacts.
:::

## 10. Problèmes profonds

*Cherche chaque problème sans regarder, au moins 15 min, avant d'ouvrir le corrigé. Chacun mélange plusieurs idées du doc.*

### Problème 1. Compter les modes, prévoir la résistance

1. Gaz 2D de densité \(n = 3\cdot10^{15}\) m⁻² (deux spins). Calcule \(k_F\) et \(\lambda_F\).
2. Un contact ponctuel a une largeur réglable de 0 à 200 nm. Combien de plateaux voit-on ? Quelle résistance au dernier plateau ?
3. Même calcul pour un ruban de cuivre de 10 nm × 10 nm (\(\lambda_F = 0{,}46\) nm, formule 3D de la fiche). Pourquoi n'y voit-on pas de plateaux ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. En 2D avec deux spins, \(n = k_F^2/2\pi\), donc \(k_F = \sqrt{2\pi n} \approx 1{,}37\cdot10^8\) m⁻¹, \(\lambda_F = 2\pi/k_F \approx 46\) nm.
2. \(N = \lfloor 2W/\lambda_F \rfloor = \lfloor 400/46 \rfloor = 8\) plateaux. \(R = h/(2e^2 \cdot 8) \approx 12{,}9/8 \approx 1{,}6\) kΩ.
3. \(N \approx 4W^2/\lambda_F^2 = 4 \times 100/0{,}21 \approx 1900\) modes, \(R \approx 12{,}9\text{ k}\Omega/1900 \approx 7\) Ω. Un mode de plus correspond à une variation de largeur d'une fraction d'atome : impossible à contrôler, et le désordre de surface brouille tout.
:::

### Problème 2. Le conducteur parfait qui chauffe

Un contact ponctuel sur le premier plateau (un mode, deux spins, transmission 1) est parcouru par \(I = 10\) nA.
1. Calcule la tension et la puissance dissipée.
2. Où cette puissance est-elle dissipée ? Pourquoi pas dans le contact ?
3. On met en série deux contacts parfaits identiques, très proches, sans réflexion entre eux et sans perte de phase. Résistance totale ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(V = RI = 12{,}9\cdot10^3 \times 10^{-8} \approx 129\) µV. \(P = VI \approx 1{,}3\) pW.
2. Dans les réservoirs : les électrons sortent avec un excès d'énergie jusqu'à \(eV\) et le perdent par collisions inélastiques loin du contact, sur quelques \(L_\phi\). Dans le contact, il n'y a aucune collision : rien ne peut convertir l'énergie en chaleur.
3. \(h/2e^2\), pas le double : un électron qui passe le premier passe le second avec probabilité 1, donc \(T_\text{tot} = 1\). La résistance est celle du goulot réservoir → un mode, payée une seule fois.
:::

### Problème 3. Retrouver la loi d'Ohm

1. Démontre \(T_{12} = T_1T_2/(1 - R_1R_2)\) sans cohérence, puis \((1 - T_{12})/T_{12} = \sum(1 - T_i)/T_i\).
2. Un fil à un mode contient des impuretés de transmission 0,9, une tous les 50 nm. Résistance d'un fil de 1 µm, de 2 µm ? Montre que la différence est proportionnelle à la longueur ajoutée.
3. Pourquoi « résistance = \(\rho L/S\) » ne s'applique-t-il pas à un fil de 20 nm de ce matériau ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Somme des chemins : direct \(T_1T_2\), un aller-retour \(T_1R_2R_1T_2\), etc. Série géométrique de raison \(R_1R_2\). Puis \(1/T_{12} = (1 - R_1R_2)/(T_1T_2)\) et \(1 - R_1R_2 = T_1 + T_2 - T_1T_2\), donc \(1/T_{12} - 1 = 1/T_1 + 1/T_2 - 2\).
2. 1 µm : 20 impuretés, \(R = R_0[1 + 20 \times 0{,}1/0{,}9] = R_0 \times 3{,}22 \approx 41{,}6\) kΩ. 2 µm : \(R_0[1 + 40/9] \approx 5{,}44\,R_0 \approx 70{,}3\) kΩ. Différence \(20 \times R_0/9 \approx 28{,}7\) kΩ pour 1 µm ajouté : proportionnelle à la longueur (Ohm), et il reste \(R_0\) de contact.
3. Avec une seule impureté (20 nm < 50 nm), \(R = R_0/0{,}9 \approx 14{,}3\) kΩ, dominée par la résistance de contact \(R_0\), qui ne dépend pas de \(L\). De plus, si \(L < L_\phi\), les impuretés interfèrent : on ne peut même plus additionner.
:::

### Problème 4. Voir les interférences

Interféromètre dans un gaz 2D (\(v_F = 2{,}4\cdot10^5\) m/s), écart de chemin \(\Delta L = 5\) µm. On suppose \(L_\phi\) assez grand.
1. Calcule \(L_T\) à 1 K, 300 mK, 100 mK.
2. Calcule le contraste \(u/\sinh u\) à chaque température.
3. Pourquoi les interféromètres de Mach-Zehnder électroniques sont-ils construits avec des bras de longueurs presque égales ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(L_T = \hbar v_F/k_BT\) : 1,8 µm ; 6,0 µm ; 18 µm.
2. \(u = \pi\Delta L/L_T\) : 8,7 ; 2,6 ; 0,87. Contraste : 0,3 % ; 39 % ; 88 %.
3. Le brouillage thermique dépend de \(\Delta L\), pas de la longueur totale : à bras égaux, tous les électrons, quelle que soit leur énergie, ont le même déphasage. Il ne reste que la limite \(L_\phi\) sur la longueur totale.
:::

### Problème 5. Le nanotube comme horloge à électrons

Nanotube métallique de 500 nm, \(v_F = 8\cdot10^5\) m/s, contacts transparents.
1. Espacement des résonances en énergie, en température équivalente, en fréquence.
2. Temps d'un aller-retour. Vérifie que \(\Delta E = h/\tau_\text{AR}\).
3. Les contacts deviennent opaques, capacité totale 10 aF. Quelle énergie de charge ? Quel régime à 4 K ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\Delta E = hv_F/2L \approx 3{,}3\) meV ; \(\Delta E/k_B \approx 38\) K ; \(\Delta E/h = v_F/2L = 800\) GHz.
2. \(\tau_\text{AR} = 2L/v_F = 1{,}25\) ps, et \(h/\tau_\text{AR} = hv_F/2L = \Delta E\). ✓ Les résonances sont espacées de l'inverse du temps d'aller-retour, comme dans tout Fabry-Pérot.
3. \(e^2/C \approx 16\) meV ≈ 186 K. À 4 K, \(k_BT \approx 0{,}34\) meV \(\ll\) 16 meV : blocage de Coulomb, losanges dans le plan \((V_G, V_{SD})\).
:::

### Problème 6. Aharonov-Bohm sur le papier

Anneau d'or de 1 µm de diamètre, bras de section négligeable.
1. Période en champ.
2. À 4 K, \(L_\phi \approx 2\) µm. Le demi-périmètre vaut 1,6 µm. Voit-on l'effet ? Et à 300 K ?
3. On remplace l'anneau par un réseau de 1000 anneaux identiques en série. Les oscillations en \(h/e\) survivent-elles ? Qu'est-ce qui pourrait survivre ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\Delta B = (h/e)/(\pi r^2) = 4{,}14\cdot10^{-15}/7{,}85\cdot10^{-13} \approx 5{,}3\) mT.
2. 4 K : 1,6 µm < 2 µm, oui (contraste réduit). 300 K : \(L_\phi \approx 30\) nm, non.
3. La phase \(\Delta\theta_0\) de chaque anneau (due à son désordre) est différente : les oscillations \(h/e\) de 1000 anneaux sont décalées et se moyennent. Les oscillations en \(h/2e\) (chemins renversés dans le temps, qui ont la même phase propre dans les deux sens) ont une phase fixée à flux nul dans tous les anneaux : elles survivent à la moyenne.
:::

### Problème 7. Concevoir une tête de lecture

Jonction tunnel magnétique, \(R_P = 1\) kΩ.
1. Électrodes de polarisation \(P = 0{,}5\) (Jullière). \(R_{AP}\) ?
2. Une jonction MgO mesure TMR = 600 %. Quelle polarisation faudrait-il dans Jullière ? Conclus.
3. Pourquoi les deux électrodes doivent-elles avoir des champs coercitifs différents ? (lien avec le doc profond « Magnétisme »)

:::corrige Corrigé (à ouvrir après avoir cherché)
1. TMR = \(2 \times 0{,}25/0{,}75 \approx 0{,}67\), \(R_{AP} \approx 1{,}67\) kΩ.
2. \(2P^2/(1 - P^2) = 6 \Rightarrow 8P^2 = 6 \Rightarrow P \approx 0{,}87\). Bien au-dessus des polarisations mesurées autrement : le modèle de Jullière ne suffit pas (filtrage par symétrie dans la barrière cristalline).
3. Pour obtenir l'état antiparallèle, un champ doit retourner une électrode sans retourner l'autre : il faut qu'il soit entre les deux champs coercitifs. En pratique, une couche est « dure » (bloquée par couplage à un antiferro) et l'autre « douce » (suit le champ à lire).
:::

### Problème 8. Fabriquer un volt

Une jonction Josephson irradiée à 70 GHz.
1. Hauteur d'une marche de tension (\(K_J = 483\,597{,}848\) GHz/V).
2. Combien de jonctions en série pour 10 V ?
3. Pourquoi cette tension est-elle la même dans tous les laboratoires, alors que les jonctions ne sont pas identiques ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(V = f/K_J = 70/483\,597{,}848 \approx 144{,}75\) µV.
2. \(10/144{,}75\cdot10^{-6} \approx 69\,000\) jonctions (ordre de grandeur des réseaux réels).
3. La relation \(V = f/K_J\) ne fait intervenir que \(h\), \(e\) et une fréquence (mesurée avec une horloge atomique). Les défauts d'une jonction changent la largeur ou la stabilité des marches, pas leur position.
:::

## 11. Derniers retranchements

*Chaque question demande un raisonnement, pas un souvenir. Écris ta justification avant de cliquer.*

:::qcm Mésoscopique : questions profondes
1. Pourquoi la conductance d'un mode vaut-elle \(e^2/h\) dans tous les matériaux ?
a) parce que tous les matériaux ont la même vitesse de Fermi
b) parce que la densité d'états 1D est en \(1/v\) : elle compense la vitesse dans le courant
c) parce que la relation d'incertitude est universelle
d) ce n'est vrai que dans le GaAs
= b · \(I = e\int\frac{dk}{2\pi}v = \frac{e}{h}\Delta\mu\).
2. Dans un contact ponctuel parfait, l'énergie \(VI\) est dissipée…
a) dans le contact, par collisions
b) dans les réservoirs, après la sortie des électrons
c) nulle part, il n'y a pas de dissipation
d) dans la grille
= b · Pas de collision dans le contact.
3. Deux contacts parfaits à 1 mode en série, raccordés sans réflexion, cohérents. Résistance totale :
a) \(h/e^2\)
b) \(h/2e^2\)
c) 0
d) \(h/4e^2\)
= b · Transmission totale 1 : un seul goulot.
4. Sans cohérence, la grandeur qui s'additionne en série est…
a) \(1/T\)
b) \(T\)
c) \((1 - T)/T\)
d) \(1 - T\)
= c · \(R = R_0[1 + \sum(1 - T_i)/T_i]\).
5. Deux obstacles de transmission 0,5 chacun, cohérents. La transmission totale peut valoir…
a) au plus 0,25
b) exactement 1/3
c) n'importe quelle valeur entre ~0,11 et 1 selon la phase
d) 0,5
= c · Fabry-Pérot : \(T_1T_2/(1 \mp \sqrt{R_1R_2})^2\) va de \(0{,}25/2{,}25 \approx 0{,}11\) à \(0{,}25/0{,}25 = 1\). Sans cohérence : 1/3.
6. Une collision élastique sur une impureté fixe…
a) détruit la cohérence de phase
b) change la phase de façon reproductible : les interférences existent toujours
c) diminue \(L_\phi\)
d) dépend de la température
= b · Seules les collisions inélastiques détruisent la phase.
7. Pourquoi une collision avec un phonon détruit-elle les interférences ?
a) elle ralentit l'électron
b) elle laisse une trace dans le cristal qui « dit » par quel chemin l'électron est passé
c) elle change sa charge
d) elle ne les détruit pas
= b · Information « quel chemin » ⇒ plus d'interférence.
8. Un interféromètre a des bras de 10 µm et 10 µm exactement. La température brouille-t-elle les franges ?
a) oui, beaucoup
b) non, le brouillage thermique dépend de l'écart de longueur \(\Delta L\) ; il reste seulement la limite \(L_\phi\)
c) oui, si \(T > 1\) K
d) l'interféromètre ne marche pas
= b · \(u = \pi\Delta L/L_T = 0\).
9. On double la longueur d'un nanotube Fabry-Pérot. L'espacement des résonances…
a) double
b) est divisé par 2
c) ne change pas
d) est divisé par 4
= b · \(\Delta E = hv_F/2L\).
10. Contacts très opaques sur un nanotube : ce qui domine est…
a) le Fabry-Pérot
b) le blocage de Coulomb : ajouter un électron coûte \(e^2/C\)
c) l'effet Hall quantique
d) la supraconductivité
= b · L'électron reste longtemps : la charge discrète compte.
11. Dans l'effet Aharonov-Bohm, le champ \(\mathbf B\) est nul sur les bras. Pourquoi la phase change-t-elle ?
a) les électrons traversent le flux
b) la phase dépend de la circulation de \(\mathbf A\), égale au flux enfermé
c) à cause des collisions
d) elle ne change pas
= b · \(\oint\mathbf A\cdot d\mathbf l = \Phi\).
12. Des oscillations de période \(h/2e\) dans un réseau d'anneaux métalliques normaux désordonnés prouvent…
a) des paires de Cooper
b) des paires de chemins renversés dans le temps qui enferment deux fois le flux
c) une erreur de mesure
d) un spin 2
= b · Effet Altshuler-Aronov-Spivak.
13. Un nanotube d'indices \((10, 4)\) est…
a) métallique
b) semi-conducteur
c) supraconducteur
d) isolant parfait
= a · \(10 - 4 = 6\) est multiple de 3 : une ligne de \(k_\perp\) passe par un point \(K\).
14. Dans le modèle de Jullière, \(G_{AP} < G_P\) parce que…
a) la barrière est plus épaisse en AP
b) le spin est conservé : en AP les majoritaires arrivent dans les états minoritaires, et \(2ab \le a^2 + b^2\)
c) l'aimantation crée un champ qui bloque
d) les spins se retournent dans la barrière
= b · Inégalité \((a - b)^2 \ge 0\).
15. Pourquoi \(R_K = h/e^2\) est-il un étalon exact ?
a) parce qu'on l'a mesuré très précisément
b) parce que les états de bord interdisent la rétrodiffusion et que \(h\), \(e\) sont fixés dans le SI
c) parce que le GaAs est pur
d) il ne l'est pas
= b · Valeur indépendante de l'échantillon et des défauts.
:::
