Analyse théorique :
1. Baba Is You est un puzzle game.

2. Le joueur peut se déplacer d'avant en arrière et de gauche à droite seulement en ligne droite. Il peut pousser des objets. Certains de ses objets, quand ils sont mis côte-à-côte, forment des phrases conférants des états particuliers à d'autres objets (bloquer le joueur, le faire gagner, le tuer, etc...). Le joueur a également la possibilité de revenir en arrière en annulant ses actions (à la manière d'un Ctrl+Z).

3. Ce jeu peut être considéré comme étant fait pour les développeur dans le sens où la mécanique principale (faire des phrases déclenchant des effets) repose sur une logique d'attribution de d'état à un objet (comme l'attribution d'une valeur à une variable), ainsi que de l'optimisation de la place (un seul bloc IS peut faire jusqu'à deux phrases) et le positionnement dans l'espace (ne pas bloquer un certain bloc si il est utile à plusieurs reprise, ou autre).

4. Les mots sont divisés en trois catégories : les Opérateurs (IS et AND), les Noms (BABA, WALL, etc...) et les États (BLOCK, YOU, etc...). Pour qu'une phrase soit valide, il faut qu'un Nom soit placé en tête de phrase, qu'un État soit placé en fin de phrase et qu'un Opérateur valide face la liaison (BABA IS YOU fonctionne, mais BABA AND YOU ne fonctionne pas. BABA AND WALL IS YOU fonctionne).

5. J'aurais divisé les différentes tiles en 2 catégories : les Mots, et les Pions. Les mots permettent de former des phrases et se divisent en trois catégories : les Opérateurs, les Noms et les États. Une fois une phrase valide créée, je j'attribuerais aux Pions référencés par le Nom, le ou les États correspondant.

6. Le jeu m'a bien plu parce que j'aime bien les puzzle games, et que l'on peut voir où le jeu se termine à partir de la carte du monde (je pense, je ne l'ai pas encore fini).


Pratique :
1. La mécanique de gameplay principale du jeu est la formation des phrases.

2. J'ai commencé par créer les blocs d'Opérateurs, de Noms et d'États. J'ai donné un nom à chaque blocs de Noms et d'États afin de savoir qui est qui.
Ensuite j'ai attaché des Sphere Collision (SC) de chaque côtés des blocs d'Opérateurs pour détecter la présence (ou non) des blocs de Noms et d'États.
Quand une SC détecte un objet, elle vérifie qu'il s'agit bien d'un Nom ou d'un État (selon son placement). Si il s'agit bien d'un objet valide, elle passe un boolean (HasNoun ou HasState selon l'objet) à true, puis vérifie que l'autre boolean (HasState ou HasNoun) est bien également à true.
Si les deux boolean sont à true, alors on passe le boolean IsPhrase à true et on appelle l'évènement de mise à jour des phrases du Game Mode.
Dans cet évènement, on récupère tous les blocs Opérateurs et on joue l'évènement de changement d'État des blocs Noms. Pour cela, on récupère le nom des blocs de Noms et d'États faisant partie d'une phrase.
On prend alors tous les blocs Noms présents dans le niveau, et on vérifie si ils font partie d'une phrase.
Si ils font partie d'une phrase, on récupère tous les Pions possédant le même nom, et on leur fait exécuter l'évènement correspondant à l'État de la phrase.
Si ils ne font pas partie d'une phrase, on récupère tout de même tous les Pions possédant le même nom, mais cette fois, on leur fait exécuter l'évènement correspondant à l'État vide.

3. Cette mécanique est primordiale car c'est elle qui permet au joueur d'avancer dans les niveaux. Cette mécanique permet aussi de laisser penser au joueur qu'un puzzle est impossible, tout en lui donnant d'innombrables options pour résoudre cedit puzzle.

4. Cette mécanique m'a plu car, malgré sa simplicité de jeu, elle paraît difficile à mettre en place, et se révèle juste être de la gymnastique de cerveau. Je bien aimé m'amuser à comprendre comment la mettre en place.