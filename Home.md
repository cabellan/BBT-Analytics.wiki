### The BIG Bell test: analysing the human randomness dataset

In this repository we put some example scripts to process the data that was collected during the BIG Bell test project from _the bellsters_. There are ~1 million missions played.

Description of the examples are find with comments in each file, but the overall idea is:
+ process_dataset.py: you use this code to process a given dataset (either the raw data or some new dataset that you created with custom metrics and calculations).
+ process_dataset_filtering.py: you use this code to process a given dataset as above, but before putting all the data together, you can filter
+ add_metric_dataset.py: it is used to add a new metric to the dataset. 