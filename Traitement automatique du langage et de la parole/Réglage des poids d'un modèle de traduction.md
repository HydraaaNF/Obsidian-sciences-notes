#talp-1

# Définition

Le réglage des poids d'un modèle de traduction consiste à choisir les poids $\alpha_m$ du score d'un [[Modèle log-linéaire de traduction]], score qui combine les modèles par une somme pondérée de logarithmes :

$$\sum_{m\in M}\alpha_m\log\bigl(m(s,c,B_{L_C\to L_S},l,\dots)\bigr)$$

Les valeurs $\alpha_m$ sont optimisées sur un jeu de développement, de façon à maximiser une métrique automatique, le [[Score BLEU]].

# Interprétation

La métrique d'évaluation devient l'objectif d'entraînement : les poids sont réglés pour la qualité mesurée des traductions, et non pour la probabilité des données observées.

Une métrique, pas une perte : le [[Score BLEU]] est constant par morceaux en fonction des poids, si bien qu'il n'offre aucun gradient pour guider l'optimisation.

Les poids sont peu nombreux, une douzaine, et se règlent comme les hyperparamètres d'un réseau de neurones. Plusieurs procédures de recherche existent :

- MERT : recherche linéaire exacte, une direction à la fois ;
- PRO : apprend à ordonner les traductions candidates dans le même ordre que le [[Score BLEU]], les candidates étant fournies par le [[Décodage d'une traduction statistique]] ;
- MIRA : mise à jour en ligne, fondée sur une marge ;
- d'autres procédures du même type.
