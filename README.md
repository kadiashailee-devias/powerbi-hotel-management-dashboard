🏨 Hotel Management & Booking Analysis (Power BI)

📌 Project Overview
This Power BI dashboard provides a deep-dive analysis into hotel booking patterns, guest demographics, and operational efficiency. By analyzing 2015-2017 data, this tool helps hotel managers understand cancellation risks, special request trends, and distribution channel performance to optimize room occupancy and revenue.

📊 Key Dashboard Metrics (KPIs)
- Total Countries Reached: 161 🌍
- Total Companies Analyzed: 198 🏢
- Total Reservation Status Categories: 5 📑
- Lead Distribution Channel: TA/TO (Travel Agents/Tour Operators) holds the highest volume.

🔍 Analytical Insights

🔹 Booking & Room Analysis
- Country vs. Room Type: Analyzing the count of countries filtered by adult guests and reserved room types (Type A, H, G, E, D, etc.).
- Assigned Room Trends (2015): A massive spike in assigned rooms through the **TA/TO** channel compared to Corporate and Direct bookings.

🔹 Customer Behavior & Preferences
- Special Requests: "Agent 240" and "Agent 241" lead in managing the highest sum of adults and total special requests.
- Meal Preferences: A dominant **85.93%** of customers prefer the Transient meal plan, while only 11.56% go for Contract-based meals.
- Cancellation Trends: A clear correlation shows that as "Booking Changes" increase, the "Average of Previous Cancellations" drops, suggesting that flexible guests are more likely to stay.

🔹 Operational Performance
- Reservation Status Breakdown: Visualizing the average of special requests against status (Canceled, Check-Out, No-Show) across different assigned room types.
- Distribution Efficiency: TA/TO is the primary engine for bookings, followed by a smaller segment of Direct and Corporate channels.

🛠 Technical Implementation
- Data Transformation: Cleaned and structured hospitality datasets involving guest counts, room types, and booking channels.
- Advanced Visuals: Used Waterfall charts for country distributions, Donut charts for customer segmentation, and stacked bar charts for reservation status.
- Dynamic Filtering: Implemented year-based and channel-based slicers for granular data exploration.
- DAX Calculations: Created measures for average cancellations, special request sums, and distribution channel counts.

📈 Business Value
This dashboard allows hotel stakeholders to:
1. Reduce Cancellations: By identifying which room types and agents have the highest "No-Show" rates.
2. Optimize Marketing: By focusing on the high-performing TA/TO distribution channel.
3. Personalize Guest Experience: By tracking special request trends to improve service delivery.

🧰 Tools Used
- Power BI Desktop
- Power Query (ETL)
- DAX (Data Analysis Expressions)
- Data Modeling (Star Schema)

📂 Repository Contents
- Hotel_Management_Analysis.pbix
- Dashboard_Screenshot
- Hotel_Dataset.csv
