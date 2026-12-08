#talp-1

<div style="font-size:5px; line-height:1.15; column-count:3; column-gap:14px;">

<h2 style="font-size:5px; margin:0 0 2px 0; border-bottom:1px solid #999;">CHEAT SHEET TALP</h2>

<h2 style="font-size:5px; margin:3px 0 1px 0;">Fondements</h2>
<ul style="margin:0 0 4px 10px; padding:0;">
<li><b>TA</b> : texte source → texte cible de même sens. Sortie non alignée sur l'entrée : many-to-many non synchronisée.</li>
<li><b>Ambiguïté</b> : analyse (lexicale, structurelle), transfert (lexical, structurel), génération (lexical, ordre). Ex. <i>to cry</i> ; <i>he saw her shaking hands</i> ; <i>to know</i> ; <i>He likes to swim</i> → <i>Er schwimmt gern</i>.</li>
<li><b>Expressions multi-mots</b> : composés (<i>pomme de terre</i>), collocations (<i>prendre une décision</i>), idiomes (<i>ne pas être aux pièces</i>), métaphores (<i>pied de la montagne</i>). À traiter comme unités.</li>
<li><b>Analyse syntaxique</b> : segmentation en groupes, relations grammaticales, transformations (ex. <i>blue bike</i> → <i>vélo bleu</i>), relations profondes (sujet de <i>visit</i> dans <i>persuade</i> vs <i>promise</i>). Précède la sémantique.</li>
<li><b>Analyse sémantique</b> : rôles (instrument, manière, accompagnement, cause, agent, patient) et traits (humain, animé, liquide). Rôles stables entre langues, fonctions syntaxiques non.</li>
<li><b>Contexte</b> : connaissances du domaine, du monde, contextuelles, temporelles. Une fenêtre de <i>n</i>-1 mots ne suffit pas.</li>
<li><b>Génération</b> : adéquation (fidélité) vs fluidité ; éviter les calques ; choix au niveau de la collocation.</li>
<li><b>Tâches TAL</b> : identification de langue (many-to-one), normalisation et étiquetage (many-to-many synchronisé), analyse syntaxique (many-to-one), TA (many-to-many non synchronisée).</li>
</ul>

<h2 style="font-size:5px; margin:3px 0 1px 0;">Évaluation</h2>
<ul style="margin:0 0 4px 10px; padding:0;">
<li>Critères humains : adéquation, fluidité, tâche, coût/bénéfice. Métrique automatique : rapide, multilingue, corrélée au jugement humain.</li>
<li><b>WER</b> = (S+D+I)/N, entre hypothèse et référence <b>de la même langue cible</b> ; distance d'édition au niveau des mots. Métrique ASR ; pénalise reformulations et réordonnancements.</li>
<li><b>Levenshtein</b> : D(i,j)=min(D(i-1,j)+1, D(i,j-1)+1, D(i-1,j-1)+[a<sub>i</sub>≠b<sub>j</sub>]) ; D(i,0)=i, D(0,j)=j. Remonter du coin inférieur droit pour reconstruire les opérations.</li>
<li><b>BLEU</b> = BP × exp(Σ<sub>n=1..4</sub> (1/4) ln p<sub>n</sub>) ; p<sub>n</sub> = n-grammes clipped / n-grammes hypothèse ; clip = min(occurrences hypothèse, max références) ; BP = exp(min(0, 1 − |ref|/|hyp|)). Corpus-level ; surface, insensible aux paraphrases.</li>
<li><b>TER</b> : édition + déplacements de blocs. <b>METEOR</b> : radicaux, lemmes, synonymes. <b>BERTScore</b> : plongements.</li>
</ul>

<h2 style="font-size:5px; margin:3px 0 1px 0;">Approches à base de règles</h2>
<ul style="margin:0 0 4px 10px; padding:0;">
<li><b>Triangle de Vauquois</b> : direct (source→cible), transfert (analyse jusqu'à un niveau, transfert, génération), interlingua (pivot indépendant des langues). Niveaux : graphémique, morpho-syntaxique, syntagmatique, syntactico-fonctionnel, mixte, logico-sémantique, interlingual, compréhension profonde.</li>
<li><b>Architectures</b> : directe (un seul niveau), transfert (seule à avoir une étape de transfert), interlingua (représentation commune).</li>
<li><b>Systran</b> : règles + dictionnaires (radicaux, bilingue, idiomes, composés, homographes, exceptions, sémantique conditionnelle) ; prétraitement, analyse, transfert, génération ; approche directe.</li>
<li><b>Bilan règles</b> : intelligibilité 47→78 %, correction 40→36 % (anglais-français, 1976-78) ; coûteux ; perd face au statistique sur son domaine d'entraînement.</li>
</ul>

<h2 style="font-size:5px; margin:3px 0 1px 0;">Approches statistiques</h2>
<ul style="margin:0 0 4px 10px; padding:0;">
<li><b>Canal bruité</b> : c* = argmax<sub>c</sub> P(c|s) = argmax<sub>c</sub> P(c)·P(s|c). P(c) = modèle de langue ; P(s|c) = table de traduction × distorsion. Segmentation <i>l</i> latente : argmax<sub>c,l</sub> P(c)·P(l)·∏ P(s<sub>i</sub>|c<sub>i</sub>).</li>
<li><b>IBM 1-5</b> : 1 lexical (t(s|c), alignements équiprobables, EM global) ; 2 positions ; 3 fertilité + NULL ; 4 réordonnancement relatif + classes ; 5 corrige les alignements impossibles. Un-vers-plusieurs : chaque mot source reçoit un mot cible ou NULL. Giza++.</li>
<li><b>EM</b> : alignement = variable cachée ; E = probabilité des liens ; M = réestimation des t(s|c) ; itérer. Directionnel.</li>
<li><b>Symétrisation</b> : aligner dans les deux sens ; intersection (fiable, pauvre), union (rappel, bruit), croissance depuis l'intersection (voisins de l'union).</li>
<li><b>Paires consistantes</b> : aucun mot aligné hors de la paire ; extraction des plus courtes aux plus longues ; score P(s̄|t̄)=C(s̄,t̄)/C(t̄).</li>
<li><b>LM n-grammes</b> : P(m<sub>1</sub>…m<sub>k</sub>)=∏ P(m<sub>j</sub>|m<sub>j-n+1</sub>…m<sub>j-1</sub>) ; comptage ; Markov n-1. Données rares → lissage/back-off.</li>
<li><b>Format SRILM</b> : probabilité log<sub>10</sub>, n-gramme, poids de back-off.</li>
<li><b>Good-Turing</b> : r* = (r+1)·n<sub>r+1</sub>/n<sub>r</sub> ; P = r*/N ; r=0 → n<sub>1</sub>/n<sub>0</sub>.</li>
<li><b>Katz</b> : si C &gt; k, d·C(ngram)/C(history) ; sinon α·P<sub>back-off</sub>(ordre inférieur). β = masse discountée ; α normalise.</li>
<li><b>Réordonnancement</b> : ordre intra-segment appris avec le segment ; inter-segments par distorsion ; portée de saut bornée ; libre → NP-complet.</li>
<li><b>Décodage</b> : Viterbi/DP, piles par mots source consommés, hypothèses, score incrémental et historique borné ; faisceau B ; Moses. Complexité O(H<sub>TT</sub>·V<sup>H<sub>LM</sub>+1</sup>·L) sans élagage, O(H<sub>TT</sub>·B·L) avec faisceau.</li>
<li><b>Log-linéaire</b> : c* = argmax<sub>c,l</sub> Σ<sub>m</sub> α<sub>m</sub> log m(s,c,l) ; poids libres, traits ajoutables.</li>
<li><b>Réglage</b> : poids α<sub>m</sub> optimisés sur dev pour BLEU (constant par morceaux) ; MERT, PRO, MIRA.</li>
<li><b>Bilan stats</b> : apprentissage corpus, pas de règles ; limites : disponibilité/domaine du bitexte, pas de connaissance linguistique (retour au direct), dépendances longues.</li>
</ul>

<h2 style="font-size:5px; margin:3px 0 1px 0;">Neuronal</h2>
<ul style="margin:0 0 4px 10px; padding:0;">
<li><b>Plongements</b> : mot → vecteur dense ; hypothèse distributionnelle ; LSA, word2vec, GloVe ; analogies (king − man + woman ≈ queen).</li>
<li><b>BPE</b> : fusionner les paires de symboles les plus fréquentes ; vocabulaire 10k-30k ; plus de mots inconnus ; compromis caractères/mots.</li>
<li><b>Neuronal classique</b> : LSTM empilés + softmax, une sortie par position d'entrée ; fige l'alignement, interdit réordonnancement/insertion/suppression.</li>
<li><b>Attention</b> : poids a<sub>t,i</sub> sur les mots source, Σ<sub>i</sub> a<sub>t,i</sub>=1 ; alignement souple, latent, appris de bout en bout ; toute la phrase comme fenêtre.</li>
<li><b>Faisceau</b> : P(c|s)=∏<sub>t</sub> P(c<sub>t</sub>|c<sub>&lt;t</sub>,s) ; glouton = B=1 ; B hypothèses ; pas de fusion d'états (historique complet).</li>
<li><b>Bilan neural</b> : P(c|s) directe, plus de Bayes ni de LM séparé ; attention ; faisceau ; BPE ; grammaire/fluence meilleures ; entraînement lent, gros bitextes.</li>
<li><b>Faible supervision</b> : rétro-traduction (monolingue → paires synthétiques), modèle multilingue unique (zéro-shot), TA non supervisée, LLM. Langues peu dotées restent limitées.</li>
<li><b>Formulation unifiée</b> : statistique P(c)P(s|c) ; neuronal P(c|s) ; LLM P(c|consigne,s). Même argmax, change la condition et qui porte le LM.</li>
<li><b>LLM</b> : contexte au-delà de la phrase, plus besoin de bitexte, entrées mal formées ; mais hallucination et littéralité.</li>
<li><b>Difficultés</b> : coût de développement, maintenance, évaluation. Perspectives : ressources, LM multilingues, données et contexte multimédia.</li>
<li><b>Cycles</b> : règles direct→transfert ; statistique retour au direct appris ; neuronal interlingua vectorielle ; LLM pivot anglais. Critère : où s'effectue le transfert.</li>
</ul>

<h2 style="font-size:5px; margin:3px 0 1px 0;">Repères</h2>
<ul style="margin:0 0 4px 10px; padding:0;">
<li>1954 : premier démonstrateur (IBM/Georgetown). 1988 : modèles IBM. 1993 : Brown et al. 2003 : Giza++ (Och &amp; Ney).</li>
<li>Idées de Weaver : universaux (interlingua/espace partagé), cryptographie (canal bruité), sens et contexte (n-grammes puis attention), logique (neurones).</li>
<li>Adage statistique : « il n'y a pas de données comme plus de données ».</li>
</ul>

</div>
