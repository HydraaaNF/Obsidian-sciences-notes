#talp-1

# Algorithme

Le décodeur d'un [[Architecture du Transformer|Transformer]] produit la traduction cible mot par mot : la probabilité d'une séquence cible $c$ sachant la séquence source $s$ se factorise sur les pas de génération,

$$P(c \mid s) = \prod_t P(c_t \mid c_1 \ldots c_{t-1}, s).$$

La [[Génération d'une séquence|génération]] gloutonne choisit à chaque pas le mot le plus probable ; une erreur commise tôt ne peut plus être rattrapée.

La recherche en faisceau conserve à chaque pas les $B$ meilleures traductions partielles, $B$ étant un petit nombre (quelques hypothèses).

# Interprétation

La recherche en faisceau est le décodeur de la [[Décodage d'une traduction statistique|traduction statistique]] sans l'hypothèse de Markov :

- l'état $h_t$ dépend de tout l'historique, si bien que deux hypothèses ne partagent jamais un état ;
- il n'y a ni fusion d'états ni programmation dynamique : seul le faisceau subsiste.

# Remarque

- Le décodage glouton est le cas $B = 1$ du faisceau : une seule hypothèse est conservée, donc aucun retour en arrière n'est possible.
- L'[[Algorithme de Viterbi|algorithme de Viterbi]] fusionne les hypothèses qui partagent un état, ce qui suppose un historique borné ; l'historique complet du décodeur neuronal rend chaque hypothèse unique, et seule la largeur du faisceau limite l'exploration.
