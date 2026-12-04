#talp-1

# Définition

Un **plongement de mots** (*word embedding*), cas particulier du [[Plongement|plongement]] d'une entrée, associe à chaque mot d'un vocabulaire un vecteur de nombres réels, de dimension fixée et bien plus petite que la taille du vocabulaire.

$$x = (0.33,\ 2.09,\ -1.45,\ \dots,\ 5.19) \in \mathbb{R}^{678}$$

Un mot y est résumé par 678 nombres, ses coordonnées dans l'espace des plongements : le vocabulaire, ensemble discret de symboles, est ainsi représenté de façon continue et compressée, chaque mot occupant un point de cet espace.

# Modèle

Deux familles de méthodes construisent ces vecteurs à partir d'un grand corpus.

Approche fondée sur la fréquence : l'**analyse sémantique latente** (*Latent Semantic Analysis*, LSA) part des cooccurrences des mots et en extrait une représentation de dimension réduite.

Approche fondée sur les plongements : les vecteurs sont appris soit comme l'état caché d'un réseau tel qu'un [[Auto-encodeur|auto-encodeur]], soit par des méthodes dédiées, [[word2vec]] et GloVe.

# Interprétation

La représentation repose sur l'adage « You shall know a word by the company it keeps » : le sens d'un mot se lit dans les mots qui l'entourent.

Deux mots employés dans des contextes semblables reçoivent donc des vecteurs proches, ce qui rassemble dans une même région de l'espace les mots d'un même thème, par exemple les termes de mathématiques d'un côté et ceux des affaires de l'autre, voir [[Hypothèse distributionnelle]].

L'espace obtenu encode en outre des relations : un même déplacement d'un vecteur à un autre traduit une même relation de sens, ce qui permet de résoudre des analogies, voir [[Analogies dans l'espace des plongements]].

# Exemple

Les relations se lisent comme des déplacements réguliers.

Genre, du masculin vers le féminin :

- king → queen
- man → woman

Temps verbal, de la forme simple vers le passé :

- walking → walked
- swimming → swam

Le déplacement qui mène de $e_{\text{man}}$ à $e_{\text{woman}}$, ajouté à $e_{\text{king}}$, donne $e_{\text{queen}}$ :

$$e_{\text{king}} - e_{\text{man}} + e_{\text{woman}} \approx e_{\text{queen}}$$

# Remarque

Le découpage en mots n'est pas donné d'avance : le vocabulaire est d'abord construit par [[Codage par paires d'octets]], qui découpe les mots en sous-mots, et chaque sous-mot reçoit ensuite son propre vecteur.

Dans un modèle de séquence, ces vecteurs forment la couche d'entrée : une [[Couche de plongement]] convertit chaque jeton en vecteur, à l'entrée de l'[[Architecture du Transformer]].

Les deux familles de méthodes diffèrent avant tout par leur mode de calcul : compression d'une matrice de cooccurrences d'un côté, prédiction du contexte d'un mot de l'autre.
