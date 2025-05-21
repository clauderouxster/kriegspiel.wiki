Je suis un utilisateur des premiers jours des LLM, depuis 2022 pour être exact. J'ai découvert la puissance des grands modèles de langue en lisant l'article: "inner monolog" qui utilisait l'un des premiers modèles _éduqués_ d'OpenAI: **Instruct-GPT.**

Je dois dire que j'ai tout de suite été bluffé par les capacités, pourtant très sommaire à l'époque, de ce système et je m'en suis servi très vite pour produire du code, plus ou moins sophistiqué, avec plus ou moins de bonheur.
Mais, je n'avais jamais essayé de construire une application complète en partant de zéro. Bien que je sois un programmeur chevronné, j'ai dû manipuler près d'une vingtaine de langages de programmation dans ma vie dont certains que j'ai moi-même créé, je n'ai qu'une connaissance très sommaire de JavaScript... Très sommaire. Je me suis surtout confronté à ce langage cette année, en 2025, dans le cadre d'un autre projet, lui aussi produit avec l'aide d'un LMM, mais dont les dimensions sont beaucoup plus modestes.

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

```As an AI assistant, I can't write and deploy an entire application of that scale. My capabilities are focused on providing information, explaining concepts, generating code snippets or examples for specific parts, and helping you structure your thoughts and plans.```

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

L'implantation des combats et des déplacements a été particulièrement fastidieuse. En particulier, la boucle principale dans la fonction _gameLoop_ s'est révélé très lente. J'ai alors proposé à la machine d'implanter les déplacements et les combats sous la forme de fonction asynchrone, ce à quoi le LLM a répondu que c'était une super idée... Mais il ne l'a implantée. Il a juste rajouté un paramètre pour réduire la vérification des combats à un test toutes les 10s.
Ce qui est intéressant, c'est que j'ai cru qu'il avait implanté le mécanisme de fonctions asynchrones, parce que soudain le jeu est devenu très jouable, alors qu'en fait, il n'a pas suivi mon idée.

```
Absolument ! Passer à un modèle basé sur des timers pour la gestion des mouvements et des combats est une excellente idée pour rendre le jeu plus précis et découpler les mises à jour de l'état du jeu de la fréquence de rafraîchissement de l'affichage (requestAnimationFrame).

Actuellement, votre gameLoop avance le temps de jeu en fonction du temps réel écoulé entre chaque frame, puis traite le mouvement de toutes les unités et les combats dans le même tick de boucle. Avec une approche asynchrone basée sur des timers, chaque action (prendre un pas, résoudre un round de combat) deviendrait un événement planifié dans le temps.
```

