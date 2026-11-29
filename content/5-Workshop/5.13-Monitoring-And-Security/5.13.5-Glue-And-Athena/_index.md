---
title: "Glue and Athena"
weight: 5
chapter: false
pre: " <b> 5.13.5. </b> "
---

## 1. Create the database and table

1. Open **Amazon Athena → Query editor** in `ap-southeast-1`. Under **Settings → Manage**, set query result location to `s3://btb-alb-logs-357646930356-ap-southeast-1-an/athena-results/`.

2. Open the `docs/ALB_ACCESS_LOGS_ATHENA.sql` file in the project source materials. Run `CREATE DATABASE IF NOT EXISTS btb_logs`.

3. Copy the `CREATE EXTERNAL TABLE` statement. Replace both `LOCATION` and `storage.location.template` with the workshop bucket and account; retain `${day}` at the end of the template.

4. Use path `s3://btb-alb-logs-357646930356-ap-southeast-1-an/alb/AWSLogs/357646930356/elasticloadbalancing/ap-southeast-1/`, set `projection.day.range` to start on the first log date, run the statement, and check the table in Glue Data Catalog.

## 2. Query

1. Run the following in Athena:

```sql

SELECT count(*) AS requests FROM btb_logs.alb_access_logs;

```

2. Run the example queries in the SQL file to inspect requests, errors, and response times.

![Configuration screenshot](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.5-Glue-And-Athena/5.13.5.png)
