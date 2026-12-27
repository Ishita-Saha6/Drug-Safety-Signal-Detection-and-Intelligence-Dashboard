## Drug-Safety-Signal-Detection-and-Intelligence-Dashboard
An interactive drug safety analytics dashboard for adverse event monitoring and statistical signal screening using FDA openFDA data and Power BI.
Drug Safety Signal Detection and Intelligence Dashboard

## Project Overview
The Drug Safety Signal Detection and Intelligence Dashboard is an interactive data analytics project developed using Microsoft Power BI. It focuses on exploring adverse drug event reports obtained from the FDA openFDA database.
The dashboard presents drug safety information through key performance indicators, visual analysis, drug–reaction combinations and statistical screening methods to identify potential safety patterns.

## 1. Main Dashboard – Drug Safety Overview
Provides an overall summary of adverse drug event reports, including total reports, drug records, reaction records, serious and non-serious reports, frequently reported drugs and reporting trends.
<img width="1423" height="800" alt="Screenshot (1018)" src="https://github.com/user-attachments/assets/2acbb53a-5e93-44df-b1e7-53870a774746" />

## 2. Safety Signal Detection
Explores drug–reaction combinations and their reporting frequencies. It includes statistical screening measures such as Proportional Reporting Ratio (PRR) and Reporting Odds Ratio (ROR) to identify potential signals.
<img width="1433" height="798" alt="Screenshot (1019)" src="https://github.com/user-attachments/assets/6dce7519-0306-4f88-9c3b-2c1bc059e717" />

## 3. Signal Intelligence and Visual Analysis
Presents statistical patterns through a PRR vs ROR scatter plot, potential signal distribution and a drug–reaction heatmap.
<img width="1426" height="791" alt="Screenshot (1020)" src="https://github.com/user-attachments/assets/39423010-65b3-4fd0-b009-01b5a98f3d42" />

## 4. Detailed Signal Screening Results
Displays detailed drug–reaction combinations with their report counts, PRR values, ROR values and screening classifications.
<img width="1435" height="781" alt="Screenshot (1021)" src="https://github.com/user-attachments/assets/895cd2d9-6b50-44a5-8d35-24a77f8b0f64" />

## 5. Dataset Information
The project uses adverse drug event report data retrieved through the FDA openFDA Drug Adverse Event API. The retrieved data were processed and organised using Power Query for further analysis in Power BI.

## 6. Tools Used
- Microsoft Power BI Desktop – Dashboard development and data visualisation.
- Power Query – Data extraction, cleaning and transformation.
- DAX (Data Analysis Expressions) – Calculated columns, measures and statistical calculations.
- FDA openFDA API – Source of adverse drug event report data.
- GitHub – Project documentation and file hosting.

## 7. Statistical Methods
- Proportional Reporting Ratio (PRR) – Used for exploratory comparison of reporting proportions.
- Reporting Odds Ratio (ROR) – Used to explore disproportional reporting patterns.
- Drug–Reaction Screening – Used to classify combinations based on selected screening criteria.

## 8. Project Files
- "Drug_Safety_Signal_Dashboard.pbix" – Power BI dashboard file.
- "Drug_Safety_Project_Report.odt" – Project report.
- "01_Drug_Safety_Overview.png" – Main dashboard screenshot.
- "02_Safety_Signal_Detection.png" – Safety signal detection screenshot.
- "03_Signal_Intelligence.png" – Visual analysis screenshot.
- "04_Detailed_Screening_Results.png" – Detailed screening results screenshot.

## 9. Important Disclaimer
This project is developed for educational and analytical purposes only. The adverse event reports obtained from the FDA openFDA database are spontaneous reports and do not establish a confirmed causal relationship between a drug and a reported reaction. PRR and ROR are exploratory statistical screening measures and do not confirm actual drug risk or validated safety signals. The dashboard does not provide medical advice or replace professional pharmacovigilance assessment.

## 10. Learning Outcomes
- Gained practical experience in retrieving adverse drug event data using the FDA openFDA API.
- Learned data cleaning and transformation using Power Query.
- Developed an understanding of data modelling, relationships and DAX calculations.
- Applied PRR and ROR for exploratory drug safety signal screening.
- Improved skills in creating interactive dashboards and visualising data using Power BI.
- Gained knowledge of adverse drug reaction reporting and basic pharmacovigilance analysis.
