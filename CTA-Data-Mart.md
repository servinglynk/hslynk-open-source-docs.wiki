# Objective
Gain active customer usage of Open HMIS Data Warehouse.  This will afford us customer 
feedback on current and planned product functionality

# Detail
On 6/17/2015 CTA agreed to allow ServingLynk to move CTA’s analytics platform to a ServingLynk hosted cloud location.  
* The current platform is hosted on CTA’s premises and includes a MS SQL Server (2012) instance connected to a Tableau Analytics platform.  It contains the past 3 years of HMIS data in the 2010 data standard format.
* CTA has built many reports in Tableau, which they access through the Tableau web interface.
CTA has loaded Excel spreadsheets data, extracted from live HMIS systems they maintain, into the SQL Server Database using Microsoft SQL Server Integration Services (SSIS) transform code that CTA wrote.  
* CTA is trying to move away from importing the Excel, and has access to HUD HMIS XML 4.0 data that the HMIS Vendor (Bowman Systems) drops into an FTP folder for them on a monthly basis.  This XML data could be loaded into the ServingLynk OpenHMIS Data Warehouse using the bulk XML 4.0 uploader ServingLynk has developed.
* The past 3 years of 2010 HMIS Data Standard data can stay in a separate database for analysis, and moving forward (including the current year) the new 2014 HMIS Data Standard data can loaded using into ServingLynk’s Open HMIS Data Warehouse.

# Tasks
* For CTA’s existing past 3 years archived data: Install CTA MS SQL database onto the cloud (Amazon Web Services).  We should consult with Tableau if it would be easier to convert this to PostgreSQL or MySQL to avoid database licensing costs.  
* For current year and future CTA data: Install a running instance of the ServingLynk Open HMIS Data Warehouse and use the bulk uploader to populate it with the current years’ XML files CTA has.  CTA may only have XML 3.0, so we’ll have to have Bowman Systems redo each of the monthly exports since October as XML 4.0 to capture all the 2014 data elements.  
* Work with Tableau staff to hook up Tableau to ServingLynk Open HMIS Data Warehouse HBase/Hadoop Big Data Warehouse as a “Tableau Data Source” for analysis/reporting use by CTA staff.  Also hook up the legacy 3 years database as a second data source for longitudinal analytics.

# Future Strategic Steps
* Resume the API work, temporarily diverted to CTA support, to finish the buildout of a full Open HMIS Data Warehouse that can communicate with apps and generate the required HMIS reports.
* Coordinate with groups interested in building apps for our warehouse.  These may include CTA, and the State of Georgia, Dept. of Community Affairs, etc..
