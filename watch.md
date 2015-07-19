# !watch

## Usage

`!watch <description> <conditions> [<format>]`

### description

Un mot, ou un groupe de mots entouré par des guillemets. Utilisé lors des notifications et pour supprimer le watcher (avec `!unwatch <description>+` — voir [unwatch](unwatch)).

_A word or a double-quote-delimited group of words. Displayed in notifications and required for removing the watcher (see [unwatch](unwatch))._

### source

Le nom du canal à surveiller. Si une modification n'est pas rapportée par ce canal, elle ne sera pas rapportée par VikiLinkBot.

### conditions

Une expression indiquant quelles modifications doivent être rapportées.

Cette expression doit être écrite dans un langage semblable à [Lisp](https://fr.vikidia.org/wiki/Lisp). Si elle s'évalue à « vrai » pour une certaine modification, alors cette modification sera rapportée.

**Dans ce langage :**

* `#t` signifie « vrai ». Une commande !watch avec pour seule condition `#t` rapportera donc toutes les modifications (puisque toutes seront « vraies », `#t` ne dépendant pas de la modification).

* `#f` signifie « faux ». C'est donc l'opposé de `#t`, et une commande !watch avec pour seule condition `#f` ne rapportera aucune modification.

* Les nombres (entiers) se représentent eux-mêmes. Ils peuvent contenir le caractère `_` n'importe où pour une meilleure lisibilité. Par exemple : `2` et `25_000_000` sont compris comme des nombres.

*   Les mots qui ne sont pas des nombres, par exemple « length » ou « title », sont compris comme la valeur du champ du même nom dans le JSON publié sur le canal `<source>`. Par exemple, si le JSON suivant est publié dans #vikidia-rc-json :

    ```json
{
    "id":774359,
    "type":"edit",
    "title":"Discussion utilisateur:Rififi",
    "comment":"",
    "user":"Rififi",
    "patrolled":true,
    "length":{"old":3244,"new":3394}
}
```
    alors `length/old` (dans `<conditions>`) vaudra 3244 pour cette modification. Un mot qui ne correspond à aucun champ JSON rend l'expression (dans laquelle il apparaît) fausse.

*    Un mot contenant un deux-points, comme dans `user:Rififi`, est une expression qui n'est vraie que si le champ `user` (dans le JSON) existe et vaut `"Rififi"`. On peut utiliser des guillemets si l'on veut utiliser des espaces (`title:"La Lenteur"`). On peut aussi utiliser des [expressions rationnelles](https://fr.wikipedia.org/wiki/Expression_rationnelle) en les encadrant par `/.../` ou `/.../i` (insensible à la casse dans le second cas), comme dans `title:/^Vikidia:Bavardages/` qui est une expression vraie pour toutes les modifications touchant l'une des pages des Bavardages.

*    Ce qui se trouve entre parenthèses, selon la forme `(f a1 a2 ... aN)`, est l'application de la fonction `f` sur les expressions `a1`, `a2`, etc. Par exemple, `(OR #f #t #f)` est une expression qui est vraie, car il suffit que l'un des arguments de la fonction `OR` soit vrai (ici `#t`, qui est toujours vrai) pour que son résultat soit lui-même vrai. Il existe d'autres fonctions :

    *    `OR`, `AND`, `+`, `-`, `*`, `/` se comportent comme le suggère leur nom. Elles prennent n'importe quel nombre d'arguments ;
    *    `>`, `>=`, `<`, `<=`, `=` et `!=` sont des comparaisons qui prennent aussi n'importe quel nombre d'arguments ; si on leur en donne plus que 2, elles appliquent `AND` entre les combinaisons (par exemple, `(< 1 2 3)` revient à `(AND (1 < 2) (1 < 3) (2 < 3))` et est donc vrai) ;
    *    `EMPTY?` teste si les chaînes de caractères passées en arguments sont vides et ne renvoie « vrai » que si elles le sont toutes ;
    *    `SIZE` renvoie la taille de la (seule !) chaîne de caractère passée en argument ;
    *    `NOT` renvoie « faux » si son (seul !) argument est « vrai », et inversement ;
    *    `IF` est une autre façon d'écrire les conditions, c'est-à-dire `(IF a b c)` au lieu de `(OR (AND a b) (AND (NOT a) c))` ;

Lors de l'appel à !watch, VikiLinkBot englobe `<conditions>` dans un `(AND ... )`, ce qui permet d'écrire `user:Rififi minor:#f` au lieu du peut-être moins intuitif `(AND user:Rififi minor:#f)`.

## Exemples
-   `!watch Tout             #vikidia-rc-json #t`

    Signale toutes les modifications rapportées sur le canal #vikidia-rc-json.

-   `!watch "VD:DA et VD:DB" #vikidia-rc-json title:/^Vikidia:Demandes aux (admin|bur)/`

    Signale les modifications des pages dont le titre commence par "Vikidia:Demandes aux admin" ou "Vikidia:Demandes aux bur"

-   `!watch test #vikidia-rc-json (OR minor:#f (>= (- length/new length/old) 100))`

    Signale les modifications non-marquées comme mineures ou qui ajoutent plus de 100 caractères à la page.