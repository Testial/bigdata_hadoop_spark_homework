# Big Data Homework — Hadoop & Spark

This project contains a Big Data assignment performed on the provided **cluster environment** using the **Jupyter notebook template** attached to the task.
The work demonstrates data processing using both **Hadoop Streaming (MapReduce)** and **Apache Spark (RDD)**.

## Project Description

The notebook performs a full Big Data workflow — from uploading datasets to HDFS to executing distributed computations.
All commands, Python scripts, and job logs are included in the notebook and can be reproduced by running all cells.

### Implemented Tasks

1. **HDFS Exploration**

   * Uploads datasets to HDFS and verifies successful placement using HDFS CLI commands.

2. **MapReduce Jobs (Hadoop Streaming)**

   * **Word Count:** Counts words longer than 4 characters in Shakespeare’s text.
   * **Max Income:** Finds maximum income for each company in each country.
   * **Most Visited Sites:** Determines the top-5 most visited websites per date.

3. **Spark RDD Implementations**

   * Re-implements all three MapReduce tasks using Spark RDD transformations.
   * Adds an extra Spark task: calculating **average salary per department** using `aggregateByKey`.

## Technologies Used

* Apache Hadoop (HDFS, Hadoop Streaming)
* Apache Spark (PySpark, RDD API)
* YARN cluster mode
* Python 3 (mapper/reducer scripts)
* Bash and Jupyter magics (`!`, `%%bash`, `%%writefile`)
* HDFS CLI and standard Unix utilities (`sort`, `grep`, `column`, `sed`)

## Datasets

* [Shakespeare text (English)](https://drive.google.com/file/d/19-ohhp5APaIgq5tjeyL9kC1vh0ur1Up9/view?usp=sharing)
* [Website visit logs (url;timestamp)](https://drive.google.com/file/d/1WXyq5WVSWwJYXPuH4kyAJ5mrR3XgfO_H/view?usp=sharing)
* [Companies income data (country;company;date;income)](https://drive.google.com/file/d/1CuUdGdrayqqO7OBYCRXwcJv64g6EhIzJ/view?usp=sharing)
* [Employees dataset](https://ru-msk-2.store.cloud.mts.ru/mts.edu/%D0%A8%D0%90%D0%94/Spark/employees.csv)
