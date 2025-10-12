# 📊 Churn Analytics System

## Overview
This project explores why customers stop using telecom services — a problem known as **customer churn**.  
By studying customer data such as contract type, tenure, and demographics, we identify which factors make customers more likely to leave, and how companies can prevent it.

The goal of this project is to help telecom providers reduce churn, improve customer satisfaction, and make smarter business decisions using data.

---

## Objectives
- Find out which types of customers are most likely to churn.  
- Understand how contract types, service quality, and tenure affect loyalty.  
- Visualize the patterns and relationships in the data.  
- Suggest data-based actions to help retain customers.

---

## Tools & Technologies
| Category | Tools |
|-----------|--------|
| Programming | Python 3 |
| Libraries | Pandas, NumPy, Matplotlib, Seaborn |
| Environment | Jupyter Notebook |

---

## Dataset
**File Name:** `Customer_churn.csv`  

This dataset contains customer details from a telecom company, including personal info, services used, and whether they left the company or not.

**Important Columns:**
- `gender` – Male or Female  
- `SeniorCitizen` – Indicates if the customer is a senior  
- `tenure` – How long the customer has stayed  
- `InternetService` – Type of internet service (DSL, Fiber, None)  
- `Contract` – Contract type (Month-to-month, One year, Two year)  
- `PaymentMethod` – How the customer pays  
- `TotalCharges` – Total money charged  
- `Churn` – Whether the customer left (Yes/No)

---

## Approach

### Step 1: Data Cleaning
- Fixed missing or blank values in `TotalCharges`.  
- Changed data types to make analysis easier.  
- Simplified some columns for better readability (for example, converting “0/1” to “Yes/No”).

### Step 2: Data Analysis
- Studied how churn varies with age, tenure, and contract type.  
- Used graphs to visualize customer behavior.  
- Found relationships between churn and other variables.

### Step 3: Insights
- Around **27.5% of customers** stopped using the service.  
- **Senior citizens** and **month-to-month contract** customers had the highest churn rate.  
- Customers who stayed longer (higher tenure) were much less likely to leave.

---

## Results & Recommendations
- Offer loyalty rewards to long-term customers.  
- Provide better retention offers for customers on month-to-month contracts.  
- Improve customer support and service reliability, especially for senior citizens and fiber optic users.

---

## Future Improvements
- Add a **machine learning model** to predict which customers might leave next.  
- Build a **Streamlit or Power BI dashboard** for real-time churn tracking.  
- Connect insights to a **CRM system** for automatic churn alerts.

---

## Author
**Dolly Verma**  
📧 dv235321@gmail.com  
https://www.linkedin.com/in/dollyverma11

💼 Data Analyst / Data Scientist  

---

⭐ If you found this project useful, don’t forget to star it on GitHub!
