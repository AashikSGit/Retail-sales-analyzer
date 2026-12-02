# Retail Sales Analyzer

A small, hands-on Python project for practicing array-based analysis with [NumPy](https://numpy.org/). The notebook uses a compact sample of product sales across four months to explore totals, rankings, month-to-month changes, filtering, and product trends.

## Project contents

- `retail_sales_analyzer.ipynb` — the analysis notebook, including the sample data and all calculations.

The sample is defined directly in the notebook; no separate CSV or external dataset is needed. It contains six products and four months (January through April). Each number represents a sales count for that product in that month. There are no prices or costs, so the project analyzes quantities rather than revenue or profit.

## What the notebook practices

- Creating and inspecting NumPy arrays and their shape
- Summing sales by product, by month, and across the full dataset
- Finding the best-selling product and strongest month
- Ranking products by total sales
- Calculating month-to-month changes for each product with `np.diff`
- Filtering products whose total sales exceed 50
- Calculating each product's share of overall sales
- Classifying product patterns as growth, decline, stable, non-declining, non-growing, or fluctuating

## Sample findings

Based on the data currently in the notebook:

- Total sales across the sample: **331**
- Highest-selling product: **Phone** with **133** sales
- Highest-sales month: **April** with **93** sales
- Products above 50 total sales: **Laptop**, **Phone**, and **Tablet**

These results describe only the small, hard-coded practice dataset.

## Getting started

You need Python 3 and Jupyter Notebook or JupyterLab. From the project root, create and activate a virtual environment if desired, then install the dependency and launch Jupyter:

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install NumPy and JupyterLab:

```bash
python -m pip install numpy jupyterlab
```

Launch JupyterLab and open the notebook:

```bash
jupyter lab
```

You can also open `retail_sales_analyzer.ipynb` in an editor with notebook support. Run the cells from top to bottom so that the arrays and calculated values are defined before they are used.

## Possible next steps

- Move the sample data into a CSV file and load it with pandas.
- Add input validation and handle missing or invalid values.
- Expand the dataset to cover more products and months.
- Add charts for monthly totals, product rankings, and sales trends.
- Compare periods using percentage growth as well as absolute change.

## License

No license is currently specified for this project.
