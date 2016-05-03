# MIT Kerberos Ticket
1. Get Ticket
1. Principal: ckhmislynkcom/tableau@US-WEST-2.COMPUTE.INTERNAL
1. Enter password
1. * Remember this principal
1. Click OK
![](http://ctagroup.org/wp-content/uploads/2016/05/KerberosTicket.png)
If ticket has been assigned, it should be listed as shown above with 10 hours remaining until expired.

# Tableau - Connect to HIVE
1. Open Tableau Desktop
1. Connect/To a server/Cloudera Hadoop
* Server: ec2-52-34-38-188.us-west-2.compute.amazonaws.com
* Type: HiveServer2 
* Authentication: Kerberos
* Realm: US-WEST-2.COMPUTE.INTERNAL
* Host FQDN: ip-172-31-10-65.us-west-2.compute.internal
* Service Name: hive (case sensitive)



