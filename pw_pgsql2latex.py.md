## LaTex table and image generator for timelines and temporal tables

Generate LaTex and TIKZ files from PostgreSQL's `psql` command output

![Screenshot of Latex document](https://github.com/Piiit/pwScripts/blob/master/res/pgsql2latex-screen01.jpg)


Download
--------
 * [pw_pgsql2latex.py](https://github.com/Piiit/pwScripts/blob/master/pw_pgsql2latex.py)



Usage
-----
```
usage: pw_pgsql2latex.py [-h] [--manual] [-o FILE] [-a | -A | -t | -f | -F]
                         FILE

positional arguments:
  FILE                  Input files taken from the "psql --echo-all" output
                        Use a dash, i.e. -, if you want to use STDIN.

optional arguments:
  -h, --help            show this help message and exit
  --manual              Print a short manual showing the module docstring of
                        pw_pgsql2latex.py
  -o FILE, --output FILE
                        Put output into FILE; default is STDOUT
  -a, --all             OUTPUT TYPE: Output the LaTex table and the TIKZ
                        figure side-by-side. This is the default.
  -A, --All             OUTPUT TYPE: Output the LaTex table above the TIKZ
                        figure.
  -t, --table-only      OUTPUT TYPE: Output the LaTex table only.
  -f, --figure-only     OUTPUT TYPE: Output the TIKZ figure only.
  -F, --figure-standalone
                        OUTPUT TYPE: Output the TIKZ figure as a standalone
                        LaTex file.
```

Introduction
------------
Reads an PostgreSQL (`psql --echo-all`, see man-page of psql for further
details) output, and creates a standalone TIKZ tex-figure, or combined
table/figure LaTex file to be used with `\input{filename}`. To configure each
output table or timeline a SQL comment starting with `TIKZ:` must be provided.
In addition this script needs the following prerequisites for the input:
  1. There must be at least 2 columns for VALID TIME for each table
  2. Each relation must have a TIKZ config line as SQL comment (see below)
  3. A single timeline can be defined with `TIKZ: timeline, from, to, desc`
     This is optional.

NB: Since version 0.8 it also supports TSV files, instead of PostgreSQL output.

We do not use some Python PostgreSQL libs here, because TEMPORAL OPERATORS are
not supported yet. Another reason is that we can create output files manually,
if we do not have a (TEMPORAL) POSTGRESQL instance running.


TIKZ-comment syntax
-------------------
First argument after `TIKZ:` is the type of drawing. The following lines
describe which types are supported:
  1. `-- TIKZ: relation[-table], [abbrev], start column, [end column],
     description` <br>
     If you put `relation-table` as drawing-type, a table and a diagram will be
     printed.
     The abbreviation is optional (it is used for tuple names). If you want to
     suppress it, do not forget to put the comma separator anyway.
     If `end column` is empty, the parser assumes a PostgreSQL rangetype at
     `start column`.
  2. `-- TIKZ: timeline, from, to, description`
  3. `-- TIKZ: config, key, value` <br>
     The key and value of this line is used for the combined table/figure
     picture, or for the standalone tikzpicture file. You can configure the
     label and caption of figures for instance.

```
     Possible configurations by key/value:
     key                value
     ------------------------------------------------------------------------
     label              TEX label \label
     caption            TEX figure caption
     subfigure-left     left subfigure column's width
     subfigure-right    right subfigure column's width. Both subfigure widths
                        should sum up to 0.9 (0.1 space in between is fixed).
                        However, I keep it configurable in order to not be too
                        restrictive.
     tablecaption       subfigure's table caption
     tablelabel         subfigure's table label
     graphcaption       subfigure's graph caption
     graphlabel         subfigure's graph label
```

Example
-------
If you run the following code as a file with `psql -a -d DBNAME -f FILENAME`...
```
   -- TIKZ: relation, r, ts, te, Input relation r
   TABLE r;
   -- TIKZ: relation, s, ts, te, Input relation s
   SELECT * FROM s WHERE a='B';
   -- TIKZ: timeline, 0, 10, time
   -- TIKZ: config, figure01, This is a caption (latex-syntax possible)
```
...then you get the following output, which serves as input to
 **pw_pgsql2latex.py**.
```
   -- TIKZ: relation, r, ts, te, Input relation r
   TABLE r;
    a | ts | te
   ---+----+----
    B |  1 |  7
    B |  3 |  9
    G |  8 | 10

   -- TIKZ: relation, s, ts, te, Input relation s
   SELECT * FROM s WHERE a='B';
    a | ts | te
   ---+----+----
    B |  2 |  5
    B |  3 |  4
    B |  7 |  9

   -- TIKZ: timeline, 0, 10, time

   -- You can refer to this figure with \ref{fig:input001}
   -- TIKZ: config, label, input001
   -- TIKZ: config, caption, Input relations \textbf{r} and \textbf{s}
```

You can also use TSV for relations, instead of PostgreSQL outputs. If you want to do
so, add `-- TIKZ: TSV` as very first line of your input file. The first non-comment
line will be interpreted as beginning of a table, that is, the header followed by
some lines representing tuples. NB: Separate each header or tuple with tabulators.

The full piped command is then: `psql -a -d DBNAME -f FILENAME |
pgsql2latex.py -o OUTPUTFILE -`.
To use the `OUTPUTFILE` inside a LaTex document, just add a input-command
 `\input{OUTPUTFILE}`.

Changelog
---------
  * 0.8
      - Tab-separated-values (TSV) support
      - Support for different input types (currently only Postgres and TSV)
      - Periods instead of single attributes as time point start/end (boundary
        types ignored, i.e., always closed intervals used)
  * 0.7
      - Table above graphs representation with -A or --All
  * 0.6
      - Port to Python 3
      - Inclusive intervals as option
  * 0.5
      - TIKZ-config lines are now key/value pairs
      - Additional config parameters to tweak the TEX output, i.e., subfigure
        column widths
  * 0.4.1
      - BUGFIX: captions are no longer truncated if a comma is found
  * 0.4
      - config line added to provide "label" and "caption" to LaTex
      - command line arguments (see usage output for details; i.e., `--help`)
  * 0.3
      - Parser becomes a generator (i.e., we use yield)
      - Parser simplified, returns only tokens to reuse it later for other
        projects
      - String formatting unified
  * 0.2
      - Reads configs from SQL comments with prefix `-- TIKZ`
      - Checks if TIKZ configs and data input matches
      - Different string formatting techniques tested (just for fun!)
      - Skips SQL commands
      - pylint errors and warnings fixed (most)
  * 0.1
      - Creates a standalone tikz picture from a PostgreSQL output
      - Skips comments and empty lines
      - Restriction: Hard-coded configuration



