## Sandbox Documentation

### getFullDataset(_datasetName, returns_)  
Returns the full dataset, may fail if the dataset is too big to pull into memory.  
 
**datasetName** -> The name of the dataset you are looking to pull.  
**returns** _(default="pandas")_ -> The return object you are looking to get back.
     Options: "pandas", "dask"  

**Example**:  
`from battlefin import BattleFin  `  
`bf = BattleFin()  `  
`df = bf.getFullDataset('ensemble_testset',returns='pandas')`  


***
### get(_datasetName, date_column, start_date, end_date, search_column, search_value, rows, returns_)  
Returns a portion of the dataset, this is very useful with large datasets.  

**datasetName** -> The name of the dataset you are looking to pull.
**date_column** _(optional)_-> If you want to filter the dataset by dates, you need to specify which column you will be using. You can use the getDateColumn method to pull the date columns from a dataset.
**start_date** _(optional)_ -> Start date to filter from.  
    _Expected:_ String  
    _Format:_ `YYYY-mm-dd`  
**end_date** _(optional)_ -> Date to filter to.
    _Expected:_ String  
    _Format:_ `YYYY-mm-dd`  
**search_column** _(optional)_ -> You must define the column you will filter the dataset from  
    _Expected_: String  
**search_value** _(optional)_ -> Value to search for in the search_column.  
    _Expected_: String  
**rows** _(optional)_ -> Number of rows to pull from the selection.  
    _Expected_: Integer  
**returns** _(default="pandas")_ -> The return object you are looking to get back.  
     _Options:_ "pandas", "dask"  

**Example**:  
`from battlefin import BattleFin  `  
`bf = BattleFin()  `  
`df = bf.get('ensemble_testset', date_column='date', start_date='2017-01-01', end_date='2018-01-01', search_column='ticker', search_value='TSLA', rows=1000, returns='pandas')`  
***
### getColumns(_datasetName_)
Returns the columns in a particular dataset  

**datasetName** -> The name of the dataset whose columns you want to browse.  

**Example:**  
`from battlefin import BattleFin  `  
`bf = BattleFin()  `  
`bf.getColumns('ensemble_testset')`  
***
### getDateColumns(_datasetName_)
Returns the columns that have _datetime_ values in a particular dataset. 

**datasetName** -> The name of the dataset whose columns you want to browse.  

**Example:**  
`from battlefin import BattleFin  `  
`bf = BattleFin()  `  
`bf.getDateColumns('ensemble_testset')`  
***  

### getDatasets()  
Returns the datasets that you are entitled to use. You can copy and paste these names into the get methods in order to actually get them into your environment.  

**Example:**  
`from battlefin import BattleFin  `  
`bf = BattleFin()  `  
`bf.getDatasets()`  
***  

### getDistinctValues(_datasetName, column_)  
Returns up to 50 distinct values for a column.  

**datasetName** -> The name of the dataset whose columns you want to browse.  
**column** -> The column you want to get distinct values for.  

**Example:**  
`from battlefin import BattleFin  `  
`bf = BattleFin()  `  
`bf.getDistinctVales('test_dataset', 'test_column')`    
***  

### educationalTrackSubmit(_fileName_)  
Submits a file name for the educational track. Use this to submit the data samples.  

**fileName** -> full name of the file you want to submit a sample of.  
**Example:**  
`from battlefin import BattleFin  `  
`bf = BattleFin()  `  
`bf.educationalTrackSubmit('webscraping_sample.csv')`    

