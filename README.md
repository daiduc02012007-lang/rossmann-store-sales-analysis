# rossmann-store-sales-analysis
End-to-end retail sales analysis using SQL, Python and Power BI
# Rossmann Store Sales Analysis & Forecasting

## Project Overview

This project focuses on analyzing retail sales performance across Rossmann stores to identify key factors influencing daily sales and support data-driven business decisions.

Using SQL, Python, and Power BI, this project covers the complete data analytics workflow, from data preparation and exploratory analysis to business intelligence and sales forecasting.

**Business Domain:** Retail / Sales Analytics

**Tools:** SQL Server, Python, Power BI

**Project Type:** End-to-End Data Analytics
## Business Problem

Retail businesses face challenges in forecasting sales demand, managing inventory levels, and allocating workforce efficiently. Understanding sales patterns and the factors influencing store performance is essential to optimizing operations and maximizing revenue.

### Project Goals

- **Inventory Optimization:** Reduce stockouts and overstocking through demand forecasting.
- **Staff Allocation Efficiency:** Optimize workforce allocation based on predicted sales and customer demand.
- **Revenue Maximization:** Identify revenue drivers and improve sales performance through data-driven decisions.
## Dataset Description

This dataset was originally used in a Kaggle competition and it was provided with historical sales data for 1,115 Rossmann stores.

The dataset provides information about store characteristics, daily sales performance, customer traffic, promotional activities, holidays, and competition.

### Data Sources

The dataset consists of the following files:

| File | Description |
|---|---|
| `train.csv` | Historical daily sales data used for analysis and model training. |
| `test.csv` | Store and date information used for sales prediction. |
| `store.csv` | Additional information describing individual store characteristics. |

### Features Description

The dataset contains the following key variables:

| Feature | Description |
|---|---|
| `Id` | Unique identifier representing a Store-Date combination in the test dataset. |
| `Store` | Unique identifier for each store. |
| `Date` | Date of the sales record. |
| `Sales` | Daily store turnover. This is the target variable for sales prediction. |
| `Customers` | Number of customers visiting the store on a given day. |
| `Open` | Indicates whether the store was open (1) or closed (0). |
| `StateHoliday` | Indicates whether the date is a state holiday: a (public holiday), b (Easter holiday), c (Christmas), or 0 (no holiday). |
| `SchoolHoliday` | Indicates whether public schools were closed on the given date. |
| `StoreType` | Categorizes stores into four different models: a, b, c, and d. |
| `Assortment` | Describes the assortment level: a (basic), b (extra), and c (extended). |
| `CompetitionDistance` | Distance in meters to the nearest competitor store. |
| `CompetitionOpenSinceMonth` | Approximate month when the nearest competitor opened. |
| `CompetitionOpenSinceYear` | Approximate year when the nearest competitor opened. |
| `Promo` | Indicates whether the store is running a promotion on a given day. |
| `Promo2` | Indicates whether the store participates in a continuous and consecutive promotion program. |
| `Promo2SinceWeek` | Calendar week when the store started participating in Promo2. |
| `Promo2SinceYear` | Year when the store started participating in Promo2. |
| `PromoInterval` | Months in which Promo2 campaigns are restarted, such as Feb, May, Aug, and Nov.

### Feature Categories

For analytical purposes, the features can be grouped into five categories:

1. **Sales Performance:** Sales, Customers, Open.
2. **Time & Calendar:** Date, StateHoliday, SchoolHoliday.
3. **Store Characteristics:** Store, StoreType, Assortment.
4. **Promotional Activities:** Promo, Promo2, Promo2SinceWeek, Promo2SinceYear, PromoInterval.
5. **Competition Factors:** CompetitionDistance, CompetitionOpenSinceMonth, CompetitionOpenSinceYear.

### Target Variable

The target variable is `Sales`, representing the daily turnover of each store.

The main objective is to identify the factors associated with sales performance and develop predictive models to forecast future store sales.

### SQL Data Preparation & Analysis

SQL Server was used to explore, validate, clean, and integrate the Rossmann datasets before further analysis in Power BI and Python.

## 1. SQL Data Exploration

### 1.1 Data Overview

The train.csv dataset contains historical sales records for Rossmann stores.

The store.csv dataset contains additional information about individual stores.


<img width="870" height="198" alt="image" src="https://github.com/user-attachments/assets/df23897c-0c2b-47fe-95e6-792e68403538" />

### 1.2 Missing Value Analysis

#### Train Dataset

<img width="2604" height="102" alt="image" src="https://github.com/user-attachments/assets/2845759e-a64f-4dba-b7e6-ae2bfd673020" />

#### Store Dataset

<img width="1076" height="106" alt="image" src="https://github.com/user-attachments/assets/7f1cdb9b-0536-4ff0-a692-007e958bd86f" />
<img width="2090" height="106" alt="image" src="https://github.com/user-attachments/assets/4e13f29c-379b-4dfa-b047-9f5ef5e2a22b" />
<img width="2090" height="106" alt="image" src="https://github.com/user-attachments/assets/27a57ed2-0582-4694-852f-4178e7a72450" />
<img width="1418" height="98" alt="image" src="https://github.com/user-attachments/assets/017f2eda-11fc-4a63-8352-e1a28d06cca4" />

### 1.3 Duplicate Analysis
<img width="1610" height="240" alt="image" src="https://github.com/user-attachments/assets/49fa82e7-0348-41fb-b92a-3fb19d5a8b53" />

### 1.4 Data Distribution Analysis

#### Sales Performance Overview

Analyze key sales metrics, including total sales, average sales, 
minimum sales, and maximum sales across open stores.

<img width="1486" height="104" alt="image" src="https://github.com/user-attachments/assets/93d6bd98-4e02-432e-9397-9289cdd9a8a4" />

#### StateHoliday Distribution

Examine the frequency and percentage distribution of different 
state holiday categories.

<img width="912" height="250" alt="image" src="https://github.com/user-attachments/assets/3685ca34-41e5-4ca4-9d61-bb865a989517" />

#### Promotional Impact on Sales

Compare average daily sales between promotional and 
non-promotional days to explore the relationship between 
promotional activities and sales performance.

<img width="834" height="160" alt="image" src="https://github.com/user-attachments/assets/9ee45882-5858-498b-a83a-b447aa1712a6" />

### 1.4 Data Integrity Check

#### Store Uniqueness

Verify the total number of stores and unique store IDs 
to ensure that each store is represented only once 
in the store dataset.

<img width="1468" height="232" alt="image" src="https://github.com/user-attachments/assets/776f7c49-0fbf-4bf8-a3c0-43c4f6a6b6b1" />

### 1.5 Invalid Value Analysis

Invalid value analysis was conducted to identify values outside the expected ranges or inconsistent with business rules.

#### Train dataset

<img width="2508" height="100" alt="image" src="https://github.com/user-attachments/assets/d52733ca-789d-4fb0-b8fd-3d296e952e58" />

#### Store dataset

<img width="2600" height="306" alt="image" src="https://github.com/user-attachments/assets/a79c896d-ff5b-494b-a75b-376844405ded" />












