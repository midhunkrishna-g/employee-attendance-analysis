# Workforce & Employee Attendance Analysis

A practice project analysing employee attendance, lateness, overtime and salary using **Python, Pandas, Google Colab and Power BI**.

## Objective
- Validate the records and flag missing information
- Understand the workforce by department, location, employment type and status
- Find the departments, locations and months with high absenteeism and lateness
- Compare overtime and salary to spot workload imbalances
- Give HR clear recommendations and a Power BI view for monitoring

## Dataset and Cleaning
- 1,530 raw records reduced to **1,500** after removing 30 duplicate rows
- 16 columns: department, location, employment type, attendance status, late minutes, overtime, salary and more
- Standardised text, converted dates and numbers, filled numeric gaps with the median, and marked missing categories as Unknown
- 48 records with missing values were flagged, not deleted (1,452 clean records)

## Key Findings
- Present rate is 41.53%, and absenteeism is 16.13%
- Sales has the lowest Present rate (32.04%), the highest absenteeism (22.33%) and the highest total overtime (834 hours)
- Chennai has the highest absenteeism by location (17.32%)
- Average lateness is 6.77 minutes, and lateness is not concentrated in individual employees
- Finance has the highest average salary (₹57,532.33)
- Contract is the largest employment type (26.43%)

## Recommendations
1. Review workload and staffing in Sales, Operations and HR
2. Monitor employees with unusually high overtime
3. Track attendance, absenteeism and overtime monthly by department and location
4. Keep data-quality checks before recurring HR reports

## Files
- `Employee_Attendance_Dashboard.pbix`: Power BI dashboard
- `Employee_Attendance_Final_Cleaned.csv`: cleaned dataset
- `Workforce_Employee_Attendance_Analysis_Revised.pptx`: full presentation
- `screenshots/`: dashboard previews

## Tools
Python, Pandas, Google Colab, Power BI

## Author
Midhun Krishna G | [LinkedIn](https://linkedin.com/in/midhunkrishna-g)
