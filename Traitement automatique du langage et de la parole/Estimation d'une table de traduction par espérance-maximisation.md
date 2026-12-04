#talp-1

# Modèle

La **table de traduction** d'un [[Modèles IBM de traduction|modèle IBM de traduction]] associe à chaque mot cible $c$ et à chaque mot source $s$ la probabilité conditionnelle $t(s \mid c)$ d'observer $s$ comme traduction de $c$. L'objectif est d'estimer la probabilité d'une phrase source $s_1^I$ sachant une phrase cible $c_1^J$, le [[Modèle du canal bruité|canal bruité]] $B_{L_e \to L_s}$ et la segmentation $I$ en paires de segments alignés $(s_i^I, c_i^I)$ :

$$\mathbb{P}(s_1^I \mid c_1^J, B_{L_e \to L_s}, I)$$

L'estimation procède par apprentissage statistique sur un corpus parallèle (bitext) aligné phrase à phrase. L'alignement sous-phrastique, que le corpus ne fournit pas, est une **variable cachée**. Le problème est celui de la poule et de l'œuf :

- si les paramètres du modèle sont connus, l'alignement peut être trouvé ;
- si les alignements sont connus, les paramètres du modèle peuvent être calculés.

# Algorithme

L'estimation applique l'[[Algorithme d'espérance-maximisation]] aux [[Modèles IBM de traduction|modèles IBM]] : contrairement au cas d'un [[Modèles de mélange|mélange]], la variable cachée n'est pas l'appartenance à une composante mais l'alignement des mots entre les deux phrases.

1. Initialiser les paramètres du modèle, par exemple en rendant tous les alignements équiprobables.
2. **Espérance (E)** : avec les paramètres courants, calculer la probabilité de chaque valeur de la variable cachée, c'est-à-dire la probabilité de chaque lien d'alignement.
3. **Maximisation (M)** : réestimer les paramètres par maximum de vraisemblance en comptant chaque lien avec sa probabilité, ce qui donne de nouvelles probabilités de traduction.
4. Revenir à l'étape E jusqu'à ce que la vraisemblance cesse d'augmenter.

# Exemple

Sur un corpus réel, la table apprise associe notamment au mot cible *gens* les mots source suivants, c'est-à-dire $t(s \mid \text{gens})$ :

| Mot source | Probabilité |
|---|---|
| people | 0.781 |
| they | 0.013 |
| those | 0.009 |
| individuals | 0.008 |
| persons | 0.005 |

Sur un corpus jouet de trois paires de phrases :

- *la maison* traduit *the house* ;
- *la maison bleue* traduit *the blue house* ;
- *la fleur* traduit *the flower*.

À l'initialisation, tous les alignements sont équiprobables :

- $t(\text{the} \mid \text{la}) = 0.25$ ;
- $t(\text{house} \mid \text{maison}) = 0.25$ ;
- $t(\text{blue} \mid \text{bleue}) = 0.25$ ;
- $t(\text{flower} \mid \text{fleur}) = 0.25$.

Chaque mot anglais est aligné avec un mot français ; plus le lien est épais, plus il est probable. À l'itération 1 :

- $t(\text{the} \mid \text{la}) = 0.44$ ;
- $t(\text{house} \mid \text{maison}) = 0.42$ ;
- $t(\text{blue} \mid \text{bleue}) = 0.33$ ;
- $t(\text{flower} \mid \text{fleur}) = 0.50$.

L'étape M compte chaque lien pondéré par sa probabilité : *la* et *the* cooccurrent dans les trois paires, donc $t(\text{the} \mid \text{la})$ augmente. L'étape E repondère ensuite les liens avec ces nouvelles probabilités. À l'itération 2 :

- $t(\text{the} \mid \text{la}) = 0.55$ ;
- $t(\text{house} \mid \text{maison}) = 0.48$ ;
- $t(\text{blue} \mid \text{bleue}) = 0.47$ ;
- $t(\text{flower} \mid \text{fleur}) = 0.59$.

Le lien entre *la* et *the* se renforce. Une fois *the* expliqué par *la*, *flower* reste disponible pour *fleur* (principe des tiroirs). À l'itération 5, les liens croisés entre *maison* ou *bleue* et *blue* ou *house* sont écartés et les associations retenues sont *la*–*the*, *maison*–*house*, *bleue*–*blue*, *fleur*–*flower* :

- $t(\text{the} \mid \text{la}) = 0.78$ ;
- $t(\text{house} \mid \text{maison}) = 0.66$ ;
- $t(\text{blue} \mid \text{bleue}) = 0.75$ ;
- $t(\text{flower} \mid \text{fleur}) = 0.78$.

À l'itération 10, l'algorithme converge : la structure sous-jacente émerge sans un seul lien annoté.

- $t(\text{the} \mid \text{la}) = 0.94$ ;
- $t(\text{house} \mid \text{maison}) = 0.84$ ;
- $t(\text{blue} \mid \text{bleue}) = 0.89$ ;
- $t(\text{flower} \mid \text{fleur}) = 0.90$.

```chart
type: line
labels: ["0", "1", "2", "5", "10"]
series:
  - title: "t(the | la)"
    data: [0.25, 0.44, 0.55, 0.78, 0.94]
  - title: "t(house | maison)"
    data: [0.25, 0.42, 0.48, 0.66, 0.84]
  - title: "t(blue | bleue)"
    data: [0.25, 0.33, 0.47, 0.75, 0.89]
  - title: "t(flower | fleur)"
    data: [0.25, 0.5, 0.59, 0.78, 0.9]
```

La table de traduction se lit directement sur le modèle final, par exemple $t(\text{house} \mid \text{maison}) = 0.84$.

# Remarque

La table estimée est directionnelle : elle donne $t(s \mid c)$ dans un sens d'apprentissage donné, et l'apprentissage mené dans l'autre sens produit une table distincte ; les deux alignements obtenus sont ensuite combinés par [[Symétrisation des alignements de mots]].

Sur un corpus réel, l'apprentissage porte sur des millions de paires de phrases et ne demande que quelques itérations de chaque modèle IBM.
