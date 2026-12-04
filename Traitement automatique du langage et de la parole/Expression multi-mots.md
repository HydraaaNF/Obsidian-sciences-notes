#talp-1

# Définition

Une expression multi-mots est un groupe de mots dont la traduction ne s'obtient pas en traduisant chaque mot séparément : le groupe possède une traduction propre, à traiter comme un tout. Quatre familles se rencontrent en [[Traduction automatique]] :

- les composés, par exemple *pomme de terre* (potato) ;
- les collocations, par exemple *prendre une décision* (make a decision, et non \*take a decision) ;
- les idiomes, par exemple *ne pas être aux pièces* (there is no rush) ;
- les métaphores, par exemple *le pied de la montagne* (the foot of the mountain).

# Interprétation

Repérer ces groupes est un problème général pour toutes les applications du traitement automatique du langage, et pas seulement pour la traduction. La traduction doit donc disposer d'un inventaire de ces groupes et d'une stratégie pour chacun des quatre types.

# Propriétés

- Les composés doivent être traités comme des unités de traduction : *pomme de terre* ne devient pas \*apple of earth. Les figer ainsi revient à les reconnaître comme des expressions figées, reconnaissance que la segmentation en groupes syntaxiques de l'[[Analyse syntaxique en traduction automatique]] précède ordinairement.
- Les entrées de dictionnaire s'enrichissent des composés. *light* est ambigu (adjectifs *léger* ou *clair*, nom *lumière*) ; une entrée *light bulb* donne la traduction correcte *ampoule*, et non \*bulbe de lumière ni \*bulbe légère. Sans cette entrée, il faudrait trancher entre les sens de *light*, ce qui suppose de lire le contexte de la phrase ([[Analyse du contexte en traduction automatique]]).
- Dans une collocation, chaque mot se traduit, mais la base sélectionne son collocatif : *heavy smoker* donne *gros fumeur*, et non \*fumeur lourd.
- Les idiomes emploient les mots au sens non littéral et se mémorisent : *to cry off* donne *se décommander*, *to cry one's heart out* donne *pleurer à chaudes larmes*.
- La mémorisation n'interdit pas les variations : *stop crying your heart out* reste une forme de l'idiome mémorisé et doit être reconnue comme telle.
- Certaines métaphores se traitent de la même façon : *mouth of river* donne *embouchure d'une rivière*, *leg of the table* donne *pied de table*.
