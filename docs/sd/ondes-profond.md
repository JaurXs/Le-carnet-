# Ondes dans la matière : comprendre en profondeur

*Smart Devices · doc profond · à lire après la fiche « Ondes électromagnétiques dans le vide et dans la matière »*

:::box
**Où on va**

[AJOUT] La fiche donne les formules de tes slides : \(\mathbf D\), \(\mathbf P\), \(\varepsilon_r(\omega)\), Debye, Drude, Lorentz. Ce doc répond aux **pourquoi** : pourquoi on moyenne le champ, d'où viennent les charges liées et pourquoi la **forme** d'un objet change le champ dans lui, pourquoi \(\mathbf D\) existe, d'où sort \(\varepsilon(\omega)\), pourquoi \(\varepsilon''\) *est* l'absorption, pourquoi la causalité impose Kramers-Kronig, et comment tout cela se voit (indice, réflexion, effet de peau). Les trois modèles du cours (Debye, Drude, Lorentz) apparaissent comme **un seul** modèle vu sous trois angles.

Convention du chapitre partout : \(e^{-i\omega t}\), donc \(\partial_t \to -i\omega\) et \(\varepsilon'' > 0\) signifie absorption. Tout ce qui n'est pas sur tes slides est marqué [AJOUT].
:::

## 1. Le champ macroscopique : pourquoi on moyenne, et quand ça casse

:::box
**Où on va**
Toute la suite utilise un champ \(\mathbf E\) « dans la matière ». Ce champ n'existe pas au sens microscopique : c'est une moyenne. On voit à quelle condition elle a un sens, et un cas où elle n'en a plus.
:::

[AJOUT] Entre deux noyaux distants de \(a_0 \sim 0{,}1\) nm, le champ microscopique varie énormément : il vaut à peu près \(e/(4\pi\varepsilon_0 r^2)\), soit \(\sim 10^{11}\) V/m à 0,1 nm d'une charge élémentaire. Une onde lumineuse, elle, a un champ de quelques V/m à quelques kV/m, qui varie sur \(\lambda \sim 500\) nm. Les deux échelles sont séparées d'un facteur 5000.

On moyenne donc sur un volume de côté \(d\) avec \(a_0 \ll d \ll \lambda\) :
- \(d \gg a_0\) pour que le volume contienne beaucoup d'atomes (avec \(d = 10\) nm : \((10/0{,}1)^3 = 10^6\) atomes) et que le résultat ne dépende plus de la position exacte du volume ;
- \(d \ll \lambda\) pour ne pas effacer l'onde elle-même.

Le champ moyen obéit alors à des équations de Maxwell **avec** des charges et courants moyens, et la matière se résume à \(\mathbf P\) (et \(\mathbf M\)).

**Quand ça casse.** Rayons X : \(\lambda \sim 0{,}1\) nm \(\sim a_0\). Il n'y a plus de \(d\) possible entre les deux. L'onde « voit » les atomes un par un et elle est **diffractée** par le réseau (c'est ainsi qu'on mesure les structures cristallines). Parler d'un \(\varepsilon\) du cristal dans ce cas n'a de sens que pour la partie de l'onde qui ne voit pas la périodicité.

:::box
**À retenir**
- Le \(\mathbf E\) du cours est une **moyenne** sur \(a_0 \ll d \ll \lambda\). Toute la théorie de \(\varepsilon\) repose sur cette séparation d'échelles.
- Si \(\lambda\) devient comparable à \(a_0\) (rayons X), la description par \(\varepsilon\) ne suffit plus : diffraction.
:::

## 2. Les charges liées : d'où elles viennent, et pourquoi la forme compte

:::box
**Où on va**
La fiche dit : \(\sigma = P\) sur les bords, \(\rho_\text{lié} = -\mathrm{div}\,\mathbf P\) en volume, champ dépolarisant opposé. On démontre ces deux formules en trois lignes, puis on découvre une conséquence que les QCM adorent : le champ dans un matériau ne dépend pas seulement de \(\varepsilon_r\), mais aussi de la **forme** de l'objet.
:::

[AJOUT] **D'où vient \(\sigma = \mathbf P\cdot\mathbf n\).** Modèle simple : \(n\) atomes par m³, chacun avec un nuage d'électrons de charge \(-q\) décalé de \(\mathbf a\) par rapport au noyau \(+q\). Imagine deux gelées de charge, une positive et une négative, superposées, puis la négative glissée de \(-\mathbf a\). Au centre, elles se recouvrent encore : charge nulle. Sur la face où \(\mathbf P\) **sort**, une couche d'épaisseur \(a\cos\theta\) n'a plus que des charges positives : charge par unité de surface \(nqa\cos\theta = \mathbf P\cdot\mathbf n\). Sur la face d'entrée, la même chose en négatif.

**D'où vient \(\rho_\text{lié} = -\mathrm{div}\,\mathbf P\).** Si \(\mathbf P\) n'est pas uniforme, il « sort » plus de charge d'un petit volume par une face qu'il n'en entre par l'autre. La charge qui a quitté le volume est le flux de \(\mathbf P\) à travers sa surface ; la charge restante est donc \(-\oint \mathbf P\cdot d\mathbf S = -\int \mathrm{div}\,\mathbf P\,dV\). C'est le théorème de Gauss, rien d'autre.

**Le champ dépolarisant dépend de la forme.** Les charges liées sont là où \(\mathbf P\) traverse la surface. Leur champ dépend donc de la géométrie :
- **Plaque perpendiculaire au champ** (le diélectrique d'un condensateur plan). Les deux grandes faces portent \(\pm P\). Comme dans un condensateur, elles créent dedans un champ \(-P/\varepsilon_0\). Avec \(\mathbf D\) continu à travers les faces (pas de charge libre dessus) : \(\varepsilon_0 E_0 = \varepsilon_0\varepsilon_r E\), donc \(E = E_0/\varepsilon_r\). **Écrantage maximal.**
- **Plaque parallèle au champ** (ou aiguille). \(\mathbf P\) ne sort qu'aux deux bouts lointains. Au centre, aucun écrantage. Avec \(E\) tangent continu : \(E = E_0\), **quel que soit** \(\varepsilon_r\).
- **Sphère** (\(E_0\) = champ uniforme loin de la sphère). Les charges \(P\cos\theta\) créent dedans un champ uniforme \(-P/(3\varepsilon_0)\). On résout \(E = E_0 - \varepsilon_0(\varepsilon_r - 1)E/(3\varepsilon_0)\) : \(E = \dfrac{3E_0}{\varepsilon_r + 2}\).

Les trois cas tiennent dans une seule formule, avec un **facteur de dépolarisation** \(N\) (1 pour la plaque perpendiculaire, 1/3 pour la sphère, 0 pour l'aiguille) :
\[ \mathbf E_\text{dép} = -N\,\frac{\mathbf P}{\varepsilon_0}, \qquad E = \frac{E_0}{1 + N(\varepsilon_r - 1)}. \]

[[sim:sddepol]]

**Pourquoi c'est profond.** \(\varepsilon_r\) est une propriété du **matériau**. Le champ dedans est une propriété du matériau **et de la forme**. Une goutte d'eau (\(\varepsilon_r = 80\)) dans un champ : \(E = 3E_0/82 \approx 0{,}037\,E_0\). Une lame d'eau perpendiculaire : \(E_0/80 \approx 0{,}0125\,E_0\). Une lame parallèle : \(E_0\). Même eau, trois réponses.

:::box
**À retenir**
- \(\sigma = \mathbf P\cdot\mathbf n\) : la charge qui « dépasse » là où \(\mathbf P\) sort. \(\rho = -\mathrm{div}\,\mathbf P\) : Gauss appliqué au déplacement des charges.
- Champ dedans \(= E_0/(1 + N(\varepsilon_r - 1))\) : plaque ⟂ \(E_0/\varepsilon_r\), sphère \(3E_0/(\varepsilon_r+2)\), plaque ∥ \(E_0\).
- Une question qui dit seulement « un diélectrique dans un champ » est incomplète : il faut la forme et l'orientation.
:::

## 3. Pourquoi \(\mathbf D\) existe : séparer ce qu'on contrôle de ce que fait la matière

:::box
**Où on va**
\(\mathbf D = \varepsilon_0\mathbf E + \mathbf P\) paraît être une définition gratuite. On voit qu'elle sert à une chose précise : écrire Gauss avec les seules charges qu'on connaît, les charges libres. Puis on l'applique au condensateur, à charge fixée et à tension fixée, deux situations que l'on confond facilement.
:::

[AJOUT] Gauss dans la matière contient **toutes** les charges : \(\mathrm{div}(\varepsilon_0\mathbf E) = \rho_\text{libre} + \rho_\text{lié} = \rho_\text{libre} - \mathrm{div}\,\mathbf P\). On passe \(\mathbf P\) à gauche :
\[ \mathrm{div}(\varepsilon_0\mathbf E + \mathbf P) = \mathrm{div}\,\mathbf D = \rho_\text{libre}. \]
Les charges libres sont celles qu'on **impose** (on les met sur une armature avec un générateur). Les charges liées sont la **réponse** de la matière, inconnue au départ. \(\mathbf D\) permet de calculer d'abord ce qu'imposent les charges libres, puis d'en déduire \(\mathbf E = \mathbf D/(\varepsilon_0\varepsilon_r)\). Même logique pour \(\mathbf H\) avec les courants libres.

**Condensateur plan, on glisse un isolant \(\varepsilon_r\) qui remplit l'espace.**
- **À charge \(Q\) fixée** (condensateur chargé puis débranché) : \(D = Q/S\) ne change pas. \(E = D/(\varepsilon_0\varepsilon_r)\) est **divisé** par \(\varepsilon_r\), et la tension aussi. L'énergie \(Q^2/(2C)\) diminue : le système préfère avoir l'isolant dedans, qui est **aspiré**.
- **À tension \(V\) fixée** (générateur branché) : \(E = V/e\) ne change pas. \(D = \varepsilon_0\varepsilon_r E\) est **multiplié** par \(\varepsilon_r\) : le générateur doit fournir \(\varepsilon_r\) fois plus de charge.

Dans les deux cas \(C = \varepsilon_r C_0\). Ce qui change, c'est la grandeur que l'on tient fixe.

:::box
**À retenir**
- \(\mathrm{div}\,\mathbf D = \rho_\text{libre}\) : \(\mathbf D\) est le champ « des charges que tu contrôles ». \(\mathbf E\) est le champ réel, qui agit sur les charges.
- Charge fixée : \(E\) et \(V\) divisés par \(\varepsilon_r\). Tension fixée : \(Q\) multipliée par \(\varepsilon_r\). Toujours \(C = \varepsilon_r C_0\).
:::

## 4. L'oscillateur : d'où sort \(\varepsilon(\omega)\)

:::box
**Où on va**
La fiche donne trois formules (Debye, Drude, Lorentz). Ici on en démontre une seule, celle d'un électron lié forcé par l'onde, et on voit que les autres en sont des cas particuliers. On comprend surtout **pourquoi** \(\varepsilon'\) peut être plus grand que 1, plus petit que 1, ou négatif.
:::

[AJOUT] Un électron (masse \(m\), charge \(-e\)) est rappelé vers son atome (pulsation propre \(\omega_0\)), freiné (taux \(\Gamma\)), et poussé par le champ \(\mathbf E e^{-i\omega t}\) :
\[ m\ddot{\mathbf x} = -m\omega_0^2\mathbf x - m\Gamma\dot{\mathbf x} - e\mathbf E. \]
En régime forcé, \(\mathbf x = \mathbf x_0 e^{-i\omega t}\), donc \(\dot{\mathbf x} \to -i\omega\mathbf x\), \(\ddot{\mathbf x} \to -\omega^2\mathbf x\) :
\[ \mathbf x_0 = -\frac{e}{m}\,\frac{\mathbf E}{\omega_0^2 - \omega^2 - i\Gamma\omega}. \]
Avec \(N\) électrons par m³, \(\mathbf P = -Ne\mathbf x\), et \(\mathbf P = \varepsilon_0\chi\mathbf E\) donne
\[ \boxed{\varepsilon_r(\omega) = 1 + \frac{\omega_p^2}{\omega_0^2 - \omega^2 - i\Gamma\omega}}, \qquad \omega_p^2 = \frac{Ne^2}{m\varepsilon_0}. \]
Parties réelle et imaginaire :
\[ \varepsilon' = 1 + \frac{\omega_p^2(\omega_0^2 - \omega^2)}{(\omega_0^2 - \omega^2)^2 + \Gamma^2\omega^2}, \qquad \varepsilon'' = \frac{\omega_p^2\,\Gamma\omega}{(\omega_0^2 - \omega^2)^2 + \Gamma^2\omega^2} > 0. \]

**Les trois régimes, lus comme un enfant pousse une balançoire.**
- \(\omega \ll \omega_0\) : on pousse lentement, la balançoire suit **en phase**. \(\mathbf P\) dans le sens de \(\mathbf E\) : \(\varepsilon' = 1 + \omega_p^2/\omega_0^2 > 1\). Presque pas d'absorption.
- \(\omega \approx \omega_0\) : on pousse au rythme propre, la balançoire a un **quart de période de retard** et chaque poussée lui donne de l'énergie : \(\varepsilon''\) culmine (\(\approx \omega_p^2/(\Gamma\omega_0)\)).
- \(\omega \gg \omega_0\) : on pousse trop vite, la balançoire bouge **à l'opposé** (sa masse domine). \(\mathbf P\) opposé à \(\mathbf E\) : \(\varepsilon' < 1\), \(\varepsilon' \to 1 - \omega_p^2/\omega^2\).

Juste au-dessus de \(\omega_0\), si \(\Gamma\) est petit, \(\varepsilon'\) est même **négatif** : avec \(\Gamma \to 0\), \(\varepsilon' = 0\) pour \(\omega^2 = \omega_0^2 + \omega_p^2\). Dans la bande \(\omega_0 < \omega < \sqrt{\omega_0^2 + \omega_p^2}\), l'onde ne se propage pas (§ 8) : elle est réfléchie.

[[sim:sdloren]]

**Les trois modèles du cours sont ce modèle.**
- **Drude** (métal) : électrons libres, pas de ressort, \(\omega_0 = 0\). On obtient \(1 - \omega_p^2/(\omega^2 + i\Gamma\omega)\), exactement la formule de la fiche.
- **Lorentz** (cristal ionique) : ce sont les **ions** qui oscillent, \(\omega_0 = \omega_T\) dans l'infrarouge, et les électrons rapides ajoutent un fond constant \(\varepsilon_\infty\). La bande \(\varepsilon' < 0\) est la bande reststrahlen de \(\omega_T\) à \(\omega_L\) (§ 10).
- **Debye** (eau) : la masse ne compte plus (molécules qui tournent dans un liquide visqueux), on garde seulement le frottement et le rappel : premier ordre, pas de résonance, un temps de relaxation \(\tau\) (§ 7).

**Conséquence visible : la dispersion du verre.** Le verre a ses résonances électroniques dans l'ultraviolet. Le visible est **sous** \(\omega_0\), là où \(\varepsilon'\) **croît** avec \(\omega\). Donc \(n\) est plus grand pour le bleu que pour le rouge : un prisme dévie plus le bleu (problème 3).

:::box
**À retenir**
- Électron lié forcé : \(\varepsilon_r = 1 + \omega_p^2/(\omega_0^2 - \omega^2 - i\Gamma\omega)\). Avec \(e^{-i\omega t}\), \(\varepsilon'' > 0\) toujours.
- Sous \(\omega_0\) : en phase, \(\varepsilon' > 1\). À \(\omega_0\) : quadrature, \(\varepsilon''\) max. Au-dessus : opposition, \(\varepsilon' < 1\), voire \(< 0\) jusqu'à \(\sqrt{\omega_0^2 + \omega_p^2}\).
- Drude = \(\omega_0 = 0\) ; Lorentz = ions, \(\omega_0 = \omega_T\) ; Debye = sans inertie.
:::

## 5. Pourquoi \(\varepsilon''\) est l'absorption

:::box
**Où on va**
La fiche donne \(\mathcal P_\text{abs} = \frac{\omega\varepsilon_0}{2}\varepsilon''|\mathbf E|^2\). On la démontre, et on voit que \(\varepsilon''\) n'est rien d'autre que le **retard** de la matière sur le champ.
:::

[AJOUT] Le champ fournit aux charges la puissance volumique \(\mathbf j\cdot\mathbf E\), avec ici \(\mathbf j = \partial_t\mathbf P\) (les charges liées qui bougent). En notation complexe, la moyenne d'un produit de deux grandeurs réelles vaut \(\langle a\,b\rangle = \frac12\mathrm{Re}(\tilde a\,\tilde b^*)\). Avec \(\tilde{\mathbf j} = -i\omega\varepsilon_0\chi\tilde{\mathbf E}\) :
\[ \langle\mathbf j\cdot\mathbf E\rangle = \tfrac12\mathrm{Re}(-i\omega\varepsilon_0\chi)\,|\mathbf E|^2 = \tfrac12\,\omega\varepsilon_0\,\chi''\,|\mathbf E|^2 = \frac{\omega\varepsilon_0}{2}\,\varepsilon''\,|\mathbf E|^2. \]
(\(\mathrm{Re}(-i\chi) = \chi''\), et \(\chi'' = \varepsilon''\) puisque \(\varepsilon = 1 + \chi\).)

**Lecture physique.** Écris \(\chi = |\chi|e^{i\varphi}\). Alors \(\mathbf P(t) = \varepsilon_0|\chi|E\cos(\omega t - \varphi)\) : \(\varphi\) est le **retard** de \(\mathbf P\) sur \(\mathbf E\), et \(\chi'' = |\chi|\sin\varphi\).
- \(\varphi = 0\) : la matière prend de l'énergie pendant un quart de période et la rend au quart suivant. Moyenne nulle. C'est un **réservoir** (rôle de \(\varepsilon'\)).
- \(\varphi = 90°\) : \(\mathbf E\) et \(\mathbf j\) sont toujours de même signe. Tout ce qui est donné est gardé : **absorption** maximale.

[[sim:sdwork]]

**Le piège de convention.** Avec \(e^{+j\omega t}\) (convention des électroniciens), on écrit \(\varepsilon = \varepsilon' - j\varepsilon''\) et c'est alors le \(\varepsilon''\) **positif** devant un signe moins qui signifie absorption. Le signe de la partie imaginaire n'a de sens qu'avec sa convention. Dans ce cours : \(e^{-i\omega t}\), \(+i\varepsilon''\), \(\varepsilon'' > 0\) absorbe.

:::box
**À retenir**
- \(\mathcal P_\text{abs} = \langle\partial_t\mathbf P\cdot\mathbf E\rangle = \frac{\omega\varepsilon_0}{2}\varepsilon''|\mathbf E|^2\).
- \(\varepsilon''\) = \(|\chi|\sin(\text{retard})\). En phase ou en opposition : stockage sans perte. En quadrature : absorption.
- Le signe de \(\varepsilon''\) dépend de la convention temporelle.
:::

## 6. La causalité impose Kramers-Kronig

:::box
**Où on va**
La fiche dit « absorbant ⇔ dispersif ». On voit pourquoi c'est une conséquence d'un fait banal : la matière ne peut pas répondre **avant** d'être excitée. Et on en tire deux résultats que l'on peut calculer.
:::

[AJOUT] La réponse s'écrit \(\mathbf P(t) = \varepsilon_0\int_0^{\infty} G(s)\,\mathbf E(t - s)\,ds\) : seuls les champs **passés** (\(s > 0\)) comptent. Alors \(\chi(\omega) = \int_0^\infty G(s)e^{i\omega s}ds\). Cette intégrale converge encore si l'on donne à \(\omega\) une partie imaginaire positive (le facteur \(e^{-\mathrm{Im}\,\omega\cdot s}\) décroît). Une fonction qui reste bien définie et dérivable dans tout le demi-plan supérieur a ses parties réelle et imaginaire liées : ce sont les relations de Kramers-Kronig,
\[ \chi'(\omega) = \frac{2}{\pi}\,\mathrm{v.p.}\!\int_0^\infty \frac{\omega'\chi''(\omega')}{\omega'^2 - \omega^2}\,d\omega'. \]

**Pourquoi « absorption sans dispersion » est impossible.** Un \(\chi''\) non nul quelque part rend l'intégrale non nulle, donc \(\chi'\) varie avec \(\omega\). Inversement, \(\chi'\) ne peut varier que s'il y a de l'absorption quelque part.

**Résultat 1 : la permittivité statique compte les absorptions.** À \(\omega = 0\) :
\[ \varepsilon_s - 1 = \chi'(0) = \frac{2}{\pi}\int_0^\infty \frac{\chi''(\omega')}{\omega'}\,d\omega'. \]
Chaque pic d'absorption, où qu'il soit, **ajoute** à \(\varepsilon_s\), d'autant plus qu'il est à basse fréquence. L'eau a \(\varepsilon_s \approx 80\) parce qu'elle absorbe fortement dans les micro-ondes (orientation). Vérification avec Debye (§ 7) : \(\chi''/\omega = (\varepsilon_s - 1)\tau/(1 + \omega^2\tau^2)\), dont l'intégrale vaut \((\varepsilon_s - 1)\pi/2\) ; fois \(2/\pi\) : \(\varepsilon_s - 1\). ✓

**Résultat 2 : au-dessus de toutes les absorptions, \(n < 1\).** Pour \(\omega\) plus grand que toutes les résonances, \(\chi' \approx -\frac{2}{\pi\omega^2}\int\omega'\chi''\,d\omega' < 0\). Aux rayons X, l'indice de tout matériau est donc **légèrement inférieur à 1** (écart de l'ordre de \(10^{-6}\)). Conséquence pratique : en incidence rasante, les rayons X subissent une réflexion totale **externe** sur un solide, ce qui sert à fabriquer des miroirs à rayons X.

[[sim:skk]]

:::box
**À retenir**
- Causalité ⇒ \(\chi(\omega)\) régulière dans le demi-plan supérieur ⇒ Kramers-Kronig.
- \(\varepsilon_s - 1 = \frac{2}{\pi}\int\chi''(\omega)/\omega\,d\omega\) : chaque absorption augmente la permittivité statique.
- Au-dessus de toutes les résonances, \(\varepsilon' < 1\) : \(n < 1\) aux rayons X.
:::

## 7. Debye : l'eau, le four à micro-ondes et la glace

:::box
**Où on va**
Le modèle de Debye de la fiche décrit des dipôles qui tournent dans un liquide. On voit d'où vient la forme \(1/(1 - i\omega\tau)\), où est le pic, et pourquoi un four à micro-ondes chauffe l'eau mais pas la glace.
:::

[AJOUT] Une molécule d'eau est un dipôle permanent. Le champ tend à l'aligner, l'agitation thermique et la viscosité freinent. Il n'y a pas de rebond (pas d'inertie notable) : si on coupe le champ, l'orientation moyenne se défait en \(e^{-t/\tau}\). L'équation de la fiche, \(d\mathbf P/dt = -\mathbf P/\tau + A\mathbf E\), donne en régime forcé \(\mathbf P(1 - i\omega\tau) = A\tau\mathbf E\), d'où
\[ \varepsilon_r = 1 + \frac{\varepsilon_s - 1}{1 - i\omega\tau}, \qquad \varepsilon'' = (\varepsilon_s - 1)\frac{\omega\tau}{1 + \omega^2\tau^2}. \]
\(\varepsilon''\) est maximal à \(\omega\tau = 1\) et vaut alors \((\varepsilon_s - 1)/2\) ; \(\varepsilon'\) y est à mi-chemin entre \(\varepsilon_s\) et 1.

**L'eau.** Avec \(\varepsilon_s \approx 80\) et \(\tau \approx 9\) ps (eau à température ambiante, modèle simple), le pic est à \(f = 1/(2\pi\tau) \approx 17{,}7\) GHz. Le four fonctionne à 2,45 GHz, **bien en dessous** du pic : \(\omega\tau \approx 0{,}14\), \(\varepsilon'' \approx 10{,}7\), \(\varepsilon' \approx 78{,}5\).

Pourquoi pas au pic ? Parce qu'au pic l'eau absorbe tellement que tout se passe en surface. L'intensité est divisée par \(e\) sur \(\lambda_0/(4\pi\kappa)\) (§ 8) :
- à 2,45 GHz : \(\kappa \approx 0{,}60\), soit **1,6 cm** : le plat chauffe dans son épaisseur ;
- à 17,7 GHz : \(\kappa \approx 2{,}8\), soit **0,5 mm** : la surface brûle, le cœur reste froid.
(2,45 GHz est aussi une bande de fréquences réservée à ces usages.)

**La glace.** Dans la glace, les molécules sont tenues par le réseau : la relaxation est beaucoup plus lente, \(\tau\) de l'ordre de \(10^{-5}\) s. À 2,45 GHz, \(\omega\tau \sim 3\cdot10^5\) : on est très au-dessus du pic, \(\varepsilon'' \approx (\varepsilon_s - 1)/(\omega\tau)\) est de l'ordre de \(10^{-3}\) ou moins. La glace absorbe des milliers de fois moins que l'eau liquide. C'est pour cela que la décongélation se fait par impulsions : les zones qui fondent absorbent, puis la chaleur diffuse.

[[sim:debye]]

:::box
**À retenir**
- Debye = relaxation sans inertie : \(\varepsilon''\) maximal à \(\omega\tau = 1\), valeur \((\varepsilon_s - 1)/2\).
- Four à 2,45 GHz, sous le pic de l'eau (17,7 GHz) : on échange un peu d'absorption contre une pénétration de l'ordre du cm.
- Glace : \(\tau\) énorme, presque aucune absorption à 2,45 GHz.
:::

## 8. L'indice complexe : ce que l'on voit vraiment

:::box
**Où on va**
\(\varepsilon\) est ce que calcule la physique ; ce que l'on mesure, c'est une vitesse, une absorption, une réflexion. On fait la traduction, et on voit ce qui se passe quand \(\varepsilon' < 0\).
:::

[AJOUT] Dans un milieu non magnétique, l'onde \(e^{i(kz - \omega t)}\) vérifie \(k^2 = \varepsilon_r\,\omega^2/c^2\). On pose \(k = \tilde n\,\omega/c\) avec l'**indice complexe** \(\tilde n = n + i\kappa\), \(\tilde n^2 = \varepsilon_r\) :
\[ e^{i(kz - \omega t)} = e^{-\kappa\omega z/c}\;e^{i(n\omega z/c - \omega t)}. \]
- \(n\) : la longueur d'onde devient \(\lambda_0/n\), la vitesse de phase \(c/n\).
- \(\kappa\) : l'amplitude décroît en \(e^{-\kappa\omega z/c}\), l'intensité en \(e^{-z/\ell}\) avec \(\ell = \lambda_0/(4\pi\kappa)\).

On en tire \(\varepsilon' = n^2 - \kappa^2\) et \(\varepsilon'' = 2n\kappa\). En incidence normale depuis le vide, la fraction de puissance réfléchie est
\[ R = \left|\frac{\tilde n - 1}{\tilde n + 1}\right|^2. \]
Verre (\(\tilde n = 1{,}5\)) : \(R = 0{,}04\), 4 % par face.

**Ce qui se passe si \(\varepsilon' < 0\) et \(\varepsilon'' \approx 0\).** Alors \(\tilde n^2\) est un réel négatif, \(\tilde n = i\sqrt{|\varepsilon'|}\) : \(n = 0\), \(\kappa = \sqrt{|\varepsilon'|}\). L'onde ne fait **aucune** oscillation dans le milieu : son champ s'éteint sur place (onde **évanescente**). Et \(|\tilde n - 1| = |\tilde n + 1|\) puisque \(\tilde n\) est imaginaire pur : \(R = 1\). Toute l'énergie est réfléchie, ce qui est cohérent : le milieu ne l'absorbe pas (\(\varepsilon'' = 0\)) et elle ne peut pas y voyager. **C'est le miroir métallique, et c'est la bande reststrahlen.**

[[sim:sdindex]]

:::box
**À retenir**
- \(\tilde n^2 = \varepsilon_r\), \(\tilde n = n + i\kappa\). \(n\) fixe la longueur d'onde, \(\kappa\) l'absorption (\(\ell = \lambda_0/4\pi\kappa\) pour l'intensité).
- \(R = |(\tilde n - 1)/(\tilde n + 1)|^2\) en incidence normale.
- \(\varepsilon' < 0\) sans pertes : onde évanescente et réflexion totale, sans absorption.
:::

## 9. Les métaux : un oscillateur sans ressort

:::box
**Où on va**
Drude dit « réfléchissant sous \(\omega_p\), transparent au-dessus ». On voit pourquoi avec le § 8, on calcule où est \(\omega_p\) pour l'aluminium et pour l'ionosphère, et on retrouve l'**effet de peau**, qui explique les pertes des lignes du doc précédent.
:::

[AJOUT] Drude est l'oscillateur du § 4 avec \(\omega_0 = 0\) : \(\varepsilon_r = 1 - \omega_p^2/(\omega^2 + i\Gamma\omega)\). Si \(\Gamma \ll \omega\) :
- \(\omega < \omega_p\) : \(\varepsilon' \approx 1 - \omega_p^2/\omega^2 < 0\). D'après le § 8 : onde évanescente, \(R \approx 1\). **Miroir.**
- \(\omega > \omega_p\) : \(\varepsilon' > 0\), l'onde se propage. **Transparent.**

**L'aluminium.** \(\hbar\omega_p = 15{,}8\) eV, soit \(\lambda_p = hc/(15{,}8\ \text{eV}) = 1239{,}8/15{,}8 \approx 78\) nm : ultraviolet lointain. Tout le visible (1,6 à 3,3 eV) est sous \(\omega_p\) : l'aluminium réfléchit tout le visible. Avec \(\tau = 8\) fs, Drude donne à 2 eV \(\varepsilon \approx -61 + 2{,}6i\) et \(R \approx 99\) %. La mesure donne plutôt 90 % environ, à cause d'une transition interbande vers 1,5 eV : même pour l'aluminium, Drude n'est pas tout. À 20 eV, Drude donne \(\varepsilon \approx 0{,}38\) et \(R \approx 6\) % : l'aluminium est devenu transparent.

**L'ionosphère, un « métal » très dilué.** Électrons libres avec \(N \sim 10^{12}\) m⁻³ : \(f_p = \frac{1}{2\pi}\sqrt{Ne^2/(m\varepsilon_0)} \approx 9\) MHz. En incidence verticale, les ondes courtes radio (quelques MHz) sont **réfléchies** (d'où la radio à grande distance par rebonds), les ondes GPS (1,6 GHz) **traversent**. Même formule, \(N\) \(10^{17}\) fois plus petit que dans un métal.

**L'effet de peau.** À basse fréquence (\(\omega \ll \Gamma\)) : \(\varepsilon \approx i\omega_p^2/(\Gamma\omega) = i\sigma_0/(\varepsilon_0\omega)\), avec la conductivité \(\sigma_0 = \varepsilon_0\omega_p^2/\Gamma = Ne^2\tau/m\) (loi d'Ohm de Drude). Le terme imaginaire domine, \(\tilde n \approx (1 + i)\sqrt{\sigma_0/(2\varepsilon_0\omega)}\), et l'amplitude décroît sur
\[ \delta = \frac{c}{\kappa\,\omega} = \sqrt{\frac{2}{\mu_0\sigma_0\omega}}. \]
Cuivre (\(\sigma_0 = 5{,}96\cdot10^7\) S/m) : 9,2 mm à 50 Hz, 65 µm à 1 MHz, 2,1 µm à 1 GHz. Le courant n'utilise que cette peau : la résistance d'un conducteur à haute fréquence croît comme \(1/\delta \propto \sqrt f\). C'est la résistance linéique \(R\) qui augmente avec la fréquence dans les lignes (doc profond 1, § 8).

[[sim:drude]]

:::box
**À retenir**
- Drude = oscillateur sans rappel. Sous \(\omega_p\) : \(\varepsilon' < 0\), évanescent, miroir. Au-dessus : transparent.
- Al : \(\lambda_p \approx 78\) nm (UV). Ionosphère : \(f_p \approx 9\) MHz. Même physique, \(N\) différent.
- Basse fréquence : \(\varepsilon \approx i\sigma_0/(\varepsilon_0\omega)\), épaisseur de peau \(\delta = \sqrt{2/(\mu_0\sigma_0\omega)}\).
:::

## 10. Les cristaux ioniques : la même résonance, portée par les ions

:::box
**Où on va**
La formule de Lorentz de la fiche paraît nouvelle ; c'est l'oscillateur du § 4 avec des ions. On en tire une relation exacte entre quatre nombres mesurables, et on comprend un piège de la physique du rayonnement.
:::

[AJOUT] Dans le mode optique, les ions + et − vibrent en opposition : chaque maille devient un dipôle oscillant, à la pulsation \(\omega_T\) dans l'infrarouge (les ions sont des milliers de fois plus lourds que les électrons). La formule de la fiche,
\[ \varepsilon(\omega) = \varepsilon_\infty\Big[1 + \frac{\omega_L^2 - \omega_T^2}{\omega_T^2 - \omega^2 - i\Gamma\omega}\Big], \]
est l'oscillateur du § 4 avec \(\omega_0 = \omega_T\), multiplié par le fond \(\varepsilon_\infty\) des électrons (qui répondent encore en phase à ces fréquences).

**Relation de Lyddane-Sachs-Teller.** En \(\omega = 0\) : \(\varepsilon_s = \varepsilon_\infty\big[1 + (\omega_L^2 - \omega_T^2)/\omega_T^2\big] = \varepsilon_\infty\,\omega_L^2/\omega_T^2\). Donc
\[ \frac{\varepsilon_s}{\varepsilon_\infty} = \frac{\omega_L^2}{\omega_T^2}. \]
Une mesure électrique (statique), une mesure optique (\(\varepsilon_\infty = n^2\) dans le visible) et une mesure infrarouge sont reliées.

**La bande reststrahlen.** Sans pertes, \(\varepsilon = \varepsilon_\infty(\omega_L^2 - \omega^2)/(\omega_T^2 - \omega^2)\) est négatif exactement entre \(\omega_T\) et \(\omega_L\) : \(R \approx 1\) (§ 8). En « restes de rayons » : après plusieurs réflexions sur ce cristal, il ne reste que cette bande.

**Le piège du rayonnement.** Loi de Kirchhoff : pour un corps opaque, émissivité = absorptivité = \(1 - R\). Dans la bande reststrahlen, \(R \approx 1\) : le cristal y **émet très peu**, alors que c'est « là où il résonne ». Un revêtement de refroidissement radiatif doit émettre dans la fenêtre 8–13 µm : il faut y avoir de l'**absorption sans forte réflexion**, ce qui ne se réduit pas à « mettre une résonance dans la fenêtre » (problème 8).

[[sim:lorentz]]

:::box
**À retenir**
- Lorentz = oscillateur porté par les ions, \(\omega_0 = \omega_T\), fond \(\varepsilon_\infty\).
- LST : \(\varepsilon_s/\varepsilon_\infty = \omega_L^2/\omega_T^2\).
- Entre \(\omega_T\) et \(\omega_L\) : \(R \approx 1\), donc émissivité faible (Kirchhoff).
:::

## 11. Problèmes profonds

*Cherche chaque problème sans regarder, au moins 15 min, avant d'ouvrir le corrigé. Chacun mélange plusieurs idées du doc.*

### Problème 1. Le capteur d'humidité qui ment

Un condensateur plan (armatures distantes de \(e\)) sert à mesurer la permittivité d'un échantillon. L'échantillon a \(\varepsilon_r = 80\) et une épaisseur \(0{,}9\,e\).
1. On le pose à plat entre les armatures (couche parallèle aux armatures, 10 % d'air au-dessus). Calcule \(C/C_0\).
2. On le place debout, couvrant 90 % de la surface des armatures sur toute la hauteur \(e\). Calcule \(C/C_0\).
3. Explique la différence avec le § 2, et dis ce qu'il faut faire pour mesurer correctement.

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Couches en série (champ perpendiculaire aux couches, \(D\) continu) : \(e_\text{eff} = 0{,}1e + 0{,}9e/80\), donc \(C/C_0 = 1/(0{,}1 + 0{,}01125) \approx 9{,}0\). On croirait que \(\varepsilon_r \approx 9\).
2. En parallèle (champ parallèle à l'interface, \(E\) continu) : \(C/C_0 = 0{,}1 \times 1 + 0{,}9 \times 80 = 72{,}1\).
3. Cas 1 : la couche d'eau est une « plaque perpendiculaire », son champ est divisé par 80 ; presque toute la tension tombe dans la mince couche d'air, qui domine. Cas 2 : « plaque parallèle », \(E\) est le même partout et chaque partie compte selon sa surface. Pour mesurer \(\varepsilon_r\), il faut supprimer toute lame d'air en série : échantillon qui remplit l'espace, électrodes collées ou déposées dessus.
:::

### Problème 2. Goutte ou lame : qui se polarise le plus ?

Champ appliqué \(E_0\). On compare une goutte sphérique d'eau (\(\varepsilon_r = 80\)) et une lame d'eau perpendiculaire au champ.
1. Calcule \(E\) dedans et \(P/(\varepsilon_0E_0)\) pour chacune.
2. Laquelle a le plus grand \(P\) ? Pourquoi, alors que son champ intérieur est plus grand aussi ?
3. Pour \(\varepsilon_r \to \infty\), que deviennent \(E\) et \(P\) dans la sphère ? Interprète.

:::corrige Corrigé (à ouvrir après avoir cherché)
1. Sphère : \(E = 3E_0/82 \approx 0{,}0366\,E_0\), \(P = \varepsilon_0 \cdot 79 \cdot E = 3 \cdot 79/82\,\varepsilon_0E_0 \approx 2{,}89\,\varepsilon_0E_0\). Lame : \(E = E_0/80\), \(P = 79/80\,\varepsilon_0E_0 \approx 0{,}99\,\varepsilon_0E_0\).
2. La sphère, près de 3 fois plus. \(P = \varepsilon_0(\varepsilon_r - 1)E\) avec le même \(\varepsilon_r\) : plus de champ dedans donne plus de polarisation. La sphère écrante moins (\(N = 1/3\) au lieu de 1).
3. \(E \to 0\), \(P \to 3\varepsilon_0E_0\) : la sphère se comporte comme un conducteur, les charges de surface annulent le champ dedans. Le champ dépolarisant \(-P/(3\varepsilon_0) = -E_0\) compense exactement le champ appliqué.
:::

### Problème 3. Le prisme

Un verre a une seule résonance électronique à \(\lambda_0 = 100\) nm (UV), avec \(\Gamma\) négligeable dans le visible, et \(n = 1{,}500\) à 589 nm.
1. Montre que \(\varepsilon_r(\lambda) = 1 + A/(1 - \lambda_0^2/\lambda^2)\) avec \(A = \omega_p^2/\omega_0^2\). Trouve \(A\).
2. Calcule \(n\) à 400 nm et à 700 nm. Quelle couleur le prisme dévie-t-il le plus ?
3. Que prédit ce modèle pour \(n\) en dessous de 100 nm, juste au-dessus de la résonance en fréquence ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\omega/\omega_0 = \lambda_0/\lambda\), donc \(\omega_0^2 - \omega^2 = \omega_0^2(1 - \lambda_0^2/\lambda^2)\). À 589 nm : \(\varepsilon = 2{,}25\), \((100/589)^2 = 0{,}0288\), \(A = 1{,}25 \times 0{,}9712 \approx 1{,}214\).
2. 400 nm : \(\varepsilon = 1 + 1{,}214/0{,}9375 \approx 2{,}295\), \(n \approx 1{,}515\). 700 nm : \(\varepsilon = 1 + 1{,}214/0{,}9796 \approx 2{,}239\), \(n \approx 1{,}496\). Le **bleu** est plus dévié : on est sous la résonance, où \(\varepsilon'\) croît avec \(\omega\) (dispersion normale).
3. Juste au-dessus de \(\omega_0\) (\(\lambda\) un peu sous 100 nm) : \(\varepsilon' < 0\) jusqu'à \(\omega = \omega_0\sqrt{1 + A}\), c'est-à-dire \(\lambda = 100/\sqrt{2{,}214} \approx 67\) nm : le verre réfléchit au lieu de transmettre. En pratique, \(\Gamma\) et les autres résonances rendent le verre surtout **absorbant** dans l'UV : il est opaque.
:::

### Problème 4. Combien chauffe le four ?

Eau à 2,45 GHz, \(\varepsilon'' = 10{,}7\). Champ électrique **dans l'eau** d'amplitude 1 kV/m, uniforme dans 250 g d'eau (\(c = 4180\) J/(kg·K)).
1. Puissance absorbée par m³, puis dans les 250 g.
2. Vitesse d'échauffement.
3. Pourquoi l'hypothèse « champ uniforme dans l'eau » est-elle fausse pour un verre d'eau de 7 cm de diamètre ? Deux raisons.

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\mathcal P = \frac12\,\omega\varepsilon_0\varepsilon''|E|^2 = 0{,}5 \times 1{,}54\cdot10^{10} \times 8{,}85\cdot10^{-12} \times 10{,}7 \times 10^6 \approx 7{,}3\cdot10^5\) W/m³. Volume \(2{,}5\cdot10^{-4}\) m³ : \(\approx 183\) W.
2. \(183/(0{,}25 \times 4180) \approx 0{,}18\) K/s, soit environ 10 K par minute.
3. (a) L'intensité décroît sur \(\ell \approx 1{,}6\) cm (§ 7) : sur 3,5 cm de rayon, le cœur reçoit nettement moins. (b) Le champ dans l'eau n'est pas le champ du four : avec \(\varepsilon' \approx 78\), l'eau écrante (§ 2) et réfléchit une grande part de l'onde (\(R \approx 64\) % en incidence normale avec le modèle simple). La puissance réelle dépend de la forme du récipient.
:::

### Problème 5. Pourquoi 2,45 GHz et pas 17,7 GHz

Avec le modèle de Debye (\(\varepsilon_s = 80\), \(\tau = 9\) ps) on trouve \(\varepsilon \approx 78{,}5 + 10{,}7i\) à 2,45 GHz et \(\varepsilon \approx 40{,}5 + 39{,}5i\) à 17,7 GHz.
1. Vérifie que 17,7 GHz est le pic de \(\varepsilon''\), et la valeur \(\varepsilon'' = 39{,}5\).
2. Calcule \(\kappa\) aux deux fréquences (\(\varepsilon' = n^2 - \kappa^2\), \(\varepsilon'' = 2n\kappa\)) et la longueur d'atténuation de l'intensité.
3. Conclus sur le choix de la fréquence.

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(1/(2\pi \times 9\cdot10^{-12}) \approx 17{,}7\) GHz, \(\omega\tau = 1\), \(\varepsilon'' = 79/2 = 39{,}5\), \(\varepsilon' = 1 + 79/2 = 40{,}5\). ✓
2. \(\kappa = \sqrt{(|\varepsilon| - \varepsilon')/2}\). À 2,45 GHz : \(|\varepsilon| \approx 79{,}2\), \(\kappa \approx 0{,}60\) ; \(\lambda_0 = 12{,}2\) cm, \(\ell = \lambda_0/(4\pi\kappa) \approx 1{,}6\) cm. À 17,7 GHz : \(|\varepsilon| \approx 56{,}6\), \(\kappa \approx 2{,}84\) ; \(\lambda_0 = 1{,}69\) cm, \(\ell \approx 0{,}5\) mm.
3. Au pic, toute l'énergie part dans le premier demi-millimètre : chauffage de surface. À 2,45 GHz, absorption moins forte mais pénétration centimétrique, adaptée à un plat. Absorber le plus possible par molécule n'est pas le but : on veut que l'énergie aille **dans le volume**.
:::

### Problème 6. Kramers-Kronig fait des comptes

1. Avec Debye, calcule \(\frac{2}{\pi}\int_0^\infty \varepsilon''(\omega)/\omega\,d\omega\) et compare à \(\varepsilon_s - 1\).
2. Un matériau transparent dans tout le visible a \(n = 1{,}5\). Kramers-Kronig dit-il quelque chose sur ce qui se passe ailleurs dans le spectre ?
3. Un vendeur annonce un matériau « avec \(\varepsilon'' = 0\) à toutes les fréquences et \(\varepsilon' = 4\) partout ». Que réponds-tu ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\int_0^\infty (\varepsilon_s - 1)\tau/(1 + \omega^2\tau^2)\,d\omega = (\varepsilon_s - 1)\,[\arctan(\omega\tau)]_0^\infty = (\varepsilon_s - 1)\pi/2\). Fois \(2/\pi\) : \(\varepsilon_s - 1\). ✓
2. Oui : \(\varepsilon'(\omega) - 1 = 1{,}25 \ne 0\) impose \(\chi'' \ne 0\) **quelque part** (UV ou IR). Un matériau ne peut pas avoir \(n \ne 1\) sans absorber à une autre fréquence.
3. Impossible : si \(\chi'' = 0\) partout, Kramers-Kronig donne \(\chi' = 0\) partout, donc \(\varepsilon' = 1\). Un \(\varepsilon' = 4\) sans aucune absorption violerait la causalité. (Et \(\varepsilon' \to 1\) aux très hautes fréquences de toute façon.)
:::

### Problème 7. Le papier aluminium

\(\sigma_\text{Al} = 3{,}77\cdot10^7\) S/m. Une feuille fait 15 µm.
1. Calcule l'épaisseur de peau à 2,45 GHz. Combien d'épaisseurs de peau dans la feuille ? Que fait la feuille dans un four à micro-ondes ?
2. Justifie l'utilisation de la formule de l'effet de peau (\(\tau = 8\) fs).
3. À partir de quelle longueur d'onde la feuille deviendrait-elle transparente selon Drude ? Pourquoi ne voit-on jamais cela ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\delta = \sqrt{2/(\mu_0\sigma\omega)} = \sqrt{2/(4\pi\cdot10^{-7} \times 3{,}77\cdot10^7 \times 1{,}54\cdot10^{10})} \approx 1{,}66\) µm. \(15/1{,}66 \approx 9\) épaisseurs : le champ est atténué d'un facteur \(e^9 \approx 8000\) en amplitude. La feuille est un **miroir** pour les micro-ondes (elle protège ce qu'elle couvre).
2. L'effet de peau suppose \(\omega \ll \Gamma = 1/\tau = 1{,}25\cdot10^{14}\) s⁻¹. Ici \(\omega = 1{,}5\cdot10^{10}\) s⁻¹ : 8000 fois plus petit. ✓
3. Sous \(\lambda_p \approx 78\) nm (UV lointain). Ce rayonnement est absorbé par l'air en quelques centimètres (« UV du vide ») : il faut un vide pour l'observer.
:::

### Problème 8. Le revêtement qui devait refroidir

Un cristal ionique fictif a \(\varepsilon_\infty = 2{,}34\), \(\varepsilon_s = 5{,}9\), et sa résonance transverse à \(\lambda_T = 61\) µm.
1. Trouve \(\lambda_L\) et la bande où \(R \approx 1\) (sans pertes).
2. Un étudiant propose : « Pour qu'un toit refroidisse en rayonnant dans 8–13 µm, je prends un cristal dont la bande reststrahlen est dans 8–13 µm, car c'est là qu'il interagit le plus avec le rayonnement. » Qu'en penses-tu ?
3. Où un matériau absorbe-t-il fortement **sans** trop réfléchir, près d'une résonance ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. LST : \(\omega_L/\omega_T = \sqrt{5{,}9/2{,}34} \approx 1{,}59\), donc \(\lambda_L = 61/1{,}59 \approx 38{,}4\) µm. Bande réfléchissante : de 38 à 61 µm.
2. Faux. Dans la bande, \(R \approx 1\) ; par Kirchhoff (corps opaque) l'émissivité \(1 - R\) y est **faible**. Le cristal massif y est un mauvais émetteur. « Interagir » ne veut pas dire « absorber » : là, il renvoie.
3. Sur les flancs de la bande et au voisinage de \(\omega_T\) avec des pertes, là où \(\varepsilon''\) est grand mais \(|\varepsilon|\) pas trop éloigné de 1 ; ou en utilisant le matériau en petites particules ou en couche mince sur un support, pour ne pas être en situation de « miroir massif ». C'est pourquoi les revêtements réels sont des structures (particules dans un polymère, multicouches), pas des cristaux massifs.
:::

## 12. Derniers retranchements

*Chaque question demande un raisonnement, pas un souvenir. Écris ta justification avant de cliquer.*

:::qcm Ondes dans la matière : questions profondes
1. On place une même céramique (\(\varepsilon_r = 100\)) dans un champ \(E_0\), une fois en plaque perpendiculaire, une fois en aiguille parallèle. Le champ dedans vaut…
a) \(E_0/100\) dans les deux cas
b) \(E_0/100\) pour la plaque, \(E_0\) pour l'aiguille
c) \(E_0\) dans les deux cas
d) \(E_0/100\) pour l'aiguille, \(E_0\) pour la plaque
= b · Le champ dépolarisant vient des charges là où \(\mathbf P\) sort : grandes faces pour la plaque (\(N = 1\)), bouts lointains pour l'aiguille (\(N = 0\)).
2. Un isolant à polarisation **uniforme** a des charges liées…
a) seulement en volume
b) seulement en surface, là où \(\mathbf P\cdot\mathbf n \ne 0\)
c) nulle part
d) en surface et en volume
= b · \(\mathrm{div}\,\mathbf P = 0\) en volume ; \(\sigma = \mathbf P\cdot\mathbf n\) sur les faces que \(\mathbf P\) traverse.
3. Condensateur chargé puis **débranché** ; on y glisse un isolant qui remplit l'espace. Qu'est-ce qui reste constant ?
a) la tension
b) le champ \(E\)
c) le champ \(D\)
d) l'énergie stockée
= c · La charge libre est fixée, et \(\mathrm{div}\,\mathbf D = \rho_\text{libre}\). \(E\), \(V\) et l'énergie sont divisés par \(\varepsilon_r\).
4. Dans le modèle de l'électron lié, pour \(\omega \gg \omega_0\), la polarisation est…
a) en phase avec \(E\), \(\varepsilon' > 1\)
b) en quadrature, absorption maximale
c) en opposition avec \(E\), \(\varepsilon' < 1\)
d) nulle
= c · L'inertie domine : l'électron bouge à l'opposé de la force, donc \(\mathbf P = -Ne\mathbf x\) est opposé à \(\mathbf E\).
5. Avec la convention \(e^{-i\omega t}\), un matériau passif (qui ne fournit pas d'énergie) a toujours…
a) \(\varepsilon' > 1\)
b) \(\varepsilon'' \ge 0\)
c) \(\varepsilon'' \le 0\)
d) \(\varepsilon' > 0\)
= b · \(\mathcal P_\text{abs} = \frac{\omega\varepsilon_0}{2}\varepsilon''|E|^2 \ge 0\). \(\varepsilon'\) peut être < 1 ou négatif (métaux).
6. La polarisation suit le champ avec un retard nul. La puissance moyenne absorbée est…
a) maximale
b) nulle : la matière rend à chaque demi-période ce qu'elle a pris
c) négative
d) proportionnelle à \(\varepsilon'\)
= b · \(\varepsilon'' = |\chi|\sin(\text{retard}) = 0\).
7. Un matériau a \(\varepsilon_s = 10\) mais \(\varepsilon \approx 2\) dans le visible. Kramers-Kronig impose…
a) rien
b) une ou plusieurs absorptions entre le statique et le visible
c) une absorption dans le visible
d) que le matériau soit un métal
= b · \(\varepsilon_s - 1 = \frac{2}{\pi}\int\chi''/\omega\,d\omega\) : la chute de \(\varepsilon'\) de 10 à 2 ne peut se faire qu'en traversant des zones absorbantes.
8. Aux rayons X, l'indice d'un solide est…
a) très grand
b) légèrement inférieur à 1
c) exactement 1
d) imaginaire pur
= b · Au-dessus de toutes les résonances, \(\chi' \approx -\omega_{p}^2/\omega^2 < 0\) (petit). D'où la réflexion totale externe en incidence rasante.
9. L'eau a son pic de Debye vers 17,7 GHz. Un four à 17,7 GHz chaufferait un plat…
a) plus uniformément
b) surtout en surface (pénétration ≈ 0,5 mm)
c) pas du tout
d) exactement comme à 2,45 GHz
= b · Absorption maximale ⇒ l'énergie est déposée dans une couche très mince.
10. Pourquoi la glace chauffe-t-elle si mal au micro-ondes ?
a) elle réfléchit tout
b) son temps de relaxation est énorme : à 2,45 GHz on est très au-dessus de son pic, \(\varepsilon''\) minuscule
c) elle n'a pas de dipôles
d) sa conductivité est trop grande
= b · Les dipôles existent mais sont tenus par le réseau (\(\tau \sim 10^{-5}\) s).
11. Un milieu a \(\varepsilon = -9\) (réel). Une onde qui y entre…
a) se propage avec \(n = 3\)
b) est évanescente, \(\kappa = 3\), et \(R = 1\)
c) est absorbée, l'énergie chauffe le milieu
d) se propage avec \(n = -3\)
= b · \(\tilde n = 3i\). Sans \(\varepsilon''\), rien n'est absorbé : tout est réfléchi.
12. Le cuivre (\(\hbar\omega_p \approx 10\) eV selon Drude) est coloré alors que Drude prédit un miroir neutre dans tout le visible. La raison :
a) \(\Gamma\) trop grand
b) des transitions inter-bandes (bandes \(d\)) absorbent dans le bleu-vert
c) le cuivre est transparent dans le visible
d) Kramers-Kronig ne s'applique pas aux métaux
= b · C'est la limite de Drude citée par tes slides.
13. On divise la conductivité d'un conducteur par 4. Son épaisseur de peau à une fréquence donnée…
a) est divisée par 2
b) double
c) est multipliée par 4
d) ne change pas
= b · \(\delta = \sqrt{2/(\mu_0\sigma\omega)} \propto 1/\sqrt\sigma\).
14. Un cristal a \(\varepsilon_s = 9\) et \(\varepsilon_\infty = 4\). Le rapport \(\omega_L/\omega_T\) vaut…
a) 2,25
b) 1,5
c) 0,67
d) 5
= b · LST : \((\omega_L/\omega_T)^2 = 9/4\).
15. Dans sa bande reststrahlen, un cristal massif est…
a) un très bon émetteur thermique, car il résonne
b) un mauvais émetteur : \(R \approx 1\), donc émissivité \(1 - R\) faible
c) transparent
d) un absorbant parfait
= b · Kirchhoff : émissivité = absorptivité = \(1 - R\) pour un corps opaque.
:::
