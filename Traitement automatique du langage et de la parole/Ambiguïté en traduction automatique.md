#talp-1

# Interprétation

En [[Traduction automatique|traduction automatique]], les choix liés à l'ambiguïté ne se posent pas à un seul endroit : ils surgissent à chaque niveau de la chaîne de traitement, et chacun demande une décision différente.

- Pendant l'analyse du texte source :
  - ambiguïté lexicale : un même mot source admet plusieurs sens, donc plusieurs traductions ;
  - ambiguïté structurelle : une même suite de mots admet plusieurs analyses grammaticales.
- Pendant le transfert lexical et structurel entre les langues :
  - choix lexical : un mot source correspond à plusieurs mots de la langue cible, dont les emplois ne se découpent pas comme dans la langue source ;
  - choix structurel : une construction de la langue source se rend par une construction d'une autre nature dans la langue cible.
- Pendant la génération du texte cible :
  - choix lexical : plusieurs mots de la langue cible conviennent pour un même mot source ;
  - ordre des mots : la disposition des mots de la langue cible diffère de celle de la source.

Lever l'ambiguïté structurelle de la source relève de l'[[Analyse syntaxique en traduction automatique|analyse syntaxique]] ; les choix lexicaux de l'analyse relèvent de l'[[Analyse sémantique en traduction automatique|analyse sémantique]] et de l'[[Analyse du contexte en traduction automatique|analyse du contexte]] ; les choix propres à la langue cible se décident à la [[Génération en traduction automatique|génération]].

# Exemple

| Niveau | Type d'ambiguïté | Exemple |
|---|---|---|
| Analyse de la source | lexicale | *to cry* : *to weep* (pleurer) ou *to shout* (crier) |
| Analyse de la source | structurelle | *he saw her shaking hands* : il l'a vue accueillir quelqu'un, ou il l'a vue souffrir du froid |
| Transfert | lexical | *to know* : *connaître* ou *savoir* |
| Transfert | structurel | l'infinitif anglais *He likes to swim* devient en allemand une structure adverbiale, *Er schwimmt gern* |
| Génération | lexical | *grand* : *big*, *large* ou *great* |
| Génération | ordre des mots | *ses mains tremblantes* : *her shaking hands* |

# Remarque

Les trois niveaux recouvrent les trois arcs du [[Triangle de Vauquois]] : analyse de la source, transfert entre langues, génération de la cible. L'ambiguïté n'est donc pas un phénomène propre à une étape : à chaque arc, elle change de forme, ambiguïté d'analyse puis choix de correspondance puis choix de réalisation, ce qui interdit de la traiter comme une résolution unique effectuée une fois pour toutes.
