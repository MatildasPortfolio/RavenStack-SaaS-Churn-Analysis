# RavenStack-SaaS-Churn-Analysis

## 1. Project Overview

** 1.1 Introduction

RavenStack is a fictional Software-as-a-Service (SaaS) company used for this customer churn analysis case study. The project examines customer churn from three perspectives: customer retention, revenue loss, and customer activity. The objective is to understand the scale of customer churn, assess its financial impact, and explore whether customer activity patterns provide useful indications of churn. The analysis was conducted using Microsoft Excel, with Power Pivot and the Excel Data Model used to organise and analyse five related datasets. The results were presented through three dashboards: Customer Churn, Revenue Churn, and Customer Activity Churn.

** 1.2 Business Problem

Customer churn is a major concern for subscription-based businesses because losing customers can reduce recurring revenue and affect business growth. 
However, measuring the number of customers who leave does not provide a complete picture of the problem. Businesses also need to understand the financial impact of churn, identify the customer groups contributing to losses, and examine customer behaviour before they leave. RavenStack needed a clearer understanding of its customer churn situation, the revenue lost through customer departures, and the differences in activity between customers who churned and those who remained.

** 1.3 Project Objectives

The objectives of the analysis were to:
- Measure the overall customer churn rate.
- Examine churn patterns across customer groups.
- Assess the financial impact of customer churn.
- Identify significant monthly changes in recurring revenue loss.
- Compare customer activity between churned and retained customers.
- Examine customer activity in the period leading up to churn.
- Develop practical recommendations based on the findings.

** 1.4 Key Business Questions

The analysis was guided by the following questions:
1. What percentage of RavenStack's customers had churned?
2. Which customer groups contributed most to customer churn?
3. How much recurring revenue was lost through customer churn?
4. Which month recorded the highest churned revenue?
5. Which customer segments contributed most to the revenue loss?
6. Did customer activity decline before customers churned?
7. Were there differences in feature usage, error rates, support interactions, and satisfaction between churned and retained customers?
8. What actions could the business take to improve customer retention and reduce revenue loss?

## 2. Dataset Description

** 2.1 Dataset Overview
The analysis used five related datasets provided in CSV format. Each dataset contained information about a different aspect of the business operations.
The five datasets were:
 Dataset	                  Description
- Accounts	              Customer information and churn status
- Subscriptions         	Customer subscription records and recurring revenue information
- Feature Usage	          Records of customer activity and product feature usage
- Support Tickets	        Customer support interactions and satisfaction information
- Churn Events	          Records of customer churn events

** 2.2 Dataset Source

Original dataset: []

** 2.3 Dataset Size

The dataset contained five tables with different record counts.
Dataset	               Approximate records
Accounts	            500
Subscriptions        	5,000
Feature Usage       	25,000
Support Tickets     	2,000
Churn Events	        600
