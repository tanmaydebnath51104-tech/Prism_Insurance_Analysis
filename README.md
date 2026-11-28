Prism Insurance Pvt. Ltd. Claims & Policy Performance Analysis

Power BI | Insurance Analytics | Claims, Premium and Retention

A Power BI dashboard and analyst report for Prism Insurance Pvt. Ltd., covering about 10,000 policies across five product lines. The project measures portfolio size, claim outcomes and policy status, then turns the findings into pricing, claims-handling and retention decisions.

Author: Tanmay Debnath

Table of Contents
Project Overview
Objectives
Dataset
Dashboard Features
Key Metrics
Key Findings
Data Quality Notes
Recommendations
Roadmap and KPI Targets
Tools & Skills
Repository Contents
How to Use
Future Work
Project Overview
Item	Detail
Company	Prism Insurance Pvt. Ltd.
Policy types	Auto, Health, Home, Life, Travel
Claim statuses	Settled, Pending, Rejected
Age groups	Young Adult, Adult, Elder
Records	10,004 rows (10,000 unique policies and customers)
Tool	Microsoft Power BI Desktop
Objectives
Measure portfolio size through premium, coverage and claim totals
Understand the mix of policy types, policy status and customer age groups
Assess claim outcomes (settled, pending, rejected) and the exposure behind them
Recommend practical decisions to improve profitability, service and retention
Dataset

Raw file: Prism_Insurance_RAW_Data.csv (13 columns)

Field	Description
PolicyNumber	Unique policy identifier
CustomerID	Customer identifier
Gender	Male / Female
Age	Customer age (18 to 87), grouped into Young Adult, Adult and Elder in Power BI
PolicyType	Auto, Health, Home, Life or Travel
PolicyStartDate / PolicyEndDate	Policy period (dd-mm-yyyy)
PremiumAmount	Premium for the policy
CoverageAmount	Sum assured
ClaimNumber	Claim identifier
ClaimDate	Date of claim (blank for rejected claims)
ClaimAmount	Claim amount (0 for rejected claims)
ClaimStatus	Settled, Pending or Rejected

Derived in Power BI: Age Group, Active/Inactive policy status, and Year / Quarter / Month / Day date hierarchies.

Dashboard Features

The dashboard (dark theme) contains:

Slicers: ClaimNumber, PolicyNumber, CustomerID
KPI cards: Premium Amount, Coverage Amount, Claim Amount
Gender cards: Female and Male customer counts
Premium Amount by PolicyType: bar chart
Count of Active/Inactive Policies: donut chart
Number of Claims by Claim Status: Rejected, Settled, Pending
Claim Amount by Age Group: area chart
Coverage by PolicyType and Claim Status: matrix table

A second page shows the detailed record table with all customer, policy and claim fields.

Key Metrics
Metric	Value
Total premium	5.98M
Total coverage	600.55M
Total claim amount	16.91M
Claims vs premium	2.83x
Claims vs coverage	2.8%
Active policies	5.82K (58%)
Inactive policies	4.19K (42%)
Claims rejected / settled / pending	4.4K / 3.4K / 2.3K
Average premium per policy	about 598
Average settled or pending claim	about 2,970

Currency is not labelled on the dashboard, so no currency symbol is assumed.

Key Findings
Claims outpace premium. Claim amounts (16.91M) are about 2.8 times premium collected (5.98M), so pricing and loss ratios need urgent review.
Nearly half of claims are rejected. About 44% of claims are rejected, 23% are pending and only about 34% are settled.
High inactivity. About 42% of policies are inactive, so retention is a major opportunity.
Travel concentration. Travel brings in 2.5M of 5.98M premium (about 42%), followed by Health (20%), Auto (17%), Life (12%) and Home (10%).
Claim cost by age. Adults account for 8.8M of claim value (52%), Elders 6.4M (38%) and Young Adults 1.7M (10%). Cost per customer should be checked before changing age-based pricing.
Uniform rejection pattern. Rejected coverage is 1.9 to 2.1 times pending coverage in every policy type, which points to a process-wide issue rather than one weak product.
Balanced customer base. Gender split is even (about 5K each), so inactivity is more likely product or service related than demographic.
Data Quality Notes
Issue	Detail	Remediation
Duplicate records	4 exact duplicate rows (10,004 rows vs 10,000 unique policies). Customer C1 shows a doubled age (146) and doubled amounts in the dashboard table because of this	Remove duplicate rows before loading
Blank claim dates	4,355 rows have no ClaimDate, which matches the number of rejected claims	Keep as blank or flag explicitly in the model
Date hierarchies	The two Year/Quarter/Month/Day hierarchies in the table follow the policy start and end dates, not the claim date (for example C10 starts 15-08-2023 and ends 15-08-2024, but its claim date is 31-10-2023)	Rename the hierarchies and add a separate claim-date hierarchy for claim trends
Comparison basis	Premium and claims may cover different periods	Confirm the 2.83x ratio on matching periods
Rounded labels	Counts and shares come from rounded K / M labels	Treat percentages as approximate
Recommendations
Reprice and review loss ratios. Calculate loss ratio by policy type and age band, and reprice segments where claims exceed premium.
Reduce the rejection rate. Audit rejection reasons, add pre-submission document checks and make policy wording clearer.
Clear the pending backlog. Set a settlement SLA and track the ageing of the 2.3K pending claims weekly.
Win back inactive policies. Run renewal reminders and win-back offers for the 4.19K inactive policies.
Diversify beyond Travel. Cross-sell Home and Life to the active base.
Strengthen the data model. Fix date alignment, remove duplicates and add loss-ratio and trend measures.
Roadmap and KPI Targets
Timeframe	Actions
0 to 30 days	Audit rejection reasons; fix data quality issues; build loss-ratio measures
30 to 90 days	Launch pending-claim SLA; start renewal campaign; review Travel pricing
90 to 180 days	Cross-sell Home and Life; pilot age-based pricing; hold monthly KPI reviews
KPI	Current	Proposed target (to validate)
Claim rejection rate	about 44%	below 35%
Pending claim share	about 23%	below 10%
Inactive policies	about 42%	below 30%
Claims vs premium	2.83x	below 1.5x
Tools & Skills
Microsoft Power BI Desktop: data modelling, measures, slicers and visuals
Data cleaning: NULL handling, age grouping, date hierarchies
KPI design: loss ratio proxy, rejection rate, retention and concentration metrics
Business reporting: Word report and PowerPoint deck
Repository Contents
Prism-Insurance-Analysis/
├── README.md
├── Prism_Insurance_RAW_Data.csv                        # Raw policy and claims data
├── Prism_Insurance_Analysis_All_Visualizatons.pdf      # Dashboard pages exported to PDF
├── Prism_Insurance_Analysis_Presentation.pptx          # Presentation deck (11 slides)
├── Prism_Insurance_Analysis_Report.docx                # Full analyst report
└── Prism_Insurance_Analysis.pbix                       # Power BI file (add your .pbix here)
How to Use
Clone or download this repository.
Open the .pbix file in Power BI Desktop.
Use the ClaimNumber, PolicyNumber and CustomerID slicers to drill into individual records.
Read the Word report for the full analysis, limitations and decision roadmap.
Future Work
Loss ratio by policy type and age band
Cost per customer by age group to validate age-based pricing
Claim ageing analysis for the pending backlog
Claim-date trend analysis once a proper claim-date hierarchy is added
Renewal and churn analysis for inactive policies
