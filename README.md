# Python Libraries

> Hands-on Jupyter Notebooks covering three core Python libraries for data science: **NumPy**, **Pandas**, and **Matplotlib**.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

---

## What is Python?

**Python** is a high-level, general-purpose programming language known for its clean, readable syntax. It's widely used in data science, machine learning, web development, automation, and scientific computing.

Much of Python's power comes from its **libraries**: reusable collections of code that give you ready-made tools, so you don't have to write everything from scratch. This repository covers the three libraries that form the foundation of almost every data science workflow.

---

## Repository Structure

```
Python-Libraries/
├── NumPy - Python/
│   ├── NumPy_Python_Library.ipynb
│   ├── Universal_Functions_NumPy.ipynb
│   └── README.md
├── Panda - Python/
│   ├── Panda_Python_Library.ipynb
│   ├── data.csv
│   ├── data.json
│   ├── workout_data.csv
│   └── README.md
└── Matplotlib - Python/
    ├── Matplotlib_Python_Library.ipynb
    └── README.md
```

Each folder has its own `README.md` with a full table of contents for that notebook.

---

## The Libraries

### 1. NumPy (Numerical Python)

**What it does:** NumPy provides the `ndarray`, a fast, memory-efficient multi-dimensional array, along with mathematical functions that operate on whole arrays at once. It's the base that Pandas, Matplotlib, SciPy, and scikit-learn are built on.

**Why it matters:** NumPy operations run in optimized C code, so they're much faster than plain Python lists for numerical work.

**Topics covered:**
- Creating arrays (`array`, `arange`, `zeros`, `ones`, `linspace`, random arrays)
- Indexing, slicing, data types, and type casting
- Array attributes, copy vs. view, reshaping, `ravel` and `flatten`
- Arithmetic operations, iterating, and transposing
- Joining, splitting, repeating, searching, sorting, and filtering arrays
- Aggregate functions, logical operations, broadcasting, and vectorization
- Handling missing values (`NaN`)
- **Universal functions (ufuncs):** arithmetic, rounding, logs, sums, products, differences, LCM/GCD, trigonometric, hyperbolic, and set operations

```python
import numpy as np
arr = np.array([1, 2, 3, 4])
print(arr * 2)        # [2 4 6 8]
```

📂 [NumPy - Python](NumPy%20-%20Python/)

---

### 2. Pandas (Data Analysis)

**What it does:** Pandas provides two main data structures for working with tabular data: **Series** (a single labeled column) and **DataFrame** (a full table of rows and columns, like a spreadsheet). It makes it easy to load, clean, transform, and analyze data.

**Why it matters:** Real-world data is messy. Pandas is the standard tool for reading CSV/JSON files, fixing missing or incorrect values, and preparing data for analysis or machine learning.

**Topics covered:**
- Series, DataFrames, labels, and indexing (`loc` / `iloc`)
- Operators, modifying Series, and key/value objects
- DataFrame attributes and methods, and broadcasting
- Reading **CSV** and **JSON** files
- Analyzing data (`head`, `tail`, `info`, `describe`)
- Data cleaning: empty cells, wrong formats, wrong data, and duplicates
- Lambda functions with `apply()`
- Joins and merges (`concat`, `merge`)
- Plotting directly from DataFrames

```python
import pandas as pd
df = pd.read_csv("data.csv")
print(df.head())
```

📂 [Panda - Python](Panda%20-%20Python/) (includes the sample datasets `data.csv`, `data.json`, and `workout_data.csv`)

---

### 3. Matplotlib (Data Visualization)

**What it does:** Matplotlib is Python's core plotting library. It turns data into charts such as line plots, bar charts, histograms, scatter plots, pie charts, and 3D plots.

**Why it matters:** Visualizing data helps you spot patterns, trends, and outliers that are hard to see in raw numbers. It's also how you present results to others.

**Topics covered:**
- Components of a figure (Figure, Axes, Canvas)
- Pyplot API vs. Object-Oriented API
- Plotting, markers, line styles, labels, titles, and grid lines
- Subplots
- Histograms, box plots, pie charts, and count plots
- Univariate and bivariate analysis
- Scatter plots
- 3D plots

```python
import matplotlib.pyplot as plt
plt.plot([1, 2, 3], [4, 1, 6])
plt.title("Simple Line Plot")
plt.show()
```

📂 [Matplotlib - Python](Matplotlib%20-%20Python/)

---

## How to Open the Notebooks

### Option 1: Google Colab (no installation needed)

Click a badge to open the notebook directly in your browser:

| Notebook | Open |
|---|---|
| NumPy | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Karan-Roshan/Python-Libraries/blob/main/NumPy%20-%20Python/NumPy_Python_Library.ipynb) |
| NumPy ufuncs | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Karan-Roshan/Python-Libraries/blob/main/NumPy%20-%20Python/Universal_Functions_NumPy.ipynb) |
| Pandas | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Karan-Roshan/Python-Libraries/blob/main/Panda%20-%20Python/Panda_Python_Library.ipynb) |
| Matplotlib | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Karan-Roshan/Python-Libraries/blob/main/Matplotlib%20-%20Python/Matplotlib_Python_Library.ipynb) |

Or open them manually:
1. Go to [colab.research.google.com](https://colab.research.google.com/).
2. Select **File → Open notebook → GitHub**.
3. Paste this repository's URL and choose a notebook.

> **Note:** The Pandas notebook reads `data.csv`, `data.json`, and `workout_data.csv`. In Colab, upload these files using the **📁 Files** panel on the left before running those cells.

NumPy, Pandas, and Matplotlib come pre-installed in Colab.

### Option 2: JupyterLab (run locally)

**1. Clone the repository**
```bash
git clone https://github.com/Karan-Roshan/Python-Libraries.git
cd Python-Libraries
```

**2. Install the required packages**
```bash
pip install numpy pandas matplotlib jupyterlab
```

**3. Launch JupyterLab**
```bash
jupyter lab
```

JupyterLab opens in your browser. Open any folder and click a `.ipynb` file to start. Run cells one at a time with **Shift + Enter**.

---

## Who Is This For?

- Beginners learning Python for data science
- Students who want a structured, example-driven reference
- Anyone preparing for data analyst or data science interviews
