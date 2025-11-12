


Adding Lag; why?
A "lag" is a feature created from a past value of the target variable or other features to predict a future value. It involves 
shifting the data backward in time, so the value from a previous time step (e.g., yesterday's sales) 
is used as an input feature for the model. This allows the model to learn patterns where past values influence future outcomes. 

Adding rolling statistics; why ?
Rolling statistics (also known as moving statistics or window features) involve calculating a statistical measure (like mean, 
median, standard deviation, sum, etc.) over a moving, fixed-size window of past data points. 
For example, to predict sales for tomorrow, one might calculate the 7-day rolling mean of past sales data. This mean value 
would summarize the sales behavior of the most recent week and be used as an input feature for the model. 