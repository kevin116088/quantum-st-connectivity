# QIC Final Project

Final project materials for the Quantum Information and Computation course.

The project includes the LaTeX source for the written report, a LaTeX wrapper for the presentation, final deliverables, and the selected reference paper.

## Repository Structure

```text
.
|-- deliverables/
|   |-- final_presentation.pdf
|   |-- final_presentation.pptx
|   `-- final_report.pdf
|-- presentation/
|   |-- assets/
|   |   `-- qic_shien_boyu_source.pdf
|   `-- qic_presentation.tex
|-- references/
|   `-- chosen_2510.08403v1.pdf
|-- report/
|   |-- Misc/
|   |   `-- Tcolorbox Setups.tex
|   |-- 0_main.tex
|   |-- other_example.tex
|   `-- st_connectivity_network.tex
|-- .gitignore
|-- LICENSE
`-- README.md
```

## Build the Report

The report requires XeLaTeX and the following fonts:

- DFKai-SB
- Microsoft JhengHei
- Cambria
- Times New Roman

From the `report` directory, compile twice to resolve references and the table of contents:

```bash
xelatex 0_main.tex
xelatex 0_main.tex
```

The generated document is `report/0_main.pdf`.

## Build the Presentation

From the `presentation` directory:

```bash
xelatex qic_presentation.tex
```

The wrapper includes the source slide PDF page by page and produces `presentation/qic_presentation.pdf`.

## Final Deliverables

Ready-to-view versions are available in `deliverables`. The project video is not stored in this repository because it exceeds GitHub's 100 MB file limit.
