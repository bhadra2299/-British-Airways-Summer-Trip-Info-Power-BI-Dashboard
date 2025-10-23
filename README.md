# -British-Airways-Summer-Trip-Info-Power-BI-Dashboard
Interactive Power BI dashboard analyzing British Airways’ summer flight data. Visualizes flight distribution, seat class availability, aircraft usage, and passenger tiers with DAX-driven KPIs. Built for a Summer Data Visualization Camp project.
# ✈️ British Airways Summer Trip Info — Power BI Dashboard

### 📊 *A Data Visualization Project using Power BI*

---

## 🧠 Project Overview
This project analyzes **British Airways flight operations** during the **summer travel season** using **Power BI**.  
It aims to provide actionable insights into flight counts, passenger classes, aircraft utilization, and regional distributions.

By transforming raw airline data into a dynamic dashboard, the project helps visualize operational performance and passenger segmentation across different global regions.

---

## 🎯 Objective
The key objective is to **analyze British Airways flight data** and identify:
- Total flights across routes and regions  
- Passenger distribution by tier and class  
- Aircraft usage patterns (A320, A380, etc.)  
- Seat availability across cabin types  
- Flight frequency based on time of day and haul length  

---

## 🗂️ Dataset Description
**Datasets Used:**
1. `british_airways_schedule.csv` – Flight details such as region, country, and time of day  
2. `classification_of_seats.csv` – Defines economy, business, and first-class seat counts  
3. `tier_eligibility.csv` – Records tier-based passenger data (Tier 1, 2, 3)  
4. `type_of_seats.csv` – Classifies seat types and haul categories  

**Data Source:** Simulated dataset for academic and analytical use in a **Summer Camp Power BI Project**.

---

## 🧩 Power BI Dashboard Features
### 🔹 KPI Summary Cards
- 10K Total Flights  
- 251K Business Seats  
- 15K First-Class Seats  
- 2M Economy Seats  

### 🔹 Visuals Used
| Visualization Type | Purpose |
|--------------------|----------|
| Donut Chart | Flight Count by Haul (Short / Long) |
| Bar Chart | Flights by Arrival Station |
| Column Chart | Flights by Country |
| Pie Chart | Flights by Region & Aircraft Type |
| Clustered Bar Chart | Seat Availability Across Cabin Classes |
| Column Chart | Tier Passenger Distribution |
| KPI Cards | Key Metrics (Total Flights, Seats, etc.) |

### 🔹 Filters / Slicers
- Journey Time (Short/Long Haul)  
- Time of Day (Morning, Afternoon, Evening, Lunch Time)  
- Type of Seats (Economy, Business, First Class)  
- Tier Eligibility (Tier 1, 2, 3)

---

## ⚙️ Technical Implementation
- **Tool:** Microsoft Power BI Desktop  
- **Language:** DAX (Data Analysis Expressions) for calculated measures  
- **Data Modeling:** Relationships created between flights, seat types, and tier datasets  
- **Data Cleaning:** Performed in Power Query (removed nulls, standardized text, corrected data types)  
- **Theme:** British Airways brand palette (Navy Blue, Red, and White)

---

## 📈 Key Insights
1. Europe has the highest number of total flights and passenger tiers.  
2. Airbus A320 dominates aircraft usage with ~60% share.  
3. Economy Class seats have the highest availability.  
4. Morning and Evening flights show higher frequency.  
5. Tier 1 passengers are mostly from Europe and North America.

---

## 🔍 Sample DAX Measures
```DAX
Total_Flights = SUM(Flights[Flight_Count])

Total_Economy_Seats = SUM(Seats[Economy_Seats])

Flight_Percentage_By_Region = 
DIVIDE([Total_Flights], CALCULATE([Total_Flights], ALL(Flights[Region]))) * 100
```

---

## 🧭 Project Folder Structure
```
📁 British-Airways-PowerBI-Dashboard
│
├── 📂 Data
│   ├── british_airways_schedule.csv<img width="1366" height="768" alt="Visual image" src="https://github.com/user-attachments/assets/ea16f7fa-2147-47be-9b6c-070bd61e762b" />
<img width="1366" height="768" alt="Visual image" src="https://github.com/user-attachments/assets/bccef7ff-7b1d-4d5e-869e-51d22c301a8a" />

│
├── 📂 Reports
│   └── British_Airways_Summer_Trip_Info.pbix
│
├── 📂 Screenshots
│   └── dashboard_overview.png
│
└── 📄 README.md
```

---

## 💡 Challenges Faced
- Merging multiple datasets with varying data types  
- Handling missing seat data in smaller regions  
- Aligning time-of-day and haul classification columns  
- Maintaining clean dashboard visuals and readability  

---

## 🚀 Future Enhancements
- Integrate live API data for real-time flight updates  
- Add predictive analysis using Python (flight delay prediction)  
- Automate Power BI refresh schedule via Power BI Service  
- Include customer satisfaction and feedback visualizations  

---

## 👨‍💻 Developed By
**Name:** Veerabhadra Kudum  
**Project Title:** British Airways Summer Trip Info – Power BI Dashboard  
**Camp/Program:** Summer Data Visualization Camp  
**Tool:** Microsoft Power BI  
**Version:** 2025.1  

---

## 🏷️ Keywords
`Power BI`, `British Airways`, `Dashboard`, `Data Analytics`, `Data Visualization`, `Airline Data`, `Business Intelligence`, `Summer Camp Project`, `DAX`, `Flight Analysis`


