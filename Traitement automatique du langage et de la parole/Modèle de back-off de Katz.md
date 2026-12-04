#talp-1

# Modèle

Le modèle de back-off de Katz estime la probabilité d'un mot conditionnellement à son historique de $n-1$ mots. Il traite les séquences de mots absentes des données en combinant deux branches : une estimation par comptage, corrigée par un facteur de discount, pour les $n$-grammes suffisamment observés, et un retour à un historique plus court sinon.

$$\mathbb{P}_{bo}(m_j \mid m_{j-1} \dots m_{j-n+1}) =
\begin{cases}
d_{m_{j-n+1} \dots m_j} \frac{C(m_{j-n+1} \dots m_j)}{C(m_{j-n+1} \dots m_{j-1})}, & \text{si } C(m_{j-n+1} \dots m_j) > k, \\[4pt]
\alpha_{m_{j-n+1} \dots m_{j-1}} \mathbb{P}_{bo}(m_j \mid m_{j-1} \dots m_{j-n+2}), & \text{sinon}.
\end{cases}$$

avec :

- $k$ le nombre minimal d'observations (souvent $0$) ;
- $d_{m_{j-n+1} \dots m_j}$ le discount de lissage pour l'ordre $n$ ;
- $\alpha_{m_{j-n+1} \dots m_{j-1}}$ le poids de back-off pour l'ordre $n-1$.

Le poids de back-off vaut :

$$\alpha_{m_{j-n+1} \dots m_{j-1}} = \frac{\beta_{m_{j-n+1} \dots m_{j-1}}}{\sum_{m_j \mid C(m_{j-n+1} \dots m_j) \leq k} \mathbb{P}_{bo}(m_j \mid m_{j-1} \dots m_{j-n+2})}$$

et $\beta$, la masse de probabilité laissée aux continuations non retenues, vaut :

$$\beta_{m_{j-n+1} \dots m_{j-1}} = 1 - \sum_{m_j \mid C(m_{j-n+1} \dots m_j) > k} d_{m_{j-n+1} \dots m_j} \frac{C(m_{j-n+1} \dots m_j)}{C(m_{j-n+1} \dots m_{j-1})}$$

# Interprétation

La première branche est l'estimation par comptage du [[Modèle de langue à n-grammes]], réduite par le discount $d$ : le modèle prélève une fraction de la masse de chaque $n$-gramme observé au lieu de la lui laisser entière. Le terme $\beta$ mesure cette masse prélevée, et le poids $\alpha$ la reverse aux continuations que la première branche écarte, au prorata de la probabilité que leur affecte le modèle d'ordre $n-1$.

Trois conséquences de la forme des équations :

- $\beta$ est la masse disponible pour les continuations non retenues : c'est $1$ diminué de la somme des probabilités discountées des continuations retenues ;
- le dénominateur de $\alpha$ somme les probabilités d'ordre $n-1$ de ces mêmes continuations, si bien que $\alpha$ renormalise la distribution tronquée et que les probabilités des deux branches somment à $1$ ;
- le terme $\mathbb{P}_{bo}(m_j \mid m_{j-1} \dots m_{j-n+2})$ est lui-même une probabilité de back-off : la récursion descend d'un ordre à chaque retour, jusqu'à un historique dont les continuations sont observées.

Le discount $d$ est fourni par un lissage des effectifs, comme celui du [[Lissage de Good-Turing]] : le back-off redistribue vers les ordres inférieurs la masse que ce lissage retire aux séquences observées. Le poids $\alpha$, qui ne dépend que de l'historique, est la quantité consignée comme poids de back-off dans un [[Format de fichier d'un modèle de langue à n-grammes|fichier de modèle de langue]].

# Remarque

La condition de la première branche porte sur l'effectif du $n$-gramme complet, $C(m_{j-n+1} \dots m_j) > k$, et non sur celui de l'historique. $\beta$ somme les continuations d'effectif supérieur à $k$ et $\alpha$ celles d'effectif inférieur ou égal à $k$ : l'une et l'autre partitionnent les continuations sur ce même critère, et une condition portée sur l'historique seul rendrait les deux branches non complémentaires, donc la distribution non normalisée.

Avec la valeur usuelle $k = 0$, la branche directe couvre les $n$-grammes observés au moins une fois et le back-off ne sert que pour les $n$-grammes jamais observés.
