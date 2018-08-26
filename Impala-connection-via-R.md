Apache Impala (incubating) enables low-latency interactive SQL queries on data stored in HDFS, Amazon S3, Apache Kudu, and Apache HBase. With the availability of the R package implyr on CRAN and GitHub, it’s now possible to query Impala from R using the popular package dplyr.

The very first thing you need is install R and RStudio.

**implyr** is a SQL backend to
[dplyr](https://cran.r-project.org/package=dplyr) for [Apache
Impala](https://impala.apache.org), the massively parallel processing
query engine for Apache Hadoop. Impala enables low-latency SQL queries
on large datasets stored in HDFS, Apache HBase, Apache Kudu, Amazon S3,
Microsoft ADLS, and Dell EMC Isilon.

implyr is designed to work with any
[DBI](https://cran.r-project.org/package=DBI)-compatible interface to
Impala. implyr does not provide the underlying connectivity to Impala,
nor does it require that you use one particular R package for
connectivity to Impala. Currently, two packages that can provide this
connectivity are [odbc](https://cran.r-project.org/package=odbc) and
[RJDBC](https://cran.r-project.org/package=RJDBC). Future packages may
provide other options for connectivity.

## Installation

You can install the latest release of implyr from CRAN:

``` r
install.packages("implyr")
```

Or you can install the current development version from GitHub:

``` r
devtools::install_github("ianmcook/implyr")
```

You must also install a package and driver to provide connectivity to
Impala.

#### ODBC Connectivity

[odbc](https://cran.r-project.org/package=odbc) is currently the
preferred R package for connecting to Impala. It provides superior
performance and compatibility.

1.  Ensure that the system where your R code will run supports ODBC.
    ODBC support is built into Windows but requires
    [unixODBC](http://www.unixodbc.org) or [iODBC](http://www.iodbc.org)
    on Linux and Mac OS.

2.  Install the odbc package from CRAN:
    
    ``` r
    install.packages("odbc")
    ```

3.  Download and install the latest version of the [Impala ODBC driver
    from
    Cloudera](https://www.cloudera.com/downloads/connectors/impala/odbc.html).

4.  Complete the installation and configuration steps described in the
    [odbc package
    README](https://cran.r-project.org/package=odbc/README.html#installation)
    and the [Impala ODBC driver installation
    guide](https://www.cloudera.com/content/www/en-us/documentation/other/connectors/impala-odbc/latest/Cloudera-ODBC-Driver-for-Impala-Install-Guide.pdf).

#### JDBC Connectivity

Package [RJDBC](https://cran.r-project.org/package=RJDBC) can provide
access to Impala through JDBC.

1.  Ensure that the system where your R code will run has a Java Runtime
    Environment (JRE) installed.

2.  Install the RJDBC package from CRAN:
    
    ``` r
    install.packages("RJDBC")
    ```

3.  Download and install the latest version of the [Impala JDBC driver
    from
    Cloudera](https://www.cloudera.com/downloads/connectors/impala/jdbc.html).

4.  Complete the installation and configuration steps described in the
    [Impala JDBC driver installation
    guide](https://www.cloudera.com/content/www/en-us/documentation/other/connectors/impala-jdbc/latest/Cloudera-JDBC-Driver-for-Impala-Install-Guide.pdf).

## Connecting to Impala

First, load the implyr package:

``` r
library(implyr)
```

The next step depends on the method you will use to connect to Impala.

#### ODBC Connectivity

Load the odbc package:

``` r
library(odbc)
```

Create an ODBC driver object:

``` r
drv <- odbc::odbc()
```

Call `src_impala()` to connect to Impala and create a dplyr data source.
In the call to `src_impala()`, specify the arguments required by
`odbc::dbConnect()`. These arguments can consist of individual ODBC
keywords (`driver`, `host`, `port`, `database`, `uid`, `pwd`, and
others), an ODBC data source name (`dsn`), or an ODBC connection string
(`.connection_string`). For example:

``` r
impala <- src_impala(
    drv = drv,
    driver = "Cloudera ODBC Driver for Impala",
    host = "host",
    port = 21050,
    database = "default",
    uid = "username",
    pwd = "password"
  )
```

The returned object `impala` provides a remote dplyr data source to
Impala.

For more information about which arguments you can pass to
`src_impala()` when using ODBC connectivity, see
`?"dbConnect,OdbcDriver-method"` and the
[Authentication](#authentication) section below.

#### JDBC Connectivity

Load the RJDBC package:

``` r
library(RJDBC)
```

Initialize the Java Virtual Machine (JVM) by calling `.jinit()` and
passing a vector containing the paths to all the Impala JDBC driver JAR
files as the `classpath`
argument:

``` r
impala_classpath <- list.files(path = "/path/to/jdbc/driver", pattern = "\\.jar$", full.names = TRUE)
.jinit(classpath = impala_classpath)
```

If an error occurs, you may need to first set the `JAVA_HOME`
environment variable:

``` r
Sys.setenv(JAVA_HOME = "/path/to/java/home/")
```

Create a JDBC driver object:

``` r
drv <- JDBC(
  driverClass = "com.cloudera.impala.jdbc41.Driver",
  classPath = impala_classpath,
  identifier.quote = "`"
)
```

If you are using the JDBC version 4.0 driver, specify
`com.cloudera.impala.jdbc4.Driver`. If you are using the JDBC version
4.1 driver, specify `com.cloudera.impala.jdbc41.Driver`.

Call `src_impala()` to connect to Impala and create a dplyr data source.
In the call to `src_impala()`, specify a JDBC connection string as the
first argument. Optionally, specify a username as the second argument
and a password as the third argument. For
example:

``` r
impala <- src_impala(drv, "jdbc:impala://host:21050", "username", "password")
```

Or include the username and password (or other authentication
properties) in the connection
string:

``` r
impala <- src_impala(drv, "jdbc:impala://host:21050;UID=username;PWD=password")
```