# Retail Sales Analysis

How do weekly sales compare across store types? This project rolls 421,570 department-level sales records up to store-week totals for 45 stores and compares the three store types.

**Tools:** Python, pandas

[View the report](https://cameron-batts.github.io/retail_sales_analysis.html) · [Notebook](Notebook/retail_sales_analysis.ipynb)

## Approach

- Joined weekly department sales to store records (type and size), checking that each sales row matched exactly one store.
- Excluded holiday weeks so ordinary weeks are compared like for like.
- Summed department sales to store-week totals and averaged them by store type.

## Results

| Store type | Average sales per non-holiday week |
| --- | ---: |
| A | $1.37M |
| B | $817K |
| C | $473K |

Type A stores average 1.7 times the weekly sales of Type B and 2.9 times Type C. The overall average is $1.04M per store-week.

## Notes

- Holiday weeks are left out, so these are not full-year figures.
- Store size and location are not controlled for, so the gap between types is descriptive, not a measure of what store type causes.

## Run

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Then open `Notebook/retail_sales_analysis.ipynb` and run the cells in order. [PDF report](Report/retail_sales_analysis.pdf)

**Author:** Cameron Batts · [Portfolio](https://cameron-batts.github.io)
