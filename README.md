# Capstone_2
Sales Territory Performance Analysis
Prepared by: Elvis Ohia
Analysis area: Colorado and Maryland
Analysis period: January 2022 -- December 2025
Project overview
This project analyzes retail sales performance across the Colorado and
Maryland territories. It uses Python in a Jupyter Notebook to combine
sales, store, product, category, and customer information, then examines
revenue, transaction activity, store rankings, rewards shoppers,
product-category performance, and quarterly trends.

The project is intended to support practical business decisions:
understand which territory contributes more revenue, identify leading
product categories, compare store and customer performance, and
highlight areas for further investigation.
Project files
  File                                         Description
  Elvis_Ohia_sales_analysis.ipynb            Jupyter Notebook containing the
Python analysis and visualizations

  Elvis_Ohia_Sales_Territory_Analysis.pptx   Presentation summarizing the
territory analysis and
recommendations

  data/StoreSales.csv                        Transaction-level sales records

  data/StoreDetail.csv                       Store information, including store
location, state, and territory
manager

  data/Products.csv                          Product information and category
identifiers

  data/ProductCategories.csv                 Product category names and
identifiers
data/customer_list.csv                     Customer/rewards information; read
using a pipe (|) delimiter
The CSV files are required to run the notebook. Place them in a folder
named data if you update the notebook paths to use
data/filename.csv, or place them in the notebook's working directory
to match the current pd.read_csv("filename.csv") statements.
Tools and libraries
- Python
- Jupyter Notebook
- pandas --- loading, cleaning, joining, grouping, and summarizing
  data
- NumPy --- numerical operations
- Matplotlib --- charts and visualizations
How to run the analysis
1. Install Python and Jupyter Notebook (or use JupyterLab).
2. Install the required libraries:
   pip install pandas numpy matplotlib notebook
3. Download or place the five source CSV files in the notebook's
   working directory.
4. Open Elvis_Ohia_sales_analysis.ipynb in Jupyter.
5. Run the notebook cells in order, from top to bottom.
6. Review the displayed tables and charts for each analysis question.
Important: The notebook currently reads the CSV files by filename
(for example, pd.read_csv("StoreSales.csv")). If the files are kept
inside a data subfolder, change those paths to data/StoreSales.csv,
data/StoreDetail.csv, and so on.
Analysis workflow
The notebook is organized around the following tasks:
1. Territory overview --- filters the store details to Colorado and
   Maryland and displays store IDs, locations, states, and territory
   managers.
2. Monthly revenue trend --- converts transaction dates to dates,
   groups sales by month and state, and plots Colorado against
   Maryland.
3. Store revenue rankings --- calculates revenue by store, joins
   the results to the territory store list, ranks stores, and
   visualizes the rankings.
4. Top rewards shoppers --- filters sales to the two states,
   matches rewards IDs to the customer list, and identifies the
   highest-spending rewards shoppers in each state.
5. Product-category analysis --- joins sales to product and
   category details, summarizes monthly category transactions and
   revenue, ranks categories, and plots category trends and
   transaction/revenue relationships.
6. Territory performance comparison --- calculates total
   transactions, total revenue, and average sale by state; compares
   category revenue; reviews selected quarterly results; and creates a
   sample budget allocation.
Main findings reported in the presentation
The presentation reports the following results for the combined Colorado
and Maryland territory:
- Combined revenue: approximately $17.86 million
- Combined transactions: 135,964
- Colorado: approximately $6.41 million across 46,498
  transactions, with an average sale of approximately $137.91
- Maryland: approximately $11.45 million across 89,466
  transactions, with an average sale of approximately $128.00
- Leading category: Technology & Accessories is the largest
  revenue category in both states; Textbooks rank second.
- Monthly revenue endpoints: Colorado increases from
  $77,950.98 to $208,271.75; Maryland increases from
  $190,064.90 to $332,129.99 between the first and last
  reported months.
- Fourth-quarter comparison: Q4 revenue rises from 2024 to 2025 in
  both states in the analysis shown.
These are territory-level findings, not totals for the entire sales
database.
Scope and limitations
- The reported performance analysis is filtered to Colorado and
  Maryland. The notebook/presentation does not provide a verified
  all-database revenue and transaction baseline.
- The monthly endpoint comparison should not be interpreted as proof
  that revenue increased in every month or as a compound annual growth
  rate.
- The Q4 comparison covers Q4 2024 versus Q4 2025; it does not, by
  itself, establish a seasonal pattern.
- The category-versus-revenue chart is descriptive. It does not
  demonstrate that transaction volume causes revenue to increase.
- The presentation flags an unusually high reported revenue for
  Store ID 736 (North Harford) for source-data validation. This is
  a review item, not a confirmed data error.
- The notebook contains Python/pandas analysis; it does not provide
  SQL queries. Code examples in the presentation are pandas
  aggregation examples, not SQL.
Recommendations
1. Protect product availability in Technology & Accessories and
   Textbooks, the leading revenue categories.
2. Investigate the factors behind Maryland's higher transaction volume
   and revenue.
3. Examine the drivers of Colorado's stronger Q4 year-over-year
   percentage increase.
4. Explore targeted growth opportunities in Apparel, Art Supplies,
   Books, and Stationery.
5. Validate unusual store-level results and review joins and source
   records before making operational decisions.
6. Add a true all-database baseline and examine the full monthly series
   before drawing conclusions about overall company performance or
   seasonality.
Reproducibility note
The results depend on the original CSV data files and the column names
used in the notebook. Keep the source files unchanged when reproducing
the analysis, or document any data updates and corresponding changes to
the results.
