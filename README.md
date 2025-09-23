# Report: Big Data Analytics Projects

### Repository Status

| Stars | Forks | Watchers | Languages |
| :---: | :---: | :---: | :---: |
|   1   |   0   |    0     | Jupyter Notebook (100.0%) |

<br>

## Projects Overview

The repository is structured into seven distinct projects, each contained in its own folder. Based on the folder names, the projects appear to be a progressive series of exercises and analyses using PySpark.

| # | Project Folder Name                                         | Inferred Focus                                                              |
| - | ----------------------------------------------------------- | --------------------------------------------------------------------------- |
| 1 | `1.PySpark_Even_Number_Filter`                              | A simple exercise in filtering even numbers using PySpark.                  |
| 2 | `2.PySpark_Student_Data_Analysis_with_RDDs`                 | Student data analysis using PySpark RDDs (Resilient Distributed Datasets).  |
| 3 | `3.Exploring_and_Transforming_Data_with_PySpark_DataFrames` | Techniques for exploring and transforming datasets with PySpark DataFrames. |
| 4 | `4.Basic_Operations_on_PySpark_DataFrames`                  | Core operations on PySpark DataFrames (select, filter, aggregation, etc.).  |
| 5 | `5.Data_Sampling_in_PySpark_DataFrames`                     | Methods for sampling and subsetting data in PySpark DataFrames.             |
| 6 | `6.Performing_Analytical_Operations_in_PySpark`             | Performing higher-level analytical operations in PySpark.                   |
| 7 | `7.Employee_Data_Analytics(Mini Project)`                   | A mini-project focusing on employee data analysis using PySpark.            |


## Technology Stack

*   **Language**: The repository consists of **100% Jupyter Notebook** files.
*   **Core Framework**: **PySpark**,**Matplotlib**,**Matplotlib**,**Pandas**,**Seaborn**

## Getting Started

The following instructions are a general guide for running the projects in this repository. This information is not contained in the provided sources and is based on standard practices for working with PySpark in Jupyter Notebooks.

#### **Prerequisites**

You will need a local environment with the following installed:
*   Python 3.x
*   Apache Spark
*   Java Development Kit (JDK) 8 or 11 or 17 or 21
*   Jupyter Notebook or JupyterLab

#### **Installation & Setup**

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/Subhapreet21/Big_Data_Analytics_Projects.git
    ```
2.  **Navigate to the project directory:**
    ```sh
    cd Big_Data_Analytics_Projects
    ```
3.  **Install PySpark:**
    ```sh
    pip install pyspark
    ```
4.  **Launch Jupyter:**
    ```sh
    jupyter notebook
    ```
5.  From the Jupyter interface in your browser, navigate to any of the project folders (e.g., `1.Office_Employee_Data_Analytics`) and open the `.ipynb` notebook file to view and execute the code.

## Workflow Flowchart

Please note that the provided sources do not contain enough detail to create specific flowcharts for the projects. The code and logic within each notebook are required to map out the exact data flow.

However, a **generic data analytics workflow**, which these projects likely follow, can be represented as follows. This is a conceptual illustration and not based on the source material.

```mermaid
graph TD;
    A[Start: Define Problem] --> B[Data Ingestion <br> e.g., Read CSV/JSON];
    B --> C[Data Preprocessing & Cleaning <br> e.g., Handle missing values];
    C --> D[Data Transformation <br> e.g., Filter, GroupBy, Aggregate];
    D --> E[Analysis & Modeling <br> e.g., Perform analytical operations];
    E --> F[Result Visualization/Output <br> e.g., Show DataFrames, Save results];
    F --> G[End];
```
