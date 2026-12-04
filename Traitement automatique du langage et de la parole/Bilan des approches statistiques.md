#talp-1

# Interprétation

Les approches statistiques remplacent les [[Bilan des approches à base de règles|règles écrites à la main]] par un apprentissage sur corpus : une nouvelle paire de langues ne demande qu'un corpus parallèle, les alignements entre mots étant appris sans supervision, par [[Estimation d'une table de traduction par espérance-maximisation|espérance-maximisation]] sur les modèles de traduction. Le principe se résume dans l'adage « il n'y a pas de données comme plus de données » : la qualité vient du volume du corpus, que le [[Modèle du canal bruité|modèle du canal bruité]] exploite en estimant ses probabilités directement sur les données observées ; le [[Modèle log-linéaire de traduction|modèle log-linéaire]], lui, n'estime plus une probabilité unique : chaque modèle y devient un trait doté d'un poids libre, réglé pour la qualité mesurée des traductions. Cette approche fournit les meilleurs résultats jusqu'aux environs de 2016.tant que les données sont disponibles, avant que les [[Bilan des approches neuronales|approches neuronales]] ne prennent le relais.

# Remarque

Le bilan comporte trois limites :

- la disponibilité et le domaine du corpus parallèle conditionnent tout le système ;
- l'absence de connaissance linguistique ou contextuelle ramène à la traduction directe, à la base du [[Triangle de Vauquois|triangle de Vauquois]] ;
- les dépendances longues restent mal captées, les [[Modèle de langue à n-grammes|n-grammes]] et les segments de quelques mots bornant la portée du modèle.
