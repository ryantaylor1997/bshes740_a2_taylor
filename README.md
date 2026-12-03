# BSHES 740 Assignment 2

This project organizes work for Assignment 2 in BSHES 740 Fall 2026.

This project involves training two natural language processing models 
to predict aspect-level sentiment about Twitter posts related to chronic pain therapies.

## Structure

* `analysis/` contains the source Quarto Markdown file that
implements the analyses for the project.
* `data/` contains the training, test, and evaluation data.
* `drafts/` contains drafts of the project report and figures for the report.
* `literature/` contains the assignment and data brief.
* `results/` is the destination for the trained SVM model R Data files. These are ignored by github to save storage space.

project structured using the [projectr](https://github.com/julia-wrobel/projectr) package.

## Replicating this analysis

To replicate this analysis, run the file `Assignment_2_Taylor.qmd`. 
If running it for the first time on your computer, set the two logical "switch" variables in the first chunk of the code,
`DO_MODEL_FIT` and `DO_MODEL_COMBO`, to be `TRUE`. After trained models are saved in the `results` folder, 
these can be switched to `FALSE` to save processing time.
