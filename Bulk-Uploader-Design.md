![Bulk Upload Design](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/Bulk%20Uploader%20Design.png)
## Introduction
HMIS Bulk Uploader process enables importing big HMIS CSV, XML, and someday soon, JSON files into the HMIS schema. Bulk uploader stages the data, dedupes, and loads the records into the operational database, keeping logs of the activity, so rollback of an import can happen.
## Design
Bulk Uploader process receives files via uploading the (XML,csv)files via HMIS Admin screens with the help of the bulk upload microservice.
It is important to note that the file should be in HMIS approved format. At first the file under processing is backed up into a different location or eventually into our Big Data Ware house. Then the contents of the file are unmarshalled and validation take place with the file.  Once the validations are complete, the data in the file is then persisted into the HMIS Staging schema. Please note: That the HMIS Staging schema is not where the data should eventually be stored. Its actually where the data is really getting staged. This worker process also makes REST calls to the "Client Dedup Microservice" which uses locally hosted "OPEN EMPI" application to determine a unique client(homeless person). Thus the entire HMIS data from the file is stored inside our Staging schema. We also have a table "Bulk_Upload" which keeps an audit trail of all activities which are performed with in a bulk upload process. Once the data is properly stored with the staging schema. We then perform data replication across "Staging" and "Live" schema. Live schema is where the real HMIS data is stored.
Once the data has reached the "Live" schema it will then be synced via Sync Process into the Hadoop (HBASE).

Files --FTP-->FTP Server(Ec2 Instance)--Worker-->Staging Schema--Worker--->Live Schema--Sync--->HBASE
## Bulk Upload Stages
 * S3          = When a file is about to be pushed to S3.
 * INITIAL     = The HUD CSV/XML is in S3 and is ready for the bulkupload worker.
 * INPROGRESS  = Worker process  is processing client records.
 * ENROLLMENT  = Worker process has is processing enrollment reords.
 * C_CLIENT    = Worker process has is processing records for all children elements for client.
 * C_EMENT     = Worker process has is processing records for all children elements for enrollment.
 * EXIT        = Worker process has is processing exit records.
 * C_EXIT      = Worker process has is processing records for all children elements for exit.
 * DISAB       = Worker process has is processing records for all the disabilities records.
 * LIVE        = Worker process has  completed process of the entire file.
 * ERROR       = Worker process failed due to invalid fail format.


## Bulk Upload Staging & Validations
The HMIS bulk uploader process is designed to be fault tolerant. Typically when systems get data from external users or applications via FTP, it is possible that there may be various abnormalities with the data.Hence the data needs to staged and validated before processing the data.
* Duplicate file validation, the process is terminated immediately when a duplicate file is received.
* Data is hydrated into the "Staging" schema, where the dedup logic of clients really occur.
* Each HMIS table has an Export_ID associated with it which makes rolling back very easy for a bulk upload if errors were encountered.
* Typically a bulk upload may require multiple iteration of upload depending on the quality of the data and hence having a "Staging" schema where we stage the data before passing it to the "Live" environment often keeps the data in the "Live" schema clean. 