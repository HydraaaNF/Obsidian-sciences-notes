#talp-1

# Interprétation

La génération est l'étape terminale de la chaîne de [[Traduction automatique|traduction automatique]] : elle produit le texte de la langue cible à partir de la représentation fournie par l'analyse et le transfert, et fixe la forme finale de la phrase. C'est l'arc terminal du [[Triangle de Vauquois]], symétrique de l'analyse : là où l'analyse décompose la source, la génération recompose la cible, et ce dernier arc se retrouve dans les trois [[Architectures de traduction automatique|architectures de traduction]], directe, par transfert et interlingua.

Une bonne traduction doit se lire comme si elle avait été écrite directement dans la langue cible, ce qui impose d'éviter les calques. La génération arbitre pour cela un compromis entre deux exigences opposées :

- la fidélité au texte source, ou adéquation ;
- le naturel de la formulation, ou fluidité.

# Exemple

- Calque, traduction trop littérale : « Much of our debate is based ... » (« Notre débat repose ... ») rendu par « Beaucoup de notre débat est basé ... ».
- Choix qui rendent le texte plus naturel, pour un même adjectif source : « développement rapide » donne « rapid development », « progrès rapides » donne « swift progress », « accès rapide » donne « fast access », « réponse rapide » donne « rapid response ».
- Préférences stylistiques d'une langue : « The possibility of rectification of the fault is presented » se rend par « Nous présentons la possibilité de réparation de la panne », où la même information passe par une phrase verbale plutôt que par une tournure passive.

# Remarque

Le compromis entre adéquation et fluidité se tranche au niveau de la collocation et non du mot isolé : aucun dictionnaire bilingue entrée par entrée ne peut fixer à lui seul la forme du texte cible. C'est cette sortie que les métriques de traduction cherchent ensuite à noter, par exemple le [[Score BLEU]].
