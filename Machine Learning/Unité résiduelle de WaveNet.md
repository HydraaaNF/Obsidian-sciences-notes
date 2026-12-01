#ml-2

# Définition

Une **unité résiduelle** de WaveNet transforme une séquence en enchaînant une [[Convolution dilatée|convolution dilatée]], une activation à porte, puis une convolution $1\times1$ dont la sortie est ajoutée à l'entrée de l'unité.

L'activation à porte applique une convolution dilatée de $2C$ canaux à l'entrée de l'unité, puis scinde le résultat en deux moitiés, l'une passée par une tangente hyperbolique, l'autre par une sigmoïde :

$$\mathbf{z} = \tanh(W_{f,k} * \mathbf{x}) \odot \sigma(W_{g,k} * \mathbf{x})$$

- $\mathbf{x}$ : entrée de l'unité, de forme `[batch, canaux, temps]` ;
- $*$ : opérateur de convolution ;
- $\odot$ : produit terme à terme ;
- $k$ : indice de la couche ;
- $W_{f,k}$ : filtre de la branche $\tanh$ ;
- $W_{g,k}$ : filtre de la branche porte, dont la sortie passe par la sigmoïde $\sigma$.

Après la porte, une convolution $1\times1$ ramène $\mathbf{z}$ au nombre de canaux de $\mathbf{x}$, et le résultat est additionné à $\mathbf{x}$ par la [[Connexions résiduelles|connexion résiduelle]] qui contourne le bloc. La sortie de cette convolution $1\times1$, avant l'addition résiduelle, alimente aussi une connexion de saut, et les sorties ainsi collectées sont sommées avant la tête de sortie de l'[[Architecture WaveNet|architecture]].

# Interprétation

- La convolution dilatée lit l'entrée sur des positions espacées : le noyau reste de taille $K$, mais la dilatation étale sa fenêtre et fait accéder l'unité à un contexte temporel plus large.
- La branche $\tanh$ produit une amplitude signée, bornée entre $-1$ et $1$, qui porte le contenu du signal.
- La branche sigmoïde produit un coefficient borné entre $0$ et $1$, qui joue le rôle de porte et décide, canal par canal, de la fraction du contenu laissée passer.
- Le produit terme à terme applique cette porte à l'amplitude : un coefficient proche de $0$ éteint le canal, un coefficient proche de $1$ le laisse intact. Cette activation à porte remplace les activations usuelles, décrites dans [[Fonctions d'activation]].
- La convolution $1\times1$ mélange l'information entre canaux et rétablit le nombre de canaux de l'entrée, condition nécessaire à l'addition.

```mermaid
flowchart BT
  X["x, entrée de l'unité"] --> D["Convolution dilatée"]
  D --> T["tanh"]
  D --> G["$$\sigma$$"]
  T --> M["$$\odot$$"]
  G --> M
  M --> K["Convolution 1×1"]
  K --> A["Addition résiduelle"]
  X -.->|"raccourci"| A
  A --> Y["sortie de l'unité"]
  K -->|"skip"| SK["vers la somme des skips"]
  classDef entree fill:#f8d7da,stroke:#b02a37,color:#000
  classDef bloc fill:#fff3cd,stroke:#997404,color:#000
  classDef porte fill:#e7e0f5,stroke:#6f42c1,color:#000
  classDef neutre fill:#e9ecef,stroke:#495057,color:#000
  classDef etat fill:#d8f5d8,stroke:#1e7b34,color:#000
  classDef sortie fill:#dbe5ff,stroke:#2b4c9b,color:#000
  class X entree
  class D,K bloc
  class M porte
  class T,G,A neutre
  class SK etat
  class Y sortie
```

Sur le schéma, l'entrée est en rouge, les deux convolutions en ambre, le produit de porte en violet, les activations et l'addition en gris, le vecteur de saut en vert et la sortie en bleu. Le tracé pointillé est la connexion résiduelle, qui contourne la transformation apprise.

La convolution dilatée produit $2C$ canaux : $C$ passent par la tangente hyperbolique, $C$ par la sigmoïde, avec deux jeux de poids distincts, ceux que la formule note $W_{f,k}$ et $W_{g,k}$. C'est une seule couche, dont la sortie se scinde en deux moitiés après coup.

# Modèle

Le conditionnement ajoute une information auxiliaire $\mathbf{h}$ aux deux pré-activations de la porte, dans chaque unité résiduelle.

Le détail des conditionnements est traité dans [[Conditionnement de WaveNet]].

# Remarque

- Sans padding, une convolution dilatée de noyau $K$ (taille du noyau, distincte de l'indice de couche $k$) et de dilatation $d$ raccourcit la séquence de $(K-1)d$ pas, soit de $d$ pas dans WaveNet où $K=2$. L'addition avec $\mathbf{x}$ n'est donc pas possible telle quelle : on tronque $\mathbf{x}$ à ses $T-d$ derniers pas, ou on complète l'entrée par $d$ zéros à gauche, ce qui correspond au [[Padding, stride et dilation|padding causal]] de la [[Convolution causale]].
- L'unité de WaveNet est une variante à porte de la [[Connexions résiduelles|connexion résiduelle]] : le raccourci et l'addition sont ceux d'un bloc résiduel ordinaire, mais la transformation apprise passe par le produit d'une $\tanh$ et d'une sigmoïde au lieu d'une activation simple.
