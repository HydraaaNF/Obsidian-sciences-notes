#talp-1

# Modèle

Le modèle de réordonnancement, ou modèle de distorsion, traite les changements d'ordre des mots entre la phrase source et la phrase cible. Ces changements se répartissent sur deux niveaux :

- à l'intérieur d'un segment, l'ordre est appris avec le segment lui-même ($chat\ sauvage \rightarrow wild\ cat$) ;
- entre segments, l'ordre est modélisé par le modèle de réordonnancement, qui attribue une probabilité à la suite des segments.

Dans la factorisation du [[Modèle du canal bruité]], ce modèle porte la probabilité de la segmentation, qui pondère le produit des probabilités de traduction des segments.

# Interprétation

Le décodage parcourt la phrase de gauche à droite et peut différer la traduction d'un segment : il n'est pas tenu de traduire un segment dès qu'il le rencontre. La portée du saut, c'est-à-dire le décalage maximal autorisé entre la position attendue et la position choisie, est un paramètre de l'algorithme.

Le score du réordonnancement se fixe de deux manières :

- score fixe, fonction de la distance du saut ;
- score appris sur les alignements du corpus, calculé sur les étiquettes morphosyntaxiques des mots.

Le but est de s'approcher des [[Modèles IBM de traduction|modèles d'alignement]] sans explosion combinatoire.

# Remarque

Avec un réordonnancement libre, le [[Décodage d'une traduction statistique|décodage]] est NP-complet : borner la portée des sauts est ce qui maintient la recherche praticable.
