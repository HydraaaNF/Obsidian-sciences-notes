#talp-1
# Modèle

Les trois grandes formulations de la traduction automatique écrivent la même recherche : choisir la phrase cible $c$ la plus probable, la probabilité étant conditionnée par la source $s$ et éventuellement par une consigne. Seule change la façon de construire la loi conditionnelle, et donc qui porte le modèle de langue.

La formulation statistique factorise la loi par la règle de Bayes, ce qui fait apparaître un modèle de langue de la cible :

$$c^* = \arg\max_c \mathbb{P}(c) \times \mathbb{P}(s \mid c)$$

Le facteur $\mathbb{P}(c)$ est un [[Modèle de langue à n-grammes|modèle de langue]] entraîné sur des données monolingues et $\mathbb{P}(s \mid c)$ en est le terme de traduction ; leur produit est la formulation du [[Modèle du canal bruité]].

La formulation neuronale estime directement la loi conditionnelle, par un seul réseau :

$$c^* = \arg\max_c \mathbb{P}(c \mid s)$$

C'est la sortie directe de l'[[Encodeur-décodeur pour les séquences]] : plus de modèle de langue séparé ni de table de traduction à construire, le modèle de langue disparaît en tant que facteur.

La formulation par grand modèle de langue introduit une consigne dans la condition, à côté de la phrase source :

$$c^* = \arg\max_c \mathbb{P}\bigl(c \mid \text{« Translate into French : » } s\bigr)$$

Le modèle de langue est alors le traducteur lui-même.

Notations :

- $c$ : phrase cible ;
- $c^*$ : traduction retenue ;
- $s$ : phrase source ;
- $\mathbb{P}(c)$ : probabilité de la phrase cible seule, indépendamment de la source ;
- $\mathbb{P}(s \mid c)$ : probabilité que la cible produise la source observée à travers le canal bruité.

# Interprétation

Les deux premières écritures portent sur la **même** loi conditionnelle : la règle de Bayes donne

$$\mathbb{P}(c \mid s) = \frac{\mathbb{P}(c) \, \mathbb{P}(s \mid c)}{\mathbb{P}(s)}$$

et le dénominateur $\mathbb{P}(s)$ ne dépend pas de $c$, donc les deux arg max coïncident. La formulation unifiée s'écrit avec une condition $x$ :

$$c^* = \arg\max_c \mathbb{P}(c \mid x)$$

La différence entre les paradigmes tient entièrement au contenu de $x$ et au mode d'estimation de la loi :

| Paradigme | Condition $x$ | Estimation | Rôle du modèle de langue |
|---|---|---|---|
| statistique | $s$, via la factorisation de Bayes | modèle de langue et modèle de traduction séparés | facteur $\mathbb{P}(c)$ entraîné sur du monolingue |
| neuronal | $s$ | un réseau unique, de bout en bout | absorbé dans la loi conditionnelle |
| grand modèle de langue | consigne suivie de $s$ | un modèle pré-entraîné, utilisé par la consigne | il est le traducteur |

Dans la formulation statistique, le terme apporté par la règle de Bayes sert d'abord à séparer la fluidité de la cible de la fidélité à la source, puisqu'il se calcule sur du texte monolingue sans paire de phrases. Dans la formulation neuronale, la séparation disparaît : le réseau apprend la loi conditionnelle entière sur un bitexte. Dans la formulation par consigne, le terme de Bayes finit par tout faire, le modèle de langue n'étant plus un facteur parmi d'autres mais le système complet, dont la consigne fixe la tâche.

La consigne s'ajoute à la phrase source dans la condition : ce n'est plus la phrase à traduire seule qui détermine la loi, mais la phrase à traduire accompagnée de l'instruction qui nomme la langue cible. La lecture de ce changement de paradigme figure dans les [[Apports des grands modèles de langage en traduction]].
