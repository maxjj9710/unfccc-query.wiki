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
<br><sub> Returns Pandas dataframe containing all gases from the API.
<br>
<br>

## ```get_annex_df()```
<br><sub> 
<br>
<br>

## ```get_party_df()```
<br><sub> 
<br>
<br>

To be included:
    # measure_type_df = get_measure_type_df()
    # measure_type_df.to_csv('./all_measures_types.csv')
    # measure_df = get_measure_df(measure_type_df)
    category_df, annex_cutoff = get_category_df()
    print(category_df)
    # query_df = get_query_df(category_df, annex_cutoff)
    #