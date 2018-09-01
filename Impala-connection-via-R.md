Here's a sample program to connect to imapla from R via implyr .


Sample Code:
``` r
library(odbc)
library(implyr)
library(dplyr)
drv <- odbc::odbc()
impala <- src_impala(
  drv = drv,
  driver = "/opt/cloudera/impalaodbc/lib/universal/libclouderaimpalaodbc.dylib", # driver url.
  host = "impala-internal.hmislynk.com",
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

