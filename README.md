# Cybersecurity Data Analysis Using Pandas

## Project Overview

This project focuses on analysing a cybersecurity dataset using **Python and Pandas**. It involves data inspection, cleaning, manipulation, and Exploratory Data Analysis (EDA) to understand patterns and trends in cybersecurity activities.

The dataset contains 40,000 records and 25 columns, covering network traffic, cyberattack types, severity levels, and security response actions.

The project demonstrates practical applications of Pandas for handling real-world structured data and extracting meaningful insights.

## Project Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing values.
- Check for duplicate records and data inconsistencies.
- Perform data manipulation and analysis using Pandas.
- Explore different cyberattack types and severity levels.
- Analyse network traffic and response actions.
- Present findings through data visualisations.

## Dataset Information

- **Dataset:** Cyber Security Attacks
- **Source:** [Kaggle – Cyber Security Attacks](https://www.kaggle.com/datasets/teamincribo/cyber-security-attacks)
- **Creator:** Incribo
- **Records:** 40,000
- **Columns:** 25
- **Licence:** Apache License 2.0

## Tools and Libraries

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning and Preparation

- Inspected the dataset structure and data types.
- Converted the Timestamp column into datetime format.
- Identified and investigated missing values.
- Handled missing values using appropriate replacement methods.
- Checked for duplicate records.

## Exploratory Data Analysis (EDA)

Performed exploratory analysis using Pandas to investigate:

- Distribution of attack types.
- Distribution of severity levels.
- Security response actions.
- Network traffic patterns.
- Relationships between different dataset attributes.

## Key Findings

- The dataset contains three attack categories: DDoS, Malware, and Intrusion.
- The attack categories have relatively similar record counts.
- Medium is the most frequent severity level.
- Blocked is the most common response action.

## How to Run the Project

1. Clone or download this repository.
2. Download the dataset from the Kaggle source.
3. Place the CSV file in the same directory as the notebook.
4. Install the required libraries:

   `pip install pandas matplotlib seaborn jupyter`

5. Open Jupyter Notebook and run `Cybersecurity_Data_Analysis.ipynb`.

## Repository Contents

- `Cybersecurity_Data_Analysis.ipynb` – Data cleaning, Pandas operations, EDA, and visualisations.
- `README.md` – Project documentation.

## Dataset Licence and Attribution

The dataset was created by Incribo and is available under the Apache License 2.0, as stated on its Kaggle source page. Please refer to the original dataset page for licence details.
