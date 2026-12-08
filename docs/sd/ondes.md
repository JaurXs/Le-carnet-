# Ondes électromagnétiques dans le vide et dans la matière
*Fiche QCM — Smart Devices (C. Feuillet-Palma, slides 1 à 50 du 05/10/2026)*

:::box
**Mode d'emploi (1 h 30).** **1.** Lis la fiche, 45 min. **2.** Fais le QCM *sans* la fiche, 20 min. **3.** Corrige, puis recopie chaque erreur dans ton carnet d'erreurs, 15 min. Tu refais ces questions vendredi.
**Règle du QCM :** chaque case est un vrai/faux indépendant. Ne t'arrête pas à la première bonne réponse.
**Légende.** [SLIDES] écrit sur les transparents (numéros de la version 2026 ; la version 2025 « élèves » a les mêmes diapos, sans celle du refroidissement radiatif). [EXPLICATION] un point des slides que je développe, ou ma lecture d'une figure. [AJOUT] hors slides, priorité basse.
**Périmètre.** Les slides 51 à 60 du même fichier (magnétisme dans la matière) sont traitées dans la fiche magnétisme.
:::

:::box
**Pièges classiques**

**Attention à la convention.** Ce chapitre écrit \(\mathbf{E}(\mathbf{r},t) = \mathrm{Re}[\mathbf{E}(\mathbf{r})\,e^{-i\omega t}]\), donc \(\partial/\partial t \to -i\omega\) [SLIDES]. Le chapitre sur les lignes utilisait \(e^{+i\omega t}\), donc \(\partial/\partial t \to +i\omega\). Les signes de \(i\) sont inversés d'un chapitre à l'autre : par exemple, ici \(\varepsilon_r = \varepsilon' + i\varepsilon''\) avec \(\varepsilon'' > 0\) pour un milieu qui absorbe.
:::

## 1. Équations de Maxwell dans le vide

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Chapitre précédent : un signal qui se propage le long d'un câble. Ici, on enlève le câble : l'onde électromagnétique se propage **seule**, d'abord dans le vide. On repart des quatre équations de Maxwell pour en tirer l'équation d'onde, la vitesse \(c\) et la polarisation. Tout le reste du chapitre consiste à ajouter de la matière à ce cas de départ.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Maxwell dans le vide : 4 équations ; sans charges, elles donnent l'équation d'onde avec \(c=1/\sqrt{\varepsilon_0\mu_0}\).
- Convention de ce chapitre : \(e^{-i\omega t}\), donc \(\partial_t\to-i\omega\).
- Polarisation : linéaire si \(\phi=p\pi\) ; circulaire si \(\phi=\pm\pi/2\) **et** amplitudes égales ; sinon elliptique.
- \((\mathbf A,V)\) donne \((\mathbf E,\mathbf B)\) de façon unique, pas l'inverse (jauge).
:::

### Les quatre équations [SLIDES]

Avec des charges ponctuelles \(q_i\) en mouvement, on définit la **densité de charge microscopique** \(\rho_m = \sum_i q_i\,\delta[\mathbf{r} - \mathbf{r}_i(t)]\) et la **densité de courant microscopique** \(\mathbf{j}_m = \sum_i q_i\,\mathbf{v}_i\,\delta[\mathbf{r} - \mathbf{r}_i(t)]\) (\(\delta\) : pic de Dirac, la charge est concentrée en un point).
\[ \mathrm{div}\,\mathbf{E} = \frac{\rho_m}{\varepsilon_0} \qquad \mathrm{div}\,\mathbf{B} = 0 \qquad \mathbf{rot}\,\mathbf{E} = -\frac{\partial\mathbf{B}}{\partial t} \qquad \mathbf{rot}\,\mathbf{B} = \mu_0\,\mathbf{j}_m + \varepsilon_0\mu_0\,\frac{\partial\mathbf{E}}{\partial t} \]

[AJOUT] Leurs noms : Maxwell-Gauss, Maxwell-flux (pas de « charge magnétique »), Maxwell-Faraday (induction), Maxwell-Ampère.

[[sim:sgauss]]

### Régime monochromatique [SLIDES]

Un champ quelconque est une superposition d'ondes de fréquences bien déterminées (transformée de Fourier). Comme \(\mathbf{E}\) est réel, \(\tilde{\mathbf{E}}(\omega) = \tilde{\mathbf{E}}^*(-\omega)\) : on se restreint aux fréquences positives. Un champ **monochromatique** ne contient qu'une pulsation \(\omega\) :
\[ \mathbf{E}(\mathbf{r},t) = \mathrm{Re}[\mathbf{E}(\mathbf{r})\,e^{-i\omega t}] \quad\Rightarrow\quad \mathbf{rot}\,\mathbf{E} = i\omega\mathbf{B}, \qquad \mathbf{rot}\,\mathbf{B} = \mu_0\mathbf{j}_m - i\omega\varepsilon_0\mu_0\mathbf{E}. \]

### Équation d'onde, spectre, polarisation [SLIDES]

Sans charges ni courants, on combine les équations et on obtient l'**équation d'onde** (d'Alembert) :
\[ \Delta\mathbf{E} - \frac{1}{c^2}\frac{\partial^2\mathbf{E}}{\partial t^2} = 0, \qquad c = \frac{1}{\sqrt{\varepsilon_0\mu_0}}, \qquad \text{en monochromatique : } \Delta\mathbf{E} + \frac{\omega^2}{c^2}\mathbf{E} = 0. \]
Même équation pour \(\mathbf{B}\). Solutions de base : **ondes planes** et **ondes sphériques**.

[[sim:sonde]]

**Spectre** [SLIDES] (longueurs d'onde typiques, fréquence croissante) : radio \(\sim 10^3\) m ; micro-ondes \(\sim 10^{-2}\) m ; infrarouge \(\sim 10^{-5}\) m ; visible \(\sim 0{,}5\cdot10^{-6}\) m (\(\sim 10^{15}\) Hz) ; ultraviolet \(\sim 10^{-8}\) m ; rayons X \(\sim 10^{-10}\) m ; rayons \(\gamma \sim 10^{-12}\) m. La slide associe aussi la température d'un corps noir qui émet principalement à cette longueur d'onde : 1 K (micro-ondes), 100 K (infrarouge), 10 000 K (visible/UV), \(10^7\) K (rayons X).

[[sim:sspectre]]

**Polarisation d'une onde plane** [SLIDES]**.** L'onde se propage selon \(z\), avec \(E_x = E_x^0\,e^{i(kz+\phi_x)}\), \(E_y = E_y^0\,e^{i(kz+\phi_y)}\), \(E_z = 0\). On note \(\phi = \phi_y - \phi_x\) le déphasage entre les deux composantes.
- \(\phi = p\pi\) : **polarisation linéaire**. [EXPLICATION] (\(p\) entier : composantes en phase ou en opposition, le champ oscille selon une droite.)
- \(\phi = \pm\pi/2 + 2p\pi\) **et** \(E_x^0 = E_y^0\) : **polarisation circulaire**. [EXPLICATION] (Le bout de \(\mathbf{E}\) tourne sur un cercle.)
- \(\phi = \) cte (la slide) : **polarisation elliptique**. [EXPLICATION] C'est-à-dire tout autre déphasage constant.

[[sim:polar]]

### Potentiels et invariance de jauge [SLIDES]

\[ \mathbf{E} = -\frac{\partial\mathbf{A}}{\partial t} - \mathbf{grad}\,V, \qquad \mathbf{B} = \mathbf{rot}\,\mathbf{A}. \]
\(\mathbf{A}\) est le **potentiel vecteur**, \(V\) le potentiel scalaire. Un couple \((\mathbf{A}, V)\) détermine \(\mathbf{E}\) et \(\mathbf{B}\) de façon unique. [EXPLICATION] L'inverse est faux : plusieurs couples \((\mathbf{A}, V)\) donnent les mêmes champs. C'est l'**invariance de jauge** (\(\mathbf{A} \to \mathbf{A} + \mathbf{grad}\,f\) et \(V \to V - \partial f/\partial t\) ne changent ni \(\mathbf{E}\) ni \(\mathbf{B}\)).

## 2. Du microscopique au macroscopique

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Dans le vide (partie 1), le champ est simple. Dans la matière, il varie violemment d'un atome à l'autre. Avant d'écrire Maxwell dans un matériau, il faut donc dire **quel champ** on utilise : un champ moyenné sur une taille bien choisie. C'est ce passage du microscopique au macroscopique qui rend la suite possible.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Le champ macroscopique = champ microscopique moyenné sur une taille \(d\) avec \(a_0\ll d\ll\lambda\).
:::

[SLIDES] Dans un solide (exemple NaCl), le champ microscopique varie très vite, à l'échelle de la distance entre atomes \(a_0 \sim 0{,}1\) nm. Ces variations rapides ne sont pas pertinentes : on veut le champ qui varie à l'échelle de \(\lambda\). On **moyenne** donc le champ sur un volume de taille \(d\) avec
\[ a_0 \ll d \ll \lambda \qquad (\text{par exemple } d \sim 10\,a_0 : \text{échelle mésoscopique}) \]

[EXPLICATION] Concrètement, on remplace chaque pic de Dirac par une petite bosse lisse de largeur \(d\) et on additionne : le profil en pics devient une courbe douce. C'est ce champ moyenné, dit **macroscopique**, qu'on utilise ensuite.

[[sim:smacro]]

## 3. Diélectriques et charges de polarisation

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
On sait maintenant parler d'un champ moyen dans la matière (partie 2). Premier type de matériau : l'**isolant** (diélectrique). Ses charges ne circulent pas, mais elles se déplacent un peu et forment des dipôles. On introduit la polarisation \(\mathbf P\) et les charges qu'elle fait apparaître, qui modifient le champ.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Diélectrique = isolant : pas de déplacement macroscopique de charges, mais des dipôles induits.
- \(\mathbf P\) = moment dipolaire par unité de volume. Charges liées : \(\sigma=P\) en surface, \(\rho_{\text{lié}}=-\mathrm{div}\,\mathbf P\) en volume (nul si \(\mathbf P\) uniforme).
- Le champ dépolarisant est **opposé** au champ appliqué : il écrante.
- Courants liés : \(\partial\mathbf P/\partial t\) et \(\mathbf j_M=\mathbf{rot}\,\mathbf M\).
:::

### Ce qu'est un diélectrique [SLIDES]

Un **diélectrique** est un isolant : pas de déplacement *macroscopique* de charges. Exemples : papier, bois sec, plastiques, téflon, air sec, eau pure, huiles, verres.

### Dipôles induits et champ dépolarisant [SLIDES]

Sous un champ \(\mathbf{E}_\text{ext}\), chaque atome se déforme : le nuage d'électrons et le noyau s'écartent d'une distance \(a\). Il apparaît un **dipôle induit** \(p = qa\). Avec \(n\) dipôles par unité de volume, on définit la **polarisation** \(\mathbf{P}\) [EXPLICATION] : le moment dipolaire par unité de volume, \(P = nqa\).
- Au centre, la matière reste neutre (les + et les − voisins se compensent).
- Sur les bords, il reste des charges non compensées : \(Q_\text{pol} = qnaS\), soit une densité surfacique \(\sigma = qna\) [SLIDES] (\(= P\), [EXPLICATION]).
- Ces charges créent un **champ dépolarisant**, **opposé** à \(\mathbf{E}_\text{ext}\) : le champ est partiellement **écranté** dans le diélectrique.

[[sim:polslab]]

En volume, si \(\mathbf{P}\) n'est pas uniforme, des charges apparaissent : \(\rho_\text{lié} = -\mathrm{div}\,\mathbf{P}\) [SLIDES]. [EXPLICATION] Si \(\mathbf{P}\) est uniforme, \(\rho_\text{lié} = 0\) en volume, il ne reste que les charges de surface. [SLIDES] La slide 27 donne aussi \(\rho_\text{lié} = -\mathrm{grad}\big[\frac{\varepsilon_r - 1}{\varepsilon_r}\big]\cdot\mathbf{D}\).

[[sim:spuni]]

### Courants liés à la matière [SLIDES]

Quand \(\mathbf{P}\) varie dans le temps, les charges liées bougent : **courant de polarisation** \(\partial\mathbf{P}/\partial t\). Les petites boucles de courant des moments magnétiques donnent un **courant d'aimantation** \(\mathbf{j}_M = \mathbf{rot}\,\mathbf{M}\) (\(\mathbf{M}\) : aimantation, moment magnétique par unité de volume). La slide 52 les appelle des courants équivalents « fictifs ».

## 4. Maxwell dans la matière

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 3 a montré que la matière crée ses propres charges (et courants) liés. On les intègre maintenant dans les équations de Maxwell : c'est là qu'apparaissent \(\mathbf D\) et \(\mathbf H\), les relations de passage entre deux milieux et les relations constitutives (\(\varepsilon_r\), \(\mu_r\)). C'est la version « matière » de la partie 1.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- \(\mathbf D=\varepsilon_0\mathbf E+\mathbf P\), \(\mathbf H=\mathbf B/\mu_0-\mathbf M\) : \(\mathbf D\) et \(\mathbf H\) n'ont que les sources externes.
- Passage : \(D_\perp\), \(B_\perp\), \(E_\parallel\), \(H_\parallel\) continus sans charges/courants libres ; \(E_\perp\) saute quand même.
- LHI : \(\mathbf P=\varepsilon_0\chi\mathbf E\), \(\chi\) sans dimension, \(\varepsilon_r=1+\chi\) (eau ≈ 80). Une charge dans un diélectrique crée un champ \(\varepsilon_r\) fois plus faible.
:::

### Équations macroscopiques [SLIDES]

On sépare les charges et courants *externes* (que l'on contrôle) de ceux liés à la matière :
\[ \mathrm{div}\,\mathbf{E} = \frac{\rho_\text{ext} - \mathrm{div}\,\mathbf{P}}{\varepsilon_0}, \qquad \mathbf{rot}\,\mathbf{B} = \mu_0\Big(\mathbf{j}_\text{ext} + \frac{\partial\mathbf{P}}{\partial t} + \mathbf{rot}\,\mathbf{M}\Big) + \varepsilon_0\mu_0\frac{\partial\mathbf{E}}{\partial t}. \]

Écriture équivalente avec deux nouveaux champs :
\[ \mathrm{div}\,\mathbf{D} = \rho_\text{ext} \qquad \mathbf{rot}\,\mathbf{E} = -\frac{\partial\mathbf{B}}{\partial t} \qquad \mathrm{div}\,\mathbf{B} = 0 \qquad \mathbf{rot}\,\mathbf{H} = \mathbf{j}_\text{ext} + \frac{\partial\mathbf{D}}{\partial t} \]
\[ \mathbf{D} = \varepsilon_0\mathbf{E} + \mathbf{P}\ \ (\text{déplacement électrique}) \qquad\quad \mathbf{H} = \frac{\mathbf{B}}{\mu_0} - \mathbf{M}\ \ (\text{champ magnétique } \mathbf{H}) \]

[EXPLICATION] L'intérêt : \(\mathbf{D}\) et \(\mathbf{H}\) n'ont que les sources externes. Toute la matière est cachée dans \(\mathbf{P}\) et \(\mathbf{M}\).

### Relations de passage [SLIDES]

Slide 29 : \((\mathbf{D}^{(1)} - \mathbf{D}^{(2)})\cdot\mathbf{n} = \sigma_s\), \((\mathbf{B}^{(1)} - \mathbf{B}^{(2)})\cdot\mathbf{n} = 0\), \((\mathbf{t}\times\mathbf{n})\cdot(\mathbf{E}^{(1)} - \mathbf{E}^{(2)}) = 0\), \((\mathbf{t}\times\mathbf{n})\cdot(\mathbf{H}^{(1)} - \mathbf{H}^{(2)}) = \mathbf{j}_s\cdot\mathbf{t}\). [EXPLICATION] Autrement dit (\(\perp\) : composante normale ; \(\parallel\) : tangentielle ; « saute de » = la différence entre les deux côtés vaut) :
- \(\mathbf{D}_\perp\) saute de la charge surfacique libre \(\sigma_s\) ; \(\mathbf{B}_\perp\) est toujours continu.
- \(\mathbf{E}_\parallel\) est toujours continu ; \(\mathbf{H}_\parallel\) saute du courant surfacique \(\mathbf{j}_s\).

[SLIDES] L'encadré de la slide écrit : \(D_\perp\), \(B_\perp\), \(E_\parallel\), \(H_\parallel\) continus. [EXPLICATION] C'est le cas \(\sigma_s = 0\) et \(\mathbf{j}_s = 0\) (charges et courants *libres*), le cas habituel entre deux diélectriques. Attention : \(E_\perp\) saute quand même, à cause des charges de *polarisation*.

[[sim:spassage]]

### Relations constitutives [SLIDES]

Elles disent comment \(\mathbf{P}\) répond à \(\mathbf{E}\).
- **Isotrope** : les propriétés ne dépendent pas de l'orientation du champ (liquide, gaz). **Linéaire** : \(\mathbf{P}\) proportionnel à \(\mathbf{E}\). **Homogène** : les propriétés ne dépendent pas du point.
- Milieu **LHI** (linéaire, homogène, isotrope) : \(\mathbf{P} = \varepsilon_0\,\chi\,\mathbf{E}\), où \(\chi\) est la **susceptibilité électrique**, **sans dimension**. [EXPLICATION] Alors \(\mathbf{D} = \varepsilon_0\varepsilon_r\mathbf{E}\) avec \(\varepsilon_r = 1 + \chi\) (**permittivité relative**).
- **Anisotrope** (quartz, scotch, verre sous contrainte) : \(\chi\) devient un tableau \(3\times3\) (tenseur), \(P_i = \varepsilon_0\chi_{ij}E_j\).
- **Non linéaire** : \(P_i = \varepsilon_0[\chi_{ij}E_j + \chi_{ijk}E_jE_k + \cdots]\).

[[sim:saniso]]

[[sim:snonlin]]

**Valeurs statiques de \(\chi\)** [SLIDES] **:** téflon 1,1 ; benzène 1,29 ; verre 4,4–8,9 ; isopropanol 17,3 ; acétone 19,7 ; **eau 77,5** ; HF 82,6 ; TiO_{2} 114 ; SrTiO_{3} 300–10 000.

**Écrantage** [SLIDES] **:** une charge \(q\) dans un diélectrique crée \(E = \dfrac{q}{4\pi\varepsilon_0\varepsilon_r}\dfrac{1}{r^2}\), soit \(\varepsilon_r\) fois moins que dans le vide. [EXPLICATION] Dans l'eau (\(\varepsilon_r \approx 80\)), l'attraction entre ions est divisée par 80 : c'est pour ça que l'eau dissout les sels (« application en chimie : solubilité »).

[[sim:secran]]

**Localité** [SLIDES] **:** un milieu est **local** si la réponse en un point ne dépend que du champ en ce point. Sinon, \(\mathbf{j}(\mathbf{r}) = \int\gamma(\mathbf{r} - \mathbf{r}')\,\mathbf{E}(\mathbf{r}')\,d^3r'\), soit \(\mathbf{j}(\mathbf{k}) = \sigma(\mathbf{k})\,\mathbf{E}(\mathbf{k})\) en Fourier.

## 5. Dispersion et absorption

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 4 a résumé la réponse du matériau par \(\varepsilon_r\). Mais cette réponse n'est pas instantanée : les charges ont de l'inertie. Résultat : \(\varepsilon_r\) dépend de la fréquence (**dispersion**) et devient complexe, sa partie imaginaire mesurant l'énergie absorbée. On voit aussi le lien obligé entre les deux (Kramers-Kronig).
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Dispersif = dépend de \(\omega\) = la réponse a du retard (inertie des charges).
- \(\varepsilon_r=\varepsilon'+i\varepsilon''\) : les pertes sont dans \(\varepsilon''\), \(\mathcal P_{\text{abs}}=\frac{\omega\varepsilon_0}{2}\varepsilon''|\mathbf E|^2\).
- Kramers-Kronig (causalité) : absorbant ⇔ dispersif. Poynting \(\mathbf E\times\mathbf H\) = flux d'énergie.
:::

### Milieu dispersif [SLIDES]

Un milieu est **dispersif** si son comportement dépend de la fréquence : \(\mathbf{j}(\omega) = \sigma(\omega)\,\mathbf{E}(\omega)\). Dans le temps, cela veut dire que la réponse à l'instant \(t\) dépend du champ aux instants *passés* : \(\mathbf{j}(t) = \int G_\sigma(t - t')\,\mathbf{E}(t')\,dt'\).

**Origine physique : l'oscillateur harmonique** [SLIDES]**.** Une charge liée par un ressort, avec frottement : \(m\ddot{x} = -kx - m\gamma\dot{x} + F(t)\). En fréquence :
\[ x(\omega) = \frac{F(\omega)}{m}\,\frac{1}{k/m - \omega^2 - i\gamma\omega}. \]
L'**inertie** de la charge crée un **retard** (vu dans le temps), qui est la même chose qu'une **dispersion** (vue en fréquence). En électromagnétisme, l'absorption se décrit par une **constante diélectrique complexe** \(\varepsilon_r(\omega) = \varepsilon'(\omega) + i\varepsilon''(\omega)\).

[[sim:sretard]]


### Relations de Kramers-Kronig [SLIDES]

\(\varepsilon'\) et \(\varepsilon''\) ne sont pas indépendants : chacun se calcule à partir de l'autre par une intégrale sur toutes les fréquences. Conséquences :
- tout milieu absorbant est dispersif, et inversement ;
- en spectroscopie, on obtient la partie réelle à partir d'une mesure de la partie imaginaire (l'absorption).

[AJOUT] Ces relations viennent de la causalité : la matière ne peut pas répondre avant d'avoir reçu le champ.

[[sim:skk]]

### Bilan d'énergie [SLIDES]

- **Vecteur de Poynting** \(\boldsymbol{\Pi} = \mathbf{E}\times\mathbf{H}\) ; la slide 37 appelle \(-\mathrm{div}(\mathbf{E}\times\mathbf{H})\) « l'énergie rayonnée » ([EXPLICATION] c'est le flux d'énergie transporté par l'onde). Moyenne temporelle : \(\langle\boldsymbol{\Pi}\rangle = \frac12\mathrm{Re}(\mathbf{E}\wedge\mathbf{H}^*)\). [AJOUT] Unité : W/m².
- Puissance volumique **absorbée** par la matière (W/m³) : \(\mathcal{P}_\text{abs} = \frac12\mathrm{Re}[\mathbf{j}\cdot\mathbf{E}^*] = \dfrac{\omega\varepsilon_0}{2}\,\varepsilon''(\omega)\,|\mathbf{E}|^2\). Les **pertes diélectriques** sont dans \(\varepsilon''\) (charges libres incluses).
- Puissance fournie par une source externe : \(\mathcal{P}_s = \frac12\mathrm{Re}(\mathbf{j}_\text{ext}\cdot\mathbf{E}^*)\).
- Bilan : \(\mathrm{div}\,\langle\boldsymbol{\Pi}\rangle = -\mathcal{P}_\text{abs} + \mathcal{P}_s\) (sous forme intégrale : flux sortant d'une surface = fourni − absorbé).

[[sim:spoynting]]

## 6. Origine microscopique de la polarisation

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 5 a dit que \(\varepsilon_r\) varie avec la fréquence, sans dire pourquoi. Ici on regarde **ce qui bouge** dans le matériau : électrons, ions, molécules qui s'orientent, charges aux interfaces. Chaque mécanisme répond jusqu'à une certaine fréquence, ce qui explique la forme de \(\varepsilon_r(\omega)\) (exemple : l'eau et le modèle de Debye).
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Quatre mécanismes : électronique (jusqu'à l'UV), ionique (IR), orientation (micro-ondes), interfaciale.
- Seule l'orientation (dipôles permanents) dépend de \(T\) : \(\varepsilon_r-1\) croît avec \(1/T\).
- Debye (eau) : relaxation de temps \(\tau\), \(\varepsilon_r=1+(\varepsilon_s-1)/(1-i\omega\tau)\). Quartz : piézoélectrique.
:::

### Quatre mécanismes

[SLIDES] La slide 39 nomme quatre mécanismes : électronique, par orientation, ionique, interfaciale, avec des dessins (champ nul / champ appliqué) mais sans texte. [EXPLICATION] Les descriptions ci-dessous sont ma lecture des dessins ; les fréquences viennent de la figure de la slide 42, et c'est moi qui les relie aux mécanismes de la slide 39.

| Mécanisme | Ce qui se passe sous champ | Jusqu'à quelle fréquence |
|---|---|---|
| électronique | le nuage d'électrons se décale par rapport au noyau | UV (\(\sim 10^{15}\) Hz) |
| d'orientation (dipolaire) | des molécules qui ont déjà un dipôle permanent (eau) s'alignent | micro-ondes (\(\sim 10^9\) Hz) |
| ionique (« atomic » sur la figure) | les ions + et − du réseau se décalent | infrarouge (\(\sim 10^{12}\) Hz) |
| interfaciale | des charges s'accumulent aux frontières entre zones différentes | pas sur la figure |

[SLIDES] Figure de la slide 42 (\(\varepsilon = \varepsilon' + i\varepsilon''\), \(\varepsilon(\omega) = 1 + \chi(\omega)\)) : de gauche à droite, « ionic » aux basses fréquences, « dipolar » vers \(10^9\) Hz (micro-ondes), « atomic » vers \(10^{12}\) Hz (infrarouge), « electronic » vers \(10^{15}\) Hz (UV). [EXPLICATION] Quand la fréquence monte, les mécanismes « décrochent » l'un après l'autre : \(\varepsilon'\) descend par marches, \(\varepsilon''\) a un pic à chaque décrochage. Aux fréquences optiques, seule la polarisation électronique reste.

[[sim:mecanismes]]

**Effet de la température** [SLIDES] (slide 40) : pour les molécules polaires (CH_{3}Cl, CH_{2}Cl_{2}), \(\varepsilon_r - 1\) augmente avec \(1/T\) (droites montantes) ; pour CCl_{4} et CH_{4}, droites horizontales. [EXPLICATION] Les premières sont des molécules polaires : l'agitation thermique désoriente leurs dipôles. Les secondes sont non polaires : seule la polarisation électronique agit, et elle ne dépend pas de \(T\).

[[sim:stemp]]

**Quartz** [SLIDES] (slide 41) : un cristal de quartz comprimé, relié à un voltmètre ; « application micro-positionnement 100 V / 1 µm ». [EXPLICATION] Comprimer le cristal fait apparaître une tension ; à l'inverse, une tension le déforme : c'est la **piézoélectricité**.

[[sim:spiezo]]

### Eau liquide et modèle de Debye [SLIDES]

Slide 43 : courbes de Re(\(n\)) et Im(\(n\)) de l'eau en fonction de \(\lambda\), avec le visible repéré. [EXPLICATION] Ma lecture de la figure : Im(\(n\)), donc l'absorption, est minimale dans le visible (**l'eau y est transparente**) et grande dans l'infrarouge et l'ultraviolet.

**Modèle de Debye** (eau) : la polarisation d'orientation suit le champ avec un temps de **relaxation** \(\tau\) :
\[ \frac{d\mathbf{P}}{dt} = -\frac{1}{\tau}\mathbf{P} + A\,\mathbf{E} \quad\Rightarrow\quad \varepsilon_r(\omega) = 1 + \frac{\varepsilon_s - 1}{1 - i\omega\tau}, \]
où \(\varepsilon_s\) est la permittivité statique (\(\omega = 0\)). **Modèle de Cole-Cole** (polymères) : même forme avec un exposant, \(\varepsilon_r = 1 + (\varepsilon_s - 1)/(1 - i\omega\tau)^{1-\beta}\), \(0 \le \beta < 1\).

[[sim:debye]]

[[sim:scolecole]]

## 7. Métaux et cristaux ioniques

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Jusqu'ici, des isolants. On termine avec les **métaux**, où les électrons sont libres (modèle de Drude), et les cristaux ioniques. Même démarche que la partie 6 (un modèle de ce qui bouge donne \(\varepsilon_r(\omega)\)), avec une conséquence visible : pourquoi un métal réfléchit la lumière en dessous d'une fréquence et la laisse passer au-dessus.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Drude : \(\omega_p^2=Ne^2/(m\varepsilon_0)\). Métal réfléchissant sous \(\omega_p\), transparent au-dessus.
- Cu et Au : couleur due aux transitions inter-bandes (bandes d), que Drude n'explique pas.
- Cristaux ioniques : Lorentz, phonons optiques, résonance \(\omega_T\) dans l'IR, réflectivité ≈ 1 entre \(\omega_T\) et \(\omega_L\).
:::

### Modèle de Drude [SLIDES]

Équation dynamique classique d'un électron, [EXPLICATION] libre (pas de ressort, contrairement à l'oscillateur) avec un frottement \(\Gamma\) :
\[ m\frac{d^2\mathbf{r}}{dt^2} + m\Gamma\frac{d\mathbf{r}}{dt} = -e\mathbf{E} \quad\Rightarrow\quad \boxed{\varepsilon_r(\omega) = 1 - \frac{\omega_p^2}{\omega^2 + i\Gamma\omega}, \qquad \omega_p^2 = \frac{Ne^2}{m\varepsilon_0}} \]
\(\omega_p\) est la **pulsation plasma** (\(N\) : nombre d'électrons libres par m³).
- \(\omega < \omega_p\) : le métal est **réfléchissant**. [EXPLICATION] (Sans amortissement, \(\varepsilon_r < 0\) : l'onde ne pénètre pas.)
- \(\omega > \omega_p\) : le métal devient **transparent**.
- Aluminium : \(\hbar\omega_p = 15{,}8\) eV, \(\tau = 8{,}0\) fs ; « réfléchissant pour \(\omega < \omega_p\) et transparent pour \(\omega > \omega_p\) » ; propriétés dues aux électrons de la bande de conduction (gaz d'électrons libres). [EXPLICATION] 15,8 eV est dans l'ultraviolet : l'aluminium réfléchit tout le visible.

**Limites de Drude** [SLIDES] **:** le cuivre absorbe même pour \(\omega < \omega_p\). Drude n'explique pas la couleur de Cu et Au. La cause : des **transitions inter-bandes**, « mécanisme d'absorption par les bandes \(d\) (exemple du cuivre) ». [EXPLICATION] Un électron d'une bande \(d\) absorbe un photon visible et monte au-dessus du niveau de Fermi (flèches de la figure).

[[sim:drude]]

### Cristaux polaires (ioniques) [SLIDES]

**Modèle de Lorentz** : vibrations du réseau cristallin, **phonons optiques**. La slide schématise les modes « optique » et « acoustique » d'une chaîne diatomique. [EXPLICATION] Dans le mode optique, les deux sortes d'ions vibrent en opposition ; dans le mode acoustique, ils vibrent ensemble.

[[sim:sphonon]]
\[ \varepsilon(\omega) = \varepsilon_\infty\Big[1 + \frac{\omega_L^2 - \omega_T^2}{\omega_T^2 - \omega^2 - i\Gamma\omega}\Big] \]
Résonance pour \(\omega = \omega_T\), dans l'**infrarouge**. La réflectivité est proche de 1 entre \(\omega_T\) et \(\omega_L\). Exemples (slide 49) : NaCl (\(\approx 100\) µm), SiC (\(\approx 12\) µm). La slide écrit « \(\omega_T \approx 100\) µm » : [EXPLICATION] il s'agit de la longueur d'onde de la résonance.

[[sim:lorentz]]

**Refroidissement radiatif** [SLIDES] (slide 50, absente de la version 2025) : schéma « photonic structure radiative cooling ». [EXPLICATION] Ma lecture : la structure réfléchit le soleil et rayonne sa chaleur vers l'espace, ce qui la refroidit. [AJOUT] Elles émettent surtout dans la fenêtre 8–13 µm, où l'atmosphère est transparente.

:::metier
- **Pertes diélectriques et chauffage.** \(\mathcal{P}_\text{abs} \propto \varepsilon''|\mathbf{E}|^2\) est la base du séchage et du chauffage par micro-ondes (pic de Debye de l'eau) et de la mesure d'humidité des matériaux de construction par capteurs capacitifs : l'eau, avec \(\varepsilon_r \approx 80\), domine la permittivité d'un béton ou d'un bois humide.
- **Refroidissement radiatif et bâtiment.** Les revêtements qui émettent dans la fenêtre 8–13 µm sont étudiés pour refroidir des toitures sans énergie. Les modéliser demande exactement les outils de cette fiche (\(\varepsilon(\omega)\), réflectivité, absorption), et leur performance réelle dépend fortement de la météo : un cas typique de quantification d'incertitude.
:::

:::box
**À retenir pour le QCM**
- Convention de ce chapitre : \(e^{-i\omega t}\), \(\partial_t \to -i\omega\), \(\varepsilon'' > 0\) = absorption.
- Vide : \(\Delta\mathbf{E} - \frac{1}{c^2}\partial_t^2\mathbf{E} = 0\), \(c = 1/\sqrt{\varepsilon_0\mu_0}\). Polarisation : linéaire (\(\phi = p\pi\)), circulaire (\(\pm\pi/2\) et amplitudes égales), sinon elliptique.
- Macro : moyenne sur \(a_0 \ll d \ll \lambda\). \(\mathbf{D} = \varepsilon_0\mathbf{E} + \mathbf{P}\), \(\mathbf{H} = \mathbf{B}/\mu_0 - \mathbf{M}\), \(\mathrm{div}\,\mathbf{D} = \rho_\text{ext}\), \(\mathbf{rot}\,\mathbf{H} = \mathbf{j}_\text{ext} + \partial_t\mathbf{D}\).
- \(\rho_\text{lié} = -\mathrm{div}\,\mathbf{P}\), \(\mathbf{j}_M = \mathbf{rot}\,\mathbf{M}\), champ dépolarisant opposé au champ appliqué.
- LHI : \(\mathbf{P} = \varepsilon_0\chi\mathbf{E}\), \(\chi\) sans dimension, \(\varepsilon_r = 1 + \chi\) ; eau \(\chi \approx 80\).
- Dispersif \(\Leftrightarrow\) dépend de \(\omega\) \(\Leftrightarrow\) retard. Kramers-Kronig : absorbant \(\Leftrightarrow\) dispersif.
- Pertes \(\propto \varepsilon''\) : \(\mathcal{P}_\text{abs} = \frac{\omega\varepsilon_0}{2}\varepsilon''|\mathbf{E}|^2\). Poynting \(\mathbf{E}\times\mathbf{H}\).
- Polarisation : électronique (UV), ionique (IR), orientation (micro-ondes, \(\propto 1/T\)), interfaciale.
- Drude : \(\omega_p^2 = Ne^2/(m\varepsilon_0)\), réfléchissant sous \(\omega_p\), transparent au-dessus. Cu et Au : inter-bandes.
- Cristaux ioniques : Lorentz, phonons optiques, résonance \(\omega_T\) dans l'IR.
:::

:::box
**Pièges classiques**
- \(\chi\) est **sans dimension** ; \(\varepsilon_r = 1 + \chi\), pas \(\chi\) tout court.
- \(\rho_\text{lié} = -\mathrm{div}\,\mathbf{P}\) : il y a un signe moins.
- \(\mathbf{H} = \mathbf{B}/\mu_0 - \mathbf{M}\), et non \(\mu_0\mathbf{B} - \mathbf{M}\).
- Le champ dépolarisant est **opposé** au champ appliqué : il réduit le champ, il ne l'augmente pas.
- Les pertes sont dans la partie **imaginaire** \(\varepsilon''\), pas dans \(\varepsilon'\).
- \((\mathbf{A}, V) \Rightarrow (\mathbf{E}, \mathbf{B})\) est unique ; l'inverse ne l'est pas (jauge).
- Drude : réfléchissant pour \(\omega < \omega_p\), transparent pour \(\omega > \omega_p\) (pas l'inverse).
- Ce sont les dipôles *permanents* (orientation) qui dépendent de \(T\), pas la polarisation électronique.
- Polarisation circulaire : il faut le déphasage de \(\pi/2\) **et** des amplitudes égales.
:::

## QCM d'entraînement — 30 questions

*Sans la fiche, 20 min. Chaque case est un vrai/faux indépendant : ne t'arrête pas à la première bonne réponse.*

:::qcm QCM d'entraînement — ondes électromagnétiques
1. Équations de Maxwell (vide, avec sources) : lesquelles sont justes?
a) div E = ρ/ε_{0}
b) div B = µ_{0} j
c) rot E = −∂_{t}B
d) rot B = µ_{0}j + ε_{0}µ_{0} ∂_{t}E
= a,c,d · div B = 0 toujours.
2. Dans ce chapitre, le régime monochromatique…
a) s’écrit Re[E(r)e^{−iωt}]
b) remplace ∂_{t} par − iω
c) donne rot E = iωB
d) remplace ∂_{t} par +iω
= a,b,c · Convention e^{−iωt} de ce chapitre.
3. Dans le vide sans sources…
a) \(\Delta\mathbf{E} - \frac{1}{c^2}\partial_t^2\mathbf{E} = 0\)
b) c = 1/\(\sqrt{ε_0µ_0}\)
c) \(\Delta\mathbf{E} + \frac{\omega^2}{c^2}\mathbf{E} = 0\) en monochromatique
d) les seules solutions sont sphériques
= a,b,c · Ondes planes et sphériques.
4. Lumière visible :
a) λ ∼ 0,5 µm
b) ν ∼ 10^{15} Hz
c) λ ∼ 1 cm
d) λ ∼ 1 nm
= a,b · c/λ = 3 · 10^{8}/0,5 · 10^{−6} = 6 · 10^{14} Hz.
5. Ordre de fréquence croissante :
a) radio, micro-ondes, IR, visible, UV, X
b) micro-ondes, radio, IR, visible, UV, X
c) IR, visible, micro-ondes, UV, radio, X
d) X, UV, visible, IR, micro-ondes, radio
= a · λ décroît de 10^{3} m (radio) à 10^{−10} m (X).
6. Onde plane, ϕ = ϕ_{y} − ϕ_{x} :
a) ϕ = 0 : linéaire
b) ϕ = π : linéaire
c) ϕ = π/2 et E_{x}^{0} = E_{y}^{0} : circulaire
d) ϕ = π/2 et E_{x}^{0} ≠ E_{y}^{0} : circulaire
= a,b,c · d est elliptique : il faut des amplitudes égales.
7. Potentiels :
a) B = rot A
b) E = −∂_{t}A − grad V
c) (A, V ) fixe E, B de façon unique
d) E, B fixent (A, V ) de façon unique
= a,b,c · d est faux : invariance de jauge.
8. Passage au champ macroscopique :
a) a_{0} ∼ 0,1 nm
b) moyenne sur d avec a_{0} ≪ d ≪ λ
c) moyenne sur d ≫ λ
d) les variations à l’échelle a_{0} ne sont pas pertinentes
= a,b,d · d reste petit devant λ.
9. Un diélectrique…
a) n’a pas de déplacement macroscopique de charges
b) exemples : eau pure, verre, téflon
c) exemple : cuivre
d) porte des dipôles induits p = qa
= a,b,d · Le cuivre est un conducteur.
10. Le champ dépolarisant…
a) est opposé à E_{ext}
b) est dans le sens de E_{ext}
c) écrante partiellement le champ
d) vient des charges de polarisation de surface
= a,c,d · Il réduit le champ dans le matériau.
11. Charges de polarisation :
a) ρ_{lié} = −div P
b) ρ_{lié} = +div P
c) en surface, σ = qna
d) ρ_{lié} = 0 en volume si P est uniforme
= a,c,d · Signe moins ; div d’un champ uniforme = 0.
12. Maxwell dans la matière :
a) div D = ρ_{ext}
b) rot H = j_{ext} + ∂_{t}D
c) D = ε_{0}E + P
d) H = µ_{0}B − M
= a,b,c · H = B/µ_{0} − M.
13. Courants liés à la matière :
a) j_{M} = rot M
b) courant de polarisation ∂_{t}P
c) j_{M} = div M
d) les courants d’aimantation sont des courants équivalents «fictifs»
= a,b,d · j_{M} est un rotationnel.
14. Sans charges ni courants de surface, sont continus :
a) D_{⊥}
b) E_{∥}
c) B_{⊥}
d) E_{⊥}
= a,b,c · E_{⊥} saute à cause des charges de polarisation.
15. Milieu LHI :
a) P = ε_{0}χE
b) χ est sans dimension
c) χ est un tenseur
d) ε_{r} = 1 + χ
= a,b,d · Tenseur seulement si anisotrope.
16. Susceptibilité statique de l’eau :
a) ≈ 1
b) ≈ 4
c) ≈ 80
d) ≈ 10^{4}
= c · 77,5 dans le tableau des slides.
17. Une charge q placée dans l’eau…
a) crée un champ divisé par ε_{r} ≈ 80
b) cela explique que l’eau dissolve les sels
c) crée un champ multiplié par 80
d) crée le même champ que dans le vide
= a,b · E = q/(4πε_{0}ε_{r}r^{2}).
18. Milieu dispersif :
a) son comportement dépend de la fréquence
b) sa réponse à t dépend du champ aux instants passés
c) σ dépend de ω
d) sa réponse est instantanée
= a,b,c · Réponse avec retard, donc pas instantanée.
19. Kramers-Kronig :
a) tout milieu absorbant est dispersif
b) tout milieu dispersif est absorbant
c) on peut obtenir ε′ à partir de ε″
d) ε′ et ε″ sont indépendants
= a,b,c · «Et vice versa» sur la slide 36.
20. Puissance absorbée par la matière :
a) proportionnelle à ε″
b) proportionnelle à ε′
c) \(\frac{\omega\varepsilon_0}{2}\,\varepsilon''|\mathbf{E}|^2\)
d) nulle si ε″ = 0
= a,c,d · Pertes diélectriques = ε″.
21. Vecteur de Poynting :
a) E × H
b) moyenne ½ Re(E ∧ H*)
c) s’exprime en W/m^{2}
d) s’exprime en W/m^{3}
= a,b,c · W/m^{3} est l’unité de P_{abs}.
22. Polarisation d’orientation :
a) concerne les molécules à dipôle permanent
b) diminue quand T augmente
c) existe pour CCl_{4} et CH_{4}
d) décroche vers les micro-ondes
= a,b,d · CCl_{4} et CH_{4} sont non polaires (courbe plate).
23. Aux fréquences optiques ( ∼ 10^{15} Hz), il reste la polarisation…
a) électronique
b) d’orientation
c) ionique
d) interfaciale
= a · Les autres mécanismes ont décroché avant.
24. Modèle de Debye :
a) décrit l’eau
b) décrit la relaxation de la polarisation d’orientation
c) ε_{r} = 1 + (ε_{s} − 1)/(1 − iωτ)
d) décrit les métaux
= a,b,c · Les métaux, c’est Drude.
25. Modèle de Drude :
a) ε_{r} = 1 − ω_{p}^{2}/(ω^{2} + iΓω)
b) ω_{p}^{2} = Ne^{2}/(mε_{0})
c) pour ω < ω_{p}, le métal réfléchit
d) pour ω < ω_{p}, le métal est transparent
= a,b,c · Le piège d est l’inverse de la réalité.
26. Aluminium :
a) ħω_{p} ≈ 15,8 eV
b) transparent pour ω > ω_{p}
c) propriétés dues aux électrons de conduction
d) Drude explique aussi la couleur du cuivre
= a,b,c · Drude ne suffit pas pour Cu et Au.
27. Couleur du cuivre et de l’or :
a) transitions inter-bandes
b) électrons des bandes d
c) Drude suffit à l’expliquer
d) le cuivre absorbe même pour ω < ω_{p}
= a,b,d · Inter-bandes, bandes d.
28. Cristaux polaires (NaCl, SiC) :
a) modèle de Lorentz
b) résonance à ω_{T} dans l’infrarouge
c) phonons optiques
d) résonance dans les rayons X
= a,b,c · Résonance infrarouge.
29. Eau liquide :
a) transparente dans le visible
b) absorbe fortement dans l’IR
c) absorbe plus dans le visible que dans l’IR
d) son indice complexe dépend de λ
= a,b,d · Minimum d’absorption dans le visible.
30. Milieux non simples :
a) anisotrope : χ devient un tenseur χ_{ij}
b) exemples : quartz, scotch, verre sous contrainte
c) non linéaire : terme en χ_{ijk}E_{j}E_{k}
d) l’eau liquide est anisotrope
= a,b,c · Un liquide est isotrope.
:::
