# FTC Data Engineer Technical Interview - Movies Dataset

This repo contains the answer for Movies Dataset data engineering task. It was built using PySpark on Databricks Community Edition.

## Pipeline Overview
The pipeline uses a Medallion Architecture (Bronze and Conformed/Silver layers) to process Netflix and IMDB datasets.

* **01_bronze_ingestion.ipynb**: Uses the Kaggle API to automatically download the datasets, unzips them, handles basic cleaning, and saves the raw data as Delta tables.
* Note: Due to IMDB dataset schema differences on Kaggle, mock IMDB data matching the exact required schema (including 'personId' for directors) is dynamically generated to prove out the pipeline logic.
* **02_conformed_and_analytics.ipynb**: Merges the datasets based on the business rules. It deduplicates IMDB movies by score, picks the earliest director, and prioritizes IMDB ratings while falling back to Netflix ratings.
* Finally, it runs the required analytical queries.

## Setup Instructions
To run this code:
1. Import both files `.ipynb` notebooks into a Databricks workspace.
2. Update the Kaggle API credentials in Notebook 1 with your own keys. (I kept my own ones for testing purpose)
3. Run Notebook 1 first, and then notebook 2
