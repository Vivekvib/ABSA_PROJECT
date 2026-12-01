OVERLEAF SETUP
1. Overleaf > New Project > Upload Project > choose the zip.
2. Menu (top left) > Compiler > XeLaTeX.  Main document: main.tex.  Biber runs by itself.
3. Recompile twice after any change so the contents page and references update.

FILES
main.tex              layout, fonts, margins (3.8 cm, from the college sample), your details at the top
frontmatter.tex       cover, acknowledgement, application letter, certificate, originality, plagiarism report, abstract, contents
chapters/ch1..ch8     one file per chapter (chapter 7 References is printed from references.bib)
references.bib        the 53 papers (APA 7, sentence-case titles)
citation_keys.txt     paper number -> citation key, e.g. \parencite{devlin2019bert}
figures/dsc_logo.png  college logo

THINGS YOU MUST DO
- Search the project for \fillin : every red [bracket] is a placeholder (abstract, plagiarism-software name, total pages, chapters).
- Fill by hand: address, phone numbers, dates, signatures, Faculty, similarity index, word count.
- The acknowledgement is only a draft. Edit it.
- In main.tex, \allrefsfalse means only papers you cite appear in References. Do not switch it to true (that prints all 53).

CITING (APA 7)
\textcite{devlin2019bert}  -> Devlin et al. (2019)        \parencite{devlin2019bert} -> (Devlin et al., 2019)

KNOWN LIMITS OF THE BIB FILE
- Data comes from your corrected CSV; I have not checked it against the publisher pages. Open each paper before citing it.
- Conference papers print as "Title. Proceedings name, pages." (biblatex-apa style for proceedings without editors); the publisher name is not included because the CSV does not list it.
- Papers with no DOI show a URL instead. arXiv papers are cited as preprints.
