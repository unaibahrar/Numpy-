# NumPy Examples 🔢
## Website Visitor Data Analysis using NumPy & Matplotlib

---

## Overview

```
Project     : NumPy Practical Examples
Dataset     : Website Visitor Data (30 days)
Libraries   : NumPy, Matplotlib
Goal        : Demonstrate core NumPy operations through real-world data analysis
```

---

## Table of Contents

- [1. Array Creation & Inspection](#1-array-creation--inspection)
- [2. Statistical Operations](#2-statistical-operations)
- [3. Data Visualization](#3-data-visualization)
- [4. Conditional Selection & Filtering](#4-conditional-selection--filtering)
- [5. Reshaping & Weekly Aggregation](#5-reshaping--weekly-aggregation)

---

## 1. Array Creation & Inspection

30 days of website visitor data stored as a NumPy array.

```python
import numpy as np

visitors = np.array([250, 300, 285, 270, 310, 330, 290, 340, 360, 325,
                     300, 310, 275, 295, 260, 280, 300, 310, 325, 335,
                     340, 360, 350, 320, 310, 305, 290, 315, 330, 340])
```

```
Array Properties:
  ├── Shape  : (30,)
  ├── dtype  : int64
  └── Size   : 30 elements
```

---

## 2. Statistical Operations

```python
total_visitors = np.sum(visitors)      # Total over 30 days
avg_visitors   = np.mean(visitors)     # Average per day
max_visitors   = np.max(visitors)      # Peak day
min_visitors   = np.min(visitors)      # Lowest day
daily_diff     = np.diff(visitors)     # Day-over-day change
```

```
Results:
  ├── Total Visitors     : 9,285
  ├── Average / Day      : 310
  ├── Max in a Day       : 360
  ├── Min in a Day       : 260
  └── Day-over-Day Diff  : array of 29 values
```

---

## 3. Data Visualization

### 3.1 Individual Plots

```python
# Daily Visitor Trend (Line Plot)
plt.plot(visitors, marker='o', linestyle='-', color='r')

# Day-over-Day Change (Bar Chart)
plt.bar(range(1, len(daily_diff) + 1), daily_diff, color='orange')

# Visitor Distribution (Histogram)
plt.hist(visitors, bins=8, color='purple')
```

### 3.2 Combined Dashboard (1 × 3 Subplots)

```python
figure, axis = plt.subplots(1, 3, figsize=(15, 5))

# axis[0] → Daily Visitor Trend      (blue line)
# axis[1] → Day-over-Day Change      (orange bars)
# axis[2] → Visitor Distribution     (purple histogram)
```

```
Charts:
  ├── [0] Daily Visitor Trend       → Line plot over 30 days
  ├── [1] Day-over-Day Change       → Bar chart of np.diff()
  └── [2] Distribution of Visitors  → Histogram with 5–8 bins
```

---

## 4. Conditional Selection & Filtering

```python
# Visitors above average
visitors[visitors > avg_visitors]

# Visitors below average
visitors[visitors < avg_visitors]

# Visitors in a specific range
visitors[(visitors > 325) & (visitors <= 350)]

# Using np.logical_and
visitors_mask = np.logical_and(visitors > 325, visitors <= 350)
visitors[visitors_mask]

# Days with 30+ spike vs previous day (np.where)
homework_idx     = np.where(daily_diff > 30)[0]
homework_visitors = visitors[homework_idx + 1]
```

```
Filtering Techniques Covered:
  ├── Boolean indexing          → visitors[visitors > avg]
  ├── Compound conditions       → (cond_1) & (cond_2)
  ├── np.logical_and()          → mask-based filtering
  └── np.where()                → index-based conditional lookup
```

---

## 5. Reshaping & Weekly Aggregation

```python
# Reshape 28 days → 4 weeks × 7 days
visitors_reshaped = visitors[:28].reshape(4, 7)

# Weekly totals and averages (axis=1 → row-wise)
weekly_totals = np.sum(visitors_reshaped, axis=1)
weekly_avgs   = np.mean(visitors_reshaped, axis=1)
```

```
Weekly Summary:
  ├── Shape after reshape  : (4, 7)
  ├── weekly_totals        : sum across each row (axis=1)
  ├── weekly_avgs          : mean across each row (axis=1)
  └── Visualization        : Teal bar chart — Weekly Visitor Totals
```

---

## NumPy Concepts Covered

| Concept | Function Used |
| :--- | :--- |
| **Array Creation** | `np.array()` |
| **Aggregation** | `np.sum()`, `np.mean()`, `np.max()`, `np.min()` |
| **Difference** | `np.diff()` |
| **Boolean Filtering** | `array[condition]`, `&` operator |
| **Logical Operations** | `np.logical_and()` |
| **Index Search** | `np.where()` |
| **Reshaping** | `array.reshape()` |
| **Axis Operations** | `axis=1` in sum/mean |

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

<p align="center">
  <i>"From raw arrays to real insights — one NumPy operation at a time 🔢✨"</i>
</p>
