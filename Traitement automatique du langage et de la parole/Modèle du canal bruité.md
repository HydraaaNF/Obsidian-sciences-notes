#talp-1
# Modèle

La traduction est vue comme la recherche de la phrase cible $c$ la plus probable sachant la phrase source $s$ et un canal bruité $B_{L_c \to L_s}$ qui relie la langue cible $L_c$ à la langue source $L_s$ :

$$c^* = \arg\max_c \mathbb{P}(c \mid s, B_{L_c \to L_s})$$

La [[Formule de Bayes|règle de Bayes]] factorise cette probabilité en un terme de langue et un terme de traduction :

$$c^* = \arg\max_c \mathbb{P}(c) \times \mathbb{P}(s \mid c, B_{L_c \to L_s})$$

Le terme de traduction se marginalise sur les segmentations $l$ de la paire de phrases en paires de segments alignés :

$$c^* = \arg\max_c \mathbb{P}(c) \times \sum_l \left( \mathbb{P}(l \mid B_{L_c \to L_s}) \prod_{i \in l} \mathbb{P}(s_i^l \mid c_i^l, B_{L_c \to L_s}, l) \right)$$

En approchant la somme par un maximum conjoint sur la phrase cible et la segmentation, on obtient la forme effectivement optimisée :

$$c^* \approx \arg\max_{c,l} \mathbb{P}(c) \, \mathbb{P}(l \mid B_{L_c \to L_s}) \prod_{i \in l} \mathbb{P}(s_i^l \mid c_i^l, B_{L_c \to L_s})$$

Chaque facteur porte un nom :

$$c^* \approx \underbrace{\arg\max_{c,l}}_{\text{Decoder}} \; \underbrace{\mathbb{P}(c)}_{\text{Language model}} \; \underbrace{\mathbb{P}(l \mid B_{L_c \to L_s})}_{\text{Distortion model}} \; \prod_{i \in l} \underbrace{\mathbb{P}(s_i^l \mid c_i^l, B_{L_c \to L_s})}_{\text{Translation table}}$$

Notations :

- $c$ : phrase cible (français cible) ;
- $s$ : phrase source ;
- $B_{L_c \to L_s}$ : canal bruité (français bruit, noise) ;
- $l$ : segmentation de $s$ et de $c$ en paires de segments alignés $(s_i^l, c_i^l)$.

# Interprétation

Le canal fonctionne dans le sens inverse de la traduction : la phrase cible est émise d'abord, puis transmise à travers un canal bruité qui la déforme en phrase source. Traduire revient donc à retrouver la phrase cible la plus plausible parmi toutes celles qui auraient pu produire la phrase source observée.

La factorisation sépare deux savoirs distincts :

- $\mathbb{P}(c)$ est le [[Modèle de langue à n-grammes|modèle de langue]] de la cible : il mesure la fluidité d'une phrase cible indépendamment de la source ;
- $\mathbb{P}(s \mid c, B_{L_c \to L_s})$ est le modèle de traduction : il mesure la probabilité que la source $s$ soit une déformation de la cible $c$, à travers la table de traduction et le modèle de distorsion.

La marginalisation sur $l$ traite l'alignement entre segments comme une variable cachée : toutes les segmentations possibles sont envisagées, pondérées par la probabilité de distorsion $\mathbb{P}(l \mid B_{L_c \to L_s})$, et chacune contribue par le produit des probabilités de ses paires de segments. La table de traduction $\mathbb{P}(s_i^l \mid c_i^l, B_{L_c \to L_s})$ est celle qu'estiment les [[Modèles IBM de traduction]].

L'approximation finale remplace la somme sur $l$ par un arg max conjoint sur $(c, l)$ : au lieu de sommer sur toutes les segmentations, on cherche la meilleure paire phrase cible, segmentation. C'est cette forme jointe que doit résoudre le [[Décodage d'une traduction statistique|décodage]].
