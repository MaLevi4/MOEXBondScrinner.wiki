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
**load_or_retrieve**( *bonds_group_list=(7, 58)* )

**get_bonds_info**( bonds_group_list )

**get_bond_description**( sec_id )

**get_bond_payments**( sec_id )

**get_bonds_sales_history**( sec_id, *days_delta=15*)

**enrich_bonds_description**( bonds_list )

**enrich_bonds_payments**( bonds_list )

**enrich_bonds_sales_history**( bonds_list )

**dump_results_to_file**( bonds_list, filename, status )

**load_results_from_file**( filename )

**_convert_data_to_dict**( data, root_name )

## BondsMOEXFilter
**filter_bonds_advanced**( bonds_list, filter_description_dict )

**filter_bonds_by_expiration_date**( bonds_list, upper_bound, *bottom_bound=None, filter_infinity=True, use_offer_date=False* )

**filter_bonds_by_value**( bonds_list, upper_bound, *bottom_bound=None* )

**filter_bonds_by_qualification**( bonds_list )

**filter_bonds_by_amortization**( bonds_list )

**filter_bonds_by_offer**( bonds_list )

**filter_bonds_by_null_price**( bonds_list )

**filter_bonds_without_sales**( bonds_list, *threshold_deal=10, threshold_amount=50* )

**filter_bonds_by_isin_blacklist**( bonds_list, black_list )

**check_specific_bond_existence**( bonds_list, isin )

**get_specific_bond**( bonds_list, isin )
## BondsCustomCalculationAndFilter
**calculate_bonds_profit**( bonds_list, commission_ratio )

**calculate_bond_profit**( bond, commission_ratio )

**calculate_bond_profit_old**( bond, commission_ratio )

**enrich_bonds_emitter_local**( bonds_list, *local_db_name='emitters.db'* )

**filter_bonds_by_profit_ratio**( bonds_list, bottom_bound, *upper_bound=None* )

**filter_bonds_by_emitter**( bonds_list )

**force_moex_mistakes**( bonds_list, *mistakes_dict=None* )

**_convert_list_to_calendar**( input_list, date_field_name, value_field_name )
## BondsCSVWriter
**output_csv**( bonds_list, *remove_offer_date=False, filename='result.csv'* ) - Function to save bonds list after all filtering into .csv file. Returns nothing.
- Input parameter `bonds_list` (*list*, mandatory) - List of bonds, that will be saved into .csv file
- Input parameter `remove_offer_date` (*boolean*, optional) - If set to True, removes column OFFER_DATE from output. Default is 'False'
- Input parameter `filename` (*string*, optional) - Filename for csv ouput. Default is 'result.csv'

**_localize_floats**( input_dict ) - Internal function to change foat delimeter from dot ('.') to comma (','). Replaces all float type values in input dictionary with their string representation with comma. Returns transformed dictionary.
- Input parameter `input_dict` (*dictionary*, mandatory) - dictionary to modify.