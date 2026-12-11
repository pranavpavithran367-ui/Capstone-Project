Why Do Patients Miss Their Appointments?

A data analytics project exploring 110,000+ medical appointments to find out who misses their appointments (no-shows) and what might help clinics reduce them.

Built with Python, pandas, matplotlib and seaborn in a Jupyter Notebook.

📌 What this project is about

Every missed appointment is a wasted slot, and it also delays care for someone else who could have used it. In this dataset, about 1 in 5 appointments is missed.

I wanted to answer a few simple questions:

How many appointments are missed?
Does waiting longer for an appointment make people less likely to turn up?
Do SMS reminders actually help?
Which groups of patients miss appointments the most?
Do the neighbourhood or the day of the week make a difference?
🔎 What I found
#	Finding
1	20.2% of appointments are missed (22,314 out of 110,521).
2	Waiting time is the biggest factor. Same-day appointments are missed only 4.7% of the time, but appointments booked 15+ days ahead are missed about 33% of the time.
3	SMS reminders seem to help. At first glance, people who got an SMS missed more appointments (27.6% vs 16.7%). But SMS is only sent for appointments booked 3+ days ahead, which are riskier anyway. Comparing like with like, people who got an SMS missed fewer appointments at every waiting time. This is a good example of Simpson's paradox.
4	Teenagers (26.6%) and young adults (24.0%) miss the most. Patients aged 65+ are the most reliable (15.5%). Gender makes almost no difference.
5	Hypertension and diabetes look protective, but only because those patients are older. Once age is taken into account, the gap disappears.
6	Patients on the welfare scholarship programme miss slightly more (23.7% vs 19.8%).
7	Neighbourhood matters. Among the larger neighbourhoods, no-show rates range from about 16% to 29%.
8	Day of the week and date make very little difference.
9	618 possible double bookings were found, and they were missed far more often (34.6% vs 20.1%).

These are associations, not proof of cause. For example, a proper experiment would be needed to prove that SMS reminders reduce no-shows.

🧹 How the data was cleaned

The raw file was checked for missing values, duplicates and errors:

Missing values: none found.
Duplicates: no exact duplicates. 618 rows that look like double bookings were flagged rather than deleted.
Errors: 5 appointments were dated before they were booked, which is impossible, so they were removed (saved separately).
Unusual ages: 7 patients aged over 100 were flagged and kept.
Patient IDs: most IDs had been saved in scientific notation (e.g. 5.23716E+12), which cut off digits. I wrote them out as plain numbers and flagged the affected rows. The lost digits can't be recovered, so I didn't use patient IDs to count unique patients.
Tidying: fixed column names (Hipertension → Hypertension, Handcap → Handicap), converted dates, and added helpful columns like lead time, age group and a 1/0 no-show flag.

Full details are in the notebook and in the cleaning report.

📂 What's in this repository
File	What it is
Healthcare_NoShow_Analysis.ipynb	The main notebook: cleaning, analysis, 15 charts and insights
Healthcare.csv	The original raw dataset
Healthcare_cleaned.csv	The cleaned dataset (created by the notebook)
Healthcare_removed_rows.csv	The 5 rows removed during cleaning
clean_healthcare.py	The cleaning steps as a standalone Python script
Healthcare_Data_Cleaning_Report.docx	A short written report on the cleaning
▶️ How to run it
Download or clone this repository.
Make sure you have Python and these libraries:
pip install pandas numpy matplotlib seaborn scipy notebook
Keep Healthcare.csv in the same folder as the notebook.
Start Jupyter and open the notebook:
jupyter notebook
Choose Kernel → Restart & Run All.

You can also run just the cleaning step from the command line:

python clean_healthcare.py Healthcare.csv output_folder

Using Google Colab? Upload the notebook, then upload Healthcare.csv using the folder icon on the left, and run all cells.

🛠️ Tools used
Python (pandas, NumPy)
matplotlib & seaborn for visualisations
SciPy for statistical tests (chi-square, Mann-Whitney U)
Jupyter Notebook
💡 Ideas for clinics (based on the findings)
Send an extra reminder, or ask for confirmation, for appointments booked more than two weeks ahead.
Keep SMS reminders, and consider sending them for shorter-notice bookings too.
Focus reminders on teenagers and young adults.
Look into barriers like transport and opening hours in the neighbourhoods with the highest no-show rates.
Watch out for double bookings.
⚠️ Limitations
The data covers only about 6 weeks (April to June 2016) in one area, so seasonal patterns can't be checked.
Patient IDs were damaged in the file, so all results are at appointment level, not patient level.
Some unusual values (such as ages over 100) couldn't be checked against a source.
🚀 What I'd do next

Build a simple prediction model (for example logistic regression) using waiting time, age, SMS and neighbourhood to estimate which appointments are most likely to be missed.

📊 Dataset

Medical Appointment No Shows, from Kaggle: [add the link to the dataset here]
