#ml-3

# Définition

Le Transformer est une architecture de réseau de neurones de type encodeur-décodeur, destinée aux tâches séquence à séquence et construite par empilement de blocs identiques répétés $N$ fois.

Le bloc de l'encodeur associe deux sous-couches, un mécanisme d'attention puis un petit réseau feed-forward ; le bloc du décodeur en comporte trois : une self-attention masquée, une attention croisée sur la sortie de l'encodeur, puis un réseau feed-forward. Chaque sous-couche est entourée d'une connexion résiduelle suivie d'une normalisation ([[Normalisation de couche|Add & Norm]]).

L'architecture complète comporte trois attentions distinctes :

- une [[Self-attention]] dans l'encodeur, non masquée
- une self-attention masquée dans le décodeur
- une attention croisée, dont le décodeur interroge la sortie de l'encodeur, voir [[Attention croisée]]

# Modèle

## Encodeur, répété $N$ fois

- `Inputs` : la séquence source découpée en jetons
- `Input Embedding` : chaque jeton devient un vecteur, voir [[Couche de plongement]]
- somme de ces vecteurs avec le `Positional Encoding`, voir [[Encodage positionnel]]
- `Multi-Head Attention`, puis [[Normalisation de couche|Add & Norm]], voir [[Attention multi-têtes]]
- `Feed Forward`, puis [[Normalisation de couche|Add & Norm]], voir [[Réseau feed-forward du Transformer]]

## Décodeur, répété $N$ fois

- `Outputs (shifted right)` : la séquence cible décalée d'un pas vers la droite, voir [[Teacher forcing]]
- `Output Embedding`, puis somme avec le `Positional Encoding`
- `Masked Multi-Head Attention`, puis [[Normalisation de couche|Add & Norm]], voir [[Masque causal]]
- `Multi-Head Attention` croisée avec la sortie de l'encodeur, puis [[Normalisation de couche|Add & Norm]]
- `Feed Forward`, puis [[Normalisation de couche|Add & Norm]]

## Tête de sortie

`Linear`, puis `Softmax`, puis `Output Probabilities` : le modèle renvoie la probabilité de chaque jeton possible du vocabulaire, ce qui en fait une tâche de classification dont la perte est l'[[Entropie croisée multi-classe|entropie croisée]]. Chaque jeton du vocabulaire tient ainsi le rôle d'une classe.

La couche `Linear` projette la représentation de dimension $d$ sur la taille du vocabulaire, et le [[Fonction softmax|softmax]] normalise ces scores en une distribution.

## Circulation des tenseurs

```mermaid
flowchart TB
    I["Inputs"] --> IE["Input Embedding"]
    PE1["Positional Encoding"] --> S1["Somme"]
    IE --> S1
    subgraph ENC["bloc d'encodeur, répété N fois"]
        MHA1["Multi-Head Attention"] --> R1["Add & Norm"] --> FF1["Feed Forward"] --> R2["Add & Norm"]
    end
    S1 --> MHA1
    S1 --> R1
    R1 --> R2
    O["Outputs shifted right"] --> OE["Output Embedding"]
    PE2["Positional Encoding"] --> S2["Somme"]
    OE --> S2
    subgraph DEC["bloc de décodeur, répété N fois"]
        MMA["Masked Multi-Head Attention"] --> R3["Add & Norm"] --> XA["Multi-Head Attention croisée"] --> R4["Add & Norm"] --> FF2["Feed Forward"] --> R5["Add & Norm"]
    end
    S2 --> MMA
    S2 --> R3
    R3 --> R4
    R4 --> R5
    R2 -->|"clés et valeurs"| XA
    R5 --> LIN["Linear"] --> SM["Softmax"] --> OP["Output Probabilities"]
    classDef entree fill:#f8d7da,stroke:#b02a37,color:#000
    classDef bloc fill:#fff3cd,stroke:#997404,color:#000
    classDef norme fill:#e9ecef,stroke:#495057,color:#000
    classDef sortie fill:#dbe5ff,stroke:#2b4c9b,color:#000
    class I,O,PE1,PE2 entree
    class IE,OE,MHA1,MMA,XA,FF1,FF2 bloc
    class S1,S2,R1,R2,R3,R4,R5 norme
    class LIN,SM,OP sortie
```

Sur le schéma, les entrées et l'encodage positionnel sont en rouge, les couches d'embedding, d'attention et feed-forward en ambre, les sommes et les [[Normalisation de couche|Add & Norm]] en gris, la tête de sortie en bleu.

Les deux cadres délimitent ce qui est **répété $N$ fois** : les quatre sous-couches et leurs normalisations. Le plongement, l'addition positionnelle et la tête de sortie sont hors des cadres, donc exécutés une seule fois, quel que soit $N$.

La flèche « clés et valeurs » ne transporte pas des clés : elle transporte les états du dernier bloc d'encodeur, et le décodeur en tire $K$ et $V$ par ses propres projections, celles de l'attention croisée, distinctes de celles qui ont servi à l'encodeur.

Chaque `Add & Norm` reçoit deux flèches : la sortie de la sous-couche qu'elle suit, et une flèche qui contourne cette sous-couche depuis son entrée. C'est la [[Connexions résiduelles|connexion résiduelle]], qui permet d'additionner l'entrée intacte à la transformation, comme le veut la formule $\operatorname{Norm}(\mathbf{x} + f(\mathbf{x}))$.

Le trajet d'un lot de jetons se lit ainsi :

- les identifiants de jetons sont convertis par la table d'embedding, de taille $|\mathcal{V}| \times d$, par simple accès à une ligne par jeton ; quatre jetons donnent un tenseur $T$ de taille $4 \times d$
- l'encodage positionnel est ajouté à $T$, il ne remplace pas l'information sémantique
- les projections linéaires forment $Q$, $K$, $V$ à partir du même $T$ pour la self-attention
- pour l'attention croisée, les clés et les valeurs viennent du dernier bloc encodeur, voir [[Attention croisée]]
- la dimension $d$ est découpée en $n_h$ têtes de dimension $d_k = \frac{d}{n_h}$ ; avec $d = 1024$ et $n_h = 8$, chaque tête travaille sur $128$ features, et la concaténation des têtes retrouve la dimension $d$ avant une dernière projection linéaire
- la sortie du dernier bloc décodeur passe par la tête linéaire et le softmax pour donner les probabilités du jeton suivant

Chaque jeton de sortie est ainsi produit à partir de la source encodée et des jetons déjà générés : la flèche issue des jetons source pointe vers le premier jeton prédit.

# Propriétés

- L'attention est au cœur du modèle, sans aucune couche récurrente.
- Les entrées sont traitées en parallèle : il n'est pas besoin d'avoir lu toute la séquence avant de lire le dernier élément.
- L'entraînement est plus facile sur de très grands jeux de données.
- Chaque position de la séquence source et chaque position de la séquence cible disposent de leur propre représentation, calculées en parallèle, chaque position s'appuyant sur toutes les autres via l'attention (les seules positions antérieures dans le décodeur).
- Une connexion résiduelle entoure chaque sous-couche et la normalisation [[Normalisation de couche|Add & Norm]] suit l'addition, voir [[Connexions résiduelles]].
- Le décodeur est causal et autorégressif : il ne voit que les positions précédentes, et sa prédiction est réinjectée en entrée au pas suivant, voir [[Génération d'une séquence]].
- L'architecture est à la base des modèles modernes de traitement du langage ; selon la pile conservée (encodeur, décodeur, ou les deux), elle donne les variantes encodeur-décodeur, encodeur seul et décodeur seul, voir [[Variantes du Transformer]].

# Interprétation

L'encodeur construit une représentation de la phrase source que le décodeur interroge à chaque pas : la self-attention de l'encodeur met en relation les mots de l'entrée entre eux, l'attention croisée fait correspondre chaque position de sortie aux positions utiles de l'entrée, et l'attention masquée du décodeur organise le préfixe déjà produit.

Dans le bloc encodeur, les deux sous-couches ont des rôles complémentaires : l'attention mélange l'information entre les positions, le réseau feed-forward transforme chaque position séparément.

# Remarque

La propriété de causalité et d'autorégression ne vaut que pour le décodeur : l'encodeur, lui, lit toute la séquence source et reste bidirectionnel, ce qui est la condition pour que l'attention croisée dispose de la totalité de l'entrée.

Le masque du décodeur n'est pas un détail d'implémentation : il garantit que la prédiction d'une position ne dépend que des positions antérieures, ce qui autorise le calcul de toute la séquence en un seul passage à l'entraînement.
