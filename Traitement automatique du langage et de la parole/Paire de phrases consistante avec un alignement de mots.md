#talp-1

# Définition

Une paire de phrases associe un segment de la phrase source et un segment de la phrase cible. Elle est **consistante** avec l'alignement de mots si aucun mot qu'elle contient n'est aligné avec un mot situé hors de la paire : aucun mot du segment source n'est aligné avec un mot cible extérieur au segment cible, et aucun mot du segment cible n'est aligné avec un mot source extérieur au segment source.

# Propriétés

L'[[Extraction des paires de phrases|extraction]] retient toute paire consistante et énumère ces paires de la plus courte à la plus longue.

# Exemple

Sur la paire « María no daba una bofetada a la bruja verde » et « Mary did not slap the green witch », les paires consistantes les plus courtes, données dans l'ordre source puis cible, sont :

- (María, Mary)
- (no, did not)
- (daba una bofetada, slap)
- (a la, the)
- (bruja, witch)
- (verde, green)

La consistance se lit sur l'alignement produit par la [[Symétrisation des alignements de mots|symétrisation des alignements de mots]] : un mot lié à plusieurs mots de l'autre langue n'empêche pas la paire d'être consistante dès lors que tous ces mots restent dans la paire, comme le montre la paire (daba una bofetada, slap).
