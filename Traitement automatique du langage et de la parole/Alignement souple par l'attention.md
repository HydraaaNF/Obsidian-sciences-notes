#talp-1

# Interprétation

Le [[Mécanisme d'attention]] ne sert pas seulement à résumer l'entrée : il fournit un alignement entre les mots produits et les mots source. À chaque pas $t$, pour le mot généré, le décodeur porte un poids sur chacun des $N$ mots de la phrase d'entrée, et la suite de ces vecteurs dessine, ligne après ligne, une carte des correspondances entre les deux phrases.

- Les poids sont normalisés sur les mots source, $\sum_{i=1}^{N} a_{t,i} = 1$ : chaque mot produit répartit son attention sur toute la phrase d'entrée, et non sur un seul mot.
- L'alignement est appris en même temps que la traduction, jamais annoté : aucune paire de mots alignés n'est fournie au système.
- L'alignement est souple : un mot produit ne désigne pas un unique mot source, il pondère l'ensemble des mots source.

C'est la variable cachée des [[Modèles IBM de traduction]], à nouveau. Dans ces modèles, l'apprentissage partait d'un corpus parallèle aligné phrase à phrase, et l'alignement mot à mot, que le corpus ne fournit pas, était latent et estimé par espérance-maximisation sur les paires de phrases ; ces alignements servent ensuite à l'[[Extraction des paires de phrases|extraction des paires de phrases]]. Ici l'alignement reste latent, mais il est produit par le réseau et appris de bout en bout avec la traduction.

Le masque de Weaver, qui regardait un mot à travers une fenêtre de $N$ mots de chaque côté, s'étend à la phrase entière : la fenêtre n'est plus locale, c'est toute la phrase d'entrée, parcourue par des poids appris.

# Exemple

Sur une traduction de l'anglais vers le français, la carte d'attention se lit comme une matrice : une ligne par mot produit, une colonne par mot source, une intensité par case.

Pour un mot produit donné, l'intensité est forte sur le mot source qui lui correspond et faible sur les autres, ce qui fait apparaître l'alignement des deux phrases sans qu'il ait été fourni. Comme le vecteur de poids change d'une ligne à l'autre, le contexte transmis au décodeur n'est pas le même à chaque pas de la génération.
