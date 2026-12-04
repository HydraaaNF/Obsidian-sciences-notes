#talp-1

# Définition

La symétrisation combine les alignements obtenus dans les deux sens de traduction pour produire un alignement unique entre les mots d'une paire de phrases.

# Interprétation

Les [[Modèles IBM de traduction]] sont un-vers-plusieurs : chaque mot source reçoit un mot cible et un seul, alors qu'un mot cible peut recevoir plusieurs mots source. Lancer le modèle dans le sens anglais vers espagnol puis dans le sens espagnol vers anglais donne donc deux alignements un-vers-plusieurs différents, et c'est leur fusion qui rétablit les liens manquants de part et d'autre.

# Algorithme

1. Aligner la paire de phrases dans les deux sens.
2. Intersection : ne retenir que les liens présents dans les deux alignements.
3. Union : retenir tous les liens présents dans au moins un des deux alignements.
4. Croissance depuis l'intersection : partir des liens de l'intersection et y ajouter les liens de l'union qui touchent un lien déjà retenu, c'est-à-dire ses voisins dans la matrice d'alignement.

# Exemple

Sur la paire « Mary did not slap the green witch » et « María no daba una bofetada a la bruja verde », les deux alignements directionnels se recouvrent partiellement. La matrice ci-dessous reprend les liens des deux sens : les liens d'intersection (●) sont retenus d'emblée, les liens présents seulement dans l'union (○) sont ajoutés par croissance depuis l'intersection.

| | María | no | daba | una | bofetada | a | la | bruja | verde |
|---|---|---|---|---|---|---|---|---|---|
| Mary | ● | | | | | | | | |
| did | | ○ | | | | ○ | | | |
| not | | ● | | | | | | | |
| slap | | | ○ | ○ | ● | | | | |
| the | | | | | | | ● | | |
| green | | | | | | | | | ● |
| witch | | | | | | | | ● | |

La croissance ajoute ainsi les liens voisins de l'intersection : « did » vers « no » et « a », « slap » vers « daba » et « una ». Elle ne crée aucun lien hors de l'union, donc aucun lien qu'aucun des deux sens n'a proposé.

# Remarque

- L'intersection est fiable mais trop pauvre : elle ne retient que les liens confirmés par les deux sens, et laisse de côté des correspondances correctes qu'un seul sens a trouvées, notamment pour les expressions multi-mots.
- L'union apporte davantage de liens mais du bruit : elle accueille aussi des liens qu'un seul sens a proposés à tort.
- La croissance depuis l'intersection arbitre entre les deux : elle conserve la fiabilité de l'intersection et récupère une partie du rappel de l'union.
- L'alignement symétrisé n'est plus une fonction d'un mot vers un autre : plusieurs liens peuvent partir d'un même mot. La [[Paire de phrases consistante avec un alignement de mots|consistance d'une paire de phrases]] se lit directement sur ces liens, et c'est sur eux que repose l'[[Extraction des paires de phrases|extraction des paires de phrases]].
