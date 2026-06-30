# 📊 Manufacturing Telemetry Analysis | Tableau Dashboard

> Completed as part of the Deloitte Data Analytics Job  on Forage.

## 📖 Project Overview

This project focuses on analyzing manufacturing machine telemetry data using Tableau. The objective was to transform raw machine status data into meaningful insights that help identify downtime across multiple factories and determine which device types contributed most to operational issues.

## 🎯 Business Problem

Manufacturing machines continuously send telemetry data indicating whether they are operating normally or experiencing faults.

The goal of this project was to answer two key business questions:

- Which factory experienced the highest machine downtime?
- Which device types contributed the most to downtime within each factory?

These insights help operations teams prioritize maintenance and reduce production losses.

## 📂 Dataset

The dataset contained machine telemetry records, including:

- Factory
- Device Type
- Timestamp
- Machine Status (Healthy / Unhealthy)

Each telemetry record represented a **10-minute interval**.

## 🔄 Data Transformation

Since the machine status was stored as text, it could not be analyzed directly.

A calculated field named **Unhealthy** was created in Tableau using the following logic:

- **Healthy → 0**
- **Unhealthy → 10**

This converted machine health status into measurable downtime (minutes), allowing downtime to be aggregated and visualized.

## 📊 Dashboard

The interactive dashboard includes:

- **Down Time per Factory**
- **Down Time per Device Type**

Selecting a factory automatically filters the second chart, allowing users to identify which device types contributed most to downtime within that factory.

## 🛠️ Tools Used

- Tableau
- JSON
- Calculated Fields
- Data Visualization
- Interactive Dashboards

## 📚 Key Learning

This project reinforced an important lesson:

> Data analytics is not just about creating charts—it's about transforming raw data into actionable insights that support better business decisions.