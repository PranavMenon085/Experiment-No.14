Experiment No. 14

Name: Pranav Menon

PRN No.: 25070123085

Batch: ENTC - B1

Aim: To perform Data Binning and Data Formatting using Python.


THEORY

1) Introduction to Data Binning

Data binning (also called discretization or bucketing) is the process of transforming
continuous numerical values into discrete categorical groups called bins or intervals.
Instead of working with raw numbers that have many possible values, binning groups them
into a manageable number of labeled categories. This simplifies analysis, reduces the effect
of minor observation errors, makes distributions easier to visualize, and enables meaningful
segmentation of numerical data for reporting and machine learning.

Common use cases for data binning include:
  - Grouping ages into life stages (Child, Teenager, Adult, Senior).
  - Categorizing incomes as Low, Medium, or High.
  - Segmenting delivery times as Fast, Average, or Slow.
  - Classifying examination scores into grade bands.
  - Grouping geographical distances into Short, Medium, or Long.

2) pd.cut() — Equal-Width Binning

The primary function for binning in Pandas is pd.cut(). It assigns each value in a
numerical column to a bin whose boundaries are explicitly defined by the programmer.

Syntax:
    pd.cut(series, bins=[boundaries], labels=['label1', 'label2', ...])

Parameters:
  - bins: A list of n+1 boundary values defining n intervals. Each interval is of the
    form (left_edge, right_edge], meaning it is open on the left and closed on the right.
    The left boundary itself is excluded; all other values up to and including the right
    boundary are included. To include the leftmost value, set include_lowest=True.
  - labels: A list of exactly n strings to assign to the n intervals. Must match the
    number of bin intervals (len(bins) - 1).
  - right: Boolean, default True. If False, intervals are closed on the left instead of
    the right.
  - include_lowest: Boolean, default False. If True, the leftmost edge is included.

The result is a new Pandas Series of dtype category containing the label for each row.


3) Binning Product Prices — pd.cut() Example 1

    import pandas as pd
    import numpy as np

    data = {
        'Product': ['Laptop','Mobile','Tablet','Headphones','Smartwatch','Camera'],
        'Price': [55000, 20000, 30000, 2000, 8000, 45000],
        'Units Sold': [25, 60, 35, 80, 50, 15]
    }
    df = pd.DataFrame(data)

    bins1 = [0, 10000, 30000, 60000]
    labels1 = ['Low', 'Medium', 'High']
    df['Price_Category'] = pd.cut(df['Price'], bins=bins1, labels=labels1)
    print(df)

Explanation of assignments:
  - Laptop (₹55,000): falls in (30000, 60000] → 'High'
  - Mobile (₹20,000): falls in (10000, 30000] → 'Medium'
  - Tablet (₹30,000): falls in (10000, 30000] → 'Medium' (right-closed, so 30000 is
    included in Medium)
  - Headphones (₹2,000): falls in (0, 10000] → 'Low'
  - Smartwatch (₹8,000): falls in (0, 10000] → 'Low'
  - Camera (₹45,000): falls in (30000, 60000] → 'High'


4) Binning Units Sold — pd.cut() Example 2

    bins2 = [0, 30, 60, 100]
    labels2 = ['Low Sales', 'Medium Sales', 'High Sales']
    df['Sales_Category'] = pd.cut(df['Units Sold'], bins=bins2, labels=labels2)
    print(df)

Explanation:
  - Laptop (25 units): (0, 30] → 'Low Sales'
  - Mobile (60 units): (30, 60] → 'Medium Sales'
  - Tablet (35 units): (30, 60] → 'Medium Sales'
  - Headphones (80 units): (60, 100] → 'High Sales'
  - Smartwatch (50 units): (30, 60] → 'Medium Sales'
  - Camera (15 units): (0, 30] → 'Low Sales'

After binning both columns, df now has Price_Category and Sales_Category as additional
categorical columns alongside the original numeric columns.


5) Binning the Food Delivery Dataset — Three Separate pd.cut() Calls

Three separate binning operations were applied to the Food Delivery Orders dataset:

    data = {
        'Order_ID': ['01','02','03','04','05','06','07','08'],
        'Order_Value': [250, 450, 120, 600, 300, 150, 500, 220],
        'Delivery_Time': [30, 45, 25, 60, 35, 20, 50, 28],
        'Distance_Km': [5, 8, 3, 10, 6, 2, 9, 4]
    }
    df = pd.DataFrame(data)

  a) Order Value Binning:
         bins = [0, 200, 400, 700]
         labels = ['Low Order', 'Medium Order', 'High Order']
         df['Order_Category'] = pd.cut(df['Order_Value'], bins=bins, labels=labels)

  b) Delivery Time Binning:
         bins2 = [0, 30, 45, 70]
         labels2 = ['Fast Delivery', 'Average Delivery', 'Slow Delivery']
         df['Delivery_Speed'] = pd.cut(df['Delivery_Time'], bins=bins2, labels=labels2)

  c) Distance Binning:
         bins3 = [0, 3, 7, 10]
         labels3 = ['Short Distance', 'Medium Distance', 'Long Distance']
         df['Distance_Category'] = pd.cut(df['Distance_Km'], bins=bins3, labels=labels3)

After these three operations, each order has three additional categorical descriptors that
make grouping, filtering, and summarizing the data much more intuitive.


6) value_counts() on Binned Columns

After creating a binned column, value_counts() summarizes how many records fall into each
bin, giving an immediate overview of the distribution.

    print(df['Order_Category'].value_counts())
    df

This reveals, for example, how many orders are Low, Medium, and High value. This is the
direct equivalent of building a histogram from the binned data and is useful for checking
that bins are appropriately sized and that no single bin captures an overwhelming majority
of the data.


7) df.dtypes — Inspecting Data Types Before Formatting

Before applying formatting changes, df.dtypes is used to inspect the current data type of
every column. This identifies which columns need conversion and confirms the dtype of newly
created binned columns.

    print(df.dtypes)

For the product dataset before formatting:
    Product          object
    Price             int64
    Units Sold        int64
    Price_Category   category
    Sales_Category   category

The binned columns correctly appear as category dtype. The numeric columns are int64. This
information guides subsequent formatting decisions.


8) astype() — Data Type Conversion

The astype() method converts an entire column from its current dtype to a new specified
dtype. This is the primary tool for explicit type conversion in Pandas.

Syntax:
    df['Col'] = df['Col'].astype(new_dtype)

Example (converting integer Units Sold to float):
    df['unit_sold'] = df['Units Sold'].astype(float)
    print(df.dtypes)
    df

After this conversion, the new unit_sold column has dtype float64 instead of int64. This
may be required when mathematical operations that produce decimal results will be stored
back into the column, or when interfacing with systems that require float inputs.

For the food delivery dataset:
    df['Order_Value'] = df['Order_Value'].astype(float)
    print(df.dtypes)
    df

Converting Order_Value to float allows decimal monetary calculations (e.g., applying a
discount percentage) to be stored without precision loss.


9) str.upper() — Text Case Standardization

The .str accessor provides vectorized string operations on object dtype columns. The
.str.upper() method converts all characters in every element of the column to uppercase.

Example on the Product column:
    df['Product'] = df['Product'].str.upper()
    print(df)

Before: ['Laptop', 'Mobile', 'Tablet', 'Headphones', 'Smartwatch', 'Camera']
After:  ['LAPTOP', 'MOBILE', 'TABLET', 'HEADPHONES', 'SMARTWATCH', 'CAMERA']

This is used to ensure consistent formatting in string columns so that string comparisons,
filtering, and groupby operations are not affected by case differences. "Laptop" and
"LAPTOP" would be treated as different values in value_counts() or a filter condition,
but standardizing to uppercase eliminates this ambiguity.

The same method was applied to the Order_Category binned column after creating it:
    df['Order_Category'] = df['Order_Category'].str.upper()
    print(df)

Before: ['Low Order', 'Medium Order', 'High Order', ...]
After:  ['LOW ORDER', 'MEDIUM ORDER', 'HIGH ORDER', ...]


10) round() — Rounding Numerical Values

The round() method rounds every value in a numerical Series to a specified number of decimal
places.

Syntax:
    df['Col'] = df['Col'].round(n)       # modifies the column in-place via reassignment
    df['Col'].round(n)                   # returns a new Series without modifying df

Example:
    df['Price'] = df['Price'].round(2)
    print(df)

    df['Price'].round(2)
    print(df)

For the product dataset, the Price values (55000, 20000, etc.) are whole numbers, so
rounding to 2 decimal places has no visible effect on the values. However, the operation
establishes the correct formatting convention for when prices are derived from calculations
(e.g., after applying a discount: price * 0.85 = 46750.0000000001 could be rounded to
46750.00).

Rounding is essential in financial, scientific, and reporting contexts where excess decimal
precision is misleading or non-standard.


11) sort_values() — Sorting Rows

The sort_values() method sorts DataFrame rows based on the values in one or more columns.
It was applied in multiple ways in this experiment:

  a) Ascending sort (default), non-destructive:
         sorted_df = df.sort_values(by='Price')
         print(sorted_df)

     Returns a new DataFrame sorted from lowest to highest price. df is unchanged.

  b) Ascending sort, in-place:
         df.sort_values(by='Price', inplace=True)
         df

     Modifies df directly. No new variable is created.

  c) Descending sort, non-destructive:
         sorted_df = df.sort_values(by='Price', ascending=False)
         print(sorted_df)

     Returns a new DataFrame sorted from highest to lowest price.

  d) Descending sort, in-place:
         df.sort_values(by='Price', ascending=False, inplace=True)
         df

     Modifies df directly in descending price order.

  e) Sorting by Delivery Time:
         sorted_df = df.sort_values(by='Delivery_Time')
         print(sorted_df)

         df.sort_values(by='Delivery_Time', inplace=True)
         df

     Applied to the food delivery dataset to order records from shortest to longest delivery.

The key parameters of sort_values() are:
  - by: Column name (string) or list of column names to sort by.
  - ascending: Boolean, default True. Set to False for descending order.
  - inplace: Boolean, default False. Set to True to modify the original DataFrame.
  - na_position: 'last' (default) or 'first' — controls where NaN values are placed.


12) unique() — Viewing Bin Labels After Binning

After creating a binned column, unique() can be used to verify which labels were assigned.

    print(df['Price_Category'].unique())

Output:
    ['Low', 'Medium', 'High']
    Categories (3, object): ['Low' < 'Medium' < 'High']

The output shows all three labels are present and confirms that pd.cut() correctly created
an ordered categorical column where the natural ordering Low < Medium < High is preserved.


13) Relationship Between Binning and Formatting

Binning and formatting are complementary preprocessing steps that are typically applied
together. Binning converts raw numerical values into categorical labels (using pd.cut()),
while formatting ensures those labels and all other values are in the correct dtype (via
astype()), properly cased (via str.upper()), appropriately rounded (via round()), and
correctly ordered (via sort_values()). Together, these steps transform a raw numerical
dataset into a clean, consistent, analysis-ready structure.


CONCLUSION

Data Binning and Data Formatting operations using Python and the Pandas library were
successfully performed. 
