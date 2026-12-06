# Sommaire — AI for database querying

## 1. Interrogation à préférences
Pourquoi les requêtes booléennes ne suffisent pas, et les deux grandes familles d'approches pour y remédier.
- [[Limites des requêtes booléennes]]
- [[Requête à préférences]]
- [[Approche quantitative des préférences]]
- [[Approche qualitative des préférences]]
- [[Requête skyline]]

## 2. Ensembles flous
La notion d'ensemble flou, sa fonction d'appartenance et les grandeurs qui le caractérisent.

### 2.1 Définition d'un ensemble flou
- [[Logique floue]]
- [[Ensemble flou]]
- [[Indicatrice]]
- [[Fonction d'appartenance]]
- [[Fonction d'appartenance trapézoïdale]]
- [[Ensemble flou fini et discret]]

### 2.2 Propriétés d'un ensemble flou
- [[Support d'un ensemble flou]]
- [[Noyau d'un ensemble flou]]
- [[Coupe de niveau alpha]]
- [[Cardinalité d'un ensemble flou]]
- [[Hauteur d'un ensemble flou]]
- [[Complément d'un ensemble flou]]

## 3. Normes et conormes triangulaires
Les opérateurs qui généralisent la conjonction et la disjonction aux degrés d'appartenance, puis les couples les plus utilisés.

### 3.1 Théorie des normes et conormes
- [[Norme triangulaire]]
- [[Conorme triangulaire]]
- [[Dualité entre norme et conorme triangulaires]]
- [[Incompatibilité avec l'algèbre de Boole]]

### 3.2 Couples de normes et conormes
- [[Norme et conorme de Zadeh]]
- [[Norme et conorme probabilistes]]
- [[Norme et conorme de Łukasiewicz]]
- [[Norme et conorme de Weber]]

## 4. Opérations sur les ensembles flous
Comment combiner des ensembles flous, au moyen de t-normes et t-conormes ou par compromis.

### 4.1 Opérations ensemblistes
- [[Intersection d'ensembles flous]]
- [[Union d'ensembles flous]]
- [[Différence d'ensembles flous]]
- [[Produit cartésien d'ensembles flous]]

### 4.2 Opérateurs de compromis
- [[Opérateur de compromis]]
- [[Moyenne pondérée d'ensembles flous]]
- [[Opérateur OWA]]

## 5. Implications floues
Les généralisations de l'implication aux degrés de vérité, par familles S et R, avec les cas usuels, et l'implication nette de Rescher-Gaines.
- [[Implication floue]]
- [[Implication de type S]]
- [[Implication de Kleene-Dienes]]
- [[Implication de Reichenbach]]
- [[Implication de Łukasiewicz]]
- [[Implication de type R]]
- [[Implication de Gödel]]
- [[Implication de Goguen]]
- [[Implication de Rescher-Gaines]]
- [[Comparaison des implications floues]]

## 6. Inclusions
Comment définir et mesurer l'inclusion entre ensembles flous, au sens de Zadeh ou de façon graduelle.
- [[Inclusion de Zadeh]]
- [[Inclusion graduelle]]
- [[Inclusion graduelle par la cardinalité]]
- [[Inclusion graduelle par une implication floue]]

## 7. Quantificateurs flous
Les quantificateurs linguistiques (*la plupart*, *au moins 5*, …) et l'évaluation des énoncés quantifiés.
- [[Quantificateur flou]]
- [[Quantificateurs flous absolus et relatifs]]
- [[Monotonie d'un quantificateur flou]]
- [[Énoncé quantifié flou]]
- [[Interprétation de Zadeh d'un énoncé quantifié flou]]
- [[Interprétation de Yager par coupes de niveau α]]

## 8. Requêtes floues simples
Les relations floues et l'algèbre relationnelle floue, de la sélection à la division.

### 8.1 Relations floues et opérateurs ensemblistes
- [[Relation floue]]
- [[Algèbre relationnelle floue]]
- [[Produit cartésien de relations floues]]
- [[Union de relations floues]]
- [[Intersection de relations floues]]
- [[Différence de relations floues]]

### 8.2 Opérateurs relationnels
- [[Sélection floue]]
- [[Projection floue]]
- [[Jointure floue]]
- [[Division relationnelle]]
- [[Division de relations floues]]

## 9. SQLf
L'extension floue de SQL : requêtes à un bloc, requêtes imbriquées et division.

### 9.1 Requêtes à un bloc
- [[SQLf]]
- [[Bloc multirelation de SQLf]]
- [[Partitionnement d'une relation dans SQLf]]

### 9.2 Requêtes imbriquées
- [[IN avec sous-requête floue]]
- [[IN flou]]
- [[EXISTS flou]]
- [[Imbrication avec ALL ou ANY]]
- [[ANY flou]]
- [[ALL flou]]

### 9.3 Division
- [[Division en SQL]]
- [[Opérateur CONTAINS]]
- [[Division en SQLf]]
