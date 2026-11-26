# Assignment 9 — PCA hedging of SOFR swaps

Aditya Amit Shah · as22008 · FRE-GY 9743

[Completed notebook](Assignment9.ipynb) · [HTML copy](submission/Assignment_9_as22008.html) · [Word submission](submission/Assignment_9_Submission_as22008.docx)

Three principal components explain 99.7500% of the variance in 129 daily changes in USD SOFR OIS quotes through February 26, 2026. The 13 spot swaps span these three exposures, so the weighted and unweighted minimum-norm hedges coincide. Applying historical quote moves to the valuation-date DV01s gives a daily P&L standard deviation of $11,354 before hedging and $143 after hedging.

The notebook reports the calibration-date swap prices, portfolio and hedge quote risks, PC loadings, reconstructed portfolio risk, and signed notionals for both hedges. Positive hedge weights receive fixed, and negative weights pay fixed.

## Reproduce the analysis

From the repository root, use a Python 3.11 environment with the packages in `requirements.txt`. Launch Jupyter in that environment, open `Assignment9.ipynb`, and restart the kernel and run all cells. The supplied `swap_data.xlsx` and `fixedincomelib` are included.
