# Lignes de transmission : comprendre en profondeur

*Smart Devices · doc profond · à lire après la fiche « Lignes de transmission & adaptation d'impédance »*

:::box
**Où on va**

[AJOUT] La fiche donne les formules de tes slides. Ce doc répond aux **pourquoi** : d'où viennent L et C, pourquoi un signal *voyage*, pourquoi \(Z_0\) n'est pas une résistance, ce qu'est physiquement une réflexion, et comment lire une ligne dans le temps (échos) et en fréquence (ondes stationnaires). Ensuite viennent des **problèmes profonds**, avec leurs corrigés repliés, puis une série de questions « derniers retranchements ».

Tout ce qui n'est pas sur tes slides est marqué [AJOUT]. Les formules des slides restent celles de la fiche. Ici, on les **démontre** et on les **fait parler**.
:::

## 1. L'idée de départ : un signal met du temps à traverser le câble

:::box
**Où on va**
Avant toute équation : le seul fait physique nouveau par rapport aux circuits ordinaires est le **temps de vol**. Toute la théorie des lignes en découle.
:::

[AJOUT] Un signal électrique ne va pas d'un bout à l'autre d'un câble instantanément : il avance à une vitesse \(v\) proche de la lumière (\(v = c/\sqrt{\varepsilon_r}\) dans un coaxial). Le **temps de vol** sur une longueur \(\ell\) vaut
\[ \tau = \frac{\ell}{v}. \]

Le critère de l'ARQS des slides (\(\ell \ll \lambda\)) est exactement le même énoncé, écrit avec le temps : comme \(\lambda = vT\) (\(T\) la période),
\[ \ell \ll \lambda \iff \frac{\ell}{v} \ll T \iff \tau \ll T. \]
Si le signal a le temps de traverser le câble des dizaines de fois pendant une période, il a « la même valeur partout » : c'est un fil. Sinon, deux points du câble voient des moments différents du signal : c'est une **ligne**.

**Ordres de grandeur.** Coaxial avec \(\varepsilon_r = 2{,}25\) : \(v = 2\cdot10^8\) m/s, donc 5 ns par mètre.
- 1 m de câble à 1 MHz (\(T = 1\) µs) : \(\tau = 5\) ns \(\ll T\) : ARQS.
- 1 m de câble à 1 GHz (\(T = 1\) ns) : \(\tau = 5\) ns \(> T\) : ligne. Cinq périodes « tiennent » dans le câble en même temps.
- 100 m de câble à 10 kHz : \(\lambda = 20\) km \(\gg\) 100 m : ARQS, même si le câble paraît « long ». Ce qui compte, c'est \(\ell/\lambda\), pas \(\ell\).

:::box
**À retenir**
- ARQS \(\iff\) \(\tau = \ell/v \ll T\) : le temps de vol est négligeable devant la période.
- « Long » ne veut rien dire seul : on compare toujours \(\ell\) à \(\lambda\).
:::

## 2. D'où viennent L et C : l'énergie stockée entre les conducteurs

:::box
**Où on va**
La fiche pose \(L\) et \(C\) par mètre. Ici on voit qu'ils mesurent deux réservoirs d'énergie, électrique et magnétique, et qu'on peut les calculer à partir de la géométrie. On en tire un résultat surprenant : la vitesse ne dépend pas de la forme du câble.
:::

[AJOUT] Entre les deux conducteurs, une tension crée un **champ électrique** (charges \(\pm q\) en regard) et un courant crée un **champ magnétique** (qui tourne autour du conducteur). Par mètre de ligne :
- énergie électrique \(\tfrac12 C\,v^2\) : \(C\) (F/m) dit combien de charge il faut par volt ;
- énergie magnétique \(\tfrac12 L\,i^2\) : \(L\) (H/m) dit combien de flux il y a par ampère.

**Le coaxial** (rayon intérieur \(a\), rayon intérieur du blindage \(b\), isolant \(\varepsilon_r\)) : le théorème de Gauss et celui d'Ampère donnent
\[ C = \frac{2\pi\varepsilon_0\varepsilon_r}{\ln(b/a)}, \qquad L = \frac{\mu_0}{2\pi}\ln\frac ba. \]
On en déduit deux résultats :
\[ LC = \mu_0\varepsilon_0\varepsilon_r \;\Rightarrow\; v = \frac{1}{\sqrt{LC}} = \frac{c}{\sqrt{\varepsilon_r}}, \qquad Z_0 = \sqrt{\frac LC} = \frac{1}{2\pi}\sqrt{\frac{\mu_0}{\varepsilon_0\varepsilon_r}}\,\ln\frac ba \approx \frac{60\ \Omega}{\sqrt{\varepsilon_r}}\ln\frac ba. \]

**Ce que ça dit.**
- La **vitesse** ne dépend que de l'isolant, pas de la géométrie : \(L\) et \(C\) varient en sens inverse avec \(\ln(b/a)\) et le produit reste constant. Ce résultat vaut pour toute ligne à deux conducteurs dans un isolant homogène.
- \(Z_0\) dépend du **rapport** \(b/a\) (et de l'isolant), pas de la taille : un câble deux fois plus gros avec le même rapport garde le même \(Z_0\).
- Exemple : \(\varepsilon_r = 2{,}25\), \(b/a = 3{,}5\) : \(\ln 3{,}5 = 1{,}253\), \(Z_0 \approx 60 \times 1{,}253 / 1{,}5 \approx 50\ \Omega\), \(C \approx 100\) pF/m, \(L \approx 250\) nH/m. Ce sont les valeurs de l'exemple de la fiche : c'est un câble 50 Ω standard.

[[sim:sdcoax]]

:::box
**À retenir**
- \(C\) et \(L\) mesurent l'énergie électrique et magnétique stockée par mètre.
- Coaxial : \(v = c/\sqrt{\varepsilon_r}\) (indépendant de la géométrie), \(Z_0 \approx (60/\sqrt{\varepsilon_r})\ln(b/a)\) (dépend du rapport).
:::

## 3. Les équations des télégraphistes, démontrées et lues

:::box
**Où on va**
On refait le calcul que la fiche résume, signe par signe, parce que tout le reste en dépend : l'équation d'onde, \(Z_0\), et la dissipation.
:::

[AJOUT] Tronçon entre \(x\) et \(x + dx\) : en haut, \(R\,dx\) et \(L\,dx\) en série ; entre les conducteurs, \(G\,dx\) et \(C\,dx\) en parallèle.

1. **Loi des mailles** : la tension baisse de \(v(x)\) à \(v(x+dx)\) à cause de la chute dans \(R\,dx\) et \(L\,dx\) :
\[ v(x) - v(x+dx) = R\,dx\,i + L\,dx\,\frac{\partial i}{\partial t} \;\Rightarrow\; -\frac{\partial v}{\partial x} = Ri + L\frac{\partial i}{\partial t}. \]
2. **Loi des nœuds** : le courant qui entre en \(x\) moins celui qui sort en \(x + dx\) est passé d'un conducteur à l'autre par \(G\,dx\) et \(C\,dx\) :
\[ i(x) - i(x+dx) = G\,dx\,v + C\,dx\,\frac{\partial v}{\partial t} \;\Rightarrow\; -\frac{\partial i}{\partial x} = Gv + C\frac{\partial v}{\partial t}. \]

**Bilan d'énergie (le sens profond).** Multiplie la 1re par \(i\), la 2e par \(v\), et additionne :
\[ -\frac{\partial (v\,i)}{\partial x} = \frac{\partial}{\partial t}\Big(\tfrac12 Cv^2 + \tfrac12 Li^2\Big) + Ri^2 + Gv^2. \]
Lecture : la **puissance** \(p = v\,i\) qui circule le long de la ligne diminue de ce qui est **stocké** (énergie électrique et magnétique) et de ce qui est **dissipé** (\(Ri^2\) dans les conducteurs, \(Gv^2\) dans l'isolant). Les équations des télégraphistes ne sont rien d'autre que la conservation de l'énergie sur un tronçon.

**Sans pertes**, on dérive la 1re par \(x\), la 2e par \(t\), et on élimine \(i\) :
\[ \frac{\partial^2 v}{\partial x^2} = LC\,\frac{\partial^2 v}{\partial t^2}. \]
Toute fonction \(f(x - vt)\) ou \(g(x + vt)\) est solution : une forme qui avance sans se déformer, à la vitesse \(v = 1/\sqrt{LC}\).

:::box
**À retenir**
- Éléments série (\(R, L\)) → la tension baisse ; éléments parallèles (\(G, C\)) → le courant baisse.
- Les deux équations = conservation de l'énergie : puissance qui circule = stockage + pertes \(Ri^2 + Gv^2\).
:::

## 4. Pourquoi \(Z_0 = V/I\) : on charge la ligne au fur et à mesure

:::box
**Où on va**
L'image la plus utile de tout le chapitre. Elle explique d'un coup \(Z_0\), le fait qu'il soit réel sans dissiper, et le partage égal de l'énergie.
:::

[AJOUT] On branche une tension constante \(V_0\) à l'entrée d'une ligne sans pertes, très longue, au repos. Un **front** part à la vitesse \(v\). Derrière le front, la ligne est à la tension \(V_0\) ; devant, rien n'a encore bougé.

- Pendant \(dt\), le front avance de \(v\,dt\). Ce nouveau morceau doit être chargé : il lui faut une charge \(dq = C\,(v\,dt)\,V_0\).
- Cette charge vient du générateur : le courant vaut \(I = dq/dt = C\,v\,V_0\).
- Donc
\[ \frac{V_0}{I} = \frac{1}{Cv} = \frac{1}{C}\sqrt{LC} = \sqrt{\frac LC} = Z_0. \]

**Ce que ça dit.**
- \(Z_0\) est le rapport tension/courant **imposé par la ligne qui se charge**. Le générateur fournit de l'énergie en continu, mais elle ne chauffe rien : elle remplit le câble.
- **Énergie** : par seconde, le générateur fournit \(V_0 I = V_0^2/Z_0\). Le câble chargé gagne, par seconde, \(\big(\tfrac12 CV_0^2 + \tfrac12 LI^2\big)\,v\). Avec \(I = V_0/Z_0\), on trouve \(\tfrac12 LI^2 = \tfrac12 CV_0^2\) : **autant d'énergie magnétique qu'électrique**, et le total \(C v V_0^2 = V_0^2/Z_0\) : le bilan est juste.
- Une ligne infinie se comporte comme une résistance \(Z_0\) parce que l'énergie s'en va et ne revient jamais. Dès qu'elle revient (réflexion), ce n'est plus vrai.

:::box
**À retenir**
- \(Z_0 = 1/(Cv) = \sqrt{L/C}\) : le courant qu'il faut pour charger la ligne au rythme où le front avance.
- Dans une onde progressive : énergie électrique = énergie magnétique ; la puissance transportée vaut \(V^2/Z_0\) (pour une tension constante).
:::

## 5. La réflexion : une condition au bout que l'onde seule ne peut pas satisfaire

:::box
**Où on va**
La fiche donne \(\Gamma\). Ici on voit **pourquoi** une onde réfléchie apparaît, et on suit les échos dans le temps : c'est ce que mesure un réflectomètre (TDR), et c'est la meilleure façon de comprendre une ligne.
:::

[AJOUT] Une onde incidente seule a \(V/I = Z_0\). Au bout, la charge impose \(V/I = Z_t\). Si \(Z_t \ne Z_0\), c'est **impossible avec une seule onde**. La nature ajoute une onde retour, avec \(V/I = -Z_0\), juste ce qu'il faut pour que la somme vérifie la condition :
\[ \frac{V_i + V_r}{(V_i - V_r)/Z_0} = Z_t \;\Rightarrow\; \Gamma = \frac{V_r}{V_i} = \frac{Z_t - Z_0}{Z_t + Z_0}. \]
Côté générateur, c'est pareil : une onde qui revient sur une source d'impédance \(Z_g\) se réfléchit avec \(\Gamma_g = (Z_g - Z_0)/(Z_g + Z_0)\).

**Les échos dans le temps (échelon).** Générateur de f.é.m. \(e\) (échelon), impédance \(Z_g\), ligne \(Z_0\) de temps de vol \(\tau\), charge \(Z_t\) :
1. À \(t = 0\), le générateur ne « voit » que \(Z_0\) (l'onde ne sait pas encore ce qu'il y a au bout) : il lance \(V_1 = e\,Z_0/(Z_g + Z_0)\), un simple pont diviseur.
2. À \(t = \tau\), \(V_1\) arrive sur la charge : la tension y devient \(V_1(1 + \Gamma_t)\), et \(\Gamma_t V_1\) repart.
3. À \(t = 2\tau\), ce retour arrive au générateur et se réfléchit avec \(\Gamma_g\), et ainsi de suite.
4. Après beaucoup d'allers-retours, on retrouve le **régime continu** : \(V_t = e\,Z_t/(Z_g + Z_t)\), comme si le câble n'existait pas.

**Exemple.** \(e = 4\) V, \(Z_g = 150\ \Omega\), \(Z_0 = 50\ \Omega\), bout ouvert : \(V_1 = 1\) V, \(\Gamma_t = +1\), \(\Gamma_g = 0{,}5\). Tension sur la charge : 2 V à \(\tau\), 3 V à \(3\tau\), 3,5 V à \(5\tau\), 3,75 V à \(7\tau\)… vers 4 V \(= e\) (circuit ouvert, aucun courant, aucune chute dans \(Z_g\)). Formule : \(4(1 - 0{,}5^n)\) après la \(n\)-ième arrivée.

[[sim:sdtdr]]

**Lire un écho (réflectométrie).** Un écho qui revient au bout d'un temps \(t_e\) vient d'un défaut à la distance \(d = v\,t_e/2\) (aller-retour). Écho positif : le défaut a une impédance **plus grande** que \(Z_0\) (vers le circuit ouvert) ; écho négatif : **plus petite** (vers le court-circuit).

:::box
**À retenir**
- Réflexion = l'onde seule ne peut pas respecter \(V/I = Z_t\) : il faut une onde retour.
- Au premier instant, le générateur ne voit que \(Z_0\) ; le régime continu se reconstruit par allers-retours.
- Défaut à la distance \(v\,t_e/2\) ; signe de l'écho = signe de \(Z_{défaut} - Z_0\).
:::

## 6. En régime sinusoïdal : ondes stationnaires, ROS, puissance

:::box
**Où on va**
Avec un signal sinusoïdal, aller et retour se superposent en permanence : ils forment une **onde stationnaire**. On apprend à la lire pour retrouver la charge, et à calculer la puissance qui arrive vraiment.
:::

[AJOUT] On compte \(s\) depuis la charge vers le générateur (comme la fiche). Sans pertes, avec \(A\) l'amplitude incidente à la charge :
\[ V(s) = A\big(e^{i\beta s} + \Gamma\,e^{-i\beta s}\big), \qquad I(s) = \frac{A}{Z_0}\big(e^{i\beta s} - \Gamma\,e^{-i\beta s}\big). \]
L'amplitude \(|V(s)| = |A|\,\big|1 + \Gamma e^{-2i\beta s}\big|\) oscille entre
\[ V_{max} = |A|(1 + |\Gamma|), \qquad V_{min} = |A|(1 - |\Gamma|), \qquad \text{ROS} = \frac{V_{max}}{V_{min}} = \frac{1 + |\Gamma|}{1 - |\Gamma|}. \]
- Deux maxima (ou deux minima) consécutifs sont séparés de \(\lambda/2\) ; un maximum et le minimum voisin, de \(\lambda/4\).
- Charge réelle \(Z_t > Z_0\) : \(\Gamma > 0\), **maximum de tension sur la charge**, et ROS \(= Z_t/Z_0\). Charge réelle \(Z_t < Z_0\) : minimum sur la charge, ROS \(= Z_0/Z_t\).
- Au maximum, l'impédance ramenée est réelle et vaut \(Z_0\cdot\)ROS ; au minimum, \(Z_0/\)ROS.

**Puissance** (amplitudes crête) :
\[ P_{charge} = \frac{|A|^2}{2Z_0}\big(1 - |\Gamma|^2\big). \]
Exemple : \(Z_t = 100\ \Omega\) sur 50 Ω : \(\Gamma = 1/3\), ROS = 2, 1/9 ≈ 11 % de la puissance repart, 8/9 entre dans la charge.

[[sim:sgamma]]

:::box
**À retenir**
- ROS \(= (1+|\Gamma|)/(1-|\Gamma|)\) ; maxima tous les \(\lambda/2\) ; max et min voisins à \(\lambda/4\).
- Charge réelle : max sur la charge si \(Z_t > Z_0\), min si \(Z_t < Z_0\) ; ROS = rapport des deux impédances.
- Puissance absorbée = incidente × \((1 - |\Gamma|^2)\).
:::

## 7. L'impédance ramenée : une ligne transforme les impédances

:::box
**Où on va**
On démontre la formule \(Z(s)\) de la fiche, puis on voit trois choses qu'elle permet : une ligne courte se comporte comme une bobine ou un condensateur, le quart d'onde inverse les impédances, et une ligne coupée à la bonne longueur **résonne**.
:::

[AJOUT] Avec les expressions du § 6, \(Z(s) = V(s)/I(s)\) :
\[ Z(s) = Z_0\,\frac{1 + \Gamma e^{-2i\beta s}}{1 - \Gamma e^{-2i\beta s}} = Z_0\,\frac{Z_t + iZ_0\tan\beta s}{Z_0 + iZ_t\tan\beta s}. \]

**Un bout de ligne court est un composant.** En court-circuit, \(Z = iZ_0\tan\beta s\). Pour \(\beta s \ll 1\), \(\tan\beta s \approx \beta s\) et
\[ Z \approx iZ_0\,\frac{\omega s}{v} = i\omega\,(L s), \]
car \(Z_0/v = \sqrt{L/C}\,\sqrt{LC} = L\). Une boucle courte en court-circuit est **une bobine** d'inductance \(L s\) (inductance linéique × longueur) : c'est exactement le modèle du tronçon. De même, un bout ouvert donne \(Z \approx 1/(i\omega\,C s)\) : **un condensateur** \(C s\). Le modèle « ligne » contient le modèle « composants » à basse fréquence.

**Le quart d'onde inverse.** \(s = \lambda/4\) : \(\tan\beta s \to \infty\), \(Z = Z_0^2/Z_t\). Un court-circuit devient un circuit ouvert, et inversement. Pour adapter une charge réelle \(Z_t\) sur une ligne \(Z_0\), un tronçon quart d'onde d'impédance \(Z_1 = \sqrt{Z_0 Z_t}\) ramène \(Z_1^2/Z_t = Z_0\). **Mais seulement à une fréquence** : ailleurs, le tronçon n'est plus un quart d'onde (problème 5).

[[sim:ramenee]]

**La ligne qui résonne.** Une ligne ouverte aux deux bouts, de longueur \(\ell\), garde une onde stationnaire si \(\ell\) contient un nombre entier de demi-longueurs d'onde :
\[ f_n = n\,\frac{v}{2\ell}. \]
Court-circuitée à un bout et ouverte à l'autre : \(f_n = (2n - 1)\,v/(4\ell)\). C'est le principe des **résonateurs coplanaires** du chapitre supraconductivité.

:::box
**À retenir**
- Ligne courte : court-circuit = bobine \(L s\), ouverte = condensateur \(C s\).
- Quart d'onde : \(Z = Z_0^2/Z_t\), adaptation par \(Z_1 = \sqrt{Z_0 Z_t}\), à une seule fréquence.
- Résonateur demi-onde ouvert : \(f_n = n\,v/(2\ell)\).
:::

## 8. Les pertes : ce qu'elles changent, et la ligne qui ne déforme pas

:::box
**Où on va**
La fiche dit que \(\alpha\) atténue. Ici, on calcule \(\alpha\) pour une ligne à faibles pertes, et on voit pourquoi un signal se **déforme** en général, sauf dans un cas précis.
:::

[AJOUT] **Faibles pertes** (\(R \ll \omega L\), \(G \ll \omega C\)) : en développant \(\gamma = \sqrt{(R + i\omega L)(G + i\omega C)}\) au premier ordre,
\[ \alpha \approx \frac{R}{2Z_0} + \frac{G Z_0}{2}, \qquad \beta \approx \omega\sqrt{LC}. \]
L'amplitude perd \(e^{-\alpha\ell}\) ; en décibels, \(8{,}69\,\alpha\) dB par mètre. Exemple : \(R = 0{,}5\ \Omega\)/m, \(G = 0\), \(Z_0 = 50\ \Omega\) : \(\alpha = 0{,}005\) m⁻¹, 0,043 dB/m, 4,3 dB sur 100 m.

**Les pertes masquent la désadaptation.** \(|\Gamma|\) décroît en \(e^{-2\alpha s}\) en s'éloignant de la charge : vu de l'entrée d'un long câble à pertes, une charge mal adaptée paraît presque adaptée (problème 7).

**Pourquoi un signal se déforme.** En général, \(\alpha\) et la vitesse dépendent de \(\omega\) : les composantes d'un signal (ses harmoniques) n'arrivent ni avec la même atténuation ni au même moment. **Exception (condition de Heaviside)** : si \(R/L = G/C\), alors
\[ (R + i\omega L)(G + i\omega C) = LC\Big(\frac RL + i\omega\Big)^2 \;\Rightarrow\; \gamma = \sqrt{LC}\Big(\frac RL + i\omega\Big), \]
donc \(\alpha = \sqrt{RG}\) et \(v = 1/\sqrt{LC}\), **indépendants de la fréquence** : le signal s'atténue sans se déformer.

:::box
**À retenir**
- Faibles pertes : \(\alpha \approx R/(2Z_0) + GZ_0/2\).
- Les pertes réduisent \(|\Gamma|\) vu de loin : le ROS mesuré à l'entrée sous-estime la désadaptation.
- Heaviside \(R/L = G/C\) : atténuation et vitesse indépendantes de \(\omega\), pas de distorsion.
:::

## 9. Adapter : deux idées à ne pas confondre

:::box
**Où on va**
« Adaptation » désigne deux choses voisines. Les confondre est un piège classique.
:::

[AJOUT]
- **Adapter la ligne** (définition de tes slides) : \(Z_t = Z_0\). Effet : **pas d'onde réfléchie**, impédance ramenée \(Z_0\) partout, pas d'écho.
- **Transférer le maximum de puissance d'une source** \(Z_g\) à une charge reliée directement : il faut \(Z_t = Z_g^*\) (conjugué).

Quand \(Z_g = Z_0\) réel et \(Z_t = Z_0\), les deux sont satisfaites à la fois : c'est pour cela que tout est en 50 Ω en radiofréquence. Si la charge est adaptée à la ligne (\(Z_t = Z_0\)) mais pas le générateur, **il n'y a aucune onde stationnaire** sur la ligne en régime établi : il n'y a pas d'onde réfléchie à renvoyer. L'adaptation du générateur sert à absorber les échos **s'il y en a** (régime transitoire, charge imparfaite).

:::box
**À retenir**
- \(Z_t = Z_0\) : pas de réflexion. \(Z_t = Z_g^*\) : puissance maximale d'une source.
- Charge adaptée, générateur non adapté : pas d'onde stationnaire en régime établi.
:::

## 10. Problèmes profonds

*Cherche chaque problème sans regarder, au moins 15 min, avant d'ouvrir le corrigé. Chacun mélange plusieurs idées du doc.*

### Problème 1. Concevoir un coaxial

On veut un câble de 75 Ω.
1. Quel rapport \(b/a\) faut-il avec de l'air (\(\varepsilon_r = 1\)) ? Avec du polyéthylène (\(\varepsilon_r = 2{,}25\)) ?
2. Pour le câble à air, calcule \(C\) par mètre, puis vérifie \(Z_0\) avec \(Z_0 = 1/(Cv)\).
3. Un collègue propose de diviser \(a\) et \(b\) par 2 pour gagner de la place. Que deviennent \(Z_0\), \(v\), et les pertes \(R\) ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\ln(b/a) = Z_0\sqrt{\varepsilon_r}/60\). Air : \(75/60 = 1{,}25\), \(b/a = e^{1{,}25} \approx 3{,}49\). Polyéthylène : \(75 \times 1{,}5/60 = 1{,}875\), \(b/a \approx 6{,}5\).
2. \(C = 2\pi\varepsilon_0/1{,}25 \approx 5{,}56\cdot10^{-11}/1{,}25 \approx 44{,}5\) pF/m. \(Z_0 = 1/(Cc) = 1/(44{,}5\cdot10^{-12} \times 3\cdot10^8) \approx 75\ \Omega\). ✓
3. \(Z_0\) et \(v\) ne changent pas (même rapport, même isolant). Mais les conducteurs sont plus fins : la résistance linéique \(R\) augmente (à section plus petite, plus de résistance), donc \(\alpha \approx R/(2Z_0)\) augmente : **plus de pertes**. C'est pour cela que les câbles basses pertes sont gros.
:::

### Problème 2. Les échos sur une ligne ouverte

Générateur échelon \(e = 4\) V, \(Z_g = 150\ \Omega\) ; 2 m de câble 50 Ω, \(v = 2\cdot10^8\) m/s ; bout ouvert.
1. Temps de vol \(\tau\) ? Tension lancée \(V_1\) ? Coefficients \(\Gamma_t\) et \(\Gamma_g\) ?
2. Tension au bout ouvert après chaque arrivée. Vers quoi tend-elle, et pourquoi physiquement ?
3. À quel instant la tension au bout dépasse-t-elle 3,9 V pour la première fois ?
4. Que verrait-on avec \(Z_g = 50\ \Omega\) ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\tau = 2/(2\cdot10^8) = 10\) ns. \(V_1 = 4 \times 50/200 = 1\) V. \(\Gamma_t = +1\) (ouvert), \(\Gamma_g = (150 - 50)/200 = 0{,}5\).
2. Après la \(n\)-ième arrivée (instant \((2n - 1)\tau\)) : \(V = 4(1 - 0{,}5^n)\) : 2 ; 3 ; 3,5 ; 3,75… → 4 V. En régime continu, circuit ouvert : aucun courant, aucune chute dans \(Z_g\), donc \(V = e\).
3. \(4(1 - 0{,}5^n) > 3{,}9 \iff 0{,}5^n < 0{,}025 \iff n \ge 6\) (\(0{,}5^5 = 0{,}031\), \(0{,}5^6 = 0{,}016\)). Instant \(11\tau = 110\) ns.
4. \(\Gamma_g = 0\) : \(V_1 = 2\) V, la tension au bout passe à 4 V dès \(\tau\) et y reste ; le retour est absorbé par le générateur. Un générateur adapté « tue » les allers-retours.
:::

### Problème 3. Localiser un défaut

On envoie un échelon dans un câble de 50 Ω (\(v = 2\cdot10^8\) m/s), générateur adapté, terminé par 50 Ω. On voit à l'entrée un petit **creux** qui revient 40 ns après le front, puis plus rien.
1. À quelle distance est le défaut ?
2. Son impédance est-elle plus grande ou plus petite que 50 Ω ? Donne un défaut physique plausible.
3. Pourquoi ne voit-on pas d'écho de la charge du bout ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(d = v\,t_e/2 = 2\cdot10^8 \times 40\cdot10^{-9}/2 = 4\) m.
2. Creux = écho négatif : \(\Gamma < 0\), donc \(Z_{défaut} < Z_0\). Par exemple un câble écrasé (conducteurs rapprochés : \(b/a\) plus petit, \(Z_0\) local plus petit) ou de l'humidité (\(\varepsilon_r\) plus grand, \(Z_0\) plus petit).
3. La charge vaut \(Z_0\) : \(\Gamma_t = 0\), pas d'écho. (Le défaut renvoie une petite partie, le reste continue et est absorbé.)
:::

### Problème 4. Retrouver une charge inconnue avec les ondes stationnaires

Sur une ligne 50 Ω sans pertes, on mesure ROS = 3, une longueur d'onde dans la ligne de 40 cm, et un premier minimum de tension à 12 cm de la charge.
1. Calcule \(|\Gamma|\) et l'impédance ramenée au minimum.
2. Trouve la phase de \(\Gamma\) à la charge, puis \(Z_t\).
3. Vérifie ton résultat en recalculant \(|\Gamma|\) à partir de \(Z_t\).

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(|\Gamma| = (3 - 1)/(3 + 1) = 0{,}5\). Au minimum, \(Z = Z_0/\text{ROS} = 50/3 \approx 16{,}7\ \Omega\) (réel).
2. Au minimum, \(\Gamma e^{-2i\beta s} = -|\Gamma|\), soit \(\arg\Gamma = \pi + 2\beta s\). \(2\beta s = 2 \times 2\pi \times 12/40 = 1{,}2\pi\) (216°), donc \(\arg\Gamma = 396° \equiv 36°\). \(\Gamma = 0{,}5\,e^{i\,36°} \approx 0{,}405 + 0{,}294\,i\).
\(z_t = (1 + \Gamma)/(1 - \Gamma) \approx 1{,}70 + 1{,}33\,i\), donc \(Z_t \approx 85 + 67\,i\ \Omega\) : résistance plus une partie inductive.
3. \((Z_t - 50)/(Z_t + 50) = (35 + 67i)/(135 + 67i)\) : modules 75,2 et 150,5, rapport 0,50. ✓
:::

### Problème 5. Le quart d'onde n'adapte qu'à une fréquence

On adapte une charge de 100 Ω à une ligne 50 Ω par un tronçon quart d'onde à 1 GHz, isolant \(\varepsilon_r = 2{,}25\).
1. Impédance et longueur du tronçon ?
2. À 1,5 GHz, que voit-on à l'entrée du tronçon ? Quelle fraction de la puissance est réfléchie ?
3. Qu'en conclure pour un signal à large bande ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(Z_1 = \sqrt{50 \times 100} \approx 70{,}7\ \Omega\). \(\lambda = v/f = 2\cdot10^8/10^9 = 20\) cm, longueur 5 cm.
2. À 1,5 GHz, la longueur électrique devient \(\beta s = 90° \times 1{,}5 = 135°\), \(\tan 135° = -1\). \(Z = 70{,}7\,(100 - 70{,}7i)/(70{,}7 - 100i) \approx 66{,}7 + 23{,}6\,i\ \Omega\). \(\Gamma = (16{,}7 + 23{,}6i)/(116{,}7 + 23{,}6i)\), \(|\Gamma| \approx 0{,}24\), puissance réfléchie \(\approx 5{,}9\) %.
3. L'adaptation par quart d'onde est **sélective en fréquence**. Pour une large bande, il faut plusieurs tronçons en cascade (ou une transition progressive).
:::

### Problème 6. Un fil court à haute fréquence est une bobine

Un bout de ligne 50 Ω (\(v = 2\cdot10^8\) m/s) de 1 cm, en court-circuit, à 1 GHz.
1. Calcule exactement son impédance d'entrée, puis l'inductance équivalente.
2. Compare à \(L\,s\) avec \(L = 250\) nH/m. D'où vient le petit écart ?
3. Quelle longueur donnerait un **circuit ouvert** à 1 GHz ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\beta s = 2\pi f s/v = 2\pi \times 10^9 \times 0{,}01/(2\cdot10^8) \approx 0{,}314\) rad, \(\tan 0{,}314 \approx 0{,}325\). \(Z = i \times 50 \times 0{,}325 \approx 16{,}2\,i\ \Omega\). \(L_{eq} = 16{,}2/(2\pi\cdot10^9) \approx 2{,}58\) nH.
2. \(L\,s = 250\cdot10^{-9} \times 0{,}01 = 2{,}5\) nH. L'écart (3 %) vient de \(\tan x \approx x + x^3/3\) : le modèle « bobine » est le premier ordre ; la ligne le corrige quand \(s\) n'est plus très petit devant \(\lambda\).
3. Court-circuit vu comme ouvert quand \(s = \lambda/4 = 5\) cm.
:::

### Problème 7. Les pertes cachent la désadaptation

Une charge de 100 Ω au bout d'un long câble 50 Ω qui perd 2 dB de puissance à l'aller.
1. ROS sur la charge ?
2. \(|\Gamma|\) et ROS mesurés à l'entrée ?
3. Quelle fraction de la puissance envoyée arrive dans la charge ? Quelle fraction revient à l'entrée ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\Gamma_t = 1/3\), ROS = 2.
2. 2 dB en puissance = facteur \(10^{-0{,}2} \approx 0{,}631\) ; en amplitude, \(10^{-0{,}1} \approx 0{,}794\) à l'aller et autant au retour. \(|\Gamma_{entrée}| = (1/3) \times 0{,}631 \approx 0{,}21\), ROS \(= 1{,}21/0{,}79 \approx 1{,}53\). La ligne paraît bien mieux adaptée qu'elle ne l'est.
3. Arrive sur la charge : 63,1 % ; elle en absorbe 8/9 : ≈ 56 %. Réfléchi : 63,1 %/9 ≈ 7 %, qui perd encore 2 dB au retour : ≈ 4,4 % revient à l'entrée (\(= 0{,}21^2\), cohérent). Le reste (≈ 40 %) a chauffé le câble.
:::

### Problème 8. Un résonateur demi-onde

Un résonateur coplanaire ouvert aux deux bouts, de longueur 10 mm, sur silicium (\(\varepsilon_r = 11{,}7\)). Pour une ligne coplanaire, on prend la permittivité effective \(\varepsilon_{eff} \approx (\varepsilon_r + 1)/2\) (moitié du champ dans le silicium, moitié dans l'air).
1. Vitesse et fréquence fondamentale ?
2. Fréquences des deux modes suivants ?
3. Même ligne, mais court-circuitée à un bout : fondamental ?

:::corrige Corrigé (à ouvrir après avoir cherché)
1. \(\varepsilon_{eff} = 6{,}35\), \(v = c/\sqrt{6{,}35} \approx 1{,}19\cdot10^8\) m/s. \(f_1 = v/(2\ell) = 1{,}19\cdot10^8/0{,}02 \approx 5{,}95\) GHz.
2. \(f_n = n f_1\) : 11,9 GHz et 17,8 GHz.
3. Quart d'onde : \(f_1 = v/(4\ell) \approx 2{,}98\) GHz (puis \(3f_1\), \(5f_1\)…).
:::

## 11. Derniers retranchements

*Chaque question demande un raisonnement, pas un souvenir. Écris ta justification avant de cliquer.*

:::qcm Lignes : questions profondes
1. On double \(a\) et \(b\) d'un coaxial (même isolant). Que deviennent \(Z_0\) et \(v\) ?
a) \(Z_0\) double, \(v\) inchangée
b) \(Z_0\) et \(v\) inchangés
c) \(Z_0\) inchangé, \(v\) double
d) les deux doublent
= b · \(Z_0\) dépend de \(\ln(b/a)\), \(v\) de l'isolant seulement.
2. On remplace l'air d'un coaxial par un isolant \(\varepsilon_r = 4\), géométrie identique.
a) \(Z_0\) et \(v\) divisés par 2
b) \(Z_0\) divisé par 4, \(v\) divisée par 2
c) \(Z_0\) inchangé, \(v\) divisée par 2
d) \(Z_0\) multiplié par 2
= a · \(Z_0 \propto 1/\sqrt{\varepsilon_r}\) et \(v = c/\sqrt{\varepsilon_r}\).
3. Juste après avoir appliqué un échelon, le générateur voit…
a) la charge \(Z_t\)
b) \(Z_0\), quelle que soit la charge
c) un court-circuit
d) \(Z_0 + Z_t\)
= b · L'onde ne sait pas encore ce qu'il y a au bout : avant \(2\tau\), seule la ligne compte.
4. Ligne sans pertes de longueur \(\lambda/4\) terminée par un court-circuit, vue de l'entrée :
a) un court-circuit
b) un circuit ouvert
c) \(Z_0\)
d) une bobine d'inductance \(L\lambda/4\)
= b · \(Z = Z_0^2/Z_t\) avec \(Z_t = 0\) : infini.
5. Une charge de 25 Ω sur une ligne de 50 Ω. Où est le minimum de tension le plus proche de la charge ?
a) sur la charge
b) à \(\lambda/4\) de la charge
c) à \(\lambda/2\) de la charge
d) il n'y a pas de minimum
= a · \(Z_t < Z_0\) réel : \(\Gamma = -1/3\), les ondes se retranchent sur la charge.
6. 25 % de la puissance est réfléchie. Le ROS vaut :
a) 1,25
b) 2
c) 3
d) 4
= c · \(|\Gamma|^2 = 0{,}25\), \(|\Gamma| = 0{,}5\), ROS \(= 1{,}5/0{,}5 = 3\).
7. Une charge purement capacitive au bout d'une ligne sans pertes :
a) absorbe une partie de la puissance
b) ne réfléchit rien
c) réfléchit tout : \(|\Gamma| = 1\), minima de tension nuls
d) donne ROS = 1
= c · Une réactance pure ne dissipe rien : tout repart, seule la phase change, ROS infini.
8. Ligne 50 Ω raccordée à une ligne 75 Ω. Tension transmise dans la ligne 75 Ω, pour 1 V incident ?
a) 0,8 V
b) 1 V
c) 1,2 V
d) 0,2 V
= c · \(\Gamma = 25/125 = 0{,}2\), tension transmise \(1 + \Gamma = 1{,}2\) V. Pas de paradoxe : puissance transmise \(1{,}2^2/75 = 0{,}96 \times (1/50)\).
9. Charge adaptée (\(Z_t = Z_0\)), générateur non adapté, régime sinusoïdal établi :
a) ondes stationnaires dues au générateur
b) pas d'onde réfléchie, pas d'onde stationnaire
c) ROS égal à \(Z_g/Z_0\)
d) la puissance ne peut pas arriver
= b · Rien ne repart de la charge : il n'y a rien à réfléchir sur le générateur.
10. Dans une onde progressive sur une ligne sans pertes, par unité de longueur :
a) l'énergie électrique est le double de la magnétique
b) les deux énergies sont égales
c) toute l'énergie est électrique
d) cela dépend de \(Z_0\)
= b · \(\tfrac12 LI^2 = \tfrac12 L V^2/Z_0^2 = \tfrac12 CV^2\).
11. Sur une ligne à pertes, on mesure le ROS loin de la charge. Il est…
a) égal au ROS sur la charge
b) plus grand
c) plus petit
d) toujours égal à 1
= c · \(|\Gamma|\) décroît en \(e^{-2\alpha s}\) : les pertes masquent la désadaptation.
12. Si \(R/L = G/C\) (Heaviside) :
a) la ligne n'a pas de pertes
b) l'atténuation et la vitesse ne dépendent pas de la fréquence
c) \(Z_0\) devient infini
d) le signal se déforme plus
= b · \(\gamma = \sqrt{LC}(R/L + i\omega)\) : \(\alpha = \sqrt{RG}\) et \(v = 1/\sqrt{LC}\) constants.
13. Un câble de 100 m transporte un signal de 10 kHz (\(v = 2\cdot10^8\) m/s).
a) il faut le traiter comme une ligne : il est long
b) l'ARQS suffit : \(\lambda = 20\) km \(\gg\) 100 m
c) c'est un guide d'onde
d) on ne peut pas savoir sans \(Z_0\)
= b · On compare \(\ell\) à \(\lambda\), pas à une longueur « habituelle ».
14. Un bout de ligne ouvert, beaucoup plus court que \(\lambda\), se comporte comme…
a) une bobine
b) un condensateur de capacité \(C\times\) longueur
c) un court-circuit
d) une résistance \(Z_0\)
= b · \(Z = -iZ_0/\tan\beta s \approx 1/(i\omega C s)\).
15. Un écho **positif** revient 30 ns après le front (\(v = 2\cdot10^8\) m/s). Le défaut est…
a) à 6 m, d'impédance plus grande que \(Z_0\)
b) à 3 m, d'impédance plus grande que \(Z_0\)
c) à 3 m, d'impédance plus petite que \(Z_0\)
d) à 6 m, d'impédance plus petite
= b · \(d = v t/2 = 3\) m ; écho positif : \(\Gamma > 0\), \(Z_{défaut} > Z_0\).
:::
