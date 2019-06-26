To connect to the HSLynk Big Data Warehouse with R, RStudio, etc., the best way is using Impala (as opposed to Hive).

First, you need to install the correct driver for Impala, onto your system. 
 Windows, Mac, and Linux are supported by Cloudera. 
 See https://www.cloudera.com/documentation/other/connectors/impala-odbc/2-5-13/Cloudera-ODBC-Driver-for-Impala-Install-Guide-2-5-13.pdf

You also need credentials and the correct database ID to connect to (contact HSLynk Support).  Trying to connect to database="default" will not work, and you'll get an authentication error from the driver.

Lastly, for tools like RStudio which don't currently offer Secure Sockets connections, built into the software, you need to connect over a VPN.  We recommend OpenVPN.  Contact HSLynk Support for assistance setting that up.

Here's a sample program to connect to Impala from R via Implyr (make sure you are doing this through your VPN).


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
  uid = "username",
  pwd = "password",
  UseSasl=1,
  AuthMech=3
)
src_tbls(impala)
client_tbl <- tbl(impala, sql("SELECT dedup_client_id FROM client"))
client_tbl
```
Note: for Windows instead of src_tbls(), it may be necessary to do:
```dbGetQuery(impala, 'show tables')``` to show all the tables of a given database.


Once you're connected, check out all the dplyr commands you can use:
https://dplyr.tidyverse.org/
