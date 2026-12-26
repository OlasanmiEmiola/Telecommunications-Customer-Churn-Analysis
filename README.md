# Telecommunications-Customer-Churn-Analysis

## 1. Project Overview

Customer churn is one of the major challenges facing telecommunications companies. Losing existing customers can negatively affect recurring revenue, customer lifetime value, and long-term business growth.

This project explores customer churn patterns within a telecommunications company to identify customer characteristics, subscription behaviours, and service-related factors associated with customer attrition.

Using Exploratory Data Analysis (EDA), Python, Pandas, Matplotlib, and Seaborn, the analysis investigates customer demographics, account information, subscribed services, and billing behaviour to uncover patterns that can support data-driven customer retention strategies.

The ultimate goal is to translate customer data into actionable business insights that can help the company understand why customers leave and where retention efforts should be prioritised.

## 2. Business Understanding and Overview

### Business Problem

The telecommunications company is experiencing customer attrition and needs to understand the factors associated with customers discontinuing their subscriptions.

Without sufficient insight into customer behaviour, the company may struggle to identify customers at risk of leaving, understand the reasons behind customer attrition, and develop effective retention strategies.

### Business Objectives

The objectives of this analysis are to:

- Determine the overall customer churn rate.
- Understand the distribution of customers who churned and those who remained.
- Identify customer demographics associated with churn.
- Investigate the relationship between contract types and customer retention.
- Examine how tenure and monthly charges relate to customer churn.
- Identify service subscriptions and payment methods associated with higher churn.
- Generate actionable business recommendations to improve customer retention.

### Key Business Questions

1. What percentage of customers discontinue their subscriptions?
2. Which customer groups are more likely to churn?
3. Does contract type influence customer retention?
4. Are customers paying higher monthly charges more likely to leave?
5. Does customer tenure influence churn behaviour?
6. Which internet services and additional subscriptions are associated with higher churn?
7. Are certain payment methods associated with higher customer attrition?

## 3. Dataset Description

The dataset contains 7,043 customer records and 21 variables covering customer demographics, account information, telecommunications services, billing information, and customer churn status.

**Dataset:** Customer-Churn.csv

### Variable Categories

| Category | Variables |
|---|---|
| Customer identification | customerID |
| Demographics | gender, SeniorCitizen, Partner, Dependents |
| Account information | tenure, Contract, PaperlessBilling, PaymentMethod |
| Services | PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies |
| Financial information | MonthlyCharges, TotalCharges |
| Target variable | Churn |

### Target Variable

The target variable is `Churn`, which indicates whether a customer discontinued their subscription.

- Yes: Customer discontinued their subscription.
- No: Customer remained with the company.

## 4. Data Understanding and Exploration

### 4.1 Target Variable Analysis

The dataset contains the following customer distribution:

| Churn Status | Number of Customers | Percentage |
|---|---:|---:|
| Retained (No) | 5,174 | 73.46% |
| Churned (Yes) | 1,869 | 26.54% |
| Total | 7,043 | 100% |

**Key Findings:**

- Approximately 26.54% of customers discontinued their subscriptions.
- Approximately 73.46% remained with the company.
- The target variable is moderately imbalanced, with retained customers representing the majority of observations.

**Business Insight:**

A churn rate of 26.54% indicates a considerable customer retention challenge. The company should investigate the characteristics of customers who leave and identify opportunities for targeted retention strategies.

### 4.2 Missing Data and Data Quality Assessment

An initial missing-value assessment returned no conventional null values across the dataset.

However, further investigation identified 11 blank entries in the `TotalCharges` column. These values were stored as whitespace rather than conventional null values.

**Findings:**

- No conventional null values were detected during the initial assessment.
- Eleven blank entries were identified in `TotalCharges`.
- All 11 records had a tenure of zero months.
- All 11 customers had a churn status of No.

**Data Cleaning Considerations:**

- Convert whitespace-only entries into null values.
- Convert `TotalCharges` from an object/string data type to a numerical data type.
- Investigate the affected records before deciding how to handle them.
- Retain the records where appropriate, documenting any assumptions used.

These observations suggest that the missing total charges may be associated with newly registered customers who have not yet accumulated subscription charges.

### 4.3 Initial Intuition from the Data

An initial examination of the dataset suggested several possible relationships worth investigating.

| Variable | Initial Hypothesis |
|---|---|
| Tenure | Customers with shorter relationships may be more likely to churn. |
| Contract | Month-to-month customers may have higher churn rates. |
| MonthlyCharges | Higher subscription costs may be associated with customer attrition. |
| InternetService | Churn patterns may differ across internet service categories. |
| TechSupport | Customers without technical support may demonstrate higher churn. |
| OnlineSecurity | Additional service subscriptions may be associated with retention. |
| PaymentMethod | Certain payment methods may be associated with higher churn. |
| SeniorCitizen | Churn behaviour may differ across age-related customer groups. |

These hypotheses were investigated further through univariate and bivariate analysis.

## 5. Univariate Analysis

Univariate analysis was conducted to understand individual variable distributions, identify dominant customer characteristics, and examine the numerical properties of the dataset.

### 5.1 Numerical Variables

The primary numerical variables examined were:

- Tenure
- MonthlyCharges
- TotalCharges

| Variable | Mean | Median | Minimum | Maximum |
|---|---:|---:|---:|---:|
| Tenure | 32.37 | 29 | 0 | 72 |
| MonthlyCharges | 64.76 | 70.35 | 18.25 | 118.75 |
| TotalCharges | 2,283.30 | 1,397.48 | 18.80 | 8,684.80 |

*TotalCharges statistics exclude the 11 blank entries.*

**Key Observations:**

- Average customer tenure was approximately 32 months.
- Average monthly charges were approximately 64.76.
- The mean TotalCharges was higher than the median, suggesting a right-skewed distribution.
- Customer tenure ranged from newly registered customers to customers with 72 months of service.

### 5.2 Categorical Variables

The categorical variables were examined to understand customer demographics, account preferences, and service subscriptions.

Some notable distributions included:

| Variable | Dominant Category | Percentage |
|---|---|---:|
| Gender | Male | 50.5% |
| SeniorCitizen | Non-senior | 83.8% |
| Partner | No | 51.7% |
| Dependents | No | 70.0% |
| InternetService | Fiber optic | 44.0% |
| Contract | Month-to-month | 55.0% |
| PaperlessBilling | Yes | 59.2% |
| PaymentMethod | Electronic check | 33.6% |

**Key Observations:**

- The customer population was relatively balanced in terms of gender.
- Most customers were not classified as senior citizens.
- A majority of customers did not have dependents.
- Fiber optic was the most common internet service.
- More than half of the customers operated on month-to-month contracts.
- Electronic check was the most frequently used payment method.

The high proportion of month-to-month subscribers and electronic check users provided useful starting points for investigating potential churn patterns.

## 6. Bivariate Analysis

Bivariate analysis was conducted to examine the relationship between customer churn and other demographic, account, service, and financial variables.

The analysis focused on comparing churn rates across different customer groups.

### 6.1 Demographics and Churn

#### Gender vs Churn

| Gender | Churn Rate |
|---|---:|
| Female | 26.92% |
| Male | 26.16% |

**Finding:** Churn rates were almost identical between male and female customers.

**Interpretation:** Gender does not appear to be a particularly strong differentiating factor in customer churn.

#### SeniorCitizen vs Churn

| Customer Category | Churn Rate |
|---|---:|
| Non-senior citizens | 23.61% |
| Senior citizens | 41.68% |

**Finding:** Senior citizens demonstrated a considerably higher churn rate than non-senior customers.

**Business Insight:** The company could investigate whether affordability, service accessibility, or customer support requirements contribute to this difference.

#### Partner and Dependents vs Churn

| Customer Characteristic | Churn Rate |
|---|---:|
| No partner | 32.96% |
| Has partner | 19.66% |
| No dependents | 31.28% |
| Has dependents | 15.45% |

**Finding:** Customers without partners and dependents demonstrated higher churn rates.

**Interpretation:** Household characteristics may be associated with customer retention and switching behaviour.

### 6.2 Account Information and Churn

#### Contract Type vs Churn

| Contract Type | Customers | Churn Rate |
|---|---:|---:|
| Month-to-month | 3,875 | 42.71% |
| One year | 1,473 | 11.27% |
| Two year | 1,695 | 2.83% |

**Key Findings:**

- Month-to-month customers had the highest churn rate.
- One-year contract customers demonstrated considerably lower churn.
- Two-year contract customers had the lowest churn rate.

**Business Insight:**

The company could investigate incentives that encourage month-to-month customers to transition to longer-term contracts.

#### Payment Method vs Churn

| Payment Method | Churn Rate |
|---|---:|
| Electronic check | 45.29% |
| Mailed check | 19.11% |
| Bank transfer (automatic) | 16.71% |
| Credit card (automatic) | 15.24% |

**Key Findings:**

Electronic check users demonstrated the highest churn rate, while customers using automatic credit card payments had the lowest.

**Business Insight:**

The company could explore ways to encourage automatic payment adoption through convenient payment options and customer incentives.

#### Paperless Billing vs Churn

| Paperless Billing | Churn Rate |
|---|---:|
| Yes | 33.57% |
| No | 16.33% |

**Finding:** Customers enrolled in paperless billing demonstrated a higher churn rate.

This relationship may reflect differences in customer segments, contract types, or payment behaviour rather than the direct influence of paperless billing.

### 6.3 Services and Churn

#### Internet Service vs Churn

| Internet Service | Churn Rate |
|---|---:|
| Fiber optic | 41.89% |
| DSL | 18.96% |
| No internet service | 7.40% |

**Key Findings:**

- Fiber optic customers demonstrated the highest churn rate.
- DSL customers had a considerably lower churn rate.
- Customers without internet service demonstrated the lowest churn rate.

**Business Insight:**

The company should investigate customer satisfaction, pricing, service quality, and technical complaints among fiber optic subscribers.

#### Additional Services vs Churn

| Service | Without Service | With Service |
|---|---:|---:|
| Online Security | 41.77% | 14.61% |
| Online Backup | 39.93% | 21.53% |
| Device Protection | 39.13% | 22.50% |
| Tech Support | 41.64% | 15.17% |

*Comparisons exclude customers without internet service.*

**Key Findings:**

- Customers without online security demonstrated higher churn.
- Customers without technical support also had higher churn.
- Customers subscribed to online backup and device protection demonstrated lower churn rates.

**Business Insight:**

Additional service subscriptions may increase perceived customer value and strengthen customer relationships. The company could investigate service bundles and targeted subscription offers.

### 6.4 Numerical Variables and Churn

#### Tenure vs Churn

| Churn Status | Average Tenure | Median Tenure |
|---|---:|---:|
| Retained | 37.57 months | 38 months |
| Churned | 17.98 months | 10 months |

**Finding:**

Customers who churned had substantially shorter relationships with the company than customers who remained.

Further examination of tenure groups revealed:

| Tenure Group | Churn Rate |
|---|---:|
| 0–12 months | 47.44% |
| 13–24 months | 28.71% |
| 25–48 months | 20.39% |
| 49–72 months | 9.51% |

**Business Insight:**

Customer churn is concentrated among customers with shorter tenure. This highlights the importance of early customer engagement, onboarding, and proactive support.

#### MonthlyCharges vs Churn

| Churn Status | Average Monthly Charges |
|---|---:|
| Retained | 61.27 |
| Churned | 74.44 |

**Finding:**

Customers who churned paid approximately 13.17 more in average monthly charges than customers who remained.

**Business Insight:**

Higher subscription costs may be associated with customer attrition. The company should investigate pricing structures, customer satisfaction, and perceived service value.

#### TotalCharges vs Churn

| Churn Status | Average Total Charges | Median Total Charges |
|---|---:|---:|
| Retained | 2,555.34 | 1,683.60 |
| Churned | 1,531.80 | 703.55 |

**Finding:**

Customers who churned accumulated lower total charges than retained customers.

**Interpretation:**

This finding is consistent with the shorter average tenure among churned customers. Customers who remain subscribed for longer periods naturally accumulate higher total charges.

Therefore, TotalCharges should not be interpreted independently as a cause of customer churn.

## 7. Summary of Key Findings

The exploratory analysis identified several important patterns associated with customer attrition.

| Variable | Key Finding |
|---|---|
| Contract | Month-to-month customers had 42.71% churn. |
| Tenure | Customers with 0–12 months tenure had 47.44% churn. |
| Payment Method | Electronic check users had 45.29% churn. |
| Internet Service | Fiber optic customers had 41.89% churn. |
| SeniorCitizen | Senior citizens had 41.68% churn. |
| TechSupport | Customers without technical support had 41.64% churn. |
| OnlineSecurity | Customers without online security had 41.77% churn. |
| MonthlyCharges | Churned customers paid higher average monthly charges. |

### Major Business Insights

**1. Early Customer Retention**

Customers with shorter tenure demonstrated substantially higher churn rates. Retention initiatives should prioritise the first year of the customer lifecycle.

**2. Contract Duration**

Month-to-month subscribers demonstrated considerably higher churn than customers on one-year and two-year contracts.

**3. Pricing and Customer Value**

Customers who churned had higher average monthly charges. The company should investigate whether subscription prices align with perceived customer value.

**4. Service Quality and Customer Support**

Fiber optic subscribers and customers without technical support or online security demonstrated higher churn rates.

**5. Payment Behaviour**

Electronic check users had significantly higher churn rates than customers using automatic payment methods.

## 8. Business Recommendations

Based on the findings, the following recommendations are proposed:

| Identified Pattern | Recommended Action |
|---|---|
| High churn among new customers | Introduce structured onboarding and early engagement programmes. |
| High churn among month-to-month subscribers | Develop incentives for longer-term contract adoption. |
| High churn among electronic check users | Encourage automatic payment adoption. |
| High churn among fiber optic customers | Investigate service quality, pricing, and customer complaints. |
| High churn among customers without technical support | Promote accessible technical support services. |
| High churn among customers without online security | Explore targeted security service bundles. |
| Higher churn among customers with high monthly charges | Review pricing and perceived service value. |
| Higher churn among senior citizens | Investigate tailored customer support and accessibility initiatives. |

These recommendations should be tested through customer feedback, further analysis, and controlled retention initiatives.

## 9. Limitations of the Analysis

Although the analysis provides useful insights, several limitations should be acknowledged:

- The analysis identifies associations rather than establishing causation.
- The dataset represents a snapshot of customer information and does not provide a complete history of customer interactions.
- Customer satisfaction, complaints, and service quality measurements are not directly available.
- Some relationships may be influenced by other variables, such as contract type and tenure.
- The analysis is based on one telecommunications customer dataset and may not generalise to every telecommunications market.

Further statistical testing and predictive modelling could help investigate the strength and significance of the identified relationships.

## 10. Tools and Technologies

The following tools and technologies were used or are relevant to this project:

| Tool | Purpose |
|---|---|
| Python | Data analysis and manipulation |
| Pandas | Data cleaning and transformation |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Jupyter Notebook | Interactive analysis |
| GitHub | Project documentation and version control |
| Power BI | Potential interactive dashboard development |

## 11. Future Improvements

Potential extensions of this project include:

- Developing an interactive Power BI dashboard.
- Conducting statistical significance testing.
- Performing multivariate analysis to investigate interacting churn factors.
- Building a logistic regression model to predict customer churn.
- Comparing classification algorithms such as decision trees and random forests.
- Evaluating models using precision, recall, F1-score, ROC-AUC, and confusion matrices.
- Developing customer segmentation strategies for targeted retention campaigns.

## 12. Conclusion

This project explored customer churn within a telecommunications company using exploratory data analysis.

The findings revealed that churn is particularly prevalent among customers with shorter tenure, month-to-month contracts, electronic check payment methods, and fiber optic internet subscriptions.

The analysis also highlighted relationships between customer retention and additional service subscriptions, contract duration, and monthly charges.

These insights provide a foundation for developing targeted customer retention strategies and further predictive analytics.

Ultimately, the project demonstrates how exploratory data analysis can transform raw customer information into meaningful business insights that support data-driven decision-making.

---

**Project Category:** Data Analytics | Exploratory Data Analysis | Customer Churn

**Author:** [Your Name]

**Dataset:** Customer-Churn.csv
