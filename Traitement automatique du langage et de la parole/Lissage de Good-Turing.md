#talp-1

# Définition

Le lissage de Good-Turing est une méthode de [[Lissage des probabilités|discounting]] qui remplace l'effectif brut $r$ d'un $n$-gramme par un effectif réestimé $r^*$, obtenu à partir du nombre de $n$-grammes d'effectif immédiatement supérieur.

# Propriétés

Soit $n_r$ le nombre de $n$-grammes vus exactement $r$ fois. Pour un $n$-gramme $m_{j-n+1} \dots m_j$ dont l'effectif est $r$, la probabilité lissée vaut :

$$\mathbb{P}_{GT}(m_{j-n+1} \dots m_j \mid C(m_{j-n+1} \dots m_j) = r) = \frac{r^*}{\sum_{k=1}^{\infty} k \, n_k}$$

avec

$$r^* = (r+1)\frac{n_{r+1}}{n_r}$$

Le dénominateur $\sum_{k=1}^{\infty} k \, n_k$ est le nombre total d'occurrences de $n$-grammes dans le corpus.

Pour $r = 0$, l'effectif réestimé vaut $r^* = \frac{n_1}{n_0}$ : les $n$-grammes absents reçoivent une probabilité non nulle, et la masse totale qui leur est réservée est $\frac{n_1}{N}$ avec $N = \sum_{k=1}^{\infty} k \, n_k$.

# Interprétation

Le lissage de Good-Turing répond aux deux difficultés des modèles de langue à $n$-grammes : les mots inconnus et la part disproportionnée des basses fréquences, que décrit la [[Loi de Zipf]]. Au lieu d'ajouter une constante comme le lissage de Laplace ou de retrancher un discount fixe comme l'absolute discounting et le lissage de Kneser-Ney, il déplace l'effectif d'un $n$-gramme vers celui de la classe de fréquence suivante : un $n$-gramme vu $r$ fois est estimé comme s'il avait été vu $r^*$ fois, ce qui prélève de la masse sur les effectifs élevés pour la reverser aux effectifs faibles et aux séquences jamais observées.

Les effectifs réestimés portent sur les probabilités conditionnelles du [[Modèle de langue à n-grammes]].

Le [[Modèle de back-off de Katz]] traite le même défaut par un mécanisme différent : il conserve l'estimation directe des $n$-grammes suffisamment fréquents, affectée d'un facteur de discount, et recourt à un historique plus court, avec un poids de back-off, pour les séquences rares ou absentes.

# Remarque

Dans l'écriture de la probabilité lissée, l'indice de sommation du dénominateur doit être distinct de l'effectif observé $r$ : le dénominateur $\sum_{k=1}^{\infty} k \, n_k$ est le nombre total d'occurrences des $n$-grammes et ne dépend pas de $r$. Une notation qui réutilise $r$ comme indice de sommation laisse croire que le dénominateur dépend de l'effectif du $n$-gramme considéré.
