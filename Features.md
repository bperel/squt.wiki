## squt in a glance

Once [installed](Installation Guide), you can run squt through its front-end available on your localhost :
[[http://localhost/squt/front-end/squt.html]].

A few queries are already built-in in order you to understand squt's representation symbols quickly. You can select one of them in the drop-down list then click "OK", and the corresponding graph will appear on the left side of the page. Of course you can also edit your custom query in the query field and see what happens.

MySQL and squt related errors are logged in the text area located just under the query text area. Pay attention to it ! If a MySQL error occurred (a syntax error), squt won't display anything ; but if your forgot to put an alias to one on your fields for instance, a warning will be displayed and the displayed graph may not be complete.

## Features

The following MySQL features can currently be analyzed and displayed on squt's graph :
* Direct SELECT fields
* Multi-level FUNCTIONs in SELECT fields
* Table linking with multiple FROMs and a linking condition
* Basic LEFT JOINs, INNER JOINs and RIGHT JOINs
* Basic ORDER BY conditions
* One-level subqueries
* Constants

## Debug mode

If you want to have more information about why squt complained about your query, just append _?no_graph_ to the front-end URL (i.e. [[http://localhost/squt/front-end/squt.html?no_graph]]). With this mode, the graph isn't displayed and debug information is added to the error log. Don't forget to copy your query in the clipboard before you reload the page with the new URL !

## Known issues

See [[https://github.com/ducksmanager/squt/issues]].

## Going a bit further

Wonder how it all works ? Have a look at the well-named [[How it works]] page. If you feel you're in to hack the code, the [[Testing]] wiki page may interest you