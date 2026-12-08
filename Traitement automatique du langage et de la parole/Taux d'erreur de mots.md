#talp-1

# Définition

Le taux d'erreur de mots (WER, de l'anglais *word error rate*) est la [[Distance de Levenshtein|distance d'édition]] au niveau des mots entre une hypothèse de traduction et une traduction de référence, toutes deux dans la langue cible, normalisée par la longueur de la référence :

$$
\text{WER} = \frac{S + D + I}{N}
$$

avec $S$ substitutions, $D$ suppressions, $I$ insertions et $N$ mots dans la référence.

# Interprétation

Le WER compte les opérations d'édition mot à mot nécessaires pour transformer l'hypothèse en référence, puis les rapporte au nombre de mots de la référence : la mesure s'exprime donc comme une proportion d'erreurs, nulle quand les deux textes coïncident mot pour mot. C'est la métrique usuelle en reconnaissance de la parole, réemployée ici comme métrique automatique d'[[Évaluation d'une traduction automatique|évaluation d'une traduction automatique]].

# Remarque

Appliqué à la traduction automatique, le WER souffre d'une limite structurelle : il ne s'appuie que sur une référence unique, alors qu'une traduction correcte peut employer d'autres mots ou un autre ordre des mots. Deux traductions également valables sont donc pénalisées dès qu'elles s'écartent littéralement de la référence.
