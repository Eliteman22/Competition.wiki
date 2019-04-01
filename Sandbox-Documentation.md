## getFullDataset(datasetName, returns)
    **datasetName** -> The name of the dataset you are looking to pull.
    **returns** (default="pandas") -> The return object you are looking to get back.
         Options: "pandas", "dask"
    **Example**:
    `from battlefin import BattleFin
     bf = BattleFin()
     df = bf.getFullDataset('ensemble_testset',returns='pandas')`


***
## get(datasetName, date_column, start_date, end_date, search_column, search_value, rows, returns)