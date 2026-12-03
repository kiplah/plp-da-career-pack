# Interview Preparation: Technical & Behavioral

**Candidate**: Victor Kiplangat  
**Role**: Junior Data Analyst  
**Date**: 2026-12-03

---

## Technical Questions

### 1. Explain a LEFT JOIN
A `LEFT JOIN` returns all rows from the left table, and the matched rows from the right table. If there is no match, the result is `NULL` on the right side. This is crucial for retaining all primary records (e.g., all customers) while pulling in optional related data (e.g., their orders), even if they haven't placed one.

### 2. How do you handle missing data?
My approach follows these steps:
1. **Audit**: Assess the extent of missingness (`isnull().sum()`).
2. **Contextualize**: Is the data missing at random? Is it informative (e.g., no order history means a new customer)?
3. **Decide**: 
   - **Impute**: For categorical data, use a mode or "UNKNOWN" placeholder. For numerical data, consider mean/median if distribution is normal, or KNN imputation if complex.
   - **Drop**: Only if the missingness is non-informative and minimal (e.g., <5%), or if the field is critical for analysis and cannot be imputed.
   - **Flag**: Create a binary indicator column if the missingness itself provides signal.

### 3. Mean vs. Median: When to use which?
- **Mean**: Use for normally distributed data without extreme outliers. It is sensitive to outliers and skewed data.
- **Median**: Use for skewed data or when the dataset contains extreme outliers (e.g., income, house prices). It provides a more robust measure of central tendency because it's unaffected by the tail values.

### 4. What does a p-value mean?
A p-value measures the probability of obtaining test results at least as extreme as the observed results, assuming the null hypothesis (H₀) is true.
- **p < α (usually 0.05)**: Reject H₀; the result is statistically significant.
- **p ≥ α**: Fail to reject H₀; the result is not statistically significant and could be due to random chance.

### 5. How would you investigate a sudden drop in sales?
I would follow a structured investigation:
1. **Verify**: Check data pipeline health (did the pipeline fail or load bad data?).
2. **Segment**: Break down the drop by channel, region, product category, and customer segment (new vs returning) to isolate *where* it is happening.
3. **Compare**: Compare the timeframe to previous periods (YoY/MoM) to check for seasonality.
4. **External/Internal Factors**: Check for recent pricing changes, site outages, marketing campaign ends, or external market events.
5. **Synthesize**: Formulate a hypothesis based on findings and validate with further SQL/Python analysis.

---

## Behavioral Questions (STAR Method)

### Story 1: Handling Data Quality Issues
- **Situation**: During my capstone project, I discovered 20 negative prices and 25 extreme price outliers in the raw dataset.
- **Task**: I needed to fix the data for the analysis to be valid without dropping valuable order records.
- **Action**: I wrote a reusable cleaning function in Python that used `.abs()` to convert negative prices to positive and capped outliers at the 99th percentile, logging every change to a JSON file.
- **Result**: I successfully preserved 99% of the dataset, ensuring reliable analysis while transparently documenting the data-cleaning decisions for reproducibility.

### Story 2: Explaining Analysis to Non-Technical Stakeholders
- **Situation**: My manager asked why sales dropped in a specific region, but my analysis showed the drop was primarily driven by the end of a seasonal campaign, not regional performance.
- **Task**: I needed to explain that we weren't losing regional share, just normalizing after a spike, without using technical terms like "statistically significant" or "multi-collinearity."
- **Action**: I built a simple chart showing the seasonal trend comparing the campaign peak to historical norms and framed the findings as "we were in a planned seasonal high, and we've just returned to expected baseline volume."
- **Result**: The stakeholder quickly understood the situation and reallocated focus to upcoming marketing initiatives rather than pursuing a phantom issue in regional performance.