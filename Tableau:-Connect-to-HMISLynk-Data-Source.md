## MIT Kerberos Ticket
Open MIT Kerberos Ticket Manager. If necessary, download SW here: https://www.dropbox.com/s/lpgigoxm6t1kaeh/krb5.ini?dl=0

1. Get Ticket
1. Principal: ckhmislynkcom/tableau@US-WEST-2.COMPUTE.INTERNAL
1. Enter password
1. * Remember this principal
1. Click OK

![](http://ctagroup.org/wp-content/uploads/2016/05/KerberosTicket.png)
If ticket has been assigned, it should be listed as shown above with 10 hours remaining until expired.

## Tableau - Connect to HIVE
Open Tableau Desktop
1. Connect/To a server/Cloudera Hadoop
1. **Server:** ec2-52-34-38-188.us-west-2.compute.amazonaws.com
1. **Type:** HiveServer2 
1. **Authentication:** Kerberos
1. **Realm:** US-WEST-2.COMPUTE.INTERNAL
1. **Host FQDN:** ip-172-31-10-65.us-west-2.compute.internal
1. **Service Name:** hive (case sensitive)

## Connect to Data Source
1. **Select Schema**
1. Click on magnifying glass to search data base
1. Click on data source to use
1. **Table**
1. Click on magnifying glass to search available tables
1. Drag required tables to work area
1. Adjust joins as necessary





