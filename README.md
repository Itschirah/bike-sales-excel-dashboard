# 🚴 Bike Sales Dashboard (Excel)

**Who buys bikes?** An Excel analysis of customer purchasing patterns, built with PivotTables, charts and slicers, to show a bike seller where to focus its marketing first.

![Bike Sales Dashboard](images/dashboard.png)

🔗 [Read the full case study on my portfolio](https://itschirah.github.io/bike-sales.html)

## ⚡ At a glance
| | |
|---|---|
| **Question** | Which customers are most likely to buy a bike, and what do they have in common? |
| **Answer** | Customers who are single, aged 31 to 54, living in the Pacific region and owning 0 to 1 cars |
| **Recommendation** | Test campaigns on this group first |
| **Tools** | Excel, PivotTables, Charts, Slicers, IF formulas |

## 🎯 The business problem
A bike seller has a limited marketing budget and wants to spend it where it is most likely to work. To do that, it needs to know which customers are most likely to buy, and what those customers have in common.

## ❓ Questions this analysis answers
1. Who is more likely to buy a bike: single or married customers?
2. Does age make a difference?
3. Does the region matter?
4. Do education, commute distance or the number of cars owned matter?
5. Do men and women buy differently?
6. Do buyers earn more than non-buyers?

## 📂 The data
A customer dataset with each customer's marital status, gender, income, children, education, occupation, home ownership, cars owned, commute distance, region, age, and whether they bought a bike.

**Source:** a publicly available dataset, shared on GitHub by Alex the Analyst. The cleaning, analysis, findings and write-up are my own work.

## 🛠️ Tools
Excel • PivotTables • Charts • Slicers • IF formulas

## 🔧 What I did
1. **Cleaned the data.** Removed 26 duplicate rows (1,026 down to 1,000) and checked for missing values (none found).
2. **Made the labels readable.** The raw data used abbreviations, so I replaced them with full words: `M` and `S` became **Married** and **Single**, `M` and `F` became **Male** and **Female**, and `10+ Miles` became **More than 10 miles**. This keeps every chart and slicer easy to read.
3. **Created an Age Bracket column** with a nested IF formula:
   Adolescent (under 31), Middle Age (31–54), Old (over 54).

   ![Age Bracket formula](images/age-bracket-formula.png)

4. **Built three PivotTables**, each split by whether the customer bought a bike: average income by gender, purchases by commute distance, and purchases by age bracket.

   ![Pivot tables](images/pivot-tables.png)

5. **Turned them into charts**: a bar chart for average income and line charts for commute distance and age bracket.
6. **Designed the dashboard.** I laid out the charts on a dark dashboard sheet with a title banner and gridlines switched off.
7. **Added slicers** for Marital Status, Education and Region, and connected them to all three PivotTables so one click filters the whole dashboard.
8. **Analysed the results.** I used the slicers to compare each group with the 48% average, and worked out which combination of customers is most likely to buy. This produced the findings and recommendation below.

## 🎛️ Filters in action
Selecting **Single**, **Pacific** and **Bachelors** updates every chart at once:

![Dashboard filtered by Single, Pacific and Bachelors](images/slicer-filtered.png)

## 📊 Key findings
About 48% of customers bought a bike overall. I compared each group against that average.

| Question | Finding |
|---|---|
| Marital status | Single: 54.1% bought, vs married: 42.9% |
| Region | Pacific: 58.9% (highest). North America: 43.3% (lowest, despite having the most customers) |
| Age | Middle Age (31–54): 54.6%, and 70% of all customers. Adolescent: 35.5%. Old: 31.2% |
| Education | Degree holders: 54.8% vs everyone else: 41.9% |
| Commute | Under 5 miles: 53.4% vs 5+ miles: 36.0% |
| Cars owned | 0–1 cars: 58.9% vs 2+ cars: 36.6% |
| Gender | Almost no difference (female 48.9%, male 47.4%) |
| Income | Buyers earn slightly more than non-buyers in both genders |

## 💡 Recommendation
**Test campaigns first on single customers aged 31 to 54 who own 0 to 1 cars.** They are the group most likely to buy. Gender shows almost no difference, so it should not be used to split campaigns.

## ⚠️ Limitations
These are patterns in this dataset, not proof of cause. Some groups are small, so their percentages are less reliable.

## 🔜 Next steps
- Test whether the differences between groups are statistically significant.
- Add income and occupation to the analysis.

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

## 👩🏾‍💻 Author
**Chinaza Deborah Emerengini**, Data Analyst
[Portfolio](https://itschirah.github.io) • [LinkedIn](https://www.linkedin.com/in/chinaza-deborah-emerengini/) • [YouTube](https://www.youtube.com/@ItsChirah) • [X](https://x.com/ItsChirah)
