Manchester City 2026/27 — Performance Intelligence
Football Analytics | Performance Analysis | Tactical Insights | Feature Correlation | Predictive Modelling
1. Project Overview
This project delivers a data-driven performance analysis of Manchester City during the 2026/27 season.
The objective is to transform match-level and player-level data into actionable football intelligence by examining team performance, attacking and defensive efficiency, tactical weaknesses, player contributions, feature relationships, and predictive modelling.
The project combines Python-based data analysis, statistical methods, machine learning, and interactive Power BI reporting to demonstrate how football data can support performance evaluation and evidence-based decision-making.
2. Project Objectives
•	Evaluate Manchester City's overall match performance.
•	Compare home and away performance.
•	Analyse attacking and defensive consistency.
•	Identify tactical weaknesses and performance patterns.
•	Evaluate individual player contributions.
•	Investigate correlations between numerical performance indicators.
•	Develop predictive models for goals scored and conceded.
•	Present findings through visualisations and an interactive Power BI dashboard.
3. Project Structure
ManCity-2026-27-Performance-Intelligence/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── data_inspection.ipynb
│   ├── 04_player_performance.ipynb
│   ├── 05_tactical_weakness_analysis.ipynb
│   └── 06_predictive_analytics.ipynb
│
├── power_bi/
│   └── Manchester_City_2026_27_Performance_Intelligence.pbix
│
├── reports/
│   ├── Manchester_City_2026_27_Executive_Report.docx
│   ├── Manchester_City_2026_27_Performance_Intelligence.pdf
│   └── player_performance_summary.md
│
└── visuals/
4. Analytical Framework
4.1 Team Performance Analysis
Evaluation of:
•	Match results and points accumulation.
•	Goals scored and conceded.
•	Home vs. away performance.
•	Possession patterns.
•	Attacking and defensive consistency.
•	Performance against different opposition formations.
4.2 Player Performance Analysis
Individual player evaluation using:
•	Goals and assists.
•	Expected goals (xG).
•	Shooting accuracy.
•	Chances created.
•	Chances created per 90 minutes.
•	Defensive contributions per 90 minutes.
•	Accurate passes and passing success percentage.
4.3 Tactical Weakness Analysis
Identification of performance limitations through:
•	Defensive vulnerability.
•	Goal concession patterns.
•	Finishing efficiency.
•	Shot accuracy.
•	Relationship between possession and attacking output.
•	Defensive contribution and passing volume.
4.4 Feature Correlation Analysis
Statistical investigation of relationships between numerical performance indicators.
Key relationships examined include:
•	Possession vs. Goals Scored.
•	Possession vs. Goal Difference.
•	Defensive Contribution vs. Passing Volume.
•	Shot Accuracy vs. Finishing Performance.
•	Passing Performance vs. Defensive Contribution.
Correlation analysis is used to identify statistical relationships, not to establish causation.
4.5 Predictive Analytics
Machine learning models were developed to estimate:
•	Goals Scored (GF).
•	Goals Conceded (GA).
Model evaluation includes:
•	Baseline Model.
•	Linear Regression.
•	Feature selection and reduced-feature modelling.
•	Mean Absolute Error (MAE).
•	Root Mean Squared Error (RMSE).
5. Key Findings
Based on the analysed match dataset:
Performance Indicator	Result
Matches Played	11
Wins	7
Draws	1
Losses	3
Goals Scored	22
Goals Conceded	14
Points	22
Average Possession	64.82%
Points Per Match	2.00
Selected Player Insights
•	Erling Haaland: 9 goals from 979 minutes, accounting for approximately 40.9% of team goals.
•	Rayan Cherki: 5 goals and 2 assists, with strong creative involvement.
•	Antoine Semenyo: 2 goals and 3 assists.
•	Phil Foden: Finishing performance below expected output in the analysed sample.
Tactical Insights
•	Defensive vulnerability was identified, with Manchester City conceding two or more goals in 4 of 11 matches.
•	All three defeats involved scoring one goal or fewer.
•	Higher-possession matches showed stronger results in this sample, although possession alone does not explain attacking output.
6. Predictive Model Evaluation
Selected model results:
Target	Model	MAE	RMSE
Goals Scored	Linear Regression (3 Features)	0.746	0.849
Goals Conceded	Baseline	0.941	1.094
The reduced-feature model improved the estimation of goals scored compared with the tested baseline and nine-feature alternatives.
These results should be interpreted cautiously because the available match sample is limited.
7. Power BI Dashboard
An interactive Power BI report was developed to communicate key performance indicators, match trends, player statistics, tactical findings, and predictive model evaluation.
Dashboard file:
power_bi/Manchester_City_2026_27_Performance_Intelligence.pbix
8. Tools & Technologies
•	Python
•	Pandas
•	NumPy
•	Matplotlib
•	Seaborn
•	Scikit-learn
•	Jupyter Notebook
•	Power BI
•	Microsoft Excel
•	Statistical Analysis
•	Machine Learning
•	Data Visualisation
9. Project Deliverables
•	Structured raw and processed datasets.
•	Reproducible Jupyter Notebooks.
•	Team and player performance analysis.
•	Tactical weakness assessment.
•	Feature correlation analysis.
•	Predictive modelling and model comparison.
•	Interactive Power BI dashboard.
•	Executive report in PDF and Word formats.
•	Supporting analytical visualisations.
10. Project Purpose
This project was developed as part of my football analytics portfolio, with a focus on applying data science and performance intelligence methods to professional football.
My goal is to demonstrate how structured data analysis can help coaches, analysts, and performance departments better understand team performance, identify areas for improvement, and support evidence-based decisions.
________________________________________
Disclaimer: This is an independent analytical portfolio project and is not affiliated with or endorsed by Manchester City Football Club or City Football Group.

