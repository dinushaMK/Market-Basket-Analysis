# Market-Basket-Analysis
This project focuses on performing Market Basket Analysis (MBA) to uncover hidden purchasing patterns and relationships between products in transactional retail data. The analysis is conducted using association rule mining techniques, primarily the Apriori algorithm, to generate meaningful insights that can support data-driven business decisions.

Market Basket Analysis is a data mining technique that analyzes customer purchase data to find relationships between products. The main metrics used in this project are:

- **Support**: How frequently items appear together in transactions.  
- **Confidence**: How often the rule is true.  
- **Lift**: How much more likely items are purchased together than by chance.

The dataset contains transactional purchase records where each row represents a customer’s basket of items.

## Problem Statement
To determine the association between various products in the basket by analysing the customer purchase pattern of multiple items.

## Data
---

| Column Name       | Data Type | Description |
|------------------|-----------|-------------|
| `Member_number`   | int64     | Unique identifier for each customer/member. |
| `Date`            | str       | Date of the transaction in string format (e.g., YYYY-MM-DD). |
| `itemDescription` | str       | Name/description of the item purchased. |
| `year`            | int64     | Year of the transaction. |
| `month`           | int64     | Month of the transaction (1-12). |
| `day`             | int64     | Day of the month of the transaction (1-31). |
| `day_of_week`     | int64     | Day of the week represented numerically (e.g., 0=Monday, 6=Sunday). |

---
## Approach

1. **Importing Dependencies**  
   - Libraries imported: `pandas`, `matplotlib`, `seaborn`, `mlxtend`.

2. **Loading Data**  
   - CSV loaded into `groceriesdf`. Shape confirmed: `(38765, 7)`.

3. **Data Exploration and Visualization**  
   - Top items chart, monthly volume, day-of-week analysis, basket size, and yearly comparison plotted.  
   - Summary statistics generated with `describe()`.

4. **Data Processing**  
   - Converted `Date` to datetime format.  
   - Cleaned `itemDescription` (lowercased, stripped whitespace).  
   - Checked for nulls (zero nulls found).

5. **Data Cleaning**  
   - Removed 759 duplicate rows.  
   - Standardized item names.  
   - Verified `day_of_week` column against actual dates.

6. **Transforming Data to One Transaction per Row**  
   - Grouped by `Member_number` + `Date` → 14,963 baskets formed.  
   - Single-item baskets filtered out.  
   - Items collected as lists per basket.

7. **One-Hot Encoding of Purchases**  
   - Applied `TransactionEncoder`.  
   - Resulting `basket_matrix` shape: `(14963 × 167)`.  
   - Sparsity: 98.5%.

8. **Generating Association Rules**  
   - Applied Apriori algorithm with `min_support=0.001`, `max_len=3`.  
   - 750 frequent itemsets found; 240 raw rules generated with support, confidence, and lift metrics.

9. **Refining the Rules**  
   - Filtered to 37 strong rules sorted by lift.  
   - Top rules explained in plain English.  
   - Rules saved to CSV.

---
##  Key Insights & Recommendations

From the Market Basket Analysis, several strong shopping patterns emerged:

### 1. Strong Item Triangles
- **Yogurt, Whole Milk, and Sausage** form a highly linked trio.  
- Any 2 of these items almost guarantees the purchase of the 3rd (Lift = 2.18).  
- **Recommendation:** Place them in the same aisle section for easier access and cross-selling.

### 2. Classic Pairings
- **Bread + Beer** is a typical weekend shopping combo.  
- **Recommendation:** Offer Friday–Sunday promotions, e.g., "Buy brown bread, get 10% off canned beer."  
- **Store layout:** Place bread and beer in adjacent aisles.

### 3. Surprising Associations
- **Flour + Tropical Fruit** suggests baking enthusiasts exploring exotic recipes.  
- **Recommendation:** Place tropical fruits near the baking section to encourage additional purchases.

### 4. Strategic Roles for Top Items
- **Whole Milk:** Entry point for many purchases — use for promotions to attract shoppers.  
- **Sausage:** Often the “destination item” — locate at the back of the store.  
- **Yogurt:** Connector item — central placement encourages cross-selling.

### 5. Other Notable Insights
- **Specialty Chocolate + Citrus Fruit** (Lift = 1.65) — indicates gifting or baking habits. Test aisle proximity for increased sales.  
- **Promotions:** Bundle deals like "Buy Yogurt + Sausage, get Whole Milk discounted" can convert 1 in 4 customers (Confidence = 25.6%).

