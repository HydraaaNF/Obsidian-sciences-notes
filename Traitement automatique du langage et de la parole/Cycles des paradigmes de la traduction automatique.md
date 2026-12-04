#talp-1

# Modèle

Les quatre niveaux du [[Triangle de Vauquois]] définissent chacun un chemin de la langue source à la langue cible : plus le niveau est haut, plus la représentation intermédiaire est abstraite et indépendante des langues.

| Niveau | Chemin |
|---|---|
| Interlingua | langue source → analyse → interlingua → génération → langue cible |
| Transfert sémantique | langue source → transfert sémantique → langue cible |
| Transfert syntaxique | langue source → transfert syntaxique → langue cible |
| Traduction directe | langue source → traduction directe → langue cible |

Chaque famille d'[[Architectures de traduction automatique|architectures]] se place sur l'un de ces chemins, et la suite des paradigmes est faite d'allers et retours entre les deux extrêmes : la base du triangle, où la source est reliée directement à la cible, et son sommet, où tout passe par une représentation pivot.

# Interprétation

La succession des paradigmes alterne entre traduction directe et interlingua, chaque modèle abandonné revenant plus tard sous une autre forme.

- Les approches à base de règles commencent par la traduction directe, puis passent au transfert ; l'interlingua reste hors de portée, faute d'une représentation du sens réellement indépendante des langues.
- Les approches statistiques reviennent à la traduction directe, mais apprise sur des données au lieu d'être écrite à la main : la [[Formulation unifiée de la traduction par modèle de langue|loi conditionnelle]] se factorise par la règle de Bayes en un modèle de langue et un modèle de traduction.
- Les approches neuronales projettent toutes les langues dans un même espace vectoriel : c'est une interlingua, mais que nul humain ne peut lire.
- Les grands modèles de langue, entraînés surtout sur l'anglais, semblent penser en anglais : l'anglais redevient une langue pivot, comme au sommet du triangle.

```mermaid
graph LR
  R["Règles : direct, puis transfert"] --> S["Statistiques : retour au direct"]
  S --> N["Neuronal : interlingua vectorielle"]
  N --> L["Grands modèles de langue : pivot anglais"]
  L --> R
```

# Remarque

Les quatre idées de Weaver, et la forme qu'elles ont prise dans les paradigmes actuels.

| Idée | Forme actuelle |
|---|---|
| Universaux de langage | L'interlingua, abandonnée par les approches à base de règles ; un espace vectoriel partagé dans les approches neuronales |
| Cryptographie | Le [[Modèle du canal bruité|canal bruité]] des approches statistiques, dont le [[Modèle de langue à n-grammes|modèle de langue]] finit par tout faire |
| Sens et contexte | Une fenêtre de $N$ mots : les n-grammes, puis l'[[Mécanisme d'attention|attention]] sur tout le contexte |
| Logique | Les neurones de McCulloch et Pitts : traduction neuronale, grands modèles de langue |

Le critère qui sépare les paradigmes n'est pas la technique employée mais l'endroit où s'effectue le transfert. Les approches statistiques sont directes alors qu'elles apprennent de bout en bout, parce que leur loi conditionnelle se factorise par Bayes en un modèle de langue et un modèle de traduction, sans représentation intermédiaire ; une approche neuronale est interlinguale alors qu'elle ne construit aucune représentation symbolique, parce que sa couche interne sert de pivot partagé ; un grand modèle de langue redevient un système à pivot alors qu'il produit la cible directement, parce que sa condition passe par l'anglais. Un paradigme peut donc changer de camp sans changer d'étiquette.
