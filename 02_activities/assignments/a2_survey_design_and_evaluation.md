# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey. ✅
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.✅
3.	Write a 5-10 question survey to address your chosen scenario below.✅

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
8. Weights: 
10. Cleaning, imputation, etc
11. Sources of error:
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used:




# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `2`

Describe the purpose of your survey:
```
Response: The purpose of this survey is to understand what voters want from the party and party leader, their general policy opinions and preferences. This data is used to increase our chance to win the election. 
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Response: The target population for this campaign survey is eligible Canadian voters. Sampling frame is all accessible voters who register and  can answer the questionaire. Both Sampling units and observational units are individuals who are eligible voter selected from the sampling frame. 
```

Your 5-10 question survey:
```
1. Are you eligible to vot in the upcoming federal election? 
2. How likly you think you will vote for this federal election?
3. Do you already have a certain political party to vote at this moment?
4. What following policy issues you want to change most? (please rank the top three).
- (cost of living, housing afforadbility, helathcare, employment, social safety, climate change, immigration, national defense policy, foreign policy)
5. What following policy issues you  want to maintain ? (please rank the top three).
- (cost of living, housing afforadbility, helathcare, employment, social safety, climate change, immigration, national defense policy, foreign policy)
6. What following policy issues you least want to change? (please rank the top three).
- (cost of living, housing afforadbility, helathcare, employment, social safety, climate change, immigration, national defense policy, foreign policy)
7. In a 10-point scale, how satified you are with your life in Canada in the recent five years?
8. From your perspecive, what are the top three characteristics you think a party leader should have?
- (competence, honesty, empathy, leadership, resilient, humour, courage, communication, collaboration)
9. What you want the current party leader to change most?
10. If leaving a message to current party leader, what would you say? 
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
Response: 

1. Sample type: stratified probability sampling (The stratification is done at the province/census metropolitan area (CMA) level).
2. Sample size: 50,000
3. Target population: All persons 15 years of age and older living in the ten provinces of Canada; excluding full-time (residing for more than six months) residents of institutions.
4. Sampling frame: Landline and cellular telephone numbers from the Census and various administrative sources with Statistics Canada's dwelling frame.
5. Survey mode(s): Electronic questionnaire or computer assisted telephone interviewing.
6. Timeline: 2018-09-04 to 2018-12-28
7. Response rate: 41.9%
8. Weights: WGHT_PER is the survey weight variable, in addition to estimation weights, they also used bootstrap weights.
9. Data processing: 
- The information collected in this survey was linked to personal tax records of respondents and all household members. 
- Data processing used the SSPE set of generalized processing steps and utilities to allow subject matter and staff to manually specify and  run the processing of the survey in a timely fashion with high quality outputs. 
- Edits were performed whereever needed in different levels, including family, information consistency, and flow edits. Family relationships were checked to keep the integrity of data.
- Error detection was done through edits programmed into the CATI system with built-in edits. 
10. Cleaning, imputation, etc
- cleaning process include both programme automatic check and staff's manual check. 
- All imputations were made using donor records only in a few cases. 
- Certain characteristics on each observation with item or partial non response were compared with the characteristics on all donor records. When donor imputation is not available, the survey used mean imputation.
- The imputations include nine steps: The first step consisted of imputing personal income and family income. The next three steps involved imputing the formal volunteering variables in the master file. Steps five and six were imputing the informal volunteering variables in the master file. Finally, the last three steps involved imputing variables in the donation file and the solicitation methods.
11. Sources of error:  imperfect coverage and non-response bias. The coverage error refers to the case when there
are differences between the target population and the surveyed population. 
12. Limitations, known biases, etc
- non-response errors, since response rate in 41.9%.
- coverage bias, since households without telephones were excluded from the sampling frame.
- sampling/estimation errors may occur because it is still a sampling survey not a nationwide census. Also considering incomplete/missing records and imputation errors. 
- respondents may not provide all accurate information given personal perference such as social desirability issue.

13. Link to documentation and any additional sources used:
- https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234
- https://canadacommons.ca/artifacts/2366785/le-benevolat-ca-compte/3387741/

```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 13 January 2026`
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
