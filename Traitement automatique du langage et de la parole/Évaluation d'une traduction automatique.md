#talp-1

# Interprétation

Évaluer une [[Traduction automatique|traduction automatique]] revient à trancher si le texte produit est bon, ce qui se fait selon plusieurs critères complémentaires :

- l'**adéquation** au texte source et la **fluidité** du texte cible ;
- l'évaluation fondée sur la tâche à laquelle la traduction est destinée ;
- le **coût** et les **bénéfices** de la traduction.

Ces critères sont déjà difficiles à juger pour un humain, et les évaluations humaines, outre leurs autres défauts, sont coûteuses. D'où le recours à une **métrique automatique**, qui doit réunir trois qualités :

- être rapide ;
- s'appliquer à de nombreuses paires de langues ;
- corréler aussi étroitement que possible avec le jugement humain.

# Remarque

Le bilan de l'évaluation porte sur quatre points qui bornent la portée d'une métrique automatique :

- la **fiabilité** de la métrique, dont le score n'a de valeur que s'il suit effectivement le jugement humain ;
- la **validité selon le niveau** : une métrique calibrée au niveau du corpus ne vaut pas nécessairement au niveau de la phrase, et réciproquement ;
- le statut des **approches avec référence**, comme le [[Taux d'erreur de mots]] ou le [[Score BLEU]] : une référence est-elle disponible, et son emploi est-il justifié ?
- le **problème persistant du contexte** : une évaluation phrase par phrase isole chaque phrase de son contexte, alors que la traduction d'une phrase dépend de ce qui l'entoure.

Ces limites expliquent le recours à des [[Mesures d'évaluation autres que le score BLEU]].
