![Bulk Upload Design](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/Bulk%20Uploader%20Design.png)
## Design
Bulk Uploader process receives (XML,csv)files from HMIS Admin application receives via bulk upload microservice.It is important to note that the file should be in HMIS approved format. The contents of the file are unmarshalled and validated to make sure it according to the HUD specific format.  Once the validations are complete, the data in the file is then persisted into the HMIS Postgres database. The worker process also makes REST calls to the "Client Dedup Microservice" which uses locally hosted "OPEN EMPI" application to determine a unique client(homeless person). The bulk uploader process also keeps track of invalid records and also stores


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


## Bulk Upload storage & validations
The HMIS bulk uploader process is designed to be fault tolerant. Typically when systems get data from external users or applications via FTP, it is possible that there may be various abnormalities with the data.Hence the data needs to staged and validated before processing the data.
* Duplicate file validation, the process is terminated immediately when a duplicate file is received.
* Data is hydrated into the "Staging" schema, where the dedup logic of clients really occur.
* Each HMIS table has an Export_ID associated with it which makes rolling back very easy for a bulk upload if errors were encountered.
* Typically a bulk upload may require multiple iteration of upload depending on the quality of the data and hence having a "Staging" schema where we stage the data before passing it to the "Live" environment often keeps the data in the "Live" schema clean. 