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

Chaque armée dispose dès le départ d'un certain nombre de troupe, avec en revanche un seul général. La partie s'arrête quand un des généraux