# Applied Statistics - Course Project

Author : Clyde Watts
Date   : 2026-09-09

This repository [https://github.com/clydewatts1/PDFA_Applied_Statistics_Project] is a container for problems associated with Applied Statistics Module. It applies a number of statistical methods on the iris dataset using Jupyter notebooks, as documented in [problems.ipynb](problems.ipynb)


## Overview

This project and associated notebook answers the questions in the [Assessment Brief](roughwork/assessments.md) on the iris dataset applying various statistical methods including distributions, correlation, t-tests, and ANOVA.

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
1. Open [problems.ipynb](problems.ipynb) in Google Colab.
2. Ensure the `data/iris.csv` file is accessible, or let the notebook download it automatically.
3. Install the required dependencies by running:
   ```python
   !pip install -r requirements.txt
   ```
4. Execute the notebook cells sequentially to perform the analysis.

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
The dataset is stored in `data/iris.csv`, with an automatic download fallback built into the notebook if the local file isn't found. The original source of the dataset can be found [here](https://archive.ics.uci.edu/ml/datasets/iris).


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

## Notes

AI Usage: 
The author is a heavy user of AI agentic software factory methodologies and tools in his work.
- Gemini Antigravity (used for code suggestions and completions)
- GitHub Copilot (used for code suggestions and completions)