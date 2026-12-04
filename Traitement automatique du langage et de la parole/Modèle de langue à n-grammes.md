#talp-1
# Modèle

Un modèle de langue à $n$-grammes prédit à quel point une suite de mots $m_1 m_2 \dots m_k$ est bien formée, en lui affectant une probabilité :

$$\mathbb{P}(m_1 m_2 \dots m_k) = \prod_{j=1}^{k} \mathbb{P}(m_j \mid m_{j-1} \dots m_{j-n+1})$$

Chaque facteur est une probabilité conditionnelle estimée par comptage :

$$\mathbb{P}(m_j \mid m_{j-1} \dots m_{j-n+1}) = \frac{C(m_{j-n+1} \dots m_{j-1} m_j)}{C(m_{j-n+1} \dots m_{j-1})}$$

où $C(\cdot)$ compte les occurrences de la séquence dans un corpus.

Un $n$-gramme est une séquence de $n$ mots consécutifs. L'ordre $n$ fixe la longueur de l'historique prise en compte : le modèle est un modèle de Markov limité aux $n-1$ mots précédents.

# Interprétation

Le modèle ne décrit que la langue cible, indépendamment de la langue source : il s'apprend sur des données monolingues, bien plus abondantes que les bitextes.

C'est la [[Formule de Bayes|règle de Bayes]] appliquée à la traduction qui le fait apparaître : dans la factorisation du [[Modèle du canal bruité]], le terme $\mathbb{P}(c)$ est ce modèle de langue, qui mesure la fluidité de la phrase cible.

L'hypothèse de Markov rend l'estimation praticable : au lieu de conditionner chaque mot sur toute l'histoire de la phrase, elle ne le fait dépendre que des $n-1$ mots précédents, si bien que les comptages portent sur des séquences courtes et réutilisables.

# Remarque

Les données sont incomplètes : beaucoup de $n$-grammes plausibles n'apparaissent jamais dans le corpus d'apprentissage, et le comptage direct leur attribue une probabilité nulle, ce qui annule le produit et empêche toute généralisation. Deux remèdes corrigent ce défaut :

- le lissage, qui redistribue de la masse de probabilité vers les séquences absentes, décrit par le [[Lissage de Good-Turing]] ;
- le modèle de back-off, qui estime un $n$-gramme absent en recourant à un historique plus court, décrit par le [[Modèle de back-off de Katz]].
