#ml-1 #ml-3

# Définition

Un **encodeur-décodeur pour les séquences** est un [[Encodeur-décodeur]] appliqué à des séquences : l'encodeur résume l'entrée $x$ en un vecteur $e$ (voir [[Encodage d'une séquence]]), et le décodeur génère la sortie $\hat{y}$ à partir de $e$, de façon autorégressive (voir [[Génération d'une séquence]]).

Quand $x$ est une séquence, la tâche va d'une séquence à une autre : on parle de **sequence-to-sequence**, ou **seq2seq**.

# Modèle

Deux manières de fournir $e$ au décodeur $d$ :

- comme état initial : $h_0 = e$ ;
- comme entrée supplémentaire à chaque pas : $(\hat{y}_t, h_t) = d(\hat{y}_{t-1}, e, h_{t-1})$.

Le vecteur unique $e$ décrit l'encodeur récurrent. Dans le Transformer, l'encodeur renvoie un état par position : l'[[Attention croisée]] du décodeur lit l'ensemble de ces états, et non un vecteur unique.

L'ensemble s'entraîne de bout en bout sur des paires $(x, y)$ : une seule perte, et les deux réseaux apprennent.

Dans l'[[Architecture du Transformer]], l'encodeur et le décodeur sont chacun un empilement de $N$ blocs identiques :

| Bloc | Couches, dans l'ordre de traversée |
|---|---|
| Encodeur (× $N$) | Attention multi-têtes, [[Normalisation de couche|Add & Norm]], Feed Forward, [[Normalisation de couche|Add & Norm]] |
| Décodeur (× $N$) | Attention multi-têtes masquée, [[Normalisation de couche|Add & Norm]], Attention multi-têtes sur la sortie de l'encodeur, [[Normalisation de couche|Add & Norm]], Feed Forward, [[Normalisation de couche|Add & Norm]] |
| Tête de sortie | couche linéaire, softmax sur le vocabulaire |

Les tokens d'entrée passent par une [[Couche de plongement]] puis reçoivent un [[Encodage positionnel]] avant d'attaquer la pile d'encodeurs. Côté décodeur, la séquence cible est **décalée d'un cran vers la droite** : elle commence par le token de début $⟨s⟩$, suivi de la cible privée de son dernier token. Le décodeur apprend ainsi à produire chaque token à partir des précédents.

L'attention du décodeur est masquée : la prédiction d'un token ne consulte que les tokens déjà produits, jamais les suivants. La seconde couche d'attention du décodeur, elle, n'est pas masquée et porte sur la sortie de l'encodeur : c'est par elle que la cible en cours de génération reste reliée à l'entrée.

# Exemple

Traduction de « le petit chat » en « the little cat » : l'encodeur lit les trois mots et transmet son état final $e$ au décodeur, qui produit les mots un à un. Les entrées sont en rouge, les cellules en ambre et les tokens produits en bleu.

```mermaid
flowchart LR
    subgraph encoder["encodeur"]
        direction LR
        x1["le"] --> E1["E"]
        x2["petit"] --> E2["E"]
        x3["chat"] --> E3["E"]
        E1 --> E2
        E2 --> E3
    end

    E3 -->|"e"| D1

    subgraph decoder["décodeur, avec teacher forcing à l'entraînement"]
        direction LR
        y0["⟨s⟩"] --> D1["D"]
        D1 --> y1["the"]

        y1_in["the"] --> D2["D"]
        D2 --> y2["little"]

        y2_in["little"] --> D3["D"]
        D3 --> y3["cat"]

        y3_in["cat"] --> D4["D"]
        D4 --> y4["⟨/s⟩"]

        D1 --> D2
        D2 --> D3
        D3 --> D4
    end
    classDef entree fill:#f8d7da,stroke:#b02a37,color:#000
    classDef cellule fill:#fff3cd,stroke:#997404,color:#000
    classDef sortie fill:#dbe5ff,stroke:#2b4c9b,color:#000
    class x1,x2,x3,y0 entree
    class E1,E2,E3,D1,D2,D3,D4 cellule
    class y1,y2,y3,y4,y1_in,y2_in,y3_in sortie
```

À l'entraînement, le décodeur reçoit le mot précédent de la traduction attendue plutôt que sa propre sortie : c'est le [[Teacher forcing]]. À la génération, il réinjecte ce qu'il vient de produire.

Le décalage des entrées et des sorties se lit sur trois lignes :

| Rôle | Tokens |
|---|---|
| Entrée de l'encodeur | Le, petit, chat |
| Entrée du décodeur (sortie décalée) | $⟨s⟩$, The, little |
| Sortie prédite | The, little, cat |

À l'étape représentée, le décodeur dispose de l'entrée encodée « Le petit chat » et de la sortie partielle « The little ». La prédiction du token suivant, « cat », s'appuie sur ces deux sources : l'attention porte à la fois sur les tokens de l'entrée et sur ceux déjà générés.

# Interprétation

Les encodeurs-décodeurs servent dans des tâches variées, qui ne vont pas toutes d'une séquence à une autre :

- traduction automatique : une phrase en entrée, sa traduction en sortie ;
- résumé, dialogue, questions-réponses : du texte en entrée, du texte en sortie ;
- synthèse vocale : du texte en entrée, une séquence de trames audio en sortie ;
- reconnaissance vocale : l'opération inverse ;
- légendes d'images : un encodeur convolutionnel, un décodeur récurrent ;
- plusieurs entrées : un texte, plus quelques secondes de la voix de quelqu'un, donnent ce texte prononcé avec cette voix.

# Remarque

Un seul vecteur $e$ pour toute une phrase est un **goulot d'étranglement** : l'information de la phrase entière doit tenir dans une taille fixe, et les phrases longues étaient mal traduites.
