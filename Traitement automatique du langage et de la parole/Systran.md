#talp-1

# Définition

Systran, pour *System translation*, est un système commercial de [[Traduction automatique|traduction automatique]] de la famille des [[Bilan des approches à base de règles|approches à base de règles]] : sa connaissance de traduction est écrite à la main, sous forme de dictionnaires et de règles, et non apprise sur des corpus.

Son architecture repose sur trois composants :

- un noyau indépendant de la langue ;
- des modules de traduction, l'un pour l'analyse du texte source, l'autre pour la génération du texte cible ;
- des dictionnaires bilingues.

# Interprétation

Systran est hérité de l'approche directe, où tous les choix de traduction se font à un seul niveau : il occupe la base du [[Triangle de Vauquois]] et constitue la réalisation industrielle de l'[[Architectures de traduction automatique|architecture directe]].

Ce positionnement explique la charge portée par les dictionnaires : faute de représentation intermédiaire où raisonner, le système doit fixer chaque décision lexicale au moyen d'une ressource dédiée.

# Propriétés

La connaissance linguistique de Systran est répartie en dictionnaires spécialisés, chacun traitant un type de décision :

- dictionnaire principal des radicaux : porte l'information morphologique, syntaxique et sémantique de chaque radical ;
- dictionnaire bilingue de mots simples : fournit la traduction par défaut ;
- dictionnaire d'idiomes : traduit les expressions figées, par exemple *on the one hand* par *d'un côté* ;
- dictionnaire de sémantique « limitée » : fixe les composés, par exemple *machine translation* par *traduction automatique* ;
- dictionnaire d'homographes : désambiguïse une forme selon son contexte ;
- dictionnaire analytique : contient les exceptions ;
- dictionnaire de sémantique conditionnelle : choisit la traduction selon la nature de l'objet, par exemple *to grow* rendu par *grandir*, par *élever* avec un objet animé, ou par *cultiver* pour une plante.

# Algorithme

La traduction se déroule en quatre étapes :

1. prétraitement ;
2. analyse du texte source ;
3. transfert ;
4. génération du texte cible.

# Remarque

La désambiguïsation de Systran est lexicale : chaque décision est portée par un dictionnaire dédié, comme celui des homographes ou celui de sémantique conditionnelle, alors qu'une approche statistique laisse un [[Décodage d'une traduction statistique|décodage]] retenir la traduction qui maximise un score global.
