#ml-1

# Définition

L'**apprentissage multi-tâches** (*multi-task learning*) est le cadre dans lequel un même modèle répond à plusieurs tâches à partir d'une même entrée.

# Modèle

Une entrée $x$ est traitée par un encodeur $E$ partagé, qui produit une représentation $e$ commune à toutes les tâches.

Chaque tâche possède son propre décodeur, appelé **tête** et noté $D_i$ : elle produit sa prédiction $\hat{y}_i$ et sa perte $\ell_i$.

La perte totale est la somme des pertes des tâches :

$$L = \ell_1 + \ell_2 + \ell_3 + \ell_4$$

```mermaid
graph LR
    x["x"] --> E["E"]
    E --> e["e"]
    e --> D1["$$D_1$$"]
    e --> D2["$$D_2$$"]
    e --> D3["$$D_3$$"]
    e --> D4["$$D_4$$"]
    D1 --> y1["$$\hat{y}_1$$"] --> l1["$$\ell_1$$"]
    D2 --> y2["$$\hat{y}_2$$"] --> l2["$$\ell_2$$"]
    D3 --> y3["$$\hat{y}_3$$"] --> l3["$$\ell_3$$"]
    D4 --> y4["$$\hat{y}_4$$"] --> l4["$$\ell_4$$"]
    l1 --> sum["+"]
    l2 --> sum
    l3 --> sum
    l4 --> sum
    sum --> L["L"]
```

Chaque tête contient la dernière couche et la perte de sa propre tâche.

# Exemple

Une même personne est décrite par une entrée unique : taille, poids, âge, niveau d'éducation, salaire.

Plusieurs sorties sont demandées :

- est-elle mariée ?
- combien d'enfants a-t-elle ?
- est-elle endettée ?
- quelle est sa préférence politique ?

Chaque question est une tâche distincte, traitée à partir de la même entrée.

# Interprétation

L'encodeur $E$ doit servir toutes les tâches : il en résulte une représentation plus générale, qui généralise mieux.

# Remarque

Chaque tête portant la perte de sa tâche, l'apprentissage reste supervisé : chaque tâche dispose de ses étiquettes. Il se distingue en cela de l'[[Apprentissage semi-supervisé]], où les données non étiquetées complètent les données étiquetées d'une même tâche.
