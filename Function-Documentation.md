## ```get_unit_df()``` 
Fetches all units present in both annex readers.
<br><sub> Returns Pandas dataframe containing all units from the API.
<br>
<br>

## ```get_class_df()``` 
Fetches all classifications present in both annex readers.
<br><sub> Returns Pandas dataframe containing all classifications from the API.
<br>
<br>

## ```get_year_df()``` 
Fetches all years present in both annex readers.
<br><sub> Returns Pandas dataframe containing all years from the API.
<br>
<br>

## ```get_gas_df()``` 
Fetches all gases present in both annex readers.
<br><sub>*Usage:*
<br>*Developer Notes:*
<br><sub> Returns Pandas dataframe containing all gases from the API.
<br>
<br>

## ```get_annex_df()```
Fetches annex and non-annex identification from the API. <br>'1' represents *annex* countries (**developed** countries as identified by the UN). <br>'0' represents *non-annex* countries (**developing** countries as identified by the UN). 
<br><sub> Returns Pandas dataframe containing annex and non-annex identification from the API.
<br>
<br>

## ```get_party_df()```
Fetches countries from annex and non-annex list from the API.
<br><sub> Returns Pandas dataframe containing countries from annex and non-annex lists in the API.
<br>
<br>

## ```get_measure_type_df()```
Fetches measurement types from annex and non-annex list from the API.
<br><sub> Returns Pandas dataframe containing all measurement types in the API.
<br>
<br>

## ```get_measure_df(measurement_type_df)```
Fetches measurements from annex and non-annex list from the API.
<br><sub> Returns Pandas dataframe containing all measurements in the API.
<br>
<br>

## ```get_category_df()```
Fetches categories from annex and non-annex list from the API.
<br><sub> Returns Pandas dataframe containing all categories in the API.
<br>
<br>

## ```get_query_df(category_df, annex_cutoff)```
Fetches all matching queries from annex and non-annex list from the API.
<br><sub> Returns Pandas dataframe containing all possible flexible queries through the API.
<br>
<br>
