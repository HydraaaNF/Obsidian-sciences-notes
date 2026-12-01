#ml-1

# Définition

Encoder une séquence, c'est la résumer en un **seul vecteur** $e$ : une longueur quelconque entre, une taille fixe sort.

# Modèle

Pour une séquence $x_1, \dots, x_T$ de longueur variable, on fait tourner un [[Réseau récurrent]] sur toute la séquence et on ne garde que son dernier état :

$$e = h_T$$

Avec une [[Mémoire à long et court terme|cellule LSTM]], qui porte deux états, l'encodage est le couple des deux états finaux :

$$e = (h_T, c_T)$$

```mermaid
flowchart LR
    x1["$$x_1$$"] --> E1["E"]
    x2["$$x_2$$"] --> E2["E"]
    xT["x<sub>T</sub>"] --> ET["E"]
    E1 -- "$$h_1$$" --> E2
    E2 -- "$$h_2$$" --> dots["..."]
    dots -- "$$h_{t-1}$$" --> ET
    ET -- "h<sub>T</sub>" --> e["e"]
    E1 -.-> y1["$$\hat{y}_1$$"]
    E2 -.-> y2["$$\hat{y}_2$$"]
    ET -.-> yT["ŷ<sub>T</sub>"]
    classDef entree fill:#f8d7da,stroke:#b02a37,color:#000
    classDef memoire fill:#d8f5d8,stroke:#1e7b34,color:#000
    classDef cellule fill:#fff3cd,stroke:#997404,color:#000
    classDef ignore fill:#e9ecef,stroke:#495057,color:#000
    class x1,x2,xT entree
    class e memoire
    class E1,E2,ET cellule
    class y1,y2,yT,dots ignore
```

À chaque pas, le réseau produit aussi une sortie $\hat{y}_t$. Ces sorties, en pointillés sur le schéma, sont calculées puis ignorées : seul l'état final devient $e$. Les entrées y sont en rouge, les cellules en ambre, l'état transmis en vert et les sorties ignorées en gris.

# Interprétation

$e$ est le [[Plongement|plongement]] de la phrase entière : un vecteur de taille fixe qui en résume le contenu, de la même façon qu'une [[Couche de plongement]] associe un vecteur à un mot.

Une longueur quelconque en entrée, une dimension fixe en sortie : la séquence devient un objet de taille fixe, qui représente la phrase.

# Remarque

Le début de la séquence est mal représenté : pour parvenir dans $e$, l'information du premier élément a traversé $T$ mises à jour, et subit donc la [[Disparition et explosion du gradient|disparition ou l'explosion du gradient]].

Une alternative est de moyenner tous les états au lieu de garder le dernier (**mean pooling**) :

$$e = \frac{1}{T} \sum_{t=1}^{T} h_t$$

Chaque état y compte pour $\frac{1}{T}$.

- L'[[Attention dans un encodeur-décodeur]] lève le goulot d'étranglement de cet encodage : le décodeur n'a plus à se contenter du seul vecteur final.
- Toute lecture d'un lot de séquences de longueurs différentes suppose le remplissage et le masque décrits dans [[Longueur variable des séquences]].
