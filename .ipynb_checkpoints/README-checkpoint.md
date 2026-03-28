# MSCS 634 Lab 6: Association Rule Mining with Apriori and FP-Growth

**Name:** Suresh Ghimire  
**Course:** MSCS 634 – Advanced Big Data and Data Mining  
**Professor:** Satish Penmatsa  
**Lab 6:** Association Rule Mining with Apriori and FP-Growth  

## Purpose of the Lab
This lab explores association rule mining techniques using the Apriori and FP-Growth algorithms on the Online Retail Dataset from the UCI Machine Learning Repository. The goal was to identify frequent itemsets, generate meaningful association rules, compare the efficiency of both algorithms, and visualize the patterns using Seaborn.

## Tools and Libraries Used
- Python
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- seaborn
- mlxtend

## Lab Summary
The Online Retail Dataset was loaded, cleaned, and transformed into a binary transaction matrix. Cancelled transactions, null values, and negative quantities were removed before mining.

Apriori and FP-Growth were both run with `min_support = 0.02`. Association rules were generated using `min_confidence = 0.3` and evaluated using support, confidence, and lift metrics.

Both algorithms produced identical frequent itemsets and association rules. The key difference was runtime — Apriori took approximately 47 seconds while FP-Growth completed in under 1 second on the same dataset.

## Key Insights
- The Online Retail Dataset required significant cleaning before it could be used for mining.
- The binary transaction matrix had thousands of unique items, which increased Apriori's runtime considerably.
- FP-Growth is significantly faster because it builds a compact FP-tree and avoids generating candidate itemsets.
- Both algorithms produced the same frequent itemsets and rules, confirming correctness.
- High-lift rules revealed items that are strongly associated, such as matching sets of decorative or seasonal products.
- Support, confidence, and lift together provide a more complete picture of rule quality than any single metric alone.

## Evaluation Highlights

### Algorithm Comparison
| Algorithm | Frequent Itemsets | Association Rules | Runtime (s) |
|---|---:|---:|---:|
| Apriori | 231 | 71 | 46.8172 |
| FP-Growth | 231 | 71 | 7.6194 |


## Strengths and Weaknesses Observed

### Apriori
**Strengths**
- Simple and easy to understand.
- Well-documented with broad library support.

**Weaknesses**
- Slow on large datasets due to multiple database scans and candidate generation.
- Not practical when the item space is very large.

### FP-Growth
**Strengths**
- Much faster — builds a single FP-tree and mines it without generating candidates.
- Scales well to large transactional datasets.

**Weaknesses**
- The FP-tree structure is harder to interpret than Apriori's step-by-step process.
- Higher memory usage when the dataset is sparse.

## Challenges Faced / Decisions Made
- The dataset contained many unique item descriptions, requiring careful cleaning to avoid noisy or misleading rules.
- The support threshold was set at 0.02 to balance rule quantity and relevance — too low produced too many rules, too high produced too few.
- Confidence threshold of 0.3 was chosen to filter weak rules while keeping meaningful ones.
- All plots were saved to the `/screenshots` folder for easy reference and submission.

## Screenshots

### Step 1: Data Preparation

#### Top 20 Most Frequently Purchased Items
![Top 20 Items](screenshots/step1_top20_most_frequent_items.png)

#### Item Co-occurrence Heatmap (Top 15 Items)
![Co-occurrence Heatmap](screenshots/step1_item_cooccurrence_heatmap.png)

### Step 2: Frequent Itemset Mining — Apriori

#### Top 20 Frequent Itemsets by Support
![Apriori Top 20 Itemsets](screenshots/step2_apriori_top20_frequent_itemsets.png)

### Step 3: Frequent Itemset Mining — FP-Growth

#### Top 20 Frequent Itemsets by Support
![FP-Growth Top 20 Itemsets](screenshots/step3_fpgrowth_top20_frequent_itemsets.png)

#### Runtime Comparison: Apriori vs FP-Growth
![Runtime Comparison](screenshots/step3_runtime_comparison_apriori_vs_fpgrowth.png)

### Step 4: Generating and Analyzing Association Rules

#### Confidence vs Lift Scatter Plot
![Confidence vs Lift](screenshots/step4_apriori_confidence_vs_lift.png)

#### Top 15 Rules — Support, Confidence & Lift Heatmap
![Top 15 Rules Heatmap](screenshots/step4_top15_rules_heatmap.png)

### Step 5: Comparative Analysis

#### Itemset and Rule Count Comparison
![Itemset & Rule Count](screenshots/step5_itemset_rule_count_comparison.png)

#### Support Distribution: Apriori vs FP-Growth
![Support Distribution](screenshots/step5_support_distribution_comparison.png)

## Conclusion
This lab demonstrated that Apriori and FP-Growth produce identical association rules but differ greatly in performance. FP-Growth was far more efficient on the Online Retail Dataset due to its tree-based mining approach. The lab reinforced the importance of selecting appropriate support and confidence thresholds and showed how visualizations like scatter plots and heatmaps help interpret the quality and strength of mined rules.