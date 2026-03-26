## 📊 Data Source
The dataset used for this project contains over **2.2 million real estate records** collected from Realtor.com, one of the most visited real estate platforms in the United States.

🔗 Source: https://www.realtor.com/

### 📁 Dataset Details
- File: realtor-data.csv
- Total Records: 2,226,382
- Total Columns: 10+

### 🧾 Features Included
- brokered_by: Encoded real estate agency/broker
- status: Property availability (ready for sale / ready to build)
- price: Listing or recently sold price
- bed: Number of bedrooms
- bath: Number of bathrooms
- acre_lot: Total land area (in acres)
- street: Encoded street address
- city: City name
- state: State name
- zip_code: Postal code
- house_size: Living area (in square feet)
- prev_sold_date: Previously sold date

## 🧹 Data Cleaning & Preprocessing

Before building the dashboard, the dataset was cleaned and transformed to ensure accuracy and usability:

- Removed missing and null values from key columns (price, state, house_size)
- Handled inconsistent data formats and corrected data types
- Converted price values into consistent numerical format
- Filtered out extreme outliers for better visualization
- Renamed columns for better readability
- Categorized properties into segments:
  - Budget
  - Standard
  - Premium
- Ensured proper geographic mapping using state and city fields

---

## 📈 Data Visualization (Power BI)

An interactive Power BI dashboard was developed to analyze and present key real estate insights:

### 🔑 Key Features:
- KPI Cards:
  - Total Listings
  - Average Price
  - Maximum Price
  - Minimum Price

- Property Segmentation:
  - Distribution of listings across Budget, Standard, and Premium categories

- Monthly Price Trend:
  - Visualization of price fluctuations over time

- Geographical Analysis:
  - Map showing price distribution across US states

- Top 10 Most Expensive States:
  - Comparative analysis based on average property prices

- Interactive Filters:
  - State-wise filtering for dynamic analysis

## 💡 Key Insights Derived

- Property prices show seasonal fluctuations, with peaks in mid-year months
- Premium properties dominate the overall market
- Significant variation exists across different states
- High-value regions include states like Virginia and Massachusetts

## 🛠 Tools & Technologies Used

- Power BI (Data Visualization)
- DAX (Measures & Calculations)
- Data Cleaning & Transformation

## 👨‍💻 My Contribution
- Collected and analyzed large-scale real estate dataset
- Performed end-to-end data cleaning and preprocessing
- Designed and developed an interactive Power BI dashboard
- Generated business insights from raw data
- Applied best practices in data visualization and storytelling
