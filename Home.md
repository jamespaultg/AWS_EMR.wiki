Welcome to the my wiki on AWS_EMR!

Learn to run a Map Reduce program(using Python) in the Amazon cloud EMR service

Athena - Interactive SQL query of the AWS S3 object
I thought of checking the results of the Python Map Reduce scripts(read the Readme file to know more details on this), by querying the ETL results(several files) which is stored in AWS S3.

Came across Athena - It is an interactive query service that makes it easy to analyze data in Amazon S3 using standard SQL. Athena is serverless, so there is no infrastructure to setup or manage, and you can start analyzing data immediately.

Very easy to get started. Athena has a tutorial. Using this tutorial, within 20mins I learnt to create the table, query the required results from S3.

Query that I ran:
````SQL
SELECT *
FROM 
    (SELECT sender,
         count(sender) AS interactions
    FROM etl_results
    WHERE sender LIKE ('%@enron%')
            AND recipient NOT LIKE ('%@enron%')
            AND (datetimestamp LIKE ('2001-09-05%')
            OR datetimestamp LIKE ('2001-09-06%')
            OR datetimestamp LIKE ('2001-09-07%')
            OR datetimestamp LIKE ('2001-09-08%'))
    GROUP BY  sender )
WHERE interactions > 1
order by interactions desc
````
The results from Athena can be exported as CSV files

There are some interesting blogs too to get started - https://aws.amazon.com/blogs/aws/amazon-athena-interactive-sql-queries-for-data-in-amazon-s3/
