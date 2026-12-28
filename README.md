# YouTube Trending Data Pipeline

A batch pipeline on AWS that turns the [Kaggle YouTube trending dataset](https://www.kaggle.com/datasets/datasnaek/youtube-new) (CSV statistics and JSON category files for 10 regions) into partitioned Parquet ready for SQL and dashboards.

```mermaid
flowchart LR
    A[CSV statistics] --> B[(S3 raw)]
    C[JSON categories] --> B
    B -->|CSV| D[Glue PySpark job]
    B -->|JSON| E[Lambda]
    D --> F[(S3 cleansed: Parquet)]
    E --> F
    F --> G[Athena]
    G --> H[QuickSight]
```

## What the code does

- **Loads raw files** into S3, with statistics split into one `region=` folder per country (`S3_commands.sh`).
- **Flattens category JSON** to Parquet and registers the table in the Glue Data Catalog, from an S3-triggered Lambda (`lambda.py`).
- **Cleans statistics** in a Glue PySpark job (`glue_statistics_job.py`): sets column types, drops null fields and writes Parquet partitioned by region. The job currently filters to Canada, Great Britain and the United States.

The cleansed tables are queried with Amazon Athena and reported in Amazon QuickSight.

**Built with:** Python, PySpark, AWS S3, Glue, Lambda, Athena, QuickSight, IAM.
