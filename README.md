# Amazon Product Data – Exploratory Data Analysis (EDA)

## Project Overview

This project performs Exploratory Data Analysis (EDA) on an Amazon product dataset using Python. The notebook explores product categories, prices, discounts, ratings, and review counts through statistical summaries and visualizations.

The goal is to understand the distribution of products, compare pricing across categories, and identify patterns in customer ratings and discounts.

## Dataset

The notebook loads the dataset from `amazon.csv` and works with **932 rows and 16 original columns**.

| Column | Description |
|---|---|
| `product_id` | Product identifier |
| `product_name` | Product name/title |
| `category` | Product category hierarchy |
| `discounted_price` | Listed discounted price (₹) |
| `actual_price` | Listed original price (₹) |
| `discount_percentage` | Discount percentage |
| `rating` | Product rating |
| `rating_count` | Number of ratings/reviews recorded |
| `about_product` | Product description |
| `user_id` | Reviewer/user identifier(s) |
| `user_name` | Reviewer/user name(s) |
| `review_id` | Review identifier(s) |
| `review_title` | Review title(s) |
| `review_content` | Review text |
| `img_link` | Product image URL |
| `product_link` | Amazon product URL |

## Tools & Libraries

- Python
- Pandas – data loading, cleaning and analysis
- NumPy – numerical operations
- Matplotlib – charts and plots
- Seaborn – statistical visualizations
- SciPy – statistical functions (imported in the notebook)

## Project Workflow

1. Import the required Python libraries.
2. Load `amazon.csv` into a Pandas DataFrame.
3. Inspect the dataset using `head()`, `tail()`, `info()`, `describe()` and data types.
4. Explore unique product names and the most frequently occurring products.
5. Convert price, discount and rating-count fields into numeric values for analysis.
6. Check missing values and duplicate rows.
7. Calculate descriptive statistics and compare products and categories.
8. Create visualizations to explore product categories, prices, discounts and ratings.

## Analysis Performed

- Dataset overview, shape, columns and data types
- Unique product names and frequently listed products
- Missing-value and duplicate checks
- Descriptive statistics for prices, discounts and ratings
- Highest-discounted products
- Products with a 5-star rating and their rating counts
- Average actual and discounted prices by category
- Product-category counts
- Category-level discounted-price totals and actual-price totals
- Category-level rating-count totals
- Relationship between discounted price and product rating
- Correlation analysis of numeric fields
- Distribution of discounted prices, ratings and discount percentages

## Visualizations

The notebook includes the following charts:

- Bar chart: top product categories
- Scatter plot: discounted price vs. product rating
- Violin plot: rating-wise price distribution / price distribution
- Correlation heatmap
- Box plot: discounted-price distribution
- Histogram with KDE: product-rating distribution
- Bar charts: top categories by discounted-price total, actual-price total and rating count
- Count plot: top categories by number of products
- Box plot: discount-percentage distribution

## Selected Dataset Statistics

The notebook reports the following values from its initial analysis:

| Metric | Result |
|---|---:|
| Number of records | 932 |
| Number of original columns | 16 |
| Average product rating | 4.12 / 5 |
| Median rating count | 8,808.5 |
| Average discounted price (numeric conversion) | ₹3,599.55 |
| Average actual price (numeric conversion) | ₹6,206.44 |
| Average discount percentage (numeric conversion) | 51.16% |
| Duplicate rows detected | 0 |
| Missing values in original data | 2 (`rating_count`) |

The five most frequent categories in the notebook are led by USB cables (219 records), smartwatches (75), smartphones (68), smart televisions (62), and in-ear headphones (50).

*Note:* These are descriptive results from this dataset, not Amazon-wide sales figures. The dataset does not contain transaction quantities or order-level sales, so category price totals should not be interpreted as actual revenue.

## How to Run the Project

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

### 3. Add the dataset

Place `amazon.csv` in the project directory. The notebook currently uses the path `/content/amazon.csv` (commonly used in Google Colab). If running locally, update the `read_csv()` path to the location of your CSV file.

### 4. Run the notebook

```bash
jupyter notebook "Amazon EDA1.ipynb"
```

Run the cells from top to bottom.

## Repository Structure

```text
.
├── Amazon EDA1.ipynb   # Exploratory data analysis notebook
├── amazon.csv          # Input dataset (add separately)
└── README.md           # Project documentation
```

## Notes / Improvements

- The notebook creates a derived file named `amazon_cleaned.csv` in one cell.
- Some later notebook cells re-read the raw CSV and perform separate conversions. For a reproducible final analysis, use one consistent cleaned DataFrame throughout the notebook.
- The original `discounted_price`, `actual_price`, and `discount_percentage` fields contain currency symbols, commas or percent signs. Remove these before converting them to numeric values.
- `rating_count` has two missing values in the original dataset; decide whether to retain them as missing or handle them before analyses that require counts.
- Some notebook cells attempt numeric conversion on columns that have already been converted or use a different DataFrame variable. Review these cells if you extend or rerun the analysis.

## Author

**Your Name**

---

If you found this project useful, feel free to ⭐ the repository.
# amazon-colab-data
