#talp-1

# Modèle

L'approche neuronale classique de la traduction automatique empile des [[Réseau récurrent|réseaux récurrents]] de type LSTM pour étiqueter chaque mot d'entrée : une sortie par mot, à la même position.

L'architecture, de bas en haut :

- entrée : les mots de la phrase source, terminés par le token de fin de séquence `⟨EOS⟩` ;
- plongements : une matrice $W_E$ donne un vecteur à chaque mot ;
- trois couches de LSTM empilées, reliées horizontalement par leurs connexions récurrentes ;
- une couche softmax au-dessus de chaque position, qui choisit un mot du vocabulaire cible ;
- sortie : un mot par position d'entrée.

# Exemple

Traduction de « J' aime et » :

- entrée : `J'`, `aime`, `et`, `⟨EOS⟩` ;
- sortie : `I`, `like`, `⟨EOS⟩`, `⟨PAD⟩`.

La quatrième position reçoit `⟨PAD⟩` : le remplissage maintient une sortie par position d'entrée.

# Interprétation

Le réseau se comporte comme un étiqueteur : il lit la phrase de gauche à droite et attribue à chaque position une étiquette tirée du vocabulaire cible, comme un étiqueteur attribue une étiquette à chaque mot. La mémoire du LSTM fournit à chaque position le contexte de ce qui précède.

# Remarque

Une traduction n'a ni la longueur ni l'ordre de sa source : une sortie par mot d'entrée fige l'alignement des positions et interdit les réordonnancements, les insertions et les suppressions. C'est cette contrainte que lève l'[[Encodeur-décodeur pour les séquences]], où un décodeur engendre la sortie mot après mot sans la calquer sur l'entrée. Le [[Mécanisme d'attention]] en relâche la version stricte : chaque mot produit pondère l'ensemble des états de l'entrée au lieu de lire une seule position.
