# Product Recommendation System Using Customer Purchase History

## Project Overview
This project demonstrates a Big Data-based product recommendation system using retail transaction data. It integrates Hadoop, HDFS, MapReduce and PySpark to analyse customer purchasing behaviour and generate product recommendations.

The system identifies customers with similar purchase patterns and recommends products that similar customers have purchased.

## Technologies Used
- Python 3
- Pandas
- Apache Hadoop 3.3.6
- HDFS
- Hadoop Streaming / MapReduce
- PySpark 4.0.4
- Google Colab
- Google Drive

## Dataset
**UCI Online Retail Dataset**

Source: https://archive.ics.uci.edu/dataset/352/online+retail

A sample of 5,000 transaction records was used.

## Project Workflow
1. Data loading and preprocessing.
2. Removal of missing values and invalid transactions.
3. Uploading cleaned data to HDFS.
4. Product purchase aggregation using Hadoop MapReduce.
5. Identification of frequently purchased product pairs.
6. Customer-product matrix creation using PySpark.
7. Similar customer identification using Bucketed Random Projection LSH.
8. Generation and ranking of product recommendations.
9. Exporting recommendation results to CSV.

## Project Results

| Metric | Result |
|---|---:|
| Initial sample | 5,000 rows |
| Cleaned records | 3,725 |
| Customer-product interactions | 3,259 |
| Unique customers | 179 |
| Product columns | 1,293 |
| Recommendation rows | 146 |

## Repository Contents
- `Big_Data_Mini_Project-2.ipynb` – Complete project implementation.
- `Mini_Project_Report.pdf` – Detailed project documentation.

## How to Run
1. Open the notebook using Google Colab.
2. Upload or connect the required Online Retail dataset.
3. Configure Hadoop and HDFS as described in the notebook.
4. Execute the data cleaning and MapReduce sections.
5. Run the PySpark recommendation workflow.
6. Export the generated recommendations.

**Note:** The notebook uses Google Colab and Google Drive paths. Hadoop installation files and the original dataset must be made available before execution.

## Limitations
- Uses a 5,000-row sample rather than the complete dataset.
- Recommendation scores represent neighbour support, not purchase probabilities.
- Approximate similarity search may miss some similar customers.
- Recommendation quality requires further evaluation.

## Future Improvements
- Evaluate recommendations using Precision@5 and Recall@5.
- Improve recommendation ranking.
- Expand the dataset.
- Develop a dashboard for recommendation analytics.

## Academic Project
**Subject:** Big Data Technologies  
**Programme:** MBA – Business Analytics  
**Institution:** Apex Institute of Management, Chandigarh University
