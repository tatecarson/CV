# CV

`Carson.CV.tex` builds the public CV (`Carson.CV.pdf`, A4). Pushing a changed `Carson.CV.pdf` to main rebuilds tatecarson.com.

All content lives in `sections/`, one file per section. Change a fact there once and every version picks it up.

Tailored versions are short main files that only choose sections, their order, paper size, and switches:

- `Carson.CV.loyola.tex`: music industry line (`\loyolatrue`), adds Music Industry and Business Experience.
- `Carson.CV.lsuno.tex`: contemporary and commercial music, jazz and production line (`\lsunotrue`), adds Professional Experience in Music and a jazz performance section.

Switches are set in each main file and tested in `sections/` with `\ifloyola`, `\iflsuno`, and `\ifcoursework`. Work-history entries used only by tailored versions are defined once in `sections/experience-entries.tex`.

Build any version with `latexmk -xelatex <main>.tex` from this folder. Tailored PDFs are not committed.
