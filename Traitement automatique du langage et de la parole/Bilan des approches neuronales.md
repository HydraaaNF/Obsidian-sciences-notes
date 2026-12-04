#talp-1

# Interprétation

Le bilan des approches neuronales repose sur quatre choix techniques :

- la probabilité conditionnelle $P(c \mid s)$ est modélisée directement : l'astuce de Bayes du [[Modèle du canal bruité|canal bruité]] disparaît, et avec elle le terme de [[Modèle de langue à n-grammes|modèle de langue]] ;
- l'[[Mécanisme d'attention|attention]] fournit un alignement souple, appris de bout en bout ;
- le [[Décodage par recherche en faisceau|décodage par faisceau]] est un [[Algorithme de Viterbi|Viterbi]] sans hypothèse de Markov ;
- le [[Codage par paires d'octets|découpage en sous-mots]] supprime les mots inconnus.

La grammaire et la fluence sont mieux traitées que dans le [[Bilan des approches statistiques|bilan des approches statistiques]], et ces choix se retrouvent dans l'[[Architecture du Transformer]].

L'[[Approche neuronale classique de la traduction automatique|approche neuronale classique]] est le point de départ de ces quatre choix : elle produisait une sortie par position d'entrée, contrainte que l'attention remplace par un alignement appris.

Ce retour à une loi conditionnelle unique, sans modèle de langue séparé, s'inscrit dans les [[Cycles des paradigmes de la traduction automatique|cycles des paradigmes]] : la traduction directe des origines revient sous une forme apprise, tandis que l'espace vectoriel partagé tient lieu d'interlingua.

# Remarque

Le revers de ces gains :

- l'entraînement est lent, alors que la génération est rapide ;
- le système exige de grands corpus parallèles (bitextes).
