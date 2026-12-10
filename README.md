# 🚴 Bike Sales Dashboard (Excel)

**Who buys bikes?** An Excel analysis of bike sales and customer purchasing patterns using PivotTables, charts and slicers.

![Bike Sales Dashboard](images/dashboard.png)

## 🎯 Question
Which customers are most likely to buy a bike, and what do they have in common?

## 🛠️ Tools
Excel • PivotTables • Charts • Slicers • IF formulas

## 📂 Files
| File | Description |
|---|---|
| [`data/bike-sales-dashboard.xlsx`](data/bike-sales-dashboard.xlsx) | The full workbook: cleaned data, pivot tables and the dashboard |
| [`images/dashboard.png`](images/dashboard.png) | The finished dashboard |

## ▶️ How to use it
1. Download `data/bike-sales-dashboard.xlsx` and open it in Excel.
2. Go to the **Dashboard** sheet.
3. Click the slicers (Marital Status, Region, Education) to filter every chart at once.
4. Click the clear-filter icon on a slicer to reset it.

## 📂 Data
A customer dataset with each customer's marital status, gender, income, children, education, occupation, home ownership, cars owned, commute distance, region, age, and whether they purchased a bike.

**Source:** Alex the Analyst's Excel tutorial on GitHub (a publicly available dataset). I followed the tutorial's steps for cleaning and building the dashboard. The findings, takeaways and write-up are my own work.

## 🔧 What I did
1. **Cleaned the data** by following the tutorial: removed 26 duplicate rows and checked for missing values (none found).
2. **Created an Age Bracket column** with a nested IF formula:
   Adolescent (under 31), Middle Age (31–54), Old (over 54).

   ![Age Bracket formula](images/age-bracket-formula.png)

3. **Built PivotTables** for average income by gender, purchases by age bracket, and purchases by commute distance.

   ![Pivot tables](images/pivot-tables.png)

4. **Turned them into charts** and arranged them on a dashboard.
5. **Added slicers** (Marital Status, Region, Education) so the whole dashboard filters with one click.

## 🎛️ Filters in action
Selecting **Single**, **Pacific** and **Bachelors** updates every chart at once:

![Dashboard filtered by Single, Pacific and Bachelors](images/slicer-filtered.png)

## 📊 Key findings
About 48% of customers bought a bike overall. I compared each group against that average.

| Filter | Result |
|---|---|
| Marital status | Single: 54.1% vs married: 42.9% |
| Region | Pacific: 58.9% (highest). North America: 43.3% (lowest, despite the most customers) |
| Age | Middle Age (31–54): 54.6%, and 70% of all customers. Adolescent: 35.5%. Old: 31.2% |
| Education | Degree holders: 54.8% vs everyone else: 41.9% |
| Commute | Under 5 miles: 53.4% vs 5+ miles: 36.0% |
| Cars owned | 0–1 cars: 58.9% vs 2+ cars: 36.6% |
| Gender | Almost no difference (female 48.9%, male 47.4%) |
| Income | Buyers earn slightly more than non-buyers in both genders |

## 💡 Takeaway
Customers who are single, aged 31–54, living in the Pacific region and owning 0–1 cars were the most likely to buy. A business could test campaigns on these groups first.

## ⚠️ Limitations
These are patterns in this dataset, not proof of cause. Some groups are small, so their percentages are less reliable.

## 🔜 Next steps
- Test whether the differences between groups are statistically significant.
- Add income and occupation to the analysis.

## 👩🏾‍💻 Author
**Chinaza Deborah Emerengini**, Data Analyst
[LinkedIn](https://www.linkedin.com/in/chinaza-deborah-emerengini/) • [X](https://x.com/ItsChirah)
