* System Architecture
  * [High Level System Architecture Diagram](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/High-Level-System-Architecture-Diagram)
  * [Versions](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/Versions)
  * [Detailed System Architecture Diagram](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/HMIS-Detailed-Design)
    * [previous version](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fservinglynk%2FOpenHMISDataWarehouse%2Fblob%2Fmaster%2Fdoc%2Fhigh_level_architecture.jpg&sa=D&sntz=1&usg=AFQjCNF-a_MQFECOKjbhyATXpjPtTv5D9A)
  * [Component Descriptions](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/Component-Descriptions)
  * [2 Factor Authorization User Documentation](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/Two-Factor-Authentication)
  * [HMIS Bulk Upload Design](https://github.com/servinglynk/open-hmis-data-warehouse/wiki/Bulk-Uploader-Design)
    * [Newer File Storage Design](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/Upload-micro-service-design)
  * [User Authorization and Access Control Design](https://github.com/servinglynk/open-hmis-data-warehouse/wiki/User-Authorization-and-Access-control-in-HMIS)
    * [Developer Onboarding Process](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/Developer-Onboarding-Process)
* [Microservices Approach](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/Micro-Services-Approach)
  * [Communication between layers (Factory Approach) explanation and dialog ](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/Communication-between-layers-(Factory-Approach))
  * [Diagram of difference between Factory approach and only having dependency injection](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/Communication-between-Layers-(Factory-Approach) Design)
  * [Detailed microservice design notes](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/HMIS-Detailed-Design-Notes)
  * [Notification Service Design Diagram](https://raw.githubusercontent.com/servinglynk/hmis-lynk-open-source-docs/master/doc/WikiContent/Notification_Service.png)
  * [Message Queue for Notifications Discussion](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/Design-consideration-to-use-MQ-for-Notifications-and-Reporting-Request.)
* [Component Dependencies](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/Component-Dependencies)
  * [Common components across all layers](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/Common-components-across-all-layers)
* [Big Data](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/Big-Data-within-the-Open-HMIS-Data-Warehouse-Project)
* [Impala connection to R](https://github.com/servinglynk/hslynk-open-source-docs/wiki/Impala-connection-via-R)
 * [Reporting Security](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/Hadoop-Cloudera-Kerberos-Documentation)
* [Release of Information - Upload Strategy](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/HMIS-release-of-information:-upload-strategy)
* Data Model Documentation: https://github.com/servinglynk/hslynk-open-source-docs/wiki/HSLynk-PostgreSQL-operational-database-mschema-locations-and-documentation
  * https://hslynk.com/hmis-api/db/2017/dbdocs/index.html
  * https://hslynk.com/hmis-api/db/2016/dbdocs/index.html
  * https://hslynk.com/hmis-api/db/2015/dbdocs/index.html
  * https://hslynk.com/hmis-api/db/2014/dbdocs/index.html
  * https://hslynk.com/hmis-api/db/survey/dbdocs/index.html
  * https://hslynk.com/hmis-api/db/housinginventory/dbdocs/index.html

Also, you can directly view each schema:

`~/git/hslynk-open-source$ find ./ -type f -name *.sql`
./hmis-model-v2014/HMISModel_v2014.sql ./hmis-model-v2014/HMISModel_stagv2014.sql ./hmis-notification-core/notificationdb.sql ./hmis-model-v2017/HMISModel_v2017.sql ./hmis-base-model/HMISBase_Model.sql ./hmis-base-model/SSN_DOB_Encryption.sql ./hmis-base-model/MasterData.sql ./hmis-base-model/Client_Consent.sql ./hmis-model-v2015/HMISModel_stagv2015.sql ./hmis-model-v2015/HMISModel_v2015.sql ./hmis-model-v2016/HMISModel_v2016.sql 

`~/git/coordinated-entry$ find ./ -type f -name *.sql`
./housing_inventory/housing_inventory_model.sql ./hmis-survey-api/survey_model.sql ./housing-matching/src/main/resources/models/housing-matching.sql

Tracking and Updates from Legacy Systems (via bulk upload XML/CSV and APIs](https://docs.google.com/presentation/d/16mozcRhOhfPFGtRca_V_z3EflTPs8686ZF0TI6q3scI/edit?usp=sharing)
* [Entity Support to track anything as Linked Open Data (RDF/JSON-LD)](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/Apache-Marmotta-Deployment-Within-HSLynk)