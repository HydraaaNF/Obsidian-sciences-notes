#ml-3

# Définition

L'**attention croisée**, ou *cross-attention*, est le cas du [[Machine Learning#Mécanisme d'attention|mécanisme d'attention]] où les requêtes proviennent d'une séquence et les clés et valeurs d'une autre. Dans l'[[Architecture du Transformer]], c'est la deuxième sous-couche du décodeur : le décodeur interroge la sortie de l'encodeur.

On note $X$ la séquence qui fournit les requêtes, de longueur $T'$, et $H$ celle qui fournit les clés et les valeurs, de longueur $T$.

# Modèle

Trois projections distinctes, dont deux portent sur la même séquence :

$$Q = XW_Q^{\times}, \qquad K = HW_K^{\times}, \qquad V = HW_V^{\times}$$

La suite est celle de l'[[Attention à produit scalaire normalisé]] : scores, division par $\sqrt{d_k}$, softmax par ligne, moyenne pondérée des valeurs, puis concaténation des têtes et projection $W_O$ dans le cadre de l'[[Attention multi-têtes]].

Sur une source de quatre tokens et une cible de cinq, avec $d = 1024$ et $h = 8$ têtes de $d_k = 128$ :

| Objet | Forme |
|---|---|
| $X$, requêtes du décodeur | $(5, 1024)$ |
| $H$, états de l'encodeur | $(4, 1024)$ |
| $Q$ | $(5, 128)$ par tête |
| $K^\top$ | $(128, 4)$ |
| scores $QK^\top/\sqrt{d_k}$ | $(5, 4)$ |
| sortie par tête | $(5, 128)$ |

Les deux entrées peuvent avoir des largeurs différentes : $W_Q^{\times}$ vaut $d_{\text{dec}} \times d_k$, alors que $W_K^{\times}$ et $W_V^{\times}$ valent $d_{\text{enc}} \times d_v$. Un décodeur de 1024 peut donc interroger un encodeur de 768.

# Propriétés

- La matrice des scores est rectangulaire : une ligne par position de la cible, une colonne par position de la source, et chaque ligne somme à un.
- Aucun masque causal : les positions de la source sont toutes connues avant la génération, donc aucune n'est à interdire. Seul le remplissage, quand les sources d'un lot n'ont pas la même longueur, est masqué, voir [[Masque causal]].
- Les clés et les valeurs sont calculées une fois, avant la boucle de génération, puis relues telles quelles à chaque pas. Leur bloc ne grandit pas, contrairement à celui de la self-attention du décodeur, voir [[Cache de clés et de valeurs]].
- Le coût d'un pas de génération ne dépend que de la longueur de la source, soit $O(T\,d)$, du premier au dernier token produit.
- Quand $X = H$, le calcul coïncide avec la [[Self-attention]] : seule la provenance des tenseurs distingue les deux mécanismes.

# Interprétation

Chaque position de sortie choisit les positions de l'entrée qui lui sont utiles, ce qui donne deux usages distincts de la même opération.

- En traduction, le mot produit interroge les mots source qui le portent : l'alignement est lu directement dans les lignes de la matrice d'attention.
- En [[Diffusion latente|diffusion latente]], l'image latente interroge le texte encodé, qui ne change pas d'un pas de débruitage à l'autre : c'est précisément le régime où le bloc de clés et valeurs reste constant.

# Remarque

L'[[Attention dans un encodeur-décodeur|attention de l'encodeur-décodeur récurrent]] en est la version à une seule projection : la requête est l'état du décodeur $d_i$, et les clés et valeurs se confondent avec les états $h_i$ de l'encodeur, $K = V = h_i$. L'attention croisée du Transformer sépare ces deux rôles en deux matrices, ce qui lui permet de comparer un token à un autre sans que la même projection serve aux deux usages.
