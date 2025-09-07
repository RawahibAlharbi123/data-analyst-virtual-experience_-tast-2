# data-analyst-virtual-experience_-tast-2

STC TV - Watch Time Prediction Code

Programmatic code extracted from Jupyter Notebook for predicting watch time for the next two months.

1. Install Required Libraries

Install the pyxlsb library necessary for reading Excel files in .xlsb format.




"""
Here we install libraries that are not installed by default
Example: pyslsb
Feel free to add any library you are planning to use.
"""
!pip install pyxlsb


2. Import Libraries

Import the basic libraries necessary for data analysis.




# Import the required libraries
"""
Please feel free to import any required libraries as per your needs
"""
import pandas as pd
# provides high-performance, easy to use structures and data analysis tools
import pyxlsb # Excel extension to read xlsb files (the input
file)
import numpy as np # provides fast mathematical computation on arrays
and matrices


3. Connect Google Drive

Connect Google Drive to Colab for file access.




from google.colab import drive
drive.mount("/content/drive")


4. Set Working Directory

Set the main working directory in Google Drive.




import os
Root = "/content/drive/MyDrive/Colab Notebooks"
os.chdir(Root)


5. Describe the Dataset

Describe the required task and the dataset.




# Jawwy dataset
# The dataset includes total watching hours for customers per day.
#
# You are required to work on predicting the forecast for the watching
hours.


6. Read the Data

Read the data file and create a copy of it.




dataframe = pd.read_excel("stc TV Data Set_T2.xlsx", index_col=0)
# Please make a copy of dataset if you are going to work directly and make
changes on the dataset
# you can use df=dataframe.copy()


7. Check Data Shape

Display the dimensions of the dataset (number of rows and columns).




# check the data shape
dataframe.shape


8. Display Initial Data

Display the first 5 rows of the data to understand its structure.




dataframe.head()


9. Data Analysis and Prediction Model Building

In this section, you can add the necessary code for data analysis and building the prediction model. You can use the following steps:




# 1. Convert date column to time index
 df["date_"] = pd.to_datetime(df["date_"])
 df = df.set_index("date_")
 df = df.sort_index()
# 2. Analyze seasonal trend
 from statsmodels.tsa.seasonal import seasonal_decompose
 decomposition = seasonal_decompose(df["Total_watch_time_in_houres"],
model="additive", period=7)
# 3. Split data into training and testing sets
 train_size = int(len(df) * 0.8)
 train_data = df.iloc[:train_size]
 test_data = df.iloc[train_size:]
# 4. Build SARIMA model
 from statsmodels.tsa.statespace.sarimax import SARIMAX
 sarima_model = SARIMAX(
 train_data["Total_watch_time_in_houres"],
 order=(1, 1, 1),
 seasonal_order=(1, 1, 1, 7),
 enforce_stationarity=False,
 enforce_invertibility=False
 )
 sarima_results = sarima_model.fit(disp=False)
 5. Build Holt-Winters model
 from statsmodels.tsa.holtwinters import ExponentialSmoothing
 hw_model = ExponentialSmoothing(
 train_data["Total_watch_time_in_houres"],
 trend="add",
 seasonal="add",
 seasonal_periods=7
 )
 hw_results = hw_model.fit()
 6. Evaluate model performance
 from sklearn.metrics import mean_squared_error, mean_absolute_error
 sarima_predictions = sarima_results.predict(start=test_data.index[0],
end=test_data.index[-1])
 hw_predictions = hw_results.predict(start=test_data.index[0],
end=test_data.index[-1])
 sarima_rmse =
np.sqrt(mean_squared_error(test_data["Total_watch_time_in_houres"],
sarima_predictions))
 hw_rmse =
np.sqrt(mean_squared_error(test_data["Total_watch_time_in_houres"],
hw_predictions))
 7. Predict watch time for the next two months
 from datetime import timedelta
 last_date = df.index[-1]
 forecast_start = last_date + timedelta(days=1)
 forecast_end = last_date + timedelta(days=60)
 future_predictions = sarima_results.get_forecast(steps=60).predicted_mean


Important Notes

Instructions for Use:

1.Make sure to upload the data file "stc TV Data Set_T2.xlsx" to the Colab folder.

2.Install the required libraries such as pyxlsb, statsmodels, and scikit-learn.

3.Complete the code by adding steps for data analysis and building the prediction model.

4.Use the model to predict watch time for the next two months.

  Expected Outputs:

•Analysis of seasonal trends in watch data

•Comparison between different prediction models

•Watch time forecasts for the next two months

•Illustrative visualizations of results

