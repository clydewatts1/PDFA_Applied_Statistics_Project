# Applied Statistics - Course Project

Author : Clyde Watts
Date   : 2026-09-09

This repository [https://github.com/clydewatts1/PDFA_Applied_Statistics_Project](https://github.com/clydewatts1/PDFA_Applied_Statistics_Project) is a container for problems associated with Applied Statistics Module. It applies a number of statistical methods on the iris dataset using Jupyter notebooks, as documented in [problems.ipynb](problems.ipynb)


## Overview

This project applies the statistical methods taught in the Applied Statistics module to the Iris dataset, answering the questions in the [Assessment Brief](roughwork/assessments.md). A central theme across the notebook is how different statistical methods and groupings impact the interpretation of the same data:

- **Distributions (Problem 1):** Comparing overall vs. per-species petal length distributions against a normal model (with Shapiro–Wilk normality testing).
- **Correlation (Problem 2):** Examining how strong overall correlation differs from within-species correlation between petal length and width.
- **Hypothesis Testing (Problems 3 & 4):** Contrasting pairwise Welch's t-tests with one-way ANOVA (and Tukey's HSD) to show how multiple comparisons affect Type I error risk.

Course repository: [https://github.com/ianmcloughlin/applied-statistics](https://github.com/ianmcloughlin/applied-statistics)

## Repository Structure

The repository contains the following key files and folders:
- `problems.ipynb`: Jupyter notebook containing the applied statistics problems and solutions.
- `data/iris.csv`: Iris dataset used for analysis.
- `requirements.txt`: List of project dependencies.
- `AGENTS.md`: Documentation of AI usage guidelines.
- `.gitignore`: Git ignore file.
- `README.md`: Project README file.
- `roughwork/`: Folder containing rough work and assessment briefs.
- `roughwork/assessments.md`: Assessment brief for the Applied Statistics module.

  



## Setup and Running

### Google Colab

To run this project on Google Colab:
1. Open [problems.ipynb](problems.ipynb) in Google Colab  [here](https://colab.research.google.com/github/clydewatts1/PDFA_Applied_Statistics_Project/blob/main/problems.ipynb).
2. Execute the notebook cells sequentially to perform the analysis.

### Local Setup

To run this project locally:
1. Clone the repository:
   ```bash
   git clone https://github.com/clydewatts1/PDFA_Applied_Statistics_Project
   cd PDFA_Applied_Statistics_Project
   ```
2. (Optional) Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch the Jupyter notebook:
   ```bash
   jupyter notebook problems.ipynb
   ```

### VS Code

To run this project in VS Code:
1. Ensure you have the Python extension installed.
2. Open the repository folder in VS Code.
3. (Optional) Create and activate a virtual environment as described in the Local Setup section.
4. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Open `problems.ipynb` in VS Code and use the Jupyter extension to run the notebook cells sequentially.
  

## Data

The Iris dataset is a classic dataset used for demonstrating statistical analysis and machine learning techniques. It contains features associated with 3 species of Iris flowers: setosa, versicolor, and virginica.
The dataset is stored in `data/iris.csv`, with an automatic download fallback built into the notebook if the local file isn't found. The original source of the dataset can be found [here](https://archive.ics.uci.edu/dataset/53/iris).


## Tools Used

- Python 3.13.5
- Jupyter Notebook
- pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- VS Code
- Git

The required Python packages are listed in [requirements.txt](requirements.txt)

## Author & Course Context

Author: Clyde Watts   
Programme: Higher Diploma in Science in Computing in Data Analytics  
Course: Principles of Applied Statistics
Lecturer: Dr Ian McLoughlin  

## References

### Dataset
- [Iris Dataset (Seaborn CSV)](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv)
- [UCI Machine Learning Repository — Iris Dataset](https://archive.ics.uci.edu/dataset/53/iris)

### Problem 1: Exploring Petal Length
- [Seaborn `histplot` Documentation](https://seaborn.pydata.org/generated/seaborn.histplot.html)
- [Exploratory Data Analysis on Iris Dataset — GeeksforGeeks](https://www.geeksforgeeks.org/data-analysis/exploratory-data-analysis-on-iris-dataset/)
- [Normal Distribution — Wikipedia](https://en.wikipedia.org/wiki/Normal_distribution)
- [Shapiro–Wilk Test — Wikipedia](https://en.wikipedia.org/wiki/Shapiro%E2%80%93Wilk_test)
- [SciPy `scipy.stats.shapiro` Documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.shapiro.html)

### Problem 2: Correlation Between Petal Length and Petal Width
- [Pearson Correlation Coefficient — Wikipedia](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient)
- [SciPy `scipy.stats.pearsonr` Documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.pearsonr.html)
- [Restriction of Range (Statistical Conclusion Validity) — Wikipedia](https://en.wikipedia.org/wiki/Statistical_conclusion_validity#Restriction_of_range)
- [Simpson's Paradox — Wikipedia](https://en.wikipedia.org/wiki/Simpson%27s_paradox)

### Problem 3: Comparing Species Using t-Tests
- [Student's t-test — Wikipedia](https://en.wikipedia.org/wiki/Student%27s_t-test)
- [Welch's t-test — Wikipedia](https://en.wikipedia.org/wiki/Welch%27s_t-test)
- [SciPy `scipy.stats.ttest_ind` Documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html)
- [Seaborn `stripplot` Documentation](https://seaborn.pydata.org/generated/seaborn.stripplot.html)

### Problem 4: Comparing the Species Using ANOVA
- [ANOVA — Qualtrics](https://www.qualtrics.com/articles/strategy-research/anova/)
- [SciPy `scipy.stats.f_oneway` Documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.f_oneway.html)
- [SciPy `scipy.stats.tukey_hsd` Documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.tukey_hsd.html)
- [How to Perform a One-Way ANOVA in Python — GeeksforGeeks](https://www.geeksforgeeks.org/python/how-to-perform-a-one-way-anova-in-python/)
- [Analysis of Variance — Wikipedia](https://en.wikipedia.org/wiki/Analysis_of_variance)
- [Family-wise Error Rate — Wikipedia](https://en.wikipedia.org/wiki/Family-wise_error_rate)

## Notes

AI Usage: 
The author is a heavy user of AI agentic software factory methodologies and tools in his work. The author did not rely solely on AI for the project but used it to assist with code suggestions, completions, and other development tasks as per agents.m methodologies. The AI tools were used to enhance productivity and ensure code quality, but all final decisions and implementations were made by the author.
- Gemini Antigravity (used for code suggestions and completions)
- GitHub Copilot (used for code suggestions and completions)