## Introduction
The idea behind bulk upload was to import big HMIS CSV, XML, and someday soon, JSON files into the HMIS schema. Bulk uploader stages the data, dedupes, and loads the records into the operational database, keeping logs of the activity, so rollback of an import can happen.
## Design
The design includes receiving the files via 
## Conclusion