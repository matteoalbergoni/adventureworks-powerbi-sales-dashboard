# AdventureWorks Internet Sales Analytics – Power BI Portfolio Project

\*\*\*

Date: 6/7/2026

Author: Matteo Albergoni

\*\*\*

## Overview

This project showcases the end-to-end development of a business intelligence solution using the AdventureWorks Data Warehouse. The objective is to simulate a real-world consulting engagement by designing an executive reporting solution for a fictional client, following Power BI best practices in data preparation, modeling, DAX development, and report design.

The report is structured to answer progressively more detailed business questions, moving from executive KPIs to product and customer analysis.



## 1\. Project Setup

The development environment was prepared using the following tools:

* Microsoft SQL Server
* SQL Server Management Studio (SSMS)
* AdventureWorksDW sample database
* Microsoft Power BI Desktop



The AdventureWorksDW database was restored locally in SQL Server and used as the primary data source throughout the project.



## 2\. Data Exploration

Before importing the data into Power BI, the database was explored using SQL Server Management Studio.

SQL queries were used to:

* inspect the database structure
* understand the relationships between fact and dimension tables
* verify primary and foreign keys
* identify relevant tables for the reporting requirements
* understand the grain of each table



This preliminary analysis ensured that only the necessary data was imported into the semantic model.



## 3\. Data Import

The following AdventureWorks tables were imported into Power BI:

* FactInternetSales
* DimCustomer
* DimDate
* DimProduct
* DimPromotion
* DimSalesTerritory



The project intentionally focuses on Internet Sales to keep the model concise while demonstrating a complete analytical workflow.



## 4\. Data Transformation (Power Query)

Power Query was used to prepare the data before loading it into the model.

The following transformations were applied:

* Renamed tables and columns using business-friendly names.
* Removed technical and unnecessary columns to reduce model size.
* Verified and corrected data types.
* Analysed column quality, column profile and value distribution.
* Merged DimProductSubcategory and DimProductCategory into DimProduct using Left Outer joins to simplify the product hierarchy.
* Created additional business-friendly columns where appropriate (for example customer full name).
* Loaded the transformed tables into the data model.



## 5\. Data Modeling

The model was designed following star schema principles.



The main fact table is:

FactInternetSales



Dimension tables include:

* DimCustomer
* DimDate
* DimProduct
* DimPromotion
* DimSalesTerritory



Relationships were created using the corresponding surrogate keys.



To improve usability:

* unnecessary technical fields were hidden
* display folders were created to organize measures
* descriptive names were assigned throughout the model



### Date Modeling

A single Date dimension was used to support all time-based analysis.



Relationships were configured as follows:

* Active relationship:

  * OrderDateKey → DimDate
* Inactive relationships:

  * ShipDateKey → DimDate
  * DueDateKey → DimDate



Inactive relationships are activated in DAX using USERELATIONSHIP() whenever required, avoiding duplicated date tables and following Power BI modeling best practices.



## 6\. DAX Measures



Several reusable measures were created to support executive reporting.



Examples include:

* Financial KPIs
* Total Sales
* Total Cost
* Total Profit
* Profit Margin %
* Profit Including Freight
* Sales KPIs
* Total Orders
* Units Sold
* Average Order Value
* Time Intelligence
* Year-to-Date Sales
* Previous Year Sales
* Year-over-Year Growth
* Running Total Sales



Measures were organised into display folders to improve model readability.



## 7\. Report Development

The report was designed following a progressive storytelling approach, allowing users to navigate from high-level business performance to detailed product and customer analysis. Each page is tailored to a specific business audience while maintaining consistent navigation, slicers, and visual interactions.



### Executive Summary



The landing page provides an executive-level overview of the company's performance, enabling decision-makers to quickly assess the overall health of the business.



The objective of this page is to answer the question:

"How is the business performing?"



### Products Overview

This page provides a high-level analysis of product performance across the organization.



The objective is to identify which product categories are driving revenue and profitability.



### Products Deep Dive

The Products Deep Dive page allows users to investigate product performance in greater detail.



This page supports operational decision-making by helping identify best sellers, underperforming products, and opportunities to improve profitability.



### Customers Overview

This page focuses on customer behaviour and demographic analysis.



The objective is to understand who the customers are and which customer segments generate the highest business value.



### Customers Deep Dive

The Customers Deep Dive page provides a detailed analysis of individual customer performance.



This page helps identify high-value customers and purchasing patterns that can support sales and marketing strategies.



### Report Tooltips



To improve usability and provide additional analytical context without overcrowding the report, three dedicated Report Page Tooltips were implemented.



The use of report page tooltips allows users to access richer analytical insights while maintaining a clean and intuitive report layout.



## 8\. User Experience



Several Power BI features were implemented to improve usability.



These include:

* Reset Filters button using bookmarks
* Navigation buttons
* Bookmarks
* Synchronized slicers
* Custom visual interactions
* Report page tooltips
* Created a consistent navigation ribbon shared across all report pages.



## 9\. Best Practices Applied



During development the following Power BI best practices were followed:

* Star schema data model
* Single Date dimension
* Business-friendly naming conventions
* Hidden technical fields
* Minimal number of relationships
* Reusable DAX measures
* Separation between Power Query transformations and DAX calculations
* Executive-oriented report design



## 10\. Future Improvements



Publish the report to the Power BI Service and configure a refresh schedule.



Create a GitHub Pages site to showcase screenshots, architecture diagrams and project documentation.



Implement Row-Level Security (RLS) to simulate different user roles.



Introduce dynamic currency conversion using exchange rates.



Optimize the model using Performance Analyzer and DAX Studio.



Create a mobile-optimized report layout.



Add report themes and custom branding for a more polished user experience.



Document the star schema and report architecture with diagrams.



Include before/after screenshots of the data transformation process.

