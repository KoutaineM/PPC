# Optimisation de la résolution du problème des dés non transitifs

## Ce que nous avons mis en place (Lab3)

Les deux premières versions sont des relaxations du problème initial : elles cherchent seulement un cycle de dés non transitifs, sans objectif à optimiser, avec des faces entre 1 et 9. Elles nous ont permis de faciliter l'implémentation et de mieux comprendre le sujet. La relation « bat » y est codée par une `CpoBlackboxFunction`, qui permet d'utiliser directement une fonction Python dans le modèle. La version v2 introduit une première casse de symétrie : les faces de chaque dé sont triées par ordre croissant. Un dé est un multi-ensemble de valeurs, donc l'ordre de ses faces n'a pas d'importance, et imposer un ordre élimine les 6! permutations équivalentes de chaque dé.

À partir de la version v3, nous traitons le problème complet : faces entre 1 et 6, et maximisation de la somme des écarts de probabilité. Le tri des faces est conservé, mais le calcul de l'écart passe toujours par une boîte noire. Le solveur ne voit donc pas ce qu'elle calcule : il doit attendre que toutes les faces soient fixées pour l'évaluer, ce qui l'empêche de propager les contraintes et d'élaguer tôt.

La version v4 supprime complètement les boîtes noires. Le score d'un duel est écrit directement avec des comparaisons réifiées : `(a > b) - (a < b)` vaut +1, -1 ou 0, et on fait la somme sur les confrontations de faces. Le solveur peut alors raisonner sur ces expressions et propager pendant la recherche.

La version v5 casse la symétrie de rotation du cycle. Dire que A bat B, qui bat C, qui bat A, revient au même que dire que B bat C, qui bat A, qui bat B. Sans contrainte, le solveur explore et réfute chaque cycle n fois. La contrainte `diff[0] >= diff[i]` impose que le duel en position 0 soit le plus net. Elle est valide, car une rotation permet toujours d'amener le duel maximal en tête. Nous avons aussi retiré la valeur absolue de l'objectif : elle est inutile, puisque chaque écart est imposé strictement positif, et elle affaiblit la propagation. Ces deux changements rendent la résolution plus rapide que v4.

Enfin, nous sommes partis d'un constat : les solutions pour n et n+1 dés se ressemblent. Nous avons donc utilisé la solution trouvée pour n−1 dés comme point de départ pour n dés (`run_panel_v2`). Le but est de trouver rapidement une bonne solution, pour élaguer les branches qui ne peuvent pas faire mieux. Sur v4, ce point de départ a réduit le temps de résolution de 52 s à 33 s pour 5 dés. En revanche, il ralentit parfois la résolution : la solution optimale peut changer de structure d'une taille à l'autre, et le point de départ oriente alors la recherche vers une mauvaise région.

## Ce que l'IA a mis en place (Lab3_IA)

L'IA a constaté que, dès quelques itérations, le solveur trouve de bonnes solutions et que le temps passe surtout à prouver qu'aucune solution n'est meilleure. Elle a cherché à réduire l'espace à explorer.

En plus des symétries déjà présentes dans v5 (faces triées et rotation du cycle), elle a cassé la symétrie miroir. Remplacer chaque face v par 7−v et parcourir le cycle dans l'autre sens donne une solution avec exactement les mêmes scores. La contrainte `diff[1] >= diff[n-1]` choisit une seule des deux orientations, ce qui divise encore l'espace de recherche par deux. Elle est compatible avec la casse de rotation, car les deux contraintes ne portent que sur les scores des duels.

Elle a aussi comparé les stratégies de recherche et retenu `Restart` avec 8 workers : `DepthFirst` ne trouve aucune solution en 60 s pour 5 dés, et `MultiPoint` ne prouve pas l'optimum. Chaque solution renvoyée par le solveur est recontrôlée par une fonction en Python pur, indépendante du modèle. Enfin, le notebook permet d'activer ou de couper chaque levier séparément, pour mesurer son effet propre.

Plusieurs autres pistes ont été mesurées, en répétant les essais avec des graines aléatoires différentes, puis écartées parce qu'elles étaient plus lentes ou sans effet :

- un modèle par comptage des faces, dont les produits de variables propagent mal ;
- une table précalculée des 462 dés triés possibles, trop coûteuse à transmettre au solveur ;
- une reformulation de l'objectif par télescopage, quatre fois plus lente ;
- une preuve en deux phases (recherche rapide d'une borne, puis preuve), qui n'apporte rien ;
- pour 6 dés, sur 5 exécutions avec des graines différentes, le point de départ ne fait pas gagner de temps (médiane de 36,7 s contre 34,9 s sans lui) : le solveur trouve déjà l'optimum en quelques secondes, et le temps restant sert à la preuve ;
- la compression des valeurs (aucune valeur intermédiaire inutilisée) est valide avec les autres symétries, mais elle ralentit la résolution d'environ 30 % : savoir quelles valeurs sont utilisées demande beaucoup de comparaisons supplémentaires. Combinée au point de départ, elle reste plus lente que la version sans ces deux leviers (37,4 s) ;
- une borne redondante sur l'objectif, le presolve et l'inférence étendue n'ont pas d'effet mesurable ;
- deux casses de symétrie supplémentaires, valides mais plus lentes pour 6 dés : imposer qu'au moins une face vaille 1 et une autre 6 (médiane de 44 s contre 38 s), et un lex-leader qui ne garde qu'un seul représentant par classe de symétrie, égalités comprises (47 s). Combinées, elles atteignent 80 s. Elles éliminent peu de branches de plus que la rotation et le miroir, et elles gênent la recherche `Restart`, qui doit alors trouver le représentant imposé de chaque solution. Casser les symétries rapporte beaucoup au début, puis les gains diminuent jusqu'à coûter plus qu'ils ne rapportent.

## Comparaison des performances

| n | v4 | v5 (rotation) | v6 IA (rotation + miroir) | Optimum |
|---|---|---|---|---|
| 3 | 9 s | 0,6 s | 0,5 s | 28/36 |
| 4 | 12 s | 1,6 s | 0,9 s | 64/36 |
| 5 | 52 s | 5 s | 4 s | 90/36 |
| 6 | non prouvé en 100 s | 98 s | 69 s | 94/36 |

Attention, ces performances sont évaluées sur un seul test. Pour avoir, une meilleure idée, il fadrait réaliser ces tests plusieurs fois et prendre la moyenne ou la médiane des différentes versions et les comparées. J'ai demandé à claude de le faire et il a trouvé 79 secondes de médiane pour n = 6, pour la v5 avec 4 tests et 38 secondes pour v6 dans les mêmes conditions. 

Le gain principal vient des casses de symétrie, et la plus importante, la rotation du cycle, était déjà dans notre v5. La symétrie miroir ajoutée par l'IA apporte un gain supplémentaire qui augmente avec la taille du problème : de 10 à 40 % jusqu'à 5 dés, puis un temps environ divisé par deux pour 6 dés (médiane de 79 s pour v5 contre 38 s pour v6, sur 4 exécutions avec des graines différentes). Ces leviers sont efficaces parce qu'ils agissent sur la phase de preuve, qui domine le temps de calcul et grossit vite avec n. À l'inverse, un point de départ aide seulement à trouver plus tôt une bonne solution, sans raccourcir la preuve. Avec 8 workers, la résolution n'est pas déterministe, et les écarts entre deux exécutions peuvent être importants pour 6 dés (de 63 s à 164 s pour v5). C'est pourquoi nous avons comparé des médianes sur plusieurs graines plutôt que des exécutions isolées.
