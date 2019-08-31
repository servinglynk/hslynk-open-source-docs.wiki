### Client merge/unmerge in HsLynk

HSLynk uses Open EMPIs master patent index algorithm to determine a global client id to uniquely identify a client. The algorithm is robust and works according the required specification. However, there may be anamolies in the source data which could cause the dedup client id (global client id) to be incorrect and hence there's a need to merge/unmerge a client.

To summarize, one have to be calling HSLynk APIs from a "Trusted App" which has an approval process; not just from any app.  A Profile determines all the APIs that a user can access and a Role determines the extent of data that the user can access.  We have standard set of Profiles like "Customer Admin Profile", "Case Manager Profile" etc., and we can add more Profiles as customers need them.  Permission Sets are for temporary, fine-grained user access to certain specific APIs , if the user's Profile access is not sufficient.

### User Authorization Workflow
![](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/HMIS_Authorization.png)

### Access is determined at the following levels.

### 1. Trusted App (client to HSLynk APIs) 
Any application (Mobile of app or web application or a stand alone app) that access HMIS APIs is called a Trusted App. Each Trusted app should be registered with HMIS system (go through an approval process) before it can access any of the HMIS APIs.

When a call is made to an HSLynk API from a trusted app, HSLynk Authorization interceptor validates Trusted app's access to that specific API and rejects the request if either the Trusted app is not authorized or if access to specific API is not granted to the Trusted App.

### 2. Profile level access
Once the trusted app access is determined, the next level of access control is at the profile level. When the call is made to the HSLynk API from an authorized trusted app, Authorization interceptor will determine with the Profile that the user belongs to, has access to the specific API for which request is made. If the Profile doesn't have access, the interceptor will proceed with next check (Permission sets) before rejecting the user's request.
### 3. Permission sets (User level access)
Access to specific API can be determined based on Profile and then based on the permission sets assigned to the user. If the Profile does not have access to specific API, Authorization interceptor looks at the permission sets for the user to see if the API is granted access for the user. If there is no permission sets that are assigned to the user that provides the access to that API to the user, the request / call will be rejected.
[Permissions Spreadsheet](https://docs.google.com/spreadsheets/d/1CT2rRItjzAiO7_KPI-rY3qCTMpoRwErNL8nXlRxanRk/edit?usp=sharing)

### 4. Role level access 
In HSLynk role level access is used to provide access at Record / entity rules. While profiles / permission sets deals with object level access (via POST / GET / DELETE / PUT API) - Record level access can be set up using roles.  A set of records (for instance enrollments) can be shared from organization to another organization (to a specific role using Sharing Rule API).

![](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/ACL.PNG)

### List of tables for ACL
* hmis_profile
* hmis_profile_acl
* hmis_permission_set
* hmis_permission_set_acl
* hmis_user_permission_set_acl
* hmis_sharing_rule
