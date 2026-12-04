#talp-1

# Définition

Le **codage par paires d'octets** (*byte-pair encoding*, BPE) est un algorithme de [[Tokenisation|tokenisation]] qui construit un vocabulaire de sous-mots situé à un niveau intermédiaire entre les caractères et les mots.

Il s'inspire des techniques de compression de données : partant des caractères, il fusionne de façon répétée les paires de symboles les plus fréquentes jusqu'à atteindre la taille de vocabulaire visée, de l'ordre de 10 000 à 30 000 unités.

Les identifiants de sous-mots ainsi produits sont les unités que le [[Plongement de mots]] représente ensuite dans un espace vectoriel continu.

# Algorithme

```
Découper chaque mot en caractères
Tant que la taille du vocabulaire n'a pas atteint la taille visée (≈ 10 000 à 30 000) :
    Trouver le bigramme le plus fréquent
    Ajouter ce bigramme au vocabulaire
    Remplacer toutes ses occurrences par son identifiant
```

# Interprétation

Le niveau de découpage retenu répond à deux échecs symétriques du découpage extrême :

- au niveau des mots, le vocabulaire est trop grand et les mots inconnus posent problème ;
- au niveau des caractères, la notion de mot se perd et les historiques à considérer deviennent trop longs.

Le BPE cherche donc un compromis : des unités plus petites que les mots, mais plus longues que les caractères, choisies par la fréquence des cooccurrences.

# Propriétés

- Aucun mot inconnu ne subsiste : au pire, un mot s'épelle caractère par caractère.
- La fusion porte à chaque itération sur le bigramme le plus fréquent du corpus, puis sur le bigramme le plus fréquent une fois les occurrences du précédent remplacées.
- Un bigramme ajouté au vocabulaire reçoit un identifiant, qui se substitue à toutes ses occurrences dans le corpus.

# Remarque

La motivation vient de la loi de Zipf : la plupart des mots sont rares et de nouveaux mots apparaissent continuellement, si bien qu'un vocabulaire de mots entiers ne peut jamais être exhaustif, ce qui obligeait les approches statistiques à recourir au lissage et au back-off.
