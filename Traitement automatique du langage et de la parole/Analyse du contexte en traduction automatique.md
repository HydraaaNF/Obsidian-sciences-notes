#talp-1

# Interprétation

La traduction d'une phrase mobilise souvent la connaissance du contexte et du domaine, que la phrase seule ne fournit pas : le sens d'un mot, le rattachement d'un adjectif ou d'une proposition relative et le moment visé par un adverbe temporel se décident hors de la phrase à traduire. Ces connaissances se répartissent en quatre ordres.

- Connaissance du domaine (domain knowledge) : elle tranche un rattachement selon les objets dont on parle.
- Connaissance du monde (world knowledge) : elle s'appuie sur les faits généralement admis.
- Connaissance contextuelle (contextual knowledge) : elle relie la phrase à ce qui a été dit.
- Connaissance temporelle (temporal knowledge) : elle situe l'énoncé dans le temps.

Ces décisions ne se déduisent pas des rôles sémantiques que l'[[Analyse sémantique en traduction automatique]] attribue aux groupes : savoir qu'un groupe est l'instrument d'une action ne dit pas si « la glace » désigne la glace, le miroir ou la crème glacée. Figer des groupes entiers comme [[Expression multi-mots|expressions multi-mots]] ne suffit pas non plus, car le rattachement d'un adjectif commun à deux noms dépend du domaine et non de la forme du groupe.

# Exemple

- Choix lexical : « elle regarde la glace » se traduit par *ice*, *mirror* ou *ice cream* selon ce qui est regardé.
- Rattachement adjectival par connaissance du domaine : « blue X and Y » donne « des X et des Y bleus » ou « des X bleus et des Y » selon que la couleur vaut pour les deux ou pour le premier seulement.
- Rattachement adjectival par connaissance du monde : « pregnant women and children » donne « les femmes enceintes et les enfants », l'adjectif ne portant que sur les femmes.
- Proposition relative par connaissance contextuelle : « Peter mentioned the book I sent to Mary » se traduit par « Peter mentioned the book which I sent to Mary » ou par « Peter mentioned to Mary the book which I sent », selon que « to Mary » dépend de l'envoi ou de la mention.
- Adverbe temporel par connaissance temporelle : « We will meet the man you told us about yesterday » et « We will meet the man you told us about tomorrow » diffèrent par le moment de l'entretien, passé dans un cas et à venir dans l'autre.

# Remarque

- Les deux adverbes temporels ci-dessus appellent la même connaissance temporelle : ils ne diffèrent que par l'ancrage du récit, et non par la nature de l'information à retrouver, qui reste la date de l'entretien.
- Un [[Modèle de langue à n-grammes]] ne voit qu'une fenêtre de $n-1$ mots précédents : il capte des régularités locales de la langue, alors que le choix lexical, le rattachement et l'adverbe temporel exigent une information sur le domaine, le monde ou le récit qui n'est pas contenue dans cette fenêtre.
