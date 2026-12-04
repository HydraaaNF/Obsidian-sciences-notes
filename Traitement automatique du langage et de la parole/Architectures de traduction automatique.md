#talp-1
# Définition

Trois architectures organisent la traduction d'une langue source vers une langue cible.

- **Approche directe** : tous les choix de traduction sont faits à un seul niveau.
- **Approche par transfert** : la source est analysée jusqu'à un certain niveau, puis un transfert est effectué, puis la cible est générée.
- **Approche interlingua** : la source est analysée jusqu'à une représentation indépendante de la langue (langue pivot), à partir de laquelle la cible est générée.

# Interprétation

Les trois familles se lisent comme trois chemins du [[Triangle de Vauquois]].

- La traduction directe suit l'arête horizontale de base, de la langue source à la langue cible, sans étape intermédiaire.
- L'approche par transfert monte par l'analyse jusqu'à un niveau intermédiaire (transfert syntaxique ou sémantique), traverse ce niveau, puis redescend par la génération.
- L'approche interlingua monte jusqu'au sommet, la représentation pivot, et génère la cible depuis ce sommet.

L'approche directe est celle que met en œuvre [[Systran]].

# Remarque

- L'approche par transfert est la seule des trois à comporter une étape de transfert proprement dite : l'approche directe s'en passe, et l'approche interlingua la remplace par le passage par une représentation commune aux deux langues.
- Le choix d'architecture ne fixe pas le mode de calcul des étapes : le [[Modèle du canal bruité]] formule la même tâche de traduction comme la recherche de la phrase cible la plus probable, sans découper le traitement en niveaux d'analyse.
