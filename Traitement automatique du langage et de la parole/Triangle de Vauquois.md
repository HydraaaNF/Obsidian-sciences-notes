#talp-1

# Modèle

Le triangle de Vauquois représente les architectures de [[Traduction automatique|traduction automatique]] comme des chemins dans un triangle dont les trois pointes sont la langue source, la langue cible et une représentation intermédiaire.

- Sommet : **Interlingua**, représentation interlinguale indépendante des langues, servant de pivot.
- Côté gauche : **Analysis**, de *Source language* vers le sommet.
- Côté droit : **Generation**, du sommet vers *Target language*.
- Base : **Direct translation**, de *Source language* vers *Target language*.
- Arc horizontal inférieur : **Syntactic transfer**, d'un niveau syntaxique de l'analyse vers le niveau correspondant de la génération.
- Arc horizontal supérieur : **Semantic transfer**, d'un niveau sémantique vers son correspondant.

```mermaid
graph TD
  S["Source language"] -->|"Analysis"| I["Interlingua"]
  I -->|"Generation"| T["Target language"]
  S -->|"Direct translation"| T
```

Les trois approches se distinguent par le chemin suivi dans le triangle.

- **Direct approach** : tous les choix sont faits à un seul niveau.
- **Transfer approach** : la source est analysée jusqu'à un certain niveau, un transfert s'opère à ce niveau, puis la génération produit la cible.
- **Interlingua approach** : la source est analysée jusqu'à une représentation indépendante des langues (langue pivot), à partir de laquelle la cible est générée.

# Propriétés

Chaque niveau d'analyse du triangle correspond à une représentation, du texte brut au sommet ontologique.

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

Le triangle se lit comme une carte des [[Architectures de traduction automatique|architectures de traduction]] : la base porte l'approche directe, un arc horizontal porte les approches par transfert, le sommet porte l'approche par interlingua. Monter le long du côté gauche déplace le transfert vers une représentation plus abstraite, et le côté droit effectue le travail symétrique de [[Génération en traduction automatique|génération]].

L'arc de transfert syntaxique part du niveau où l'[[Analyse syntaxique en traduction automatique|analyse syntaxique]] a établi la structure de la phrase ; l'arc sémantique part d'un niveau où cette structure a reçu une interprétation en termes de sens.

# Remarque

- Le sommet du triangle est un cercle vide dans la représentation usuelle ; il porte ici l'étiquette **Interlingua**, qui nomme la représentation pivot.
- La figure ne dessine que deux transferts, syntaxique et sémantique ; l'échelle complète en distingue neuf, dont la traduction directe à la base et des transferts ascendants, descendants et multiniveaux.
