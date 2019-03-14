The 'functions.py' file is designed to be imported by 'main.py' in order to do the calculations and data manipulations. Listed below are the multiple functions within it and their outputs and processes:

get_date_today_plus_num_days(num_days):
This function will use 'datetime' to create a new date with today's values and add 'num_days' to it.

get_data(API_URL, param, symbol):
This function prepares the date for analysis. It will avoid calling the API unless the data is out of date or the historical data doesn't exist yet. It will also streamline standard stock CSV files to remove currently unused data such as volume, high and low. It updates the global data_list after combining the API and Historical data (if Historical data is out of date or non-existent) and then uses the global data_list to update the Historical Data file so future uses are faster and more efficient. This function also determines if the stock symbol is valid or not and create new CSVs if a specified valid symbol is provided. 

get_year_span():
This function uses the global data_list to return a list of years that the data_list covers. It assumes is without any full year gaps.

apply_month_range(month_range):
This function returns a filtered_data_list containing only data from a specified month range (i.e All data from the months of jan->feb of all available years).

max_delta(filtered_data_list):
This function is used to find the maximum percentage change in one day from open to close. If given a null value, it will return the maximum percentage change in the data_list. If given a filtered_data_list, it will return the maximum increase and decrease within the list.

monthly_max_delta():
This function returns the maximum delta increase and decrease in all months of the global data_list.

convert_price_to_delta():
This function adds the delta value to the global data_list making the data_list 4 values wide (date, open, close, delta)

calculate_price_delta(start_date, stop_date):
This function calculates the percentage change from the start date's open to the stop_date's close. It will adjust the start and stop dates forward by up to 4 days in order to account for weekends and holidays where data is absent. It returns the adjusted or given start and stop dates, the start and stop prices and the percentage change between these dates. Function will also ensure the given dates are within the data_list and return if invalid dates are given.

reset(symbol):
This function holds the API URL, parameters for the get requests. It calls the get_data function with the specified stock symbol in order to populate or update the global data_list. It also formats the data_list for display within the GUI.