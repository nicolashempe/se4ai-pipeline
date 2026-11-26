# Reflection

Name: Nicolas Ernesto Hempe Ardila

Answer each question in 2–3 sentences.

**1. Which antipatterns from the lecture did `train_all.py` show? Point to the lines.**

> Pipeline jungle — Lines 15-36 Shared variables and implicit dependencies between stages. Dead experimental code paths — Lines 27–31 Unused USE_LOG_PRICE experiment. Big-ass script architecture — Lines 14–45 All six pipeline stages are implemented in one script. Undeclared consumers — Line 44 Potential dependency on the saved model, but not confirmed. Set and forget — Lines 15 and 43–45 Fixed training dataset and manual model generation without scheduled retraining in the script.

**2. Suppose there were no test and no evaluation gate. What would have happened when the 2026 batch arrived? Think about both the crash and the missing `sqft` values.**

> Pipeline crash - The 2026 dataset introduced timestamps containing time and timezone information, causing a ValueError. The pipeline would stop before training, leaving the system with the previous, potentially outdated model. Silent data-quality failure: Even if the date-format issue were fixed, missing sqft values would remain undetected. Training could either fail or proceed with incomplete data. Since square footage is an important feature for predicting property prices, this could reduce model accuracy.

**3. In the real marketplace, which non-ML parts of the system should trigger this pipeline or feed it data?**

> In a real marketplace, the property listing and sales transaction systems should feed the pipeline with property characteristics and actual sale prices. The data ingestion service should trigger the pipeline when a new batch of completed sales becomes available. Additionally, a task scheduler should trigger periodic retraining, while a monitoring system could initiate retraining when prediction accuracy declines.
