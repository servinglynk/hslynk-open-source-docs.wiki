To connect to the HSLynk Big Data Warehouse with R or R Studio, etc., the best way is using Impala (as opposed to Hive).


Here's a sample program to connect to Impala from R via Implyr .


Sample Code (for Mac):
``` r
library(odbc)
library(implyr)
library(dplyr)
drv <- odbc::odbc()
impala <- src_impala(
  drv = drv,
  driver = "/opt/cloudera/impalaodbc/lib/universal/libclouderaimpalaodbc.dylib", # driver url.
  host = "HOST",
  port = 21050,
  database = "db",
  uid = "usename",
  pwd = "password",
  UseSasl=1,
  AuthMech=3
)
src_tbls(impala)
client_tbl <- tbl(impala, sql("SELECT dedup_client_id FROM client"))
client_tbl
```

