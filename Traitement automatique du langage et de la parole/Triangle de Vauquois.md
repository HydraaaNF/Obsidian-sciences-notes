#talp-1

# Modèle

Le triangle de Vauquois représente les architectures de [[Traduction automatique|traduction automatique]] comme des chemins dans un triangle dont les trois pointes sont la langue source, la langue cible et une représentation intermédiaire.

- Pivot : **Interlingua**, représentation interlinguale indépendante des langues.
- Branche d'analyse : **Analysis**, de *Source language* vers l'interlingua.
- Branche de génération : **Generation**, de l'interlingua vers *Target language*.
- Lien direct : **Direct translation**, de *Source language* vers *Target language*.
- Transfert syntaxique : d'un niveau syntaxique de l'analyse vers le niveau correspondant de la génération.
- Transfert sémantique : d'un niveau sémantique de l'analyse vers son correspondant dans la génération.

Le schéma suivant détaille les niveaux et les deux transferts ; sa disposition est verticale, non triangulaire (mermaid ne place pas librement les nœuds).

```mermaid
graph TD
  S(("Source language"))
  AS["Syntactic level (analysis)"]
  ASem["Semantic level (analysis)"]
  I(("Interlingua"))
  GSem["Semantic level (generation)"]
  GS["Syntactic level (generation)"]
  T(("Target language"))

  S -->|"Analysis"| AS
  AS -->|"Analysis"| ASem
  ASem -->|"Analysis"| I
  I -->|"Generation"| GSem
  GSem -->|"Generation"| GS
  GS -->|"Generation"| T
  S -->|"Direct translation"| T
  AS-. Syntactic transfer .-> GS
  ASem-. Semantic transfer .-> GSem

  classDef source fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef cible fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#4c1d95
  classDef pivot fill:#fef3c7,stroke:#b45309,stroke-width:2px,color:#78350f
  classDef analyse fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
  classDef generation fill:#fce7f3,stroke:#be185d,stroke-width:2px,color:#831843

  class S source
  class T cible
  class I pivot
  class AS,ASem analyse
  class GSem,GS generation

  linkStyle 0,1,2 stroke:#15803d,stroke-width:2px
  linkStyle 3,4,5 stroke:#be185d,stroke-width:2px
  linkStyle 6 stroke:#6b7280,stroke-width:2px
  linkStyle 7,8 stroke:#b45309,stroke-width:2px
```

Les trois approches se distinguent par le chemin suivi dans le triangle.

- **Direct approach** : tous les choix sont faits à un seul niveau.
- **Transfer approach** : la source est analysée jusqu'à un certain niveau, un transfert s'opère à ce niveau, puis la génération produit la cible.
- **Interlingua approach** : la source est analysée jusqu'à une représentation indépendante des langues (langue pivot), à partir de laquelle la cible est générée.

# Propriétés

Chaque niveau d'analyse du triangle correspond à une représentation, du texte brut à la représentation ontologique.

| Niveau d'analyse | Représentation |
|---|---|
| Deep understanding level | Ontological interlingua |
| Interlingual level | Semantic-linguistic interlingua |
| Logico-semantic level | SPA-structures (semantic & predicate-argument) |
| Mixing levels | Multilevel description |
| Syntactico-functional level | F-structures (functional) |
| Syntagmatic level | C-structures (constituent) |
| Morpho-syntactic level | Tagged text |
| Graphemic level | Text |

Les transferts recensés sur cette échelle de niveaux sont au nombre de neuf.

- Conceptual transfer
- Semantic transfer
- Ascending transfer
- Multilevel transfer
- Syntactic transfer (deep)
- Syntactic transfer (surface)
- Semi-direct translation
- Direct translation
- Descending transfer

# Interprétation

Le schéma mermaid est une projection verticale du triangle : la source est en haut, l'interlingua au milieu, la cible en bas. La lecture va de haut en bas : la source traverse les niveaux d'analyse jusqu'à l'interlingua, puis les niveaux de génération jusqu'à la cible. Le lien direct relie la source à la cible sans passer par l'interlingua. Un transfert quitte un niveau d'analyse et rejoint le niveau correspondant de génération ; plus il est proche de l'interlingua, plus la représentation transférée est abstraite. La branche de génération effectue le travail symétrique de [[Génération en traduction automatique|génération]].

Le transfert syntaxique part du niveau où l'[[Analyse syntaxique en traduction automatique|analyse syntaxique]] a établi la structure de la phrase ; le transfert sémantique part d'un niveau où cette structure a reçu une interprétation en termes de sens.

# Remarque

- Le pivot est un cercle vide dans la représentation usuelle ; il porte ici l'étiquette **Interlingua**, qui nomme la représentation intermédiaire.
- Le schéma ne dessine que deux transferts, syntaxique et sémantique ; l'échelle complète en distingue neuf, dont la traduction directe, qui relie la source à la cible sans passer par l'interlingua, et des transferts ascendants, descendants et multiniveaux.
