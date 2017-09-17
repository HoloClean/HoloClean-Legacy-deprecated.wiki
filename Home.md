# Classes

## Dataset class
This class just handle the format of cleaning job!

member: a list of 9 handler:
`
  [0]handler of whole data: C

  [1]handler of clean part of data: C_clean

  [2]handler of label of the clean data: Y_clean

  [3]handler of don't know data : C_dk

  [4]handler of label of the don't know data: Y_init

  [5]handler of predicted label of the don't know data: Y_pred

  [6]handler of domain of the don't know data:Domain

  [7]handler of the Weights: W

  [8]handler of the feature vectors: X
'
constructor:

   __init__: create an empty list for handlers

## Dataengine class

This class do the action that need to connect with the mysql database

member:

    connector: configuration for connecting to the database

    dataset: a list of dataset class

constructor:

 __init__: open an connection to mysql database

methods:

    register(Dataframe,table_name): This method registers the dataframe to the database with the table table_name

    load(dataset): This method return a dataframes when it gets a dataset handler

    retrive(dataframe,sql): This method takes dataframe and sql query and return dataframe

    add(dataset handler, pandas_dataframes): This method add a pandas_dataframe to the database with the dataset_handler



