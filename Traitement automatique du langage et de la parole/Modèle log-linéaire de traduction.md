#talp-1

# Modèle

Le modèle log-linéaire de traduction remplace les probabilités du [[Modèle du canal bruité]] par un score qui pondère chaque modèle composant. La phrase cible $c$, la phrase source $s$, le canal bruité $B_{L_c \to L_s}$ et la segmentation $l$ de $s$ et de $c$ en paires de segments alignés $(s_i^l, c_i^l)$ gardent leur rôle, l'indice $i \in I$ repérant le segment dans la segmentation.

La forme probabiliste de départ traite la segmentation par un maximum conjoint avec la phrase cible :

$$c^* \approx \arg\max_{c,l} P(c)\,P(l \mid B_{L_c \to L_s}) \prod_{i \in I} P(s_i^l \mid c_i^l, B_{L_c \to L_s}, l)$$

Chaque facteur reçoit ensuite un exposant, donc un poids multiplicatif :

$$c^* = \arg\max_{c,l} p(c)^{\alpha_1}\, p(l \mid B_{L_c \to L_s})^{\alpha_2} \prod_{i \in I} p(s_i^l \mid c_i^l, B_{L_c \to L_s}, l)^{\alpha_3}$$

Le passage au logarithme transforme le produit en somme pondérée :

$$c^* = \arg\max_{c,l} \left[ \alpha_1 \log p(c) + \alpha_2 \log p(l \mid B_{L_c \to L_s}) + \alpha_3 \sum_{i \in I} \log p(s_i^l \mid c_i^l, B_{L_c \to L_s}, l) \right]$$

Sous sa forme générale, chaque modèle $m$ d'un ensemble $M$ devient un trait doté d'un poids libre $\alpha_m$ :

$$c^* = \arg\max_{c,l} \sum_{m \in M} \alpha_m \log\left( m(s, c, B_{L_c \to L_s}, l, \dots) \right)$$

# Interprétation

Le modèle n'est plus une probabilité : chaque modèle composant devient un trait doté d'un poids libre, et de nouveaux traits peuvent être ajoutés. Le produit des probabilités, transformé en somme de logarithmes, se lit comme le score d'une combinaison linéaire, exactement la forme du [[Modèle log-linéaire conditionnel]] dont les traits sont ici le [[Modèle de langue à n-grammes|modèle de langue]], la table de traduction et le [[Modèle de réordonnancement|modèle de distorsion]].

La factorisation propre du canal bruité est abandonnée au profit des performances : les poids ne sont plus contraints par une normalisation probabiliste, ce qui laisse le champ libre à des traits extérieurs au schéma d'origine.

C'est ce score que maximise le [[Décodage d'une traduction statistique|décodage]]. Les poids $\alpha_m$ sont libres : leur valeur ne découle pas du modèle probabiliste et doit être fixée par [[Réglage des poids d'un modèle de traduction|réglage]].

# Remarque

L'arg max porte conjointement sur la phrase cible et sur la segmentation, notées $(c, l)$ : le score dépend de $l$ par la probabilité de distorsion et par les segments alignés, si bien que maximiser sur $c$ seul laisserait $l$ indéterminé. Le segment cible porte l'indice de son segment, $c_i^l$ avec $i \in I$, dans toutes les équations, y compris la forme probabiliste de départ.
