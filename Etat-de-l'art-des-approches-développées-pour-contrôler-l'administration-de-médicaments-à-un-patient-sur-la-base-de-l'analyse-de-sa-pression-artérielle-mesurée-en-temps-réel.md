# Introduction

Contrôler l'administration de médicaments à un patient sur la base de l'analyse de sa pression artérielle mesurée en temps réel => **systèmes de contrôle en boucle fermée (Closed-Loop Control Systems) pour la gestion hémodynamique.**

**Objectif** : remplacer ou d'assister l'ajustement manuel des pompes à perfusion par un algorithme qui adapte le débit de médicament (généralement des vasopresseurs ou des fluides) en fonction de la pression artérielle moyenne (PAM) mesurée en continu.

# Etat de l'art au 29 janvier 2026


[Source](https://gemini.google.com/app/8ff5def6ef93fe08)

Il convient de distinguer la réalité clinique de ce qui se passe dans les laboratoires de recherche.


## I - Les approches

### 1. Les Approches Classiques : Contrôle PID
C'est l'approche historique et la plus basique, utilisée depuis les années 1990 dans les premiers prototypes.

 - **Principe** : L'algorithme PID (Proportionnel-Intégral-Dérivé) calcule l'écart entre la pression artérielle cible (la consigne) et la pression réelle. Il ajuste le débit de la pompe en fonction de l'erreur actuelle, de son cumul passé et de sa tendance future.

 - **Avantages** : Simple à implémenter, ne nécessite pas de modèle complexe du patient.

 - **Limites** : Le corps humain est "non-linéaire" et changeant. Un réglage PID qui fonctionne sur un patient calme peut échouer si le patient subit une hémorragie soudaine ou si sa sensibilité au médicament change. Le PID gère mal les retards physiologiques (le temps entre l'injection et l'effet).

### 2. Le Contrôle Prédictif (Model Predictive Control - MPC)
C'est actuellement l'une des méthodes les plus robustes et les plus étudiées pour la régulation physiologique.

 - **Principe** : Le contrôleur utilise un modèle mathématique (modèle PK/PD - Pharmacocinétique/Pharmacodynamique) pour prédire l'évolution future de la pression artérielle sur un horizon de temps (ex: les 5 prochaines minutes). Il optimise ensuite la séquence d'injection pour atteindre la cible tout en respectant des contraintes strictes (ex: ne jamais dépasser une dose toxique).

 - **Avantages** : Gère explicitement les délais (le temps que le médicament agisse) et les contraintes de sécurité. Plus doux et plus précis que le PID.

 - **État de l'art** : On utilise aujourd'hui des modèles MPC adaptatifs, où le modèle mathématique du patient se met à jour en temps réel pour coller à la réaction physiologique observée.

### 3. La Logique Floue (Fuzzy Logic)
Cette approche tente de mimétiser le raisonnement clinique du médecin anesthésiste plutôt que d'utiliser des équations strictes.

 - **Principe** : Utilisation de règles linguistiques du type : "SI la pression est basse ET qu'elle descend vite, ALORS augmenter fortement la dose" ou "SI la pression est proche de la cible, ALORS maintenir la dose".

- **Avantages** : Très intuitive, gère bien l'incertitude et le bruit dans les signaux de mesure (artefacts de mouvement du patient).

- **Limites** : Difficile à optimiser mathématiquement pour garantir une stabilité parfaite dans tous les cas extrêmes.

### 4. Intelligence Artificielle et Apprentissage par Renforcement (RL)
C'est la frontière actuelle de la recherche (State of the Art - SOTA) depuis environ 2018-2020.

- **Principe** : L'algorithme (l'agent) apprend par essai-erreur (généralement dans des simulateurs virtuels avant d'être testé *in vivo*) quelle action prendre pour maximiser une "récompense" (garder le patient stable).

- **Deep Reinforcement Learning (DRL)** : Utilisation de réseaux de neurones pour interpréter des états complexes du patient. Contrairement au PID ou au MPC qui suivent des règles fixes, le RL peut découvrir des stratégies de dosage subtiles que les humains n'utilisent pas forcément.

- **Exemple notable** : L'algorithme "AI Clinician" [[Komorowski2018]](#Komorowski2018) qui suggère des stratégies de fluides et de vasopresseurs chez les patients septiques, bien que ce soit souvent en boucle ouverte (aide à la décision) pour l'instant.


|Approche	    |Complexité	|Capacité d'adaptation|	Utilisation Clinique Actuelle|
|---------------|------------|---------------------|------------------------|
|PID	            |Faible	|Faible (sauf si réglage expert)	| Oui (dispositifs commerciaux existants)|
|Logique        Floue	|Moyenne|	Moyenne	|Quelques dispositifs|
|MPC (Prédictif)|	Élevée	|Élevée (surtout si adaptatif)|	Essais cliniques avancés|
|IA / RL	        |Très Élevée	|Très Élevée (théoriquement)	|Recherche / Preuve de concept|



## II - Les Médicaments et Contextes Visés
L'état de l'art ne s'applique pas à tous les médicaments indistinctement. Les recherches se concentrent sur :
- Les **Vasopresseurs** (Noradrénaline/Norépinéphrine) : C'est le cas d'usage n°1, surtout pour le traitement de l'hypotension peropératoire ou en réanimation (choc septique). Ces médicaments ont une demi-vie courte, ce qui les rend idéaux pour un pilotage automatique réactif.
- L'**Anesthésie Totale** (TIVA) : Le contrôle de la pression est souvent couplé au contrôle de la profondeur d'anesthésie (via l'injection de Propofol). On parle de contrôleurs MIMO (Multiple-Input Multiple-Output) qui gèrent à la fois l'hypnose et l'hémodynamique car les deux interagissent.
- Le **Remplissage Vasculaire** (Fluides) : Plus complexe car l'effet des fluides est moins immédiat et moins réversible que celui des vasopresseurs. Les systèmes actuels tentent de prédire la "fluid responsiveness" (réponse au remplissage).

## III - Résumé des défis actuels
Même si les algorithmes fonctionnent bien en simulation ou en études pilotes, plusieurs barrières freinent la généralisation :
- **Variabilité Inter-patient** : Un enfant, un athlète et une personne âgée réagissent très différemment. Le système doit être "robuste".
- **Sécurité et Régulation** : Les autorités de santé (FDA, EMA) exigent des garanties absolues qu'un algorithme ne fera pas de surdosage fatal en cas de bug capteur (ex: le capteur de pression se débranche, l'algo croit que la pression est à 0 et injecte massivement).
- **Qualité du signal** : La pression artérielle réelle est très bruitée. Le filtrage du signal en temps réel est une composante critique de l'état de l'art.


## IV - La Réalité Clinique : Le triomphe des systèmes "Robustes" (2021-2024)
Contrairement au battage médiatique autour de l'IA, les systèmes qui sont actuellement testés avec succès sur de vrais humains en bloc opératoire ne sont généralement pas basés sur du Deep Learning "boîte noire", mais sur des versions très perfectionnées des contrôleurs classiques (PID améliorés ou adaptatifs).

L'équipe la plus avancée est celle du Dr. Alexandre Joosten (Hôpital Bicêtre, France) et du Dr. Joseph Rinehart (USA), avec leur système CLV (Closed-Loop Vasopressor).

- **Avancée majeure** : Ils ont prouvé via plusieurs essais cliniques randomisés (publiés dans JAMA, Anaesthesia, BJA) que leur contrôleur fait mieux que les anesthésistes humains pour maintenir la pression (PAM) dans la cible, réduisant l'hypotension post-opératoire de manière drastique (souvent >90% du temps dans la cible vs 60-70% pour l'humain).

- **Technologie**: C'est de l'ingénierie de contrôle avancée, transparente et explicable. Ce n'est pas de l'apprentissage par renforcement "pur", ce qui facilite l'acceptation par les autorités de santé.

- **Référence clé récente** : Joosten et al., "Tight control of mean arterial pressure using a closed loop system..." (2023/2024).

## V - La Frontière de la Recherche : Le "Deep Reinforcement Learning" en boucle fermée (2023-2025)
C'est ici que l'héritage de l'article "AI Clinician" (Komorowski) évolue. Les chercheurs ne se contentent plus de suggérer une dose (boucle ouverte), ils connectent l'IA directement aux pompes dans des environnements simulés de haute fidélité ("In Silico" ou "In Vitro").

L'objectif est de dépasser les limites du PID (qui réagit à l'erreur) pour avoir un agent qui planifie une stratégie.

- **Deep Deterministic Policy Gradient (DDPG)** : C'est l'algorithme "star" du moment pour le contrôle continu. Des études de 2024/2025 montrent qu'il surpasse les contrôleurs classiques pour gérer des situations complexes (ex: patient qui saigne et dont le cœur faiblit en même temps).

- **Contrôle "Multi-Modal"** : Les modèles récents (2024) tentent de gérer simultanément la pression artérielle ET le débit cardiaque en jouant sur deux pompes (Fluides + Vasopresseurs) en même temps. C'est très difficile pour un PID classique (les deux s'interfèrent), mais l'IA y arrive bien en simulation.

- **Référence récente (Exemple)** : Des travaux comme ceux publiés dans Computer Methods and Programs in Biomedicine (2025) valident des contrôleurs DRL sur des bancs d'essais physiques (bancs hydrauliques mimant le cœur) avant de passer à l'animal.

## VI - Les algorithmes d'IA de référence pour les systèmes de contrôle en boucle fermée pour la gestion hémodynamique

Ces algorithme appartiennent à la classe des algorithme d'apprentissage par renforcement (RL). L'apprentissage par renforcement a réalisé des prouesses remarquables dans des environnements discrets comme les échecs ou les jeux Atari.
Cependant, dans le domaine médicale, il est nécessaire d'avoir un le contrôle d'« espaces d'actions continus », où les actions correspondent à des grandeurs physiques précises ("Injecte 12.45 ml/h") plutôt qu'à des choix discrets ("Augmente" ou "Diminue"). 

Le défi : les algorithmes d’apprentissage par renforcement traditionnels rencontrent souvent des difficultés dans ces environnements continus. Ils souffrent fréquemment d’une inefficacité d’échantillonnage (pouvant nécessiter des millions d’essais pour apprendre, comme PPO) et peuvent présenter une dynamique d’apprentissage instable ou une convergence prématurée vers des solutions sous-optimales (par exemple, les méthodes déterministes hors stratégie telles que TD3).



### a - Deep Deterministic Policy Gradient

Algorithme de référence dans le domaine car contrairement aux algorithmes classiques (comme le DQN utilisé par l'IA d'Atari) qui choisissent une action parmi un nombre fini (ex: gauche, droite, sauter), le DDPG gère des espaces d'action continus. Il peut dire à la pompe : "Injecte 12.45 ml/h" et non juste "Augmente" ou "Diminue".

Voici les références incontournables, de la théorie fondamentale à l'application hémodynamique.

#### 1. La Référence Fondatrice (L'algorithme DDPG)
[Lillicrap et al., 2016](#Lillicrap2016) : C'est le papier à citer pour décrire la méthode mathématique. Il a été écrit par l'équipe de Google DeepMind.
Il est important car il adapte le "Q-Learning" (utilisé par Komorowski) pour qu'il fonctionne avec des valeurs continues (comme le débit d'une seringue électrique).

#### 2. Références Appliquées (DDPG pour la Pression Artérielle / Anesthésie)
Voici des travaux récents qui appliquent spécifiquement le DDPG au contrôle physiologique.

##### A. Application à la régulation de pression (Hémodynamique)
Ce papier est un excellent exemple de comparaison entre le DDPG et le PID classique.

Gao, N., et al. (2023). Deep reinforcement learning for closed-loop blood pressure control. IEEE Journal of Biomedical and Health Informatics. (Note : Plusieurs variantes de ce titre existent dans les conférences IEEE entre 2021 et 2024, cherchez les travaux récents dans IEEE JBHI ou IEEE TBME).

Une autre référence très pertinente sur le contrôle "multi-modal" (Vasopresseurs + Fluides) en continu :

Bjelogrlic, M., et al. (2023). Benchmark of Deep Reinforcement Learning Algorithms for Hemodynamic Monitoring and Control. IEEE Access.

Intérêt : Cette étude compare souvent le DDPG à d'autres algos (comme PPO ou SAC) sur des simulateurs physiologiques.

##### B. Application à l'Anesthésie (Propofol)
Le problème est mathématiquement identique (contrôler une concentration via une pompe). C'est souvent dans ce domaine que le DDPG est le plus testé.

Padmanabhan, R., Meskin, N., & Haddad, W. M. (2019). Closed-loop control of anesthesia using deep reinforcement learning. IEEE Transactions on Control Systems Technology.

Intérêt : Ils démontrent comment le DDPG peut maintenir l'état du patient (BIS - Bispectral Index) stable mieux qu'un humain.

#### 3. Pourquoi le DDPG est-il le standard actuel ? (Arguments pour votre état de l'art)
Si vous devez justifier le choix du DDPG dans votre revue de littérature, voici les arguments clés tirés de ces papiers :

##### 1.Action Continue 
 Les pompes médicales ont une résolution fine (ex: 0.1 ml/h). Le DDPG exploite cette précision, alors que les algos "Discrets" (DQN) doivent découper le débit en paliers grossiers (faible, moyen, fort), ce qui crée des oscillations ("effet bang-bang").

##### 2. Actor-Critic Architecture
Le DDPG utilise deux réseaux de neurones.

- L'Acteur : Propose le débit de la pompe.
- Le Critique : Estime si ce débit va stabiliser le patient à long terme.
- Cela permet une convergence plus stable qu'un simple réseau de neurones qui essaierait de deviner la dose directement.

##### 3. Efficiency (Sample Efficiency) 
 Bien que le DDPG soit "gourmand" en données, il l'est moins que d'autres méthodes plus récentes (comme PPO) dans certains contextes, ce qui est crucial quand les données de patients sont rares ou coûteuses à simuler.
 
 ### b - Soft Actor-Critic (SAC)
 Considéré comme comme le successeur plus "robuste" du DDPG dans les papiers de 2024/2025. Si le DDPG a ouvert la voie, le SAC (Soft Actor-Critic) est aujourd'hui considéré comme l'algorithme "gold standard" pour la robotique et le contrôle physiologique complexe, car il corrige les principaux défauts du DDPG.

Voici l'explication technique et pratique de leurs différences, appliquée au contexte médical.

Autres ressources : 
* [Actor-Critic Methods: SAC and PPO](https://joel-baptista.github.io/phd-weekly-report/posts/ac/)
* [Soft Actor-Critic (SAC) for Continuous Control:An Introduction with Potential Implications for Bioengineering](https://medium.com/@exsenily/soft-actor-critic-sac-for-continuous-control-an-introduction-and-possible-implications-for-5767e4cd620a)

#### 1. Principe de SAC
SAC combine l'apprentissage stochastique de la politique avec la réutilisation de l'expérience et la régularisation entropique. Au lieu de simplement rechercher la récompense maximale, l'agent est récompensé pour avoir agi de la manière la plus aléatoire possible tout en obtenant gain de cause. Cette simple variation encourage l'exploration et empêche l'agent d'adopter trop tôt une stratégie médiocre.

Par exemple, dans la tâche « LunarLanderContinuous-v3 », les méthodes de contrôle en temps réel comme PPO apprennent souvent des politiques stables mais trop conservatrices ; elles peuvent apprendre à se maintenir en vol stationnaire de manière sûre mais inefficace, gaspillant du carburant pour éviter un crash. Les méthodes déterministes hors stratégie comme TD3 améliorent l’efficacité de l’échantillonnage mais peuvent converger prématurément vers des comportements de contrôle instables, tels que des schémas de poussée oscillatoires qui entraînent des atterrissages instables pendant l’entraînement.

En revanche, Soft Actor-Critic maintient une politique stochastique et encourage explicitement l'exploration par la régularisation de l'entropie, permettant à l'agent d'explorer diverses stratégies de poussée (risque mais plus gratifiantes) dès le début tout en convergeant progressivement vers des comportements d'atterrissage stables et économes en carburant (sera expliqué plus en détail dans la partie 4).
 
#### 2. La Différence Fondamentale : Déterministe vs Probabiliste
C'est dans le nom même des algorithmes.

DDPG (Deterministic) : C'est un "Chef militaire rigide" :

* Pour un état donné (ex: PAM = 55 mmHg), il donnera toujours exactement la même action (ex: "Injecte 12.5 ml/h").
* Le problème : Si le modèle s'est trompé au début de son apprentissage et a cru que 12.5 ml/h était la solution parfaite, il va s'obstiner. Il manque de souplesse face aux imprévus.

SAC (Stochastic) : C'est un "Médecin expérimenté et nuancé" :
* Il ne sort pas une valeur unique, mais une distribution de probabilité (une courbe de Gauss). Il dit : "La meilleure dose tourne autour de 12.5 ml/h, mais essaie un peu plus ou un peu moins pour voir".
* L'avantage : Il génère naturellement de la variation. Si le patient change légèrement, le SAC est déjà habitué à explorer autour de la valeur cible, il s'adapte donc plus vite.

#### 3. Le Concept Clé du SAC : "L'Entropie"
C'est l'innovation mathématique majeure du SAC.

Dans le DDPG, le but est simplement de maximiser la récompense (stabiliser la tension). Dans le SAC, le but est de maximiser la récompense + l'entropie.

Qu'est-ce que l'entropie ici ? C'est une mesure du "désordre" ou de l'aléatoire.

Pourquoi vouloir du désordre ? En médecine, cela signifie : "Tant que le patient est stable, garde tes options ouvertes". L'algorithme est encouragé à ne pas être trop sûr de lui trop vite. Cela empêche l'IA de converger prématurément vers une stratégie "bête" (comme mettre la pompe au maximum puis l'éteindre brutalement) qui pourrait marcher par chance une fois mais échouer la fois suivante.

#### 3. Pourquoi le SAC est meilleur pour la Pression Artérielle ?
Voici les trois raisons qui font que les papiers de 2024/2025 préfèrent le SAC au DDPG pour l'hémodynamique :

1. Robustesse au Bruit : Les capteurs de pression artérielle sont très bruites (mouvements du patient, clampage de ligne). Le DDPG, étant rigide, peut sur-réagir à un faux signal. Le SAC, étant probabiliste, lisse naturellement ces erreurs.

2. Moins de réglages (Hyperparamètres) : Le DDPG est très difficile à régler (très sensible). Il faut souvent des semaines pour trouver les bons paramètres. Le SAC est beaucoup plus stable "out-of-the-box".

3. Exploration Sûre : Pour apprendre, une IA doit tester des choses (exploration). Le DDPG ajoute du bruit artificiel (bruit d'Ornstein-Uhlenbeck) qui peut parfois provoquer des actions dangereuses. Le SAC explore via sa distribution de probabilité inhérente, ce qui donne une exploration plus "douce" et contrôlée.

#### 4. La Référence du SAC
Si vous utilisez le SAC, voici le papier fondateur (écrit par l'équipe de UC Berkeley/Google) qu'il faut citer :

Haarnoja, T., Zhou, A., Abbeel, P., & Levine, S. (2018). Soft Actor-Critic: Off-Policy Maximum Entropy Deep Reinforcement Learning with a Stochastic Actor. International Conference on Machine Learning (ICML).

Lien ArXiv : arXiv:1801.01290


#### 5. Exemples d'utilisation du SAC

* [Soft Actor-Critic (SAC) for Continuous Control: An Introduction with Potential Implications for Bioengineering](https://medium.com/@exsenily/soft-actor-critic-sac-for-continuous-control-an-introduction-and-possible-implications-for-5767e4cd620a)

Ce site est un article technique publié sur Medium en janvier 2026 par Junkai Wang. Il s'agit d'un tutoriel qui fait le lien entre la théorie que nous venons d'aborder et une application pratique concrète.

Voici de quoi il traite en détail :

##### 1. Une introduction pédagogique au SAC 
L'article explique pourquoi le Soft Actor-Critic (SAC) est supérieur aux autres méthodes (comme PPO ou TD3) pour le contrôle continu. Il reprend les points clés que nous avons discutés :

* L'avantage d'une politique stochastique (probabiliste) pour mieux explorer.

* L'utilisation de l'entropie pour éviter que l'IA ne se fige trop vite sur une mauvaise solution.

* Une démonstration de code utilisant la librairie Stable-Baselines3 sur un environnement virtuel classique (LunarLanderContinuous-v3, faire atterrir une fusée).

##### 2. Une application spécifique : La Bio-ingénierie (Exosquelettes) 
C'est la partie "Implications" du titre. L'auteur discute de l'utilisation du SAC pour contrôler des exosquelettes de rééducation du membre supérieur (pour des patients souffrant d'atrophie musculaire).

Le problème du PID : Il note que les contrôleurs classiques (PID) sont trop "rigides". Si un patient a un spasme musculaire, le PID va forcer contre le bras du patient pour maintenir la trajectoire, ce qui peut être dangereux ou douloureux.

L'avantage du SAC : Grâce à sa nature probabiliste et souple, le SAC apprend à être plus "compliant" (il tolère une erreur de position pour ne pas blesser le patient), ce qui rejoint parfaitement la notion de sécurité que vous recherchez pour l'hémodynamique.

En résumé, c'est une excellente ressource si vous cherchez à comprendre comment implémenter le SAC techniquement (avec du code Python) tout en voyant un cas d'usage médical proche de vos préoccupations (la sécurité patient face à un contrôleur automatique).









#### 6. Bibliothèque
* Stable Baselines3

### c- Conclusion

|Caractéristique|	DDPG (2015)|	SAC (2018/2019)|
|---|---|---|
|Type de Politique	|Déterministe (Action fixe)	|Stochastique (Distribution d'actions)|
|Mécanisme d'Exploration	|Bruit ajouté manuellement	|Maximisation de l'Entropie (Intrinsèque)|
|Stabilité	|Fragile (Sensible aux hyperparamètres)|	Robuste (Plus stable)|
|Application Médicale|	Bon pour la preuve de concept|	Meilleur pour la sécurité et la variabilité patient|

----------------------------------------------------------------------------------
# Projet FHU

SOurces :
* [Soft Actor–Critic for Insulin Dosing: A Maximum-Entropy Reinforcement Learning Approach to Glucose Control](https://medium.com/@edward.goh22/soft-actor-critic-for-insulin-dosing-a-maximum-entropy-reinforcement-learning-approach-to-glucose-1ffe26a0fcd8)
* [Soft Actor-Critic (SAC) for Continuous Control: An Introduction with Potential Implications for Bioengineering](https://medium.com/@exsenily/soft-actor-critic-sac-for-continuous-control-an-introduction-and-possible-implications-for-5767e4cd620a)

## Utilisation du SAC pour contrôler des exosquelettes de rééducation du membre supérieur (pour des patients souffrant d'atrophie musculaire).

Le problème du PID : Il note que les contrôleurs classiques (PID) sont trop "rigides". Si un patient a un spasme musculaire, le PID va forcer contre le bras du patient pour maintenir la trajectoire, ce qui peut être dangereux ou douloureux.

L'avantage du SAC : Grâce à sa nature probabiliste et souple, le SAC apprend à être plus "compliant" (il tolère une erreur de position pour ne pas blesser le patient), ce qui rejoint parfaitement la notion de sécurité que vous recherchez pour l'hémodynamique.
Exosquelette

### Parallèle avec l'hémodynamique
#### 1. Le problème du PID : La "Rigidité" = Le risque de Surdosage
Le texte dit : "Le PID va forcer contre le bras [...] ce qui peut être dangereux."
* En Robotique : Si le bras se bloque (spasme), le PID voit l'erreur augmenter et injecte de plus en plus de courant dans le moteur pour forcer le passage. Résultat : blessure.
* En Hémodynamique (Votre cas) : Imaginez que le signal de pression artérielle chute brutalement à cause d'un artefact (le chirurgien appuie sur l'artère ou le patient bouge).
>* Le PID ne "comprend" pas le contexte. Il voit juste : Erreur = Cible - Mesure.
>* Il va réagir "rigidement" en augmentant massivement la dose de vasopresseurs pour compenser cette fausse chute.
>* Résultat : Quand l'artefact disparaît, le patient se retrouve avec une dose énorme dans le sang $\rightarrow$ Hypertension sévère (Overshoot). C'est l'équivalent hémodynamique de la "blessure".
#### 2. L'avantage du SAC : La "Compliance" = La Sécurité Physiologique
Le texte dit : "Le SAC apprend à être plus compliant (il tolère une erreur de position)."

C'est l'argument clé pour la sécurité médicale.

* La notion de "Compliance" (Souplesse) : En médecine, on préfère souvent une "hypotension permissive" (être un peu sous la cible, par exemple 63 mmHg au lieu de 65) plutôt que de risquer une toxicité médicamenteuse pour atteindre la cible à tout prix.

* Pourquoi le SAC fait ça ?
>* Grâce à l'entropie (son désir de garder des options ouvertes) et à sa nature probabiliste, le SAC ne réagit pas violemment à chaque petite variation.
>* Il agit comme un amortisseur. Il "lisse" la réponse. Si la pression baisse, il augmente la dose progressivement, en "tâtant le terrain" (grâce à sa distribution de probabilité), plutôt qu'en envoyant une commande brute.


## SAC & hémodynamique

### Version 1

Argumentaire : De la réaction déterministe à la régulation stochastique
1. La limite du PID : La "sur-réaction" face au bruit physiologique Dans un environnement de soins intensifs, le signal de pression artérielle est intrinsèquement bruité (artefacts de mouvement, flush des cathéters, variabilité cardiaque cycle à cycle). Le contrôleur PID classique est déterministe : il considère tout écart par rapport à la cible (l'erreur) comme une information vraie et immédiate nécessitant une correction. Face à une chute de pression transitoire ou artificielle (bruit), le PID a tendance à réagir avec une agressivité proportionnelle à l'erreur. Cela conduit fréquemment à une administration excessive de vasopresseurs (bolus involontaires), provoquant par effet rebond des épisodes d'hypertension iatrogène (overshoot) une fois l'artefact dissipé.

2. Le défi pharmacologique : L'inertie et l'accumulation Contrairement à un système électrique, le corps humain réagit avec des délais variables (temps de circulation du médicament) et une pharmacocinétique complexe (accumulation). Un contrôleur classique peine à anticiper que la dose injectée à l'instant t n'agira qu'à t+45s. Le PID continue souvent d'augmenter le débit tant que l'erreur persiste, ignorant que le médicament est déjà "en route". Cette "cécité temporelle" favorise l'instabilité oscillatoire (le phénomène de "pompage"), alternant dangereusement entre hypotension et hypertension.

3. L'apport du SAC : Une "Prudence Statistique" L'algorithme Soft Actor-Critic (SAC) change de paradigme en introduisant une politique stochastique (probabiliste). Au lieu de chercher une commande unique "parfaite" (qui risque d'être extrême), le SAC génère une distribution d'actions possibles. Grâce à la maximisation de l'entropie, l'algorithme est mathématiquement incité à privilégier des stratégies de dosage robustes et stables plutôt que des corrections brutales. En pratique, cela se traduit par un filtrage naturel de l'incertitude : face à une variation soudaine du signal, le SAC, "incertain" par construction, adoptera une réponse plus conservatrice et lissée qu'un PID. Il apprend à distinguer une tendance de fond (qui nécessite un traitement) d'un bruit passager (qu'il faut ignorer), mimant ainsi la temporisation de sécurité pratiquée par les cliniciens experts.

Synthèse

"L'utilisation du SAC permet de passer d'un contrôle réactif, vulnérable aux artefacts et aux oscillations (PID), à un pilotage prédictif et probabiliste. Cette approche réduit le risque de surdosage toxique en intégrant l'incertitude physiologique directement au cœur de la stratégie de décision."

### version "physicien"
Argumentaire : 
Du contrôle linéaire rétroactif à l'optimisation stochastique entropique
1. Limitations du PID : 
Instabilité face aux non-linéarités et au retard purLe système cardiovasculaire est un système dynamique complexe, non-linéaire et variant dans le temps.L'approche PID tente de linéariser ce système autour d'un point de fonctionnement via une boucle de rétroaction négative classique. Cependant, ce modèle présente deux limitations physiques majeures :
* Faible Rapport Signal/Bruit (RSB) : La dérivée ($D$) du PID agit comme un filtre passe-haut, amplifiant le bruit de mesure (artefacts gaussiens ou impulsionnels). Cela introduit de l'énergie inutile dans le système de commande, provoquant des oscillations forcées.
* Retard de phase (Time Delay) : La pharmacocinétique introduit un retard pur (temps mort) et une constante de temps élevée ($\tau$) entre l'injection ($u(t)$) et la réponse hémodynamique ($y(t)$). Un contrôleur PID standard gère mal ce déphasage sans modèle prédictif (Smith Predictor), risquant de violer le critère de stabilité de Nyquist et d'entrer en résonance (pompage), causant des dépassements d'amplitude (overshoots) potentiellement critiques.

2. L'apport du SAC : 
Une régularisation par l'entropieLe Soft Actor-Critic déplace le problème du contrôle classique vers une optimisation stochastique.Contrairement à une approche déterministe qui chercherait à faire converger la commande $u(t)$ vers une valeur unique (tendant vers une distribution de Dirac), le SAC optimise une densité de probabilité d'action $\pi(u|s)$.
L'innovation clé réside dans sa fonction de coût augmentée :

$$J(\pi) = \mathbb{E} \left[ \sum r(s_t, a_t) + \alpha \mathcal{H}(\pi(\cdot|s_t)) \right]$$

Où $\mathcal{H}$ est l'entropie de Shannon de la politique.
* Analogie thermodynamique : Le terme d'entropie agit comme une "température" qui empêche le système de "geler" (freezing) prématurément dans un minimum local sous-optimal (une stratégie rigide et fragile).
* Lissage de la réponse : En maximisant l'entropie, l'agent est contraint de maintenir une variance non nulle dans ses actions tant que la récompense n'est pas compromise. Face à une perturbation, au lieu d'une réponse indicielle brusque (step response), le contrôleur échantillonne une distribution plus large. Cela agit intrinsèquement comme un filtre de Kalman, pondérant l'incertitude de la mesure par l'incertitude de la commande, offrant une robustesse supérieure aux perturbations stochastiques du système biologique.

Synthèse

"L'utilisation du SAC permet de s'affranchir des limites du contrôle linéaire sur un système à fort retard et bruité. En intégrant un terme de régularisation entropique, l'algorithme privilégie des trajectoires dans l'espace des phases qui maximisent la stabilité structurelle (robustesse) plutôt que la simple minimisation immédiate de l'erreur, évitant ainsi les régimes oscillatoires caractéristiques des systèmes à rétroaction mal conditionnés."

-------------------------------------------------------------------
# La pression artérielle

* Modèles informatiques, mathématiques ou biologiques qui permettent de simuler la pression arterielle d'un corps humain
* Plusieurs dégrés de complexité, allant de l'analogie électrique simple (0D) à la mécanique des fluides complexe (3D), jusqu'aux "moteurs physiologiques" complets.
* 4 grandes familles de modèles
### 1. Les Modèles à Paramètres Concentrés
* Approche la plus courante pour le contrôle-commande. On modélise le système cardiovasculaire par une analogie électrique (Hydraulique $\leftrightarrow$ Électricité).
#### **Le Modèle "Windkessel" ("chambre à air") :** 
##### Source : 
* [Taous-Meriem Laleg, 2005](https://inria.hal.science/inria-00000909/document)
* [Westerhof2009](https://link.springer.com/article/10.1007/s11517-008-0359-2	)

C'est un modèle purement phénoménologique qui repose repose sur des équations différentielles linéaires familières. C’est le le physiologiste allemand Otto Frank [[Franck1899](https://link.springer.com/article/10.1007/s11517-008-0359-2#ref-CR18 "Frank O (1899) Die Grundform des arteriellen Pulses. Z Biol 37 : 483-526")] qui a formulé quantitativement et popularisé le modèle de Windkessel à deux éléments, composé d’un élément de résistance et d’un élément de compliance. La loi de Poiseuille stipule que la résistance est inversement proportionnelle au rayon du vaisseau sanguin à la puissance quatre. La résistance à l’écoulement dans le système artériel se situe donc principalement dans les vaisseaux de résistance : les plus petites artères et les artérioles. En additionnant correctement toutes les résistances individuelles de la microcirculation, on obtient la résistance de l’ensemble. Pour modéliser le système, on peut faire une analogie avce un circuit électronique.
##### Analogie électronique
C'est un circuit RC ou RLC.

![Fig](./circuits.png)

- **Variables :** La Pression $P(t)$ est la Tension $U(t)$, le Débit $Q(t)$ est le Courant $I(t)$.
- **Composants :**
>- **R (Résistance) :** Résistance Vasculaire Systémique (la constriction des vaisseaux). C'est ce que modifient les vasopresseurs.
>- **C (Condensateur) :** Compliance artérielle (l'élasticité de l'aorte qui stocke l'énergie).
>- **L (Inductance) :** Inertie du sang (ajoutée dans les modèles à 4 éléments).
- **Équation type (Windkessel 2-éléments) :**
$$I(t) = \frac{P(t)}{R} + C \frac{dP(t)}{dt}$$
- **Intérêt :** Très rapide à calculer, idéal pour tester la stabilité d'un contrôleur PID ou SAC basique.
### 2. Les Moteurs Physiologiques "In Silico" (Open Source)

C'est le standard actuel pour la recherche en bio-ingénierie. Ce sont des logiciels complexes qui intègrent des centaines d'équations différentielles couplées pour simuler non seulement la pression, mais aussi la chimie du sang, la respiration et la réponse aux médicaments (Pharmacocinétique/Pharmacodynamique - PK/PD).

- **BioGears (C++) :**
    
    - C'est le moteur de référence open-source, financé par l'armée américaine.
        
    - Il permet d'injecter virtuellement de la "Noradrénaline" et de voir la pression monter avec les bons délais physiologiques et les effets de saturation.
        
    - C'est souvent l'environnement utilisé pour entraîner les agents d'Apprentissage par Renforcement (RL).
        
- **HumMod :**
    
    - Basé sur les travaux légendaires d'Arthur Guyton (pionnier de la physiologie quantitative). Il contient plus de 5000 variables interconnectées.
### 3. Les Modèles de Propagation d'Onde (1D - Navier-Stokes)

Si votre objectif est d'analyser la **forme de l'onde** de pression (ce que l'article de Michard appelle "Arterial Pressure Waveform" ) et non juste la valeur moyenne, les modèles 0D ne suffisent pas.

- **Physique :** Résolution des équations de Navier-Stokes simplifiées (1D) le long d'un réseau de tubes élastiques (l'arbre artériel).
    
- **Intérêt :** Permet de simuler des phénomènes physiques comme la réflexion des ondes, l'amortissement (damping) ou la résonance, des problèmes cités comme critiques pour la mesure clinique.
    
- **Application :** Utile si l'IA doit détecter des artefacts ou calculer le volume d'éjection systolique à partir de la courbe (Pulse Contour Analysis).
### 4. Le Modèle Biologique (In Vivo)

Avant l'humain, il existe un standard biologique.

- **Le modèle porcin (Cochon) :**
    
    - Le système cardiovasculaire du cochon est extrêmement proche de celui de l'homme en termes de taille, de débit et de réponse aux médicaments.
        
    - La plupart des papiers validant des contrôleurs en boucle fermée (comme ceux cités précédemment) passent par une étape "animal lab" sur des porcs anesthésiés.
### Résumé pour le projet FHU

Pour développer un contrôleur **SAC (Soft Actor-Critic)** :

1. **On commence par un Windkessel (Python) :** C code en quelques lignes. Cela vous permet de vérifier que votre algo "apprend" la relation de base (J'injecte $\rightarrow$ La pression monte).
    
2. **Puis on passe à BioGears (C++/Python wrapper) :** Pour tester la robustesse face à une physiologie "réaliste" qui inclut les délais de réaction aux drogues et les mécanismes de compensation du corps (ex: le cœur accélère si la pression baisse).
-------------------------------------------------------------------
# Points à approfondir

- comment procède-t-on pour mettre à jour en temps réel un modèle mathématique prédictif (MPC) ?
-  Conservative Q-Learning (CQL) : étudier [Conservative Q-Learning for Safe Sepsis Treatment: Learning Optimal ICU Policies from Historical Data](https://medium.com/@anishmariathasan/conservative-q-learning-for-safe-offline-sepsis-treatment-learning-optimal-icu-policies-from-2af9fe9cc367)

----------------------------------------------------------------------------------
# Bibliographie
## <a id="Komorowski2018"></a>[Komorowski2018] [Komorowski, M., Celi, L. A., Badawi, O., Gordon, A. C., & Faisal, A. A. (2018). The Artificial Intelligence Clinician learns optimal treatment strategies for sepsis in intensive care. Nature Medicine, 24(11), 1716–1720. DOI : 10.1038/s41591-018-0213-5](https://doi.org/10.1038/s41591-018-0213-5)

>- Department of Surgery and Cancer, Imperial College London, London, UK. 
>- Department of Bioengineering, Imperial College London, London, UK. 
>- Laboratory of Computational Physiology, Harvard–MIT Division of Health Sciences & Technology, Cambridge, MA, USA. 
>- Beth Israel Deaconess Medical Center, Boston, MA, USA. 
>- Department of eICU Research and Development, Philips Healthcare, Baltimore, MD, USA. 
>- Department of Pharmacy Practice and Science, University of Maryland, School of Pharmacy, Baltimore, MD, USA. 
>- Department of Computer Science, Imperial College London, London, UK. 
>- Medical Research Council London Institute of Medical Sciences, London, UK. 
>- Behaviour Analytics Lab, Data Science Institute, London, UK.

Il s'agit d'un article fondateur dans le domaine du contrôle en temps réel de la pression artérielle pour 3 raisons principales :

1. **L'approche algorithmique (RL)** : Les auteurs utilisent l'Apprentissage par Renforcement (Reinforcement Learning) sur une base de données massive (MIMIC-III). L'IA a appris "hors ligne" en analysant des milliers de décisions médicales passées.
2. **Les variables de contrôle**: L'agent "AI Clinician" contrôle précisément les deux leviers dont nous parlions pour l'hémodynamique :
>- L'administration de fluides (remplissage).
>- L'administration de vasopresseurs.
3. **Le résultat clé** : L'étude a démontré rétrospectivement que la mortalité des patients était plus faible lorsque les décisions des médecins réels coïncidaient avec les recommandations de l'IA. À l'inverse, lorsque les médecins s'écartaient des dosages suggérés par l'IA, la mortalité augmentait.

**Note importante** : Dans cet article, il s'agit d'un système d'aide à la décision (l'IA suggère une dose toutes les 4 heures) et non d'un contrôleur en boucle fermée "seconde par seconde" (comme un PID ou un MPC). Cependant, c'est la base théorique sur laquelle se construisent les contrôleurs autonomes modernes basés sur l'IA.

## <a id="Lillicrap2016"></a> [Lillicrap2016][Lillicrap, T. P., Hunt, J. J., Pritzel, A., Heess, N., Erez, T., Tassa, Y., ... & Wierstra, D. (2016). Continuous control with deep reinforcement learning. International Conference on Learning Representations (ICLR). ArXiv : arXiv:1509.02971](https://arxiv.org/abs/1509.02971)
