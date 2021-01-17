# MOEXBondScrinner documentation
## Short classes description
All 4 classes contain only static methods and are used only for logical segregation of functions and for usage convenience.
| Class | Description |
| ------ | ------ |
| **BondsMOEXDataRetriever** | Class that contains functions for retrieve data from MOEX API and save this data to local file. |
| **BondsMOEXFilter** | Class that contains functions for filtering list of bonds using only data from MOEX API. |
| **BondsCustomCalculationAndFilter** | Class that contains functions for enrichment list of bonds with additional data (emitters info and profit ratio) and for filtering using this additional data. |
| **BondsCSVWriter** | Class that contains functions for writing output to .csv file. |
## Functions description
### BondsMOEXDataRetriever
load_or_retrieve

get_bonds_info

get_bond_description

get_bond_payments

get_bonds_sales_history

enrich_bonds_description

enrich_bonds_payments

enrich_bonds_sales_history

dump_results_to_file

load_results_from_file

_convert_data_to_dict

### BondsMOEXFilter
filter_bonds_advanced

filter_bonds_by_expiration_date

filter_bonds_by_value

filter_bonds_by_qualification

filter_bonds_by_amortization

filter_bonds_by_offer

filter_bonds_by_null_price

filter_bonds_without_sales

filter_bonds_by_isin_blacklist

check_specific_bond_existence

get_specific_bond
### BondsCustomCalculationAndFilter
calculate_bonds_profit

calculate_bond_profit

calculate_bond_profit_old

enrich_bonds_emitter_local

filter_bonds_by_profit_ratio

filter_bonds_by_emitter

force_moex_mistakes

_convert_list_to_calendar
### BondsCSVWriter
output_csv

_localize_floats
## Emitters enrichment description
