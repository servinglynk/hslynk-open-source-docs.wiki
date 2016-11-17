# Requirements
 * CTAGroup needs the R and Python code located at https://github.com/ctagroup/Datakind2015 to run against the data in our warehouse.
 * Similar to the HMIS Chronic Homelessness logic, the various DataKind R and Python logic must be run against the data that already exists in the HMIS Data Warehouse (HBase via Hive).  DataKind R and Python logic must only have read-only access to existing HBase/Hive data.

See:

https://github.com/servinglynk/hmis-lynk-open-source-docs/issues/159

https://github.com/servinglynk/hmis-lynk-open-source-docs/issues/154


 * Ideally, whenever the underlying HBase/Hive Data changes, the R/Python logic is re-run dynamically
 * The results of the R/Python logic are to be stored in a new HBase/Hive view.  The R/Python code has write access to the new fields/views that it populates.
 * The DataKind repository has a set of R "Shiny Apps" http://shiny.rstudio.com/ that should be retrofitted from querying CSV to querying the HBase/Hive view.  The R Shiny Apps serves as the visualization client tool for the Data Kind users.

# Implementation Recommendation
 * Deploy the R/Python Code directly in the Hadoop cluster, so it is fast.
 * Create a new Hive view for the results of the R/Python code.
 * Create documentation for adding a new R/Python script to the cluster server, and for uninstalling existing R/Python scripts.
 * Create documentation for accessing the new view containing the scripts via Tableau, Looker, or direct ODBC.
 * Check out slide 41 on at http://www.slideshare.net/SanderMak/data-science-with-r-for-java-d

# Estimate considerations
 * Make the estimate comprised of a menu of options which can be selected or rejected
 * Time to deploy the initial set of scripts
 * Facilities to wrap/call the R (rJava, renjin ,or Java/R?) and Python (Jython?)
 * Time to issue documentation for adding/removing scripts.
 * Time to issue ODBC/Tableau/Looker user access documentation
 * Real time performance cost versus delayed/batched
 * increases in processing costs on a monthly basis (can they just be rolled into overall computational use billing?)