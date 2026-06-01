# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `#1`

Describe the purpose of your survey:
```
The purpose of this survey is to investigate the primary drivers behind the recent high turnover rates among entry- and lower-level employees at the company. By collecting data on workplace environment, pay, advancement opportunities, and leadership quality, the survey is designed to isolate the precise issues driving employees to leave. Ultimately, the gathered data will inform targeted HR strategies and policy reforms designed to boost employee satisfaction and improve retention.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Target Population: All current entry-level and lower-level (junior/associate positions) employees across all departments of the tech company.
Sampling Frame: The company’s active HR payroll and employee directory database, filtered specifically by job tier.
Sampling Units: Individual employees.
Observational Unit: An individual entry- or lower-level employee.
Sampling Strategy: Stratified Random Sampling. The population will be explicitly divided into mutually exclusive subgroups by their departments. This ensures that high turnover dynamics unique to smaller or larger divisions are accurately captured. A simple random sample will then be drawn proportionally from each department stratum, maximizing statistical precision and preventing dominant departments from overshadowing minority groups.
```

Your 5-10 question survey:
```
1. Which department do you currently work in? 
* Tech
* Sales 
* Customer Support 
* Marketing 
* Other
2. How long have you been with the company? 
* Less than 6 months
* 6 months to 1 year
* 1 to 2 years
* More than 2 years
3. Please rate your level of agreement with the following statements regarding your daily work experience:
| Statements | Strongly Disagree | Dis-agree | Neutral | Agree | Strongly Agree |
| :--- | :---: | :---: | :---: | :---: | :---: |
| I feel my direct compensation (salary/benefits) is competitive. | | | | | |
| I see a clear path for career progression within this company. | | | | | |
| I maintain a healthy work-life balance in my current role. | | | | | |
| My direct manager provides actionable feedback and support | | | | | |
| The onboarding process provided me with the clear tools and documentation needed to do my job independently. | | | | | |
| I felt welcome and socially connected to my peers and team members during my initial months | | | | | |
4. Reflecting on your initial hiring process, how well does your actual day-to-day workload align with the responsibilities described to you during the recruitment phase? 
* Completely aligned (The job is exactly as described) 
* Somewhat aligned (A few unexpected responsibilities) 
* Minimally aligned (Significant unexpected daily tasks) 
* Not aligned at all (The work is completely different than expected)
5. How frequently have you felt overwhelmed by your workload over the past 3 months? 
* Always 
* Often 
* Sometimes 
* Rarely 
* Never
6. Which of the following factors would most effectively motivate you to stay long-term? (Multiple Choice) 
* Higher base salary and performance bonuses 
* Clearer promotion and advancement pathways 
* Better remote work flexibility
* Improved managerial support or change in leadership style 
* More robust training, onboarding support, and peer mentorship
7. What is the single biggest change this company could implement to improve your day-to-day job satisfaction? (Open-ended text)

8. write your question here... (optional)
9. write your question here... (optional)
10. write your question here... (optional)
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample Type
The survey uses a complex multi-stage stratified random sampling design. Each of the ten provinces is divided into geographic strata, like urban Census Metropolitan Areas vs rural areas. This ensures that smaller provinces and rural areas are adequately represented, maximizing the statistical reliability of regional comparisons. Within those strata, Statistics Canada implemented a rejective sampling method to sub-sample households. Because this survey specifically measures volunteering, a standard random sample would yield an overwhelming number of "non-volunteers," wasting massive administrative resources.

2. Sample Size
Target Sample Size: 20,000 respondents (excluding rejected or invalid records).
Actual Sample Size Achieved: 16,149 respondents successfully completed the survey.

3. Target Population
All non-institutionalized individuals aged 15 years and older living in the ten provinces of Canada. It specifically excludes full-time residents of institutions (e.g., long-term care homes, correctional facilities) and individuals living in the Yukon, Northwest Territories, and Nunavut.

4. Sampling Frame
An integrated frame that combines landline and cellular telephone numbers sourced from the Census and various administrative databases, cross-referenced with Statistics Canada’s Dwelling Frame (Address Register). This structure binds telephone records to known physical addresses to maximize coverage of modern "cell phone-only" households.  

5. Survey Mode(s)
Cycle 33(2018) first time introduced an Electronic Questionnaire: An internet self-serve option alongside traditional Computer-Assisted Telephone Interviewing (CATI)

6. Timeline
The collection occurred between September 4 and December 28, 2018. The reference period was the 12 months prior to the interview date, and the final data was officially released in early 2021. 

7. Response Rate
The approximate overall response rate typically falls between 40% and 45% for this cycle, reflecting the broader systemic decline in telephone survey response rates.

8. Weights
Because the General Social Survey (GSS) utilized a complex stratified random sampling design, raw survey responses do not naturally mirror the true Canadian population. To fix this, Statistics Canada calculates and applies a person-level design weight (WGHT_PER). This weight functions as a multiplier; it tells a data analyst how many Canadians in the real world are represented by that single respondent's data row. There are three stages of weights. Firstly, analysts calculate the initial weight as the inverse of the probability of that household being selected within its specific geographic stratum (Design Weight Calculation). Secondly, the initial weights are mathematically adjusted to account for households that were selected but refused to answer, correcting for potential non-response bias (Non-Response Adjustments). The weights are adjusted one final time using a technique called calibration to match known population totals from the most recent Canadian Census (Post-Stratification). The weights are fine-tuned so that the sum of the weights across the sample perfectly aligns with national population counts broken down by province, age group, and sex.

9. Data Processing
Data was processed centrally using automated pipelines. This included data integration where the survey responses were explicitly linked to the personal tax records of the respondents and their household members to gather hyper-accurate income statistics without adding question burden.

10. Cleaning and Imputation
Data cleaning and missing-value management for Cycle 33 were executed using highly structured algorithmic pipelines to ensure the final microdata was structurally consistent. 
Cleaning began immediately during data collection. Interactive consistency and flow edits were programmed directly into the Electronic Questionnaire (EQ) and Computer-Assisted Telephone Interviewing (CATI) software. If a respondent gave conflicting, the software triggered an immediate logic flag forcing the interviewer or respondent to correct it. Post-collection, automated batch edits stripped out invalid characters, checked for duplicate records, and mapped out explicit "valid skip" pathways.
To handle missing data points resulting from item non-response, Statistics Canada utilized a 9-step nearest-neighbor donor technique. This process finds a "donor" record, which is a clean, fully completed survey response from an individual who shares almost identical demographic and geographic characteristics with the missing record. The donor's valid data is then programmatically copied into the blank field. Step 1 imputed missing personal and family income variables; Steps 2-4 handled formal volunteering variables; Steps 5-6 handled informal volunteering fields.

11. Sources of Error
Sampling Error: The natural variation that occurs because we sample a subset instead of the entire census.
Non-Sampling Error: For example, non-response bias. People who volunteer their time might be fundamentally more likely to respond to a survey about volunteering than non-volunteers. Or measurement error because respondents may misremember how many hours they volunteered over the past year.

12. Limitations and Known Biases
Firstly, the introduction of the online EQ portal is statistically difficult for us to tell the shift in volunteering behavior between 2013 and 2018 was a true cultural shift or a result of people answering differently on a screen versus over the phone. Second is the Social Desirability Bias. Respondents often over-report charitable giving and volunteering hours because it is socially viewed as positive behavior.

13. Links and References
* Primary Documentation[Statistics Canada IMDB Record 4430](https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234) — General Social Survey - Giving, Volunteering and Participating (GSS GVP) 2018 (Cycle 33) Meta-information and survey methodology details.
* [StatCan Microdata & User Guides (Catalogue No. 45250011)](https://www150.statcan.gc.ca/n1/en/catalogue/45250011) — Public Use Microdata File (PUMF) documentation, user guide packages, and estimation procedures.
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
