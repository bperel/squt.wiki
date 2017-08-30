### squt in a glance

Once [installed](Installation-Guide), you can run squt through its front-end available on your localhost :
[[http://localhost/squt/]].

A few queries are already built-in in order you to understand squt's representation symbols quickly. You can select one of them in the drop-down list then click "OK", and the corresponding graph will appear on the left side of the page. Of course you can also edit your custom query in the query field and see what happens.

MySQL and squt related errors are logged in the text area located just under the query text area. Pay attention to it ! If a MySQL error occurred (a syntax error), squt won't display anything ; but if your forgot to put an alias to one on your fields for instance, a warning will be displayed and the displayed graph may not be complete.

### Current features

The following MySQL features can currently be analyzed and displayed on squt's graph :
* Direct SELECT fields
* Multi-level FUNCTIONs in SELECT fields
* Table linking with multiple FROMs and a linking condition
* Basic LEFT JOINs, INNER JOINs and RIGHT JOINs
* Basic ORDER BY conditions
* One-level subqueries
* Constants
* Most options provided my MySQL 5.0.x  :
   * DISTINCT
   * HIGH_PRIORITY
   * SQL_NO_CACHE
   * etc. However, DESCRIBE, WITH ROLLUP and WITH CUBE are not yet supported.
* GROUP BY and HAVING using fields (expressions are not yet supported)
* LIMIT

### Debug mode

If you want to have more information about why squt complained about your query, just append _?debug_ to the front-end URL (i.e. [[http://localhost/squt/?debug]]). With this mode, debug information will be displayed on the graph and/or in the logs.

## Known issues

See [[https://github.com/bperel/squt/issues]].

## Going a bit further

Wonder how it all works ? Have a look at the well-named [[How it works]] page. If you feel you're in to hack the code, the [[Testing]] wiki page may interest you