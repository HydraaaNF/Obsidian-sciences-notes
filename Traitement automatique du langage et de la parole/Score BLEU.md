#talp-1

# Définition

**BiLingual Evaluation Understudy (BLEU)** : substitut automatique d'un évaluateur humain bilingue.

Hypothèse : plus une traduction automatique est proche d'une traduction humaine professionnelle, meilleure elle est.

Objectif : évaluer rapidement un système de traduction automatique.

Principe : comparer une traduction, l'hypothèse, à une ou plusieurs traductions de référence, sur les séquences de mots qu'elles partagent.

Prérequis :

- une mesure de proximité de traduction, inspirée du [[Taux d'erreur de mots|taux d'erreur de mots]] (WER) ;
- un corpus de textes traduits par des professionnels.

Le score est la moyenne géométrique des précisions modifiées sur les $n$-grammes, multipliée par une pénalité de brièveté (BP), avec usuellement $N = 4$ et $w_n = \frac{1}{4}$ :

$$\mathrm{BLEU}(\mathit{hyp}, \mathit{refs}) = \mathrm{BP} \times \exp\left(\sum_{n=1}^{N} w_n \ln p_n\right)$$

$$p_n = \frac{\sum_{g \in n\text{-grams}_{\mathit{hyp}}} \mathrm{count}_{\mathrm{clip}}(g)}{\sum_{g \in n\text{-grams}_{\mathit{hyp}}} \mathrm{count}_{\mathit{hyp}}(g)}$$

$$\mathrm{count}_{\mathrm{clip}}(g) = \min\left(\mathrm{count}_{\mathit{hyp}}(g), \max_{\mathit{ref}\in\mathit{refs}} \mathrm{count}_{\mathit{ref}}(g)\right)$$

$$\mathrm{BP} = \exp\left(\min\left(0, 1 - \frac{|\mathit{ref}|}{|\mathit{hyp}|}\right)\right)$$

# Propriétés

Les $n$-grammes dénombrés sont les séquences contiguës de $n$ mots, de la même nature que ceux du [[Modèle de langue à n-grammes]].

Le clipping borne le compte d'un $n$-gramme de l'hypothèse par son nombre maximal d'occurrences dans une référence. Pour une hypothèse « the the the the the the the » et une référence « The cat is on the mat », $p_1 = \frac{2}{7}$ et non $\frac{7}{7}$ : seules deux occurrences de « the » sont attestées dans la référence.

BP pénalise les hypothèses plus courtes que la référence la plus proche, de longueur $|\mathit{ref}|$ : la précision seule favorise les sorties courtes.

# Exemple

Hypothèse : « I am feeling good ».

Références : « I am happy » et « I am feeling very good ».

| $n$ | $n$-grammes de l'hypothèse | $p_n$ |
|:---:|---|---:|
| 1 | I, am, feeling, good | $\frac{4}{4}$ |
| 2 | I am, am feeling, feeling good | $\frac{2}{3}$ |
| 3 | I am feeling, am feeling good | $\frac{1}{2}$ |
| 4 | I am feeling good | $\frac{0}{1}$ |

Tous les unigrammes sont présents dans une référence ; pour $n = 2$, « feeling good » est absent ; pour $n = 3$, « am feeling good » est absent ; le 4-gramme complet est absent.

$|\mathit{hyp}| = 4$ et les références font 3 et 5 mots : à égalité d'écart on retient la plus courte, d'où $\mathrm{BP} = 1$.

$$\mathrm{BLEU-4} = \mathrm{BP} \times (p_1 p_2 p_3 p_4)^{\frac{1}{4}} = 0$$

Aucun 4-gramme commun : la phrase obtient 0, et un BLEU calculé au niveau de la phrase exige un lissage.

$$\mathrm{BLEU-3} = \mathrm{BP} \times (p_1 p_2 p_3)^{\frac{1}{3}} = \left(1 \times \frac{2}{3} \times \frac{1}{2}\right)^{\frac{1}{3}} \approx 0.69$$

# Remarque

- BLEU semble corrélé à l'évaluation humaine, mais il ne remplace pas celle-ci dans le cadre de l'[[Évaluation d'une traduction automatique|évaluation d'une traduction automatique]].
- Les scores sur des phrases isolées n'ont pas vraiment de sens : la quantité fait la qualité.
- Nombre de références nécessaire : en théorie plusieurs formulations doivent être couvertes ; en pratique, avec un corpus de test assez grand, une seule référence suffit à classer des systèmes similaires.
- Une référence unique pénalise les traductions plus libres, biais que l'ajout de phrases ne supprime pas.
- La précision sur les $n$-grammes reste une mesure de surface ; les [[Mesures d'évaluation autres que le score BLEU|mesures complémentaires]] vont vers des distances « sémantiques » (METEOR, BERTScore), tandis que TER reste une distance d'édition.
- Une amélioration locale du score ne signifie pas nécessairement une meilleure traduction.
- De nombreuses variantes portent sur la tokenisation et le lissage : les scores se rapportent avec l'outil sacreBLEU pour rester comparables.
- Le score a accompagné des progrès majeurs des systèmes de traduction automatique statistique (SMT) sans constituer pour autant la métrique de qualité ultime, et l'évaluation humaine reste nécessaire, surtout au niveau de la phrase.
