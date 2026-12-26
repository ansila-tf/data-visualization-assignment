

Data Visualization

📌 Project Overview

This assignment focuses on data visualization using Python libraries such as Pandas, Matplotlib, and Seaborn. The Seaborn Taxis dataset is used to explore taxi trip data, handle missing values, and create different types of visualizations.

🎯 Objectives

* Load and explore the Taxis dataset.
* Identify and handle missing values.
* Perform data cleaning and preprocessing.
* Create different visualizations using Matplotlib and Pandas.
* Explore relationships between variables using Seaborn.

🛠️ Technologies & Libraries Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn

📂 Dataset

Dataset Name: Taxis Dataset

The built-in Taxis dataset from the Seaborn library is used in this assignment.

import seaborn as sns
df = sns.load_dataset("taxis")

📊 Tasks Performed

1. Dataset Loading

* Loaded the Taxis dataset using Seaborn.

2. Handling Missing Values

* Checked missing values in each column.
* Identified columns containing missing data.
* Imputed numerical missing values using Median.
* Imputed categorical missing values using Mode.
* Removed remaining rows containing missing values.

3. Visualizations using Matplotlib / Pandas Plot

1. Line Chart – Visualized fare over time using pickup timestamps.
2. Bar Chart – Displayed total fare for each pickup borough.
3. Pie Chart – Showed trip distribution by payment method.
4. Histogram – Visualized the distribution of taxi trip distances.
5. Box Plot – Displayed tip distribution for each pickup borough.

4. Visualizations using Seaborn

6. Count Plot – Visualized the number of trips in each pickup borough.
7. Scatter Plot – Explored the relationship between distance and fare.
8. Heatmap – Visualized correlations between numerical variables.
9. Pair Plot – Explored pairwise relationships between distance, fare, tip, and total.
10. Violin Plot – Compared fare distributions across payment methods.

📈 Key Learnings

* Understanding and handling missing values.
* Working with numerical and categorical data.
* Creating different types of charts and graphs.
* Understanding data distributions and correlations.
* Analyzing relationships between variables.
* Improving Python data visualization skills.

