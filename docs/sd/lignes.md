# Lignes de transmission & adaptation d'impédance
*Fiche QCM — Smart Devices (C. Feuillet-Palma, slides du 05/10/2026, 39 slides ; les mêmes diapos sont reprises aux pages 43 à 56 du cours de supraconductivité 2025, pour les résonateurs coplanaires)*

:::box
**Mode d'emploi (1 h).** **1.** Lis la fiche, 35 min. **2.** Fais le QCM en bas de page *sans* regarder la fiche, 15 min. **3.** Corrige, puis recopie chaque erreur dans ton carnet d'erreurs, avec la bonne réponse et la raison en une ligne. Tu refais ces questions-là mercredi.
**Légende.** [SLIDES] écrit sur les transparents. [EXPLICATION] un point des slides que je développe. [AJOUT] hors slides : utile si le QCM va un cran plus loin, mais priorité basse.
:::

## 0. Ce que la prof dit qu'il faut savoir [SLIDES]

La dernière slide liste exactement quatre points :
1. connaître les **équations des télégraphistes** dans le régime ARQS ;
2. trouver l'équation de propagation de l'onde de tension, la **vitesse de phase** et l'**impédance caractéristique** ;
3. connaître la définition du **facteur de réflexion en amplitude** et de l'**impédance ramenée** ;
4. définir l'**adaptation d'impédance**.

Toute la fiche est construite autour de ces quatre points.

## 1. Quand a-t-on besoin d'une « ligne » ?

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Premier chapitre : avant de mettre des équations, il faut savoir **quand** un simple fil ne suffit plus. On compare la longueur d'onde du signal aux tailles du circuit. C'est ce critère qui dit si on a le droit d'utiliser les lois des circuits ordinaires (ARQS) ou s'il faut traiter le câble comme une **ligne** où le signal se propage.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- On compare \(\lambda\) à la longueur \(\ell\) et à la taille transverse \(\delta\).
- \(\ell\ll\lambda\) : ARQS. \(\delta\ll\lambda\) et \(\ell\gg\lambda\) : ligne de transmission. \(\delta\sim\lambda\) : guide d'onde.
:::

On compare trois longueurs [SLIDES] :
- \(\lambda = c/\nu\), la **longueur d'onde** du signal (\(\nu\) : fréquence) ;
- \(\delta\), la **dimension transverse** du câble (écart entre les deux conducteurs, diamètre) ;
- \(\ell\), la **longueur** du câble.

| Situation | Régime | Exemples (slides 2 à 4) |
|---|---|---|
| \(\ell \ll \lambda\) | quasi-statique (ARQS) | réseau électrique à 50 Hz |
| \(\delta \ll \lambda\) et \(\ell \gg \lambda\) | ligne de transmission | 10–100 MHz (téléphone, Ethernet) ; 10 MHz–10 GHz (circuits électroniques ; photos de câbles coaxiaux et de pistes) |
| \(\delta \sim \lambda\) et \(\ell \gg \lambda\) | guide d'onde | micro-ondes (\(\sim\)100 GHz) ; fibre optique (\(\sim 10^{14}\) Hz, proche IR et visible) |

[EXPLICATION] **ARQS** (approximation des régimes quasi stationnaires ; slide titrée « régime quasi-statique ») : le circuit est assez petit devant \(\lambda\) pour que le signal ait la même valeur partout au même instant. On utilise alors les composants « localisés » R, L, C et leurs impédances complexes, qui, elles, sont sur la slide [SLIDES] :
\[ Z_R = R, \qquad Z_L = i\omega L, \qquad Z_C = \frac{1}{i\omega C}. \]

**Ordres de grandeur de \(\lambda\) dans le vide** [SLIDES] **:** 50 Hz → quelques milliers de km (la slide écrit \(\sim\)5000 km ; \(c/\nu\) donne 6000 km) ; 1 MHz → 300 m ; 10 GHz → 3 cm ; \(5\cdot10^{14}\) Hz → 0,5 µm.

[[sim:regimes]]

[EXPLICATION] Le test se fait toujours avec \(\lambda\) : un circuit de 10 cm à 1 MHz reste en ARQS (\(\lambda = 300\) m), mais le même circuit à 10 GHz (\(\lambda = 3\) cm) ne l'est plus.


## 2. Le modèle : couper la ligne en tronçons \(dx\)

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 1 a montré qu'un câble long devant \(\lambda\) ne peut pas être traité d'un bloc. L'astuce : le couper en petits morceaux \(dx\), chacun assez court pour que l'ARQS s'y applique. Ici on construit ce **modèle à tronçons** (L, R, C, G par mètre) qui sert de base à tout le reste du chapitre.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- La ligne est coupée en tronçons \(dx\ll\lambda\), chacun en ARQS : \(L\), \(R\) en série ; \(C\), \(G\) en parallèle.
- Pertes = \(R\) (Joule) et \(G\) (fuite). Ligne sans pertes : \(R=G=0\). Unités linéiques : H/m, Ω/m, F/m, S/m.
:::

[SLIDES] Le schéma du tronçon \(dx \ll \lambda\) avec \(L\,dx\) et \(R\,dx\) en série, \(C\,dx\) et \(G\,dx\) en parallèle (slides 6 à 8).

[[img:docs/sd/fig/troncon.png]]

[EXPLICATION] Une ligne n'est pas en ARQS dans son ensemble, mais un morceau de longueur \(dx \ll \lambda\) l'est. Le rôle physique de chaque élément et les unités ne sont pas écrits sur les slides [EXPLICATION] :
- \(L\,dx\) en série : \(L\) est l'**inductance linéique** (H/m), liée à l'énergie magnétique stockée entre les conducteurs ;
- \(R\,dx\) en série : \(R\) est la **résistance linéique** (Ω/m), pertes par effet Joule dans les conducteurs ;
- \(C\,dx\) en parallèle : \(C\) est la **capacité linéique** (F/m), charges en regard sur les deux conducteurs ;
- \(G\,dx\) en parallèle : \(G\) est la **conductance linéique** (S/m), courant de fuite à travers l'isolant imparfait.

[EXPLICATION] Les **pertes** viennent de \(R\) et \(G\). [SLIDES] La slide « ligne idéale sans pertes » ne garde que \(L\,dx\) et \(C\,dx\) : une **ligne sans pertes** a \(R = 0\) et \(G = 0\).

[[sim:pertes]]

## 3. Équations des télégraphistes [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
On a le modèle d'un tronçon (partie 2). On écrit maintenant les lois de Kirchhoff sur ce tronçon : on obtient les **équations des télégraphistes**, qui relient tension et courant le long de la ligne. C'est le premier point que la prof demande de connaître, et c'est d'elles que sort l'équation d'onde.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- \(-\partial_xv=Ri+L\partial_ti\), \(-\partial_xi=Gv+C\partial_tv\).
- Sans pertes : équation de d'Alembert, vitesse \(v_\varphi=1/\sqrt{LC}\).
:::

La loi des mailles et la loi des nœuds appliquées au tronçon, au premier ordre en \(dx\), donnent :
\[ -\frac{\partial v}{\partial x} = R\,i + L\,\frac{\partial i}{\partial t} \qquad\qquad -\frac{\partial i}{\partial x} = G\,v + C\,\frac{\partial v}{\partial t} \]

[EXPLICATION] Lecture : la tension baisse le long de la ligne à cause des éléments *série* (\(R, L\)) ; le courant baisse à cause des éléments *parallèles* (\(G, C\)), qui dérivent une partie du courant d'un conducteur à l'autre.

En combinant les deux (dériver la 1^{re} par rapport à \(x\), la 2^{e} par rapport à \(t\)) :
\[ \frac{\partial^2 v}{\partial x^2} - LC\,\frac{\partial^2 v}{\partial t^2} - (RC + LG)\,\frac{\partial v}{\partial t} - RG\,v = 0. \]

**Sans pertes** (\(R = G = 0\)), il reste l'**équation de d'Alembert** (équation d'onde) :
\[ \frac{\partial^2 v}{\partial x^2} - LC\,\frac{\partial^2 v}{\partial t^2} = 0 \quad\Longrightarrow\quad \text{onde de vitesse } v_\varphi = \frac{1}{\sqrt{LC}} \]

[EXPLICATION] Rôle des termes : \(LC\) fait propager ; \((RC + LG)\,\partial v/\partial t\) amortit (comme un frottement) ; \(RG\,v\) atténue même en continu.

[[sim:stelegraphe]]


## 4. Régime harmonique : constante de propagation [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
Les équations des télégraphistes (partie 3) valent pour n'importe quel signal. On se place maintenant en **régime sinusoïdal** (une seule fréquence), ce qui transforme les dérivées en multiplications. On obtient la constante de propagation \(\gamma\) : elle dit de combien l'onde s'atténue et tourne en phase par mètre, et fait apparaître une onde aller et une onde retour.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- \(\gamma^2=ZY=(R+i\omega L)(G+i\omega C)\), \(\gamma=\alpha+i\beta\) : \(\alpha\) atténue, \(\beta=2\pi/\lambda\) fait tourner la phase.
- \(V^+e^{-\gamma x}\) = onde incidente, \(V^-e^{\gamma x}\) = onde réfléchie. \(v_\varphi=\omega/\beta\).
:::

On cherche \(v(x,t) = \mathrm{Re}[V(x)\,e^{i\omega t}]\) et \(i(x,t) = \mathrm{Re}[I(x)\,e^{i\omega t}]\). On définit
\[ Z(\omega) = R + i\omega L, \qquad Y(\omega) = G + i\omega C. \]

[EXPLICATION] \(Z\) est l'impédance série par mètre, \(Y\) l'admittance parallèle par mètre (noms non écrits sur les slides).

Les équations des télégraphistes deviennent \(\dfrac{dV}{dx} = -Z\,I\) et \(\dfrac{dI}{dx} = -Y\,V\), d'où
\[ \frac{d^2 V}{dx^2} - \gamma^2 V = 0, \qquad \gamma^2 = ZY, \qquad \gamma = \alpha + i\beta \]
\[ V(x) = V^+e^{-\gamma x} + V^-e^{\gamma x}, \qquad v(x,t) = \mathrm{Re}\big[V^+e^{-\alpha x}e^{i(\omega t - \beta x)}\big] + \mathrm{Re}\big[V^-e^{\alpha x}e^{i(\omega t + \beta x)}\big]. \]

- \(\gamma\) : **constante de propagation** (complexe).
- \(\alpha\) : **constante d'atténuation** (m^{−1}). L'amplitude décroît en \(e^{-\alpha x}\). \(\alpha = 0\) sans pertes.
- \(\beta\) : partie qui fait tourner la phase (rad/m). [EXPLICATION] \(\beta = 2\pi/\lambda\), où \(\lambda\) est la longueur d'onde *dans la ligne*.
- Le terme \(V^+\) est l'**onde incidente**, qui va vers les \(x\) croissants. Le terme \(V^-\) est l'**onde réfléchie**, qui va vers les \(x\) décroissants.

[[sim:sstation]]


\[ \text{Vitesse de phase : } v_\varphi = \frac{\omega}{\beta} \qquad\quad \text{Sans pertes : } \alpha = 0,\ \ \beta = \omega\sqrt{LC},\ \ v_\varphi = \frac{1}{\sqrt{LC}} \]

[AJOUT] Dans un câble coaxial rempli d'un isolant de permittivité relative \(\varepsilon_r\), \(v_\varphi = c/\sqrt{\varepsilon_r}\), soit environ \(2c/3\) pour le polyéthylène (\(\varepsilon_r \approx 2{,}25\)).

## 5. Impédance caractéristique \(Z_0\) [SLIDES]

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 4 a donné une onde aller et une onde retour. Pour chacune, tension et courant sont liés par un rapport fixe : l'**impédance caractéristique** \(Z_0\). C'est la grandeur qui caractérise un câble (le « 50 Ω » des câbles coaxiaux) et qui servira à décider s'il y a réflexion en bout de ligne.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- \(Z_0=\sqrt{Z/Y}\), sans pertes \(Z_0=\sqrt{L/C}\), réel, en Ω.
- \(Z_0\) = rapport \(V/I\) d'une onde progressive seule. Il ne dissipe rien et ne dépend pas de la longueur.
:::

Avec \(dV/dx = -Z\,I\), on trouve le courant :
\[ I(x) = \frac{1}{Z_0}\Big[V^+e^{-\gamma x} - V^-e^{\gamma x}\Big], \qquad \boxed{Z_0 = \sqrt{\frac{Z}{Y}}} \qquad \text{Sans pertes : } \boxed{Z_0 = \sqrt{\frac{L}{C}}} \]

[EXPLICATION] Ce que c'est : pour une onde progressive seule, \(V/I = Z_0\) (onde incidente) ou \(V/I = -Z_0\) (onde réfléchie : signe moins dans \(I\)). \(Z_0\) se mesure en ohms, mais ce n'est *pas* une résistance qui dissipe : une ligne sans pertes a un \(Z_0\) réel et ne dissipe rien. Une ligne infinie, vue depuis son entrée, se comporte comme une résistance \(Z_0\), parce que l'énergie part et ne revient jamais. \(Z_0\) ne dépend que de la géométrie et de l'isolant : **pas de la longueur** de la ligne, et sans pertes **pas de la fréquence**.

[AJOUT] Valeurs courantes : câble coaxial de laboratoire et radiofréquence 50 Ω, coaxial TV 75 Ω, paire torsadée Ethernet \(\sim\)100 Ω.

[AJOUT] Exemple chiffré : \(L = 250\) nH/m et \(C = 100\) pF/m donnent \(Z_0 = \sqrt{2{,}5\cdot10^{-7}/10^{-10}} = 50\ \Omega\) et \(v_\varphi = 1/\sqrt{2{,}5\cdot10^{-17}} = 2\cdot10^8\) m/s.

[[sim:ligneLC]]

## 6. Facteur de réflexion et impédance ramenée

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
On connaît \(Z_0\) (partie 5). On branche maintenant une **charge** \(Z_t\) au bout de la ligne. Si \(Z_t\ne Z_0\), l'onde ne peut pas entrer entièrement dans la charge : une partie repart. On mesure cette partie avec le **facteur de réflexion** \(\Gamma\), puis on voit ce que « voit » le générateur depuis l'entrée : l'impédance ramenée.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- \(\Gamma=(Z_t-Z_0)/(Z_t+Z_0)\) : 0 si adapté, −1 en court-circuit, +1 en circuit ouvert, \(|\Gamma|=1\) pour une charge purement réactive.
- \(\Gamma(x)=\Gamma(\ell)e^{2\gamma(x-\ell)}\) (aller-retour). Impédance ramenée \(Z(x)=V(x)/I(x)\).
- Quart d'onde : \(Z=Z_0^2/Z_t\) ; demi-onde : \(Z=Z_t\).
:::

### Le montage [SLIDES]

Un générateur (f.é.m. \(e\), impédance interne \(Z_g\)) en \(x = 0\) alimente une ligne de longueur \(\ell\), fermée en \(x = \ell\) sur une **charge** d'impédance \(Z_t\). On note aussi \(s = \ell - x\) la distance comptée depuis la charge, vers le générateur.

### Facteur de réflexion à la charge [SLIDES]

Au bout de la ligne, la charge impose \(V(\ell)/I(\ell) = Z_t\). La slide définit le **facteur de réflexion en amplitude** par la formule ci-dessous ; [EXPLICATION] c'est le rapport onde réfléchie / onde incidente, au même point :
\[ \Gamma(\ell) = \frac{V^-e^{\gamma\ell}}{V^+e^{-\gamma\ell}} = \frac{Z_t - Z_0}{Z_t + Z_0} \]

[EXPLICATION] Ce tableau n'est pas sur les slides : je l'ai calculé à partir de la formule de \(\Gamma(\ell)\).

| Charge | \(\Gamma\) | Ce qui se passe |
|---|---|---|
| \(Z_t = Z_0\) (ligne adaptée) | 0 | aucune onde réfléchie |
| \(Z_t = 0\) (court-circuit) | \(-1\) | réflexion totale, tension nulle au bout |
| \(Z_t \to \infty\) (circuit ouvert) | \(+1\) | réflexion totale, courant nul au bout |
| \(Z_t\) réel \(> Z_0\) | entre 0 et 1 | réflexion partielle, en phase |
| \(Z_t\) réel \(< Z_0\) | entre \(-1\) et 0 | réflexion partielle, en opposition de phase |
| \(Z_t = iX\) (bobine ou condensateur pur) | \(\lvert\Gamma\rvert = 1\) | réflexion totale, seule la phase change |

[EXPLICATION] Pour une charge passive, \(|\Gamma| \le 1\). [AJOUT] La fraction de puissance réfléchie vaut \(|\Gamma|^2\).


### En un point quelconque : impédance ramenée

[EXPLICATION] Les slides écrivent \(Z(x)\) et \(z(x)\) sans les définir en toutes lettres : l'**impédance ramenée** en \(x\) est \(Z(x) = V(x)/I(x)\), l'impédance que « voit » quelqu'un qui se place en \(x\) et regarde vers la charge ; \(z = Z/Z_0\) est l'**impédance réduite**. [SLIDES] Formules des slides 37-38 :
\[ \Gamma(x) = \frac{Z(x) - Z_0}{Z(x) + Z_0} = \frac{z(x) - 1}{z(x) + 1}, \qquad \Gamma(x) = \Gamma(\ell)\,\exp\big[2\gamma(x - \ell)\big] \]

[EXPLICATION] Le facteur 2 vient de l'aller-retour : l'onde réfléchie a parcouru le chemin jusqu'à la charge *et* le retour. Sans pertes, \(|\Gamma(x)| = |\Gamma(\ell)|\) partout, seule la phase tourne. Avec pertes, \(|\Gamma|\) diminue quand on s'éloigne de la charge, en \(e^{-2\alpha s}\).

[[sim:sgamma]]


[AJOUT] Formule explicite (déduite des slides, ligne sans pertes) :
\[ Z(s) = Z_0\,\frac{Z_t + iZ_0\tan(\beta s)}{Z_0 + iZ_t\tan(\beta s)}. \]
Cas utiles : \(s = \lambda/2 \Rightarrow Z = Z_t\) (tout se répète toutes les demi-longueurs d'onde) ; \(s = \lambda/4 \Rightarrow Z = Z_0^2/Z_t\) (le **quart d'onde** inverse l'impédance) ; ligne en court-circuit \(\Rightarrow Z = iZ_0\tan(\beta s)\) ; ligne ouverte \(\Rightarrow Z = -iZ_0/\tan(\beta s)\).

[[sim:ramenee]]

## 7. Adaptation d'impédance

:::box
**Où on va** · *transition ajoutée, pas dans tes slides*
La partie 6 a montré que toute différence entre \(Z_t\) et \(Z_0\) crée une onde réfléchie. Dernière étape du chapitre, la plus pratique : comment **supprimer** cette réflexion, pour que toute la puissance arrive dans la charge. C'est l'adaptation d'impédance, que la prof demande de savoir définir.
:::

:::box
**À retenir** · *l'essentiel de cette partie, repris de ta fiche*
- Adaptée ⇔ \(Z_t=Z_0\) ⇔ \(\Gamma=0\) ⇔ aucune onde réfléchie : toute la puissance va dans la charge, pas d'écho.
:::

[SLIDES] La dernière slide demande de « définir l'adaptation d'impédance », mais aucune slide ne l'écrit. [EXPLICATION] La définition qui découle de la formule de \(\Gamma\) :

\[ \text{La ligne est \textbf{adaptée} quand } Z_t = Z_0 \iff \Gamma = 0 \iff \text{pas d'onde réfléchie.} \]

[EXPLICATION] Conséquences : l'impédance ramenée vaut \(Z_0\) en tout point de la ligne ; toute la puissance incidente est absorbée par la charge ; pas d'écho, donc un signal numérique arrive sans être déformé. Sans adaptation, l'onde réfléchie revient vers la source, crée des échos et des ondes stationnaires, et une partie de la puissance n'atteint jamais la charge.

[AJOUT] Pour aller plus loin : on adapte aussi le générateur (\(Z_g = Z_0\)) pour absorber ce qui revient. Pour adapter une charge réelle \(Z_t\) à une ligne \(Z_0\), on peut intercaler un tronçon quart d'onde d'impédance \(Z_1 = \sqrt{Z_0 Z_t}\). Le **rapport d'onde stationnaire** ROS \(= (1 + |\Gamma|)/(1 - |\Gamma|)\) vaut 1 quand la ligne est adaptée.

[[sim:squart]]


:::metier
- **Capteurs instrumentés à distance.** Sur un bâtiment ou une centrale, les sondes (thermocouples, capteurs de flux, accéléromètres) sont souvent reliées par de longs câbles. Dès que le signal est rapide ou que le câble est long devant \(\lambda\), une désadaptation crée des échos qui se lisent comme du bruit ou des fausses mesures : savoir que \(Z_t = Z_0\) supprime la réflexion évite de modéliser une « incertitude de mesure » qui est en fait un défaut de câblage.
- **Même mathématique que la diffusion.** Sans le terme \(LC\), les équations des télégraphistes donnent \(\partial_x^2 v = RC\,\partial_t v\) : une équation de diffusion, la même que la chaleur dans un mur. C'est le régime des longs câbles résistifs (le premier câble transatlantique) et un bon exemple de modèle qu'on simplifie selon le terme dominant.
:::

:::box
**À retenir pour le QCM**
- ARQS si \(\ell \ll \lambda\) ; ligne si \(\delta \ll \lambda\) et \(\ell \gg \lambda\) ; guide d'onde si \(\delta \sim \lambda\).
- Télégraphistes : \(-\partial_x v = Ri + L\,\partial_t i\) et \(-\partial_x i = Gv + C\,\partial_t v\). Pertes = \(R\) et \(G\).
- \(\gamma^2 = ZY = (R + i\omega L)(G + i\omega C)\), \(\gamma = \alpha + i\beta\), \(v_\varphi = \omega/\beta\).
- Sans pertes : \(\alpha = 0\), \(v_\varphi = 1/\sqrt{LC}\), \(Z_0 = \sqrt{L/C}\) (réel, en Ω).
- \(\Gamma = (Z_t - Z_0)/(Z_t + Z_0)\) : 0 si adapté, \(-1\) en court-circuit, \(+1\) en circuit ouvert.
- \(\Gamma(x) = \Gamma(\ell)\,e^{2\gamma(x-\ell)}\) ; impédance ramenée \(Z(x) = V(x)/I(x)\).
:::

:::box
**Pièges classiques**
- \(Z_0 = \sqrt{L/C}\) et \(v_\varphi = 1/\sqrt{LC}\) : ne pas les échanger.
- \(\Gamma = (Z_t - Z_0)/(Z_t + Z_0)\), et non \((Z_0 - Z_t)/\dots\) : vérifie avec le court-circuit, qui doit donner \(-1\).
- \(Z_0\) ne dépend pas de la longueur de la ligne.
- Une ligne sans pertes a un \(Z_0\) réel bien qu'elle ne contienne que des L et des C, et elle ne dissipe rien.
- Unités linéiques : \(L\) en H/m, \(C\) en F/m, \(R\) en Ω/m, \(G\) en S/m.
- Convention \(e^{+i\omega t}\) : le terme en \(e^{-\gamma x}\) part vers les \(x\) croissants. Avec la convention \(e^{-i\omega t}\), c'est l'inverse.
- « Adapté » veut dire \(Z_t = Z_0\), pas \(Z_t = 0\) ni \(Z_t\) infini.
- Le critère de l'ARQS porte sur \(\ell\) devant \(\lambda\), pas sur \(\delta\).
:::

## QCM d'entraînement — 24 questions

*Fais-le sans regarder la fiche, 15 min. Clique sur tes réponses, puis « Vérifier » question par question ou « Corriger tout » à la fin.*

:::qcm QCM d'entraînement — lignes de transmission
1. Une ligne de transmission (et non l’ARQS) est nécessaire quand…
a) ℓ ≪ λ
b) ℓ ≫ λ et δ ≪ λ
c) δ ∼λ
d) ν = 50 Hz
= b · a = ARQS ; c = guide d’onde ; 50 Hz relève de l’ARQS.
2. Longueur d’onde dans le vide à 10 GHz :
a) 3 m
b) 30 cm
c) 3 cm
d) 3 mm
= c · λ = 3 · 10^{8}/10^{10} = 3 cm.
3. Pour le réseau électrique à 50 Hz…
a) λ vaut quelques milliers de km
b) il faut une ligne de transmission
c) l’ARQS suffit pour un circuit usuel
d) il faut un guide d’onde
= a,c · λ ≈ 6000 km, bien plus grand que tout circuit.
4. Un guide d’onde correspond à…
a) δ ∼λ
b) δ ≪ λ et ℓ ≪ λ
c) une fibre optique
d) une ligne à 50 Hz
= a,c · La fibre optique est l’exemple de guide d’onde des slides.
5. Dans le tronçon dx, la conductance G dx représente…
a) les pertes Joule dans les conducteurs
b) la fuite de courant à travers l’isolant
c) l’énergie magnétique stockée
d) les charges en regard
= b · a, c’est R ; c, c’est L ; d, c’est C.
6. Unité de C dans le modèle de la ligne :
a) F
b) F/m
c) F·m
d) S/m
= b · Grandeur linéique, par mètre.
7. Équations des télégraphistes :
a) −∂_{x}v = Ri + L ∂_{t}i
b) −∂_{x}i = Gv + C ∂_{t}v
c) −∂_{x}v = Gv + C ∂_{t}v
d) ∂_{x}v = Ri
= a,b · Série → chute de tension ; parallèle → chute de courant.
8. Ligne sans pertes :
a) R = 0 et G = 0
b) v obéit à l’équation de d’Alembert
c) α = 0
d) Z_{0} est complexe
= a,b,c · Sans pertes, Z_{0} = \(\sqrt{L/C}\) est réel.
9. Vitesse de phase :
a) \(\sqrt{LC}\)
b) 1/\(\sqrt{LC}\) (sans pertes)
c) \(\sqrt{L/C}\)
d) ω/β
= b,d · a et c sont des pièges (\(\sqrt{L/C}\) est Z_{0}).
10. Impédance caractéristique :
a) \(\sqrt{L/C}\) (sans pertes)
b) 1/\(\sqrt{LC}\)
c) \(\sqrt{Z/Y}\)
d) dépend de la longueur ℓ
= a,c · Z_{0} ne dépend pas de la longueur.
11. L = 250 nH/m, C = 100 pF/m. Z_{0} vaut…
a) 25 Ω
b) 50 Ω
c) 75 Ω
d) 2500 Ω
= b · \(\sqrt{2{,}5\cdot10^{-7}/10^{-10}} = \sqrt{2500} = 50\).
12. Même ligne. v_{φ} vaut…
a) 3 · 10^{8} m/s
b) 2 · 10^{8} m/s
c) 5 · 10^{7} m/s
d) 4 · 10^{16} m/s
= b · \(1/\sqrt{2{,}5\cdot10^{-17}} = 1/(5\cdot10^{-9}) = 2\cdot10^{8}\).
13. Avec γ = α + iβ…
a) α décrit l’atténuation de l’amplitude
b) β décrit l’atténuation
c) α = 0 sans pertes
d) β = 2π/λ
= a,c,d · β fait tourner la phase.
14. Convention e^{iωt}. Le terme V^{+}e^{−γx} est…
a) une onde vers les x croissants
b) une onde vers les x décroissants
c) l’onde réfléchie
d) une onde stationnaire
= a · Phase ωt − βx constante ⇒ x croît avec t. C’est l’onde incidente.
15. Facteur de réflexion à la charge :
a) (Z_{t} − Z_{0})/(Z_{t} + Z_{0})
b) (Z_{0} − Z_{t})/(Z_{0} + Z_{t})
c) Z_{t}/Z_{0}
d) V^{+}/V^{−}
= a · Teste avec le court-circuit : (0 − Z_{0})/(0 + Z_{0}) = −1.
16. Ligne court-circuitée en bout :
a) Γ = −1
b) Γ = +1
c) Γ = 0
d) V (ℓ) = 0
= a,d · Le court-circuit impose une tension nulle.
17. Ligne ouverte en bout :
a) Γ = +1
b) I(ℓ) = 0
c) Γ = −1
d) Γ = 0
= a,b · Le circuit ouvert impose un courant nul.
18. Z_{0} = 50 Ω, Z_{t} = 150 Ω:
a) Γ = 0,5
b) 25 % de la puissance est réfléchie
c) Γ = −0,5
d) Γ = 2
= a,b · (150 − 50)/(150 + 50) = 0,5 ; 0,5^{2} = 25 % (b est un ajout).
19. Adaptation d’impédance :
a) Z_{t} = Z_{0}
b) Γ = 0
c) pas d’onde réfléchie
d) Z_{t} = 0
= a,b,c · Définition de la slide.
20. Ligne sans pertes et adaptée : l’impédance ramenée…
a) vaut Z_{0} en tout point
b) dépend de la position
c) est égale à Z_{t}
d) est nulle
= a,c · Γ = 0 partout, donc Z(x) = Z_{0} = Z_{t}.
21. Γ(x) = Γ(ℓ) e^{2γ(x−ℓ)} :
a) le facteur 2 vient de l’aller-retour
b) sans pertes, |Γ(x)| = |Γ(ℓ)|
c) si Γ(ℓ) = 0, Γ = 0 partout
d) avec pertes, |Γ| augmente vers le générateur
= a,b,c · Avec pertes, |Γ| diminue vers le générateur.
22. (Ajout) Tronçon quart d’onde sans pertes, Z_{0} = 50 Ω, Z_{t} = 100 Ω. Impédance ramenée :
a) 25 Ω
b) 100 Ω
c) 50 Ω
d) 200 Ω
= a · \(Z_0^2/Z_t\) = 2500/100 = 25 Ω.
23. Z_{0} d’une ligne sans pertes…
a) dissipe de l’énergie
b) est le rapport V /I d’une onde progressive
c) fait voir une ligne infinie comme une résistance Z_{0}
d) dépend de ω
= b,c · Réelle, ne dissipe rien, indépendante de ω sans pertes.
24. ARQS :
a) valable si ℓ ≪ λ
b) même valeur du signal partout à un instant donné
c) impossible à 1 MHz pour un circuit de 10 cm
d) on utilise Z_{L} = iωL
= a,b,d · c est faux : λ = 300 m ≫ 10 cm.
:::


*Au-dessous de 18 / 24, relis les sections des questions ratées avant mercredi.*
