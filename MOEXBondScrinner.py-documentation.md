# Short classes description
All 4 classes contain only static methods and are used only for logical segregation of functions and for usage convenience.
| Class | Description |
| ------ | ------ |
| **BondsMOEXDataRetriever** | Class that contains functions for retrieve data from MOEX API and save this data to local file. |
| **BondsMOEXFilter** | Class that contains functions for filtering list of bonds using only data from MOEX API. |
| **BondsCustomCalculationAndFilter** | Class that contains functions for enrichment list of bonds with additional data (emitters info and profit ratio) and for filtering using this additional data. |
| **BondsCSVWriter** | Class that contains functions for writing output to .csv file. |
# Functions description
## BondsMOEXDataRetriever
**load_or_retrieve**( *bonds_group_list=(7, 58)* ) - Function that first tries to get data about all bonds from local .json file with filename of today date. If there is no such .json file, new data is retreived from MOEX API. There are several steps of retreiving data: getting list of bonds, getting description for every bond, getting data about trades with every bond, getting data about coupons and amortisation for every bond. While data is retreived, it is saved to .json file for cache. Data is cached into .json file after every step of data retreiving. Returns list of dictionary-objects with info about bonds: every dictionary object corresponds to one bond.
- Input parameter `bonds_group_list` (*list*, optional) - List with ids of MOEX boardgroups. Details of these ids can be found here (https://iss.moex.com/iss/engines/stock/markets/bonds/boardgroups/). Default is (7, 58).

***

**get_bonds_info**( bonds_group_list ) - Function that retrieves list of bonds with common properties from MOEX using API. Returns list of dictionary-objects with info about bonds: every dictionary object corresponds to one bond.
- Input parameter `bonds_group_list` (*list*, mandatory) - List with ids of MOEX boardgroups. Details of these ids can be found here (https://iss.moex.com/iss/engines/stock/markets/bonds/boardgroups/). Default is (7, 58).

***

**get_bond_description**( sec_id ) - Function that retrieves type, emitter_id and is_qualified_investor flag about bond from MOEX using API. Returns dictionary with this three parameters, using as dictionary keys "ISQUALIFIEDINVESTORS", "TYPE", "EMITTER_ID".
- Input parameter `sec_id` (*string*, mandatory) - security_id of bond (for most bonds it is same as ISIN), for which data is requested.

***

**get_bond_payments**( sec_id ) - Function that retrieves data about coupons, amortisation and offer for bond (provided as input) from MOEX using API. Returns 3 lists: list with coupon payments, list with amortisation payments, list with offer payments.
- Input parameter `sec_id` (*string*, mandatory) - security_id of bond (for most bonds it is same as ISIN), for which data is requested.

***

**get_bonds_sales_history**( sec_id, *days_delta=15*) - Function that retrieves data about trade history of specific bond (provided as input) from MOEX using API. Returns list with dictionary objects about trades per day: one dictionary for data about one trade day. 
- Input parameter `sec_id` (*string*, mandatory) - security_id of bond (for most bonds it is same as ISIN), for which data is requested.
- Input parameter `days_delta` (*integer*, optional) - duration of the interval in days for which data is requested. Requested period is [*today* - `days_delta`; *today*]. Default is 15: data about trade history will be requested for last 15 days by default.

***

**enrich_bonds_description**( bonds_list ) - Function that retrieves additional data for all bonds in provided list (using function `get_bond_description`) and adds new data as new (key, value) data to dictionary object of every bond. Returns new list of dictionary-objects with info about bonds: every dictionary object corresponds to one bond.
- Input parameter `bonds_list` (*list*, mandatory) - List of dictionary-objects with info about bonds: every dictionary object corresponds to one bond. At this step every dictionary-object in list should have key 'SECID' (this key is presented after `get_bonds_info` function).

***

**enrich_bonds_payments**( bonds_list ) - Function that retrieves data about coupons, amortisation and offer for all bonds in provided list (using function `get_bond_payments`) and adds new data as new (key, value) data to dictionary object of every bond. Returns new list of dictionary-objects with info about bonds: every dictionary object corresponds to one bond.
- Input parameter `bonds_list` (*list*, mandatory) - List of dictionary-objects with info about bonds: every dictionary object corresponds to one bond. At this step every dictionary-object in list should have key 'SECID' (this key is presented after `get_bonds_info` function).

***

**enrich_bonds_sales_history**( bonds_list ) - Function that retrieves data about trade history of all bonds in provided list (using function `get_bonds_sales_history`) and adds new data as new (key, value) data to dictionary object of every bond. Returns new list of dictionary-objects with info about bonds: every dictionary object corresponds to one bond.
- Input parameter `bonds_list` (*list*, mandatory) - List of dictionary-objects with info about bonds: every dictionary object corresponds to one bond. At this step every dictionary-object in list should have key 'SECID' (this key is presented after `get_bonds_info` function).

***

**dump_results_to_file**( bonds_list, filename, status) - Function that saves list of dictionary-objects with info about bonds into file in json-format for cache purpose. Saves json-object with two keys: 'data' (from `bonds_list` input parameter) and 'status' (from `status` input parameter). Returns nothing.
- Input parameter `bonds_list` (*list*, mandatory) - List of dictionary-objects with info about bonds (every dictionary object corresponds to one bond) that will be saved to file. This list will be converted to json format and stored in 'data' key of resulting json-object.
- Input parameter `filename` (*string*, mandatory) - Path to file where data should be saved. Since data is saving in json-format, it will make more sense if filename will and with .json extension.
- Input parameter `status` (*string*, mandatory) - String that will be written in resulting json-object under 'status' key.

***

**load_results_from_file**( filename ) - Function that loads data from local json file. Designed to be used in pair with **dump_results_to_file**-function. Returns dictionary corresponding to json-object that was read. This function is unsafe: you must check file existance before using this function.
- Input parameter `filename` (*string*, mandatory) - Path to file where data is saved.

***

**_convert_data_to_dict**( data, root_name ) - Internal function that converts data from MOEX API format to dictionary format. MOEX API returns data as dictionary containing two keys: 'columns' and 'data'. Value for 'columns' key is list of column names. Value for 'data' key is list of lists with values. This function converts described format to list of dictionary objects with column names as keys and values as values. Returns list of dictionary objects.
- Input parameter `data` (*list*, mandatory) - Dictionary-object that was returned by MOEX API.
- Input parameter `root_name ` (*string*, mandatory) - Key where interesting data is.

***

**_url_request**( request_url, *timeout=60*, *attempt_count=3*, *sleep_sec=60* ) - Internal function that hides code about retrying to get data by url. After failed attempt it sleeps for *sleep_sec* seconds. Returns parsed  object (from json) of MOEX API response.
- Input parameter `request_url` (*string*, mandatory) - URL that need to be retreived.
- Input parameter `timeout` (*integer*, optional) - Timeout of signle HTTP request in seconds. Default is 60.
- Input parameter `attempt_count` (*integer*, optional) - Count of attempts to retreive data using provided url. Default is 3.
- Input parameter `sleep_sec` (*integer*, optional) - Amount of seconds to sleep after failed attempt. Default is 60.

***

## BondsMOEXFilter
**filter_bonds_advanced**( bonds_list, filter_description_dict ) - 
- Input parameter `bonds_list` (*list*, mandatory) - 
- Input parameter `filter_description_dict` (*dictionary*, mandatory) - 

***

**filter_bonds_by_expiration_date**( bonds_list, upper_bound, *bottom_bound=None, filter_infinity=True, use_offer_date=False* )
- Input parameter `bonds_list` (*list*, mandatory) - 
- Input parameter `upper_bound` (*datetime*, mandatory) - 
- Input parameter `bottom_bound` (*datetime*, optional) - 
- Input parameter `filter_infinity` (*boolean*, optional) - 
- Input parameter `use_offer_date` (*boolean*, optional) - 

***

**filter_bonds_by_value**( bonds_list, upper_bound, *bottom_bound=None* ) - Function that excludes from list of dictionary-objects with info about bonds entries that have bond value (initial price) more than provided upper bound (or less than provided bottom bound additionally). Returns filtered list of dictionary-objects with info about bonds: every dictionary object corresponds to one bond.
- Input parameter `bonds_list` (*list*, mandatory) - List of dictionary-objects with info about bonds: every dictionary object corresponds to one bond. At this step every dictionary-object in list should have key 'FACEVALUE' (this key is presented after `get_bonds_info` function).
- Input parameter `upper_bound` (*integer*, mandatory) - The highest value (including this value) of bond that is suitable for you. Everything that has value more than this will be filtered out.
- Input parameter `bottom_bound` (*integer*, optional) - The lowest value (including this value) of bond that is suitable for you. Everything that has value less than this will be filtered out.

***

**filter_bonds_by_qualification**( bonds_list ) - Function that excludes from list of dictionary-objects with info about bonds entries that are for qualified investors (have value 1 under 'ISQUALIFIEDINVESTORS' key). Returns filtered list of dictionary-objects with info about bonds: every dictionary object corresponds to one bond.
- Input parameter `bonds_list` (*list*, mandatory) - List of dictionary-objects with info about bonds: every dictionary object corresponds to one bond. At this step every dictionary-object in list should have key 'ISQUALIFIEDINVESTORS' (this key is presented after `enrich_bonds_description` function).

***

**filter_bonds_by_amortization**( bonds_list ) - Function that excludes from list of dictionary-objects with info about bonds entries that have amortization (have more than one object under 'amortizations' key). Returns filtered list of dictionary-objects with info about bonds: every dictionary object corresponds to one bond.
- Input parameter `bonds_list` (*list*, mandatory) - List of dictionary-objects with info about bonds: every dictionary object corresponds to one bond. At this step every dictionary-object in list should have key 'amortizations' (this key is presented after `enrich_bonds_payments` function).

***

**filter_bonds_by_offer**( bonds_list ) - Function that excludes from list of dictionary-objects with info about bonds entries that have offer (have value other than None under 'OFFERDATE' key). Returns filtered list of dictionary-objects with info about bonds: every dictionary object corresponds to one bond.
- Input parameter `bonds_list` (*list*, mandatory) - List of dictionary-objects with info about bonds: every dictionary object corresponds to one bond. At this step every dictionary-object in list should have key 'OFFERDATE' (this key is presented after `get_bonds_info` function).


***

**filter_bonds_by_null_price**( bonds_list ) - Function that excludes from list of dictionary-objects with info about bonds entries that have no data about previous price (have None-value under 'PREVPRICE' key). Returns filtered list of dictionary-objects with info about bonds: every dictionary object corresponds to one bond.
- Input parameter `bonds_list` (*list*, mandatory) - List of dictionary-objects with info about bonds: every dictionary object corresponds to one bond. At this step every dictionary-object in list should have key 'PREVPRICE' (this key is presented after `get_bonds_info` function). 

***

**filter_bonds_without_sales**( bonds_list, *threshold_deal=10, threshold_amount=50* )
- Input parameter `bonds_list` (*list*, mandatory) - 
- Input parameter `threshold_deal` (*integer*, optional) - 
- Input parameter `threshold_amount` (*integer*, optional) - 

***

**filter_bonds_by_isin_blacklist**( bonds_list, black_list )
- Input parameter `bonds_list` (*list*, mandatory) - 
- Input parameter `black_list` (*list*, mandatory) - 

***

**check_specific_bond_existence**( bonds_list, isin )
- Input parameter `bonds_list` (*list*, mandatory) - 
- Input parameter `isin` (*string*, mandatory) - 

***

**get_specific_bond**( bonds_list, isin )
- Input parameter `bonds_list` (*list*, mandatory) - 
- Input parameter `isin` (*string*, mandatory) - 

***

**check_not_offer** ( bond ) - Function that checks if bond has offer or not. Under the hood the function checks if input object has value other than None under 'OFFERDATE' key. Returns *True* if bond has no offer, *False* if bond has offer, *None* if there was some error.
- Input parameter `bond` (*dictionary*, mandatory) - Dictionary-object with info about bond. At this step dictionary-object should have key 'OFFERDATE' (this key is presented after `get_bonds_info` function).

***

**check_not_amortization** ( bond, *ignore_last_step=True* ) - Function that checks if bond has amortization or not (has more than one object under 'amortizations' key). By default bond that has amortization, but has no amortization payments in future (only one payment is left at expiration date) will be marked as bond that has no amortization (return value will be *True*). This behaviour can be changed by specifying optional parameter *ignore_last_step*. Returns *True* if bond has no amortization, *False* if bond has amortization, *None* if there was some error.
- Input parameter `bond` (*dictionary*, mandatory) - Dictionary-object with info about bond. At this step dictionary-object should have key 'amortizations' (this key is presented after `enrich_bonds_payments` function).
- Input parameter `ignore_last_step` (*boolean*, optional) - Defines how will be treated bonds with amortization, but only one payment left (at expiration date). If set to True, such bond will be marked as bond without amortization. If set to False, such bond will be marked as bond with amortization. Default is True.

***

**_safe_get_time** (input_object, key, *time_format='%Y-%m-%d'* ) - Internal function that hides try-except cases about converting time. Returns datetime object if parsing successeded or None if there was some error.
- Input parameter `input_object` (*dictionary*, mandatory) - Dictionary that contains datetime for parsing under `key` key.
- Input parameter `key` (*string*, mandatory) - Key that is used to find datetime for parsing in `input_ibject` dictionary.
- Input parameter `time_format` (*string*, optional) - Sting representation of time format for `strptime` function. Default is '%Y-%m-%d'.

***

## BondsCustomCalculationAndFilter
**calculate_bonds_profit**( bonds_list, commission_ratio )
- Input parameter `bonds_list` (*list*, mandatory) - 
- Input parameter `commission_ratio` (*float*, mandatory) - 

***

**calculate_bond_profit**( bond, commission_ratio )
- Input parameter `bond` (*dictionary*, mandatory) - 
- Input parameter `commission_ratio` (*float*, mandatory) - 

***

**calculate_bond_profit_old**( bond, commission_ratio )
- Input parameter `bond` (*dictionary*, mandatory) - 
- Input parameter `commission_ratio` (*float*, mandatory) - 

***

**enrich_bonds_emitter_local**( bonds_list, *local_db_name='emitters.db'* )
- Input parameter `bonds_list` (*list*, mandatory) - 
- Input parameter `local_db_name` (*string*, mandatory) - 

***

**filter_bonds_by_profit_ratio**( bonds_list, bottom_bound, *upper_bound=None* )
- Input parameter `bonds_list` (*list*, mandatory) - 
- Input parameter `bottom_bound` (*float*, mandatory) - 
- Input parameter `upper_bound` (*float*, optional) - 

***

**filter_bonds_by_emitter**( bonds_list )
- Input parameter `bonds_list` (*list*, mandatory) - 

***

**force_moex_mistakes**( bonds_list, *mistakes_dict=None* )
- Input parameter `bonds_list` (*list*, mandatory) - 
- Input parameter `mistakes_dict` (*dictionary*, mandatory) - 

***

**calculate_bond_profit_simple** ( bond, commission_ratio, today, *tax_ratio=0.13* ) - Function that calculates profit ratio for simple bonds (with neither offer nor amortization). Details about how calculation is performed can be found on page [[Profit calculation method description](https://github.com/MaLevi4/MOEXBondScrinner/wiki/Profit-calculation-method-description)]. Returns two values: *float* profit year ratio and *string* description about coupons knowledge ('predefined' if all coupons are known now; 'extrapolated' - if not).
- Input parameter `bond` (*dictionary*, mandatory) - Dictionary-object with info about bonds. It should contain keys 'PREVPRICE', 'FACEVALUE', 'ACCRUEDINT', 'coupons', 'MATDATE' (this keys are presented after `enrich_bonds_description` and `enrich_bonds_payments` functions).
- Input parameter `commission_ratio` (*float*, mandatory) - Commision ration that is taken by your broker and by stock exchange. If it is 5% you should specify 0.05.
- Input parameter `today` (*datetime*, mandatory) - Datetime object that represents day when you are going to buy the bond. It is needed to determine how long will you hold the bond.
- Input parameter `tax_ratio` (*float*, optional) - Country taxex for your income. Default is 13%.


***

**_convert_list_to_calendar**( input_list, date_field_name, value_field_name )
- Input parameter `input_list` (*list*, mandatory) - 
- Input parameter `date_field_name` (*string*, mandatory) - 
- Input parameter `value_field_name` (*string*, mandatory) - 

***

## BondsCSVWriter
**output_csv**( bonds_list, *remove_offer_date=False, filename='result.csv'* ) - Function to save bonds list after all filtering into .csv file. Returns nothing.
- Input parameter `bonds_list` (*list*, mandatory) - List of bonds, that will be saved into .csv file
- Input parameter `remove_offer_date` (*boolean*, optional) - If set to True, removes column OFFER_DATE from output. Default is 'False'
- Input parameter `filename` (*string*, optional) - Filename for csv ouput. Default is 'result.csv'

***

**_localize_floats**( input_dict ) - Internal function to change foat delimeter from dot ('.') to comma (','). Replaces all float type values in input dictionary with their string representation with comma. Returns transformed dictionary.
- Input parameter `input_dict` (*dictionary*, mandatory) - dictionary to modify.