# Project 2: Exploratory Data Analysis (EDA)

## Goal
Analyze the cleaned e-commerce transaction dataset to understand patterns, trends, and distributions using descriptive statistics and data visualizations.

## Key Requirements & Analytical Implementations

### 1. Calculate Basic Statistics
- **Metrics Calculated:** Count, Mean, Median.
- **Columns Analyzed:** `Quantity`, `UnitPrice`, `ItemsInCart`, `TotalPrice`.
- **Implementation:** Leveraged Pandas programmatic aggregations (`.count()`, `.mean()`, `.median()`) to capture central tendencies and measure typical purchasing patterns.

### 2. Identify Trends and Outliers
- **Outlier Detection:** Used Seaborn boxplots (`sns.boxplot`) across `TotalPrice` and `Quantity` to visually pinpoint data points lying far beyond the statistical whiskers, identifying large wholesale orders.
- **Trend Identification:** Aggregated timeline activities into monthly tracking arrays (`%Y-%m`) and mapped data-path trajectories via Seaborn line graphs (`sns.lineplot`) to identify revenue shifts over time.

### 3. Summarize Key Observations
- **Descriptive Analytical Insights:**
  - Tracked typical transaction ticket sizes.
  - Dynamically extracted and highlighted the highest-grossing product asset categories by revenue.
  - Identified operational distribution splits across fulfillment stages.

## Key Skills Applied
- Exploratory Data Analysis (EDA)
- Descriptive Business Statistics
- Data Visualization (Matplotlib & Seaborn)
- Analytical Interpretation & Insights Communication