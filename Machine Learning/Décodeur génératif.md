#ml-2

# Définition

Un **décodeur génératif** est un décodeur $D$ appris qui engendre une sortie $\mathbf{y}$ à partir d'une variable latente $\mathbf{z} \in \mathbb{R}^{n}$, tirée au hasard ou calculée par un encodeur.

Dans le premier cas, la variable suit une loi de densité sur $\mathbb{R}^{n}$, souvent la loi normale centrée réduite $\mathcal{N}(0,I)$, où $I$ est la matrice identité. Générer consiste alors à échantillonner $\mathbf{z}$ selon cette loi, puis à lui appliquer le décodeur :

$$\text{densité sur } \mathbb{R}^{n} \text{, souvent } \mathcal{N}(0,I) \;\longrightarrow\; \boxed{\text{échantillonnage aléatoire}} \;\xrightarrow{\ \mathbf{z}\ }\; \boxed{D} \;\longrightarrow\; \mathbf{y}$$

# Interprétation

Le décodeur s'utilise de deux façons, selon l'origine de $\mathbf{z}$. Ces deux régimes sont alternatifs : $\mathbf{z}$ est tiré au hasard, ou calculé par un encodeur, jamais les deux à la fois. Le schéma réunit seulement les deux origines possibles devant le même décodeur.

- **Variable latente aléatoire** : $\mathbf{z}$ est tiré selon la loi choisie sur l'espace latent, sans référence à une entrée. Le décodeur produit alors des sorties nouvelles.
- **Variable latente calculée** : $\mathbf{z} = E(\mathbf{x})$ est la sortie d'un encodeur $E$ qui n'est pas entraîné conjointement avec $D$. Le couple transforme un objet d'une certaine nature en un objet d'une autre nature, un texte en image par exemple.

```mermaid
graph LR
    P["loi de $$z$$ sur $$\mathbb{R}^n$$"] --> S["échantillonnage aléatoire"]
    S --> Z["z"]
    X["x (par exemple un texte)"] --> E["E"]
    E --> ZE["z = E(x)"]
    Z --> D["D"]
    ZE --> D
    D --> Y["y (par exemple une image)"]
    classDef entree fill:#f8d7da,stroke:#b02a37,color:#000
    classDef loi fill:#e7e0f5,stroke:#6f42c1,color:#000
    classDef tirage fill:#e9ecef,stroke:#495057,color:#000
    classDef latent fill:#d8f5d8,stroke:#1e7b34,color:#000
    classDef bloc fill:#fff3cd,stroke:#997404,color:#000
    classDef sortie fill:#dbe5ff,stroke:#2b4c9b,color:#000
    class X entree
    class P loi
    class S tirage
    class Z,ZE latent
    class E,D bloc
    class Y sortie
```

Sur le schéma, l'entrée est en rouge, la loi latente en violet, le tirage en gris, les latents en vert, l'encodeur et le décodeur en ambre et la sortie en bleu.

Dans le premier régime, c'est la loi de $\mathbf{z}$ qui porte la variabilité des sorties ; dans le second, c'est l'entrée $\mathbf{x}$ qui la porte, l'encodeur jouant le rôle d'un simple convertisseur.

# Remarque

Le décodeur génératif est un cas particulier d'[[Encodeur-décodeur]] : la variable latente n'y est pas produite par un encodeur entraîné avec le décodeur, mais tirée au hasard, ou calculée par un encodeur figé.

L'[[Auto-encodeur variationnel]] suit ce principe : son décodeur est un décodeur génératif, alimenté par des variables latentes échantillonnées. La différence avec l'[[Auto-encodeur]] tient à l'entraînement : dans un auto-encodeur, $D$ reconstruit $\mathbf{x}$ à partir de $E(\mathbf{x})$ et les deux réseaux apprennent ensemble ; dans un décodeur génératif, $D$ doit produire une sortie plausible pour tout $\mathbf{z}$ de la loi latente.

Dans le second régime, l'encodeur ne peut pas être n'importe quel encodeur : il faut que ses sorties tombent dans la région de l'espace latent sur laquelle $D$ a été entraîné. Un décodeur appris sur des latents gaussiens ne tire rien d'utile de vecteurs produits ailleurs, qui ne suivent pas cette loi. Les systèmes réels intercalent donc un modèle appris qui projette l'encodage de l'entrée dans l'espace attendu, comme le *prior* de DALL·E 2, qui raccorde un encodeur de texte figé à un décodeur entraîné sur des plongements d'images.

La loi de $\mathbf{z}$ fait partie de la définition et non d'un simple détail d'implémentation : elle fixe la répartition des sorties engendrées. Le choix $\mathcal{N}(0,I)$ est le plus courant, mais toute densité sur $\mathbb{R}^{n}$ convient.
