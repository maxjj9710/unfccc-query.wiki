## ```get_unit_df()``` 
### Fetches all units from both annex and non-annex readers of the API.

<br><sub>Returns Pandas dataframe containing all units from the API.


## ```get_class_df()``` 
### Fetches all classifications from both annex and non-annex readers of the API.

<br><sub>Returns Pandas dataframe containing all classifications from the API.


## ```get_year_df()``` 
### Fetches all years from both annex and non-annex readers of the API.

<br><sub>Returns Pandas dataframe containing all years from the API.


## ```get_gas_df()``` 
### Fetches all gases from both annex and non-annex readers of the API.

<br> **Note:** Gas units contain subscripts. Depending on what program is used to open the resulting .csv file, the subscripts could be parsed incorrectly. For example, using different versions of Office Excel could result in strange characters being displayed, but will look fine in something like notepad.
<br><sub> Returns Pandas dataframe containing all gases from the API.


## ```get_annex_df()```
### Creates an annex and non-annex identification dataframe to help seperate and identify which data belongs to which API reader.

<br>'1' represents *annex* countries (**developed** countries as identified by the UN).
<br>'0' represents *non-annex* countries (**developing** countries as identified by the UN). 
<br><sub> Returns Pandas dataframe containing annex and non-annex identification based on API.


## ```get_party_df()```
### Fetches countries from both annex and non-annex readers of the API.

<br> **Note:** Added "AnnexID" column to help indicate which countries belong to which annex.
<br><sub> Returns Pandas dataframe containing countries from annex and non-annex lists in the API.


## ```get_measure_type_df()```
### Fetches measurement types from both annnex readers' `measure_tree`.

<br> **Note:** `measure_tree` is a treelib object with a randomly generated root each time `unfccc_di_api.UNFCCCSingleCategoryApiReader()` is called. Hence, the auto-generated root needs to be re-referenced every time the API reader is called.
<br><sub> Returns Pandas dataframe containing all measurement types in the API.


## ```get_measure_df(mt_df)```
### Fetches measurements from both annnex readers' `measure_tree`. Requires the returned dataframe from `get_measure_type_df` as parameter `mt_df`.

<br> **Note:** Due to repeating measurement names with different IDs based on annex, added "AnnexID" column to help indicate which measurement came from which annex reader.
<br><sub> Returns Pandas dataframe containing all measurements in the API.


## ```get_category_df()```
### Fetches categories from both annex and non-annex readers of the API. Uses the helper method `format_category` to recursively transverse the `category_tree` object from the API. Categories with no prefix tags will have one created by appending the category name with its parent node's prefix tag.

<br> **Note:** Due to repeating category names with different IDs based on annex, added "AnnexID" column to help indicate which measurement came from which annex reader, as well as "Depth" column to represent its position in the tree. 
<br><sub> Returns Pandas dataframe containing all categories in the API as well as the cutoff index between the two annex readers' CategoryIDs.


## ```get_query_df(category_df, annex_cutoff)```
### Fetches all matching queries from both annex and non-annex readers of the API. Requires both the returned dataframe from `get_category_df` as parameter `category_df` and the returned cutoff index as `annex_cutoff`. Each query is made using all existing party codes of the annex reader as well as one CategoryID, and stored key-value pair alongside the CategoryID used to fetch the query.

<br><sub> Returns a tuple containing all fetchable query results through the API.
