#ml-2

# Modèle

WaveNet est un modèle génératif pour l'audio bâti sur des [[Convolution causale|convolutions causales]] en une dimension. Son architecture se lit en deux parties : un bloc résiduel qui transforme la séquence d'entrée, puis une tête de sortie qui agrège les sorties latérales des couches.

La séquence passe d'abord par une convolution causale d'entrée, placée juste avant le bloc résiduel.

Le bloc résiduel empile $N_U$ [[Unité résiduelle de WaveNet|unités résiduelles]], et ce bloc entier est répété $N_L$ fois. Dans chaque unité :

- une [[Dilatation des convolutions de WaveNet|convolution dilatée]] traite l'entrée du bloc ;
- sa sortie traverse deux branches parallèles, une tangente hyperbolique et une sigmoïde ;
- les deux branches sont multipliées terme à terme ;
- une convolution $1 \times 1$ ramène le résultat à la dimension du bloc ;
- une addition avec l'entrée de l'unité, la connexion résiduelle, forme la sortie de l'unité.

La sortie de la convolution $1 \times 1$ de chaque unité alimente en outre une skip-connection. La tête de sortie agrège ces sorties latérales :

- les skip-connections sont sommées ;
- une activation ReLU est appliquée à la somme ;
- une convolution $1 \times 1$ la transforme ;
- une seconde activation ReLU suit ;
- une seconde convolution $1 \times 1$ produit les scores de sortie ;
- un softmax les transforme en distribution sur les échantillons audio.

```mermaid
flowchart BT
  I["Entrée"] --> CC["Convolution causale"]
  subgraph L["couche résiduelle, répétée N<sub>L</sub> fois"]
    subgraph U["unité résiduelle, répétée N<sub>U</sub> fois"]
      D["Convolution dilatée"] --> A["tanh"]
      D --> Bg["$$\sigma$$"]
      A --> M["$$\times$$"]
      Bg --> M
      M --> K["Convolution 1×1"]
      K --> P["Addition résiduelle"]
    end
  end
  CC --> D
  CC -.->|"raccourci"| P
  P --> NX["unité suivante"]
  K -->|"skip"| S(("$$\oplus$$"))
  S --> R1["ReLU"] --> K1["Convolution 1×1"] --> R2["ReLU"] --> K2["Convolution 1×1"] --> SM["Softmax"] --> O["Sortie"]
  classDef entree fill:#f8d7da,stroke:#b02a37,color:#000
  classDef bloc fill:#fff3cd,stroke:#997404,color:#000
  classDef porte fill:#e7e0f5,stroke:#6f42c1,color:#000
  classDef neutre fill:#e9ecef,stroke:#495057,color:#000
  classDef sortie fill:#dbe5ff,stroke:#2b4c9b,color:#000
  class I entree
  class CC,D,K,K1,K2 bloc
  class M,S porte
  class A,Bg,P,NX,R1,R2,SM neutre
  class O sortie
```

Sur le schéma, l'entrée est en rouge, les convolutions en ambre, la multiplication des branches et l'agrégation des skip-connections en violet, les activations, l'addition résiduelle et le softmax en gris, la sortie en bleu. Les deux cadres marquent les deux niveaux d'empilement : la couche contient $N_U$ unités, et la couche entière est répétée $N_L$ fois. Le tracé se lit de bas en haut, l'entrée en bas, la distribution des échantillons en haut.

# Propriétés

WaveNet est :

- un modèle sequence-to-sequence ;
- un modèle autorégressif ;
- un modèle causal ;
- un réseau à convolutions causales en une dimension ;
- un réseau à noyau de taille $2$ ;
- un modèle conditionné sur un vecteur $\mathbf{h}$, voir [[Conditionnement de WaveNet]].

Sa profondeur s'organise en $N_L$ couches résiduelles, chacune composée de $N_U$ unités résiduelles. Dans une couche, la dilatation de la $u$-ième unité vaut $2^{u-1}$ : les unités successives travaillent aux dilatations $1, 2, 4, 8, \dots$.

# Interprétation

La causalité de chaque convolution garantit qu'une sortie en un instant donné ne dépend que des échantillons passés et de l'échantillon courant. Le modèle peut donc être utilisé en génération autorégressive, un échantillon à la fois.

La dilatation croissante fait grandir le [[Champ récepteur d'une pile de convolutions|champ récepteur]] avec la profondeur tout en gardant un noyau de taille $2$ à chaque unité : les unités profondes consultent un passé lointain sans que le noyau grandisse. Le champ récepteur décrit l'étendue du passé consultée ; la causalité vient du padding appliqué à gauche dans chaque convolution.

La connexion résiduelle réinjecte l'entrée de chaque unité dans sa sortie, et les skip-connections donnent à la tête de sortie un accès direct aux représentations de toutes les profondeurs de la pile.

# Remarque

Le calcul du champ récepteur doit inclure la convolution causale d'entrée, placée avant le premier bloc résiduel : l'oublier sous-estime la portée temporelle du modèle.

Le schéma de l'architecture imbrique les deux niveaux : une unité résiduelle répétée $N_U$ fois dans une couche résiduelle, elle-même répétée $N_L$ fois. Une couche n'est donc pas une couche unique mais un empilement d'unités aux dilatations croissantes.

La [[Conservation de la longueur dans une convolution causale|conservation de la longueur]] fixe la contrainte de forme que doivent respecter les unités résiduelles du bloc, pour que l'addition résiduelle ait un sens.

WaveNet est un modèle autorégressif fondé sur la [[Décomposition autorégressive d'une densité|décomposition autorégressive d'une densité]], qui écrit la probabilité de la séquence comme un produit de conditionnelles.

L'[[Entraînement de WaveNet|entraînement de WaveNet]] apprend ces conditionnelles sur les codes audio, en parallèle sur toutes les positions grâce à la causalité.
