### Some important commands with in the beeline console:

* show databases;
* show roles;
* show role grant group hivetest; (Shows roles assigned to this group)
* grant all on database test1 to role hivetest_role; (Grants a role access to a database)
* show grant role hivetest_role;


### Run this command if the ticket is expired:
kinit -v -t /var/run/cloudera-scm-agent/process/68-hive-HIVESERVER2/hive.keytab hive/ip-172-31-10-65.us-west-2.compute.internal@US-WEST-2.COMPUTE.INTERNAL
connect to beeline:
beeline -u "jdbc:hive2://ip-172-31-10-65.us-west-2.compute.internal:10000/;principal=hive/ip-172-31-10-65.us-west-2.compute.internal@US-WEST-2.COMPUTE.INTERNAL"


### How to add a user:
1) create a user in unix:
adduser <username>
2) Once the user is added login to kadmin
 kinit flaviusi/admin
 enter password : P@ssw0rd!

 3) Login to the kadmin console using the  "kadmin" command.
 4) addprinc abcuser/tableau
     Provide password twice.
     
 User is created to be accessed via tableau.
 
### Create a Kerberos ticket :
 Login to Kerberos ticket client:
  
 
 
###  How to login to Tableau :
 
 Server : ec2-52-34-38-188.us-west-2.compute.amazonaws.com
 Type : HiveServer2
 Authentication : kerberos
 Realm : US-WEST-2.COMPUTE.INTERNAL
 Host FQDN : ip-172-31-10-65.us-west-2.compute.internal
 Service name : hive
 
 