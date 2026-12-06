# Définition
L'**implication de Rescher-Gaines** est l'opération définie sur $[0, 1]$ par :

$$
I_{RG}(p, q) =
\begin{cases}
1 & \text{si } p \leq q \\
0 & \text{sinon.}
\end{cases}
$$

Elle ne prend que les valeurs $0$ et $1$, contrairement aux [[Implication floue|implications floues]] usuelles qui renvoient un degré intermédiaire.

# Propriétés
- **Résidu d'une conjonction non commutative.** Avec la conjonction $\star$ définie par $\star(p, u) = p$ si $u > 0$ et $\star(p, 0) = 0$ :

$$
I_{RG}(p, q) = \sup\{u \in [0, 1] \mid \star(p, u) \leq q\}.
$$

Cette conjonction est associative et croissante, mais elle n'est pas une [[Norme triangulaire]] : elle n'est pas commutative et $1$ n'y est neutre que d'un côté.

- **Propriétés algébriques.** $I_{RG}$ est décroissante en $p$, croissante en $q$, et vérifie $I_{RG}(p, p) = 1$ ainsi que la propriété d'ordre $I_{RG}(p, q) = 1 \iff p \leq q$. Elle est contraposée pour la négation usuelle : $I_{RG}(p, q) = I_{RG}(1 - q, 1 - p)$.

- **Plus petite ou égale aux R-implications usuelles.** Pour $p \leq q$, toutes valent $1$. Pour $p > q$, $I_{RG}(p, q) = 0$, tandis que l'[[Implication de Gödel|implication de Gödel]] vaut $q$, celle de [[Implication de Goguen|Goguen]] $q / p$ et celle de [[Implication de Łukasiewicz|Łukasiewicz]] $1 - p + q$, toutes supérieures ou égales à $0$.

- **Ni S-implication ni résidu de t-norme.** Une S-implication construite sur une [[Conorme triangulaire]] $\bot$ vérifie $I(p, q) = \bot(1 - p, q) \geq \max(1 - p, q)$, ce qui est incompatible avec $I_{RG}(p, q) = 0$ pour $p > q$. Le point sur les t-normes est détaillé en remarque.

# Interprétation
Sur des règles graduelles, $I_{RG}$ produit une sortie nette : le degré vaut $1$ dès que le degré de la prémisse ne dépasse pas celui de la conclusion, et $0$ sinon. C'est l'implication utilisée quand on veut un résultat en intervalle plutôt qu'une sortie floue.

En [[Inclusion graduelle par une implication floue|inclusion graduelle par implication]], elle réduit l'inclusion à l'[[Inclusion de Zadeh]] :

$$
\deg(E \subset F) = \min_{x \in X} I_{RG}\big(\mu_E(x), \mu_F(x)\big) = 1 \iff \forall x \in X,\ \mu_E(x) \leq \mu_F(x),
$$

et vaut $0$ sinon. Elle transforme de même le degré d'une [[Division de relations floues|division floue]] en seuil : $1$ si toutes les valeurs exigées sont présentes au degré requis, $0$ sinon.

# Remarque
Aucune [[Norme triangulaire]] ne peut avoir $I_{RG}$ pour résidu. Si $T$ est une t-norme et $p > q > 0$, tout $u \leq q$ vérifie $T(p, u) \leq u \leq q$ ; le résidu $\sup\{u \mid T(p, u) \leq q\}$ est donc au moins $q > 0$, alors que $I_{RG}(p, q) = 0$. C'est pourquoi $I_{RG}$ est une implication résiduée au sens large, mais pas une R-implication issue d'une t-norme, et pourquoi elle ne figure pas parmi les R-implications usuelles décrites dans [[Implication de type R]].

# Exemple
Pour $p = 0{,}7$ et $q = 0{,}4$ :

| Implication | Degré |
| --- | --- |
| Rescher-Gaines | $0$ |
| Gödel | $0{,}4$ |
| Goguen | $0{,}571$ |
| Łukasiewicz | $0{,}7$ |

Pour $E = \{1/a,\ 0{,}3/b\}$ et $F = \{1/a,\ 0{,}5/b\}$, l'inclusion de Zadeh est vérifiée et $\deg(E \subset F) = 1$ avec Rescher-Gaines. Avec $F' = \{1/a,\ 0{,}2/b\}$, elle échoue en $b$ et $\deg(E \subset F') = 0$.
