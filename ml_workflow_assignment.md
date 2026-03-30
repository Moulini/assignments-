Task 1
Label column:

repeat_purchase_flag — This is the target variable because it directly represents whether the customer made a repeat purchase within 30 days, which is exactly what the model is supposed to predict.

Data leakage column:
discount_used_on_repeat_order — This introduces leakage because it contains information about the repeat purchase event itself (which happens after the prediction point), so using it would give the model access to future information it wouldn’t have in a real prediction scenario.



Task 2

Step 1: Data preprocessing 
This includes handling missing values, scaling, and possibly feature engineering, ensuring the data is in a suitable format for modelling and preventing garbage-in, garbage-out issues.

Step 2: Build a baseline model 
you should train a simple baseline such as logistic regression to establish a performance benchmark. This helps you understand whether the added complexity of advanced models actually improves results