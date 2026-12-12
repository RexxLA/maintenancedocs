# Working on the ooRexx documentation

How to change a book, add a method with its syntax diagram, build the book
to check it, and commit. The examples add a method to the DateTime class in
the *Reference* (`rexxref`); the other books work the same way.

## 1. What you need

- **A checkout of the whole `docs/trunk`**, not just one book: every book
  uses files in `docs/trunk/oorexx` (common content) and the tools live in
  `docs/trunk/tools`. Use a checkout (`svn co`), not an export: the build
  asks SVN for the revision to put in the book.

  ```
  svn co svn+ssh://USERNAME@svn.code.sf.net/p/oorexx/code-0/docs/trunk docs
  ```

- **ooRexx 5.x** on the PATH: the build tools and the diagram generator are
  Rexx programs.
- **The DocBook tool chain**: `xsltproc`, the DocBook 4.5 DTD and the DocBook
  XSL style sheets; for PDFs also Apache FOP (Java).
  - Windows: `setup.rex` (section 4) downloads all of them.
  - Linux (Debian, Ubuntu): `apt install xsltproc docbook-xml docbook-xsl fop libxml2-utils`.
  - macOS: `xsltproc` comes with the system; `brew install docbook docbook-xsl fop`.

Any text editor will do for the XML. One that shows the tags in colour and
checks that they are balanced saves time.

## 2. Where things are

```
docs/trunk/
  rexxref/en-US/                 the Reference: one .xml file per chapter
    rexxref.xml                  the book: it includes the chapters
    rexxref.ent                  entities: &added53;, &changed53;, ...
    utilityclasses.xml           DateTime, Alarm, Ticker, ... classes
    images/classes/              the class syntax diagrams:
      utilityclasses.ebnf          their grammar, one production each
      datetime_*.svg               the diagrams, generated from it
  rexxpg/, rexxextensions/, ...  the other books, laid out the same way
  oorexx/en-US/                  content shared by all the books
  tools/bldoc_orx/               the build tools (Windows, Linux, macOS)
  tools/RailRoadDiagrams/        ebnf2svg.rex, the diagram generator
```

The books are DocBook 4.5 XML. `bldoc_win` and the Publican files are older
build systems: use `bldoc_orx`.

## 3. Adding a method

A method takes four changes, all in `rexxref/en-US`.

### 3.1 The syntax diagram

Do not draw the SVG by hand or with another tool: every diagram is generated
from the grammar, so that anyone can regenerate it. Add a production to
`images/classes/utilityclasses.ebnf`, next to the other DateTime ones. The
name is `class_method`, all lower case:

```
datetime_example ::= 'example(' format? ')'
```

The notation is W3C EBNF: `'text'` is drawn as written, `?` is optional, `*`
is zero or more, `|` separates alternatives, and a `$` before an alternative
marks it as the default (drawn above the line). Then generate its SVG:

```
cd images\classes
rexx ..\..\..\..\tools\RailRoadDiagrams\ebnf2svg.rex utilityclasses.ebnf datetime_example
```

This writes `datetime_example.svg` next to the grammar. Without a production
name, every diagram in the file is regenerated. `rexx ebnf2svg.rex --help`
explains the options.

### 3.2 The method's section

In `utilityclasses.xml`, the DateTime methods are in alphabetical order,
each in a `<section>`. Copy a neighbour (`daysInYear` is a short one) and
change it:

```xml
<section id="mthDateTimeExample"><title>example</title>
<indexterm><primary>example method</primary>
<secondary>of DateTime class</secondary></indexterm>
<indexterm><primary>method</primary>
<secondary>example method</secondary>
<tertiary>of DateTime class</tertiary></indexterm>

<mediaobject>
<imageobject>
<imagedata fileref="images/classes/datetime_example.svg" scale="55" />
</imageobject>
</mediaobject>

<para>&added53;Returns ... See also
<xref linkend="mthDateTimeDaysInYear"/>.
</para>
</section>
```

- The `id` is `mth` + class + method, in camel case. Every link to the
  method uses it, so it must be unique in the book.
- The two `indexterm`s put the method in the index.
- `&added53;` marks something new in 5.3.0 (`&changed53;` marks a change).
  The release turns these marks into nothing.
- `<xref linkend="id"/>` links to another section; it prints that section's
  title. For words in the text, use `<methodname>`, `<literal>` (values),
  `<parameter>` (arguments) and `<programlisting>` (examples). An example
  in Rexx is `<programlisting language="rexx">`: the highlighted build (below)
  colours only those.

### 3.3 The link in the class's method table

Near the start of the class (`<section id="clsDateTime">`) there is a table
of all its methods. Add a `<member>` in alphabetical order:

```xml
<member><xref linkend="mthDateTimeExample" xrefstyle="select:title"/></member>
```

### 3.4 Other places

If the method belongs to an inherited list (a mixin class), the table may
include another file (`<xi:include href="...methods.xml"/>`): add the link
there. Text elsewhere that mentions the method should link to it with
`<xref>`.

## 4. Building the book

### Once

Copy `docs/trunk/tools/bldoc_orx` to a folder of its own, outside the
checkout (the build writes its output there), and open a command prompt in
it. On Windows run `rexx setup`: it downloads `xsltproc`, FOP, the DocBook
files and the fonts into that folder. Then tell the tools where the
checkout is:

```
rexx docpath R:\path\to\docs
```

### Each time

```
rexx doc2HTML rexxref
```

Point a browser at `html_folders\rexxref\index.html`. The Reference takes
about three minutes and makes about 1,700 pages; the method is on its own
page, `mthDateTimeExample.html`. For the PDF:

```
rexx doc2pdf rexxref
```

It goes to `pdf_files`. It takes longer and needs Java.

`doc2HTML` and `doc2pdf` make the book without syntax highlighting, which is
all a check needs: what you commit is the same either way. `hldoc2HTML` and
`hldoc2pdf` make it with the Rexx examples highlighted; they need the Rexx
Parser, which comes with ooRexx 5.3.0.

### A quick check

The HTML build accepts a broken link without saying so. After
`rexx docprep rexxref`, which prepares the book in `work_folder`,
`xmllint` checks every link in about one second:

```
xmllint --noout --xinclude --postvalid work_folder\rexxref.xml 2>&1 | find "IDREF"
```

It must print nothing; otherwise it names the `linkend` that points
nowhere. The full output also has six validity errors that are already in
the book (as of r13919): only new ones are yours. `xmllint` comes with the
`libxml2-utils` package on Linux, with macOS, and in the `bldoc_orx` folder
after `setup.rex` on Windows.

## 5. Committing

`svn status` in `docs` lists your changes. The new SVG files show up with
`?`: add them before committing, or the book will point to files that are
not there.

```
svn add rexxref\en-US\images\classes\datetime_example.svg
svn commit -m "rexxref: DateTime~example" rexxref\en-US\utilityclasses.xml rexxref\en-US\images\classes
```

See *Committing guide.md*, next to this file, for the rest: SSH keys,
checking a commit, and fixing one.
