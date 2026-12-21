# Aspect-Based Sentiment Analysis of E-Commerce Customer Reviews

B.Sc. (Hons) Computer Science, Dyal Singh College, University of Delhi. Semester VII research project (UGCF-2022), December 2026.

- **Author:** Vivek Nishad (23021570062), main model DeBERTa-v3
- **Project partner:** Bhavya Parashar (23/43077), main model RoBERTa (separate report)
- **Supervisor:** Prof. Hema Banati

This repository holds the LaTeX source of the dissertation report. The report covers the problem, the literature review of 53 sources, the research design and hypotheses, the data audit, and a pilot study comparing RoBERTa and DeBERTa-v3 on Trustpilot reviews of five fashion shops.

## Build

The project needs **XeLaTeX** (not pdfLaTeX) and **biber**.

**VS Code (LaTeX Workshop)**
1. Open the project folder and open `main.tex`.
2. Run **LaTeX Workshop: Build with recipe** and choose **latexmk (xelatex)** (Ctrl+Shift+P, then type `build with recipe`).
3. Open the PDF with Ctrl+Alt+V.

**Terminal**
```
latexmk -xelatex main.tex
```

**Overleaf**
1. Upload the project as a zip.
2. Menu, then Compiler, then **XeLaTeX**. The main document is `main.tex`. Biber runs automatically.

`latexmkrc` (`$pdf_mode = 5;`) and the first line of `main.tex` (`% !TEX program = xelatex`) force XeLaTeX whichever button is used. If a build fails, delete the build files (VS Code: **Clean up auxiliary files**) and build again. The first error in `main.log` is the one that matters.

## Files

| File | Content |
|---|---|
| `main.tex` | Layout, fonts, margins (3.8 cm), and the student name and roll number at the top |
| `frontmatter.tex` | Cover, acknowledgement, application letter, certificate, originality, plagiarism report, abstract, contents |
| `chapters/ch1_introduction.tex` | Chapter 1: Introduction |
| `chapters/ch2_motivation_problem.tex` | Chapter 2: Motivation and problem definition, research questions, hypotheses |
| `chapters/ch3_notations_preliminaries.tex` | Chapter 3: Notation, the pre-trained encoders and the loss functions |
| `chapters/ch4_literature_review.tex` | Chapter 4: Literature review, search record and research gap |
| `chapters/ch5_methodology.tex` | Chapter 5: Dataset, pilot method, results and the joint comparison |
| `chapters/ch6_conclusion_future_work.tex` | Chapter 6: Conclusion, plan for Semester VIII, risks |
| `chapters/ch8_appendix.tex` | Chapter 8: Appendix (abbreviations, per-fold tables, per-aspect table, commands) |
| `references.bib` | The 53 sources (APA 7) and the other cited works |
| `citation_keys.txt` | Paper number to citation key |
| `figures/` | College logo and the validation-loss figure |

Chapter 7 (References) is printed from `references.bib`.

## Citing (APA 7)

```
\textcite{devlin2019bert}   ->  Devlin et al. (2019)
\parencite{devlin2019bert}  ->  (Devlin et al., 2019)
```

In `main.tex`, `\allrefsfalse` means only the papers you cite appear in References. Do not switch it to true, because that prints every entry in the file.

## Before submitting

- Search the project for `\fillin`. Every red bracket in the PDF is a placeholder.
- Fill in by hand: address, phone numbers, signatures, Faculty, similarity index, word count, and the plagiarism-software name (stays red until a check has been done).
- The AI-use declaration is the author's own to complete.
- Open every paper marked title-only in the comment at the top of `chapters/ch4_literature_review.tex` and check the sentence that describes it.
- Check each number in Chapter 5 and the joint-comparison section against `results.json` and `predictions.csv`.
- Remove build files from version control (see `.gitignore`).

## Scope and honest limits

- The pilot is a simplified task: the aspect is given and the model predicts only the polarity. It uses one seed and 4-fold cross-validation grouped by review.
- The report does **not** claim that DeBERTa-v3 beats RoBERTa in general, that focal loss or the gated hybrid works, or that focal loss or ensembles are new.
- The Packaging column in our copy of the dataset was corrupted (all zero values), so the study uses 13 of the 14 aspects.
- The dataset licence has not been verified. Its source is Davoodi et al. (2026), figshare DOI 10.6084/m9.figshare.24980994.v1.
- Full experiments (presence detection, focal loss, hybrid, controls, repeated seeds, bootstrap, calibration) are planned for Semester VIII.

## Known limits of the bib file

- Entries come from a corrected CSV, not checked against every publisher page. Open each paper before relying on it.
- Papers with no DOI show a URL. arXiv papers are cited as preprints.