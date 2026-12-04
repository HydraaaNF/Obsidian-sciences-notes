#talp-1

# Modèle

Les modèles IBM décrivent la traduction comme un [[Modèle du canal bruité|canal bruité]] génératif : la phrase cible $c$ engendre la phrase source $s$. Chaque mot source est aligné avec exactement un mot cible, ou avec un mot vide (NULL).

# Propriétés

Le modèle 1 ne retient que la traduction lexicale :

- paramètres $t(s \mid c)$ pour chaque paire de mots des deux vocabulaires ;
- tous les alignements sont équiprobables : l'ordre des mots est ignoré ;
- la vraisemblance est concave, l'[[Algorithme d'espérance-maximisation|algorithme EM]] atteint son maximum global.

Le modèle 2 ajoute des probabilités d'alignement fondées sur les positions des mots.

Le modèle 3 ajoute la fertilité, c'est-à-dire le nombre de mots sources qu'un mot cible engendre, ainsi que l'insertion de mots alignés avec NULL.

Le modèle 4 introduit le [[Modèle de réordonnancement|réordonnancement]] relatif : la position d'un mot dépend de celle du mot précédent, avec des classes de mots.

Le modèle 5 corrige la déficience des modèles 3 et 4, qui gaspillent de la probabilité sur des alignements impossibles, par exemple deux mots à la même position.

# Interprétation

En pratique, on enchaîne quelques itérations de l'[[Estimation d'une table de traduction par espérance-maximisation|estimation par espérance-maximisation]] pour chaque modèle, chacune initialisant le suivant, jusqu'à Giza++.

# Remarque

L'alignement des modèles IBM est rigide, un mot source recevant un unique mot cible ; l'[[Alignement souple par l'attention]] relâche cette contrainte : chaque mot cible répartit son poids d'attention sur l'ensemble des mots sources.
