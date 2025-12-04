# Quarterly Earnings Report

**Email:** 23f1001296@ds.study.iitm.ac.in

---

## Revenue Overview

- Q1 Revenue: $5M <span class="fragment">📈 +10%</span>
- Q2 Revenue: $6M <span class="fragment">📈 +20%</span>
- Q3 Revenue: $7M <span class="fragment">📈 +15%</span>
- Q4 Revenue: $8M <span class="fragment">📈 +12%</span>

Note: Emphasize the steady growth each quarter.

---

## Sample Code: Revenue Growth Calculation

```python
# Calculate quarterly growth
revenues = [5, 6, 7, 8]
growth = [(revenues[i] - revenues[i-1])/revenues[i-1]*100 for i in range(1, len(revenues))]
print(growth)
