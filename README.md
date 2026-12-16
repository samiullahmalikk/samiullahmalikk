# Samiullah Malik

I build and operate real-time market data pipelines and cloud data warehouses for financial applications.

[![Synthetic trades flow from Market feed through Ingestion and Kafka, queue before Flink when it slows, then drain through TimescaleDB to the Price API as Flink catches up.](assets/market-data-pipeline.gif)](https://samiullahmalikk.vercel.app/#pipeline)

[Run the demo and see what happens when Flink falls behind.](https://samiullahmalikk.vercel.app/#pipeline)

[![Simulated NVDA trades form one-minute candlesticks. Each trade updates the close and volume, and the wicks show the high and low.](assets/market-candles.gif)](https://samiullahmalikk.vercel.app/work/real-time-market-data/)

[Inspect the trades behind each candle.](https://samiullahmalikk.vercel.app/work/real-time-market-data/)

## Selected projects

| Project | What it does |
| --- | --- |
| [Stock market streaming](https://github.com/samiullahmalikk/stock-market-realtime-streaming-kafka) | A Python producer sends stock index records to Kafka. A consumer reads them and writes prices and trading volumes to MySQL. |
| [PostgreSQL batch pipeline](https://github.com/samiullahmalikk/batch-streaming-postgreSQL) | An Airflow workflow tracks the last processed record and appends new sales data from PostgreSQL to CSV. |
| [Serverless thumbnail generator](https://github.com/samiullahmalikk/Thumbnail_Generator_AWS_CDK) | An S3 upload triggers a Lambda function that resizes the image with Sharp. The infrastructure is defined in TypeScript with AWS CDK. |
| [GDP by country](https://github.com/samiullahmalikk/Countries_by_GDP_ETL) | A Python ETL pipeline extracts an HTML table, converts GDP figures to billions of US dollars, and writes the results to CSV and SQLite. |

## Earlier work

I joined GitHub in 2019 as [@Samiullahmalik17](https://github.com/Samiullahmalik17). This is my current account. My earlier public projects are available here with their original commit history.
