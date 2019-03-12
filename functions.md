The 'functions.py' file is designed to be imported by 'main.py' in order to do the calculations and data manipulations. Listed below are the multiple functions within it and their outputs and processes:

get_date_today_plus_num_days(num_days):
This function will use 'datetime' to create a new date with today's values and add 'num_days' to it.

get_current_raw_data(API_URL, param):
This function takes the API URL and parameters for the data requested. It uses these inputs to preform a request from Alpha Vantage. The function then formats the data and returns the raw_recent_data list and keys to access the desired data. 

extract_data(raw_recent_data, keys):
This function pulls data from the Historical Data Excel file and combines it with the raw_recent_data list. It then returns the full data list which is then assigned to the global data_list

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

produce_final_data(API_URL, data):


reset():
