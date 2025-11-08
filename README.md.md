====================================

Projekt: Analyse von Verkehrsdaten in Deutschland

Student: Anass Zahraoui

====================================



**This project analyzes train delay patterns in Germany using a dataset derived from Deutsche Bahn APIs, published on Kaggle.**



The work is divided into three main parts:



1\. 01\_data\_loading\_and\_cleaning.ipynb  

&nbsp;  - Loads and cleans the raw dataset (about 2 million records).  

&nbsp;  - Removes missing or unrealistic values.  

&nbsp;  - Prepares new columns (hour, weekday, month) for analysis.  

&nbsp;  - Saves the cleaned file as "db\_delays\_ready.csv".



2\. 02\_descriptive\_analysis.ipynb  

&nbsp;  - Performs descriptive analysis of train delays.  

&nbsp;  - Includes trends by hour, weekday, and station.  

&nbsp;  - Shows delay severity categories and heatmaps.  

&nbsp;  - Identifies the busiest and most delayed stations.  

&nbsp;  - Saves visualizations and tables for the report.  



3\. (In progress) 03\_prediction\_model.ipynb  

&nbsp;  - Builds a simple model to predict if a train will be delayed by more than 5 minutes.  

&nbsp;  - Uses Logistic Regression and Random Forest classifiers.  

&nbsp;  - Evaluates models with accuracy, precision/recall, ROC-AUC, and confusion matrices.  



Folder structure:

\- data/ : contains the raw and cleaned datasets.

\- outputs/ : contains generated plots, figures, tables, and maps.

\- notebooks/ : contains the Jupyter notebooks.



Notes:

\- The dataset covers one week (08–14 July 2024), so results represent short-term delay patterns only.

\- All analyses were performed using Python (pandas, matplotlib, seaborn, scikit-learn, folium).



End of file.



