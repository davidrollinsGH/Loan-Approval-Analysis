# Final Analysis

1. Executive Summary
This project was developed to bridge my professional experience in consumer and mortgage lending with my academic background in finance and continued development in data science. Having gained exposure to auto lending, home equity lines of credit (HELOCs)m and mortgage lending, I wanted to explore how borrower financial characteristics could be examined through statistical analysis and predictive modeling
The analysis incorporated exploratory data analysis, data quality assessments, correlation analysis, hypothesis testing, and 7 data visualizations. A logistic regression classification model was subsequently developed to evaluate the relationship between selected borrower characteristics and loan approval outcomes.
The predictive model achieved 66% accuracy and an ROC-AUC of 0.697 on a held out test dataset of 100 applications. Model evaluation also identified differences in classification performance between approved and declined applications.
This project represents an application of my finance education and lending experience through Python based statistical analysis and predictive modeling .It also establishes a technical foundation for my continued academic development through a planned Master of Science in Data Science program.

2. Business Background and Analytical Objectives
2.1 In my current role, I serve as a Business Analyst II. Prior to transition into this position, I spent approximately six years working in mortgage and home equity loss mitigation. Although my professional experience was primarily within the servicing state of the lending lifecycle rather than loan origination and underwriting, my responsibilities provided substantial exposure to borrower financial circumstances and repayment challenges.
My work focused on assisting customers experiencing financial hardship and evaluating available home retention options designed to help borrowers maintain ownership of their properties. These responsibilities involved discussions surrounding repayment capacity, debt-to-income ratios, delinquency, and the potential credit implications associated with financial hardship.
Combined with my formal education in finance and exposure to auto lending, mortgage lending, and home equity products, this experience has provided me with a broader understanding of the lending lifecycle. It has also strengthened my interest in examining the financial characteristics that influence lending outcomes and exploring how statistical analysis and predictive modeling can be applied to credit related business problems.

2.2 Analytical Problem
When evaluating a potential borrower’s creditworthiness, multiple financial characteristics must be considered to develop a comprehensive understanding of the applicants financial position and repayment capacity. Relying on a single metric may provide an incomplete assessment of an individuals ability to meet their financial obligations.
For this project, eight borrower and loan characteristics were selected for examination; annual income, credit score, loan amount, debt to income ratio, employment length, loan to value ratio, savings balance, and prior delinquency history. Collectively these variables provide different perspectives on borrower financial capacity. Examining these characteristics together provides an opportunity to identify relationships and patterns associated with loan approval outcomes.
The analytical problem is determining how these financial characteristics relate to approval decisions and whether statistical analysis and predictive modeling can identify meaningful patterns within the application dataset.

2.3 Project Objectives
The primary objective of this project was to examine the relationship between borrower financial characteristics and loan approval outcomes through exploratory data analysis, statistical testing, and predictive modeling with loan approval status being the dependent variable with 0 indication declined applications and 1 indicating approved applications. Using Python, the analysis aimed to identify patterns across financial variables, evaluate correlations, and determine whether meaningful statistical differences existed between approved and declined applications. An additional objective was to develop a logistic regression classification model to assess how effectively selected borrower characteristics could predict loan approval outcomes. Ultimately, the project sought to combine financial knowledge with practical data science techniques to demonstrate how analytical tools can be applied to lending related business problems.


3. EXPLORATORY DATA ANALYSIS
3.1 Data Set Overview
Dataset size: 500 observations
Number of variables: 13
Application ID range: 1001 – 1500
Dependent variable: loan_approved
Outcome coding: 0 = Declined, 1 = Approved
Initial inspection: First 5 rows, last 5 rows, and dataset dimensions:

Initial Dataset Preview
0              1001          94915  ...            12789              1
1              1002          49776  ...             8189              1
2              1003         117558  ...             7360              0
3              1004         128791  ...             3780              0
4              1005          32144  ...            71503              0
..              ...            ...  ...              ...            ...
495            1496         128481  ...            18562              1
496            1497          34044  ...             1722              1
497            1498          69800  ...             6780              1
498            1499          31536  ...            18600              1
499            1500          40008  ...            38532              0
[500 rows x 13 columns]

3.2 Data Quality Assessment
The synthetic dataset was generated by Claude for analytical and educational purposes, therefore there are no missing, duplicate, or data quality issues.
--- DATA QUALITY ASSESSMENT --
Duplicate records: 0
Missing values 0
application_id              0
annual_income               0
credit_score                0
loan_amount                 0
debt_to_income_ratio_pct    0
employment_length_years     0
loan_to_value_ratio_pct     0
loan_term_years             0
loan_purpose                0
property_type               0
prior_delinquencies         0
savings_balance             0
loan_approved               0

3.3 Summary Statistics
Descriptive statistical analysis was conducted to examine the distribution and central tendencies of the financial and borrower related variables within the dataset. Using Python Pandas library, these statistics were generated to evaluate the distributions of the numerical variables.
Write up: The descriptive statistics reveal considerable variation across the financial characteristics of the applicant population. Average annual income was approximately $90,357, compared with a median of $82,127. The average requested loan amount was approximately $252,154, while the median was $220,016. 
The mean debt-to-income ratio was approximately 35.7%. In finance terms that means for every $100 of income, the borrower has $35.70 of debt obligation and in the lending world that is fair and favorable for most financial institutions. 
The average loan-to-value ratio was 82.14%. To add context for non finance professionals, the lower the loan to value ratio, the less risk there  is to the lending financial institution in case of a loan default. Collectively, these findings establish a baseline for further examination of borrower characteristics across loan approval outcomes
                                      mean         std      min       25%       50%        75%       max
annual_income             500.0     90356.77    43357.53   23920.0  59536.75   82126.5   108708.25  260000.0
credit_score              500.0     697.53      55.72       520.0    659.75     700.5      732.5     850.0
loan_amount               500.0     252153.526  133629.72   47975.0  157487.0  220016.0  321879.75  650000.0
debt_to_income_ratio_pct  500.0     35.7092      11.23       8.0    27.875     35.15     43.625      68.7
employment_length_years   500.0     6.403       4.26         0.3       3.4       5.6        8.6      26.8
loan_to_value_ratio_pct   500.0     82.14      11.29        49.0      74.2       82.5      90.3     110.0
loan_term_years           500.0     26.06       5.86        15.0      20.0      30.0       30.0      30.0
prior_delinquencies       500.0     0.452       0.648488     0.0       0.0       0.0        1.0       3.0
savings_balance           500.0     29681.58   31475.42     837.0   10323.5   18862.5    36252.5  180000.0

3.4 Categorical Variable Analysis
In addition to numerical financial characteristics, the dataset included categorical variables representing loan purpose and property type. 
Frequency distibutions were used to evaluate the number of applications within each category and provide additional context for subsequet comparisons of loan approval outcomes.

LOAN PURPOSE DISTRIBUTION
loan_purpose
Home Purchase         234 - 46.8%
Refinance             130 - 26%
Debt Consolidation     68 - 13.6%
Home Improvement       68 - 13.6 %

PROPERTY TYPE DISTRIBUTION
property_type
Single Family    389 - 77.8%
Condo             82 - 16.4%
Multi-Family      29 - 5.8%

Write up:
The categorical analysis revealed tha home purchases represented the largest loan-purpose category, accounting for 234 applications - 46.8% of the data set. Refinancing represented the second largest category at 26%, while debt consolidation and home improvement each accounted for 13.6%
The property-type distribution was heavily concentrated in single family residences, which represented 77.8% of all applications, condominiums accounted for 16.4%, while multi family units represented the remaining 5.8%
These distributions provide additional context regarding the composition of the applicant population. The concentration of home purchase applications and single family properties also establishes an important consideration when interpreting the dataset: the results reflect a sample weighted toward these particular loan purposes and property types.

4. Statistical Findings
-- Pearson Correlation Matrix --
                          annual_income    loan_approved
annual_income                  1.000000        0.015982
credit_score                  -0.012015        0.272072
loan_amount                    0.844321       -0.014005
debt_to_income_ratio_pct       0.042749       -0.174235
loan_to_value_ratio_pct        0.000769       -0.204272
employment_length_years       -0.002132        0.152432
savings_balance                0.005517       -0.049404
prior_delinquencies           -0.010218       -0.237644
loan_approved                  0.015982        1.000000



Write up: In finance there is a term called correlation coefficient (r), which is defined as a statistical number between -1, 0, and +1 that measures the strength and direction of a relationship between two variables.
 0 = no linerar relationship
-1 = A perfect negative linear relationship. As one variable increases, the other decreases at a consistent rate.
+1 = Perfect positive linear relationship. Both variables increase/decrease in the same direction at a consistent rate

The correlation matrix identified several relationships between borrower financial characteristics and loan approval outcomes. Credit score demonstrated the strongest positive association with approval(r=0.27), followed by employment length (r=0.15) indicating that as annual income rised so did the correlation with the chances of loan approval, per the data. 
Conversely, prior delinquencies demonstrated the strongest negative association (r=-0.20) and debt-to-income ratio (r=-0.17)

An additional relationship was identified between annual income and requested loan amount, which demonstrated a strong positive correlation (r=0.84). Which suggests that as applicants incrome increased, so did the amount of the loan they were requesting in their application, per this specific dataset.
This suggests that higher income applicants in the dataset tended to request larger loan amounts. However,
this relationship does not establish that income independently influences loan approval. 

Overall, the findings suggest that credit history, employment history, employment characteristics, and borrower debt and collateral measures exhibit varying degrees of association with approval outcomes. These relationships provide a foundation for further statistical testing and predictive modeling.

4.2 Hypothesis Testing

-- Hypothesis Testing --
Credit Score vs Loan Approval
Correlation: 0.27207232613218674
P-value: 6.188308158874454e-10
Reject the null hypothesis.
- Null hypothesis (Ho) = There is no statistically significant linear association between applicant credit scores and loan approval outcomes.
- Alternative hypothesis (H1) = There is a statistically significant posoitve association between applicant credit scores nad loan approval outcomes.
- P-value: The probability of obtaining test results at least as extreme as the observed data, assuming the null hypothesis is true

Write up: Statistical Test and Results

A point-biserial correlation test was conducted to evaluate the relationship between applicant credit scores and loan approval outcomes. This statistical method was selected because credit score is a continuous numerical variable, while loan approvail is a binary categorical variable with only 2 outcomes, 0 or 1.

The analysis produced a correlation coefficient of 0.27 and a p-value of approximately 6.19 x 10^-10. Using a significance level of 0.05, the p value falls substantially below the established threshold. Therefore, we can reject the null hypothesis in favor of the alternative hypothesis.
The results indicate a statistically significant positive association between credit scores and loan approval outcomes within the sythentic dataset. However, the correlation coefficient indicates a modest relationship rather than a strong one. Statistical significance does not establish causation or demonstrate that credit score solely determines an approval decision.

4.3 Comparative Analysis of Approved vs. Declined  Applications
-- APPROVED VS DECLINED LOAN COMPARISON --
                       annual_income                        credit_score                          loan_amount                              debt_to_income_ratio_pct                     loan_to_value_ratio_pct                     employment_length_years                prior_delinquencies              savings_balance                       
                       mean     median        std         mean   median       std           mean    median            std                     mean     median      std                    mean    median      std                    mean    median    std              mean  median       std            mean   median           std
loan_approved                                                                                                                                                                                                                                                                                                                      
0 - No            89529.766990  77830.5  44553.405140   679.436893  684.0  54.590747     254387.019417  208716.5  136153.258368                38.045146   37.3  10.480526               84.901456   85.0  10.830780                5.626699   4.85  3.831935        0.635922  0.0  0.751240       31537.417476  20306.5  32914.741502
1 - Yes           90936.234694  84105.0  42566.644352   710.207483  713.0  53.022126     250588.561224  222629.5  132043.752991                34.072449   33.9  11.469212               80.219388   79.6  11.227225                6.946939   6.00  4.474132        0.323129  0.0  0.529997       28381.241497  18496.5  30415.836392

Write up: 

The comparative analysis identified several differences in the financial profiles of approved and declined applicants. Approved applicants demonstrated a higher average credit score of approximately 710, compared with 679 among declined applicants. They also exhibited lower average debt-to-income and loan-to-value ratios, suggesting comparatively stronger repayment capacity and lower collateral leverage within the dataset.
Historical repayment behavior also differed between the groups. Declined applicants averaged approximately 0.64 prior delinquencies, compared with 0.32 among approved applicants. Employment length was also higher among approved applicants, averaging approximately 6.95 years versus 5.63 years for declined applicants.
Interestingly, annual income and loan amount showed relatively small differences between the two groups. Declined applicants also demonstrated a higher average savings balance than approved applicants. These observations reinforce the importance of evaluating borrower characteristics collectively rather than relying on a single financial measure.
From a lending-risk perspective, the differences in credit score, debt-to-income ratio, loan-to-value ratio, and prior delinquency history provide particularly relevant context for understanding the observed approval outcomes. However, these group comparisons are descriptive and do not independently establish that any individual characteristic caused an application to be approved or declined.


4.4  DATA VISUALIZATION
Variable: annual_income
T-statistic: 0.3538
P-value: 0.723627
Result: No statistically significant difference
![Annual Income Approvatl Rate](./annual_income_approval.png)

























