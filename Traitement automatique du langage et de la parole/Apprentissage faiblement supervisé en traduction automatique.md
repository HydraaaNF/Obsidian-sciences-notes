#talp-1

# Interprétation

L'apprentissage faiblement supervisé en traduction automatique regroupe les méthodes qui réduisent l'exigence de paires de phrases parallèles : au lieu d'apprendre uniquement sur des bitextes alignés, elles exploitent des corpus monolingues, des paires synthétiques ou un modèle unique partagé entre plusieurs langues. Quatre directions prolongent cette réduction de la supervision.

- Rétro-traduction : le système traduit un texte monolingue de la langue cible vers la langue source, puis s'entraîne sur les paires synthétiques ainsi obtenues. Les données monolingues reviennent au premier plan, comme dans le [[Modèle de langue à n-grammes]], qui s'apprend sur la seule langue cible et fournit déjà la fluidité de la phrase produite.
- Un seul modèle pour plusieurs paires : une architecture unique, celle du [[Architecture du Transformer|Transformer]], traduit des paires qu'elle n'a jamais vues ensemble (zéro-shot), grâce à un espace partagé proche d'une interlingua. Le modèle n'apprend pas une paire par sens de traduction, mais une représentation commune aux langues.
- Traduction automatique non supervisée : l'apprentissage se fait à partir de corpus monolingues seulement, sans paire parallèle fournie en entrée.
- Grands modèles de langage : la traduction devient un effet de bord de la prédiction du mot suivant. Ce cadre rejoint la [[Formulation unifiée de la traduction par modèle de langue]], où une consigne remplace la phrase source et où la sortie reste une suite de mots prédite par le modèle.

# Remarque

Les langues peu dotées restent le cas difficile : un modèle couvrant 200 langues ne supprime pas le manque de données propre aux langues qui en ont le moins, et c'est là que la réduction de la supervision bute sur une limite de ressources plutôt que sur un choix de méthode.

Le zéro-shot et l'apprentissage non supervisé ne se confondent pas : le premier suppose un entraînement multilingue sur d'autres paires, le second n'utilise aucune paire parallèle. La rétro-traduction, elle, fabrique les paires manquantes à partir du monolingue, ce qui la place entre la supervision totale et l'absence de supervision.
