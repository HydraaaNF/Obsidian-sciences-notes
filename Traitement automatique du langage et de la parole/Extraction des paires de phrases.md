#talp-1

# Algorithme

L'extraction construit, à partir des alignements de mots, un ensemble de paires de phrases traduites exploitables par un système statistique.

1. Aligner la paire de phrases dans les deux sens avec un [[Modèles IBM de traduction|modèle IBM de traduction]], puis fusionner les deux alignements par [[Symétrisation des alignements de mots|symétrisation]].
2. Extraire toute [[Paire de phrases consistante avec un alignement de mots|paire de phrases cohérente avec l'alignement]], c'est-à-dire telle qu'aucun mot de la paire ne soit aligné avec un mot extérieur à elle ; les extraire des plus courtes aux plus longues.
3. Scorer chaque paire par sa fréquence relative, c'est-à-dire la probabilité de la phrase source $\bar{s}$ sachant la phrase cible $\bar{t}$ :

$$\mathbb{P}(\bar{s} \mid \bar{t}) = \frac{C(\bar{s}, \bar{t})}{C(\bar{t})}$$

où $C(\bar{s}, \bar{t})$ est le nombre d'occurrences de la paire et $C(\bar{t})$ celui de la phrase cible dans le corpus parallèle ; ce score alimente l'[[Estimation d'une table de traduction par espérance-maximisation|estimation de la table de traduction]].

# Interprétation

L'unité de traduction n'est plus le mot mais un fragment de phrase : les paires capturent le réordonnancement local et les [[Expression multi-mots|expressions multi-mots]], par exemple *chat sauvage* rendu par *wild cat*.

# Exemple

Sur la paire de phrases « Mary did not slap the green witch » et « María no daba una bofetada a la bruja verde », l'extraction énumère les dix-sept paires cohérentes, classées des plus courtes aux plus longues au sens du nombre total de mots de la paire :

- (María, Mary)
- (bruja, witch)
- (verde, green)
- (a la, the)
- (no, did not)
- (daba una bofetada, slap)
- (bruja verde, green witch)
- (María no, Mary did not)
- (daba una bofetada a la, slap the)
- (no daba una bofetada, did not slap)
- (a la bruja verde, the green witch)
- (María no daba una bofetada, Mary did not slap)
- (no daba una bofetada a la, did not slap the)
- (daba una bofetada a la bruja verde, slap the green witch)
- (María no daba una bofetada a la, Mary did not slap the)
- (no daba una bofetada a la bruja verde, did not slap the green witch)
- (María no daba una bofetada a la bruja verde, Mary did not slap the green witch)

# Remarque

- Les paires s'écrivent dans l'ordre source puis cible : (daba una bofetada, slap) est la forme correcte, et non (slap, daba una bofetada), qui inverse les deux langues ; les deux formes totalisant quatre mots, l'inversion ne modifie pas le classement par longueur et ne peut donc s'y justifier.
- La liste complète doit être énumérée : annoncer toutes les paires cohérentes tout en n'en montrant qu'une partie laisse croire à une extraction exhaustive qui n'a pas été faite.
