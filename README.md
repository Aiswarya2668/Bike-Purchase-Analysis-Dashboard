This project analyzes customer demographic and lifestyle data to understand the factors influencing bike purchasing behavior.
The analysis is visualized using an interactive dashboard and supporting charts.

## 1. Dataset Description

The dataset contains customer information such as:

Demographics (Age, Gender, Marital Status)

Socioeconomic factors (Income, Education, Occupation)

Lifestyle attributes (Commute Distance, Cars Owned, Region)

Target variable: Bike Purchase (Yes/No)


## 2. Data Cleaning Methodology

The following steps were performed to clean and prepare the dataset for analysis:

1. **Duplicate Removal**
   - Identified and removed duplicate records to prevent repeated customer entries.

2. **Marital Status Standardisation**
   - Converted abbreviated marital status values into full descriptive labels:
     - `M` → `Married`
     - `S` → `Single`

3. **Gender Standardisation**
   - Replaced single-character gender codes with full labels:
     - `M` → `Male`
     - `F` → `Female`

4. **Income Formatting**
   - Ensured all income values followed a consistent currency format for readability and accuracy.

5. **Age Categorisation**
   - Created a new `Age Brackets` column by grouping age values into meaningful categories:
     - Adolescent
     - Middle Age
     - Old
   - This supports easier comparison and demographic analysis.

6. **Column Name Cleaning**
   
   - Adjusted column names (e.g., Maritial Status, Age Brackets) to be clear and easy to understand.


8. **Validated final dataset**

  - Ensured all rows were complete, readable, and ready for analysis without missing or inconsistent values.




## 3. Pivot Table Analysis

The following pivot tables were created to analyse customer behaviour and purchasing patterns.



#### 1. Average Income by Gender and Bike Purchase

<img width="513" height="127" alt="image" src="https://github.com/user-attachments/assets/a55a8e3e-280e-4da3-ade9-126c6d52ed42" />

- This pivot table shows the **average income** of customers grouped by **gender** and **bike purchase status**.
- It compares customers who purchased a bike (`Yes`) with those who did not (`No`).
- The results indicate that:
  - Customers who purchased a bike generally have a **higher average income**.
  - Male customers show a **higher average income** than female customers across both purchase categories.
  - The highest average income is observed among males who purchased a bike.

---

#### 2. Bike Purchase Count by Commute Distance
<img width="512" height="197" alt="image" src="https://github.com/user-attachments/assets/4cac320c-a109-4ee7-a3b3-57d12a9b4a3c" />

- This pivot table displays the **count of bike purchases** based on **commute distance**.
- Commute distance categories include:
  - 0–1 Miles
  - 1–2 Miles
  - 2–5 Miles
  - 5–10 Miles
  - More than 10 Miles
- Key observations:
  - Customers with **shorter commute distances (0–1 Miles)** are more likely to purchase bikes.
  - Bike purchases decrease as commute distance increases.
  - Customers commuting **more than 10 miles** have the lowest number of bike purchases.

---

#### 3. Bike Purchase Count by Age Bracket

<img width="503" height="152" alt="image" src="https://github.com/user-attachments/assets/f85d6476-c9f4-4fd5-969b-be3d9002b7fb" />

- This pivot table analyses **bike purchase behaviour** across different **age brackets**:
  - Adolescent
  - Middle Age
  - Old
- Findings include:
  - **Middle-aged customers** represent the largest group of bike purchasers.
  - Adolescents show a lower purchase count compared to middle-aged customers.
  - Older customers are less likely to purchase bikes than middle-aged customers.

---

These pivot tables help identify key demographic and behavioural patterns related to bike purchases.


## 4. Dashboard Overview

The dashboard provides an **interactive visual analysis** of bike purchase behavior using the dataset and pivot table insights. It combines multiple chart types and interactive filters to help explore trends effectively.

#### Dashboard Features

<img width="962" height="552" alt="image" src="https://github.com/user-attachments/assets/fee776a4-396b-431a-9c76-7c7543629583" />


1. **Column Chart: Average Income by Gender and Bike Purchase**
   - Visualizes the **average income** of customers who purchased vs. did not purchase bikes.
   - Allows quick comparison between **male and female customers**.
   - Highlights the relationship between **income and bike purchase behavior**.

2. **Line Charts**
   - **Bike Purchases by Commute Distance**
     - Shows the count of bike purchases and non-purchases across different commute distance categories.
     - Reveals that **shorter commutes encourage bike purchases**.
   - **Bike Purchases by Age Group**
     - Displays the number of bike purchases across different age brackets.
     - Indicates that **middle-aged customers are the most active bike buyers**.

3. **Interactive Slicers**
   - **Marital Status**
   - **Region**
   - **Education Level**
   
   These filters allow users to **dynamically explore how different demographics impact bike purchase trends**.

   ## 5.Key Insights ##


1. **Income & Gender**:  
   Higher-income individuals are slightly more likely to purchase bikes. Male customers tend to have higher incomes than female customers regardless of purchase behavior.

2. **Age & Marketing**:  
   Marketing efforts should focus on middle-aged customers, as they are the primary buyers. Adolescent and older demographics are less engaged.

3. **Commute & Location**:  
   Bike marketing is most effective for people living close to work or daily destinations. For longer commutes, alternative strategies (like e-bikes or promotional incentives) may be needed.

### Overall Key Takeaways

- **Target Audience**: Middle-aged, higher-income males living close to work or city centers.  
- **Marketing Focus**: Focus on people with short commute distances; campaigns for longer commutes could emphasize convenience or health benefits.  
- **Opportunity Segments**: Female and younger customers have lower purchase rates, so promotional campaigns could be tailored to these groups.  
- **Income Impact**: Higher-income groups are slightly more likely to purchase bikes—premium product offerings could appeal here.






