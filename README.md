# Instagram Metrics Analysis

## Project Overview

This project analyses Instagram post performance using Python and the
Pandas, NumPy, Matplotlib, and Seaborn libraries. The notebook explores
post-level metrics, cleans the dataset, creates engagement-related
metrics, and compares performance by content type, topic, and month.

The notebook is designed to be run in **Google Colab** or a Jupyter
Notebook environment.

## Objectives

-   Load and inspect Instagram post metrics.
-   Identify missing values and duplicate records.
-   Clean the dataset by removing duplicates and filling missing numeric
    values.
-   Convert post dates into a datetime format.
-   Calculate total engagement and engagement rate.
-   Analyse performance by content type and topic.
-   Identify the five posts with the highest reach.
-   Review monthly average reach, views, and engagement.

## Dataset

The notebook reads a CSV file named:

`instagram_metrics_1000_rows.csv`

The CSV file is expected at:

`/content/instagram_metrics_1000_rows.csv`

The notebook output shows an original dataset containing **1,000 rows
and 16 columns**.

### Dataset columns

  Column              Description
  ------------------- ------------------------------------------
  `Post_ID`           Unique identifier for a post
  `Post_Date`         Date on which the post was published
  `Content_Type`      Type or format of the content
  `Topic`             Topic/category of the post
  `Posting_Time`      Time at which the post was published
  `Reach`             Number of accounts reached
  `Impressions`       Number of times the post was displayed
  `Views`             Number of views
  `Likes`             Number of likes
  `Comments`          Number of comments
  `Shares`            Number of shares
  `Saves`             Number of saves
  `Follows_Gained`    Follows gained from the post
  `Hashtag_Count`     Number of hashtags used
  `Brand_Enquiries`   Brand enquiries associated with the post
  `Revenue_INR`       Revenue recorded in Indian rupees

> **Dataset note:** The CSV is referenced by the notebook but is not
> included in the notebook file. Add the CSV to your Colab session or
> update the file path before running the analysis.

## Technologies and Libraries

-   **Python** -- main programming language
-   **Pandas** -- loading, cleaning, and analysing tabular data
-   **NumPy** -- numerical operations
-   **Matplotlib** -- plotting library imported in the notebook
-   **Seaborn** -- statistical visualisation library imported in the
    notebook

## Installation

Install the libraries in a notebook cell:

``` python
!pip install pandas numpy matplotlib seaborn
```

Import them:

``` python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

## How to Run

1.  Download or open `insta_program.ipynb`.
2.  Open [Google Colab](https://colab.research.google.com/) or Jupyter
    Notebook.
3.  Upload the notebook.
4.  Upload `instagram_metrics_1000_rows.csv` to the Colab session, or
    change the CSV path in the loading cell.
5.  Run the notebook cells from top to bottom.
6.  Review the displayed tables and analysis results.

## Project Workflow

### 1. Load the dataset

The notebook loads the CSV file into a Pandas DataFrame:

``` python
df = pd.read_csv("/content/instagram_metrics_1000_rows.csv")
```

### 2. Explore the data

The notebook uses methods such as:

-   `head()` and `tail()` to view records.
-   `info()` to inspect columns and data types.
-   `describe()` to view summary statistics.
-   `shape` to check the number of rows and columns.
-   `isnull().sum()` to count missing values.
-   `duplicated().sum()` to identify duplicate records.
-   `unique()`, `nunique()`, and `value_counts()` to inspect content
    types.

### 3. Clean the data

-   Duplicate rows are removed using `drop_duplicates()`.
-   Missing values in numeric columns are filled with the median of
    their respective columns.
-   `Post_Date` is converted to datetime format using `pd.to_datetime()`
    with invalid values converted to `NaT`.

In the recorded notebook output, removing duplicates reduced the dataset
from **1,000 rows to 975 rows**. The date-conversion output reported **8
invalid/missing dates**.

### 4. Calculate engagement metrics

**Total Engagement**

Total engagement is calculated by adding likes, comments, shares, and
saves:

``` python
df["Total_Engagement"] = (
    df["Likes"] +
    df["Comments"] +
    df["Shares"] +
    df["Saves"]
)
```

**Engagement Rate**

The notebook calculates engagement rate as a percentage of reach:

``` python
df["Engagement_Rate"] = (
    df["Total_Engagement"] /
    df["Reach"] * 100
)
```

Formula:

`Engagement Rate = (Total Engagement / Reach) × 100`

### 5. Analyse content performance

The notebook groups the data to calculate average performance metrics:

-   **Content type analysis:** average reach, views, likes, total
    engagement, and engagement rate for each content type.
-   **Topic analysis:** average reach, likes, shares, saves, and
    engagement rate for each topic.
-   **Top posts:** selects the five posts with the highest reach.
-   **Monthly analysis:** calculates monthly average reach, views, and
    total engagement.

## Important Note / Correction

The content-type analysis cell currently uses the column name
`"Content_ Type"` (with an extra space). The dataset column shown in the
notebook is `"Content_Type"`.

Use this corrected code so the analysis can run:

``` python
content_analysis = df.groupby(
    "Content_Type"
)[[
    "Reach",
    "Views",
    "Likes",
    "Total_Engagement",
    "Engagement_Rate"
]].mean()

content_analysis
```

## Current Scope and Limitations

-   The notebook performs data inspection, cleaning, metric calculation,
    and grouped analysis.
-   Matplotlib and Seaborn are imported, but the notebook cells
    currently do not create visual charts.
-   The notebook does not train a machine-learning model or make
    predictions.
-   The CSV dataset must be supplied separately.
-   Invalid dates are converted to `NaT`; the notebook does not
    currently remove or repair those date records.
-   The engagement-rate calculation assumes `Reach` is a suitable
    non-zero denominator.

## Expected Outputs

After the notebook runs successfully, it displays:

1.  Dataset previews and structure.
2.  Missing-value and duplicate checks.
3.  Content-type frequency information.
4.  Cleaned data.
5.  Total engagement and engagement rate for posts.
6.  Average performance by content type.
7.  Average performance by topic.
8.  The five posts with the highest reach.
9.  Monthly average reach, views, and total engagement.

## Future Improvements

-   Add charts comparing reach and engagement across content types.
-   Visualise monthly performance trends.
-   Compare posting times and their relationship with engagement.
-   Explore relationships between hashtags, reach, and engagement.
-   Add a dashboard for easier reporting.

## Author

Add your name, department, college, and project details here.

## License

No license is specified in the notebook. Add a license if you intend to
publish or distribute the project.
