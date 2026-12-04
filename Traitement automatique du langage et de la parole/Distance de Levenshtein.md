#talp-1

# Définition

La distance de Levenshtein, ou distance d'édition, entre deux chaînes de caractères est le nombre minimal d'opérations élémentaires nécessaires pour transformer l'une en l'autre :
- insérer un caractère ;
- supprimer un caractère ;
- substituer un caractère par un autre.

Chaque opération coûte $1$. C'est une [[Mesures de similarité et de distance|mesure de distance]] entre chaînes, dont le [[Taux d'erreur de mots]] normalise le coût par la longueur de la référence.

# Algorithme

Le calcul est un algorithme de programmation dynamique : on remplit un tableau dont la cellule $D(i,j)$ contient la distance entre le préfixe de longueur $i$ de la première chaîne et le préfixe de longueur $j$ de la seconde. La récurrence est la même que celle du DTW, seuls les coûts diffèrent.

$$D(i,j) = \min\left(D(i-1,j) + 1,\; D(i,j-1) + 1,\; D(i-1,j-1) + \mathbf{1}_{a_i \neq b_j}\right)$$

Les deux premières lignes et colonnes sont initialisées par les indices eux-mêmes :

$$D(i,0) = i$$

$$D(0,j) = j$$

```
pour i de 0 à n : D[i][0] ← i
pour j de 0 à m : D[0][j] ← j
pour i de 1 à n :
    pour j de 1 à m :
        D[i][j] ← min(D[i-1][j] + 1,
                     D[i][j-1] + 1,
                     D[i-1][j-1] + (1 si a_i ≠ b_j sinon 0))
```

# Interprétation

Chaque cellule ne dépend que de trois prédécesseurs :
- la cellule du haut, qui correspond à la suppression du $i$-ième caractère de la première chaîne ;
- la cellule de gauche, qui correspond à l'insertion du $j$-ième caractère de la seconde chaîne ;
- la cellule diagonale en haut à gauche, qui correspond à une substitution si les deux caractères diffèrent et à une correspondance gratuite s'ils coïncident.

Le parcours qui remonte du coin inférieur droit vers le coin supérieur gauche en suivant ces trois dépendances reconstitue un alignement optimal des deux chaînes : une diagonale qui traverse des caractères égaux marque une correspondance, un pas vertical une suppression, un pas horizontal une insertion. Aucun autre voisin n'intervient dans le calcul.

# Exemple

Pour $L(\text{chiens}, \text{niche}) = 5$, les lignes portent la chaîne « niche » et les colonnes la chaîne « chiens ». Le tableau rempli, avec sa ligne et sa colonne d'indices :

|   |   | C | H | I | E | N | S |
|---|---|---|---|---|---|---|---|
|   | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| N | 1 | 1 | 2 | 3 | 4 | 4 | 5 |
| I | 2 | 2 | 2 | 2 | 3 | 4 | 5 |
| C | 3 | 2 | 3 | 3 | 3 | 4 | 5 |
| H | 4 | 3 | 2 | 3 | 4 | 4 | 5 |
| E | 5 | 4 | 3 | 3 | 3 | 4 | 5 |

La valeur finale, en bas à droite, vaut $5$. Le chemin optimal passe par les cellules où les caractères coïncident ($C$ avec $C$, $H$ avec $H$) et emprunte ailleurs les pas verticaux et horizontaux correspondant aux insertions et suppressions.

# Remarque

La cellule à l'intersection de la ligne $I$ et de la colonne $C$ vaut $2$, et non $3$ : le préfixe « NI » se ramène à « C » en deux opérations, substituer $N$ par $C$ puis supprimer $I$, alors que trois opérations ne seraient pas minimales.

Le tableau se lit avec sa ligne et sa colonne d'indices complètes ; un en-tête qui omet le $1$ dans la ligne d'indices décale toutes les valeurs lues, et la première valeur de cette ligne est bien $1$, pas $2$.
