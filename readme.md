# Sawaiz Syed · Curriculum vitae

Build from this directory with XeLaTeX (tested with BasicTeX 2026).

~~~sh
xelatex -halt-on-error cv.tex
xelatex -halt-on-error cv.tex
~~~

Edit the role, education, publication and skill files included by cv.tex.
The research counts use the dated, author-disambiguated INSPIRE-HEP record
at [sawaizsyed.com/research](https://sawaizsyed.com/research/).

After rebuilding, refresh the copy served by the personal site when both
repositories are checked out side by side.

~~~sh
cp cv.pdf ../sawaiz.github.com/cv.pdf
~~~
