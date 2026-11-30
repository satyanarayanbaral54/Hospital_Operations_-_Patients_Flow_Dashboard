# Hospital_Operations_-_Patients_Flow_Dashboard
Hospital Management Dashboard

For our Data Analytics Using Tableau course at Centurion University, our team of five built a Hospital Operations & Patient Flow Dashboard. The goal was to help hospital managers see where beds, staff and patient demand don't match.

📂 The data we used
We worked with 4 CSV files covering all 52 weeks of 2025 and 4 services (Emergency, General Medicine, ICU and Surgery):

Weekly service data: 208 rows (beds, requests, admissions, refusals, satisfaction, staff morale, events such as flu, strikes and donation drives)
Patient records: 1,000 rows (age, arrival and departure dates, length of stay, satisfaction)
Staff headcount: 12 rows (doctors, nurses and nursing assistants per service)
Staff attendance: 126 rows

That is 1,346 rows and 28 fields in total.

🛠 What we did and how

Cleaned the data and fixed a naming problem: one file wrote "ICU" while the others wrote "icu". We solved it with a calculated field so all four files could be combined.
Built 21 worksheets: 8 KPI cards and 13 charts and tables.
Wrote 17 calculated fields and 3 parameters, for example Refusal Rate, Occupancy %, Admissions per Staff and Age Group.
Used treemaps, a heatmap, dual-axis charts, a donut, bubble and scatter charts.
Added a Department filter so choosing Emergency, ICU, Surgery or General Medicine updates the entire dashboard.
Put everything into one dashboard on a fixed layout, and wrote a 26-page project report with 16 figures.

📊 What we found

Patients requested admission 13,493 times, but only 5,851 could be admitted. That means a 56.6% refusal rate at 92.7% bed occupancy.
Emergency received 45.9% of all requests but made up only 20.3% of admissions, and 80.9% of its requests were refused.
Flu weeks nearly tripled demand (161 requests per week against 56 in normal weeks).
Strike weeks pulled staff morale down by about 19 points (53.7 against 73.1).
Average staff attendance was only 60%, and it was low in every role and service, so it looks like a hospital-wide issue.
Average length of stay is about 7.4 days, and patients aged 65+ are the largest group (28.7%).

💡 What we learned
The biggest problem is not a shortage of data but a shortage of capacity at the right place and time. A dashboard that lets managers filter by department makes this visible quickly. We also learned how much clean data preparation matters before any chart is built.

A big thank you to our supervisor Mr. Tanmay Kumar Panda for his guidance.

