#talp-1

# Interprétation

Le [[Score BLEU]] compare des séquences de mots et ne capte ni le sens ni la fluidité d'une traduction. D'autres mesures automatiques complètent cette comparaison de surface, dans le cadre de l'[[Évaluation d'une traduction automatique|évaluation d'une traduction automatique]] :

- **TER** (*Translation Edit Rate*) : distance d'édition, celle de la [[Distance de Levenshtein]], complétée par des déplacements de blocs ;
- **METEOR** : distance « sémantique » fondée sur les radicaux, les lemmes et les synonymes ;
- **BERTScore** : distance « sémantique » fondée sur les plongements de mots (*word embeddings*).

La liste n'est pas close. TER reste une mesure de surface, étendant le comptage des opérations d'édition, tandis que METEOR et BERTScore rapprochent des mots de forme différente mais de sens proche.
