#talp-1

# Interprétation

Les grands modèles de langue modifient cinq propriétés du problème de traduction :

- le niveau de la phrase est dépassé : le modèle travaille sur un contexte plus large que la phrase à traduire, là où l'[[Analyse du contexte en traduction automatique|analyse du contexte]] devait reconstituer séparément les connaissances du domaine, du monde et du récit ;
- le bitexte n'est plus nécessaire : l'apprentissage se passe de corpus de phrases alignées, ce qui atténue le déséquilibre des ressources entre langues et rend abordables les langues peu dotées ;
- les documents mal formés sont traités en partie : une entrée qui ne respecte pas la phrase canonique reste exploitable ;
- le modèle hallucine ;
- la traduction est trop littérale.

Le premier changement est celui que formalise la [[Formulation unifiée de la traduction par modèle de langue]] : la consigne et la phrase source entrent ensemble dans la condition du modèle de langue, qui devient le traducteur lui-même.

Le deuxième changement rejoint l'[[Apprentissage faiblement supervisé en traduction automatique|apprentissage faiblement supervisé]], mais par un autre moyen : ces méthodes fabriquent ou exploitent des données monolingues pour combler l'absence de bitexte, là où le grand modèle de langue se contente de son pré-entraînement.

Ces changements de propriétés ne suppriment pas les difficultés de mise en place, de maintenance et d'évaluation, qui restent propres au système de traduction et que recense [[Difficultés et perspectives de la traduction automatique]].

# Remarque

Les cinq changements ne vont pas tous dans le même sens : les trois premiers élargissent ce que le système peut traiter, les deux derniers dégradent la sortie. L'hallucination ajoute à la traduction un contenu que la source ne porte pas ; la littéralité y laisse passer la forme de la source au lieu d'une formulation naturelle dans la langue cible. Ces deux défauts sont de sens opposé.
