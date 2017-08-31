Here is a quick flow chart about how squt works :

![Flow chart](http://i.imgur.com/2jaGoB0.jpg)

squt uses :
* Philip Stoev's [MyParse](https://github.com/bperel/DBIx-MyParse/) (forked), a MySQL query parser. We modified it slightly to handle more recent MySQL versions.
* Mike Bostock's [d3](https://github.com/mbostock/d3.git) to handle the graph representation.
* Marijn Haverbeke's [CodeMirror](https://github.com/marijnh/CodeMirror) for the in-browser code editor
* Kevin Lindsey's [js-intersections](https://github.com/thelonious/js-intersections.git) for geometrical intersection calculations.
* jQuery's [qunit](https://github.com/jquery/qunit.git) and [qunit-reporter-junit](https://github.com/jquery/qunit-reporter-junit.git) along with PrettyCode's [Object.identical.js](https://github.com/prettycode/Object.identical.js.git) for testing purposes