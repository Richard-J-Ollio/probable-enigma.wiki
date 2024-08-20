Project: Customer Churn Model & Playbooks

Synopsis - Needed to better understand what were the biggest factors & contributors that could effectively predict whether a customer was more likely to churn at the end of their cycle.

Project Steps: 

Step 1 (Data gathering & business requirements) - Set up meetings with business leaders on the teams that had buckets of data that could possibly be an indicator for customer churn. Got their perspective on what metrics/dimensions would be the most important or are ones that they track closely. This is just to take into consideration though, not a representation on how the model would be run -- it wouldn't disqualify other dimensions/metrics. After the inital calls it was time to gather and transform the data into an effective table that could be used as our base/raw data.

I worked with other members of the team to figure out what level of data was the best to work at. After deciding on the account level we had to gather data from all of the potential objects surronding the account object in order to extract necessary dimensions and metrics to try and predict customer churn accurately. 

Step 2 (Data Quality Check and Data Manipulation) - After gathering the inital sets of data it was time to consolidate the data into one final dataset/table. After the process of joining the objects into one dataset it was time to see what the quality of the data/(dimensions/metrics) were -- How many NULL values? Is there any problem data? - data in the wrong data type for the dimension/metric, incorrect spellings, random characters, fake data - phone number = 1234567890, 5555555555, etc.. Next, it was time to crosstab the data to see how the dimensions were made up in numbers. 

EX) For the dimension let's say it was the severity of a case, I would crosstab it as follows to see what the profile of the dimension was: 

1 - Extremely Urgent - 150, 
2 - Urgent - 200, 
3 - Moderate - 200, 
4 - Low - 400, 

This way I could see if there were any outliers and get a feel for the data. 

In a similar notion, for metrics I would first run descriptive statistics on it to see what the minimum, maximum, average, median, std, and variance were for the metric. This would help me get a feel for the data and be able to more accurately bucket the data effectively to get similar size buckets across the metric. I would then create new columns bucketing the metrics to have a newly created integer dimension for the metric. 

Step 3 (Data modeling & Statistical Methods) - At this point I ran correlations on my dimensions and metrics to see first off how certain dimensions and metrics correlate with the churn flag, and secondly, how they corrleate with each other. This was important to see what are more likely candidates to be part of the final model, and to see which ones couldn't be candidates at the same time. We don't want the model to include dimensions/metrics that are extremely correlative with each other as this will water down the model/it will make a certain part of the model count more if both are included -- if both are acting the same way across accounts, then they are essentially the same dimension/metric so you are double counting or giving more weight to a dimension/metric than you should. 

Step 4 (Multivariate Regression Persistance Testing) - Using the above data as a baseline for my tests I conducted multiple multivariate regression tests with different metric selections to see which results gave me the best balence of strength of the metric and the overall p-value of the regression test. After multiple rounds of testing and tuning, eventually 6 metrics were selected as the model and were weighted based on the regression test. 

Step 5 (Sharing Results and Playbook Creation) - Once we had the final model we then created a report page showcasing the analysis, created a Power BI dasbhoard that would then go through our current account list and apply the model to them and their metrics to get the customer health score and to see if the customer was more likely to churn in the near future by the parameters of the model. I also had a hand in helping create playbooks that the customer service team would use in order to reach out to customers and have a targeted scenario knowing that they had problem areas in XYZ to try and mediate with the customer in order to retain them long term. 
