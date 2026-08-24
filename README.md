# 🚚 AI-Powered-Fleet-Performance-Delivery-Efficiency-Dashboard

## 📊 Project Overview

The AI-Powered Fleet Performance & Delivery Efficiency Dashboard is an interactive Power BI project designed to analyze fleet operations, delivery performance, fuel efficiency, and maintenance costs.

The dashboard combines data cleaning, data modeling, DAX measures, interactive visualizations, and Power BI AI-powered visuals to help identify operational trends and factors affecting delivery performance and fleet costs.

## 🎯 Project Objectives

✅ Analyze vehicle and trip performance.

✅ Measure fuel efficiency across trips and delivery dates.

✅ Monitor on-time delivery performance by destination.

✅ Calculate and compare cost per kilometer.

✅ Analyze maintenance costs by vehicle type.

✅ Identify factors influencing delivery status.

✅ Explore cost drivers using AI-powered Power BI visuals.

## 🛠️ Tools & Technologies

Power BI | Power Query | DAX | Data Modeling | AI-Powered Power BI Visuals

###🧹 1. Data Cleaning & Modeling

**Data Cleaning** - Identified missing values in Fuel Consumed. Applied mean imputation to replace missing fuel consumption values. Standardized and prepared the data for analysis.

**Data Modeling** - Created a relationship between Trip_Data[Vehicle_ID] and Vehicle_Master[Vehicle_ID]

This relationship enables vehicle-level information from the Vehicle Master table to be used while analyzing trip performance.

### 🧮 2. DAX Measures

**Fuel Efficiency** - Measures the distance travelled for each unit of fuel consumed.

**On-Time Delivery %** - Measures the percentage of trips completed on time.

**Cost per km** - Calculates the cost incurred for each kilometer travelled.

### 📈 3. Dashboard Visualizations
**<u/>Bar Chart = On-Time Delivery % by Destination**

Used to compare delivery performance across destinations and identify locations with higher or lower on-time performance.

**<u/>Line Chart = Fuel Efficiency Trend by Delivery Date**

Used to monitor changes in fuel efficiency over time and identify performance trends.

**<u/>Cards**

The dashboard includes KPI cards for:

Average Maintanence Cost

Average Cost per km

Overall Fuel Efficiency

**<u/>Pie Chart = Vehicle Type vs Average Maintenance Cost**

Used to compare the average maintenance cost associated with different vehicle types.

### 🤖 4. AI-Powered Visuals
**Q&A Visual**

The Q&A visual allows users to ask natural-language questions about the data.

Example prompt:

Average Cost per km by vehicle type?

This provides an interactive way to explore the dataset without manually creating every visual.

**Decomposition Tree**

Analyze: Cost per km

Explain by:

Vehicle Type, Maintenance_Cost, Distance_km

This enables users to drill down into the major factors contributing to cost per kilometer.

### 📌 Key Business Questions

The dashboard is designed to answer questions such as:

Which destinations have the best on-time delivery performance?

How does fuel efficiency change over time?

Which vehicle types have higher maintenance costs?

What is the average cost per kilometer?

Which factors influence delivery status?

What are the main drivers of fleet operating costs?

###💡 Business Value

The dashboard can help fleet managers and operations teams:

Monitor delivery performance.

Identify fuel efficiency trends.

Control maintenance expenses.

Compare vehicle performance.

Identify cost drivers.

Investigate factors affecting delivery delays.

Support data-driven fleet management decisions.

###📂 Project Structure
AI-Powered-Fleet-Performance/
│
├── README.md
├── AI-Powered Fleet Performance & Delivery Efficiency Dashboard.pbix
└── screenshots/
    └── dashboard.png

###🚀 How to Use

Download the .pbix file.

Open it using Microsoft Power BI Desktop.

Review the dashboard pages and interact with the available filters and visuals.

Use the Q&A, Key Influencers, and Decomposition Tree visuals to perform further analysis.

###✅ Conclusion

The AI-Powered Fleet Performance & Delivery Efficiency Dashboard demonstrates how Power BI can combine data preparation, data modeling, DAX calculations, visualization, and AI-powered analytics to transform fleet and delivery data into actionable business insights.

This project showcases practical skills in Power BI, Power Query, DAX, data modeling, KPI development, and business-focused data analysis.
