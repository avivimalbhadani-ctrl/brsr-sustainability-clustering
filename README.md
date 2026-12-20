# Cluster Analysis of Indian Chemicals Sector Companies Using BRSR Disclosure Data

**Avi Bhadani** · MSc Business Analytics dissertation, University of Greenwich, 2026

[View the completed Python notebook](./1783_corrected_notebook_FINAL.ipynb) · [View the Excel dataset](./BRSR_Final_Master_Dataset_Avis_Project.xlsx)

Which Indian chemicals companies have similar patterns of resource use, emissions and waste? I collected data from public Business Responsibility and Sustainability Reports (BRSR) filed with the BSE and NSE, then used Python to compare **80 listed companies**.

## What I found

Two groups used about six million kilolitres of water per company on average. Yet the average share of waste recycled was **45.6% in Group 1** and **7.4% in Group 2**, a gap of **38.2 percentage points**.

| Group in Model A | Companies | Average water use per company (kL) | Average recycling rate |
| --- | ---: | ---: | ---: |
| 0 | 13 | 174,969 | 41.6% |
| 1 | 25 | 5,853,925 | 45.6% |
| 2 | 13 | 6,001,739 | 7.4% |
| 3 | 29 | 406,056 | 34.7% |

Each company carries equal weight in the averages. The group numbers match the notebook. They do not rank companies by sustainability.

Waste generated and waste recycled both helped define the groups, so the comparison alone cannot explain the gap. Before using one company as a benchmark for another, I would check whether both reports cover the same waste types and operations.

## How I built the dataset

I screened **130 records** in the Excel workbook. Of these, 96 met the 70% data completeness threshold. Sector and duplicate checks left 82 companies.

I filled missing values with the median for each measure. For two companies, that produced estimates of waste recycled that exceeded total waste generated. I excluded those records, leaving **80 companies**. I capped one other recycling ratio at 100% for the analysis and kept the original figures in the workbook.

The final sample covers 77 companies reporting for FY 2023-24 and three reporting for calendar year 2023.

## How I compared companies

- **Model A** groups companies by six totals covering energy use, water use, Scope 1 and Scope 2 greenhouse gas emissions, waste generated and waste recycled. I applied a log transformation and standardised the inputs before fitting K-means.
- **Model B** examines how the groups change when using ratios. It compares recycling rates, Scope 2 emissions as a share of combined Scope 1 and 2 emissions, and water use per unit of energy.
- **Sensitivity checks** compare three and four clusters, add turnover-based intensity measures and test completeness thresholds of 60%, 70% and 80%.

## Run the analysis

1. Download the [workbook](./BRSR_Final_Master_Dataset_Avis_Project.xlsx) and open the [final notebook](./1783_corrected_notebook_FINAL.ipynb) in Google Colab or Jupyter.
2. In Colab, upload the workbook to `/content/` with its original filename. In Jupyter, save it beside the notebook and remove `/content/` from the first cell's file path.
3. Run the cells in order in a fresh session. The early comparisons use 82 companies. For the final results, look for `Updated Solution (80 companies)` and `Model A Cluster Profiles`.

The notebook writes charts and `final_company_cluster_assignments.csv` to the working directory.

For a local Jupyter setup, install the packages in the notebook's Python environment.

```bash
python -m pip install pandas openpyxl numpy scipy scikit-learn matplotlib seaborn
```
