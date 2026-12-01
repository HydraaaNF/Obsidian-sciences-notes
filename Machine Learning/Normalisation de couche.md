#ml-3

# Définition

La **normalisation de couche** ramène à une moyenne nulle et une variance unité les composantes d'un **seul** vecteur, celui d'un token, puis applique une échelle et un décalage appris.

$$\mathrm{LN}(\mathbf{h}) = \gamma \odot \frac{\mathbf{h} - \mu}{\sqrt{\sigma^2 + \varepsilon}} + \beta$$

où $\mu$ et $\sigma^2$ sont la moyenne et la variance des $d$ composantes de $\mathbf{h}$, $\varepsilon$ une petite constante qui évite une division par zéro, et $\gamma, \beta \in \mathbb{R}^{d}$ l'échelle et le décalage appris.

Pour un lot de quatre tokens de dimension 1024, chaque ligne est normalisée séparément : les statistiques viennent des colonnes d'une même ligne, jamais des autres lignes.

# Propriétés

- Le résultat a la même forme que l'entrée : un vecteur de dimension $d$ entre, un vecteur de dimension $d$ sort.
- Les tokens ne se mélangent pas : normaliser une ligne ne dépend ni des autres lignes ni de leur nombre.
- Le comportement est identique à l'entraînement et à l'inférence, car aucune statistique n'est accumulée sur les lots.
- Le coût est de $2d$ paramètres par couche, soit $2048$ pour $d = 1024$, et de quelques opérations par composante.

# Remarque

La [[Normalisation par lots]] normalise chaque composante sur le mini-lot, alors que la normalisation de couche normalise chaque token sur ses composantes : les statistiques portent sur des axes différents, et seule la première dépend de la taille du lot et accumule des moyennes courantes pour l'inférence.

Dans l'[[Architecture du Transformer]], c'est elle que désigne le `Norm` de `Add & Norm` : le bloc additionne l'entrée de la sous-couche à sa sortie, puis normalise le résultat, ce qui s'écrit $\mathbf{x} \leftarrow \operatorname{Norm}(\mathbf{x} + f(\mathbf{x}))$. La normalisation par lots y serait mal définie, les séquences d'un lot n'ayant pas la même longueur et les tokens de remplissage faussant les statistiques.

Deux placements coexistent : après l'addition, comme dans le Transformer d'origine, ou avant la sous-couche, ce qui s'écrit $\mathbf{x} \leftarrow \mathbf{x} + f(\operatorname{Norm}(\mathbf{x}))$ et stabilise l'entraînement des modèles très profonds.
