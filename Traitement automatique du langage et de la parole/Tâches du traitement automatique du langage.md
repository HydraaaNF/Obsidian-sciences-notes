#talp-1

# Définition

Le traitement automatique du langage (TAL) regroupe, autour de la [[Traduction automatique|traduction automatique]], des tâches qui prennent du texte naturel en entrée :

- l'identification de la langue, qui détermine dans quelle langue un texte est écrit ;
- la normalisation du texte, qui ramène le texte à une forme canonique avant son analyse (casse, ponctuation, chiffres, encodage) ;
- des outils d'analyse, qui extraient une structure de la phrase :
  - la reconnaissance d'entités nommées, qui repère les noms de personnes, de lieux et d'organisations ;
  - l'étiquetage morphosyntaxique, qui assigne une catégorie grammaticale à chaque mot ;
  - l'analyse syntaxique en dépendances, qui relie chaque mot à son gouverneur ;
  - l'analyse syntaxique en constituants, qui découpe la phrase en groupes emboîtés ;
  - l'analyse sémantique, qui attribue un sens ou un rôle aux unités de la phrase.

# Interprétation

Ces tâches se distinguent par la forme de leur entrée et de leur sortie, dans la typologie des [[Tâches sur les séquences]] :

- l'identification de la langue associe à un texte une étiquette unique, configuration many to one ;
- la normalisation et l'étiquetage morphosyntaxique associent un élément de sortie à chaque élément d'entrée, configuration many to many synchronisée ;
- l'analyse syntaxique associe à une phrase un arbre, configuration many to one ;
- la traduction automatique est la tâche many to many non synchronisée : la sortie n'a pas la longueur de l'entrée et aucun élément de sortie ne correspond à une position donnée de l'entrée.

La traduction est ainsi la tâche séquence à séquence qui mobilise les autres : l'identification de la langue fixe la paire de langues traitée, la normalisation stabilise les formes que l'analyse rencontrera, et les outils d'analyse fournissent les structures dont le transfert a besoin.

# Remarque

- Les trois familles ne jouent pas le même rôle : l'identification de la langue et la normalisation ne produisent pas de structure linguistique, elles conditionnent l'analyse ; seuls les outils d'analyse en produisent une.
- La liste n'est pas close, les tâches d'analyse étant données sans terme ni ordre imposé.
