# How to Run the Code

### Steps to Run

1. Make sure you have Python (3.8+) and Jupyter Notebook or Google Colab ready.  
2. Put the notebook file (TSAD.ipynb) and the dataset file (ec2\_cpu\_utilization.csv) in the same folder.  
   Open the notebook and check the cell where the dataset is loaded.  
   You’ll see a line like this:  
    DATA\_PATH \= "/path/to/ec2\_cpu\_utilization.csv"  
3. Just change the path above to where your dataset is stored on your system.  
    Example:  
    DATA\_PATH \= "ec2\_cpu\_utilization.csv"  
4. Run the notebook cell by cell from top to bottom.  
    It’ll clean the data, create new features, train both anomaly detection models, and show the results.  
5. Once it’s done, you’ll find:  
   Plots and visuals showing detected anomalies  
   Saved models and outputs inside a results\_ec2/ folder

 You’ll see where the models have anomalies.

