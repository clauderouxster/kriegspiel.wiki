# La programmation en trance

Je suis un utilisateur des premiers jours des LLM, depuis 2022 pour être exact. J'ai découvert la puissance des grands modèles de langue en lisant l'article: "inner monolog" qui utilisait l'un des premiers modèles _éduqués_ d'OpenAI: **Instruct-GPT.**

Je dois dire que j'ai tout de suite été bluffé par les capacités, pourtant très sommaire à l'époque, de ce système et je m'en suis servi très vite pour produire du code, plus ou moins sophistiqué, avec plus ou moins de bonheur.
Mais, je n'avais jamais essayé de construire une application complète en partant de zéro. Bien que je sois un programmeur chevronné, j'ai dû manipuler près d'une vingtaine de langages de programmation dans ma vie dont certains que j'ai moi-même créé, je n'ai qu'une connaissance très sommaire de JavaScript... Très sommaire. Je me suis surtout confronté à ce langage cette année, en 2025, dans le cadre d'un autre projet, lui aussi produit avec l'aide d'un LMM, mais dont les dimensions étaient beaucoup plus modestes.

Par conséquent, démarrer un projet d'envergure en JavaScript, était l'occasion de découvrir les forces et les faiblesses de la génération de code en trance, de faire du _vibe-coding._ L'idée était de vérifier jusqu'à quel point quelqu'un sans expérience en programmation pouvait aller.

Sans vouloir gâcher la suite de l'article, on peut aller très loin...

## Le Jeu: Kriegspiel

Les Allemands ont inventé les jeux de guerre juste après les guerres Napoléoniennes, de façon à pouvoir entrainer leurs futurs généraux à assimiler de façon ludique (déjà la gammification!!!) les principes de stratégie. Le mot: "Kriegspiel" signifie simplement "jeu de guerre".

![Kriegspiel](https://github.com/clauderouxster/kriegspiel/blob/main/resources/battle.png)

Cela faisait très longtemps que je rêvais de réaliser un tel jeu, mais je n'avais jamais eu ni le temps, ni soyons honnête, les compétences pour développer une version jouable dans un navigateur.

Les règles du jeu sont très simple. Nous disposons de 6 types d'unité:
* Infanterie
* Cavalerie
* Eclaireur
* Intendance
* Artillerie
* Général

Chaque armée dispose d'un général et d'un nombre plus ou moins important de troupe. Le but du jeu est de tuer le général adverse.

## Le choix des LLM

Tout d'abord, je me suis donné une première contrainte simple: je n'ai utilisé que les versions gratuites des LLM suivants: Grok 3, Claude et Gemini, ce qui réduit à la fois le nombre de tokens que l'on peut produire, mais aussi le type de modèle que l'on peut utiliser.
Au final, je me suis surtout servi de _Gemini 2.5 flash_, le seul avec lequel je pouvais manipuler un projet d'une taille raisonnable. Pour Claude et Grok 3, je m'en suis servi essentiellement pour produire ou modifier certaines fonctions.
Il est clair en revanche, que lorsque les dimensions du projet dépassent une certaine taille, les modèles commencent à souffrir. En particulier, non seulement l'existence de certaines fonctions leur échappent, mais en plus ils hallucinent l'existence de fonctions dans le code, ce qui pose problème lorsque l'on tente d'appliquer leurs suggestions.


## Première erreur

Mon premier réflexe a été de rédiger un prompt conséquent pour décrire dans le détail le jeu à la machine. La réponse a été cinglante. Le LLM, Gemini dans ce cas, m'a dit qu'un tel jeu était trop complexe à produire et il a refusé d'aller plus loin.

*As an AI assistant, I can't write and deploy an entire application of that scale. My capabilities are focused on providing information, explaining concepts, generating code snippets or examples for specific parts, and helping you structure your thoughts and plans.*

Notons que dans ma première tentative, j'avais rédigé le prompt en anglais, d'où la réponse dans cette langue.

Ce paragraphe fait partie d'une réponse beaucoup plus élaborée, où la machine bien qu'elle refuse de donner le code complet détaille de façon précise un plan pour qu'un utilisateur implante un tel jeu.

## Pas à pas

J'ai donc décidé de procéder différemment. J'ai donc d'abord demandé à la machine de me produire une carte du jeu avec des hexagones, en JavaScript, ce que le LLM s'est empressé de me fournir.
Puis pas à pas, j'ai commencé à rajouter de nouveaux éléments graphiques. Tout d'abord, j'ai demandé à la machine d'enrichir la carte avec des forêts, des lacs et des montagnes. Le LLM a choisi lui-même la légende des couleurs, qui s'est révélé être à mon goût.
Ensuite, je lui ai demandé de créer les différentes unités. Le LLM a tenté de dessiner avec des ronds et des carrés des approximations de soldats et de chariots. Le résultat était hideux.
Dans un premier temps, j'ai donné à l'IA un exemple d'icône que je voulais utiliser, mais le résultat était toujours aussi catastrophique. J'ai fini par lui dire que j'avais des fichiers dans un répertoire image et il a mis à jour le code.

### Errare humanum est, persevere diabolicum

Au bout d'un certain nombre d'itérations, le fichier principal a commencé à devenir énorme. J'ai alors demandé à la machine de répartir le code dans plusieurs fichiers différents, ce qui a provoqué une régression. Il a fallu un bon nombre de prompts particuliers pour finalement aboutir de nouveau à une version jouable.
En particulier, il est _absolument fondamental_ de placer son code dans un git. En effet, il arrive souvent que la machine s'enferre dans une solution pourri dès l'origine et qu'on ne puisse plus en sortir. La solution, c'est de revenir à la dernière version fonctionnelle et de repartir depuis zéro en proposant un prompt différent. On peut assez facilement injecter dans les prompts les erreurs générées, mais il arrive un moment où la session devient trop grande pour que la machine s'en sorte.
Dans un premier temps, j'ai essayé de la pousser le plus loin possible, mais les erreurs finissent par s'accumuler et le code devient de plus ingérable.
Il ne faut pas hésiter à abandonner la session en cours et en démarrer une nouvelle.


### Décisions

L'implantation des combats et des déplacements a été particulièrement fastidieuse. En particulier, la boucle principale dans la fonction _gameLoop_ s'est révélé très lente. J'ai alors proposé à la machine d'implanter les déplacements et les combats sous la forme de fonction asynchrone, ce à quoi le LLM a répondu que c'était une super idée... Mais il ne l'a pas implantée. Il a juste rajouté un paramètre pour réduire la vérification des combats à un test toutes les 10s.
Ce qui est intéressant, c'est que j'ai cru qu'il avait implanté le mécanisme de fonctions asynchrones, parce que soudain le jeu est devenu très jouable, alors qu'en fait, il n'a pas suivi mon idée:

Gemini 3.5:
*Absolument ! Passer à un modèle basé sur des timers pour la gestion des mouvements et des combats est une excellente idée pour rendre le jeu plus précis et découpler les mises à jour de l'état du jeu de la fréquence de rafraîchissement de l'affichage (requestAnimationFrame).*

## Développement initial

Finalement, j'ai pu dans un premier temps développer une première version qui offrait les choses suivantes:
* une carte avec des hexagones
* une variation dans les couleurs pour refléter le terrain
* des unités diverses appartenant à deux armées différentes, identifiées par un rond de couleur
* des mécanismes de déplacement
* une mécanique de combat

J'ai aussi dû abandonner certaines décisions de la machine, comme par exemple la recherche du meilleure chemin pour une unité, ce qui avait parfois pour effet de lancer des boucles infinies. Pour éviter de passer trop de temps, j'ai ramené le déplacement à un mouvement case par case, où la décision devient locale aux cases autour de l'unité en question.

En revanche, je me suis retrouvé avec une mécanique de combat trop compliquée.

### Brouillard de guerre et serveur
Dans un premier temps, j'ai demandé à la machine de rajouter le code pour gérer un brouillard de guerre, et j'ai été absolument bluffé par le résultat. La modification a marché du premier coup.

J'ai alors voulu rajouter une capacité de serveur au code. Mon premier prompt a reçu le même type d'avertissement que la première fois. Code trop gros, je ne peux pas le modifier pour rajouter un serveur.


**Mon prompt:**
*Je voudrais transformer ce jeu en un jeu à deux joueurs jouables à travers internet. Le joueur bleu est le seul qui peut définir la carte et qui a accès au menu hamburger. Le joueur rouge peut déplacer ses unités et son brouillard de guerre est évidemment l'opposée du joueur bleu. Le joueur bleu crée la partie et le joueur rouge vient se connecter. La partie s'arrête quand un joueur n'a plus d'unités.*

**Réponse:**
*Implementing these features requires adding substantial new code for network communication and rethinking how the game state is managed and updated across multiple clients. Unfortunately, I cannot directly implement these code changes for you.*

Tout d'abord la réponse en anglais m'a un peu surpris, avant de me rendre compte que le problème venait de ce que le prompt en français était noyé dans un code massivement en anglais.
Il m'a fallu de nouveau contourner le problème, en relançant une nouvelle session, cette fois avec un prompt beaucoup plus directif. Il faut d'ailleurs noter que la planification proposée par le modèle au prompt précédent, m'a permis de rédiger une invite bien plus précise:

*Je voudrais pouvoir jouer à travers un réseau internet avec un autre joueur. Voici comment je veux procéder:*

1. *Le serveur sera géré via node.js.*
2. *Le joueur bleu lance le jeu.*
3. *Le joueur rouge reçoit alors le JSON qui correspond à la partie en cours.*
4. *Chacun joue alors en local sur sa machine, sauf que la version qu'utilise le joueur rouge est centré sur les joueurs rouges.*
5. *Les mouvements de chacun des joueurs sont échangés par le serveur.*
6. *Les combats sont tous traités par le client du joueur bleu.*

Et cette fois-ci, le modèle a non seulement produit un ficher: `server.js` mais il  aussi proposé des modifications à apporter aux principaux fichiers du jeu.

## Poids des fichiers

L'ajout d'un mode serveur s'est traduit par un alourdissement considérable du code, et les performances du modèle de langue ont commencé à décroitre de façon notable. Il m'a fallu alors me pencher vraiment sur le code, pour essayer d'identifier à l'avance les endroits où le code allait devoir changer pour intégrer mes nouvelles modifications. Mais comme certains fichiers avaient pris beaucoup d'embonpoint, la regénération a commencé à prendre beaucoup trop de temps. Je me alors heurté à un problème bête, régulièrement la machine ne générait qu'une partie du code en plaçant des messages aux endroits où le code n'avait pas subi de modification. Il fallait soit exiger que le code soit entièrement généré, ce qui prenait du temps, soit effectuer les modifications à la main. 

### Hallucinations
Je me suis alors à travailler fonction par fonction. Je continuais de donner le fichier qui contenait le code en entrée, mais je demandais à la machine de ne me fournir que les parties modifiées. Ce qui a entrainé un nouveau problème étrange. Le code s'est mis à halluciner des fonctions absentes dans le code. Par exemple, le dessin de la carte était assuré par la primitive: drawMapAndUnits, mais il utilisait systématique la méthode `drawGame` qui n'existait pas le fichier. 
En revanche, il faut noter que le plus souvent les fonctions, après correction, correspondaient à ce qui était demandé.

### Connaitre la programmation

Autant le LLM m'a permis de créer la plupart des mécanismes du code, autant arrivé à une certaine de projet, la nécessité de comprendre la programmation est devenue fondamentale. En effet, passer une certaine taille, l'effet `aiguille dans une botte de foin` s'estompe au point que le modèle n'arrive plus à identifier correctement la logique interne du code.

Par exemple, j'ai tenté à plusieurs reprises de lui faire modifier la mécanique des combats, mais ses propositions tombaient à plat. J'ai finalement décidé de les modifier moi-même. Cependant, le LLM reste utile dans ce cas précis. En effet, il suffit de lui demander dans un premier temps d'afficher les lignes de code qui correspondent à ce calcul, ainsi que d'expliquer la logique sous-jacente.

De cette façon, on peut immédiatement identifier les parties à modifier et on peut alors procéder de plusieurs façons complémentaires:
1. Soit l'on extrait les lignes en question et on demande au modèle de les modifier.
2. Soit on les modifie soi-même.
3. On lui propose une modification et on lui demande de l'appliquer.

Dans tous les cas de figure, une bonne connaissance de l'informatique devient nécessaire. Le paradoxe est le suivant: Plus le projet est gros plus la granularité des modifications est fine. On commence par travailler avec l'ensemble du projet en mémoire et on finit par travailler fonction par fonction, variables globales par variables globales.

Et plus, la granularité est faible, plus les risques de perdre _son aiguille dans la botte de foin_ augmente. 

Il arrive un moment où demander une amélioration d'un code existant s'apparente à un pari risqué. On finit par utiliser l'option d'abandon du fichier en cours de GitHub de plus en plus souvent. Finalement, la meilleure parade revient à générer du code spécialisé que l'on insère à la main dans notre projet. Et là... N'avoir aucune connaissance de la programmation rend la tâche particulièrement compliquée. Le modèle a beau expliquer ligne par ligne, les modifications à apporter, si l'on ne comprend pas les instructions à suivre, ça devient un poil compliqué de poursuivre.

# Conclusion

J'ai pu produire la majeure partie de mon code avec l'aide d'un LLM, en particulier les parties les plus importantes, celles pour lesquelles je n'avais aucune compétence en JavaScript. Mais, plus j'avançais dans le projet, plus le besoin d'effectuer des corrections mineures prenaient de l'importance pour peaufiner le fonctionnement de mon jeu, plus les LLM s'avéraient limités pour aller au-delà d'une certaine qualité.
En revanche, le code généré par le modèle s'est avéré suffisamment riche et bien construit pour que je puisse prendre la main en fin de projet pour finaliser certains aspects du jeu que je n'arrivais pas à faire produire directement par le modèle.
Il est possible que les LLM finissent par maitriser d'énormes projets, mais pour le moment, on voit qu'ils souffrent dès que les 5,000 lignes de code sont atteintes ou dépassées. Pourtant, pour démarrer un projet, ils sont parfait. Ils permettent très rapidement de poser les fondations de notre code et ensuite on assez facilement se plonger le programme pour ajouter nos modifications. Le LLM peut même nous aider à comprendre les parties du code à modifier.

