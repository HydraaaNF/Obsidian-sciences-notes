#talp-1

# Algorithme

Le décodage d'une traduction statistique recherche, parmi les phrases cibles possibles, celle dont le score est maximal sous le [[Modèle du canal bruité|modèle du canal bruité]] et le [[Modèle de langue à n-grammes|modèle de langue]]. Il s'appuie sur l'[[Algorithme de Viterbi|algorithme de Viterbi]] : comme la [[Distance de Levenshtein|distance de Levenshtein]], il procède par programmation dynamique, ce qui donne une complexité polynomiale en la longueur de la phrase tant que le réordonnancement est exclu.

Le parcours construit les hypothèses de traduction de gauche à droite, une pile par mot source traduit. Une hypothèse est une traduction partielle de la phrase source, dotée d'un score ; elle s'étend en consommant un ou plusieurs mots source consécutifs, traduits par une entrée de la table de traduction ; le [[Modèle log-linéaire de traduction|modèle log-linéaire]] combine ces probabilités avec des poids.

Deux contraintes pèsent sur la fonction de score pour que ce parcours reste exploitable :

- elle doit être incrémentale : le score d'une hypothèse étendue se calcule à partir du score de l'hypothèse dont elle dérive, sans recalculer toute la traduction ;
- elle doit se calculer avec un historique limité : le modèle de langue ne regarde que les $n-1$ derniers mots cibles, et la table de traduction ne retient qu'une fenêtre bornée de la phrase source.

Le décodage exact explore toutes les hypothèses ; l'heuristique de [[Décodage par recherche en faisceau|recherche en faisceau]] réduit le nombre d'hypothèses conservées par état en n'en gardant que les meilleures. Une implémentation de référence est Moses.

# Interprétation

Une pile regroupe les hypothèses qui ont consommé le même nombre de mots source ; c'est ce nombre qui indexe la pile, les colonnes pouvant être étiquetées par le mot cible produit. Chaque hypothèse ne conserve qu'un historique borné, celui dont le score a besoin :

- les derniers mots cibles produits, pour le modèle de langue ;
- les mots source déjà consommés et leur ordre, pour la table de traduction.

Lorsque deux hypothèses partagent le même historique conservé, elles fusionnent en un seul état, dont on ne garde que le meilleur score : c'est le principe de Viterbi, qui écarte sans perte une hypothèse dominée. La recherche en faisceau borne en outre le nombre d'hypothèses par pile à $B_{max}$.

Le décodage reste polynomial en la longueur de la phrase tant que le [[Modèle de réordonnancement|réordonnancement]] est exclu : autoriser les sauts entre segments fait croître le nombre de chemins à explorer.

# Propriétés

Sans élagage, la complexité au pire est

$$\approx \mathcal{O}\left(H_{TT} \times V^{H_{LM}+1} \times L\right)$$

où $L$ est la longueur de la phrase, $V$ la taille du vocabulaire, $H_{TT}$ la longueur du plus long segment de la table de traduction et $H_{LM}$ l'historique du modèle de langue.

Avec un faisceau de largeur $B_{max}$ par pile, elle devient

$$\approx \mathcal{O}\left(H_{TT} \times B_{max} \times L\right)$$

# Exemple

L'exemple décode la phrase cible « The wild cat eats ». La table de traduction associe à chaque segment source une ou plusieurs traductions cibles, avec leur probabilité :

| Segment source | Traduction | Probabilité |
|---|---|---|
| Le | The | $\mathbb{P}(\text{The} \mid \text{Le}, B) = 1$ |
| sauvage | wild | 0.74 |
| chat | cat | 0.74 |
| mange | eats | 0.5 |
| dévore | eats | 0.3 |
| chat sauvage | wild cat | 0.3 |
| chat mange | cat eats | 0.8 |

Le modèle de langue est un trigramme, c'est-à-dire un historique de deux mots ; les segments font au plus deux mots ; le réordonnancement est exclu. Les options de la table se recouvrent (`chat sauvage`, `chat mange`, `dévore`), si bien que plusieurs lectures de la source restent en concurrence : les deux lectures `Le sauvage chat` et `Le chat sauvage` figurent comme deux hypothèses distinctes de la pile 3, alors que l'ordre imposé interdit de les tirer d'une même phrase. L'exemple est donc un jeu d'alternatives de mots source, et non le découpage d'une phrase source unique.

Les piles se remplissent mot source par mot source, chaque hypothèse étant notée par la traduction cible produite et par les segments source consommés :

- mot 1, cible *The* : hypothèse `The`, segment `Le` ;
- mot 2, cible *wild* : hypothèse `The wild`, segments `Le` puis `sauvage` ;
- mot 3, cible *cat* : hypothèse `The wild cat`, obtenue par `Le` + `sauvage` + `chat` ou par `Le` + `chat sauvage` ;
- mot 4, cible *eats* : cinq découpages en concurrence, qui produisent tous la cible `The wild cat eats` et ne diffèrent que par la segmentation source :
  - `Le` + `sauvage` + `chat` + `mange` ;
  - `Le` + `sauvage` + `chat mange` ;
  - `Le` + `chat sauvage` + `dévore` ;
  - `Le` + `chat sauvage` + `mange` ;
  - `Le` + `sauvage` + `chat` + `dévore`.

Ces découpages diffèrent par la segmentation retenue, donc par le score : la probabilité d'un segment de deux mots ne se déduit pas de celle de ses mots isolés, comme le montre `chat mange` à 0.8 contre $0.74 \times 0.5$ pour `chat` puis `mange`. Les deux premiers conduisent au même état, c'est-à-dire au même historique source `Le sauvage chat mange`, avec un score de traduction de $1 \times 0.74 \times 0.74 \times 0.5 \approx 0.274$ pour le premier et de $1 \times 0.74 \times 0.8 = 0.592$ pour le second ; le facteur du modèle de langue est identique, les mots cibles produits étant les mêmes. La fusion des états identiques ne conserve que le meilleur score, celui du découpage par `chat mange` : la pile du mot 4 compte donc quatre hypothèses, et non cinq.

Le faisceau ne conserve que les meilleures hypothèses de chaque pile, et une hypothèse qui consommerait deux fois le même mot source est éliminée.

# Remarque

- Une pile stocke des hypothèses de traduction cibles : la pile du premier mot source contient l'hypothèse `The` et non le mot source `Le`, la correspondance avec les segments consommés se lisant dans la table de traduction.
- L'élagage est définitif : une hypothèse écartée par le faisceau ne peut pas réapparaître comme préfixe d'une hypothèse d'une pile ultérieure, sinon l'historique conservé cesse d'être cohérent avec la recherche.
