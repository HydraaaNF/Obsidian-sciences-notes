#ml-2

# Définition

La **compression mu-law** est une loi de compression logarithmique appliquée à chaque échantillon d'un signal audio (voir [[Audio numérique]]) avant sa quantification : elle étire les faibles amplitudes et comprime les fortes, de sorte que les niveaux de quantification ne sont pas répartis uniformément en amplitude.

Pour un échantillon $x \in [-1, 1]$, la valeur compressée est

$$y = \operatorname{sgn}(x)\,\frac{\ln(1+\mu|x|)}{\ln(1+\mu)}$$

avec $\mu = 255$ et

$$\operatorname{sgn}(x) =
\begin{cases}
-1 & \text{si } x < 0 \\
0 & \text{si } x = 0 \\
1 & \text{si } x > 0
\end{cases}$$

La sortie est impaire et normalisée : $y(-1) = -1$, $y(0) = 0$, $y(1) = 1$, et $y$ reste dans $[-1, 1]$.

La valeur compressée est ensuite arrondie sur une grille de $256$ niveaux, numérotés de $0$ à $255$ : chaque échantillon devient un code entier de $8$ bits, traité comme une classe par un modèle de génération audio.

# Propriétés

- $y$ est impaire et strictement croissante sur $[-1, 1]$ ;
- la pente est maximale en $0$ et décroît quand $|x|$ augmente : la grille est fine autour de zéro et grossière près des bornes ;
- pour $|x|$ petit, $\ln(1+\mu|x|) \approx \mu|x|$, donc $y \approx \frac{\mu}{\ln(1+\mu)}\,x$ : les faibles amplitudes sont amplifiées d'un facteur voisin de $46$ ;
- les $256$ niveaux se codent sur $8$ bits, puisque $2^8 = 256$.

Tracée pour $x \in [-1, 1]$, la courbe de $y$ a la forme d'un S : raide au voisinage de zéro, presque plate près des bornes, où elle atteint exactement $-1$ et $1$.

```chart
type: line
labels: ["-1.00", "-0.98", "-0.96", "-0.94", "-0.92", "-0.90", "-0.88", "-0.86", "-0.84", "-0.82", "-0.80", "-0.78", "-0.76", "-0.74", "-0.72", "-0.70", "-0.68", "-0.66", "-0.64", "-0.62", "-0.60", "-0.58", "-0.56", "-0.54", "-0.52", "-0.50", "-0.48", "-0.46", "-0.44", "-0.42", "-0.40", "-0.38", "-0.36", "-0.34", "-0.32", "-0.30", "-0.28", "-0.26", "-0.24", "-0.22", "-0.20", "-0.18", "-0.16", "-0.14", "-0.12", "-0.10", "-0.08", "-0.06", "-0.04", "-0.02", "0.00", "0.02", "0.04", "0.06", "0.08", "0.10", "0.12", "0.14", "0.16", "0.18", "0.20", "0.22", "0.24", "0.26", "0.28", "0.30", "0.32", "0.34", "0.36", "0.38", "0.40", "0.42", "0.44", "0.46", "0.48", "0.50", "0.52", "0.54", "0.56", "0.58", "0.60", "0.62", "0.64", "0.66", "0.68", "0.70", "0.72", "0.74", "0.76", "0.78", "0.80", "0.82", "0.84", "0.86", "0.88", "0.90", "0.92", "0.94", "0.96", "0.98", "1.00"]
series:
  - title: "y(x) pour mu = 255"
    data: [-1.000, -0.996, -0.993, -0.989, -0.985, -0.981, -0.977, -0.973, -0.969, -0.964, -0.960, -0.955, -0.951, -0.946, -0.941, -0.936, -0.931, -0.925, -0.920, -0.914, -0.908, -0.902, -0.896, -0.889, -0.883, -0.876, -0.868, -0.861, -0.853, -0.845, -0.836, -0.827, -0.817, -0.807, -0.796, -0.785, -0.772, -0.759, -0.745, -0.729, -0.713, -0.694, -0.673, -0.650, -0.623, -0.591, -0.552, -0.503, -0.436, -0.326, 0.000, 0.326, 0.436, 0.503, 0.552, 0.591, 0.623, 0.650, 0.673, 0.694, 0.713, 0.729, 0.745, 0.759, 0.772, 0.785, 0.796, 0.807, 0.817, 0.827, 0.836, 0.845, 0.853, 0.861, 0.868, 0.876, 0.883, 0.889, 0.896, 0.902, 0.908, 0.914, 0.920, 0.925, 0.931, 0.936, 0.941, 0.946, 0.951, 0.955, 0.960, 0.964, 0.969, 0.973, 0.977, 0.981, 0.985, 0.989, 0.993, 0.996, 1.000]
    pointRadius: 0
    borderWidth: 2
yMin: -1
yMax: 1
```

Sur ce tracé pour $\mu = 255$, la pente vaut $46$ en $x = 0$ et $0{,}18$ en $x = \pm 1$ : leur rapport, $1 + \mu = 256$, mesure la compression d'une extrémité à l'autre.

# Interprétation

Le choix de $\mu = 255$ fixe à $256$ le nombre de codes, donc à $8$ bits la résolution du signal compressé. Chaque code couvre une bande d'amplitude étroite au voisinage de zéro et une bande large au voisinage des maxima : les passages faibles gardent du détail, les passages forts sont décrits plus grossièrement.

Cette réduction du nombre de valeurs possibles rend l'audio prédictible par un modèle autorégressif discret : au lieu d'une amplitude réelle, chaque position prend l'un des $256$ codes, et le réseau apprend une distribution de probabilités sur ces codes lors de l'[[Entraînement de WaveNet]].

# Exemple

Un signal sinusoïdal échantillonné sur un peu plus d'une période illustre les deux étapes.

- Avant arrondi, le signal est tracé en points aux instants d'échantillonnage ; il est qualifié de « continu » parce que ses valeurs ne sont pas encore arrondies, bien qu'il soit déjà échantillonné.
- Après compression mu-law et arrondi, les ordonnées deviennent des codes de $0$ à $255$ : les sommets de la sinusoïde s'aplatissent sur quelques codes voisins, alors que les passages par zéro restent raides.

Pour $\mu = 255$, quelques valeurs :

- $x = 0{,}01$ donne $y \approx 0{,}228$, code $157$ ;
- $x = 0{,}1$ donne $y \approx 0{,}591$, code $203$ ;
- $x = 0{,}5$ donne $y \approx 0{,}876$, code $239$ ;
- $x = 1$ donne $y = 1$, code $255$.

Une amplitude de $1\,\%$ de la pleine échelle occupe déjà le code $157$, à $29$ crans au-dessus du code médian $128$ : l'échelle est bien dilatée au voisinage de zéro.

# Remarque

La forme de la loi est parfois écrite avec un $+1$, une division par $2$ et un facteur $\mu$ supplémentaire :

$$y = \frac{1}{2}\left(\operatorname{sgn}(x)\,\frac{\ln(1+\mu|x|)}{\ln(1+\mu)} + 1\right) \times \mu$$

Cette écriture n'est plus impaire : elle étale la sortie sur $[0, \mu]$ au lieu de la garder normalisée dans $[-1, 1]$. Avec $\mu = 255$, elle vaut $\left(\frac{\operatorname{sgn}(x)\ln(1+\mu|x|)}{\ln(1+\mu)} + 1\right) \times \frac{255}{2}$, c'est-à-dire exactement la valeur du code avant arrondi : la conversion en codes qu'elle opère est donc juste. Son défaut est de lier le facteur d'échelle au paramètre $\mu$ plutôt qu'au nombre de codes.

La forme correcte de la loi est celle de la définition ; le passage aux codes entiers de $0$ à $255$ est une étape d'arrondi distincte, qui s'écrit $c = \operatorname{round}\left((y+1) \times \frac{255}{2}\right)$.
