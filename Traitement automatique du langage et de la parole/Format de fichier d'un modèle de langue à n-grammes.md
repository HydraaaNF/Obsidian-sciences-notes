#talp-1
# Définition

Un [[Modèle de langue à n-grammes|modèle de langue à $n$-grammes]] se conserve dans un fichier texte au format SRILM, où chaque ligne décrit un $n$-gramme par trois champs :

- la probabilité du $n$-gramme, écrite en logarithme décimal ;
- le $n$-gramme lui-même, ses mots séparés par des espaces ;
- le poids de back-off associé, lui aussi en logarithme décimal.

Le fichier contient les $n$-grammes de tous les ordres, du mot isolé jusqu'à l'ordre maximal du modèle.

# Interprétation

Écrire les probabilités en logarithme décimal rend le calcul additif : le produit des probabilités d'une phrase devient une somme des valeurs du fichier, ce qui remplace les multiplications par des additions et évite l'écrasement à zéro des probabilités très petites.

La valeur stockée se relit directement comme une puissance de dix :

- $-3{,}838601$ correspond à $10^{-3{,}838601} \approx 1{,}45 \times 10^{-4}$ ;
- $-0{,}4556777$ correspond à $10^{-0{,}4556777} \approx 0{,}35$.

L'écart entre ces deux ordres de grandeur montre pourquoi le passage au logarithme est nécessaire dès que la phrase s'allonge.

# Exemple

Extrait d'un modèle de back-off, un $n$-gramme par ligne :

| $\log_{10} \mathbb{P}$ | $n$-gramme | $\log_{10}$ poids de back-off |
| --- | --- | --- |
| -3.838601 | merci | -2.072343 |
| -2.046351 | merci au | -0.8129876 |
| -2.069833 | merci aussi | -0.8884156 |
| -2.480007 | merci aux | -0.1550518 |
| -0.4556777 | merci beaucoup | -1.724925 |
| -2.734632 | merci beaucoup au | -0.2044758 |
| -2.232605 | merci beaucoup d' | -1.107634 |
| -1.841399 | merci beaucoup de | -0.798173 |
| -2.232605 | merci beaucoup et | -0.2287284 |
| -3.016443 | merci beaucoup madame | 0.03154036 |
| -2.346549 | merci beaucoup monsieur | 0.07918119 |
| -1.118662 | merci beaucoup pour | -0.739033 |

Les entrées les plus longues comptent trois mots, ce qui correspond à un modèle d'ordre trois, dont l'historique maximal est un bigramme.

# Remarque

La troisième colonne n'est pas une probabilité mais un facteur multiplicatif appliqué à la distribution d'ordre inférieur lors d'un recul, comme le définit le [[Modèle de back-off de Katz]]. Certaines de ses valeurs sont positives, par exemple $0{,}03154036$ et $0{,}07918119$ : un logarithme de probabilité, lui, serait toujours négatif ou nul, puisqu'une probabilité appartient à $[0, 1]$.
