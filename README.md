Insurance Data Analysis and Claim Incident Analysis

Overview
This Power BI project focuses on analyzing insurance data and claim incidents. The dataset used for a
analysis consists of 1000 individual claims, with the primary goal to present Insurance and incident information. The dataset includes 40 different attributes that describe each claim, categorized into four main categories: the insured person, their policy details, incident description, and characteristics of the involved car.


Project Goals
The main objectives of this Power BI project are as follows:
1.	Analyze the frequency and distribution of fraudulent claims in the dataset.
2.	Identify patterns or factors that may indicate a higher likelihood of fraud in insurance claims.
3.	Explore the relationship between different attributes and the likelihood of fraud.
4.	Visualize the characteristics of insured persons, policy details, and incident descriptions.
5.	Provide insights into claim amounts and the distribution of claims across different categories.
6.	Identify trends or patterns in the time and location of incidents.

Data Analysis and Visualization

Using the Power BI tool, this project offers a variety of interactive visualizations and dashboards. Some of the visualizations and analyses that can be included are:
•	Bar charts to display the distribution of occupation and education level by number of claims and its claim amount.
•	Pie charts to display the distribution of number of claims and its amount.
•	Line charts to explore the relationship between Age and the number of claims.
•	Time series charts to analyze the frequency and trends of incidents over time.
•	Gauges to present claim amounts and the distribution of claims by various categories.


Dataset Columns

The dataset used in this Power BI project contains the following columns:
•	months_as_customer: Number of months the person has been a customer with the insurance company
•	age: Age of the insured person
•	policy_number: Unique identifier for each insurance policy
•	policy_bind_date: Date when the policy was bound
•	policy_state: State in which the policy was issued
•	policy_csl: Coverage limit of the policy in the form of combined single limits
•	policy_deductable: Deductible amount specified in the policy
•	policy_annual_premium: Annual premium amount for the policy
•	umbrella_limit: Coverage limit provided by an umbrella policy
•	insured_zip: ZIP code of the insured person
•	insured_sex: Gender of the insured person
•	insured_education_level: Education level of the insured person
•	insured_occupation: Occupation of the insured person
•	insured_hobbies: Hobbies of the insured person
•	insured_relationship: Relationship of the insured person with the policyholder
•	capital-gains: Capital gains associated with the incident
•	capital-loss: Capital losses associated with the incident
•	incident_date: Date of the incident
•	incident_type: Type of incident (e.g., single vehicle collision, multi-vehicle collision)
•	collision_type: Type of collision in the incident
•	incident_severity: Severity of the incident
•	authorities_contacted: Authorities contacted after the incident
•	incident_state: State in which the incident occurred
•	incident_city: City in which the incident occurred
•	incident_location: Location of the incident
•	incident_hour_of_the_day: Hour of the day when the incident occurred
•	number_of_vehicles_involved: Number of vehicles involved in the incident
•	property_damage: Whether property damage occurred during the incident
•	bodily_injuries: Number of bodily injuries in the incident
•	witnesses: Number of witnesses present during the incident
•	police_report_available: Whether a police report is available for the incident
•	total_claim_amount: Total claim amount associated with the incident
•	injury_claim: Claim amount for injuries
•	property_claim: Claim amount for property damage
•	vehicle_claim: Claim amount for vehicle damage
•	auto_make: Make of the involved vehicle
•	auto_model: Model of the involved vehicle
•	auto_year: Year of the involved vehicle
•	fraud_reported: Whether the claim is reported as fraudulent (1) or not (0)


Insurance Claim Data Analysis – Executive Summary

Overview

•	Total Claims Analyzed: 1,000
•	Total Claim Amount: 52.8M
o	Vehicle Claims: 37.9M (72%)
o	Property Claims: 7.4M
o	Injury Claims: 7.4M
•	Frauds Reported: 247 (≈ 25% of all claims)
•	Policies Covered: 1,000
________________________________________
Key Findings

1. Claim Patterns
•	Vehicle Age Impact: Incidents occur consistently across vehicle ages, with slightly higher frequency around 5, 10, 15, and 20 years.
•	Incident Timing:
o	Evening/Night (7 PM – 12 AM) shows the highest number of incidents.
o	Spikes at start (1st) and mid-month (10th, 20th).
•	Severity:
o	Minor Damage (35%) and Total Loss (28%) dominate incident severity distribution.
________________________________________
2. Demographic & Behavioral Insights
•	Age of Policyholders:
o	Highest claims from 30–45 age group, both in count and claim amount (~2.7M–2.9M).
o	Claim frequency reduces sharply after age 50.
•	Occupation Influence:
o	Machine Operators/Inspectors (93 claims) lead in claim count.
o	Other high-claim groups: Professional Specialty (85), Tech Support (78), Managerial roles (76).
•	Education Level Impact:
o	Highest claim amounts: High School (8.4M), JD (8.3M), MD (8.0M).
o	Lower amounts: PhD (6.9M), College (6.3M).
________________________________________
3. Geographic Trends
•	Top Claim States by Amount:
o	OH (18M), IL (18M), IN (16M).
•	Top Claim States by Count:
o	OH (352), IL (338), IN (310).
•	NC and VA also show high incident counts (~100 each).
________________________________________
Risk & Fraud Insights
•	Fraudulent Claims:
o	Nearly 1 in 4 claims are fraudulent (247 cases).
o	Indicates potential risk exposure and a strong need for fraud detection mechanisms.
________________________________________
Recommendations
1.	Fraud Detection Enhancement
o	Implement AI/ML-based fraud detection models to flag suspicious claims.
o	Prioritize audits in high-claim states (OH, IL, IN).
2.	Targeted Risk Control
o	Focus on vehicle safety campaigns for older vehicles (10–20 years).
o	Offer premium adjustments for high-risk occupations (e.g., machine operators).
3.	Customer Engagement
o	Educate policyholders (especially in the 30–45 age group) on safe driving practices.
o	Offer incentives for telematics adoption to monitor driving behavior.
4.	Geographic Focus
o	Strengthen underwriting policies in OH, IL, IN, VA, and NC, where claims are concentrated.
________________________________________
Conclusion :

The analysis highlights that vehicle-related claims dominate insurance payouts, with middle-aged policyholders, specific occupations, and certain states driving the majority of risk. Strengthening fraud detection, tailoring premium models, and targeting high-risk customer segments will significantly improve risk management and profitability.

