# RavenStack-SaaS-Churn-Analysis

## 1. Project Overview

**1.1 Introduction**

RavenStack is a fictional Software-as-a-Service (SaaS) company used for this customer churn analysis case study. The project examines customer churn from three perspectives: customer retention, revenue loss, and customer activity. The objective is to understand the scale of customer churn, assess its financial impact, and explore whether customer activity patterns provide useful indications of churn. The analysis was conducted using Microsoft Excel, with Power Pivot and the Excel Data Model used to organise and analyse five related datasets. The results were presented through three dashboards: Customer Churn, Revenue Churn, and Customer Activity Churn.

**1.2 Business Problem**

Customer churn is a major concern for subscription based businesses because losing customers can reduce recurring revenue and affect business growth. 
However, measuring the number of customers who leave does not provide a complete picture of the problem. Businesses also need to understand the financial impact of churn, identify the customer groups contributing to losses, and examine customer behaviour before they leave. RavenStack needed a clearer understanding of its customer churn situation, the revenue lost through customer departures, and the differences in activity between customers who churned and those who remained.

**1.3 Project Objectives**

The objectives of the analysis were to:
- Measure the overall customer churn rate.
- Examine churn patterns across customer groups.
- Assess the financial impact of customer churn.
- Identify significant monthly changes in recurring revenue loss.
- Compare customer activity between churned and retained customers.
- Examine customer activity in the period leading up to churn.
- Develop practical recommendations based on the findings.

**1.4 Key Business Questions**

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

**2.1 Dataset Overview**
The analysis used five related datasets provided in CSV format. Each dataset contained information about a different aspect of the business operations.
The five datasets were:
 Dataset	                  Description
- Accounts	   -           Customer information and churn status
- Subscriptions    -     	Customer subscription records and recurring revenue information
- Feature Usage	     -    Records of customer activity and product feature usage
- Support Tickets	   -    Customer support interactions and satisfaction information
- Churn Events	       -   Records of customer churn events

**2.2 Dataset Source**

Original dataset: [https://www.kaggle.com/datasets/rivalytics/saas-subscription-and-churn-analytics-dataset?]

**2.3 Dataset Size**

The dataset contained five tables with different record counts.
Dataset	               Approximate records
- Accounts	    -        500
- Subscriptions   -    	5,000
- Feature Usage    -   	25,000
- Support Tickets  -   	2,000
- Churn Events	    -    600

**2.4 Data Structure**

The datasets were connected using common identifiers to allow information from different tables to be analysed together.
The main relationships were:
- Accounts[account_id] connected to Subscriptions[account_id].
- Accounts[account_id] connected to Support_Tickets[account_id].
- Accounts[account_id] connected to Churn_Events[account_id].
- Subscriptions[subscription_id] connected to Feature_Usage[subscription_id].

**2.5 Data Limitations**

Some limitations identified in the dataset included:
- The Churn Events table contained multiple churn records for some customers.
- Some records contained missing values.
- The Feature Usage table contained duplicate usage_id values.
- Some support ticket records had missing satisfaction ratings.
- The dataset did not provide a clear explanation for every customer's decision to leave.
  
These limitations were considered when interpreting the results. In particular, repeated churn events were distinguished from unique churned customers to avoid overstating the number of customers lost.

## 3. Data Preparation and Modelling

**3.1 Data Inspection**

The five datasets were initially reviewed to understand their structure, record counts, column names, and relationships. This helped identify the information available for the analysis and determine which fields were required for the different business questions.

**3.2 Data Cleaning and Preparation**

The datasets were prepared for analysis by reviewing missing values, duplicate records, data types, and key identifiers. Particular attention was given to the Feature Usage table, which contained repeated usage_id values, and the Support Tickets table, which had missing satisfaction ratings.

Missing values and duplicates were considered in the context of their respective tables rather than automatically treated as errors. This was important because repeated customer records and multiple churn events could be valid business records.

**3.3 Data Modelling**

The five datasets were organised using the Excel Data Model. Relationships were established through customer and subscription identifiers, allowing related information to be analysed across the different tables.

Power Pivot was used to work with the related datasets and support calculations across the model. This approach made it possible to analyse customer information, subscription records, usage activity, support interactions, and churn events without having to combine all five datasets into one large flat table.

## 4. Analysis and Key Insights

The analysis was divided into three areas to provide a broader understanding of customer churn.

**4.1 Customer Churn Analysis

Objective: To understand the scale of customer churn and identify patterns among customers who left the business.

The analysis examined:
- Total customer count
- Churned versus retained customers
- Overall customer churn rate
- Customer churn patterns across available customer categories
- Customer groups contributing to churn

**Key finding:**

Out of 500 customers, 352 had churned, representing a customer churn rate of 70.4%. This indicates a high level of customer loss and highlights the need for the business to investigate the factors contributing to churn. The dashboard was designed to show the scale of customer loss and make it easier to identify customer groups that may require closer attention.


**4.2 Revenue Churn Analysis**

Objective: To understand the financial impact of customer churn and identify periods and customer groups contributing to revenue loss.

The analysis examined:
- Monthly recurring revenue
- Revenue lost through churn
- Monthly churned revenue trends
- Revenue loss by customer segment
- Changes in churned revenue over time

**Key findings:**

December 2024 recorded a significant increase in churned monthly recurring revenue, reaching approximately $574.6K across 117 churn events. Enterprise customers accounted for approximately $473.4K of the December churned MRR. This finding highlights the financial impact of customer churn and the importance of monitoring revenue loss across customer segments, particularly those contributing a larger share of recurring revenue.

**4.3 Customer Activity Churn Analysis**

Objective: To examine whether customer activity and support related patterns differed between churned and retained customers.

The analysis examined:
- Feature usage among churned and retained customers
- Average activity 30 days before churn
- Error rates
- Support ticket activity
- Customer satisfaction scores

**Key findings:**

The analysis did not reveal a clear decline in customer activity during the 30 days before churn. Usage increased slightly and then remained relatively stable, rather than showing a consistent decline towards the churn date. And other comparisons also showed limited differences. These results suggest that the measured activity and satisfaction indicators alone do not clearly explain why customers churned.

**5. Dashboard Development**

**5.1 Customer Churn Dashboard**

Three dashboards were developed in Excel to present the findings in a clear and accessible format. The dashboard presents the overall customer churn situation, highlighting the number of churned and retained customers and the overall churn rate. Its purpose is to help viewers understand the scale of customer loss and identify patterns across the available customer categories.

Here is a link showing the customer churn dashboard: [https://github.com/MatildasPortfolio/RavenStack-SaaS-Churn-Analysis/blob/main/RS%20Customer%20Churn%20Dashboard.png]

**5.2 Revenue Churn Dashboard**

The dashboard focuses on the financial impact of customer churn. It presents recurring revenue loss and monthly trends, with particular attention to the December 2024 spike. It also highlights the contribution of different customer segments to the revenue lost through churn.

Here is a link showing the revenue churn dashboard: [https://github.com/MatildasPortfolio/RavenStack-SaaS-Churn-Analysis/blob/main/RS%20Revenue%20Churn%20Dashboard.png]

**5.3 Activity Churn Dashboard**

The dashboard compares feature usage, errors, support interactions, and satisfaction between churned and retained customers. It also examines average customer activity during the 30 days before churn to determine whether usage showed a noticeable decline.

Here is a link showing the activity churn dashboard: [https://github.com/MatildasPortfolio/RavenStack-SaaS-Churn-Analysis/blob/main/RS%20Activity%20Churn%20Dashboard.png]

**5.4 Dashboard Design Approach**
The dashboards were designed around the business questions guiding the analysis. Relevant KPIs, PivotTables, and charts were used to present the findings. Each chart also included a short insight beneath it to explain what the data was showing and help viewers understand the main takeaway without having to interpret every visual independently. The aim was to make the dashboards informative, easy to navigate, and useful for business decision-making.

## 6. Key Findings
The analysis produced several important findings across the three dashboards.

1. **High customer churn:** 352 out of 500 customers had churned, resulting in a churn rate of 70.4%.

2. **Significant December revenue loss:** December 2024 recorded approximately $574.6K in churned MRR across 117 churn events.

3. **Enterprise customer contribution:** Enterprise customers accounted for approximately $473.4K of the December churned MRR.

4. **Stable activity before churn:** Average customer usage did not show a consistent decline during the 30 days leading up to churn.

5. **Similar satisfaction scores:** Churned customers recorded an average satisfaction score of 4.01, compared with 3.97 for retained customers.

**Overall interpretation:**

The analysis revealed a high customer churn rate and a significant financial impact. However, the activity analysis did not identify a clear decline in customer usage or satisfaction before churn. This suggests that further investigation is needed to understand the reasons behind customer departures.

## 7. Business Recommendations

Based on the findings, the following recommendations were developed.

**7.1 Strengthen Customer Retention**
The 70.4% churn rate indicates that the business should investigate the factors contributing to customer departures and review its existing retention efforts.

**7.2 Investigate the December Revenue Spike**
The significant increase in churned MRR in December 2024 should be investigated to understand what contributed to the loss. The business should review the affected customer accounts, subscription changes, and available churn records.

**7.3 Prioritise High Value Customers**
Since Enterprise customers contributed a substantial share of December's churned MRR, the business should pay closer attention to retaining high-value accounts and understanding their reasons for leaving.

**7.4 Monitor Customer Behaviour**
Customer activity should continue to be monitored over time. However, because this analysis did not reveal a clear decline before churn, the business should avoid relying on reduced usage as its only warning indicator.

**7.5 Improve Customer Feedback**
The business should investigate customer feedback and collect more detailed information about why customers leave. This could help identify issues that are not visible through usage and satisfaction averages alone.

## 8. Project Conclusion

An important takeaway from the project is that not every metric reveals a clear explanation for customer churn. While usage and satisfaction provided useful comparisons, they were not sufficient on their own to explain why customers left. The findings demonstrate the importance of analysing customer churn from multiple perspectives and using the results to guide further business investigation and decision-making.

**8.1 Further Analysis**

Future analysis could explore customer feedback and cancellation reasons to gain a deeper understanding of the factors influencing churn.
