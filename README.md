# 📊Churn-Analysis-and-Customer-Intelligence

In a hyper-competitive OTT market dominated by platforms like Netflix, JioHotstar, and Prime Video, subscriber retention is critical to sustainable growth. 
This project analyzes a multi-dimensional dataset—spanning customer demographics, subscription tiers, and support escalations—to pinpoint high-risk subscribers and design targeted retention interventions.

# 🛠️Core Tech Stack
- SQL & Python Integration (numpy, pandas, sqlite3, matplotlib, seaborn)
- Performance Engineering (data cleaning, feature engineering, analytics)
- Behavioral Visualization
- Insights and Action Items

# 🧩Project Milestones
- Relational Data Extraction: Connecting Python to SQL databases to pull multi-table datasets.
- Advanced Feature Engineering: Data imports, calculating tenure, churn rates, retention rate, ARPU(average revenue per user), and customer aging.
- Executive Reporting & Business Storytelling: Translating complex technical findings into clear, actionable recommendations that drive revenue growth and customer retention.

# 🎯Project Roadmap and Details

- Database Tables
- Step 1: Data Extraction
- Step 2: Data Cleaning: NumPy + Pandas
- Step 3: Feature Engineering: NumPy + Pandas
- Step 4: Data Analysis: NumPy + Pandas
- Step 5: Data Visualisation: Matplotlib + Seaborn
- Step 6: Key Insights
### Database Tables<br><br>
<img width="735" height="349" alt="image" src="https://github.com/user-attachments/assets/e915ab7a-09cf-451d-acd8-0dfe046786bd" />

### Step 1: Data extraction(in Jupyter Notebook): <br><br>
<img width="530" height="400" alt="image" src="https://github.com/user-attachments/assets/38643e1a-df76-484c-b236-95779349a789" />

### Step 2: Data Cleaning: NumPy + Pandas
- changed data types, renamed columns, handled missing values
- [Python Script](https://github.com/sakshigupta345/Churn-Analysis-and-Customer-Intelligence/blob/52f76cf583a87a092876bf11740e1eb1ab660036/Churn_analysis.ipynb)

### Step 3: Feature Engineering: NumPy + Pandas
- created calculated columns, data transformation
- encoding to calculate correlation between different parameters
- [Python Script](https://github.com/sakshigupta345/Churn-Analysis-and-Customer-Intelligence/blob/52f76cf583a87a092876bf11740e1eb1ab660036/Churn_analysis.ipynb)


### Step 4. Data Analysis: NumPy + Pandas
- calculated churn/retention rate, ARPU(average revenue per user) etc (shown below)
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/dcb7a089-286e-401c-8f13-eb8432fd9d9a" />

### Step 5. Data Visualisation: Matplotlib + Seaborn

- Time Series KPI<br> <img width="1257" height="719" alt="image" src="https://github.com/user-attachments/assets/55c2666d-e6e6-43da-9afd-5a3874e12072" />
- Churn by Plan type, state and gender<br> <img width="929" height="816" alt="image" src="https://github.com/user-attachments/assets/3795c711-a6ce-425e-9e99-3ab326a0db66" /> <img width="1358" height="822" alt="image" src="https://github.com/user-attachments/assets/e3f9ca36-bad5-4b43-9ca0-b0707caf802b" /> <img width="743" height="805" alt="image" src="https://github.com/user-attachments/assets/382409ae-c998-4da3-bd86-7029805884a6" />
- Seaborn Heatmap to show CORRELATION {.corr()} <br> <img width="939" height="772" alt="image" src="https://github.com/user-attachments/assets/a384d27e-682a-464d-9052-efac6b00eb29" />
- Seaborn Catplot for multi-dimensional comparison <br> <img width="1443" height="722" alt="image" src="https://github.com/user-attachments/assets/6039236e-a3ca-4caa-a0b4-8b278a289182" />

### Step 6. 📈 Key Insights 
- Churn Rate: 28.6%
- Retention Rate: 71.4%
- Most Churn from the 'BASIC' subscription plan - not a major revenue impact
- Most Churn happens in September, and the most affected state is Karnataka
- Average Revenue per User(ARPU): Rs 18.80
- Revenue at Risk: Rs 73.94 
- Escalation Rate: 19.05%
- Correlation between escalation and churn: 0.77(high)
- Monthly Churn: 55.6%
- Annual Churn: 8.3%

# 💡Business Recommendations & Action Items

1. Overhaul Support Escalation Workflows to Cut Churn: With a 0.77 correlation between escalations and churn and a 19.05% escalation rate, **unresolved support issues are the strongest predictor of attrition**.

2. Deploy Localized Retention Strategies in Karnataka: With Karnataka recording the highest regional subscriber attrition, investigate state-specific drivers (such as regional content gaps, local competitor pricing, network streaming quality or user issues).

3. Although Basic plan users drive the highest churn volume (28.6% overall churn), their individual revenue impact is minimal at Rs 52 as opposed to Rs 200+ for premium.

4. Implement a Churn risk- & LTV-Prioritized Outreach Workflow: Segment High- and Medium-risk subscribers and rank them by Customer Lifetime Value (LTV) to build a tiered intervention queue. Reach out to them 

5. Migrate Monthly Subscribers to Annual Plans: There is a steep 55.6% vs. 8.3% churn disparity between monthly and annual contracts. Introduce discounted annual lock-in tiers (e.g., 2 months free or bundled partner perks) triggered immediately after a subscriber's first successful monthly renewal.




🧮**Action Items**

1. Implement priority ticket routing, tighter resolution windows, and automated post-resolution check-ins to resolve friction before subscribers cancel.

2. Roll out targeted Kannada/Tulu content promotions and localized renewal offers to stabilize retention in the region.

3. Focus high-touch retention outreach and personalized loyalty perks on higher-tier subscribers to safeguard core recurring revenue.

4. Conduct Competitive Benchmarking & Exit-Survey Analysis as one of our customers has switched to a competitor.







