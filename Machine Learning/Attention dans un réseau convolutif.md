#ml-3

# Définition

Dans un réseau convolutif appliqué à une image, l'attention intervient selon deux axes :
- apprendre la matrice d'attention ;
- pondérer les pixels.

# Modèle

La chaîne complète enchaîne neuf étapes :

| Étape | Élément |
|---|---|
| 1 | Image d'entrée |
| 2 | CNN model |
| 3 | Attention model |
| 4 | Attention spectrum |
| 5 | Fusion attention spectrum |
| 6 | Dimension transformation/space cascading |
| 7 | Full connection layer |
| 8 | Full connection layer |
| 9 | Classification |

Le signal issu du **CNN model** est combiné avec l'**Attention spectrum** via un produit terme à terme $\odot$, puis additionné (⊕) au flux principal avant la **Fusion attention spectrum**.

```mermaid
flowchart TB
    img["image"] --> cnn["CNN"]
    cnn --> att["attention"]
    att --> spec["spectre"]
    cnn --> mul["produit $$\odot$$"]
    spec --> mul
    mul --> add["addition"]
    cnn --> add
    add --> fusion["fusion"]
    fusion --> fc1["FC 1"]
    fc1 --> fc2["FC 2"]
    fusion --> dim["changement de dimension"]
    dim --> fc2
    fc2 --> cls["classe"]
    classDef entree fill:#f8d7da,stroke:#b02a37,color:#000
    classDef bloc fill:#fff3cd,stroke:#997404,color:#000
    classDef spectre fill:#e7e0f5,stroke:#6f42c1,color:#000
    classDef operation fill:#e9ecef,stroke:#495057,color:#000
    classDef sortie fill:#dbe5ff,stroke:#2b4c9b,color:#000
    class img entree
    class cnn,att bloc
    class spec spectre
    class mul,add,fusion,dim operation
    class fc1,fc2,cls sortie
```

Sur le schéma, l'image est en rouge, les deux modèles en ambre, le spectre d'attention en violet, les opérations de fusion en gris et la tête de classification en bleu.

La fusion alimente la première couche entièrement connectée. Le changement de dimension part aussi de la fusion et rejoint la seconde couche entièrement connectée, que la première alimente également : les deux chemins se réunissent sur `FC 2`.

# Remarque

Il s'agit d'une variante visuelle du [[Mécanisme d'attention]] : le [[Réseau de neurones convolutif]] fournit les caractéristiques extraites par ses [[Couche de convolution|couches de convolution]], et le spectre d'attention les recombine avant la classification. La même articulation entre une représentation et un spectre de poids se retrouve dans l'[[Attention dans un encodeur-décodeur]], où la pondération porte sur les états d'une séquence plutôt que sur les pixels.
